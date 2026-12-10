# qa

The CLI for Mo, Momentic's autonomous QA agent.

```bash
$ npm i qa@latest
```

Point Mo at a URL. It explores the app in a real browser and reports its
findings, with reproduction steps and a recording for every bug it reproduces.

```bash
qa start "test https://your-app.com"
```

![A Mo session report: bug found while exploring, with reproduction steps and
a recording](https://raw.githubusercontent.com/momentic-ai/qa/main/mo-report.png)

[momentic.ai/mo](https://momentic.ai/mo)

Requires Node 22.12+ or 24+ and a Momentic account (`qa login`).
[Sign up](https://momentic.ai/mo) to create one.

Using a coding agent? `qa skills --target claude-code` installs only `mo-qa` and
adds a pointer block to the agent's instructions. Replace `claude-code` with
your agent's target. Rerunning it refreshes the skill files and updates that
block. The skill preserves the requested interface and defaults to the CLI. For
CLI sessions, private targets need a tunnel. Hosted sessions for private targets
need an existing authenticated connection and an online Connector that can reach
them. See the
[Mo routing guidance](https://github.com/momentic-ai/skills/blob/main/skills/mo-qa/SKILL.md#run-qa-with-mo).
The CLI path does not require hosted OAuth.

## Install

Install the CLI globally:

```bash
npm install -g qa@latest
qa --help
```

Or run it without a global install:

```bash
npx qa@latest --help
```

The npm package is `qa`. It installs a compiled `qa` binary for your system and
exposes the `qa` command. The standalone installer
(`curl -fsSL https://cli.momentic.ai/qa | sh`) also installs `qa`. Releases
before 0.18 named the command `mo`.

The npm launcher requires Node.js 22.12 or later in the 22.x series, or Node.js
24 or later. Binaries are available for macOS ARM64/x64, Linux ARM64/x64 (glibc
and musl), and Windows x64. Linux musl requires `libstdc++`. Keep optional
dependencies enabled so npm can install your system's binary.

## Web

`qa web <command>` runs the version-matched Momentic web CLI; `qa install web`
installs its runtime pack ahead of time. Existing `momentic` installations
remain available.

## Mobile

`qa mobile` installs the version-matched mobile runtime pack on first use;
`qa install mobile` installs it ahead of time. A valid installed pack supports
offline mobile CLI commands. Local Android runs still require the Android SDK,
ADB, and a JDK. `qa cache prune` retains all mobile pack versions so running
sessions can continue reading their assets. The standalone `momentic-mobile`
command remains available.

## Authentication

Sign in once to share credentials with the Momentic CLIs:

```bash
qa login
qa logout
```

Credentials are saved to `~/.momentic/auth.json`. Existing credentials from
`momentic login` or `momentic-wizard login` are reused automatically. You can
also provide `MOMENTIC_API_KEY` or `--api-key` for a single command.

## Update

Update a global npm installation with:

```bash
npm install -g qa@latest
```

For a project dependency, update `qa` with your project's package manager.
`qa upgrade` prints these instructions without replacing npm-managed files.

## Uninstall

For npm installs, `qa uninstall` prints package-manager instructions without
removing npm-managed files. Run `npm uninstall -g qa` for a global npm install.
For a project install, use its package manager from the project root, e.g.
`npm uninstall qa`, `pnpm remove qa`, or `yarn remove qa`. For the Windows
Server 2016 Node compatibility package, replace `qa` with `@momentic/qa-node`.
Add the same `--prefix <prefix>` if you installed with a one-off prefix.

For the standalone curl install, `qa uninstall` removes the `qa` binary. Saved
CLI data stays in place. Remove project installs with the project's package
manager.

## Troubleshoot

Run `qa doctor` to print the install method, resolved binary path, every
`mo`/`qa`/`momentic` executable on your `PATH`, and the one that wins. Include
the output when reporting a CLI problem.

- `npm install -g qa@latest` fails with `EEXIST` if a file named `qa` already
  exists in npm's global bin directory. Check `ls -la $(npm prefix -g)/bin` and
  remove the stale entry; do not pass `--force`.
- `qa` 0.17.x also installed a `mo` command. Updating removes it.
- A curl install from before the rename left `mo` at `$HOME/.local/bin/mo`.
  `mo upgrade` still downloads new releases, but the file keeps the `mo` name.
  Remove it and rerun the installer to switch to `qa`.
- If a standalone `mo` and the npm package coexist, the first on `PATH` runs. In
  a shell that already ran the old command, run `hash -r` to clear the cached
  path.
- `npx mo` is not Momentic; the `mo` package on npm is a different project. Use
  `npx qa@latest`.

See the [Mo CLI reference](https://docs.momentic.ai/cli-reference/mo/overview)
for commands and examples.
