# Trevel Product Design Challenge — Q1 & Q3

## Q1 — The #1 Trust Problem: Driver Cancellation

Out of all the things that can go wrong on a ride, cancellation is the one that actually breaks trust, not just patience. A late driver still shows up eventually. A bad route just costs you a few extra minutes. But a cancellation gives you nothing — no ride, no warning, no fallback — and it almost always happens at the moment you can least afford it.

That's really the core of why this is a trust problem and not an "ops metric" problem. You can have a perfectly low cancellation rate on paper and still have users who feel like the app can't be relied on, because the few times it does happen are the times that stick in someone's memory.

A few groups feel this way more than others:

People heading to the airport are the worst case. There's a hard deadline involved, so a cancel 20 minutes out isn't a hassle, it's a missed flight. Someone riding alone at night loses more than time too — they lose the comfort of a driver who was already vetted and have to gamble on whoever shows up next on a different app. And anyone who scheduled a ride hours in advance has already built their day around it actually happening, so a cancel doesn't just ruin the ride, it ruins everything they planned around it.

I think the bigger insight here is that most apps treat cancellation as something to minimize through better matching algorithms, and stop there. That's an ops fix. The actual experience of getting cancelled on — silence, then a notification, then having to start over from scratch — never gets touched. Trevel's whole pitch is reliability, so this is the one failure mode that, if left alone, directly contradicts the thing the brand is trying to promise. That's why it's the problem worth solving first.

## Q3 — One Feature to Ship Next Month: A Live Confidence Score on Active Bookings

If I had to pick just one thing, I'd build a live indicator that shows the user how solid their current booking actually is — basically closing the information gap that makes every ride feel equally risky right now, even though most of them aren't.

Right now all a user sees is a driver's name, a car, and an ETA. There's nothing telling them whether that's a strong match or one that's quietly about to fall apart. So every booking feels the same amount of uncertain, which is honestly the real source of the anxiety, not the cancellation rate itself.

The feature is a score, shown on the booking and tracking screen, that updates every so often instead of just being shown once and forgotten. It's built off stuff Trevel already tracks: the driver's recent cancel history, whether their GPS is actually live or stale, how congested the route is relative to the promised pickup time, and basic shift readiness like whether they did their pre-shift checklist.

The important part isn't the number itself, it's what happens when it drops. If the score falls below a threshold, a backup driver gets queued in the background automatically, before the user even notices anything's off. So in the worst case, what used to feel like "I got cancelled on" turns into "I got smoothly swapped to someone else."

This is also just a realistic thing to ship in a month. It doesn't need new hardware or a driver-app overhaul, it's a scoring layer on data that already exists, so a real version with even two or three signals is buildable fast. And it pays off in how trustworthy the app *feels* immediately, even before the actual cancellation numbers move, because users finally have something concrete to look at instead of nothing.

Here's a rough sketch of what the tracking screen could look like:

```
 
 │  ← Your ride                          │

 │                                       │
 │   [ map / live driver location ]     │
 │                                       │

 │  RIDE CONFIDENCE        ●  91/100    │
 │  Looking solid — no action needed    │

 │  Driver: Arjun S.        ETA 4 min   │
 │  Swift Dzire · KA-01-4521             │
 
 │           [ Call ]   [ Cancel ]      │


 If the score drops, the layout stays the
 same — only the status line changes:

 │  RIDE CONFIDENCE        ●  62/100    │
 │  Backup driver on standby, just in   │
 │  case — you don't need to do anything│
```

I kept the layout identical between the good and at-risk states on purpose. The message changes, the color changes, but nothing jumps around or pops up like an alert. The whole point of the feature is to lower anxiety, so it shouldn't introduce a new reason to feel anxious just by how it looks.
