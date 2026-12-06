Errors a missing or wrong prerequisite gives, and their fixes.

## Python

- **`'python' is not recognized as the name of a cmdlet`** (Windows) or **`python: command not found`** (macOS, Linux). Python is missing or not on the PATH. See [Install Python](Install-Python). On macOS and Linux, try `python3`.
- **Typing `python` opens the Microsoft Store.** A Windows shortcut stands in for Python. Install it from python.org ([Install Python](Install-Python#windows)).
- **`SyntaxError` when `desk.py` starts.** The Python is older than 3.10. Install a newer one.
- **`No such file or directory` for `desk.py`.** Give the full path to the script inside the plugin folder, or `cd` to that folder first.

## Packages and the desktop

- **`ModuleNotFoundError: No module named 'mss'`** (or `PIL`, `pynput`, `pywinctl`). The packages are missing from the Python you ran. Run `python -m pip install mss pillow pynput pywinctl` with that same `python`, or install with `pip install git+https://github.com/m4bwav/deskwright`.
- **`'desk' is not recognized`** right after `pip install`. pip's scripts folder is not on the PATH. Open a new terminal, or run `python -m pip show deskwright` to find the install and call `python desk.py` instead.
- **`git` not found during `pip install git+...`.** See [Install Git](Install-Git), or use the zip route in [Getting started](Getting-Started#install).
- **Screenshots are black or blank.** On macOS grant Screen Recording; everywhere, run in an unlocked, interactive desktop session. Services and locked screens capture black frames.
- **Clicks and keys do nothing on Linux.** Wayland blocks synthetic input; log in to an X11 session.
