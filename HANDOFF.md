# HANDOFF — edge-react-gui

**Generated:** 2026-07-21
**Reason:** 76-fun Thelio to System76 for NVMe repair; work continues elsewhere.
**Repo path on origin machine:** /home/paul/go/src/github.com/EdgeApp/edge-react-gui
**Remote:**
- `origin` → https://github.com/EdgeApp/edge-react-gui.git (fetch/push) — **upstream**
- `fork` → https://github.com/PaulSnow/DXC--edge-react-gui.git (fetch/push) — **Paul's fork**

Note the inverted naming: unlike the other three repos in this set, here `origin` is the
real EdgeApp repo and the personal fork is called `fork`.

## 1. What this repo is

Edge Wallet's React Native application — the full mobile GUI (iOS + Android) for the Edge
cryptocurrency wallet, version 4.41.0. It consumes `edge-currency-accountbased` and the
native chain bindings as dependencies.

This checkout is **a fork with local work**, not a plain reference clone. The branch
`Edge-Wallet-Intergration` carries one local commit on top of EdgeApp's `develop` line.
It is upstream third-party software; Paul's contribution here is narrow.

## 2. Current work in flight

The tree is clean and fully pushed — nothing is in flight, nothing is at risk on the
failing disk.

The single local commit (`d64cb41f2`, "Add HUSH cryptocurrency integration") is tiny and
purely wiring: two lines added to `src/components/services/EdgeCoreManager.tsx` and one
to `src/util/corePlugins.ts`, registering the HUSH plugin so the app loads it. The real
implementation lives in the sibling repos.

This checkout exists as **the app-side integration point of a four-repo HUSH effort**.
HUSH is a Zcash fork, so the work spans: the plugin in `edge-currency-accountbased`, this
GUI wiring, the native binding fork `react-native-hush`, and its parent
`react-native-zcash`. Resume all four together — this repo alone does nothing useful.

## 3. State at handoff

- **Branch:** Edge-Wallet-Intergration (upstream: **none — no tracking branch configured**)
- **Uncommitted changes:** none — clean tree
- **Unpushed commits:** none — fully pushed. `git status -sb` cannot confirm this because
  no upstream is set, but `git branch -a --contains d64cb41f2` shows the commit present
  on `fork/Edge-Wallet-Intergration`. On the new machine, set tracking once:
  `git branch -u fork/Edge-Wallet-Intergration`
- **Recent commits:**

```
d64cb41f2 Add HUSH cryptocurrency integration
ac76de526 Merge pull request #5866 from EdgeApp/jon/fix/paybis-sell-2
c92ea7a2c Only include `oneTimeToken` on first webview open
bdddef0df Fix Paybis sell for US users
6abcc0dbc Merge pull request #5868 from EdgeApp/matthew/qr-code
```

Last local commit: 2025-12-13 (Paul Snow).

## 4. Claude setup

No Claude configuration in this repo. There is no `CLAUDE.md`, no `.claude/`, and no
`.mcp.json`.

Two adjacent agent-config artifacts exist, both upstream-authored, neither read by Claude
Code automatically:

- **`AGENTS.md`** (53 lines, repo root). Substance:
  - **Use Yarn v1, not npm**, for all package management and script execution.
  - Commands: `yarn lint`, `yarn fix`, `yarn test`, `yarn watch`, `yarn verify`,
    `yarn precommit`, `tsc`; single test via `yarn test --testNamePattern="..."`.
  - Style: Prettier with single quotes, no semicolons, no trailing commas, 80-char width;
    `simple-import-sort`; TypeScript required with no `allowJs`, avoid `any`; functional
    components with hooks, **prefer `useHandler` over `useCallback`**; `.tsx` for
    components, `.ts` for utilities/hooks; use the `EdgeText` / `Paragraph` / `SmallText`
    / `WarningText` components instead of raw text; custom hooks in `src/hooks/` named
    `use*`; Jest + React Native Testing Library with tests in `__tests__/`.
  - Git: imperative subject, capitalized, max 50 chars, no period; body wrapped at 72
    explaining what/why; every commit standalone and building; interactive rebase before
    PR; `git commit --fixup <hash>` then `rebase -i --autosquash` for review feedback.
  - Branch dependencies: pseudo-merge commits titled `future! branch-name` for unmerged
    dependencies, PRs kept as drafts until those land, `git rebase --onto` to update.
- **`.cursor/rules/component-export.mdc`** — a Cursor editor rule about component export
  style, plus a `.cursorignore`.

If you want Claude to honour these on the far end, symlink or copy `AGENTS.md` to
`CLAUDE.md` — do not duplicate the content by hand.

