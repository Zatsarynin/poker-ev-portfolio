# Poker EV

**Independent desktop application for retrospective poker hand-history analysis and statistical education.**

Developed by [Dmytro Zatsatynin](https://github.com/Zatsarynin). This project started from scratch as a personal engineering effort to turn large collections of completed hands into structured, inspectable information. The portfolio highlights my software architecture and implementation; it is not an executable distribution.

## Interface gallery

**Performance dashboard** — cumulative results, all-in EV, showdown and non-showdown curves.

![Cumulative results and expected-value graph](Screenshot_4.png)

**Position analysis** — compare actual and adjusted results across tournament stages and table positions.

![Position and tournament-stage EV matrix](Screenshot_3.png)

| Tournament stages | Poker platforms |
|---|---|
| ![Stage breakdown](Screenshot_2.png) | ![Platform breakdown](Screenshot_1.png) |

Actual screenshots from the local desktop application, showing owner-approved aggregate statistics from completed hands. They demonstrate the interface, not a certified calculation audit or a promise of playing performance. Individual hand records and player identifiers are excluded.

## Problem and approach

Hand-history files from different poker platforms use different formats. Manual review makes it difficult to compare results across sessions, positions, stages and decision types. Poker EV combines ingestion, normalized local storage, calculation modules and visual analysis into one desktop workflow.

## Implemented components found in the local source

| Component | Purpose |
|---|---|
| Hand-history parser | Detect and normalize supported formats; parser implementations include PokerStars, Winamax and 888 |
| SQLite data layer | Batch insertion, tournament upserts, deduplication support, filtering and aggregate statistics |
| EV and equity modules | All-in expected-value calculations, heads-up/multiway equity and eligible-pot handling |
| Analysis workspace | Position and street statistics, action frequencies, heatmaps and filtered summaries |
| Range comparison | Compare historical actions against configured reference ranges and inspect deviations |
| Clustering | Group statistical profiles using composite metrics for retrospective review |
| ICM calculation | Tournament stack and payout equity calculations |
| Hand replay | Reconstruct completed hand action sequences and present them through a visual table and playback controls |

## Technical stack

Python · PyQt5 · SQLite · numerical and card-evaluation modules · packaged Windows desktop application.

The local source contains independent parser, database, analysis, EV, equity, ICM, range and replay modules, along with 19 test scripts. A packaged Windows executable has been retained. These are concrete implementation artifacts; the precise accuracy of each supported format and calculation still requires a fresh clean validation run before a new public release.

## Why it matters

The project demonstrates end-to-end software development: turning unstructured domain records into a normalized data model, implementing domain-specific calculations, building a visual desktop product, and constructing tests for parsing and analytical consistency. My current research extends this foundation toward independently verified learning-based decision analysis.

## Collaboration

I welcome collaboration with Python, data-engineering, desktop UI and probabilistic-modeling developers interested in offline analytics, reproducible evaluation and educational software. [Open an issue](https://github.com/Zatsarynin/poker-ev-portfolio/issues) to discuss a collaboration or visit my [GitHub profile](https://github.com/Zatsarynin).

Related projects: [GTO Studio](https://github.com/Zatsarynin/gto-studio-portfolio) · [Verifiable Learning AI](https://github.com/Zatsarynin/verifiable-learning-ai).

## Privacy and release scope

This public repository is a technical showcase containing descriptive material and owner-approved aggregate interface captures. No individual hand records, account identifiers, database files, credentials, imported reference ranges, third-party packages, binaries, or source code are published here. The documented workflow is for offline review of completed hands and study, not real-time game assistance or automated wagering.
