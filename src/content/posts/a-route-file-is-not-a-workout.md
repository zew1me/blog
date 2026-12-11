---
title: 'A route file is not a workout'
description: 'How an uploaded GPX course turned into a phantom run in my coaching app, and why the fix was to trust the file instead of the model.'
pubDate: 2026-12-11
tags: ['agents', 'fitness', 'data-modeling']
aliases: ['courses are not activities', 'route file']
draft: true
---

My endurance coaching app takes whatever an athlete drops into the chat. Most of
the time that is a recording: a `.fit` file off a watch or bike computer, a
`.gpx` export from a ride. Sometimes it is a route someone plans to ride next
weekend.

Those are not the same thing, and for a while the app treated them as if they
were.

## The phantom run

Upload a route and the app would save it as a completed activity. Three things
went wrong at once:

- **It credited a workout that never happened.** The athlete got training load
  for a ride they had only drawn on a map.
- **It dated that workout today.** A course has no real start time, so the
  upload time stood in for one.
- **It called the ride a run.** Sport came from pace, pace needs elapsed time,
  and a course has none. The fallback was `"running"`.

The last one looks cosmetic. It isn't. Sport is a hard equality gate when the
app matches activities to planned workouts. A mislabeled activity silently
fails to match the session it belongs to, and can match one it doesn't.

## Ask the file, not the model

The tempting fix was to let the coach decide. The model reads the chat, sees
"here's the route for Saturday," and calls the upload a course.

I didn't want that. Picking the right tool is already a known weak spot for the
agent, and this question has a definite answer sitting in the file. So
classification comes from the file only. There is no override parameter for the
model to get wrong.

Each format gives different evidence, so each gets its own test:

| Format | It's a course when                                           |
| ------ | ------------------------------------------------------------ |
| GPX    | the track spans no **elapsed** time                          |
| FIT    | there's no `session`, plus a `course` message or course type |
| TCX    | there's no `Activity` anywhere, but there is a `Course`      |

## Elapsed time, not timestamps

GPX was the interesting one, because it has no course marker at all. The first
version checked whether the file had any `<time>` elements. Route builders
broke that immediately: they stamp synthetic timestamps, one on the first point
or the same instant on every point.

The rule the app uses now is simpler: a GPX file is a recording only if its
timestamps span a positive interval. That catches the common cases, a single
stamp or the same instant on every point. It is a heuristic, not a proof. A
planner that writes increasing synthetic timestamps would span an interval and
still read as a recording. An empty or waypoint-only file has no interval
either, and calling it a zero-distance course beats writing a phantom workout
dated today.

Each format also checks for recording evidence first. A ride that embeds the
course it followed is still a ride.

## What a course gets instead

A course now writes nothing to the activity log. It gets analyzed: terrain from
the route profile, and pacing from the athlete's own FTP, weight, or threshold
pace. If that data is missing, the athlete still gets the terrain, along with a
reason the pacing is unavailable. The upload never fails.

And when the file doesn't say what sport it is, the answer is `"general"`, not
a guess. The coach is told to ask.

## The pattern

The bug wasn't really about GPX. A default that sounds reasonable ("running")
and a fallback that sounds harmless ("use today") combined into data that
looked fine and was wrong.

When the input can answer the question, let it. When it can't, say so plainly
and ask. Don't make up a value that downstream code will trust.
