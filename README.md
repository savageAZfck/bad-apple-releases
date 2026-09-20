# Bad Apple — Public Beta

Bad Apple is a sovereign, local AI operating-system layer for macOS. It runs the
model on your Apple Silicon Mac, keeps prompts and actions off rented cloud GPUs,
and gives you a native menu-bar assistant, local voice/TTS, a hash-chained audit
ledger, Secure Enclave–signed checkpoints, a deterministic governance council,
and a brake-only watchdog — all without sending your data anywhere after the
models are downloaded once.

This repo holds public release artifacts only. The development source stays
private.

## What’s new in 0.3.0

- **Council of Minds.** Fourteen deterministic strategist seats (Buffett, Dalio,
  Musk, Jobs, Sun Tzu, Clausewitz, Musashi, Machiavelli, Napoleon, Hannibal,
  Aurelius, Boyd, Genghis, Patton) vote on every gated action as an 8-feature
  vector — risk, reversibility, blast radius. Majority passes, dissent is
  preserved on the ledger, and contested votes escalate to you. No seat is a
  language model; you cannot prompt-engineer arithmetic. Ask them directly with
  `badapple "council <question>"`.
- **Curious reads its own governance receipts.** The bounded self-improvement
  loop now mines council deliberations and dissent-vs-outcome history for
  calibration before proposing changes.
- **Curious proposals in the Control Center.** Review, apply, reject, archive,
  or roll back self-improvement patches from the dashboard, with autopilot
  levels (off / suggest / safe-apply / full).

## Also in the 0.2.x line

- **Sovereign ledger layer.** An independent process re-verifies the primary
  audit chain (all historical formats), writes a second HMAC-chained copy, and
  signs daily Merkle checkpoints through the Secure Enclave identity agent.
- **IFY watchdog.** Learns behavioral baselines over the ledger through phased
  gestation (~28 days), flags novel and forged events, and can pull the kill
  switch — it can brake but never steer.
- **Respawn state snapshots.** `/var/lib/bad_apple` is versioned into a
  content-addressed store daily, so ledgers, checkpoints, and runtime state can
  be reverted to any prior snapshot.
- **Signed releases.** Every artifact ships with a SHA-256 checksum and a cosign
  sigstore bundle; the built-in updater verifies a pinned public key that is
  never fetched over the network.
- **Web Control Center.** A loopback-only dashboard at `127.0.0.1:8787` —
  organism vitals, agent tasks, memory facts, models, personas, MCP servers,
  ambient/ocular context, and live metrics.

## Download the latest beta

