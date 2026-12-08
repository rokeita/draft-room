# Draft Room

Pre-match VALORANT scouting for Cloud9 coaches. Built for the
[Cloud9 x JetBrains: Sky's The Limit Hackathon 2026](https://cloud9.devpost.com/).

## The pitch

Pick an opposing team. Get their recent agent composition, utility habits,
and economy tendencies in one screen, with the sample size behind every
number, readable in seconds before a match. One click prints the pre-match
report.

## Why this wins on the rubric

- **Technological implementation** - working, non-trivial build using JetBrains tools (JetBrains Air browser IDE + the Junie AI agent during development)
- **Design** - dark, clean, Cloud9-cyan aesthetic, instant demo with no sign-up in the judge's path, mobile responsive
- **Potential impact** - answers the question Devpost's builder emails keep asking: what decision does this help a coach make, in seconds, with evidence shown
- **Quality of the idea** - evidence chips (sample size on every stat) instead of raw leaderboards
- **Presentation** - short end-to-end demo video, phone-recorded

## Status

- [x] Category locked: 1 (VALORANT / Game Changers)
- [ ] GRID sample data pulled and profiled
- [ ] Core data pipeline: team -> computed tendencies JSON
- [ ] Single-page scouting UI
- [ ] Printable pre-match report
- [ ] Demo video + Devpost writeup + bonus case study
- [ ] Early submission by Jan 10, 2027 (hard deadline Jan 12, 7:00pm GMT)

## Stack

Static web app (vanilla JS + a compact JSON data bundle) on GitHub Pages,
so it runs anywhere, including a judge's phone. Data crunching happens at
build time, not in the browser.

---

Solo entry by [Donkor Kweku Ebenezer](https://github.com/rokeita) (@theinsightfulroyalkeita).
