---
title: "Running Laravel Queues in Production: 4 Problems I Didn't Expect"
description: "How DCI Scores runs Laravel's scheduler and queue workers on Laravel Cloud: the real config, the SQS 15-minute delay limit, scale-to-zero, UTC schedules, and an OOM that hit every morning at 5:30."
publishedDate: 2026-12-10
author: "Alan Asher"
image: "/images/blog/running-laravel-queues-in-production-4-problems-i-didnt-expect.webp"
tags: ["laravel", "laravel-cloud", "queues", "devops", "php", "dci-scores"]
draft: false
sponsorship: "Ad: Laravel gave me $100 in Cloud credits for writing this post, but the views are my own."
---

DCI Scores looks like a website, but behind the scenes it's doing a lot more than displaying scores.

It constantly checks multiple marching arts circuits for new results, imports and processes score recaps, recalculates rankings, updates historical records, and handles a handful of other background tasks. During competition season, that workload can change dramatically from one day to the next.

I'm the developer responsible for keeping all of that running. And while Laravel Cloud takes a lot of the infrastructure management off my plate, getting queues and scheduled tasks working reliably in production has been a learning experience.

I ran into problems with serverless scaling, queue delays, timezones, and memory consumption. Some of my original solutions worked perfectly well on my development machine but created unexpected problems in production.

Here are four of the problems I encountered, how I fixed them, and a few things I'd want to know if I were setting this up again.

## What DCI Scores actually does in the background

Before getting into the problems, it helps to understand what the application is doing.

DCI Scores collects and organizes competition results from three major marching arts organizations: Drum Corps International (DCI), Winter Guard International (WGI), and Bands of America (BOA).

The work happening behind the website includes:

- **Collecting scores:** Checking each circuit for new recap pages. Most checks happen once a day, but during competition season they increase to every 15 minutes on show days.
- **Processing results:** Scraping and parsing newly discovered score sources, then writing the results to the database. I deliberately process one source per minute to avoid putting unnecessary load on other websites.
- **Importing schedules:** Pulling upcoming events, participating groups, and lineups for each circuit.
- **Rebuilding rankings:** Recalculating seasonal rankings and regenerating historical records whenever scores change.
- **Housekeeping:** Updating sitemaps, publishing scheduled articles, sending newsletters, and pruning expired cache entries and data exports.

None of this belongs in a web request. It needs to happen reliably in the background, whether somebody is visiting the website or not.

That's where Laravel's scheduler and queue system come in.

## The production setup: One App instance, two workers

I'm currently running DCI Scores on a single Laravel Cloud Flex App instance in the `us-east-2` region.

The relevant production configuration looks something like this:

```text
Instance:   App (type: app, size: flex-2gb, replicas: 1)
Scheduler:  Enabled
Database:   Laravel MySQL, mysql-flex-512mb
Deploy:     Push-to-deploy from main
Command:    php artisan migrate --force
```

The scheduler is enabled directly on the App instance. Laravel Cloud runs `php artisan schedule:run` every minute, so I don't need to configure a separate cron job or manage a scheduling process myself.

The <a href="https://laravel.com/cloud/docs/scheduled-tasks" rel="sponsored">Laravel Cloud scheduled tasks documentation</a> explains how this works, including the interaction between scheduled tasks and environments that can scale to zero.

I also run two background processes on that same instance.

**The default worker:**

```bash
php artisan queue:work database \
    --queue=default \
    --tries=2 \
    --sleep=10 \
    --timeout=960 \
    --memory=512
```

This handles the everyday work: score collection, imports, ranking rebuilds, notifications, and exports.

**The historic worker:**

```bash
php artisan queue:work historic \
    --queue=historic \
    --tries=1 \
    --timeout=3600
```

This one is dedicated to long-running historical imports. I'm currently importing competition results dating back to 1972, and some of those jobs can take a considerable amount of time.

