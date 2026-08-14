# Native iOS / XCUITest Patterns

Setup, querying rules, and gesture code for XCUITest — Apple's UI-testing framework for native iOS apps. It launches the app under test via `XCUIApplication`, drives the accessibility tree, and is also the only practical way to drive app-extension UI (like a custom keyboard) through the host app.

## Target Setup (Xcode)

1. **Add a UI Test target** in Xcode (or `xcodebuild`): `File > New > Target > UI Testing Bundle`. Host the tests in the same project/workspace as the app.
2. **Test runner must sign**: XCUITest runs via a runner app. On device, the runner needs a real signing team; on simulator, automatic signing is fine.
3. **Keep test bundle and app separate processes** (default). XCUITest and the app run in separate processes; the test bundle drives the app, never touches its memory.
4. **Make UI elements testable**: prefer accessibility identifiers set in code over class names:

```swift
// Set an identifier on the element (SwiftUI)
Text("Home")
    .accessibilityIdentifier("home-screen")

// Or UIKit
button.accessibilityIdentifier = "login-button"
```

## Basic Test Structure

```swift
import XCTest

final class LoginUITest: XCTestCase {
    override func setUpWithError() throws {
        continueAfterFailure = false   // fail fast: stop at first failed assert
        let app = XCUIApplication()
        app.launchArguments = ["-ui-testing"]   // optional: flip a test-mode flag
        app.launch()
    }

    func testLoginSuccess() {
        let app = XCUIApplication()
        let emailField = app.textFields["email-input"]
        emailField.tap()
        emailField.typeText("user@example.com")

        let passwordField = app.secureTextFields["password-input"]
        passwordField.tap()
        passwordField.typeText("securePass123")

        app.buttons["login-button"].tap()

        XCTAssertTrue(app.staticTexts["home-screen"].waitForExistence(timeout: 5))
    }
}
```

## Querying Rules

**Priority: accessibility identifier > label/text > element type. Never query by internal component names or frame coordinates.**

```swift
// GOOD: accessibility identifier
app.buttons["login-button"]

// GOOD: text/label when no identifier
app.staticTexts["Welcome back"]

// GOOD: element type (relaxed)
app.cells.element(boundBy: 0)

// BAD: internal class names
app.otherElements["LoginButtonView"]   // fragile — breaks on refactor

// BAD: coordinates
app.coordinate(withNormalizedOffset: CGVector(dx: 0.5, dy: 0.5)).tap()
```

## Wait, Don't Sleep

XCUITest has no bridge synchronization (unlike Detox). Use `waitForExistence` for appearance and `XCTNSPredicateExpectation` for state; avoid `sleep()` — it is slow and flaky.

```swift
// GOOD: wait for appearance
XCTAssertTrue(app.staticTexts["home-screen"].waitForExistence(timeout: 5))

// GOOD: wait for state change (e.g. a button enabling after network)
let enabled = NSPredicate(format: "isEnabled == true")
let expectation = XCTNSPredicateExpectation(predicate: enabled, object: app.buttons["submit-button"])
XCTAssertEqual(XCTWaiter().wait(for: [expectation], timeout: 5), .completed)

// BAD: fixed sleep
sleep(3)   // slow, flaky, wrong on every CI machine but the one it was tuned on
```

## Scrolling

`XCUIElement` does not expose `scrollIntoView`. Scroll by swiping the containing scroll view until the element exists (bounded retries, no infinite loop):

```swift
func scrollUntilVisible(_ element: XCUIElement, in scrollView: XCUIElement, maxSwipes: Int = 8) -> Bool {
    var swipes = 0
    while !element.exists && swipes < maxSwipes {
        scrollView.swipeUp()
        swipes += 1
    }
    return element.exists
}
```

## Orientation and Rotation

```swift
XCUIDevice.shared.orientation = .landscapeLeft
// assert landscape layout
XCUIDevice.shared.orientation = .portrait
// assert portrait layout
```

Test critical flows in both orientations; many apps break in landscape, especially on iPads.

## Software Keyboard

`typeText()` needs the software keyboard. If "Connect Hardware Keyboard" is enabled in the simulator, the software keyboard disappears and `typeText()` fails on the second field. Enable the software keyboard:

```bash
# Toggle in the Simulator menu: I/O > Keyboard > Toggle Software Keyboard
# Or programmatically — see keyboard-extension.md for the simctl + plist approach
```

## Screenshots and Artifacts

```swift
// Attach screenshots to the test result on failure (XCTest reports)
func testWithScreenshot() {
    let app = XCUIApplication()
    app.launch()
    let screenshot = XCUIScreen.main.screenshot()
    let attachment = XCTAttachment(screenshot: screenshot)
    attachment.lifetime = .keepAlways
    add(attachment)
}
```

## Running from CI

```bash
xcodebuild test \
  -workspace MyApp.xcworkspace \
  -scheme MyApp \
  -destination 'platform=iOS Simulator,name=iPhone 15 Pro' \
  -only-testing:MyAppUITests/LoginUITest \
  -resultBundlePath artifacts/LoginUITest.xcresult
```

- `-only-testing:` keeps the run to one test class while iterating.
- `-resultBundlePath` collects screenshots/video/attachments for the CI pipeline.
- Add `-enableCodeCoverage YES` only if the scheme requires it; it slows the run.

## Real Device vs Simulator

Simulator is fast and fine for most UI smoke tests. Real devices are required for:

- touch latency and gesture fidelity (keyboard feel, swipes)
- camera/photo interactions (the simulator camera is a test image)
- push-notification timing (can be done via `simctl push`, but real APNs timing differs)
- any app-extension behavior with memory/sound constraints (see keyboard-extension.md)

Run simulator tests on PRs and nightly; run the real-device subset on a device farm or dedicated hardware.
