# qa

## 0.49.4

### Patch Changes

- 3196f13: Help coding agents recognize testing and QA requests even when you don't mention Momentic or Mo by name.

## 0.49.3

### Patch Changes

- 388f736: `qa bugs dismiss <session-id> <bug> works-as-intended --explanation <text>` saves why the behavior is expected as a knowledge base entry, so later sessions don't report it again.
- b5451e9: Include possible findings in `qa report` for pull request sessions: problems Mo suspects from the code but could not confirm in the app.
- 8eb7ae9: Agents now report missing, broken or confusing Momentic tools with a task, kind, impact and description.
- f4eef49: MCP now uses the active session’s step IDs on web, iOS, and Android and reports an error if a run never reaches the requested start step.
- 7367cf9: `qa bugs dismiss <session-id> <bug> works-as-intended --explanation <text>` fails and names the linked knowledge entry when the finding is already works as intended with an active entry. Edit that entry on the Knowledge page to change its explanation.
- c91c5dc: Help, error messages, and test results show commands for the CLI you ran. If you use `momentic` or `momentic-mobile`, keep using the same commands.

  `qa web run` now runs tests without Git installed, just like `momentic run`.

  `qa` now uses the published `momentic` and `momentic-mobile` packages for its runtime packs. If a pack fails to load, the error code identifies whether `qa` failed to fetch the manifest, install the pack, or start the runtime.

  Set `MOMENTIC_DISABLE_TELEMETRY=1` or `DO_NOT_TRACK=1` to disable CLI telemetry. You can still upload test results with `--upload-results`.

## 0.49.2

### Patch Changes

- a10f9ef: Ask your coding agent to fix bugs Mo finds on a pull request and push fixes for Mo to verify. The mo-qa skill checks up to 3 revisions by default.
- 5199e26: In Mo browser sessions, double-check AI element targeting even when the described label appears more than once on the page.
- e486298: `qa bugs` and `qa report` show when Mo marked a bug as a duplicate, and name the original.
- 91ea4f4: Distinguish web and mobile PR results when both GitHub checks are named Mo testing.

## 0.49.1

### Patch Changes

- 0b3fef0: On Windows Server 2016 x64, the npm `qa` command now uses Node.js by default so shared MCP configurations work without a separate Windows command.
- 029e645: Fix closing blank browser tabs.
- 927b556: New MCP configurations from `qa web install-mcp` and `qa mobile install-mcp` launch the server through `qa` instead of downloading a standalone CLI.
- f293c4d: Show Mo’s PR explanation in exported bug reports when available. Tell coding agents to automatically triage and fix any findings.
- 49fffa8: Run mobile tests on hosted iPad, iPhone Duo and Android tablet devices. Choose the device model in a test's options or set emulator.remoteEmulatorSettings.iosDeviceModel and androidDeviceModel. Local iOS simulators now accept iPad device types. When you start the editor, the CLI warns you if it doesn't recognize a saved device model and shows you how to upgrade.
- bdcb43e: In Mo browser sessions, AI element targeting now double-checks a result that does not match the text named in the step and asks again before acting, reducing clicks on a neighbouring element.
- 1717fc4: Report when an uploaded build could not be synced for remote emulators and simulators, instead of a plain success.

## 0.49.0

### Minor Changes

- 8a4fd56: Filter findings by PR origin with `qa bugs list --origin` and `qa bugs search --origin`. Choose `introduced`, `preexisting`, or `unclassified`.

### Patch Changes

- c7dd76e: With `login --no-browser`, the sign-in prompt now says to open the link instead of saying it is opening a browser.
- 296340a: Stop warning about a missing browser replay, network log and page URL for Android and iOS findings in paired report exports.
- bfdd27b: Clarify how to choose an app build or start without one on a single physical phone in Mo.
- f92e9bd: Use `qa sessions list --scope organization` to list unarchived sessions across your organization. The `--pr` filter now includes sessions started without GitHub updates.
- ccc6bd3: qa skills only asks you to sign in when you aren't signed in, suggests npx with your installed qa package only when you ran qa through npx or a package script, and names the mo-qa invocation for your agent; unauthenticated commands now say "Not signed in"; the mo-qa skill installs a missing qa CLI without asking. qa tunnel start without sign-in now fails right away and no longer leaves a record that blocks the next start. qa read --timeout now stops within 10 seconds of its timeout when the server doesn't answer, instead of retrying the full wait.
- b77f707: Show when Mo stopped because a session reached its spend limit.
- 8d41eac: Mac upload errors now say that Mac testing requires the Scale plan and link to billing.
- 425a886: Stop warning about a missing browser replay, network log and page URL for Android and iOS findings in single-device report exports. A finding saved without device details still gets these warnings.

