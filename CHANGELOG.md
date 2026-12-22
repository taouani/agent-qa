# sf-agent-qa

## 2.0.0-rc.6

### Minor Changes

- 34df9e2: Agent-QA now needs Node.js 24 or later (`engines` is `>=24`, and `agent-qa doctor` fails on an older Node). CI runs on Node 24 and 26, on Ubuntu, Windows and macOS. Node 20 is past its end of life, and Node 22 reaches it in April 2027. If `node --version` shows 20 or 22, install Node 24 before you upgrade.

## 2.0.0-rc.5

### Patch Changes

- ff892a0: Security: `cross-spawn` now needs 7.1.2 or later, which fixes three Windows command and argument injection advisories (GHSA-ghv9-86vm-4v8m, GHSA-m6qr-m48x-3xhh, GHSA-w3gc-668g-rf8f). Agent-QA uses it to start the host repo's test run, type check and BDD generator. The lock file also moves `@hono/node-server` to 2.1.13 (through the MCP SDK) and `minimatch` to 11.0.21 (through ts-morph), which fixes their moderate advisories. `npm audit --omit=dev` reports no vulnerabilities again.

## 2.0.0-rc.4

### Patch Changes

- 43f071a: Breaking: `playwright.testDir` and `playwright.profile` are removed from `agent-qa.yaml`. Nothing read them: the reviewed framework profile (`agent-qa.profile.json`) says where the tests are. A config that still has them is refused with the key's name; delete the two lines. Azure DevOps is now marked untested in the docs: it hasn't run against a real org yet.

## 2.0.0-rc.3

### Minor Changes

- 10ece5c: A fresh install is quicker to get right. `agent-qa init` asks in a terminal for the Jira site (`acme` is enough) and the Xray project key, instead of writing a placeholder site. It ends with the exact variables to set, in your shell's syntax. `doctor` names a placeholder site left in `agent-qa.yaml`, and reports a timeout through a proxy as a timeout. New guide: docs/getting-started.md, including Windows and company-network notes.
- 0c67d98: Repo paths are masked like any other text a model sees. A test file named after a person (`tests/users/marie-curie.spec.ts`) reaches the model, the run's reports and its artifacts as `tests/users/<PATH_CCTXRDPWVM_1>.spec.ts`, and Agent-QA finds the real file again when that path comes back (a read, an edit, a test run, a type check, a pull request). Each part of a path is masked alone, with its suffix kept (`.spec.ts`, `.page.ts`, `.feature`). The token is a keyed hash of the name (a key derived from the vault key), so the same file has the same token in every run on the machine: an audit's finding still names the file in the refactor, and a run-tests selection in debug. This covers the framework listing, the framework profile, the test command shown for approval, test results and failures, type errors, related feature files and refusal messages. Limits: the profile's folder itself is shown as it is; an import inside a file can name a masked file differently from its path; a review glob is matched against the shown paths, so a glob that spells a masked name matches nothing; tokens differ between machines (CI and a laptop have different vault keys).
- e91527f: The model catalog lists Anthropic's current models only (Claude Opus 5.5, Fable 5.1, Sonnet 5.5, Haiku 5.5 and Opus 5). OpenAI, Google, Mistral and xAI models still run with their own keys, but `doctor` warns that they are untested. Until they are listed, they are best reached through OpenRouter or LiteLLM. `doctor` names the listed IDs when an Anthropic ID isn't one of them, a likely typo. See docs/models.md.
- f8b49a6: `agent-qa report --html [file]` writes a dashboard to `.agent-qa/report.html`: one self-contained HTML file with no script and no network call. It shows the kept and runnable rates against their targets week by week, the last `agent-qa harness` run, masking totals by detector, and the latest runs with their cost. `agent-qa harness` now also saves its report to `.agent-qa/harness/last-report.json` for it.
- 3781ece: `agent-qa report` shows the kept rate (test cases kept as written in review) and the runnable rate (generated tests that pass again and again) from the project's own runs, overall and week by week, against the 95% and 90% targets. `--weeks <n>` sets how many weeks it shows, and `--json` prints it all for a spreadsheet. As before, `--yes` reviews and harness runs never count. docs/rates.md says how to collect the rates over 4 to 6 sprints.

