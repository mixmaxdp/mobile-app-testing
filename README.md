# mobile-app-testing

An AI-agent skill for testing **native iOS (including app extensions like custom keyboards), Android, React Native, hybrid, and Flutter** mobile apps — with XCUITest, Appium 3.x, Detox, Maestro, and Patrol.

Forked and extended from [`petrkindlmann/qa-skills`](https://github.com/petrkindlmann/qa-skills) (`mobile-testing`, MIT). Two reference sections are original and unique to this skill: **native iOS / XCUITest** and **keyboard extension (.appex) testing**.

## Highlights

- **Keyboard extension (`.appex`) testing** — the gap most mobile-testing guidance has. Covers Apple's no-tests-in-extension constraint (framework-extraction pattern), driving keyboard UI through the host app with XCUITest, `simctl` keyboard enablement, the ~60MB jetsam memory ceiling, Full Access off-by-default handling, and the ringer-vs-media audio bus.
- **Native iOS / XCUITest** — target setup, accessibility-first querying, wait-for-existence vs `sleep()`, scrolling, orientation, software-keyboard gotchas, CI runs.
- **Framework decision matrix** — XCUITest / Espresso / Appium / Detox / Maestro / Patrol per app type.
- **Mobile-specific patterns** — deep links (incl. cold start), push, offline/poor-network (platform-guarded), permission dialogs, biometrics (enroll-before-match), app lifecycle.
- **Device farms** — BrowserStack / Sauce Labs capabilities, app upload, P0/P1/P2 CI matrix.

## Layout

```
mobile-app-testing/
├── SKILL.md                      # main skill (frontmatter + framework decision + patterns)
├── LICENSE                       # MIT (incl. upstream attribution)
└── references/
    ├── xcuitest-native.md        # NEW: native iOS XCUITest
    ├── keyboard-extension.md     # NEW: custom keyboard / app extension testing
    ├── appium-patterns.md        # Appium 3.x (adapted)
    ├── detox-and-maestro.md      # Detox + Maestro (adapted)
    ├── device-farm.md            # BrowserStack / Sauce Labs (adapted)
    └── mobile-patterns.md        # deep links, push, offline, permissions (adapted)
```

## Install

Skills are directories containing a `SKILL.md` with YAML frontmatter (`name`, `description`).

**OpenCode / Claude Code (user-level):**

```bash
cp -R mobile-app-testing ~/.opencode/skills/
# or
cp -R mobile-app-testing ~/.claude/skills/
```

**Claude Code (project-level):**

```bash
cp -R mobile-app-testing .claude/skills/
```

## Usage

When the skill is loaded, follow the **Quick Route** table in `SKILL.md`:

| Situation | Go to |
| --- | --- |
| Picking a framework per app type | Framework Decision |
| Native iOS UI tests | XCUITest → `references/xcuitest-native.md` |
| Custom keyboard / app extension | Keyboard Extensions → `references/keyboard-extension.md` |
| Native/hybrid Appium | Appium 3.x → `references/appium-patterns.md` |
| React Native | Detox → `references/detox-and-maestro.md` |
| Low-friction cross-platform | Maestro → `references/detox-and-maestro.md` |
| Cloud device matrix | Device Farm → `references/device-farm.md` |
| Deep links, push, biometrics, offline, permissions | Mobile-Specific Patterns → `references/mobile-patterns.md` |

## License

MIT. Adapted content Copyright (c) 2025 Petr Kindlmann (upstream `qa-skills`); original XCUITest and keyboard-extension content Copyright (c) 2026 Max Marchenko. See `LICENSE`.
