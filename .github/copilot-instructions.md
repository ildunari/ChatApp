# Repo baseline (Xcode)

## Project
Apple platforms app, Swift 5.10+, SwiftPM only. UI: SwiftUI. Architecture: MVVM. Minimum iOS target: 17 (unless code says otherwise).

## Build & test (do these first)
**Default build path: XcodeBuildMCP only** for this worktree. List schemes, then build and test with `build_sim` / `test_sim` on the `ChatApp` scheme (iOS Simulator, prefer iPhone 16). Do not guess a scheme.

**One build tool per worktree, never mix** XcodeBuildMCP and raw `xcodebuild`. The tools write different settings into the shared DerivedData. Measured for Xcode’s build MCP versus raw `xcodebuild`: a comment-only `xcodebuild` after MCP builds took 62 s (steady-state median 27.8 s), and the first `xcodebuild` test after MCP runs took 26.6–130 s. This repo’s build MCP is XcodeBuildMCP; the same rule applies. https://www.avanderlee.com/ai-development/xcode-mcp-vs-xcodebuild/

Use raw `xcodebuild` only when XcodeBuildMCP is unavailable, and only in a worktree the MCP has not already built. CI stays on `xcodebuild` on a fresh checkout. Pipe the log through `xcsift`: a raw failure log is 0.8–1.6 MB, and `xcsift` brings it to about 2 KB (1.2–2.4 KB). `2>&1` is required. `-f toon -w` keeps the warning list. Prefix with `set -o pipefail` so a failing build is not hidden by the pipe.

```
set -o pipefail; xcodebuild -project ChatApp.xcodeproj -scheme ChatApp build 2>&1 | xcsift -f toon -w
set -o pipefail; xcodebuild test -project ChatApp.xcodeproj -scheme ChatApp -destination 'platform=iOS Simulator,name=iPhone 16' 2>&1 | xcsift -f toon -w
set -o pipefail; xcodebuild test -project ChatApp.xcodeproj -scheme ChatApp -destination 'platform=iOS Simulator,name=iPhone 16' -only-testing:ChatAppTests/YourTestName 2>&1 | xcsift -f toon -w
```

`xcodebuild -list` is not a build. Run it directly and do not pipe it through `xcsift`.

## Lint/format
If `.swiftlint.yml` exists, run SwiftLint and fix warnings before proposing changes.

## Concurrency & logging
Use async/await; mark UI-touched code `@MainActor`. Use `Logger(subsystem: Bundle.main.bundleIdentifier ?? "App", category: "App")`.

## Networking
URLSession + Codable. Never weaken ATS without explicit request; if asked, propose minimal key with justification.

## Guardrails
Do not edit `project.pbxproj` directly. Prefer .xcconfig or Xcode UI steps; describe the steps if necessary. For entitlements and privacy, prefer “Signing & Capabilities” and valid Apple keys.

## Tests
Prefer Swift Testing when available. Keep tests hermetic (no network). Put files under `Tests/**`, suffixed `*Tests.swift`.

## MCP usage policy
• **XcodeBuildMCP**: the only build/test/simulator/device tool in this worktree. Never mix it with raw `xcodebuild` here; the fallback commands above are for a worktree the MCP has not built.  
• **Context7**: default for SDK/syntax lookups (Apple/Swift symbols, frameworks).  
• **GitHub MCP**: issues/PR context when refactoring or writing changesets.