## 5. Directives and conventions

Verified against `package.json`. **This repo mandates Yarn v1** — `packageManager` is
pinned to `yarn@1.22.22` and `AGENTS.md` says so explicitly.

| Task | Command |
| --- | --- |
| Install | `yarn install` |
| Lint | `yarn lint` (`eslint . --concurrency=auto`) |
| Autofix | `yarn fix` (lint --fix + `yarn-deduplicate`) |
| Typecheck | `tsc` |
| Tests | `yarn test` (`TZ=America/Los_Angeles jest`) |
| Watch tests | `yarn watch` |
| Full verify | `yarn verify` (lint → typechain → tsc → test) |
| Metro bundler | `yarn start` (`react-native start`) |
| Run Android | `yarn android` or `yarn android:dev` |
| Run iOS | `yarn ios` |
| iOS pods | `yarn prepare.ios` (`pod repo update; pod install`) |
| Configure env | `yarn configure` |
| E2E | `yarn maestro`, `yarn maestro:ios`, `yarn maestro:android` |

- **Node version:** `engines` requires **Node >= 18**. There is no `.nvmrc`, so no exact
  pin — Node 18 or 20 LTS.
- **Lint/format:** ESLint via `eslint.config.mjs` (flat config) + Prettier
  (`.prettierrc.json`) + `.editorconfig`. Kotlin/Java/Swift have their own formatters
  (`yarn fix-kotlin`, `yarn fix-java`, `yarn fix-swift`), plus `.groovylintrc.json`.
- **Husky pre-commit** runs `yarn precommit`: localize → update-eslint-warnings →
  lint-staged → `tsc` → tests. Expect commits to be slow.
- **`prepare`** runs `husky install && ./scripts/prepare.sh`, which applies the `patches/`
  directory. A bare install is not enough.
- **`.npmrc`** and `.yarnrc` are present; `.yarnrc` sets `--ignore-scripts true`.
- **Config files:** `env.json` (and an encrypted `env.json.enc`) plus
  `deploy-config.sample.json` — the app needs `env.json` present to run.

## 6. Resuming on another machine

1. **Clone fresh rather than copying this directory.** The origin machine has a failing
   NVMe; a fresh clone from GitHub is the trustworthy copy. Recreate both remotes with
   the same names so the tooling and this document still make sense:
   ```
   git clone https://github.com/EdgeApp/edge-react-gui.git
   cd edge-react-gui
   git remote add fork https://github.com/PaulSnow/DXC--edge-react-gui.git
   git fetch fork
   git checkout -b Edge-Wallet-Intergration fork/Edge-Wallet-Intergration
   git branch -u fork/Edge-Wallet-Intergration
   ```
2. **Credentials.** Both remotes are **HTTPS, not SSH**, so the deleted `~/.ssh` does not
   block you. `~/.aws` and `~/.gnupg` were deleted too — if commit signing was configured,
   `git commit` will fail until you re-import a GPG key or run
   `git config commit.gpgsign false`. Pushing needs a GitHub PAT or `gh auth login`.
   Deployment (`yarn deploy`, Fastlane, the Jenkinsfile) will additionally need AWS and
   signing credentials that are **gone** — treat release/deploy as unavailable until
   those are re-provisioned.
3. **Install dependencies.** `node_modules/` is gitignored and is **not** in any archive.
   ```
   yarn install
   ```
   Use Yarn v1 (`corepack enable` will honour the pinned `yarn@1.22.22`). Do not use npm
   here — it will fight the committed `yarn.lock` and the deduplication step.
4. **Provide config.** Copy or decrypt `env.json` (there is an `env.json.enc` in-repo) and
   run `yarn configure`. Without this the app will not boot.
5. **Verify JS-only first** — no native toolchain needed:
   ```
   tsc
   yarn lint
   yarn test
   ```
6. **Native builds are the heavy part.** This is a React Native app:
   - **Android:** JDK 17, Android SDK + NDK, Gradle. `yarn android` builds and installs to
     a device/emulator; `yarn android:release` for a release APK.
   - **iOS:** macOS only — Xcode plus CocoaPods. Run `yarn prepare.ios` (`pod install`)
     before `yarn ios`. The HUSH/Zcash native bindings pull in `ZcashLightClientKit`, so
     the first pod install is slow and disk-heavy.
   If the replacement machine is not a Mac, only the Android path is available.
7. **Confirm the HUSH wiring survived:** `git log --oneline -1` should show `d64cb41f2`,
   and `grep -rn -i hush src/util/corePlugins.ts src/components/services/EdgeCoreManager.tsx`
   should return three lines.
