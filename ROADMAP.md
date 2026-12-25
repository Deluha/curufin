# Curufin roadmap

*Precision forged. Zero waste.*

Curufin is an optimizing compiler for SQL data pipelines. You point it at a dbt project and lock the outputs you have promised to keep. It removes what those promises don't need, rewrites the rest, checks that the promised outputs are unchanged, and exports a lean result.

**Status, December 2026:** planning only. No code exists yet. Start with milestone 0.

## Who it is for

Data engineers who own a pipeline that has grown for years, and who want control over it rather than hand-holding.

Existing tools draw lineage, run pipelines in order, or report what a change would break. We found none that rewrites a whole pipeline against a contract. The nearest is a [CMU student project](https://15799.courses.cs.cmu.edu/spring2025/files/final/dbt-multiquery-opt.pdf) that moves filters across dbt models.

## Rules that don't bend

1. **Nothing is silent.** Every cut has a reason, a diff and a stated level of evidence.
2. **Nothing in the user's project changes without `--apply`.** Output goes to a separate directory.
3. **When unsure, leave it alone.** A model Curufin can't fully understand is kept unchanged, along with everything it reads.
4. **Evidence is never called proof.** See the levels below.
5. **No network calls and no telemetry.**

### Levels of evidence

| Level | Meaning |
|---|---|
| `by-rule` | The rewrite's written safety conditions were all met. As trustworthy as the rule and its code. |
| `compared` | Old and new outputs matched, row for row, on a named dataset. Says nothing about other data. |
| `unverified` | Neither. Shown as a suggestion, never applied. |

`curufin forge --strict` requires both `by-rule` and `compared` for everything it changes, and exits with an error if any promised output differs.

## Commands

| Command | What it does |
|---|---|
| `curufin inspect` | Reads a project and reports its models, columns, waste, and anything it couldn't understand |
| `curufin oath init`, `lock`, `check`, `amend` | Creates, locks, checks and deliberately changes the contract |
| `curufin forge [--strict]` | Writes the lean pipeline to a separate directory |
| `curufin forge --crafty` | Also looks for faster routes to the same output; reports them and changes nothing without `--apply` |
| `curufin assay` | Runs the old and new pipelines and compares their promised outputs |
| `curufin lineage` | Opens the keyboard-driven graph |

Every command supports `--json` and has documented exit codes.

### The Oath

A readable `oath.toml`, plus a lock file that detects unapproved edits. For each promised output it records:

- columns and types
- the key, if there is one
- any allowed rounding difference (sums of floating-point numbers can vary between runs)
- who uses it

`oath init` drafts it from dbt's exposures and contracts, or from the final tables if there are none. The user must review the draft: **a dashboard nobody listed looks exactly like dead code.**

## What we learned before starting

These results come from a throwaway Python prototype that is not in this repository.

| Pipeline | Models | Columns | Promised outputs |
|---|---|---|---|
| dbt's `jaffle-shop`, all final tables promised | 12 → 12 | 85 → 85 | not compared |
| Same, only `orders` and `customers` promised | 12 → 8 | 85 → 54 | identical (61,948 and 935 rows) |
| Synthetic pipeline, bloated on purpose | 6 → 5 | 50 → 16 | identical; 10.66 s → 0.38 s |

A thirteenth `jaffle-shop` model, a date table, was skipped because the prototype couldn't expand its template. **We don't yet know how much waste real projects contain.** Milestone 2 answers that.

### Rewrites that look safe and aren't

Each of these changed the result, or whether the query failed, in DuckDB. They are the first regression tests.

| Tempting rewrite | Why it breaks |
|---|---|
| Drop an unused column under `DISTINCT` | More rows become duplicates and vanish |
| Drop an unused column under `UNION` | Same |
| Drop an unused column with `GROUP BY ALL` | The grouping changes |
| Drop a column with `GROUP BY 1, 2` | The numbers now point at other columns |
| Drop a join whose columns are unused | The join may have multiplied or removed rows |
| Drop an unused `unnest` column | It was multiplying rows |
| Move a filter below a window function | Ranks and row numbers change |
| Move a filter to the optional side of a `LEFT JOIN` | Rows that should disappear come back |
| Drop an unused column that can raise an error | A build that used to fail now succeeds; must be reported |

## Technical decisions

| Decision | Choice | Reason |
|---|---|---|
| Language | Rust | Fast, and ships as one file |
| SQL parser | `polyglot-sql`, behind our own interface | Handled all 22 test queries. `sqlparser` handled 20, failing on DuckDB's `ASOF JOIN` and `PIVOT` |
| Rewrite rules | Our own | The parser library includes optimizer passes, but ours need explicit safety conditions |
| First engine | DuckDB | Runs locally, so every rewrite can be tested without a warehouse |
| Project input | `manifest.json` with compiled SQL | dbt has already expanded the templates. dbt v2 [still writes the v12 format](https://docs.getdbt.com/docs/dbt-versions/dbt-upgrade/upgrading-to-v2) used by v1.8 to v1.11 |
| Terminal UI | `ratatui` | Widely used |

**Consequence of using compiled SQL:** Curufin sees a project after its templates are expanded, for one environment. It can export a new plain-SQL pipeline, but it can't always translate a change back into the original templates. Editing the original files comes after version 0.1.

**Kept unchanged at first:** Python models, incremental models, snapshots, models with hooks, and models using random or current-time functions.

### Layout

| Crate | Responsibility |
|---|---|
| `curufin-core` | Pipeline graph, column lineage, rewrite rules. No file or database access |
| `curufin-dbt` | Reads dbt projects |
| `curufin-oath` | Contract, lock and checks |
| `curufin-duckdb` | Runs pipelines and compares outputs |
| `curufin-cli` | Commands, reports and terminal UI |

## Milestones

Most are sized for one dev session; 1, 5 and 7 may take two. Each is done only when its checks pass in CI.

### 0. Foundation
- Set up the workspace, formatting, linting and CI.
- Add `inspect`, listing models and dependencies from a manifest.
- Add a small dbt project of our own as a fixture, with its compiled manifest committed.

**Done when:** `inspect` lists every model and dependency in the fixture, and malformed input gives a clear error instead of a crash.

### 1. Column lineage
- Resolve every column to its sources through CTEs, `SELECT *`, joins, unions and subqueries.
- Track columns used only in filters, joins, grouping or ordering, not just selected ones.
- Mark anything unresolved as opaque, with the reason.

**Done when:** lineage matches hand-written answers for the fixture and every query in the table above, and no unresolved column is ever reported as dead.

### 2. Reality check: go or no-go
Run `inspect` on at least three large public dbt projects. Candidates are GitLab's data project, `dbt-synthea` and Make Open Data; check their size, licence and ability to compile first. No rewriting is needed, so projects for other databases still count.

**Go if**, in at least two of the three:
- 90% or more of models are fully understood, and
- 20% or more of columns, or 10% or more of models, are not needed by a reasonable contract.

These thresholds are our judgement. Fix them, and each project's contract, before looking at results, then publish the results either way.

**If it fails on understanding:** return to milestone 1. **If it fails on waste:** stop and rethink. The likely fallback is a smaller tool built around lineage and the Oath.

### 3. The Oath
- Add `oath init`, `lock`, `check` and `amend`.

**Done when:** renaming, removing or retyping a promised column fails `check`, unrelated changes pass, and only `amend` can change a locked promise.

### 4. Assay
Built before any rewriting, so no rule ever exists without a way to catch it.
- Run two pipelines in isolated DuckDB schemas and compare promised outputs, counting duplicates and nulls correctly.
- Generate small random pipelines and awkward data: nulls, duplicates, ties and empty tables.

**Done when:** it catches all nine unsafe rewrites and reports no difference when a pipeline is compared with itself.

### 5. Forge
- Remove unneeded models and columns, with written safety conditions for each rule.
- Export the new pipeline, a diff, and a report giving the reason and evidence for every cut.
- List dbt tests that no longer apply because their column or model is gone.

**Done when:** at least 10,000 generated pipelines show no difference in promised outputs, none of the nine unsafe rewrites is applied, and running `forge` on its own output changes nothing.

### 6. Version 0.1
- Publish Linux, macOS and Windows builds.
- Write the README, including the milestone 2 results and known limits.
- Ask three or more outside engineers to run it on their own projects.

**Done when:** someone new gets from install to a first `inspect` report in under five minutes.

### 7. Crafty mode
- Add filter movement across models, merging of repeated work, and better choices of what to store as a table.
- Measure before and after; report slower results as plainly as faster ones.

**Done when:** every suggestion has a repeated timing and a level of evidence, and default runs change nothing.

### 8. Lineage view
- Show the graph with live, dead and slow paths, plus panels for the diff, timings and a column's full ancestry.
- Handle large graphs by focusing on a neighbourhood instead of drawing everything.

**Done when:** a 1,000-model project stays responsive, every action works from the keyboard, and it is readable without colour.

### 9. Artifact forging
- Export one executable containing the pipeline and DuckDB, with its Oath and a build manifest.

**Done when:** it runs on a clean machine with nothing installed, and refuses to run if the source tables don't match what it was built for.

### Later
- Edit original dbt files where the change maps back exactly.
- Support incremental models, then Postgres and one cloud warehouse.
- **Celebrimbor:** plugins and team features. Starts only once people use Curufin and ask to extend it.

## Look and feel

Dense, quiet and exact. No mascots, no confirmation pop-ups, no gradients. Starting palette:

| Role | Colour |
|---|---|
| Obsidian: background | `#0B0D10` |
| Graphite: panels | `#1A1E23` |
| White: main text | `#F4F6F8` |
| Forged silver: secondary text, lines | `#A9B2BC` |
| Burnt gold: active paths, warnings | `#CC8A2E` |
| Ember crimson: cuts, failures | `#E5484D` |

- Gold and crimson are for thin accents only. Meaning never depends on colour alone, and `NO_COLOR` is respected.
- Monospace for code, queries and logs. A slightly narrow geometric sans-serif for headings on the website and docs.
- **Mark:** an anvil, blade tip or faceted jewel made from flat interlocking shapes, legible at 16 pixels. To be designed for version 0.1.

## Risks

| Risk | Response |
|---|---|
| Real projects contain little waste | Milestone 2 tests this before the expensive work |
| A wrong rewrite destroys trust | Comparison tool first, written conditions, generated tests, untouched when unsure |
| Something unlisted still uses a "dead" table | Reviewed Oath, clear warning, separate output |
| `polyglot-sql` is young and changes quickly | Pin the version, keep it behind our interface, test every query after a round trip |
| dbt adds this itself | dbt v2 already analyses SQL in Rust. Stay focused on contracts, rewriting and evidence |
| Slow builds: the parser alone took about 2 minutes from scratch on 4 cores | Cache dependencies in CI; link a prebuilt DuckDB during development |
| Name taken or contested | `curufin` was free on crates.io, PyPI and npm in December 2026. The name comes from Tolkien, so check trademarks before any commercial use |

## Starting a dev session

1. Read this file and pick the first unfinished milestone.
2. Write its "done when" checks as failing tests first.
3. Finish, tick it below, and record any changed decision in this file.

- [ ] 0. Foundation
- [ ] 1. Column lineage
- [ ] 2. Reality check
- [ ] 3. The Oath
- [ ] 4. Assay
- [ ] 5. Forge
- [ ] 6. Version 0.1
- [ ] 7. Crafty mode
- [ ] 8. Lineage view
- [ ] 9. Artifact forging
