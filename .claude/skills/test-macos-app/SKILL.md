---
name: test-macos-app
description: Visually test any macOS native app using screenshots, simulated clicks, and keyboard input
user-invocable: true
allowed-tools: Read, Bash
---

# Test macOS App

Visually test any running macOS native application. Use `$ARGUMENTS` to specify what to test (e.g., "verify Preferences window shows General tab in MyApp").

Parse `$ARGUMENTS` to determine:
- **Target app name** — look for an app name (e.g., "Safari", "Finder", "MyApp"). If none specified, auto-detect the frontmost app.
- **What to test** — the visual assertion or interaction flow to verify.

---

## Prerequisites

The terminal app (Terminal.app, iTerm2, Ghostty, etc.) must have:

- **Screen Recording** permission — System Settings > Privacy & Security > Screen Recording
- **Accessibility** permission — System Settings > Privacy & Security > Accessibility

### Diagnosing permission issues

| Error | Missing permission |
|---|---|
| `screencapture`: "could not create image from display" | Screen Recording — grant and **restart the terminal** |
| `osascript`: "not allowed to send keystrokes (1002)" | Accessibility — grant and **restart the terminal** |
| `osascript`: "not allowed assistive access" | Accessibility — same as above |

Both permissions require a terminal restart after granting.

---

## Identify the Target App

### From `$ARGUMENTS`

If the user specifies an app name, use it directly:
```bash
APP_NAME="Safari"  # extracted from $ARGUMENTS
```

### Auto-detect frontmost app

```bash
osascript -e 'tell application "System Events" to get name of first process whose frontmost is true'
```

### Verify the app is running

```bash
osascript -e 'tell application "System Events" to get name of every process whose visible is true'
```

Or check for a specific app:
```bash
pgrep -x "$APP_NAME" > /dev/null && echo "Running" || echo "Not running"
```

---

## Window Must Be Focused

**Critical**: All testing mechanisms operate on **screen coordinates**, not window-specific targeting.

- `screencapture -R` captures whatever is visible at those coordinates — if another window covers the target, you screenshot that window instead
- AppleScript `click at` and CGEvent clicks hit whatever window is on top at that position
- `keystroke` sends to the frontmost app's first responder, not to a specific window

**Always** bring the target app to front before every action:

```bash
osascript -e 'tell application "$APP_NAME" to activate'
sleep 0.3
```

If the app loses focus mid-test (notifications, other apps stealing focus), re-activate before continuing.

---

## Launch and Activate

### Launch an app

```bash
open -a "$APP_NAME"
sleep 2  # wait for startup
```

### Launch a specific binary

```bash
open /path/to/MyApp.app
sleep 2
```

### Kill and relaunch

```bash
pkill -x "$APP_NAME" 2>/dev/null
sleep 1
open -a "$APP_NAME"
sleep 2
```

### Bring to front

```bash
osascript -e 'tell application "$APP_NAME" to activate'
sleep 0.3
```

---

## Get Window Geometry

```bash
osascript -e '
tell application "System Events"
    tell process "$APP_NAME"
        set winPos to position of window 1
        set winSize to size of window 1
        return {winPos, winSize}
    end tell
end tell'
```

Returns `{x, y, width, height}` in **screen point coordinates**. These are consistent across AppleScript, `screencapture -R`, and CGEvent.

### Get all windows

```bash
osascript -e '
tell application "System Events"
    tell process "$APP_NAME"
        set output to ""
        repeat with w in every window
            set output to output & name of w & ": " & (position of w as text) & " " & (size of w as text) & linefeed
        end repeat
        return output
    end tell
end tell'
```

---

## Take Screenshots

### Full screen

```bash
screencapture -x /tmp/test_full.png
```

**Warning**: On multi-display setups, this captures ALL displays stitched into one wide image. Always prefer regional captures.

### Region capture (recommended)

```bash
screencapture -x -R x,y,width,height /tmp/test_region.png
```

`-R` coordinates are in the same point space as window positions. To capture a full window:

```bash
# Window at {100, 200} with size {800, 600}:
screencapture -x -R 100,200,800,600 /tmp/test_window.png
```

Then view the screenshot:
```
Read /tmp/test_region.png
```

### Progressive zoom for calibration

