# CI Pipeline: Interview Guide

Pipeline file: [`.github/workflows/playwright.yml`](../.github/workflows/playwright.yml) (GitHub Actions)

---

## Section 1: Explaining the pipeline in 5 minutes

### The one-line summary (start with this)

> "My CI pipeline runs on GitHub Actions. It runs smoke tests on every push and PR, the full regression on all three browsers every night, runs UI and API tests in parallel shards, and publishes one combined Allure report to GitHub Pages."

### The 5-minute talk track

| Time | Topic | What to say |
|---|---|---|
| 0:00–0:30 | **Overview** | Tool (GitHub Actions), what it tests (OrangeHRM UI and Restful Booker API), and the end result (one Allure report on GitHub Pages). |
| 0:30–1:15 | **1. Triggers** | Four triggers, each with its own test scope (table below). |
| 1:15–2:00 | **2. Quality gates** | Lint and TypeScript type check run before any test, so a bad commit fails in seconds. |
| 2:00–3:00 | **3. Speed** | Matrix and sharding, caching, and cancelling outdated runs. |
| 3:00–4:00 | **4. Reporting** | Artifacts for debugging, merged Allure results, Allure history trends, deploy to GitHub Pages. |
| 4:00–4:45 | **5. Security & reliability** | Encrypted secrets, least-privilege token, retries, timeouts, `forbidOnly`. |
| 4:45–5:00 | **Close with a challenge you solved** | Pick one story from the "Problems I solved" section below. |

### Feature 1: Smart triggers (*when* it runs)

| Trigger | What runs | Why |
|---|---|---|
| `push` to `main` | `@SMOKE` tests, UI on Chromium | Fast feedback on every change |
| `pull_request` to `main` | `@SMOKE` tests, UI on Chromium | Block broken code before merge |
| `schedule` (nightly, 11:37 PM IST) | **Every** test, UI on Chromium, Firefox and WebKit | Full regression without slowing developers |
| `workflow_dispatch` (manual) | Browser and tag/text you pick | Re-run one area on demand |

- A single `GREP` environment variable selects the tests: `@SMOKE` for push and PR, the manual input otherwise, empty (meaning everything) at night.
- The cron is at minute 07, not 00. GitHub's scheduler is busiest at the top of the hour, so an odd minute starts more reliably.

### Feature 2: Quality gates (*what* it checks first)

- `npm run lint` (ESLint with the Playwright plugin) catches code-style problems and Playwright misuse, such as a missing `await`.
- `npx tsc --noEmit` catches TypeScript type errors without building anything.
- Both run **before** the browser install and the tests, so the pipeline fails fast and cheaply.
- `forbidOnly` in CI: a `test.only` committed by mistake fails the run instead of silently skipping every other test.

### Feature 3: Speed (*how* it stays fast)

- **Matrix:** the UI job runs once per browser (1 browser for push/PR, 3 at night).
- **Sharding:** UI tests are split into **3 shards** per browser and API tests into **6 shards**, all running in parallel. A nightly run means 9 UI jobs and 6 API jobs at the same time.
- **Parallel suites:** the UI and API jobs don't depend on each other, so they run side by side.
- **Workers:** 3 workers inside each shard (`fullyParallel: true`).
- **Caching:** `node_modules` is cached by OS, Node version and `package-lock.json` hash, and Playwright browsers by OS, Playwright version and browser. On a cache hit, `npm ci` and the browser download are skipped.
- **Only what's needed:** each job installs only its own browser (`npx playwright install --with-deps chromium`), and API jobs install no browser at all.
- **Concurrency:** a new push cancels the older run still in progress on the same branch. The event name is part of the concurrency group, so a push never cancels the nightly run.

### Feature 4: Reporting (*what* you get)

- **Debug artifacts:** traces (`on-first-retry`), screenshots (`only-on-failure`) and videos (`retain-on-failure`) from every UI shard, kept for 14 days.
- **Merge job:** downloads the Allure results from all UI and API shards into one folder. This works because every Allure result file has a unique name.
- **History:** before generating the report, the pipeline downloads the history files from the live report, so the trend charts cover many runs, not just one.
- **GitHub Pages:** `build-allure` generates the report and uploads it, then `deploy-allure` publishes it. The report link appears on the run page.
- **Runs even when tests fail:** `if: ${{ !cancelled() }}` keeps the reporting jobs running when tests fail, which is exactly when the report matters most.
- **Never from a PR:** only `main` (push, nightly or manual) publishes to Pages.

