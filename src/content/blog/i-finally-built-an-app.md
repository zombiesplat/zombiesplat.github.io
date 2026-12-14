---
title: "26 Years In, I Finally Built an App"
description: "I've been a developer for 26 years and a web developer for 18, but I'd never shipped a real app. Now I have. Building it was the easy part. Waiting on the App Store was not."
publishedDate: 2026-12-13
author: "Alan Asher"
image: "/images/blog/i-finally-built-an-app.png"
tags: ["dci-scores", "mobile", "nativephp", "laravel", "app-store", "side-projects"]
draft: false
---
# 26 Years In, I Finally Built an App

I've been writing software for 26 years. For 18 of them I've been a web developer.

In all that time I had never shipped an actual app, the kind you download from a store and that sits on your home screen.

Now I have. [DCI Scores](https://dciscores.com) is on the [App Store](https://apps.apple.com/us/app/dci-scores/id6805731386) and [Google Play](https://play.google.com/store/apps/details?id=com.dciscores.app).

Building it was the easy part. The hard part was waiting.

---

### Why now

DCI Scores began as a website, and the people who use it most are fans in the stands on a summer night, refreshing scores on their phones. An app made sense in a way it never had for my other projects.

What finally made it doable was [NativePHP](https://nativephp.com/mobile). The app is a Laravel app. It runs a real PHP runtime on the phone, and its screens are written in Blade, which turn into real SwiftUI on iPhone and Jetpack Compose on Android. There are no web views and it isn't a website in a wrapper.

I didn't have to learn two new languages. I wrote it the way I've written Laravel apps for years.

---

### The requirements weren't the problem

Like anyone shipping their first app, I didn't know what the stores require until I ran into it:

* a privacy manifest that lists what data the app collects and why
* privacy forms for both Apple and Google
* a way to delete your account from inside the app
* subscriptions billed through Apple and Google instead of Stripe
* a way to tell old versions they need to update, because once a version is installed you can't take it back

None of it was hard. Some of it took an extra step to get into the app, but each one took a few hours or a few days of work.

What I wasn't ready for was how long it would take for anyone to look at it.

---

### Round one: prove it runs on a phone

I submitted to Apple.

They declined. I was a new developer, and they wanted a screen recording of me using the app on a real device.

Okay. That makes sense. It stops people from submitting something they've never even run on a phone. I recorded it and resubmitted.

### Round two: the payments

Two and a half weeks later, they answered.

I'd never built an app with payments before, and my in-app subscription wasn't fully set up or tested yet. I figured I could finish that after launch. Apple wanted to test it now.

Okay. Fair. I set it up, tested it, and resubmitted.

### Round three: "spam"

Another two and a half weeks.

This time they said the app looked like spam.

Really?

It's an app for one niche: drum corps scores, with data going back to 1972 that I [spent the fall cleaning up](/blog/correcting-forty-years-of-drum-corps-scores). I had been working on it for months. But to the reviewer, it looked like spam.

So I appealed and resubmitted.

### Round four: approved

You guessed it. Another two and a half weeks.

And then, finally: approved.

DCI Scores is live on the App Store.

---

### Why it took so long

Part of it is volume. AI has made it possible for almost anyone to write an app, and a lot of people are doing just that. Every one of those apps goes into the same review queue as mine. I understand why reviews are slow, and why a new developer's app gets a closer look.

That doesn't make it easier to wait.

On the web, if something's wrong, I fix it and deploy it, and it's done in minutes. Here, every fix, even a small one, meant another two and a half weeks of waiting. Three rounds of feedback added up to about two months before the app was in the store.

---

### What I'd do differently

The real lesson wasn't technical.

When one round takes an afternoon, you learn by trying things. Submit, see what breaks, fix it, try again. That's how I've learned everything in 26 years of web work.

When one round takes two and a half weeks, that approach costs you months. And I didn't know a round would take that long until I was already in it, so it never occurred to me to ask for help before I started.

If I did it again, before I submitted anything, I would:

* **Ask someone who's shipped an app before.** Half an hour with someone who knows App Review would have saved me at least one of those rounds.
* **Finish payments before submitting.** If the app has something to buy, Apple will test it, so "I'll do it later" isn't an option.
* **Record a demo on a real device up front** if you're a new developer.
* **Start the store setup on day one.** Write the code alongside it, not before it.

---

After 26 years, I finally have an app. It took one day to get something working, and about two months to get it into people's hands.

Most of those two months were spent waiting.