## 0.48.0

### Minor Changes

- 8a798d6: Start a paired Android and iOS Mo session by passing one --target per device to qa start.

### Patch Changes

- afaf4d2: Use a selected upload for mobile PR testing or omit the build to test the captured PR revision on demand.
- c6137cc: Keep mobile report exports from attaching another device’s recording to a screenshot.
- 9b327fe: The `momentic-test` skill now creates every new test with `momentic_test_create`, says when to write steps directly in YAML and when to build them live with the MCP tools, and describes creating and removing test data as best practice in shared environments.

## 0.47.0

### Minor Changes

- 723a1fc: Retest selected findings across sessions with `qa bugs retest`.

### Patch Changes

- b439d12: Show confirmed findings as Accepted instead of Open. `qa bugs search --status accepted` and `qa bugs set-status ... needs-review` replace the `open` values, which still work.

## 0.46.0

### Minor Changes

- 7abd276: Show whether a finding was introduced by a pull request or already existed on the base branch.

## 0.45.0

### Minor Changes

- aa467e1: Search findings across sessions and save one triage decision for selected findings.

## 0.44.1

### Patch Changes

- 36ece7f: Fix iOS typing failures when entering long strings containing emojis.
- aae6e22: Record a finding a verifier confirms after first reporting it blocked.

## 0.44.0

### Minor Changes

- f7f61fd: Add the web CLI to qa.
- bde0897: Show `qa start --macos`, `--macos-build` and `qa macos-build` in help. Organizations without Mac access are told to contact their Momentic representative.

### Patch Changes

- ffcbd73: Report a timed-out request to the Momentic API as a retryable error that says to rerun the command, instead of an unexpected exit.
- c49ecdc: Keep fresh evidence for review when a similar finding was previously fixed.
- 22f8a73: `qa tunnel start` now exits with an error when the Connector can't load its identity key, instead of staying up offline.

## 0.43.0

### Minor Changes

- 081cd5f: Rename Mo sessions from the CLI with qa rename.

### Patch Changes

- 952ca97: `qa tunnel start` now restarts a tunnel that stays disconnected for five minutes, and exits after two failed restarts so your service manager can start it again.
- b8b4c7c: Fix the Windows Server 2016 Node.js build of qa crashing on every command, including qa --version.
- 8ebb634: `qa tunnel list` now shows whether each tunnel is connected to Momentic, and a tunnel whose process died shows as `offline` instead of blocking `stop` or a restart.
- e75d768: Better failure handling for screenshot timeouts

## 0.42.2

### Patch Changes

- 4b8a3c3: Removed the hidden `--browser-provider` option from `qa start`. Mo sessions always use Browser Fleet.

## 0.42.1

### Patch Changes

- d4b7ba1: Upload iOS simulator builds with the `.app` folder at the archive root.
- 8ab2e16: Tunnel enrollment credentials now use post-quantum hybrid encryption (X25519 + ML-KEM-768).
- 7d2b027: Tell agents to record Mo finding outcomes with `qa bugs fix`, `accept`, or `dismiss` after fixing or verifying them.

## 0.42.0

### Minor Changes

- dcbb7a5: Support macOS build uploads in the QA CLI.

### Patch Changes

- 72527da: Use organization instead of workspace in CLI messages and setup copy.
- 840f43c: Security updates.
- ec269b2: Clarify Mo macOS target guidance in the CLI skill.

## 0.41.1

### Patch Changes

- 3b87bd6: `qa tunnel update` now explains when a Connector is not found in the API key's organization instead of reporting an unexpected exit.
- 94bfc21: Explain how to recover when `qa report` can't write to its output folder, instead of exiting unexpectedly.

## 0.41.0

### Minor Changes

- 35ba0c5: Add --prefer-no-questions to let Mo make reasonable judgment calls unless blocked.

### Patch Changes

- 4654c5d: Clarify coverage fields in exported Mo reports.
- cb4a5d4: Hide the alpha `--webgl` option from `qa start --help` and the bundled skill. Existing scripts that pass it keep working.
- 992891e: The `momentic-test` skill now runs approved side-effect steps once in the authoring session instead of rerunning the whole test
- 21984f2: Document blocked and unverified coverage in Mo report exports.

