# Loose Threads

A [Noctalia](https://github.com/noctalia-dev/noctalia-shell) bar widget for the
small stuff you have to drop halfway: the reply you were writing, the form you'll
finish after lunch, the oven timer. Leave a thread open, get back to work, and
tie it off when it's done.

I built it because those little unfinished things pile up into task paralysis
(hi, ADHD). So closing one is made to feel good, and the ones you've forgotten
slowly stand out instead of quietly disappearing.

![Loose Threads panel, quick capture and history](loose-threads/screenshots/preview.png)

## Features

- **Bar button** with your open-thread count. It changes color as threads go
  stale and sparkles when you close one.
- **Fast capture:** type, press Enter. Add a "where I left off" note with `//`,
  e.g. `Reply to Sam // draft is in Notes`.
- **Hotkey quick-add:** a tiny capture-only popup. Type, Enter, gone.
- **Tie it off:** a little knot animation, a soft chime and a random message
  ("Knot tied.", "Loop closed.", "Done and dusted."), with extra ones for your
  3rd, 5th and 10th of the day.
- **Fraying:** threads shift color after a few hours and again after a day, so
  the old ones get noticed without nagging.
- **Daily streak**, a "tied off today" list with undo, and a full history.

## Install

Needs **Noctalia 5.5.0 or newer** (`noctalia --version`).

Add this repo as a plugin source and enable the plugin:

```bash
noctalia msg plugins source add loose-threads git https://github.com/<your-username>/<repo-name>
```
```bash
noctalia msg plugins enable local/loose-threads
```

Then add **Loose Threads** to your bar in Settings → Bar. Updates arrive through
Settings → Plugins like any other plugin.

Prefer not to add a source? Clone the repo and run `loose-threads/install.sh`
instead.

### Quick-capture hotkey (niri)

In `~/.config/niri/config.kdl`, inside `binds { }`:

```kdl
Mod+Shift+T hotkey-overlay-title="Leave a thread open" { spawn "noctalia" "msg" "panel-toggle" "local/loose-threads:panel" "quick"; }
```

On another compositor, bind any key to
`noctalia msg panel-toggle local/loose-threads:panel quick`.

More detail (settings, where your data is stored) is in
[loose-threads/README.md](loose-threads/README.md).

## License

MIT