Laravel Cloud supports running background processes directly on the App cluster or moving them to dedicated worker clusters. App-instance workers share resources with web traffic, while dedicated worker clusters allow background processing to scale independently.

For a relatively small application like DCI Scores, keeping everything on one instance is an affordable starting point. It does mean that I have to pay attention to how much work those processes are doing.

The <a href="https://laravel.com/cloud/docs/workers" rel="sponsored">Laravel Cloud workers documentation</a> covers the different options and when separating background workloads makes sense.

### The queue configuration

Both workers currently use the database driver, but they have separate queue connections in `config/queue.php`.

```php
'database' => [
    'driver' => 'database',
    'connection' => env('DB_QUEUE_CONNECTION'),
    'table' => env('DB_QUEUE_TABLE', 'jobs'),
    'queue' => env('DB_QUEUE', 'default'),

    // Must exceed the longest job timeout.
    'retry_after' => (int) env('DB_QUEUE_RETRY_AFTER', 420),

    'after_commit' => false,
],

// Long-running historical imports.
'historic' => [
    'driver' => 'database',
    'connection' => env('DB_QUEUE_CONNECTION'),
    'table' => env('DB_QUEUE_TABLE', 'jobs'),
    'queue' => 'historic',

    // Allow up to 50 minutes before retrying.
    'retry_after' => (int) env('HISTORIC_QUEUE_RETRY_AFTER', 3120),

    'after_commit' => false,
],
```

One setting worth paying attention to is `retry_after`.

The default value of 90 seconds initially caused me some trouble. A score scraping job can legitimately take up to six minutes:

```php
public int $timeout = 360;
```

With `retry_after` set to 90 seconds, the queue could consider the job lost and hand it to another worker while the original worker was still processing it.

That resulted in the same job potentially running twice.

The general rule is that `retry_after` needs to be longer than the longest job timeout on that connection, with enough room for the job to finish cleanly.

The historic imports get their own connection because I don't want one 50-minute job forcing every other job to wait 50 minutes before it can be retried.

With the basic architecture out of the way, here are the problems that taught me the most.

## Problem 1: A scheduler that never lets the server sleep

My first attempt at processing score sources was pretty straightforward.

```php
// Process one source every minute.
Schedule::command('app:process-score-sources --max=1')
    ->everyMinute()
    ->withoutOverlapping();
```

It worked exactly as expected.

There was just one problem: something was running every minute of every day, including the eight months of the year when there are relatively few competitions.

Laravel Cloud's Flex compute supports scaling to zero, allowing an environment to stop consuming compute resources while idle.

But scheduled tasks complicate that arrangement. Cloud wakes an environment when a scheduled task is due, even if the environment was sleeping.

A task that runs every minute means the environment is constantly being woken up. That's not exactly what I had in mind when trying to keep infrastructure costs down.

The solution was to stop using the scheduler as the throttle.

Instead of scheduling one source every minute, I changed the command to run in batches. It collects up to 60 sources and dispatches individual jobs with a one-minute delay between them.

The work still happens one source at a time, but the scheduler doesn't need to wake up every minute just to dispatch the next job.

Here's the revised schedule:

```php
Schedule::command('app:process-score-sources --max=60 --throttle=60')
    ->everyFifteenMinutes()
    ->when(fn (): bool =>
        now()->minute === 0 || $isAnyShowDay()
    )
    ->withoutOverlapping();
```

The `when()` closure controls when the command actually runs.

Outside of competition season, it only passes at the top of the hour. On a show day, it passes every 15 minutes.

Inside the command, each source gets a scheduled start time:

```php
foreach ($toProcess->values() as $i => $source) {
    $startsAt = now()->addSeconds($i * $throttle);

    if (! $source->markDispatched($startsAt)) {
        continue;
    }

    dispatch(match ($source->circuit?->slug) {
        Circuit::WGI_SLUG => new ProcessWgiScoreSource($source->id),
        Circuit::BOA_SLUG => new ProcessBoaScoreSource($source->id),
        default => new ProcessScoreSource($source->id, $debugHtml),
    })->delay($startsAt);
}
```