## 0.40.1

### Patch Changes

- 82a3447: Keep mobile handoff details visible in session reads.

## 0.40.0

### Minor Changes

- e0dd93d: Add the `qa uninstall` command for global npm and standalone installs.
- f5c844f: Connect the QA CLI through browser onboarding; time out stalled sign-in requests.

### Patch Changes

- c772b5c: Label screenshot page URLs in exported findings.

## 0.39.1

### Patch Changes

- f80405e: Let Mac sessions use `--environment`, `--env-file` and `--env-var`.

## 0.39.0

### Minor Changes

- 43a73fc: Add mobile support to the QA CLI

### Patch Changes

- e5263ef: Preserve the selected platform launcher throughout Mo QA setup and testing.
- 8675af1: Point Mo session setup to the QA CLI.
- bb023dc: Fix qa binaries failing at startup with a missing `playwright-core/package.json`

## 0.38.0

### Minor Changes

- 3fed193: `qa status` shows why Mo is blocked (`blockerReason`) and, when Mo gave one, what you must do (`blockerSummary`). `qa wait` explains a blocker, exits 1 when Mo stops on a blocker such as a usage limit, and reports a refused start over a usage limit as `MO_QUOTA_EXCEEDED`.
- 3fed193: `qa report` exports an offline viewer for each browser replay: open `bugs/bug-NNN-replay.html` in any browser to play the recording without a Mo login or network access. It uses the Momentic web app's replay player, with its timeline, action markers, and speed controls, and holds only the bug's reproduction window when one was recorded. The report lists it as a `player` artifact.

### Patch Changes

- d9a26d7: Improve browser session reliability.
- 9a5a451: Report HTTP timeouts during `qa wait` as retryable network errors.
- a9543de: Allow PR runs on open, closed, or merged pull requests and show the option to skip GitHub updates.
- 956aed2: Restore the CLI-only first-session guidance in the bundled Mo QA skill.

## 0.37.7

### Patch Changes

- e2b59f1: Fix error handling for some `qa bugs` arguments.

## 0.37.6

### Patch Changes

- 9d22b66: Agents can submit concise issue and optional suggested-fix feedback without
  asking the user to approve it. The change also adds an optional agentObservation
  to existing in-task Mo triage actions. Caller guidance asks agents to omit
  unknown observations and private details. Deploy API support before CLI clients
  send observations; clients that omit the field remain compatible with older
  servers.

## 0.37.5

### Patch Changes

- ddc3770: `qa start --pr` now rejects a `--url` that is not an http:// or https:// URL before starting the session.

## 0.37.4

### Patch Changes

- d9d7676: Clarify Mo CLI authentication recovery.
- 03a572f: Use existing authenticated hosted tools with the CLI-first Mo skill.

## 0.37.3

### Patch Changes

- 20875f1: `qa start` refuses max effort for a Mac target; Mac sessions offer low through high for now.

## 0.37.2

### Patch Changes

- 8aa677d: Separate the Mo CLI skill from the hosted MCP plugin skill.
- b5f2b7c: Show clear errors when Mo rejects a message.

## 0.37.1

### Patch Changes

- a973968: Hide internal options from `qa` help.
- 591dded: Record Mo finding outcomes for requested fixes and tracker filings.

## 0.37.0

### Minor Changes

- d8f9a4b: Add qa mcp to connect coding agents to hosted Momentic tools using the saved CLI login.
- 9c51d68: Check uploaded mobile builds with qa doctor and momentic-mobile doctor before starting a session.
- ec6ac2d: List saved environments by name without exposing secret variables.
- ea50d3e: List your QA sessions and recover uncertain ordinary-session startups without repeating a paid start.
- b721bb2: Set private session secrets after startup using environment variables or files, without printing their values.

### Patch Changes

- 1b4995b: Stop listing iOS device .ipa files in asset upload help and errors.
- 94bc07e: Improve support for application keyboard shortcuts.
- b4ab4fe: Document hosted Mo form choices, explicit no-environment selection, and cancellation behavior.
- b4ab4fe: Guide coding agents to record supported Mo triage outcomes without requiring triage after unrelated QA runs.
- 8cb831e: The `mo-qa` skill now asks you to start the tunnel when your agent can't run commands on the machine that reaches your app.
- 223291d: Agents now ask before stopping hosted Mo sessions and ask you to start a tunnel when no Connector is online.
- d64b843: Tag the report fetches that the fix and review commands make with their own command.
- 63e950d: Correct module input and preview guidance. Clarify failure diagnosis,
  end-to-end checkpoints, and QA scope and spending safeguards.
