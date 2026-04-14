# @event-calendar/core Performance Reproducer (Safari)

This repository is a reproducer for the performance issues reported in [vkurko/calendar#640](https://github.com/vkurko/calendar/issues/640).

It demonstrates significant UI lag and slow rendering in Safari when using `@event-calendar/core` with many resources, background slots, and events.

## Features

- **Interactive Controls**: Dynamically adjust the number of resources, days, bookings, and background slot steps.
- **Real-time Performance Metrics**: Displays the total count of rendered events to help identify thresholds where Safari starts to lag.
- **Zero Configuration**: Uses Vite for a fast development experience.

## How to use

1.  Clone the repository
2.  Install dependencies: `npm install`
3.  Start the development server: `npm run dev`
4.  Open the application in Safari and use the controls to increase the number of resources (e.g., 50+) or events.

## Visual Proof

To better illustrate the performance gap, here are two videos showing the issue on Apple devices:

- **Reproducer Demo**: [Watch Video](https://drive.google.com/file/d/1lyO7HUAfL-QyXmIvFpHmKNphd3yXI3Go/view?usp=sharing) - Demonstrates the lag with the current interactive controls.
- **Production App Example**: [Watch Video](https://drive.google.com/file/d/1ltArYbvbV3r6YbQZMkE_ZeJ2SV_r1uBN/view?usp=sharing) - Shows how the same issue impacts a real-world application.

## Observed Issue

In Safari, as the number of resources and background slots increases, the UI becomes extremely unresponsive during scrolling or when interacting with the calendar, while Chrome and Firefox handle the same load much more efficiently.