The `markDispatched()` call is important. It prevents another scheduler run from picking up the same source while its job is waiting in the queue.

I applied the same general idea to lower-priority tasks. Scheduled blog posts, for example, went from checking every minute to checking hourly. Posts that are due are already publicly available through the `published` scope, so the scheduled command only needs to update their status and send notifications.

**The takeaway:** If you're trying to take advantage of scale-to-zero infrastructure, look at your schedule as a list of events that wake up your application. Ask yourself whether each task really needs to run as frequently as it does.

Sometimes the work doesn't need to happen less often. You just need to schedule it differently.

## Problem 2: A queue that won't accept a delay longer than 15 minutes

The first version of my batching approach ran into another problem.

If I queued 60 jobs with a one-minute delay between them, the last job would have a delay of 59 minutes.

That works with the database queue driver, but Laravel Cloud's managed standard queues use Amazon SQS, which supports per-job delivery delays of up to 15 minutes.

Anything beyond 900 seconds gets rejected.

I initially ran into this while experimenting with Laravel Cloud's managed queues. Although I'm currently using database-backed queues, I wanted the scheduling logic to remain compatible with managed queues if I decide to move back to them.

The solution was to break the work into smaller batches and have each batch schedule the next one.

I introduced a maximum delay:

```php
public const MAX_QUEUE_DELAY_SECONDS = 900;
```

Then, after dispatching the current batch, I check whether more sources remain:

```php
$remaining = $max - $toProcess->count();

if (
    $remaining > 0 &&
    $toProcess->count() === $this->batchSize($max, $throttle)
) {
    RunProcessScoreSources::dispatch($remaining, $throttle)
        ->delay(now()->addSeconds($toProcess->count() * $throttle));
}
```

The batch size is calculated separately:

```php
private function batchSize(int $max, int $throttle): int
{
    if ($throttle === 0) {
        return $max;
    }

    return min(
        $max,
        max(1, intdiv(self::MAX_QUEUE_DELAY_SECONDS, $throttle))
    );
}
```

With a 60-second throttle, that gives me 15 jobs per batch.

The continuation job gets scheduled for the next available slot and processes the remaining sources. If there's still work left, it schedules another continuation.

Instead of trying to schedule 60 jobs almost an hour into the future, I'm effectively chaining together smaller batches that never exceed the managed queue's delay limit.

There's one important distinction here: the 15-minute limit applies to Laravel Cloud's managed standard queues, not the database driver I'm currently using. The database driver doesn't impose that same per-job delay limit.

I kept the restriction in my application anyway. It means I can switch queue backends without having to revisit the scheduling logic.

**The takeaway:** Don't assume every queue backend behaves the same way. If you're writing application logic that might eventually use a different queue driver, understand the limitations of each one and avoid depending on behavior that isn't portable.

The <a href="https://laravel.com/cloud/docs/queues" rel="sponsored">Laravel Cloud managed queues documentation</a> is worth reading if you're considering moving background jobs to Cloud's managed infrastructure.

## Problem 3: Production runs on UTC, but my shows don't

This one was a little embarrassing because it's the kind of thing that seems obvious in hindsight.

Production runs on UTC. Every competition tracked by DCI Scores happens in a US time zone.

My first scheduled task looked something like this:

```php
Schedule::command('app:collect-wgi-score-sources')
    ->dailyAt('05:30')
    ->withoutOverlapping();
```

I expected it to run at 5:30 in the morning.

It did. Just not in the timezone I expected.

Without an explicit timezone, Laravel interpreted that schedule using the application's configured timezone, which was UTC.

That meant 5:30 UTC was just past midnight on the East Coast.

There was a second problem, too. Some of my importers used `today()` to determine whether an event was still upcoming.