- 55fd3bc: Add a mobile bug-bash playbook to the bundled mo-qa skill with build checks, saved environment discovery, startup recovery and session secret updates.
- d8f9a4b: Launch installer-configured hosted MCP through qa mcp with the shared CLI login. Plugin connections keep OAuth by default and offer the CLI bridge as an opt-in.
- d8f9a4b: Support CLI-launched hosted Momentic connections without changing browser-client sign-in.
- 2439a3d: Add managed JDK and Android platform-tools runtime packs to qa

## 0.36.0

### Minor Changes

- e3ccce1: Add mobile build management to qa using shared upload, listing, download, and deletion logic with momentic-mobile, and verify uploads before reporting success.

### Patch Changes

- b5ac4a4: Overlap tunnel diagnostics with session startup to reduce start acknowledgment latency.

## 0.35.1

### Patch Changes

- c5e6db2: Resolve mixed-product workspaces to the matching project, identify empty mobile projects, and preserve HTTPS in tunnel instructions.

  Keep MCP diagnostics connected when a pinned config is missing, and version skill bundles using their product's references.

- 56a2069: Preserve complete native tunnel errors, record signals and process exits, and retain last-seen evidence for unexplained shutdowns. Improve proxy-aware connection diagnostics and retry failed tunnel telemetry exports within a bounded buffer.
- c5e6db2: Use shared web/mobile pointers to rediscover installed skill targets. Keep ownership separate from whether the installed content is current.
- c5e6db2: Rediscover installed targets through shared web/mobile ownership while keeping Mo installations separate.
- 550ee31: Fix Android text entry for Hindi, accented characters, and emoji.
- d7b0ea9: Make `qa wait` follow sub-agents without losing or replaying replies. Use stable message IDs to exclude earlier replies and omit user messages. Allow five minutes for sleeping or checking sessions to resume, and exit `1` if Mo failed, including at startup.
- 5d36a54: Explain missing mobile app builds before installation starts.
- c5e6db2: Clarify editor setup, MCP connections,
  and the next step after installing skills.
- abd522d: Select saved environments, mobile builds, and Connectors when starting hosted Mo sessions from a coding agent.
- a67cc0c: Fail a click, type, or key press with a clear error when the browser stops responding instead of hanging.
- c5e6db2: Preserve HTTP and HTTPS tunnel destinations across named starts, updates, and saved-state restarts.
- f077e7c: `qa tunnel start --name`, `qa tunnel update`, and `qa tunnel stop --delete` now explain how to recover when a saved tunnel's Connector is not found for the current API key's organization, instead of reporting an unexpected error.
- c5e6db2: Ship the same browser, Android, and iOS skills from both CLIs. Update shared installations and pointers, remove retired skills, and reject older bundles without overwriting newer installed skills.

  Repair mixed installations left by old CLIs, retire their generated mobile Cursor pointer, and warn about unmanaged retired skills. Require changesets for both CLIs when shared skills change and for qa when mo-qa changes.

  Simplify bundled skills and clarify Mo replies, follow deadlines, credentials, messaging, and cleanup.

- c5e6db2: Accept HTTP and HTTPS URL-form tunnel addresses, preserving their scheme and using their hostname and port. Ignore paths, query strings, and fragments before validating destinations.

## 0.35.0

### Minor Changes

- cb1e541: Keep named tunnels registered when `qa tunnel stop` stops their local host, so they can resume with the same saved identity. Use `qa tunnel stop --delete` to revoke and forget a tunnel. Add `--config-dir` to every tunnel command for a shared tunnel state folder.

### Patch Changes

- c43f25c: Report the calling coding agent, such as Claude Code, Codex or Cursor, to Momentic when detected.
- 98f2fec: Share server and API-key option factories and CLI debug setup without changing command behavior.
- c49059c: Reuse an existing Connector tunnel when it reaches the target, and only stop tunnels you started.

## 0.34.0

### Minor Changes

- bfcd681: Support holding and releasing keyboard keys in agent-authored steps for modified clicks.
- b3d9e1f: Support waiting for downloads from coordinate-based clicks.

### Patch Changes

- cec6c70: Report a clear error for iOS Photos destination filenames containing spaces.
- ad108a6: Have the Mo skill use the hosted Momentic tools by default and the `qa` CLI for localhost and private targets that need a tunnel.