### Feature 5: Security & reliability (*how* it stays safe)

- **Secrets:** URLs and credentials live in GitHub Secrets. The username and password are additionally **AES-encrypted**, and the tests decrypt them at runtime with `SECRET_KEY`.
- **Least-privilege token:** the workflow default is `contents: read`. Only the deploy job gets `pages: write` and `id-token: write`.
- **Environments:** `ENV_NAME=SIT` loads `env-files/.env.SIT`, so the same tests can target another environment by changing one variable.
- **Retries:** 2 retries in CI only, so flaky tests are visible as "flaky" in the report instead of failing the build outright.
- **Timeouts:** 10 minutes for smoke, 45 minutes for the nightly UI run, so a hung job can't eat CI minutes.
- **`fail-fast: false`:** every shard finishes even if one fails, so you see **all** failures in one run.
- **Pages deploy concurrency:** deploys never overlap and never get cancelled halfway.

### Problems I solved (use one to close)

1. **Pages deploy failed with "No artifacts named github-pages".** The upload and deploy were in one job, and GitHub's artifact API hadn't caught up yet when the deploy looked for the artifact. Fix: split them into separate `build-allure` and `deploy-allure` jobs. As a bonus, "Re-run failed jobs" became safe, because it no longer uploads a duplicate artifact.
2. **`$PROJECT` variable not set on the Windows runner.** Windows runners use PowerShell by default, and my steps were written in bash syntax. Fix: `defaults: run: shell: bash` on the job, which works the same on Windows, Linux and macOS.
3. **Slow installs on every run.** Fix: cached `node_modules` and the Playwright browsers, with cache keys that change automatically when dependencies or the Playwright version change.

---

## Section 2: How to remember it and handle cross-questions

### Memory trick: the 5 questions

Every pipeline answers five questions. Remember the sentence:

> **"We Check Fast, Report Safely."**

| Word | Question | Feature | Keywords to say |
|---|---|---|---|
| **W**e | **W**hen does it run? | Triggers | push, PR, nightly, manual, `@SMOKE`, grep |
| **C**heck | What does it **c**heck first? | Quality gates | lint, type check, `forbidOnly`, fail fast |
| **F**ast | How is it **f**ast? | Speed | matrix, sharding 3+6, workers, caching, cancel old runs |
| **R**eport | What do I get (**r**eport)? | Reporting | artifacts, merge, Allure history, GitHub Pages |
| **S**afely | How is it **s**afe? | Security & reliability | encrypted secrets, least privilege, retries, timeouts |

Visualise it as the **job flow** left to right:

```
 Trigger ──► ui-tests (browser × 3 shards) ─┐
         └─► api-tests (6 shards) ──────────┴─► merge-reports ─► build-allure ─► deploy-allure ─► GitHub Pages
```

If you can draw this from memory, you can explain the whole pipeline.

### Answer formula for any cross-question: **W-W-H-T**

1. **What** is it? (one line)
2. **Why** did I use it? (the problem it solves)
3. **How** is it done in my pipeline? (a concrete detail: a number, a file, a keyword)
4. **Trade-off**: what's the cost or limit? (this shows experience)

Example: *"Why sharding?"*
> **What:** sharding splits the test suite across several machines. **Why:** the full suite is too slow on one machine. **How:** UI runs in 3 shards per browser and API in 6, using `--shard=1/3` from the matrix. **Trade-off:** each shard repeats setup (checkout, install), so beyond a certain point more shards don't help. That's also why I added caching.

### Likely cross-questions, by feature

#### 1. Triggers

| Question | Answer approach |
|---|---|
| Why not run all tests on every push? | Feedback time. Smoke takes minutes, full regression takes much longer. Developers need fast feedback; nightly catches the rest. |
| How do you pick smoke tests? | Tagged `@SMOKE` in the test title, selected with `--grep "@SMOKE"`. Critical user journeys only: login, main flows. |
| Why is the cron at an odd minute? | GitHub's scheduler is overloaded on the hour, and runs can be delayed or dropped. |
| What timezone is cron in? | UTC. `07 18 * * *` is 18:07 UTC = 11:37 PM IST. |
| How do you run one test manually? | Actions tab → Run workflow → choose browser and grep text. |

#### 2. Quality gates

