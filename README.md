<!-- banner-v2.svg lives in this same repo (YADUNANDAN-SINGH/YADUNANDAN-SINGH), next to this README -->
<img src="banner-v2.svg" width="100%" alt="Yadunandan Singh — no black boxes. rebuild first, import later."/>

# Yadunandan Singh

Backend and data-performance contributor at [C2SI](https://github.com/c2siorg), preparing a GSoC 2027 proposal for [TensorMap](https://github.com/c2siorg/tensormap).

| | |
|:--|:--|
| **Merged** | [33 PRs](https://github.com/search?q=author%3AYADUNANDAN-SINGH+org%3Ac2siorg+is%3Apr+is%3Amerged&type=pullrequests) since June 2026: 6 in TensorMap, 27 in [DataLoom](https://github.com/c2siorg/dataloom), which is moving into TensorMap |
| **Issues** | [38 filed](https://github.com/search?q=author%3AYADUNANDAN-SINGH+org%3Ac2siorg+is%3Aissue&type=issues); 31 of the merged PRs fix an issue I opened |
| **Stack** | Python, FastAPI, pandas, PostgreSQL, TensorFlow/Keras, React, TypeScript, Docker |
| **Studying** | B.Tech, AI & Data Science, first year (2026–2030) |
| **Based in** | India, UTC+5:30 |
| **Contact** | [Email](mailto:yadunandansingh027@gmail.com) · [LinkedIn](https://www.linkedin.com/in/yadunandan-singh-ai-dev/) · [Portfolio](https://yadunandansingh.com/) |

## TensorMap

| PR | Problem | Result |
|:--|:--|:--|
| [#728](https://github.com/c2siorg/tensormap/pull/728) DataFrame cache | Opening a dataset made 7 panels parse the same CSV | 7 concurrent reads of a 95 MB file: **372 ms → 19 ms** warm, 7.7× less CPU cold |
| [#713](https://github.com/c2siorg/tensormap/pull/713) streamed uploads | Saving a 200 MB upload held all 200 MB in RAM | Peak memory **200 MB → 2 MB** |
| [#704](https://github.com/c2siorg/tensormap/pull/704) column list | Correlations and `describe()` were computed just to list column names | Names come from data already loaded |
| [#367](https://github.com/c2siorg/tensormap/pull/367) NaN in preview | Dataset preview returned a 500 on any CSV with empty cells | Missing values serialize as `null` |
| [#741](https://github.com/c2siorg/tensormap/pull/741) image datasets | Quality report showed "0 rows, 0 columns" for `.zip` images | One clear notice |
| [#743](https://github.com/c2siorg/tensormap/pull/743) training history | Raw loss identifiers in the table | Readable labels |

**Open:** [#804](https://github.com/c2siorg/tensormap/pull/804), text-case, date-format and duplicate-row transforms (revising after review) · [#1002](https://github.com/c2siorg/tensormap/pull/1002), GZip compression for API responses

## DataLoom

| PR | Problem | Result |
|:--|:--|:--|
| [#536](https://github.com/c2siorg/dataloom/pull/536) upload and profiling | Quality check on a 612k-row, 100 MB CSV took 155.1 s | **14.5 s** |
| [#517](https://github.com/c2siorg/dataloom/pull/517) date inference | Every read scanned every text column; 0.481 s per 1M-row column | **0.007 s**, same results |
| [#540](https://github.com/c2siorg/dataloom/pull/540) background jobs | Long pipelines timed out in the UI while the server kept writing | Job id at once, with progress and cancel |
| [#563](https://github.com/c2siorg/dataloom/pull/563) benchmark CI | Nothing caught slowdowns | 11 benchmarks; a PR fails if one gets over 50% slower |
| [#526](https://github.com/c2siorg/dataloom/pull/526) undo and redo | Undo replayed the whole log and had 3 bugs; no redo | Snapshot-based undo and redo, 32 backend tests |
| [#455](https://github.com/c2siorg/dataloom/pull/455) CI security | Lint was blocked on fork PRs | Split into a read-only job and a separate comment job |

<details>
<summary><b>All 27 merged DataLoom PRs, with details</b></summary>
<br/>

- **DataLoom [#536](https://github.com/c2siorg/dataloom/pull/536)** · *Scaling* — the upload limit was only checked after the whole body had been read (and the file was read twice, once to count and once to copy). Added a pure-ASGI middleware that counts bytes as the body streams in and answers 413 the moment it passes the budget, a single-pass `.part` → `os.replace` write so a failed upload leaves nothing behind, and sampled pre-gates in profiling. `assess_quality` on a 612k-row, 100 MB CSV: **155.1s → 14.5s**. Parts 1 and 3 of [#533](https://github.com/c2siorg/dataloom/issues/533).
- **DataLoom [#517](https://github.com/c2siorg/dataloom/pull/517)** · *Perf* — dtype inference ran on every dataset read, walking every value of every text column through regex checks: ~5 s per request on a 1M-row dataset with ten ordinary text columns. Added a seeded, one-sided sampled pre-gate that can only *reject* a column, never convert one — conversion still goes through the full path, so results are unchanged. On 1M-row columns: free text **0.481s → 0.007s**, order IDs **0.485s → 0.007s**.
- **DataLoom [#540](https://github.com/c2siorg/dataloom/pull/540)** · *Scaling* — every slow operation ran inside one HTTP request; the client gives up at 30 s, but FastAPI's threadpool keeps going. Reproduced on `main` with a 100 MB CSV and a 180-step pipeline: the UI said "Failed to apply pipeline", the server finished anyway at 36.9 s and wrote 180 change-log rows, the retry failed with a duplicate-column `400`, and a read of the same project waited 28 s behind the write lock. Runs and reverts now return `202` with a job id, run off the request path with progress tracked in a `jobs` table, and can be cancelled before anything is written. Phase 1 of 3 of [#537](https://github.com/c2siorg/dataloom/issues/537).
- **DataLoom [#563](https://github.com/c2siorg/dataloom/pull/563)** · *CI perf* — 11 benchmarks on a fixed-seed 100k-row CSV: date inference, an uncached read, five Operations, profiling, and quality assessment. A *Backend Benchmarks* check times `main` and the PR on the same runner and fails the PR if any benchmark's min time is more than 50% slower. In the normal test job the suite runs once, untimed, so it can't rot. Read-only token and no secrets — the same trust boundary as `lint.yml`.
- **DataLoom [#526](https://github.com/c2siorg/dataloom/pull/526)** · *Architecture* — undo replayed the entire change log, which caused three bugs ([#525](https://github.com/c2siorg/dataloom/issues/525)), including undo returning data the user never had; redo didn't exist. Replaced it with snapshot-based undo **and** redo: new DB model + migration, backend endpoints, a `useUndoState` hook, 32 backend tests (each bug has a regression test that fails on `main`), and a Playwright E2E spec.
- **DataLoom [#507](https://github.com/c2siorg/dataloom/pull/507)** · *Perf* — pagination only existed inside the preview branch, so every write (upload, save, undo, revert, transform, append, pipeline) returned the full dataset — ~9 MB per save on a 121k-row project. Lifted into a shared `paginate_dataframe()` helper and updated the frontend to match.
- **DataLoom [#521](https://github.com/c2siorg/dataloom/pull/521)** · *Perf* — every endpoint re-parsed the working copy from disk on every request. Added a size-bounded LRU cache validated against an `(mtime_ns, size, inode)` fingerprint — plus invalidate-on-write in a `finally` block, because a fingerprint alone can't see a same-tick, same-length rewrite (a cell edit `3 → 4`) on coarse-timestamp filesystems.
- **DataLoom [#455](https://github.com/c2siorg/dataloom/pull/455)** · *CI security* — lint was blocked on every fork PR under `pull_request_target`. Split it along the trust boundary: read-only `lint.yml` on `pull_request`, and a `lint-comment.yml` on `workflow_run` that holds the write permission. Closes the pwn-request hole instead of bypassing the guard.
- **DataLoom [#708](https://github.com/c2siorg/dataloom/pull/708)** · *Feature* — rule-based operation suggestions read straight from the column profiles, with no ML and no extra pass over the data. Part 1 of my [RFC #601](https://github.com/c2siorg/dataloom/issues/601).
- **DataLoom [#757](https://github.com/c2siorg/dataloom/pull/757)** · *Feature* — Split Column and Concatenate Columns, backend to UI. Delimiters match literally, so `.` and `|` are safe, and numeric IDs don't pick up a trailing `.0`.
- **DataLoom [#819](https://github.com/c2siorg/dataloom/pull/819)** · *Feature* — five new filter operators: does not contain, starts with, ends with, is empty, is not empty.
- **DataLoom [#747](https://github.com/c2siorg/dataloom/pull/747)** · *Feature* — a `standardizeCase` transformation, wired to the Quality view's casing fix, which previously pointed at a one-substring replace.
- **DataLoom [#751](https://github.com/c2siorg/dataloom/pull/751)** · *Feature* — a form for the outlier handling that existed only on the backend; Quality warnings open it prefilled with the flagged column.
- **DataLoom [#749](https://github.com/c2siorg/dataloom/pull/749)** · *Feature* — a Drop Missing Rows form for another backend-only operation, plus a dispatch fix for optional parameters.
- **DataLoom [#554](https://github.com/c2siorg/dataloom/pull/554)** · *Frontend perf* — rows were paginated but every column was rendered, so a 300-column CSV at 100 rows per page put 30,000 `<td>`s in the DOM. Above 50 columns, `Table` now renders only the columns in the horizontal viewport, with spacer cells for alignment and absolute indices preserved, so sort, drag-reorder and cell edits work unchanged.
- **DataLoom [#488](https://github.com/c2siorg/dataloom/pull/488)** · *Feature* — a `standardizeDates` transformation for columns with mixed date formats, wired through the transform service, the Quality view, and a new form with tests.
- **DataLoom [#410](https://github.com/c2siorg/dataloom/pull/410)** · *Data workflow* — preview-before-apply across all 12 transformation forms (GroupBy, Pivot, Melt, Sort, Cast, FillEmpty and the rest) through a shared `usePreviewSave` hook.
- **DataLoom [#383](https://github.com/c2siorg/dataloom/pull/383)** · *Data workflow* — a preview step for row-reducing transforms (Sample, Filter, Drop Duplicates). Every Apply used to permanently overwrite the working CSV, so sampling 300→100 rows and then trying 120 failed silently.
- **DataLoom [#348](https://github.com/c2siorg/dataloom/pull/348)** · *The first merge* — case-insensitive string filtering, so `=`, `!=` and `contains` stop missing "Cash" when you filter for "cash"; consistent signatures for the filter ops, plus a test.
- **DataLoom [#472](https://github.com/c2siorg/dataloom/pull/472)** — kebab menu with Edit and Delete on the Homescreen dataset cards; Edit opens a pre-filled "Edit Project" modal wired to `PATCH /projects/{id}`
- **DataLoom [#470](https://github.com/c2siorg/dataloom/pull/470)** — export charts and the correlation heatmap as images through a reusable `DownloadImageButton`, with tests
- **DataLoom [#467](https://github.com/c2siorg/dataloom/pull/467)** — reusable live password-strength meter on the sign-up, reset-password and change-password forms
- **DataLoom [#465](https://github.com/c2siorg/dataloom/pull/465)** — the `+` on the workspace tab bar opens a dropdown of the Profiling views; also fixes tooltip theming and popovers rendering under sticky table headers
- **DataLoom [#460](https://github.com/c2siorg/dataloom/pull/460)** — sun/moon theme toggle in the top navbar
- **DataLoom [#458](https://github.com/c2siorg/dataloom/pull/458)** — instant custom tooltips in `MenuNavbar`, replacing slow native ones
- **DataLoom [#453](https://github.com/c2siorg/dataloom/pull/453)** — real dark mode on the Quality tab, swapping hardcoded Tailwind light classes for semantic theme tokens
- **DataLoom [#408](https://github.com/c2siorg/dataloom/pull/408)** — hover tooltips on the toolbar icons (the first one — small on purpose)

</details>

## How I work

- **Issue first.** I describe the problem and the plan, then open the PR against it.
- **Scope before code.** I posted [RFC #601](https://github.com/c2siorg/dataloom/issues/601) and waited for the maintainer's answer. Part 1 was approved and merged as [#708](https://github.com/c2siorg/dataloom/pull/708), within the limits he set.
- **Numbers for performance claims.** Before and after timings go in the PR, with a regression test where one fits.
- **Review feedback gets fixed.** On [#728](https://github.com/c2siorg/tensormap/pull/728) the review asked for a memory limit, copying outside the lock and stricter tests. All three went in before merge.
- **I review other people's PRs.** On [#457](https://github.com/c2siorg/dataloom/pull/457) I found a race where fast page clicks could show the wrong page, and the author fixed it before merge.

## What I want to work on next

The direction for my proposal, to be settled with the maintainers:

- **Data prep inside TensorMap:** bringing over the DataLoom transforms I already know. [#804](https://github.com/c2siorg/tensormap/pull/804) is the first step.
- **Speed and memory on ordinary laptops:** peak-memory tracking in the benchmarks, with 8 GB of RAM as the target (Part 2 of [RFC #601](https://github.com/c2siorg/dataloom/issues/601), awaiting a reply).

## Other projects

- **[Neuro-Symbolic Solver](https://github.com/YADUNANDAN-SINGH/Neuro-Symbolic-Solver):** a TensorFlow CNN reads a handwritten expression and plain code does the arithmetic. FastAPI and React.
- **[Veracity](https://github.com/YADUNANDAN-SINGH/Veracity):** scores live phone calls for scams on the caller's number, voice and words. 164 tests. 2nd place, CT BuildFest 2.0; I was the team's only developer.
- **[Any Agent](https://github.com/YADUNANDAN-SINGH/Any-Agent):** a Chrome side-panel agent that runs on a local Ollama model.
- **[GlassBox](https://github.com/YADUNANDAN-SINGH/glassbox):** an SVD recommender in pure Rust, compiled to WebAssembly.

Also: 1st in Jammu & Kashmir, IndiaSkills 2026–27, Web Technologies.

**Writing:** [How to Find Your First Open Source Project in One Evening](https://medium.com/@yadunandan-ai-dev/how-to-find-your-first-open-source-project-in-one-evening-ab936a19d9dd) · [How Any Agent Works](https://medium.com/@yadunandan-ai-dev/how-any-agent-works-a-technical-deep-dive-4c8d77103f38) · [all articles]([https://yadunandansingh.com/blog/](https://yadunandansingh.com/blog/))
