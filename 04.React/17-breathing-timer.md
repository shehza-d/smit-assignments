# 17. Breathing Timer

**Difficulty:** Challenging  
**Estimated time:** 35–50 minutes

![assignment preview](./imgs/17-breathing-timer.png)

## Goal

Build a simple timer that guides the user through a breathing cycle.

## One breathing cycle

1. **Inhale** for 4 seconds.
2. **Hold** for 4 seconds.
3. **Exhale** for 4 seconds.
4. Repeat while the timer is running.

## What to build

- Show the current phase and its countdown.
- Start the cycle with a **Start** button.
- Make **Pause** freeze the countdown. **Start** should resume from the same second.
- Make **Reset** stop the timer and return to Inhale at 4 seconds.
- Begin each phase at 4 seconds.
- Move to the next phase immediately at zero. A full cycle should take 12 seconds.
- Prevent repeated clicks on **Start** from speeding up the timer. Clean up the timer when paused, reset or unmounted.

## Optional challenges

- Let the user change the inhale, hold, and exhale durations.
- Add a gentle visual animation that changes with each phase.
- Add a short rest phase after exhaling.

**Practise:** State, event handling, intervals or timeouts, and cleanup when a timer stops.
