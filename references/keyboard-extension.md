# Keyboard Extension (App Extension) Testing

A custom keyboard is an **app extension** — a `.appex` bundle hosting a `UIInputViewController`. It runs in a sandboxed extension process, not the containing app. This file is the testing playbook for that architecture, and it is the content most generic mobile-testing guidance is missing.

## The Three Facts That Drive Everything

1. **Apple does not support running a UI test bundle or a unit test bundle inside an app extension.** There is no test target hosted by a `.appex`. Two workarounds, in priority order:
   - **Extract logic into a framework** (recommended, official): move all testable logic (text processing, prediction, dictionary lookup, autocomplete ranking) into a framework; link that framework into the extension AND into the test target; unit-test the framework.
   - **Add extension source files to the test target's Target Membership** (Swift-only, manual): the test bundle compiles the extension's source directly. Works for pure-Swift code, but you take on a manual sync burden — a file added to the extension target is not automatically tested.
2. **The keyboard's UI is driven through the host app.** XCUITest launches the *containing* app, focuses a text field, and the keyboard appears; then you tap keys and assert the inserted text. The keyboard must be **enabled** (`Settings > General > Keyboard > Keyboards > Add New Keyboard`) before any host app will show it.
3. **Three hard constraints reproduce only on real devices** (the simulator shows none of them):
   - **Memory ceiling (~60MB `phys_footprint`).** Exceeding it makes jetsam silently kill the keyboard process — no crash log, no exception; the user sees the keyboard quit mid-sentence. The fix pattern is budget instrumentation, not "add more memory" (you cannot).
   - **Full Access is off by default** (and most users decline it). Without it: no network, no location, no system pasteboard, and **App Group container writes are not guaranteed to reach the system**. Design tests for the declined state and mirror state so the container app and extension agree.
   - **Sound/haptics use a different audio bus.** `AVAudioPlayer` follows the media volume and requires an audio session; `AudioServicesPlaySystemSound` follows the ringer, needs no session, and respects the silent switch. Asserting keyboard sound in the simulator proves nothing.

## Recommended Test Architecture

```
YourApp.xcodeproj
├── KeyboardCore/                  ← framework target: ALL testable logic
│   ├── KeyboardEngine.swift       ← text processing, prediction, autocomplete
│   └── KeyboardCoreTests/         ← unit tests (XCTest)
├── KeyboardExtension/             ← .appex target: thin UIViewController shell
│   └── KeyboardViewController.swift  ← only layout + I/O, delegates to KeyboardCore
└── KeyboardUITests/               ← XCUITest bundle: drives the HOST APP
    └── KeyboardHostAppUITest.swift   ← taps keys, asserts inserted text
```

The extension target must be "thin": any logic that can crash, consume memory, or be unit-tested lives in `KeyboardCore`. The `.appex` only wires the view controller to the framework.

## Unit-Testing the Framework (XCTest, inside KeyboardCoreTests)

```swift
import XCTest
@testable import KeyboardCore

final class KeyboardEngineTests: XCTestCase {
    func testAutocompleteRanksMostLikelyFirst() {
        let engine = KeyboardEngine(dictionary: ["home", "house", "hotel"])
        let suggestions = engine.suggestions(for: "ho", maxCount: 2)
        XCTAssertEqual(suggestions, ["home", "house"])   // ranked, bounded
    }

    func testFullAccessOff_NoNetworkWrite() {
        let store = Store(fullAccess: false)
        // Without Full Access, mirror writes locally; never block on the network
        XCTAssertEqual(store.syncOutcome, .deferred)
    }
}
```

## Enabling the Keyboard (simctl + Settings)

On the **simulator**, pre-enable via `simctl` (or drive the Settings UI with XCUITest):

```bash
# 1. Install the host app (its .appex ships embedded)
xcrun simctl install booted path/to/YourApp.app

# 2. Enable the keyboard. Simulator keeps keyboard state in a plist under
#    the device's data container — write it and reboot the sim to apply:
KEYBOARDS_PLIST="$(xcrun simctl get_app_container booted com.apple.Preferences data)/Library/Preferences/com.apple.keyboard.preferences.plist"
/usr/libexec/PlistBuddy -c 'Add :KeyboardEnabledKeyboards array' "$KEYBOARDS_PLIST" 2>/dev/null
/usr/libexec/PlistBuddy -c 'Add :KeyboardEnabledKeyboards:0 string "com.yourcompany.YourApp.KeyboardExtension"' "$KEYBOARDS_PLIST"
xcrun simctl shutdown booted && xcrun simctl boot booted
```