## 0.33.0

### Minor Changes

- 1639a55: Add `qa start --slack-channel <channel>` to deliver Mo reports to a Slack channel by ID or name, including PR sessions.
- 5b565cb: Add `qa cases list` and `qa cases describe` to read the test cases Mo observed, with their accounts, prerequisites, steps, statuses, and filed bugs. `qa status` adds `casesReady`, which turns true once the session has stopped and Mo has finished recording test cases.

### Patch Changes

- e34629e: Handle viewer port conflicts, missing app downloads and prompt cancellation, recognize argument errors from duplicate CLI parser installations, stop commands after an upgrade, and keep browser-launch failures recoverable.
- 027a0a7: Recover browser tools from closed or unresponsive sessions and explain missing authentication files.
- 8aca88b: Explain certificate and connection failures during authentication and mobile asset upload, provide clearer guidance for invalid server authentication responses, and avoid retrying failed certificate checks. Improve download reliability after temporary connection failures.
- 72fa69f: Validate report inputs before submission and return actionable feedback for rejected agent tool calls.
- ba06731: Support custom servers without an app UI in sign-in information, local run summaries, and result uploads.
- 6598aaa: Share CLI command registration, startup handlers, error catalogs and npm upgrade orchestration without changing command behavior.
- da1212b: Explain when iOS drag targets resolve to the same location.
- 892b074: Show retry guidance when session billing is temporarily unavailable.

## 0.32.0

### Minor Changes

- 74fd57e: Save named tunnel identities across process restarts. Resume a saved tunnel with `qa tunnel start --name <name>` without an API key. Replace its destinations with `qa tunnel update <name-or-id> <addresses...>` without restarting the host.
- 74fd57e: Tunnel wildcard destinations such as `*.staging.internal:443`, including nested subdomains on the specified port.

### Patch Changes

- 8ba09bd: Retry temporary Windows file locks when starting a tunnel.
- 74fd57e: Collect automatic tunnel connectivity diagnostics and process uptime. Tag reports with the tunnel and organization when available. Keep a bounded local history for later upload. Diagnostic failures do not stop the tunnel.

## 0.31.1

### Patch Changes

- ecc4f0f: When HTTPS traffic is intercepted during sign-in, the error now explains how to trust your corporate certificate with --use-system-ca or NODE_EXTRA_CA_CERTS.
- 7252ef0: Improve inference speed by scaling screenshots appropriately
- 6ba8002: Explain missing inputs and filesystem access failures without internal crash reports. Return a 400 response for malformed JSON requests to the local editor and MCP servers, and keep local project settings when organization settings cannot be reached.

## 0.31.0

### Minor Changes

- fe3eb56: Add pull request and commit references to bug fix and reopen commands.
- 37de26a: Each CLI's pointer block lists only its own skills, and each command rewrites only its own block. The new `devin` target installs skills to `.devin/skills` and writes its pointer in `AGENTS.md`. `qa skills` installs only `mo-qa`. Reinstalling removes skills that this CLI generated earlier and no longer ships, unless another Momentic CLI's pointer in the repository lists the same skills directory.

### Patch Changes

- 193b9f6: Fix send waits timing out after Mo starts a new turn.
- b351774: Mo's Human interaction speed now types at about 120 words per minute.
- 89d309b: Mo's setup actions are less likely to change the wrong item on a crowded page.
- 651e036: A retest you request in Mo now finishes even after the session's time budget is spent.

## 0.30.1

### Patch Changes

- 35b21db: Omit `completed` from `qa send` JSON while preserving its other response fields, and update its help, documentation, and skill guidance. Hide internal Mo wakeups from public read output and latest-message previews while preserving persisted history and stream bookkeeping.
- 756ff1f: Simplify the Mo skill and documentation for sending follow-up messages.

## 0.30.0

### Minor Changes

- d1b3166: Add accept, review, dismiss, fix, and reopen commands for finding triage. Bug
  output includes lifecycle status and dismissal reason. Legacy set-status values
  keep their meaning; ambiguous short bug IDs require the exact finding name.
- 4be9109: Add `qa start --no-test-cases` to skip Mo's observed test cases, which are recorded in the background from agent activity.
- ef1d07f: Improve browser session reliability and cleanup.

### Patch Changes

- 7c4720c: Fix `qa tunnel start`, `list`, and `stop` in the standalone binary, which reported running tunnels as unreachable and failed detached starts.

