# Contributing to claude-menubar-windows

A Windows system-tray app (Python + pystray/Pillow) that shows Claude usage from the tray — the Windows sibling of claude-menubar.

## Development setup

```bat
python -m venv .venv
.venv\Scripts\activate
pip install -r requirements.txt
python claude_counter_win.py
```

Or use `install.bat` to install and `rebuild.bat` to rebuild.

## Notes

- `pywin32` is intentionally **not** a dependency: DPAPI credential handling uses Python's built-in `ctypes`. Please keep it that way unless there is a strong reason.
- `python diagnose.py` collects environment/credential diagnostics — redact tokens before sharing output.
- Never log or commit tokens, cookies, or session data.

## Pull requests

- One logical change per PR; state your Windows and Python versions and how you tested tray behaviour.
- Keep platform-specific code isolated so fixes can be mirrored to the macOS sibling project.
