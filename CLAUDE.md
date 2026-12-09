# noise-key

macOS utility that toggles headphone noise cancellation from a shortcut (Swift, no Xcode project).

## Layout

- `Sources/Noise.swift` — AirPods: drives the Sound menu in Control Center via Accessibility.
- `Sources/Bose.swift` — output routing (`toggleActiveNoise`), speaker-output hint (`UnsupportedOutput`), bosectl fallback.
- `Sources/BoseNative.swift` — Bose over IOBluetooth RFCOMM channel 2: BMAP `[31,10]` GET → SETGET (flip byte 4) → GET verify.
  Protocol ported from bosectl (MIT, see THIRD_PARTY_NOTICES.md).
- `Sources/Update.swift` — daily GitHub latest-release check (`NOISE_KEY_NO_UPDATE_CHECK=1` disables).
- `Sources/CLI.swift` (script/launcher binary), `Sources/App.swift` (menu bar app, ⌃⌥N), `Sources/Feedback.swift` (sounds, notifications).
- `toggle-airpods-noise.sh` + `install-raycast.sh` — Raycast/Tinycast Script Command.

## Rules that matter

- Bose fallback to bosectl only on `NativeBoseError.unavailable` (nothing written). After a write, never retry elsewhere: it could double-toggle.
- Pick the Bose device by output name, not `isConnected()`: without Bluetooth permission macOS reports every paired device as disconnected.
- Speaker output is a hint (notification, exit 0), not a failure.
- Keep `bash test.sh` mock tests in sync when changing routing, BMAP framing or the update check.

## Build and release

- `bash test.sh`, then `bash build.sh && bash package.sh` (output in `dist/`). `build.sh` generates `Version.swift` from `Info.plist`.
- Release: bump `CFBundleShortVersionString` and `CFBundleVersion` in `Info.plist`, push to main → `.github/workflows/release.yml` tests, builds universal binaries, signs ad-hoc and publishes a regular release.
- Refresh assets of an existing release: commit message containing `[refresh-assets]` (on a watched path) or `workflow_dispatch`.
- `docs/release-quickstart-ko.md` becomes the release notes (Korean).

## Next: Raycast Store extension

Put it in `extension/`:
- Use `raycast/extensions-swift-tools` to call the existing Swift code; no prebuilt binaries (Store rule).
- One no-view command "Toggle Noise Cancellation"; leave out the update check (the Store updates extensions).
- Icon, README, CHANGELOG with `## [Initial Release] - {PR_MERGE_DATE}`.
- Validate with `npm run build`; the owner tests with `npm run dev` in Raycast and Tinycast, then submits with `npm run publish`.