Around 7 or 8 in the evening Eastern time, a show that was still going could be treated as yesterday's event because the production server had already crossed midnight UTC.

I ended up addressing this in two places.

First, scheduled tasks that need to run at a particular local time explicitly identify their timezone:

```php
Schedule::command('app:collect-wgi-score-sources')
    ->dailyAt('05:30')
    ->timezone('America/New_York')
    ->withoutOverlapping();
```

Second, I separated the application's timezone from the timezone used to determine the current competition day.

In `config/app.php`:

```php
'timezone' => env('APP_TIMEZONE', 'UTC'),

// A show stays upcoming until its day is over here.
'show_day_timezone' => env(
    'SHOW_DAY_TIMEZONE',
    'America/Los_Angeles'
),
```

The importers now use a dedicated `ShowDay::today()` helper instead of relying on Laravel's global `today()` function.

I also configured the test suite to run in UTC:

```xml
<env name="APP_TIMEZONE" value="UTC"/>
```

That last change was important. My local development environment was masking the problem because my laptop wasn't running in the same timezone as production.

**The takeaway:** Don't assume the server's timezone is the same as the timezone your application logic needs.

For applications dealing with events, appointments, deadlines, or anything else tied to a local calendar day, be explicit about which timezone you're using.

## Problem 4: The 5:30 a.m. out-of-memory crash

This was probably the most frustrating problem because it took a little digging to figure out what was actually happening.

Every morning, I was getting an email telling me something had gone wrong with the application.

The daily records rebuild was running at 6:30 Eastern, which was 5:30 Central, and the instance was going down.

The culprit was a scheduled command that rebuilt the historical records for every circuit.

The command loaded a large amount of score data into memory, and its peak usage was around 330 MB.

That's not particularly alarming on a development machine. But on a shared 2 GB instance that was also serving web requests and running two queue workers, it was enough to cause trouble.

The important detail was where the command was running.

Scheduled commands execute on the App instance. That means they share resources with the web application and any background processes running there.

My solution had two parts.

### Move the rebuild into the queue

Instead of having the scheduler execute the rebuild directly, I changed it to dispatch a queued job.

```php
Schedule::job(new RebuildRecords)
    ->dailyAt('06:30')
    ->timezone('America/New_York');
```

This moves the work out of the scheduler process and into a queue worker.

It also gives me more control over how the job is processed. The worker can restart itself when it reaches its configured memory limit, and if I eventually move the workers to a dedicated cluster, the rebuild will automatically move away from the web application as well.

I also implemented `ShouldBeUniqueUntilProcessing` and `WithoutOverlapping` on the job.

That prevents a burst of imports from dispatching a bunch of redundant rebuilds. If several imports request a rebuild around the same time, I only need one rebuild to happen.

### Reduce the memory footprint

The second part was looking at why the rebuild was using so much memory in the first place.

I reworked the builder to use a small typed `ScoredShow` value object with shared strings instead of holding onto full Eloquent models.

I also changed the logic to keep only each group's best score per season rather than carrying around every score record throughout the process.

The result?

Peak memory usage dropped from 331 MB to 172 MB on the same data, with identical output.

That's a pretty substantial improvement for a relatively small change in how the data was represented.

### And then I found another bug

While I was investigating the rebuild, I discovered something unrelated that had been hiding in the code.

The job had a static helper method named `queue()`. Unfortunately, that name shadowed the dispatcher's own `queue()` hook.

Every dispatch re-entered my helper method and was dropped by the job's unique lock.

In other words, imports and merges had been requesting rebuilds, but those rebuilds were never actually getting queued.

The scheduled rebuild had been covering for that bug without me realizing it.

I renamed the helper to `queueAfterDelay()`.

Sometimes fixing one production problem reveals another one that's been sitting there all along.

**The takeaway:** Just because a command runs successfully on your development machine doesn't mean it's appropriate to execute inside your production scheduler.