## 0.29.0

### Minor Changes

- 207d019: Remove test-case data from CLI reports and status output.

  Expose the root agent's explicit completion flag in status, read, wait, and
  report JSON, independently of session lifecycle and agent verdicts.

- 0d3da20: Give each bug a shell-safe `id` next to its name in `qa status --full`, `qa bugs`
  output, and reports. Add `qa bugs describe <session-id> <bug>` for one bug's
  full details; it and `qa bugs set-status` accept the id or the exact name.

  `qa status --full` now lists bugs (id, name, kind, summary) with counts, the
  latest message, and the blocker reason, and omits verdicts. Add `--output <file>`
  to `qa status`, `qa bugs list`, and `qa bugs describe`.

- 0d3da20: `qa report` always exports and always includes Mo finding links. When Mo is not
  done, it warns on stderr that the report may be partial and lists the warning in
  `report.json` `warnings`. `--require-idle` is no longer needed; it is accepted
  and ignored so existing scripts keep running.
- 0d3da20: CLI JSON now reports the session's state as one `status` field, the word the web
  UI shows (`running`, `needs_you`, `findings`, `ready`, …). It replaces
  `displayState`, `sessionState`, and the legacy `state` in `qa status`,
  `qa read --json`, `qa wait --json`, `qa send`, and the `report.json` summary.
  The API is unchanged, so older `qa` versions keep working; scripts that parse
  this CLI's JSON should read `.status`.
- 6e974f3: Show session progress in `qa status`: test case outcomes, suspected bugs, active sub-agents and testing-clock minutes. `--full` also lists each sub-agent.

### Patch Changes

- 754e33f: A plain `qa send` now answers Mo's open question card, and `qa read`, `qa wait` and `qa send --wait` print how to answer a pending question.
- 3de8c28: Include culprit changes and source links in exported bug reports.
- 3441217: Retry uploads after temporary network and server failures.
- 4fb860c: Update validation security protections while preserving existing bulk request sizes.
- 15d99c9: `qa read`, `qa wait` and `qa send --wait` list every open Mo question card with its id. `--question-id` no longer fails for a card that is not open; the text is sent as a normal message.
- 21b628d: `qa status` no longer prints `attentionPending` (`status: "checking"` means the same), and help and the bundled `mo-qa` skill describe `checking` as an unknown outcome.
- 0d3da20: Show the JSON each command prints in its `--help`.
- 0d3da20: Fix `qa` output being cut off at 64 KB when stdout is a pipe, such as `qa status --full | jq`.
- 6e974f3: `qa report` prints each warning once and names the artifact type in download errors, the issue draft says "Not captured." when no page URL was recorded, and `qa stop --subagents` no longer implies exporting after stopping. `qa send` takes the session ID as its first argument, like the other session commands; `--session-id` still works.
- 0d3da20: Accept `--json` on commands that always print JSON, list each effort's testing time in `qa start --help`, note that sub-agents take time to shut down after `qa stop --subagents`, and say a stopped session's report covers work up to the stop.
- 0d3da20: `qa version` no longer suggests upgrading when the installed CLI is newer than
  the server's latest release.
- 52d6e82: Recover interrupted mobile sessions and give restarted device drivers time to become ready.

## 0.28.0

### Minor Changes

- 9b188e3: Let Mo ask questions while continuing work, and answer specific questions from the CLI.

### Patch Changes

- 360bd47: Recover more reliably from temporary recording upload failures.
- acdcad5: Include the connector enrollment log when qa tunnel start fails.

## 0.27.1

### Patch Changes

- 4ba58ae: Show the real Connector error when qa tunnel start fails on Windows, instead of a temporary directory cleanup error.
- 3847c4f: Make tunnel startup easier to read, with clear next steps and JSON output for scripts.

## 0.27.0

### Minor Changes

- e45b0f4: Add qa unarchive to restore archived Mo sessions and continue the conversation.

## 0.26.0

### Minor Changes

- 01fb23f: Add `qa start --effort low|medium|high|max` to choose testing effort. Effort sets the session's default concurrency and testing time; medium is the default.

### Patch Changes

- 2cd024b: Explain tunnel target mismatches with actionable diagnostics when starting a session or navigating.

## 0.25.0

### Minor Changes

- beb0def: Export complete bug reports with available videos, screenshots, browser logs, and structured evidence for coding agents.

## 0.24.0

### Minor Changes