| Question | Answer approach |
|---|---|
| Why lint in a test pipeline? | It catches mistakes such as a missing `await`, which cause flaky tests, before any test runs. |
| Why `tsc --noEmit`? | Playwright runs TypeScript without fully type-checking it, so a type error could slip through. `--noEmit` checks only, without building. |
| What is `forbidOnly`? | It fails the run if a `test.only` was committed, which would otherwise skip every other test silently. |

#### 3. Speed

| Question | Answer approach |
|---|---|
| Matrix vs sharding? | Matrix = run the **same** tests in different setups (browsers). Sharding = split **different** tests across machines. I use both. |
| Workers vs shards? | Workers = parallel processes on **one** machine. Shards = **separate** machines. |
| Why 6 API shards but 3 UI? | API tests need no browser, so each shard is cheap to start. UI shards each install a browser, so more of them adds more setup overhead. |
| How does caching work? | `actions/cache` restores a folder when the **key** matches. The key includes a hash of `package-lock.json` and the Playwright version, so it changes automatically when dependencies change. |
| Does Playwright recommend caching browsers? | Not officially. Restoring can take as long as downloading. I measured it, and it's worth it on Windows, where downloads are slower. *(Honest trade-off answers score well.)* |
| What does `concurrency` do? | Cancels an older run on the same branch when a new one starts, saving minutes. The event name in the group keeps a push from cancelling the nightly run. |

#### 4. Reporting

| Question | Answer approach |
|---|---|
| Why Allure and not the HTML reporter? | Allure merges results from many shards and suites into one report, and keeps history trends across runs. |
| How do you merge shard results? | Each shard uploads `allure-results` as an artifact. The merge job downloads them all into one folder with `merge-multiple: true`. File names are unique, so nothing overwrites. |
| How do trends work across runs? | Before generating, the pipeline downloads `history/*.json` from the live Pages site into `allure-results/history`. |
| Why `!cancelled()` and not `always()`? | `always()` also runs after a manual cancel. `!cancelled()` runs on success **and** failure, but respects a cancel. |
| How do you debug a CI failure? | Download the trace artifact → `npx playwright show-trace trace.zip`, or check the screenshot and video in the Allure report. |
| Why split build and deploy? | `deploy-pages` couldn't find an artifact uploaded in the same job (an API timing issue). Separate jobs fix the race, and re-running only the deploy is safe. |

#### 5. Security & reliability

| Question | Answer approach |
|---|---|
| How do you handle credentials? | GitHub Secrets, never in code. The username and password are also AES-encrypted, so even a leaked secret value is useless without the key. |
| What is least privilege here? | The default token is read-only. Only the deploy job gets `pages: write` and `id-token: write` (OIDC proves the deploy came from this workflow). |
| Are secrets available in PRs from forks? | No. GitHub doesn't pass secrets to workflows triggered by forked PRs, for safety. |
| Don't retries hide flaky tests? | Retries keep the build usable, but Allure marks retried-then-passed tests as **flaky**, so they stay visible and get fixed. Traces are recorded on the first retry for debugging. |
| Why `fail-fast: false`? | Without it, one failing shard cancels the others, and you'd see only some of the failures. |
| Why different timeouts? | Smoke should finish in minutes, so 10 minutes catches hangs early. Nightly runs 3 browsers, so it needs 45. |
| How do you run against another environment? | Change `ENV_NAME` (for example `SIT` → `UAT`). The config loads the matching `.env` file. |

### General questions to prepare

| Question | Answer approach |
|---|---|
| CI vs CD? | CI = build and test on every change. CD = automatically deploy. My pipeline does CI for tests, plus a CD-style step that publishes the report. |
| Why GitHub Actions over Jenkins? | Built into the repo, no server to maintain, free minutes, YAML in version control. Jenkins suits complex on-premises setups. |
| What would you improve next? | Slack/Teams notification on nightly failure, `--only-changed` to run tests related to the PR's changes, dynamic shard count based on suite size. |
| What happens if the site under test is down? | Tests fail, retries fail too. The Allure report shows failures clustered in one category, which points to the environment, not the code. |

### Last-minute checklist before the interview

- [ ] Say the one-line summary out loud.
- [ ] Draw the job-flow diagram from memory.
- [ ] Recall **"We Check Fast, Report Safely"** and one keyword per word.
- [ ] Know the numbers: **3** UI shards, **6** API shards, **3** browsers at night, **2** retries, **3** workers, **14**-day artifacts, **10/45**-minute timeouts.
- [ ] Have one "problem I solved" story ready, told with W-W-H-T.