### Patch Changes

- aed2761: Contributing guide, issue and pull request templates, and a DCO sign-off check on pull requests.
- 81bb566: Every key of `agent-qa.yaml` now has a description, shown by editors that read the schema and listed in the new reference, docs/config.md. A troubleshooting page and a documentation index in the README.
- 624f510: Gherkin parsing moves to `@cucumber/gherkin` 39 and `@cucumber/messages` 32, which no longer depend on the `uuid` release with a moderate advisory.
- 72fa3e7: Each release is now checked as a new user installs it. CI packs the package, checks its files and size, and installs it into an empty project on Ubuntu and Windows. There it runs `--version`, `init`, `doctor --offline` and the offline harness. A stable release also moves `next` to it and deprecates the empty 0.0.0 placeholder.
- bf14755: The Salesforce pack's `fillLookup` helper clicks a lookup result only once it has stayed the first match, unchanged, for 400 ms. Before, a click that landed while Lightning redrew the list could be lost, leaving the field on its previous record.
- ddd245a: First release candidate of Agent-QA v2. It goes on the `next` tag, and `npm i sf-agent-qa` still gives the 0.0.0 placeholder until 2.0.0.
- ac572bb: `agent-qa secret set NAME` stores a key in the OS keychain from a hidden prompt (or piped in), and `agent-qa secret delete NAME` removes it. `init` now points `agent-qa.yaml` at the keychain (`${keychain:…}`) when it asks you at a terminal on macOS or Windows, so your IDE finds the keys however it is started; `--secrets env` keeps environment variables.
- 587618e: Security policy and data-handling page: SECURITY.md (how to report a vulnerability, supported versions) and docs/security.md (what leaves the machine, masking and its limits, the vault, the policy layer, secrets, what a model can do, the supply chain). Expired run vaults are now deleted from disk the next time a vault is opened, instead of only being refused. CI fails on a high or critical advisory in a runtime dependency, checked on every pull request and weekly.

## 2.0.0-alpha.2

### Minor Changes

- 3167252: `scripts` writes API tests with `api: true`: Playwright request tests for cases that describe API behaviour. They send to paths under the config's baseURL and check status and body. They drive no browser, take no exploration and use no Salesforce UI helpers. The server refuses a draft that uses `page`, a locator, a full URL, or sends no request (S3-8).
- 23a52a8: The `audit` workflow (slice 3, S3-5): a read-only architecture audit of the repo's own Playwright suite, ported from v1's audit-framework.

  Agent-QA does the inventory itself. It counts the files by role (specs, steps, page objects, fixtures, other code, features, data, configs) with their lines, and lists the largest files and the entry points. Configs are never read. It also runs its code scan over every code file it can read, up to 400. The scan counts fixed waits, focus or skip, XPath, generated ids, record ids and org URLs.

  The model reads a sample in full:

  - every fixture;
  - the ten largest files;
  - a fixed draw of specs, page objects, step files and data.

  It reports findings by area: layering, patterns, reuse, locators, waits, data, naming and scalability. Each finding cites evidence in the sample and has a severity, impact, risk of change and effort, and can name what it depends on.

  Agent-QA then ranks the findings: high impact and low risk first, each one after the findings it depends on. It numbers them AF-001 onward, scores each area out of 10, and records the result as `audit@1`, which `refactor` will read. The harness gets an `audit` case.

