# Why the MCP nightly lagged, and how to keep it current

Checked on 2026-12-07.

## Where the two builds stood

| Build | Version | Published |
| --- | --- | --- |
| Fork nightly (`Michael-Obele/zed`) | `v1.27.0+nightly.65e323aa…` | 2026-11-06 |
| Official Zed stable (`zed-industries/zed`) | `v1.31.0` | 2026-12-02 |

The fork was four stable releases behind. Upstream shipped `v1.28.1`
(2026-11-11), `v1.29.1`/`v1.29.2`/`v1.29.3` (2026-11-18 to 2026-11-20),
`v1.30.2` (2026-11-25) and `v1.31.0` (2026-12-02) in that gap.

## What happened

1. **The last build was 2026-11-06**, from `v1.27.0` (commit `65e323aa`).
2. **The scheduled runs from 2026-11-07 to 2026-11-11 did nothing.** The
   `mcp-nightly` runs on those days finished in about two minutes: `main` was
   already at `v1.27.0` and `prepare` found the release tag for that commit, so
   `should_build` was false. They were healthy no-ops.
3. **`v1.28.1` landed upstream on 2026-11-11 at 19:08 UTC.** The last
   `mcp-nightly` run was at 15:06 that day, and the last scheduled run of any
   workflow in the fork was at 22:22. Nothing ran `mcp-nightly` after that, so
   `v1.28.1` was never picked up.
4. **No workflow in the fork has been triggered since 2026-11-11.** The API
   reports `mcp-nightly` and `Sync upstream` as `active`, not
   `disabled_inactivity`, `disabled_fork` or `disabled_manually`, and there is
   no queued or in-progress run. GitHub does not expose a reason through the
   API for a schedule that simply stops. The documented mechanism that fits is
   GitHub pausing scheduled workflows (public forks are the documented case),
   although the documented 60-day inactivity window does not match a 26-day
   gap, so an account- or repository-level Actions interruption on 2026-11-11
   cannot be ruled out.
5. **Even if the schedule had fired, the automatic sync would have failed on
   its own.** A test merge of `v1.31.0` into `main` (`65e323aa`) conflicted on
   four files:
   - `.rules` (upstream renamed it to `AGENTS.md` in #66716; the fork still
     modified `.rules`)
   - `crates/zed/Cargo.toml`
   - `crates/zed/RELEASE_CHANNEL`
   - `script/bundle-linux`

   `mcp-nightly`'s `sync` job auto-resolves only `RELEASE_CHANNEL`, so it
   would have aborted before pushing or building.

Two failures compounded each other: the schedule stopped, and the merge path
had drifted far enough that it could no longer complete unattended.

## What was changed to fix it

- Merged `v1.31.0` into `main` and resolved the four conflicts with the policy
  in `docs/fork-sync.md`:
  - `RELEASE_CHANNEL` stays `nightly`.
  - `crates/zed/Cargo.toml` takes upstream (`version = "1.31.0"`) and re-applies
    `default-run = "zed-nightly"` and `[[bin]] name = "zed-nightly"`.
  - `script/bundle-linux` takes upstream and re-applies the `zed-nightly` build
    flag and binary paths, keeping upstream's `remote-server` rename.
  - `.rules` is deleted in favour of upstream's `AGENTS.md`.
- Verified every marker the `prepare` job guards before pushing:
  `MentionUri::ContextServer`, the fork URLs in `auto_update.rs` and
  `install.sh`, the "unofficial" wording, `RELEASE_CHANNEL=nightly`,
  `APP_NAME = "Zed-Nightly"`, the two `crates/zed/Cargo.toml` entries, and the
  two `script/bundle-linux` patterns.

## How it is prevented from silently lagging again

- **`.github/workflows/nightly-watchdog.yml`** runs every three hours. It
  compares the base version of the newest fork release with
  `zed-industries/zed`'s latest stable tag. When the nightly is behind, it
  dispatches `mcp-nightly` (unless a run is already queued or running) and
  keeps an issue titled "Nightly build is behind upstream stable" open until a
  release based on the new tag exists. It closes the issue itself after that.
- **Merge small and often.** The four conflicts existed because four releases
  were merged at once. Daily syncs conflict less and are easier to resolve.
- **External trigger for the worst case.** A GitHub schedule that is paused
  cannot dispatch itself, and the watchdog rides the same schedule. From a
  machine or worker outside GitHub, run this whenever the nightly is stale:
  `gh workflow run mcp-nightly --repo Michael-Obele/zed` (a `workflow_dispatch`
  run publishes both architectures). Keep it in the user's own cron or a
  Cloudflare Worker if GitHub's schedule ever stops again.
- **Check the freshness, not just the workflow state.** The failure mode here
  left every workflow green and `active`. Only the release date exposed it.

## Recovery run

The merge was pushed to `main` and `mcp-nightly` was dispatched with
`skip-sync` so it builds `v1.31.0` for `x86_64` and `aarch64` and publishes a
new prerelease.