- e39bbb2: Choose regular or large browsers with --size when starting Mo sessions.
- 9a26778: Added command to set bug statuses

### Patch Changes

- ab40d1d: Honor HTTP_PROXY, HTTPS_PROXY, and NO_PROXY for API requests.
- 7505bee: Let Mo finish reproducing bugs without a time limit.

## 0.23.0

### Minor Changes

- a6b1c24: Add configurable session-level budgets

### Patch Changes

- 5fcd66a: Fix `qa tunnel start` failing immediately on Windows, and let `qa upgrade` update the Windows release binary in place.

## 0.22.2

### Patch Changes

- fb8b9b4: Better support for public GitHub repositories.

## 0.22.1

### Patch Changes

- 8606f47: Show login and site protection requests in Mo CLI output and report when user input is needed to continue.

## 0.22.0

### Minor Changes

- 6ba389c: Enable WebGL when starting browser sessions with --webgl.

## 0.21.1

### Patch Changes

- 34dad77: Include pending attention status in compact session status output.

## 0.21.0

### Minor Changes

- 7658486: Updates to session startup and validation.

## 0.20.2

### Patch Changes

- dd45470: Add a one-time Node.js compatibility build for Windows Server 2016.

## 0.20.1

### Patch Changes

- e114377: Keep failed checks visible in reports and distinguish sub-agent execution status from its last submitted result.

  Default new Momentic web sessions to Turbo while preserving organization and mobile restrictions.

## 0.20.0

### Minor Changes

- 203dad2: Start Mo sessions for GitHub pull requests from the CLI with focused testing, preview discovery, and code diagnoses in bug reports. Supply curated local patches from the PR checkout when pushing is disallowed; the CLI reads their base revision from local HEAD.

  The QA skill leaves flow selection, test cases, and delegation to Mo within the user's scope and budget, while coding agents handle access and host coordination.

## 0.19.3

### Patch Changes

- bd15974: Security fixes.
- 66c5f71: Show a clear, actionable error instead of a crash when the skills command can't write to a read-only instructions file or skills directory.
- 428b6d1: `qa start` now shows the API's validation message (for example, an unknown environment name) as a user-facing error instead of reporting it as an unexpected CLI failure.
- 7cd63a7: Remove the --granularity option from qa start. Describe the desired test depth in the session brief.
- e719941: Fix the Mo CLI crashing on startup on Windows, including GitHub Actions runners.

## 0.19.2

### Patch Changes

- 9f0cd97: Unify session state across `qa read`, `qa status`, and `qa report`: `displayState` now reports the same UI-visible session state on all three commands, `sessionState` and `state` carry the lifecycle state everywhere, and `status.state` switches from the display word to the lifecycle word.

## 0.19.1

### Patch Changes

- 9fcca29: Upgrade finishes the mo-to-qa rename automatically and qa doctor runs the same checks as momentic doctor.

## 0.19.0

### Minor Changes

- ede7955: Add `qa doctor` for install diagnostics, make the npm wrapper self-heal missing platform binaries (MO_BINARY_PATH override, on-demand install, package-manager-aware repair hints, Windows ARM64 to x64 fallback), and rename the command and installed binary to `qa` on every channel: the npm package drops its `mo` shim (npm removes it on update) and the standalone installer writes `qa` instead of `mo`. Releases keep publishing `mo-<target>` GCS aliases so installed `mo` binaries can still self-upgrade; an old `mo` file keeps its name after upgrading.

## 0.18.0

### Minor Changes

- 566b892: Add `mo start --interaction-speed` with `default` and `human` browser pacing options.

### Patch Changes

- f6e56d5: Update npm page copy and package metadata: descriptions, keywords, homepage, bugs, and README headers.
- 8cc3a5e: Start a Mo session with `qa <url>` (or `mo <url>`), e.g. `npx qa https://your-app.com`.

## 0.17.0

### Minor Changes

- 2698901: Add a `mo wait` command to wait for a session to finish or ask for input.
- 387a76c: Install the Mo CLI with `npm install -g qa`, including binaries for macOS, Linux, and Windows.
- 6110d03: Remove the deprecated --momentic-mode option; Mo always uses Momentic browser tools. Remove this option from existing commands.

### Patch Changes

- ca82255: Failed commands now print a machine-readable error line to stderr with a stable error code for scripts and CI, and every failure exits with a consistent code.
- e17599c: Add the `mo cost <session-id>` command for inspecting session costs.
- 2fab330: An API key that was copied incompletely (for example with a trailing "…") is now reported as an invalid key instead of a network error.