- dfee604: In CI, `debug` opens its changes as a pull request (step `pr`). Each changed file goes in once and is checked against its blob on the base from before the first change. The pull request is a draft unless every test passed and stayed stable. It is recorded under `pr` in `debug-report@1`.
- 737e1f0: `debug` workflow (slice 3, S3-3), which closes the backlog item "healing existing scripts". It runs a chosen part of the repo's own suite and classifies each failure as selector, timing, data, flake, environment or defect. A defect, an environment failure or a test-data failure is reported and nothing is changed for it. For the others it proposes only the fixes each kind allows, in the test files it showed the model, as one diff that waits for the person's own yes. Each file is written only if it is unchanged since it was read, then the tests run again and, once green, run again to show they are stable. A declined change is kept as a diff in `debug-report@1`. A fix may no longer change the locator of an element that a check like `toBeVisible()`, `toHaveCount()` or `expect.soft` checks, whether the locator is inline, held in a variable, or a page-object field. A wait for an element that the next statements act on can still change with them. This applies to `scripts` fixes too.
- 6f8872f: Changing existing test files (slice 3, S3-1): the data layer reads test files masked, with the sha256 and git blob id of their real bytes, and writes a reviewed edit back with its real values, all or none, only while each file still holds what was read. An edit keeps only the masking tokens of that file. Configs (at any depth), `package.json`, `.env`, the profile, auth and session files, git-ignored files and JSON outside a test data folder are never read or changed. A unified diff (`unifiedDiff`) shows the person the whole change first. In CI, pull requests can now carry changed files: the base must still hold each one as it was read.
- 2087265: `document` offers to reuse an earlier analysis of the same, unchanged issue (step `reuse`, as in `test-cases`). `--publish-from <run id>` (inputs `documentRun` and `publish: confluence`) publishes an earlier run's reviewed document to Confluence in a new run, with nothing analyzed or drafted again. The `done` step of `document` says where the document is and which Confluence page was written.
- d17473f: `run-tests` and `debug` pick tests by several tags: `"@a @b"` (both), `"@a|@b"` (either), `"@a @b|@c"`. Playwright lists the selection first, then only the tests with the tags run, by file and line. `headed: true` shows the browser (not in CI). `debug` takes `testRun`, a run-tests run id, to debug the same tests.
- e848838: The `refactor` workflow (slice 3, task S3-6), ported from v1's refactor-framework. It works from an audit run's findings (`audit@1`), by default all of them, and the folder's code, masked. The model plans phases. Each task serves audit findings and is made of operations that Agent-QA applies in memory with ts-morph (new dependency):

  - a rename, where every reference follows across files, path aliases included;
  - an exact edit;
  - a new file.

  Before the person sees the plan, Agent-QA checks it:

  - every task applies;
  - the tasks of a phase touch different files;
  - nothing is planned before what it depends on;
  - no task changes what the tests check. Across the folder, checks, test titles and literal values stay as they were. No fixed wait, skip or soft check is added. Masked values stay in their files.

  A run carries out the first phase. The person sees its whole diff and says yes to all of its tasks or to some. Each task is type-checked with the repo's TypeScript over the whole folder and is written only if it adds no type error. The phase stops at the first task that does add one.

  The specs the changes reach, through imports, are listed. They run on a second yes, and if one fails, the phase is put back: edited files get their earlier text and new files are removed (new data method `removeTestFiles`). In CI the changes go out as a pull request, a draft unless the tests passed. The result is recorded as `refactor-report@1`. Linting isn't run yet, because the profile records no lint command.

