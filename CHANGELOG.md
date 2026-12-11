# Changelog

## 0.3.0 (11 Dec 2026)

- Licence per website: sumi checks a signed licence file before every mode and only works on the websites the licence covers. Demo domains (example.com, .example, .test) always run.
- Each buyer gets a personal package by e-mail (Claude desktop app, Claude.ai and Claude Code in one zip). New versions and added websites come the same way, and the manage page on kodokalabs.com sends the latest version on request.
- Update notices point to the manage page instead of the Polar download.
- Fan-out stops with a clear message when the `SUMI_FANOUT_TOKEN` secret is missing, and a failed clone is reported per client instead of crashing the run (seen in the v0.2.0 release run).

## 0.2.0 (11 Dec 2026)

- Review mode checks relevance and repetition: statements the reader cannot use, plans presented as facts, FAQs no reader would ask, and core claims said more than once.
- migaki warns when a phrase appears three or more times in one text (`repeat`). Headings, link labels and comma-separated lists are exempt. Warn only, so no gate result changes.
- Write mode resolves `repeat` warnings before hand-over; audits and the review template include relevance.

## 0.1.0 (11 Dec 2026)

First release: setup and brand packs, brief, write (AKIRA), review (KANSA), site audit, publish as draft, approval log and monthly report, migaki gate with lite mode.