## 0.16.0

### Minor Changes

- 0aa1bc1: Add session environment variables from local files or selected process variables.

### Patch Changes

- 5f0027e: Update Mo's QA skill to include mo update.

## 0.15.0

### Minor Changes

- 4ce7658: Add `mo upgrade` to replace the installed binary with the latest checksum-verified release, and prompt to run it when a newer version is available.
- 7f0d459: Allow Mo sessions to start in a selected cloud environment.

## 0.14.0

### Minor Changes

- 2ba4e90: Bundle the Momentic coding agent skills with the CLIs. Install them with momentic skills, momentic-mobile skills, or mo skills. The CLI asks once when an upgrade ships newer skills, and init and the wizard offer skills and MCP setup.

### Patch Changes

- 1690ce3: Installed `SKILL.md` files end with a footer that names the CLI version and skills version that generated them.

## 0.13.0

### Minor Changes

- 5049de0: Add the mo report command to export findings and reproduction videos.

### Patch Changes

- b1b545c: Update bundled dependencies to address a security advisory.
- a1efdc8: Keep mo status polling focused on root test cases, bugs, and signed-off verdicts.

## 0.12.0

### Minor Changes

- a492973: Keep Mo CLI responses compatible with new server states and message roles.
- 816be7d: Make mo status compact by default and use --full for the latest message and complete findings.

## 0.11.2

### Patch Changes

- b9f51c8: Remove the obsolete repository option now that GitHub access follows the organization's app installation.
- 055f67a: Add `mo stop --subagents` to stop running and queued sub-agents without closing their conversations.

## 0.11.1

### Patch Changes

- 6b86c95: Correct CLI sign-in hints for each published command.

## 0.11.0

### Minor Changes

- 5b5ea0e: Add a version command that checks for the latest available Mo functionality.

## 0.10.1

### Patch Changes

- e1be0d8: Allow Mo sessions to set a maximum sub-agent concurrency.

## 0.10.0

### Minor Changes

- 2d52f12: Add login and logout commands that share credentials with the other Momentic CLIs.

## 0.9.0

### Minor Changes

- b571f95: Allow Mo sessions to opt into read-only context from a connected GitHub repository.
- 9805314: Add managed Connector tunnels for exposing local applications to Mo, with background lifecycle and explicit list and stop commands.

## 0.8.0

### Minor Changes

- fd52af5: Add Connector tunnel support to mo start.

## 0.7.0

### Minor Changes

- a40f83c: Add a Mo session granularity setting for explore-agent coverage.

## 0.6.0

### Minor Changes

- d2a930c: Allow Mo sessions to start with configurable session settings.
- 3998eba: Add the mo archive command for stopping and archiving a session.

### Patch Changes

- 79c5615: Reject messages sent to archived Mo sessions.

## 0.5.0

### Minor Changes

- 4e89896: Add `mo send --wait <duration>` to return session output at the next attention boundary.

## 0.4.0

### Minor Changes

- f8e8ff6: mo send now steers a live Mo turn: mid-turn messages are injected at the next tool-step boundary instead of waiting for the turn to end, and CLI messages show a "Sent from the CLI" label in the web transcript

### Patch Changes

- 73d0e4e: Show files attached to Mo messages in `mo read`/`mo status` output, and refuse symlinked sources in `mo download`.
- 7add1ae: mo send now stops an active turn before it sends the new message, and Mo continues from saved history.

## 0.3.0

### Minor Changes

- 6160bdc: Add `mo read` with realtime waiting, timeout handling, history replay, and structured output.

## 0.2.0

### Minor Changes

- bf7edf3: Add a send command for messaging existing Mo sessions.
- c14fb32: Add `mo upload` to copy a local file onto a Mo session machine.
- e4abf6a: Add file downloads from Mo session machines to the Mo CLI.

### Patch Changes

- 4c7d62d: Remove the `why-is-node-running` dependency so that CLI installs no longer fail when the package manager blocks it as an untrusted release

## 0.1.0

### Minor Changes

- 6b3140c: Add `mo start` to start a Mo session from the CLI.
- 6b3140c: Add `mo stop` to stop a running Mo session from the CLI.

## 0.0.2

### Patch Changes

- eef26e4: Support Alpine and other musl-based Linux distributions.

## 0.0.1

### Patch Changes

- 46b7f18: Publish standalone mo binaries for macOS, Linux, and Windows.