- 6d724fc: `requirements` (and `test-cases` started from a key or JQL) now gives an issue with no acceptance criteria up to three related feature files of the repo: one that names the issue key, then those whose feature and scenario titles share words with its summary. They are found with no model, in the reviewed profile's folder, and masked, so an IDE and CI get the same context. A criterion the analysis takes from one is labelled with the file (`from` in `requirements@1`, "inferred from repo: …" in the markdown), and `test-cases` tells the model it isn't written in the issue. The host model is told not to read the repository itself.
- 893b0f1: `review` workflow (slice 3, S3-4). It does a file-scoped review of the repo's own test code: files, or globs with `*` and `**`, in the profile's folder. Each finding has a file and line, a severity (critical, high, medium or low) and a kind. Findings come from the code scan (fixed waits, focus or skip, XPath, generated ids, record ids, org URLs) and from the model, which reviews against v1's checklist.

  A finding may carry a small fix: an exact piece of the file and its replacement. A fix is refused if:

  - it doesn't apply cleanly;
  - it adds a fixed wait or a skip;
  - it removes or changes a check (what it checks, what it expects, `.not`), or makes one soft;
  - it adds a branch (`if`, `try`, `return`, `?:`, a loop) or a longer timeout;
  - it changes a test's title;
  - it brings in a masked value the file doesn't hold.

  The fixes are shown as one diff and type-checked with the repo's TypeScript across the whole folder, so a fix that breaks a file importing it is caught; any fix that adds a type error stops them all. If the type check can't run, nothing is written (`unchecked`). They are written only on the person's own yes. In CI they open as a draft pull request.

  The result is recorded as `findings@1`. The harness gets a `review` case: a hand-written test with two known flaws, both of which must be reported.

