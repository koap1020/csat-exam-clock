# CSAT Exam Clock

A full-screen virtual clock that mirrors Korea's national English-exam timing (13:10–14:20)
on a classroom projector — giving every student the same clear, standardized test environment
at no added cost.

Built while working as an administrative assistant at an English academy, using AI (Gemini)
as a build partner. A single self-contained HTML file — no install, runs in any browser.

## Problem
Right before the national exam, students need to practice to the exact real timing.
The classroom's analog wall clock was too small for back-row students to read precisely,
and setting its hands by hand before each test wasted time and risked errors.

## What it does
- Renders a large analog clock (HTML Canvas) plus a digital elapsed timer.
- Starts at 1:10 the moment the file opens — no manual setup, removing operator error.
- Shows a fixed end time ("3교시 종료 시각: 2시 20분") so the whole room shares one official clock.
- High-contrast, bold design tuned to stay readable through projector glare from the back row.
- Start/Pause and Reset controls.

## Result
- Removed the repetitive manual clock-setup step before every test.
- Gave every student identical, clearly visible timing — a fairer exam environment.
- Upgraded the classroom at zero cost, reusing the existing PC–HDMI–projector setup.

## Tech
HTML5 · CSS3 · JavaScript (Canvas API) · Gemini (prompt engineering)

## Run it
Open `index.html` in any browser. No dependencies.