To find exact click targets:
1. Capture a ~500x500 region around the area of interest
2. View it with `Read`, identify the approximate target location
3. Capture a tighter ~100x50 region around the target
4. View it, measure pixel offset from top-left of crop
5. Convert to screen coordinates (see Coordinate Calibration below)

### Multi-display coordinate mapping

Check display layout if screenshots show unexpected content or clicks miss:

```bash
swift -e '
import CoreGraphics
let maxDisplays: UInt32 = 10
var displays = [CGDirectDisplayID](repeating: 0, count: Int(maxDisplays))
var displayCount: UInt32 = 0
CGGetActiveDisplayList(maxDisplays, &displays, &displayCount)
for i in 0..<Int(displayCount) {
    let id = displays[i]
    let bounds = CGDisplayBounds(id)
    let main = CGDisplayIsMain(id)
    print("Display \(id): \(bounds) main=\(main)")
}
'
```

The main display (`main=1`) starts at (0,0). Other displays have offsets (can be negative). All coordinate systems share this global point space.

### Retina displays

`screencapture` captures at **native pixel resolution** (2x on Retina), but all coordinate systems (AppleScript, `screencapture -R`, CGEvent) use **points** (1x).

This means:
- `-R 0,0,100,100` on a Retina display produces a **200x200 pixel** image
- When measuring pixel offsets in a Retina screenshot, **divide by 2** to get point offsets for clicking
- Non-Retina displays: pixels = points (1:1)

Check if a display is Retina:
```bash
system_profiler SPDisplaysDataType 2>&1 | grep -A2 "Resolution"
```

Look for "Retina" in the output.

---

## Simulate Clicks

### Method 1: AppleScript (try this first)

```bash
osascript -e '
tell application "System Events"
    tell process "$APP_NAME"
        click at {x, y}
    end tell
end tell'
```

Returns `missing value` on success. Works for most standard AppKit views.

**Limitation**: May **silently fail** on custom view frameworks (SwiftUI internals, game views, custom NSView hierarchies, views inside NSSplitView panes). The click appears to succeed (returns `missing value`) but nothing happens in the UI. If this happens, use Method 2.

### Method 2: CGEvent via Swift (more reliable)

Posts directly to the window server, bypassing AppleScript's process-level dispatch. Works on all views.

```bash
swift -e '
import CoreGraphics
let point = CGPoint(x: X, y: Y)
if let moveEvent = CGEvent(mouseEventSource: nil, mouseType: .mouseMoved, mouseCursorPosition: point, mouseButton: .left) {
    moveEvent.post(tap: .cghidEventTap)
}
usleep(100000)
if let downEvent = CGEvent(mouseEventSource: nil, mouseType: .leftMouseDown, mouseCursorPosition: point, mouseButton: .left) {
    downEvent.post(tap: .cghidEventTap)
}
usleep(50000)
if let upEvent = CGEvent(mouseEventSource: nil, mouseType: .leftMouseUp, mouseCursorPosition: point, mouseButton: .left) {
    upEvent.post(tap: .cghidEventTap)
}
'
```

**Critical**: Always include the `mouseMoved` event before the click. Without it, the click goes to wherever the cursor was previously, not where you specified.

### Double-click

```bash
swift -e '
import CoreGraphics
let point = CGPoint(x: X, y: Y)
if let move = CGEvent(mouseEventSource: nil, mouseType: .mouseMoved, mouseCursorPosition: point, mouseButton: .left) {
    move.post(tap: .cghidEventTap)
}
usleep(100000)
for i in 1...2 {
    if let down = CGEvent(mouseEventSource: nil, mouseType: .leftMouseDown, mouseCursorPosition: point, mouseButton: .left) {
        down.setIntegerValueField(.mouseEventClickState, value: Int64(i))
        down.post(tap: .cghidEventTap)
    }
    usleep(30000)
    if let up = CGEvent(mouseEventSource: nil, mouseType: .leftMouseUp, mouseCursorPosition: point, mouseButton: .left) {
        up.setIntegerValueField(.mouseEventClickState, value: Int64(i))
        up.post(tap: .cghidEventTap)
    }
    usleep(30000)
}
'
```

### Right-click (context menu)