- 7d02f8d: `run-tests` workflow (slice 3, S3-2): runs a chosen part of the repo's own Playwright suite, not only generated tests: spec or feature paths (a spec may name a line), a title text, a tag, a project, or the failed and flaky tests of an earlier JSON report (from CI too). It asks the person before anything runs and records the result as `test-run@1`, masked.
- bef3b94: Pull requests from CI on Azure DevOps Services: with `git.platform: azure-devops` and `repo: organization/project/repository`, `scripts --ci` (and the other workflows that open pull requests) opens its pull request through Azure DevOps' REST API, with a personal access token or `$(System.AccessToken)`. The base branch comes from Azure Pipelines' variables. See docs/scripts.md.
- ad474cf: `test-cases` with `changedOnly: true` (CLI `--changed-only`) writes cases only for the issues of a key or JQL filter that are new or changed (in Jira, their related feature files or pull requests) since an earlier run wrote their cases. Its first step, `changes`, lists the issues left out with the run that has their cases; when nothing changed, the run ends with no model call.
- 71b13c4: The `document` workflow can publish the reviewed document to Confluence: `publish: confluence` (or `--publish confluence`) adds a `publish` step that asks first, then creates the page under `atlassian.confluence.parentPageId` with the `agent-qa` label, or updates Agent-QA's own page with the same title to its next version. A page with the title that Agent-QA didn't create is never overwritten. The write goes through `policy.writes.confluence`; masked values stay masked unless `masking.restoreOnWrite` is on. `agent-qa run` also gets `--type` for the document type. See docs/documents.md.
- 0dc98ff: A `document` workflow writes QA documents on one engine, starting with the test plan: from a Jira key, a JQL filter, an earlier requirements run or a reviewed test-cases run. Agent-QA checks every issue is covered once and every masked value comes from the sources, you review it by changing or removing texts, and it is kept as `document@1` (`document.md`). See docs/documents.md.
- 4a012da: The `document` workflow writes all seven QA documents from v1: `test-strategy`, `test-plan`, `test-charter`, `risk-register`, `test-data`, `traceability` and `release-notes`. Agent-QA computes the counts, risk scores, the traceability matrix (cases matched to test results by TC id) and the fix version, and checks each type's rules before you review it. Two harness cases check that documents and their reviews stay masked. See docs/documents.md.
- 31b5ccb: GitLab is a git host: `git.platform: gitlab` opens the CI pull request as a merge request (a draft by a `Draft:` title), and reads the merge requests that name an issue key, with their diffs, for `withPullRequests`. GitLab.com by default, or a self-managed `baseUrl` ending in `/api/v4`. In GitLab CI the merge request goes into the job's branch, and the token is sent only to `CI_API_V4_URL`.
- d0f873e: `agent-qa harness --headless claude-code` (or `copilot`) runs the harness cases with that CLI as the model, signed in its own way.
- 6f4d8c1: `agent-qa run --headless claude-code` or `--headless copilot` answers each step with Claude Code or GitHub Copilot CLI and its own sign-in, instead of a model API key. The CLI runs with every tool off, in an empty temporary folder, with the masked prompt on stdin and only its own sign-in variables. docs/ci.md has jobs for GitHub Actions, Azure Pipelines and GitLab CI.
- d849cf5: `agent-qa init` also sets up Claude Code (`.mcp.json`) and Cursor (`.cursor/mcp.json`) besides VS Code. `--host vscode,claude-code,cursor` picks which; all three by default. Existing servers are kept, and a file that isn't plain JSON is left alone with the server to add printed.
- 55920fd: `withPullRequests: true` (CLI `--with-pull-requests`) on `requirements`, `test-cases` and `document` gives the analysis the pull requests that name each issue key on the configured git host (GitHub or Azure DevOps): masked like Jira text, at most 5 per issue and 200 KB of diff per issue, kept in the run as `pull-requests@1`. The analysis may add code notes, each naming the changed file it comes from; they show in `requirements.md` under "From the code". See docs/requirements.md.
- 217e6d1: Release notes get a "Technical changes" section when the requirements analysis was given pull requests (`withPullRequests`): per issue, what the code changed and the files that matter (checked against that issue's own pull request files), with the list of pull requests. See docs/documents.md.
- 6f97f08: `test-cases` takes `casesRun`: a new run that goes straight to the Xray push of an earlier, finished run's reviewed cases, for a run whose push was declined. No Jira read, no model; the real values come from that run's requirements vault, and the earlier run is left as it finished. Reviewed cases are pushed once: a run still open at its push, or cases already pushed, are refused. CLI: `--push-from <run id>`.
- a07bb41: `test-cases` started from a key that an earlier run analyzed now asks first (`reuse` step) whether to reuse that analysis, but only when the issues are unchanged in Jira and the related feature files of the repo are the same; otherwise it analyzes again. `requirements@1` keeps the related files' paths and hashes (`related`) for this. In CI, pass `--accept reuse` or `--decline reuse` (or `--yes`), or the run waits at this step when an earlier analysis of the key is in the runs folder.
- 5baafb1: `xray.executionDates`: the Test Execution's own start and end date fields (Jira custom field ids), set when the execution is recorded, since Xray doesn't set them from the results. `xray.attachScreenshots` now sends a passed test's screenshot too (Playwright `screenshot: 'on'`), not only a failure's.
- 5fb54c6: `run-tests` can record its results in Xray as a new Test Execution (S3-9). If Jira can't be read, nothing is recorded and the run still finishes. A run is never sent twice: if the import fails or is cut off, the step ends as `uncertain` and says which label to look for in Xray. Each test is matched to its case's Xray test through the `agent-qa:TC-ID` label. A skipped test, or one with no case in Xray, isn't recorded. Before asking, it compares with the last recorded run of the same selection in the local run folder (`.agent-qa/runs`; keep it between CI jobs) and says what changed: now failing, now passing, still failing, new, and not run this time. The result is `xray-execution@1`. Recording takes the person's yes (`--accept xray` in CI) and goes through the `xray` write policy.
- fc7a44c: `xray.attachScreenshots` (off by default): a failed test in a recorded Test Execution gets Playwright's failure screenshot as evidence. Screenshots can't be masked, so this sends what the page showed as it is; the question and the audit log count them. The run folder keeps only a hash of each screenshot's path, never the path (it holds the test title).

### Patch Changes

- 4fe0b83: doctor: when the project is a subfolder of a bigger git repo, the `.gitignore` files above it and the repo's `info/exclude` are read too. A new check fails when a vault file is already tracked by git (read from git's index, versions 2 to 4, without running git), and warns for tracked run or audit files.
- 60914da: The vault key is created in the OS keychain under a lock file, `~/.agent-qa/vault-key.lock`, shared by the user's Agent-QA processes, so an MCP server and a CLI run starting at the same moment can't each create a key (one process's vaults would then be unreadable). Only its owner removes it, and one left by a crash is taken over once it has not changed for 3 minutes (long, because a keychain prompt can hold the process meanwhile). If `~/.agent-qa` can't be written, the key is created without the lock, as before.
- 59f53b2: `--push-from` (`casesRun`): two runs can no longer push the same reviewed cases at once, even from two processes (a claim file in the cases' run); the "already pushed" check searches every run, not the newest 200; a push whose cases partly failed can be pushed again (every case is sent, those already in Xray are updated); and an expired vault blocks the push only when `masking.restoreOnWrite` is on.
- 6fad5f0: `agent-qa run --resume` with an unknown run id says the run isn't in this project's run folder. Run store errors carry a code (`NOT_FOUND`, `EXISTS`, `UNSAFE_ID`, `INVALID`). The harness leak gate also finds personal data in base64 that starts mid-text.
- b6ccf53: Docs for maintaining an existing suite: `docs/run-tests.md` (including the Xray Test Execution), `docs/debug.md`, `docs/review.md`, `docs/audit.md` and `docs/refactor.md`, plus API tests in `docs/scripts.md` and the README.
- cbeea4d: The harness's browser run now includes a `debug` case (S3-10). A hand-written test and page object, not generated ones, open a seeded person's request on the stand-in app and fail on its seeded bug. The run must report a defect, refuse the fix that expects what the app shows, leave both files unchanged, and keep the person's names, the error and the page snapshot masked. The harness never approves a change, so this case also runs with a real model.
- adbe3bc: `debug` reads every error of a failed test, not only the first: on a test timeout, the error that names the waiting locator and its call log comes second. It shows the repo files those errors and their stacks point at (page objects, step definitions), and never the generated playwright-bdd specs in `.features-gen`, which git ignores. A failure's reason may be up to 1,000 characters (debug and the scripts run-and-fix loop). Since a test run's failure now holds every error and is placed at the innermost line of the repo's own code, `run-tests` results and Xray failure comments show those too.
- 1f3d245: In the IDE, a step's context now comes as its own plain text after the step's JSON, so a host that saves a long result to a file no longer cuts it ("The context line is truncated"). The loop rules no longer tell the model to ask in chat when Agent-QA asks the user itself in an IDE prompt. The `done` step of `run-tests` and `debug` carries the run's result (counts, Xray recording, debug status) as its context.
- e269f52: `xray.executionDates` now really fills the Test Execution's start and end dates: Xray's import ignored them, so they are set with a Jira edit on the new execution right after the import, under the same yes. A failed edit is reported with the recorded execution, never imported again.
- a9c8e54: Test runs (scripts, run-tests, debug) pass Playwright `--global-timeout` of 15 minutes, and Agent-QA's own kill limit for them is now 20 minutes. When tests hang until their own timeout, Playwright stops the run itself and still writes its report, so the failures so far come back, instead of a killed run with no report. A project's own `globalTimeout` is overridden by the 15 minutes.
- 8ea9e2e: The vault key lock copes with a file Windows reports busy (`EPERM`, `EBUSY`, `EACCES`, for example while an antivirus scan holds it): taking over a stale lock and removing one's own lock are retried briefly, instead of the lock being left for minutes or a waiter giving up.
- c7911fa: Test Executions in Xray: each test run now has its start and finish time, and dates are sent without milliseconds (`2026-11-07T20:00:13+00:00`), as Xray's JSON examples write them. A failed test's comment holds where it failed, the whole masked error with Playwright's call log, and the code around it (up to 4,000 characters), instead of the error's first line.

## 2.0.0-alpha.1

### Minor Changes

- 9e2f8a5: `explore` workflow (slice 2): walks reviewed test cases in a real browser on a Salesforce sandbox, one model action per step from a masked accessibility snapshot, after the person's own approval. Writes `exploration@1` (elements, waits, deviations per step) for script generation.
- 9a390b1: Explorer groundwork (slice 2): a browser driven with the Playwright from your own repo, accessibility snapshots masked before a model sees them (typed values and table records become tokens), sandbox-only Salesforce targets, and looping workflow steps. The `explore` workflow that uses them comes next.
- 5cf9a35: Framework profile (slice 2): the `profile` workflow and `agent-qa profile` read the repo's Playwright project (playwright-bdd steps, page objects, fixtures, features, locator style) without running it, and on the user's yes save `agent-qa.profile.json`, the only commands Agent-QA may run there. `agent-qa run` no longer needs a models section for workflows that never ask a model.
- 5632bb3: `agent-qa harness` prints the runnable rate next to the kept rate. It is read from the project's own runs (`scripts-run@1`) and judges each test case once, by its latest finished run.

  - **Runnable**: a case whose tests passed, then passed again in the stability runs.
  - **Left out of the rate, but shown**: a case that passed once but was never run again, and a case stopped on a real defect or on the environment.
  - **Not counted**: runs whose tests never ran, and runs still in their fix loop.

  `--json` adds `runnableRate`.

  The run loop now records an attempt whose tests couldn't run at all, and stops on the environment when that happens in a stability run too.

- 8eb1c4f: `agent-qa harness --browser` also explores a stand-in app in a real browser: a few Lightning-like pages served on 127.0.0.1, whose records show the case's seeded personal data in list cells, a record heading and title, detail fields and a toast. Each page snapshot the explorer's model sees, each action result and the exploration@1 record are scanned for the seeds, so CI checks the explorer's masking without Salesforce. It uses the Playwright and Chromium installed in the project (or the folder given). Without `--browser`, the browser cases are skipped with a note.
- e24aae7: Salesforce sign-in (slice 2): a `salesforce` section in agent-qa.yaml (login URL, consumer key, private key or key file, one user per role) and the JWT bearer flow of an External Client App. Each sign-in mints a single-use frontdoor URL; nothing is stored. `agent-qa doctor` signs in each role and explains OAuth errors.

  Breaking for alpha configs: the `salesforce` section's old `auth: storage-state` placeholder is gone. Replace it with `clientId`, `privateKey` (or `privateKeyFile`) and `users`, as `docs/salesforce.md` shows.

- 5403d83: Salesforce pack: Lightning rules, the locator order, and a Playwright helper file (`packs/salesforce/lightning.ts`) that generated tests use when the repo's page objects have no method for the same job.
- 30f7a7b: Start a new Playwright repo (S2-12): in a folder with no Playwright project, the `profile` workflow asks the style (Gherkin with playwright-bdd by default, or plain specs), then, on the person's own yes (`--accept scaffold`), creates a TypeScript repo for Salesforce with JWT bearer sign-in, the pack's Lightning helpers, faker test data, ESLint and a GitHub Actions workflow, and saves its reviewed `agent-qa.profile.json`. It writes new files only, never in CI, and removes what it created if a write fails.
- 4329cff: Generated-code checks for the coming `scripts` workflow: `scripts-draft@1`, and checks for new files only, no tokens, no fixed waits or XPath, and every test step mapped to a Gherkin step or `test.step`. Gherkin steps must match one step definition. The framework profile now records page-object method signatures.
- fcad132: In CI, `agent-qa run scripts --ci --accept review,run --yes` writes the generated tests into the job's own checkout, runs and fixes them there, then opens one pull request on GitHub with the files Agent-QA wrote and the run's report as its description (`scripts-pr@1`). It is a draft unless every test passed and stayed stable; tests that weren't run say so at the top. The branch is `agent-qa/<run id>`. The base is the branch the job's code came from (a pull request's own branch, else the pushed branch, else the default branch), and it is never written to. Only new files are added. Configure `git: { platform: github, repo: owner/name, token: ${env:GITHUB_TOKEN} }` and give the job `permissions: contents: write, pull-requests: write`. A pull request opened with `GITHUB_TOKEN` doesn't start the repo's other workflows. A run stopped halfway can go on only in the same job, since a new job's checkout no longer has the files.
- 7961988: `scripts` now runs the tests it wrote. On your own yes (asked once), Agent-QA runs them with your repo's Playwright: `npx bddgen` first for playwright-bdd, then `npx playwright test` on the generated files only, with the JSON reporter, no retries and one worker. For each failure the model says what it is: a selector, a wait, test data, a flake, the environment, or a real defect. It may fix only selectors, waits and test data, and only in the files Agent-QA wrote and you haven't edited since. It never changes the scenarios or a test's title, and never removes, softens or skips a check. A real defect or a broken environment stops the loop and is reported. Passing tests run again (`stabilityRuns`, 3 by default) to show they are stable. Everything is recorded in `scripts-run@1`. New inputs: `fixRounds` (3 by default, at most 5) and `stabilityRuns`.
- df49656: `scripts` type-checks generated code with your repo's own TypeScript and tsconfig before keeping it, with the files laid over the repo in memory (nothing is written). It asks once per run first; with a no, or when the repo has no TypeScript, `scripts-draft@1` says the type check was skipped or unavailable.
- 657ec5f: New `scripts` workflow: writes Playwright code (specs, or Gherkin scenarios and missing step definitions for playwright-bdd) for reviewed test cases, from the reviewed framework profile, the Salesforce pack and an optional exploration. The server checks the code and keeps it as `scripts-draft@1` for review; nothing is written to the repo yet.
- a52a21e: `scripts` now ends with a review: you see every generated file whole, with the notes and the type check result, and on your own yes Agent-QA writes them to the repo through the policy layer (`policy.writes.testCode`). Files are only created, never replaced, all or none; `scripts-written@1` records what was written. In CI nothing is written (the pull request comes with the GitHub adapter). The files go only to the folder you were asked about, and only the draft you were shown: a profile saved since, or a draft changed in the run folder, writes nothing. A file that already holds exactly the generated bytes counts as written, so a write that stopped halfway can run again. File names Windows can't write as given (`:`, `CON`, a trailing dot) and new root tool configs (`*.config.js`, `.pnpmfile.cjs`) are refused.

### Patch Changes

- 29d0359: Docs for slice 2: `docs/scripts.md` (generate, review, run and fix, CI pull requests), the README's Playwright section, and the v1 migration table for `profile`, `explore` and `scripts`.
- 32a3d29: The harness's browser run now includes a seeded product bug (S2-10). A generated test for the stand-in app fails because the app rejects a request it says it submitted. The run must report a defect, refuse a fix that changes what the test expects, leave the test unchanged, and keep the test's error and page snapshot masked.
- 2129db5: doctor warns when the editor schema line in agent-qa.yaml names another version; certificate hints give the NODE_OPTIONS line for a terminal; the profile review says "this folder" instead of ".".
- b5c68ab: Releases are published with npm provenance, now that the repository is public.
- bcde624: scripts: an environment failure (sign-in, the app, the network) no longer ends the run. The run waits while you fix it, then runs the same files again and goes on with the fix loop. It ends as `environment`, as before, if you say stop or when no fix round would be left after the retry. The IDE approval note now says plainly that the model's submit only opens your prompt.

## 2.0.0-alpha.0

### Major Changes

- bcee622: Agent-QA v2, first alpha: a TypeScript rewrite of the v1 prompt pack, as an npm package with an MCP server for IDEs and a CLI for CI.

  - `requirements` and `test-cases` workflows from a Jira issue key or a JQL filter, with children and linked issues, and linked Confluence pages.
  - Personal data masked before any model sees it; real values kept in an encrypted local vault.
  - Test cases reviewed by a person, then pushed to Xray Cloud only on their own yes (an MCP prompt in IDEs that support it).
  - `agent-qa init`, `run`, `doctor`, `harness` and `mcp`; a cost report per run; a leak gate for CI.