Heavy operations belong in background jobs, and those jobs should be designed to use memory efficiently.

## Testing the scheduler itself

One other thing worth mentioning is that I don't rely on manually waiting for scheduled tasks to run.

Schedule definitions are code, and they can be tested just like anything else in Laravel.

For example, I wanted to verify that the daily records rebuild was being dispatched to the queue at 6:30 Eastern rather than executed directly by the scheduler.

Here's the test:

```php
it('queues the daily records rebuild at 6:30 Eastern instead of running it in the scheduler', function () {
    Queue::fake();

    $this->travelTo(
        now('America/New_York')->setDateTime(2026, 11, 3, 6, 30)
    );

    $dueTasks = collect(app(Schedule::class)->events())
        ->filter(
            fn (ScheduledTask $task): bool =>
                $task->isDue(app()) &&
                $task->filtersPass(app())
        );

    expect(
        $dueTasks->contains(
            fn (ScheduledTask $task): bool =>
                str_contains((string) $task->command, 'records:rebuild')
        )
    )->toBeFalse();

    $dueTasks->each(
        fn (ScheduledTask $task) =>
            $task->description === RebuildRecords::class
                ? $task->run(app())
                : null
    );

    Queue::assertPushed(RebuildRecords::class);
});
```

The useful trick here is filtering on both `isDue()` and `filtersPass()`.

That allows the test to evaluate the scheduled task's timezone and `when()` conditions just as the scheduler would, without having to wait for the actual scheduled time.

It also lets me verify that the job was queued rather than executed in the scheduler process.

## What I'd recommend if you're setting this up today

Looking back at everything I've learned, there are a few things I'd pay attention to when setting up queues and scheduled tasks on Laravel Cloud.

1. **Enable the scheduler on your App instance.** Laravel Cloud handles the scheduling infrastructure, so you don't need to configure your own cron job.

2. **Choose your worker architecture based on workload.** Background processes on the App instance are convenient for small applications. For workloads that compete with web traffic, use a dedicated worker cluster or managed queues.

3. **Pay attention to `retry_after`.** Make sure it's longer than the longest job timeout on each queue connection. Separate unusually long-running jobs into their own queues.

4. **Be explicit about timezones.** Use `->timezone()` on scheduled tasks that need a particular local time, and don't assume the application's timezone is appropriate for every business rule.

5. **Don't run memory-heavy commands directly in the scheduler.** Use `Schedule::job()` to move expensive work into a queue worker.

6. **Understand your queue backend's limitations.** Managed standard queues have a 15-minute per-job delay limit. If you need longer delays, break the work into batches and chain continuation jobs.

7. **Think about how often your application needs to wake up.** Every scheduled task is potentially another reason your environment can't remain idle. Batch work when possible instead of waking the application more often than necessary.

## What I learned

None of these problems are particularly unique to DCI Scores. They're the kinds of things that come with running a real application in production.

What made the experience interesting was figuring out how to balance reliability, performance, and infrastructure costs without overcomplicating the setup.

I'm running a live scoring platform that has periods of very little activity followed by bursts of competition results that need to be collected and processed. I don't need a massive infrastructure setup to handle that workload, but I do need to be thoughtful about how and when background work happens.

Laravel gives me the tools to manage that complexity, and Laravel Cloud takes a lot of the infrastructure work off my plate. I don't have to maintain a server, configure Supervisor, or manage my own cron infrastructure.

For a relatively small application maintained by one developer, that's a pretty appealing tradeoff.

I'm sure the architecture will change as DCI Scores grows. At some point, dedicated workers or managed queues may make more sense than sharing resources on a single App instance.

For now, this setup does what I need it to do, and I've learned quite a bit along the way.

And if there's one thing I'd pass along to another developer building a similar application, it's this: **Getting background jobs to run is the easy part. Getting them to run reliably, efficiently, and at the right time is where the real work begins.**
