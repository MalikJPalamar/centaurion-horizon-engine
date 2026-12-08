# Centaurion Horizon Engine: initial product requirements

**Status:** proposal. No runtime capability or evaluation result is claimed.

## Goal and scope

Help one analyst turn a weekly stream of public research metadata into a reviewable evidence trail. Begin with one question, one automated source (OpenAlex), and one PostgreSQL database. Manual public links may be proposed without expanding automated coverage. Keep the prototype standalone. Data and API access for other systems come later.

Success means a reviewer can trace an observation, accept or reject a proposed signal, and explain why a cluster changed over time. Do not equate higher intake volume with trend acceleration.

## First workflow

1. Run a bounded, versioned [OpenAlex metadata query](https://help.openalex.org/api/) covering 30 days and cap capture at 20 candidates per run. Log query version, time window, source scope, cap, status and returned count. A manual capture uses the same evidence fields without affecting automated-lane coverage.
2. Normalize DOI, stable source ID or canonical URL. Store content hashes, capture time, publication and event dates when known, reuse constraints and extractor version. Retain sightings and versions, and never treat syndicated reports as independent evidence.
3. Review proposed signals against CIPHER (contradiction, inflection, practice, hack, extreme or rarity). Require a rationale, evidence pointer, possible consequence, disconfirming evidence and the ability to abstain. Follow the [Future Today Institute forecasting funnel](https://www.amic.media/media/files/file_352_3239.pdf#page=9) from framing and scanning through pattern and trend-candidate review; leave scenarios and backcasting to later work.
4. Compare candidates with relevant evidence across the last 90 days. Propose a cluster only when at least two independent signals share a mechanism. Retain stable IDs with reviewed split and merge decisions. Display unique evidence, independent sources and comparable coverage rather than counting repeated sightings as adoption.

## Data and infrastructure

Use local or private PostgreSQL with `sources`, `scan_runs`, `documents`, `observations`, `signals`, `reviews`, `clusters` and `cluster_memberships`. Use transactional writes and unique constraints so retries are idempotent. Separate the ingestion role from the review role. Keep raw source attribution and review decisions; keyword/vector/graph structures are rebuildable views.

Start with PostgreSQL full-text search. Compare hybrid ranking against this baseline before adding [pgvector](https://github.com/pgvector/pgvector). Add [Apache AGE](https://age.apache.org/) only if a real query benefits from multi-hop traversal. Limit the first CLI to scan dry-run, scan, review and weekly report. Schedule an agent or runner only after manual execution and failure reporting work. Do not require paid models, publishing or access to internal business data.

## System validation

- Replaying the same batch creates no duplicate evidence, signal or cluster member. A changed document produces a version. Two sightings of a vendor feature still count as one evidence unit.
- A complete search with zero hits differs from a complete 50-hit search capped at 20. A response with 12 rows and [`meta.timed_out: true`](https://help.openalex.org/api/searching/#when-a-search-runs-out-of-time) is incomplete. It may yield provisional candidates, but excludes the run's count and rows from comparable coverage metrics. A network failure is distinct from both a timeout and a true zero.
- In a **fictional** example, a lane rises from 200 to 260 observations (+30%) while a newly added lane has 70 observations. Report +30% for the comparable lane, not growth across both. Never impute an unknown publication date from capture time.
- On 30 held-out, human-labelled examples, target at least 80% precision among the top 20 proposed signals. Measure matching precision in the top five, cluster purity, incorrect merges and review time, reporting sample size and uncertainty. Compare lexical and hybrid methods using the same fixed fixture. These are acceptance targets, not observed results.

## Roadmap

1. **Sprint 1:** disposable local database, migrations, synthetic tests, manual capture, one OpenAlex query, and a review queue with a seven-day view.
2. **Sprint 2:** independent-source checks, frozen relevance labels, ranking comparison and weekly cluster review. Record dated hypotheses and review dates so forecasts can later be assessed against disconfirming information.
3. **Enrichment:** screen [JRC Weak Signals](https://publications.jrc.ec.europa.eu/repository/handle/JRC140959), Future Today Strategy Group materials and open datasets for appropriate rights, versioning, coverage and useful labels. No dataset is bundled or treated as licensed solely because it is publicly readable.
4. **Integration:** accept owner-reviewed evidence from Integraph over a versioned read-only API or export. Pass reviewed signals to a separate cognitive infrastructure for decisions and experiments. Preserve provenance at every boundary; maintain a fixed baseline before Bayesian updating or other feedback methods are evaluated.
