# AGENTS.md

Guidance for coding agents working in this repository.

## Repository contents

This checkout is a **spec-only** snapshot: the tracked tree is `SPRINT_PLAN.md` (SoundFactory sprint: subscriptions, geo ads, onboarding). The plan references `SFFinal`, `SoundFactoryOS`, `SFFinalCore`, and `cloudflare-worker/`, but those paths are **not present** on `main` yet.

## Cursor Cloud specific instructions

### What runs in this Linux VM today

| Check | Command |
|-------|---------|
| Git / repo | `git status` from `/workspace` |
| Planned backend (deployed) | `curl -sS https://sfradio-api-prod.sfnyc.workers.dev/health` — expect JSON with `"ok":true` |

There is **no** `package.json`, `wrangler.toml`, or Xcode project in this repo, so there is nothing to `npm install`, `wrangler dev`, or `xcodebuild` here until application source is added.

### When full source is checked in

| Component | Where to develop | Start / verify |
|-----------|------------------|----------------|
| iOS `SFFinal` | **macOS** with Xcode | `xcodebuild -project SFFinal.xcodeproj -scheme SFFinal -destination 'platform=iOS Simulator,name=iPhone 16 Pro' build` (see `SPRINT_PLAN.md` Verification) |
| macOS `SoundFactoryOS` | **macOS** with Xcode | `xcodebuild -project SoundFactoryOS.xcodeproj -scheme SoundFactoryOS -configuration Debug build` |
| `SFFinalCore` | Built as Swift package / target dependency of apps | Via app schemes |
| Cloudflare Worker | Node + Wrangler (typical) | `wrangler dev` in `cloudflare-worker/` (default local port **8787**) |

StoreKit purchase flows need a **physical device** or Apple sandbox; the sprint plan notes the simulator is insufficient for full StoreKit testing.

### Lint / test / build (current repo)

No lint, test, or build targets are configured. Use `SPRINT_PLAN.md` as the implementation spec until native and worker trees land.

### Production API (from sprint plan)

- Health: `https://sfradio-api-prod.sfnyc.workers.dev/health`
- Ads (when implemented on worker): `GET /ads` with `lat` / `lon` query params — path may differ on prod; confirm against deployed worker routes before relying on it in tests.

### Gotchas

- Do not assume `cloudflare-worker/` or `.xcodeproj` files exist without listing the tree first.
- Geo ads and StoreKit require device permissions and Apple infrastructure; Cloud Agents on Linux cannot run the native apps end-to-end.
- User rules that reference RadioDSP / automix / WarpEngine apply to a **different** runtime path; they are not represented in this repository snapshot.