```bash
swift -e '
import CoreGraphics
let point = CGPoint(x: X, y: Y)
if let move = CGEvent(mouseEventSource: nil, mouseType: .mouseMoved, mouseCursorPosition: point, mouseButton: .right) {
    move.post(tap: .cghidEventTap)
}
usleep(100000)
if let down = CGEvent(mouseEventSource: nil, mouseType: .rightMouseDown, mouseCursorPosition: point, mouseButton: .right) {
    down.post(tap: .cghidEventTap)
}
usleep(50000)
if let up = CGEvent(mouseEventSource: nil, mouseType: .rightMouseUp, mouseCursorPosition: point, mouseButton: .right) {
    up.post(tap: .cghidEventTap)
}
'
```

### Drag and drop

```bash
swift -e '
import CoreGraphics
let start = CGPoint(x: START_X, y: START_Y)
let end = CGPoint(x: END_X, y: END_Y)
// Move to start
if let move = CGEvent(mouseEventSource: nil, mouseType: .mouseMoved, mouseCursorPosition: start, mouseButton: .left) {
    move.post(tap: .cghidEventTap)
}
usleep(100000)
// Mouse down at start
if let down = CGEvent(mouseEventSource: nil, mouseType: .leftMouseDown, mouseCursorPosition: start, mouseButton: .left) {
    down.post(tap: .cghidEventTap)
}
usleep(100000)
// Drag to end (interpolate for smoother drag if needed)
let steps = 10
for i in 1...steps {
    let t = Double(i) / Double(steps)
    let current = CGPoint(x: start.x + (end.x - start.x) * t, y: start.y + (end.y - start.y) * t)
    if let drag = CGEvent(mouseEventSource: nil, mouseType: .leftMouseDragged, mouseCursorPosition: current, mouseButton: .left) {
        drag.post(tap: .cghidEventTap)
    }
    usleep(20000)
}
// Mouse up at end
if let up = CGEvent(mouseEventSource: nil, mouseType: .leftMouseUp, mouseCursorPosition: end, mouseButton: .left) {
    up.post(tap: .cghidEventTap)
}
'
```

---

## Type Text and Press Keys

### Type text

```bash
osascript -e '
tell application "System Events"
    tell process "$APP_NAME"
        keystroke "your text here"
    end tell
end tell'
```

**Warning**: `keystroke` sends to whatever view currently has first responder (keyboard focus), NOT necessarily the view you last clicked. If text goes to the wrong place:
1. Click the target input field
2. Take a screenshot — verify a cursor/caret appears in the input
3. Only then send `keystroke`

### Key presses

```bash
osascript -e '
tell application "System Events"
    tell process "$APP_NAME"
        key code KEY_CODE
    end tell
end tell'
```

Common key codes:

| Key | Code | Key | Code |
|---|---|---|---|
| Return | 36 | Escape | 53 |
| Tab | 48 | Space | 49 |
| Delete/Backspace | 51 | Forward Delete | 117 |
| Up Arrow | 126 | Down Arrow | 125 |
| Left Arrow | 123 | Right Arrow | 124 |
| Numpad Enter | 76 | Home | 115 |
| End | 119 | Page Up | 116 |
| Page Down | 121 | | |

### Keyboard shortcuts

```bash
osascript -e '
tell application "System Events"
    tell process "$APP_NAME"
        keystroke "c" using command down        -- Cmd+C (copy)
        keystroke "v" using command down        -- Cmd+V (paste)
        keystroke "a" using command down        -- Cmd+A (select all)
        keystroke "z" using command down        -- Cmd+Z (undo)
        keystroke "s" using command down        -- Cmd+S (save)
        keystroke "w" using command down        -- Cmd+W (close window)
        keystroke "," using command down        -- Cmd+, (preferences)
        keystroke "q" using command down        -- Cmd+Q (quit)
    end tell
end tell'
```

### Combined click + type + send

```bash
osascript <<'APPLESCRIPT'
tell application "System Events"
    tell process "APP_NAME"
        click at {300, 400}
        delay 0.5
        keystroke "search query"
        delay 0.2
        key code 36  -- Enter
    end tell
end tell
APPLESCRIPT
```

Use heredoc (`<<'APPLESCRIPT'`) for multi-line scripts to avoid shell escaping issues with single quotes.

