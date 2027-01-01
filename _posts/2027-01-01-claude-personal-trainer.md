---
title: I Turned Claude Into My Personal Trainer
summary: "My workout is ready when I wake up, and a 30-second voice note updates my files after the gym. Here’s how I set it up."
description: "How I built a personal trainer with Claude Duet and Google Drive in six steps, with a free starter kit so you can build your own."
date: 2027-01-01 00:30:00 -0600
categories: [Technology, AI]
tags: [Tech, AI]
---

I wake up every morning with that day's workout ready to go. After the gym, I send Claude a 30-second voice note about how it went, and it updates my files.

I've been using Claude as my personal trainer since April 2026. Since then I've gotten stronger on all of my main lifts, and I'm arguably in the best shape of my life because of it.

Here's the full video. The written version is below it.

<iframe src="https://www.youtube-nocookie.com/embed/XWXvjvq1LBA" title="I Turned Claude Into My Personal Trainer" loading="lazy" allow="encrypted-media; picture-in-picture; fullscreen" allowfullscreen referrerpolicy="strict-origin-when-cross-origin" style="display: block; width: 100%; aspect-ratio: 16 / 9; margin: 0 0 1.2em; border: 0; border-radius: 4px;"></iframe>

**[Get the free starter kit](https://drive.google.com/file/d/1POq6_We8UOcd7gKpg5ASx3flK2Wtd0Sz/view?usp=sharing).** It has blank versions of my files and the text you give Claude. Unzip it and open START HERE.

*This is my personal workflow, not medical or coaching advice. Pick a routine that fits you.*

## What I use

- **Claude Duet.** It needs a paid Claude plan. As of December 31, 2026, it isn't available in the UK, Switzerland or the EEA, so check [Claude's help page](https://support.claude.com/en/articles/17631495-get-started-with-claude-duet) first.
- **Google Drive**, where all the files live.
- **Apple Watch and Strava.** These are optional.

If you can't get Duet, you can do something very similar with a regular Claude project. That's how I started. My files were on my laptop back then, so if it was off while I was at the gym, I couldn't get my workout. That's when I moved everything to Google Drive.

## Step 1: Give it one place for your files

In Duet, I have one channel called Fitness, with Google Drive connected. In Drive, I have one folder:

```
Personal Trainer/
  PT Program Files/
    Current Working Weights
    Exercise Library
  Workouts/
    2026/
      12/
```

**PT Program Files** tells Claude how I want to train. **Workouts** is what actually happened, with one file per workout, sorted by year and month.

The Exercise Library is where I tag each exercise:

| Tag | What it means |
| --- | --- |
| YES | Happy to do it |
| SUB | I'd rather substitute it if possible |
| NO | I don't have the equipment, I'm injured, or I don't like it |

If you train in your garage, list the equipment you have there and it can stick to that.

Current Working Weights is where it looks for my starting point. Put in your own numbers, and it updates them as you give it feedback.

## Step 2: Teach it your rules

Duet uses skills, which are the instructions I want it to follow every time. Mine covers my split, how much time I have, what to cut when I'm short on time, and when to change weights.

You don't have to write it yourself. Tell Claude how you want to train and ask it to turn that into a skill.

When your training changes, change the skill. Duet kept giving me landmine rows on back days and I was getting tired of them, so I told it to update the skill and rotate in a different compound movement each time. It did.

## Step 3: Schedule the workout

I asked it to post my workout every day at 5:45 a.m. It loads the skill, checks my weights in Google Drive, reads my recent workouts and picks that day's session.

This is the version in the starter kit. Fill in your time and paste it into your channel:

> Every day at [time] in [time zone], post today's workout in this channel.
>
> Use my personal-trainer skill. Read my live weights, my last few workouts and, if it's connected, Strava. Pick the next session using my rules. List each exercise with sets, reps, weight and effort. Keep it short.
>
> If today's workout is already posted, don't post it again. If something is missing, say what. Never mark a workout as done until I tell you how it went.

What it posts is just a starting point. If you don't like something, change it. If it keeps coming up, tell it, and it can update the skill or the files.

## Step 4: Send a voice note

I used to update everything in Google Drive by hand. It got tedious, and it maybe even made me less motivated to go to the gym. Now I send a voice note as I walk out.

I rate the workout from 1 to 10, then go through the sets, reps, weight and how hard it felt. For a leg day, it could sound like this:

> Yes, I did 215 for three sets as prescribed. I felt strong, but they did feel heavy. I used the squat machine instead of the leg press because my back was feeling a little bit sore. And instead of Romanian deadlift at 12 reps, I did them at 10 because they were very heavy. Overall, I rate the workout a 9 out of 10.

## Step 5: Let it update your files

Claude takes that voice note and saves the workout as its own file: the type of workout, the exercises, what I actually did, some session notes and the targets for next time.

If I want to know what I did on a specific day, I just open that file.

## Step 6: Adjust the next weight

Those targets carry into the next workout. After one chest day, it noted that I want to bench 200 pounds next.

The skill in the starter kit tells Claude to show you the old weight, the new weight and why, then wait for your yes before it changes anything.

## What I added later

**Apple Watch and Strava.** I track every gym session on my watch, and it syncs to Strava. Strava has a connector for Claude, so it can also see how long I trained and what my heart rate was doing.

**Monthly body scans.** My gym has an InBody machine. I upload a scan every month, and a scheduled task reminds me to do it.

## Make it your own

This is a starting point, and there are many ways to do it. If your routine looks nothing like mine, that's totally fine. Put yours in and change whatever you want.

If you build one, tell me what you're training for in the [comments on the video](https://www.youtube.com/watch?v=XWXvjvq1LBA).
