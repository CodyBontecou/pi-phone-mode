# pi-phone-mode

A compact [Pi coding agent](https://github.com/earendil-works/pi-coding-agent) theme + extension for coding from a phone inside `tmux` over `mosh`.

It is designed around removing visual noise, not adding decoration.

![pi-phone-mode screenshot](https://imghost.isolated.tech/841b7063.jpg)

## What it does

- Auto-enables in narrow `tmux` terminals (`<=100` columns by default).
- Applies the `phone-tmux-compact` theme.
- Hides Pi's startup/header chrome.
- Hides the `Working...` row and spinner.
- Replaces the footer with one compact status line.
- Collapses tool rendering for `read`, `bash`, `write`, and `edit`.
- Keeps tmux swipe/window gestures working by leaving `status on`.
- Dims tmux status/copy-mode UI into a near-invisible "stealth" bar.

## Install

```bash
pi install git:github.com/CodyBontecou/pi-phone-mode
```

Or try it for one run:

```bash
pi -e git:github.com/CodyBontecou/pi-phone-mode
```

## Usage

Phone mode auto-enables when Pi starts in a narrow tmux terminal. You can also force it:

```bash
pi --phone-mode
```

Inside Pi:

```text
/phone-mode on
/phone-mode off
/phone-mode toggle
/phone-mode status
```

Tmux status controls:

```text
/phone-mode tmux-stealth  # default: dim tmux status but keep swipe gestures
/phone-mode tmux-on       # restore previous tmux status options
/phone-mode tmux-off      # fully hide tmux status; may break phone swipe gestures
```

## Environment variables

```bash
# Force phone mode on/off regardless of terminal width.
PI_PHONE_MODE=1
PI_PHONE_MODE=0

# tmux behavior: stealth (default), none, or off.
PI_PHONE_MODE_TMUX=stealth
PI_PHONE_MODE_TMUX=none
PI_PHONE_MODE_TMUX=off
```

## Design goals

Phone coding with an agent should feel like a compact control surface:

- current prompt/editor
- concise agent/tool state
- errors and diffs when they matter
- everything else dimmed, collapsed, or removed

## Included files

```text
extensions/phone-mode.ts
themes/phone-tmux-compact.json
```