---

## Scroll

### AppleScript scroll (on a specific UI element)

```bash
osascript -e '
tell application "System Events"
    tell process "$APP_NAME"
        -- Scroll down in the first scroll area of window 1
        tell scroll area 1 of window 1
            scroll down by 3
        end tell
    end tell
end tell'
```

Note: This only works if the app exposes standard accessibility scroll areas. Many custom views don't.

### CGEvent scroll wheel (works everywhere)

```bash
swift -e '
import CoreGraphics
// Move mouse to the scroll target first
let point = CGPoint(x: X, y: Y)
if let move = CGEvent(mouseEventSource: nil, mouseType: .mouseMoved, mouseCursorPosition: point, mouseButton: .left) {
    move.post(tap: .cghidEventTap)
}
usleep(100000)
// Scroll: negative = down, positive = up
if let scroll = CGEvent(scrollWheelEvent2Source: nil, units: .line, wheelCount: 1, wheel1: AMOUNT) {
    scroll.post(tap: .cghidEventTap)
}
'
```

Replace `AMOUNT` with:
- Negative values (e.g., `-5`) to scroll **down**
- Positive values (e.g., `5`) to scroll **up**

---

## Coordinate Calibration

This is the most important technique. Many macOS apps use custom views that don't expose accessibility elements, so you cannot find buttons by name — only by visual position.

### Process

1. **Capture a region** around the target area:
   ```bash
   screencapture -x -R startX,startY,width,height /tmp/region.png
   ```

2. **View the image**:
   ```
   Read /tmp/region.png
   ```

3. **Measure the target's pixel offset** from the top-left of the cropped image.

4. **Account for Retina**: If the display is Retina (2x), divide pixel offsets by 2 to get point offsets.

5. **Convert to screen coordinates**:
   ```
   screenX = startX + offsetX
   screenY = startY + offsetY
   ```

6. **Click** at the calculated coordinates.

7. **Screenshot again** to verify the click had the expected effect.

8. **If it missed**, adjust by a few points and retry. Buttons typically have ~20pt hit areas, so being off by 5pt often still works.

### Verify mouse position

```bash
swift -e '
import CoreGraphics
let event = CGEvent(source: nil)!
let point = event.location
print("Mouse at: \(point.x), \(point.y)")
'
```

### Move mouse without clicking

Useful for visual verification — move the cursor, then screenshot to see where it landed:

```bash
swift -e '
import CoreGraphics
let point = CGPoint(x: X, y: Y)
if let moveEvent = CGEvent(mouseEventSource: nil, mouseType: .mouseMoved, mouseCursorPosition: point, mouseButton: .left) {
    moveEvent.post(tap: .cghidEventTap)
}
'
```

Then screenshot **without** the `-x` flag to include the cursor:

```bash
screencapture /tmp/with_cursor.png
```

---

## Wait for UI State Changes

Some actions trigger animations or async loading. Poll with screenshots until the expected state appears:

```bash
# Wait up to 10 seconds for a UI change
for i in $(seq 1 20); do
    screencapture -x -R x,y,w,h /tmp/poll_$i.png
    sleep 0.5
done
# Then review the screenshots to find when the change happened:
# Read /tmp/poll_1.png, Read /tmp/poll_5.png, etc.
```

For more targeted waiting, take a screenshot, check if the expected element is visible, and loop:

```bash
MAX_WAIT=10
INTERVAL=0.5
ELAPSED=0
while [ $(echo "$ELAPSED < $MAX_WAIT" | bc) -eq 1 ]; do
    screencapture -x -R x,y,w,h /tmp/poll_check.png
    # View the screenshot to check if the expected state is reached
    # If it is, break out of the loop
    sleep $INTERVAL
    ELAPSED=$(echo "$ELAPSED + $INTERVAL" | bc)
done
```

In practice, a simple `sleep 1` or `sleep 2` after an action is usually sufficient.

---

## Verify Results

After every action, take a screenshot and view it:

```bash
sleep 0.5  # wait for UI to update
screencapture -x -R x,y,w,h /tmp/result.png
```

Then: `Read /tmp/result.png`

