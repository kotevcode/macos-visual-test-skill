# macos-visual-test-skill

A [Claude Code](https://docs.anthropic.com/en/docs/claude-code) skill for visually testing any macOS native application using screenshots, simulated clicks, and keyboard input.

## What it does

Teaches Claude Code how to interact with and verify the UI of any running macOS app — take screenshots, click buttons, type text, scroll, drag and drop — all through coordinate-based visual testing. No accessibility tree required.

## Installation

Copy the skill into your project:

```bash
# From this repo
cp -r .claude/skills/test-macos-app /path/to/your/project/.claude/skills/

# Or clone and copy
git clone https://github.com/YOUR_USERNAME/macos-visual-test-skill.git
cp -r macos-visual-test-skill/.claude/skills/test-macos-app /path/to/your/project/.claude/skills/
```

## Prerequisites

Your terminal app needs two macOS permissions (System Settings > Privacy & Security):

- **Screen Recording** — for `screencapture`
- **Accessibility** — for AppleScript keystrokes and CGEvent mouse control

Restart your terminal after granting permissions.

## Usage

```
/test-macos-app verify the Preferences window shows the General tab in Safari
/test-macos-app click the New Document button in TextEdit and type hello
/test-macos-app check that Finder shows Desktop in the sidebar
```

The skill auto-detects the target app from your description, or you can name it explicitly. It then:

1. Activates the app window
2. Takes screenshots to understand the current UI state
3. Calculates click coordinates via progressive zoom calibration
4. Performs the requested interactions (clicks, typing, scrolling)
5. Screenshots the result to verify the expected outcome

## Techniques

| Technique | Tool | When to use |
|---|---|---|
| Screenshot | `screencapture -R` | Capture any region of the screen |
| Click (simple) | AppleScript `click at` | Standard AppKit views |
| Click (reliable) | CGEvent via Swift | Custom views, NSSplitView panes |
| Type text | AppleScript `keystroke` | Any focused text input |
| Key press | AppleScript `key code` | Return, Escape, arrows, shortcuts |
| Scroll | CGEvent scroll wheel | Any scrollable area |
| Drag & drop | CGEvent mouse drag | Moving items between locations |
| Right-click | CGEvent right mouse | Context menus |

## Limitations

- The target app window must be **frontmost and unobscured** — all operations use screen coordinates
- Multi-display setups require coordinate awareness (the skill handles this)
- Retina displays produce 2x pixel screenshots — point/pixel conversion is documented
- Some apps with custom rendering (game engines, Metal/OpenGL views) may not respond to simulated clicks

## License

MIT
