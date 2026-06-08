# The Drilling Room — Customs Broker License Exam (CBLE) Practice

An open, offline-friendly study tool for the U.S. Customs Broker License Exam, built from **400 real questions** spanning the five sittings from **May 2024 through April 2026**. Every question is tagged by topic, scored only when you don't peek, and linked straight to the regulation it tests.

**Live:** `https://kaizoku-ronin.github.io/cble-drilling-room/` _(goes live once you enable Pages)_

> Independent, unofficial study aid. Not affiliated with or endorsed by U.S. Customs and Border Protection.

---

## Why it exists

The CBLE is **open-book**, so passing is less about memorizing text and more about two skills: recognizing what a question is *actually* testing, and knowing exactly where to flip to find the answer fast. This tool drills both — practice by subject, then read the cited authority on the spot.

## Features

- **400 questions, 5 exams** — filter by topic, exam, or keyword, or shuffle.
- **Honest scoring** — revealing the answer marks a question "reviewed, not scored," so your accuracy reflects what you actually knew without help.
- **Read the authority** — each citation opens the exact section on the official source: 19 CFR &rarr; eCFR, HTS &rarr; USITC, U.S.C. &rarr; Cornell LII. Always the current edition in force, which matters when the CFR and Chapter 99 shift between sittings.
- **Scoreboard** — accuracy by topic, counting un-hinted answers only.
- **Study report** — collects the regulations behind every question you missed or hinted into a personalized reading list you can print or save as PDF.
- **Private by design** — progress is stored only in your own browser, on your own device. Nothing is uploaded anywhere.
- **7 figure-dependent questions** (whose answer choices are images or forms printed in the exam booklet) are flagged "needs printed exam," hidden by default, and excluded from scoring so they can't skew a topic's accuracy.

## How to use

1. Open the live link, or just open `index.html` locally — no server needed.
2. Pick a topic and answer. Selecting an option locks it in and scores it.
3. Stuck? **Reveal answer** shows the key, but that question won't be scored.
4. Hit **Read the authority** to open the cited regulation.
5. Check the **Scoreboard** and **Study Report** tabs to see where to focus next.

## Topic coverage

Questions are tagged across ~25 categories. The largest buckets, which is where the points concentrate:

| Topic | Share of exam |
|---|---|
| HTS classification (GRI, Section/Chapter notes) | ~22% |
| Broker licensing & conduct (19 CFR Part 111) | ~13% |
| Entry of merchandise (141/142/143) | ~9% |
| Valuation & appraisement (152) | ~7% |
| Drawback, ACE filing, PGA, warehouse, marking, FTAs, bonds, AD/CVD, protests, and more | remainder |

## Host it yourself (GitHub Pages)

1. Put `index.html` at the root of a **public** repository.
2. **Settings &rarr; Pages &rarr; Build and deployment &rarr; Source: Deploy from a branch &rarr; `main` &rarr; `/ (root)` &rarr; Save.**
3. It builds in a minute or two and goes live at `https://<username>.github.io/<repo>/`.

No build step and no install — the only external dependency is Google Fonts, loaded from a CDN.

## Content & license

- **Code, interface, topic tagging, and citation logic:** &copy; 2026 Roger Tano, released under the [MIT License](LICENSE).
- **Exam questions and answer keys:** works of the U.S. federal government (CBP), in the public domain under 17 U.S.C. &sect; 105, reproduced and reorganized here for study.

## Disclaimer

This is an independent study aid, not legal advice and not an official CBP product. Always verify any regulation against the current official text before relying on it — on the exam and in practice.

---

Built by Roger Tano.