Compare against the expected state:
- If the UI didn't change, the click likely missed — recalibrate coordinates
- If the wrong element activated, the coordinates were off — zoom in and remeasure
- If nothing is visible, the window may have lost focus — re-activate the app

---

## Example Test Flow

Here's a template for testing any app flow. Adapt the app name, coordinates, and assertions:

```
1. Launch and activate
   osascript -e 'tell application "MyApp" to activate'
   sleep 1

2. Get window geometry
   osascript -e 'tell application "System Events" to tell process "MyApp" to return {position, size} of window 1'

3. Screenshot initial state
   screencapture -x -R {window region} /tmp/step1.png
   Read /tmp/step1.png
   → Verify: window shows expected initial state

4. Click target button (use coordinate calibration if needed)
   swift -e '... CGEvent click at {x, y} ...'
   sleep 0.5

5. Screenshot result
   screencapture -x -R {window region} /tmp/step2.png
   Read /tmp/step2.png
   → Verify: expected change occurred

6. Type into input field
   osascript -e 'tell application "System Events" to tell process "MyApp" to keystroke "test input"'
   sleep 0.3

7. Press Enter
   osascript -e 'tell application "System Events" to tell process "MyApp" to key code 36'
   sleep 1

8. Screenshot final state
   screencapture -x -R {window region} /tmp/step3.png
   Read /tmp/step3.png
   → Verify: final expected state
```

---

## Gotchas

- **Window must be focused**: All operations target screen coordinates, not a specific app. If another window is on top, actions hit that window instead. Always `tell application "$APP_NAME" to activate` before each step.

- **AppleScript clicks silently fail on custom views**: `click at` via `tell process` sometimes doesn't reach views inside NSSplitView panes, custom NSView hierarchies, or non-standard frameworks. The command returns `missing value` (success) but nothing happens. Use CGEvent via Swift instead.

- **`keystroke` goes to first responder, not last-clicked view**: Keyboard input is sent to whatever view has keyboard focus, which may not be where you just clicked. Always verify the cursor/caret appears in the target input before typing.

- **CGEvent requires `mouseMoved` before click**: Without the move event, the click goes to the cursor's previous position, not the specified coordinates. Always send `mouseMoved` first.

- **screencapture `-x` excludes cursor**: The `-x` flag suppresses the shutter sound AND hides the cursor from screenshots. Remove `-x` if you need to verify cursor position visually.

- **Sleep between actions**: Always `sleep 0.3-0.5` between an action and a screenshot. UI animations and state updates need time to render. Use `sleep 1-3` after actions that trigger network requests or heavy computation.

- **Multi-display screencapture**: `screencapture -x` without `-R` captures ALL displays stitched into one wide image. Always use `-R` with specific coordinates.

- **Retina coordinate math**: On Retina displays, `screencapture -R 0,0,100,100` produces a 200x200 pixel image. Divide pixel offsets by 2 (the scale factor) to get point offsets for clicking.

- **heredoc for multi-line AppleScript**: Use `osascript <<'APPLESCRIPT' ... APPLESCRIPT` for multi-statement scripts. Avoids shell escaping issues with single quotes inside AppleScript.

- **Don't use Python for CGEvent**: `python3 -c "import Quartz"` fails on most systems — PyObjC isn't installed by default. Always use `swift -e` which has CoreGraphics available out of the box.

- **Accessibility tree may be empty**: Many apps (especially those using custom rendering frameworks, game engines, or non-standard UI toolkits) don't populate the accessibility tree. `every UI element of window 1` returns empty. Fall back to coordinate-based visual testing.

- **Click verification is essential**: After every click, screenshot and verify. If nothing changed, the click missed. Recalibrate: (1) zoom into the target with a tight `-R` crop, (2) measure pixel offset, (3) convert to screen points, (4) retry.

- **App name vs process name**: Some apps have different names for `tell application` vs `tell process`. The application name is the display name (e.g., "Google Chrome"), while the process name may differ (e.g., "Google Chrome" too, but could be different for helper processes). Use `osascript -e 'tell application "System Events" to get name of every process whose visible is true'` to find the correct process name.

- **Modal dialogs block interactions**: If a modal dialog (alert, sheet, file picker) is open, clicks on the main window behind it won't register. Dismiss modals first with Escape (`key code 53`) or by clicking their buttons.
