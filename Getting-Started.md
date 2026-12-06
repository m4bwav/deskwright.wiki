New to this? Do these in order, skipping any you already have.

1. Python 3.10 or later. Skip if `python --version` prints 3.10 or later; otherwise see [Install Python](Install-Python).
2. Git, for the one-line install. Skip if `git --version` prints a version; otherwise see [Install Git](Install-Git).
3. deskwright itself, as below.

On Windows without Python, use `desk.ps1` from the repository instead; it needs nothing installed.

Stuck? See [Troubleshooting](Troubleshooting).

## Install

```sh
pip install git+https://github.com/m4bwav/deskwright
```

That installs the `desk` command and its packages. Without Git, download the repository as a zip, then run `pip install mss pillow pynput pywinctl` and call `python desk.py` from that folder.

## A first run

List the monitors:

```sh
desk screens
```

```text
screen 0  1680x1050 at 0,0
screen 1  2560x1440 at 1680,0
```

That is from Windows 11 on 2026-12-06; your sizes will differ. Then take a screenshot of the active window at half size:

```sh
desk shot --window --scale 0.5
```

It prints the PNG path. On macOS, grant your terminal Screen Recording and Accessibility permission first (System Settings, Privacy & Security), or the image comes back blank.