**[Bad Apple 0.3.0 — Download `Bad_Apple-0.3.0-unsigned.zip`](https://github.com/savageAZfck/bad-apple-releases/releases/download/v0.3.0/Bad_Apple-0.3.0-unsigned.zip)**

Or view the release page with notes, checksums, and signatures:
**[Bad Apple v0.3.0 release](https://github.com/savageAZfck/bad-apple-releases/releases/tag/v0.3.0)**

Older releases: https://github.com/savageAZfck/bad-apple-releases/releases
Latest release: https://github.com/savageAZfck/bad-apple-releases/releases/latest

## What you get

- **Local MLX inference** — 7B Qwen 2.5 Coder by default, 9B/32B/70B options,
  and a 0.5B fast tier for simple queries. Bad Apple reads live memory pressure
  and recommends the largest model your Mac can carry.
- **Council-gated actions** — destructive tools are proposed, voted on, and
  ledgered; nothing runs without the math saying yes.
- **Certifiable air-gap** — `badapple cert` runs the certification suite:
  socket audit of live processes, ledger chain verification, firewall state,
  and more. P2P and Hub downloads are off by default.
- **Cryptographic receipts** — hash-chained ledger, sovereign re-verification,
  Secure Enclave Merkle checkpoints, and a standalone offline verifier.
- **Native voice and TTS** — speak to it, and it speaks back. Siri and
  Shortcuts integration included.
- **Full tool system** — files, shell, AppleScript, Shortcuts, screen capture,
  vision, Spotlight, workspace watching, ambient context, git ops, and MCP
  servers — all behind a declarative `policy.yaml`.
- **Persistent agent tasks** — multi-step goals that plan, act, observe, pause
  for approvals, and resume.
- **Web Control Center** at `127.0.0.1:8787` plus a native menu-bar app, CLI
  (`badapple`), personas, semantic cache, and local RAG over your documents.
- **Bounded self-improvement** — the Curious loop audits its own runtime and
  proposes source patches, gated by your autopilot level.
- **Optional P2P mesh** — encrypted memory sync, delegated inference to trusted
  peers, and model-weight transfer between instances. Off unless you enable it.

## Requirements

- macOS 26.0 or later.
- Apple Silicon (M1 or newer).
- **8 GB of unified memory** minimum; **16 GB** recommended. The 7B model uses
  about **4 GB** at peak.
- **40 GB free disk** for the OS, model cache, and swap. The 7B weights are
  about **4–6 GB** cached.

## Install

The easiest install is Homebrew:

```bash
brew tap savageAZfck/bad-apple https://github.com/savageAZfck/homebrew-bad-apple
brew install --cask bad-apple
```

Or manually:

```bash
unzip Bad_Apple-0.3.0-unsigned.zip
cd Bad_Apple-0.3.0-unsigned
sudo ./install.sh
```

The installer runs a friendly preflight (macOS version, Apple Silicon, RAM,
disk, model cache), copies `Bad Apple.app` into `/Applications`, installs the
system LaunchDaemons and user LaunchAgents, tunes the KV cache to your Mac's
RAM, and verifies the platform is live — rolling back automatically if the
readiness check fails.

> **You only need the terminal for install.** Day-to-day use is the menu bar
> app, voice, and the web Control Center. The `badapple` CLI is there for
> scripting and diagnostics.

## Verify your download

Every release ships `checksums.txt` and `*.sigstore.json` bundles signed with a
pinned cosign key (`cosign.pub` on each release):

```bash
shasum -a 256 Bad_Apple-0.3.0-unsigned.zip   # compare to checksums.txt
cosign verify-blob --key cosign.pub \
  --bundle Bad_Apple-0.3.0-unsigned.zip.sigstore.json \
  Bad_Apple-0.3.0-unsigned.zip
```

The built-in updater (**Bad Apple → Check for Updates**) does both checks
automatically before installing.

## First run

Bad Apple is intentionally air-gapped: the daemon sets `HF_HUB_OFFLINE=1` so it
only loads cached model weights.

- **Already have the model cache?** Bad Apple starts immediately.
- **Want to download models?** Open the menu bar → **Models** → allow
  downloads, or seed the cache manually:

  ```bash
  BADAPPLE_ALLOW_DOWNLOADS=1 badapple-fetch mlx-community/Qwen2.5-Coder-7B-Instruct-4bit
  ```

## Important notes

- Bad Apple is **unsigned and not notarized** — intentionally. Notarization
  would upload the binary to Apple, which conflicts with the local-privacy
  goal, and a revoked cert can't kill what was never signed.
- Homebrew strips the quarantine flag during install. For manual installs:

  ```bash
  xattr -dr com.apple.quarantine "/Applications/Bad Apple.app"
  ```

- This is a **public beta**. Expect rough edges, missing polish, and bugs.

## Uninstall

Homebrew:

```bash
brew uninstall --cask bad-apple
brew untap savageAZfck/bad-apple
```

Manual:

```bash
sudo /Applications/Bad\ Apple.app/Contents/Resources/strip_quarantine.sh 2>/dev/null || true
sudo rm -rf /Applications/Bad\ Apple.app
sudo rm -f /Library/LaunchDaemons/com.badapple.*.plist
sudo rm -f /usr/local/bin/badapple /usr/local/bin/badapple-fetch
sudo rm -rf /var/lib/bad_apple /var/run/badapple
rm -rf ~/.bad_apple ~/Library/LaunchAgents/com.badapple.*.plist
```

## Troubleshooting

- `badapple --doctor` for a full health check; `badapple cert` for the
  air-gap certification.
- Logs: `/var/log/bad_apple_mlx_server.log`, `/var/log/bad_apple_gatekeeper.log`,
  `/var/log/bad_apple_supervisor.log`.
- Re-run the platform installer from the app bundle if daemons misbehave:

  ```bash
  sudo /Applications/Bad\ Apple.app/Contents/Resources/install_badapple_platform.sh --install --unsigned-install
  ```

## Feedback and issues

File issues, bug reports, and feature requests at:
https://github.com/savageAZfck/bad-apple-releases/issues

All releases: https://github.com/savageAZfck/bad-apple-releases/releases