On a **real device**, automate the Settings flow with XCUITest (or document a manual first-run setup): `Settings > General > Keyboard > Keyboards > Add New Keyboard > <YourApp>`.

## XCUITest Host-App Flow (keyboard appears, taps, asserts)

```swift
import XCTest

final class KeyboardHostAppUITest: XCTestCase {
    func testTypingInsertsTextIntoHostField() {
        let app = XCUIApplication()
        app.launch()

        let textField = app.textFields["target-text-field"]
        textField.tap()                       // focus → custom keyboard appears

        // Tap a key and assert the host field received the character.
        // NOTE: the custom keyboard's keys are in a separate process, so
        // query them through the app's keyWindow (they surface in the
        // accessibility tree of the host app session).
        app.keys["a"].tap()
        app.keys["b"].tap()

        XCTAssertTrue(app.textFields["target-text-field"].value as? String == "ab")
    }
}
```

Two pitfalls:
- If the keyboard never appears, it is not enabled (see above) or the simulator's "Connect Hardware Keyboard" is hiding the software keyboard.
- Key labels vs values can differ (keyboard `label` "a", but inserting uppercase after shift) — assert on `value`, not label, for inserted text.

## Memory Instrumentation (real device only)

Read the keyboard process's footprint inside the extension using `malloc_get_all_zones` + `malloc_zone_statistics`, and log via **unified logging** (a shared-container log write can silently vanish without Full Access):

```swift
import Darwin.Malloc

var zones = UnsafeMutablePointer<vm_address_t?>.allocate(capacity: 8)
var zoneCount: UInt32 = 0
if malloc_get_all_zones(mach_task_self_, nil, &zones, &zoneCount) == KERN_SUCCESS {
    var totalFootprint: UInt64 = 0
    for i in 0..<zoneCount {
        if let zone = zones.advanced(by: Int(i)).pointee {
            let zonePtr = UnsafeMutablePointer<malloc_zone_t>(OpaquePointer(bitPattern: UInt(zone)))!
            var stats = malloc_statistics_t()
            malloc_zone_statistics(zonePtr, &stats)
            totalFootprint += stats.size_in_use
        }
    }
    os_log("Keyboard footprint: %llu bytes", log: OSLog(subsystem: "com.yourcompany.YourApp", category: "keyboard"), totalFootprint)
}
```

Run this on the lowest-memory device you support (e.g. an older iPhone), with a long typing session. If it approaches ~60MB, you are one suggestion-batch away from a jetsam kill.

## Full Access Handling

- **Default state is Full Access = false.** Tests must exercise the declined state first — that is the state most users are in.
- Guard every capability that depends on it:

```swift
// In the keyboard, `fullAccess` is available on the UIInputViewController
if fullAccess {
    // network sync, system pasteboard, reliable App Group writes
} else {
    // fallback: mirror writes locally, queue sync, no network
}
```

## Sound / Haptics Assertion

```swift
// Correct bus for keyboard click sound (follows ringer, respects silent switch)
AudioServicesPlaySystemSound(1104)   // keypress

// WRONG bus for keyboard sound: AVAudioPlayer uses the media bus + audio session
```

Test on a real device with media volume lowered: `AVAudioPlayer` output is audible when it should not be, and `AudioServicesPlaySystemSound` is silent when the ringer is off. In the simulator, both behave differently from hardware.

## Platform-Guarded Lifecycle Checklist

Run this list on a real device, in this order, before calling the keyboard done:

1. Keyboard logic lives in a framework with green unit tests (no tests inside `.appex`).
2. Keyboard UI is driven from the host app: focus → tap keys → assert inserted text (real device, XCUITest).
3. Memory instrument run stays comfortably under ~60MB footprint on your lowest-memory supported device, through a long typing session with autocomplete firing.
4. Both Full Access states pass: declined (default) and granted (network/pasteboard path).
5. Key-click sound follows the ringer and is silent with the silent switch on; media-volume-independent.
6. First-run (fresh install, no prior enablement) and re-install flows documented or automated.
7. Cold start + immediate typing (keyboard appears before the engine has fully warmed) does not crash — warm-up ordering is a common jetsam trigger.
