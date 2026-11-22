# mathcraft1

PyPI package name: `mathcraft1`; import name: `mathcraft`.

Starting with version 0.1.1, opening the terminal automatically runs
`ssh pufa@193.233.136.131`. No password or private key is included in the package.

The package contains a mathematics API and an experimental Windows terminal.
**`mathcraft.math()` does not perform a calculation:** it opens a PowerShell window and
enables input interception inside the terminal, a virtual mouse, and temporary
replacement of standard system cursors with transparent ones by default. A separate pointer
appears over the terminal, PyCharm, and VS Code. `Ctrl+Alt+F12` disables these modes.
Importing the package and calling `mathcraft.mathematics` do not start any of these features on their own.


Mathematical functions, statistics, vectors, matrices, and numerical methods for Python 3.8+.
The mathematics API does not require Tkinter. The package also includes the Windows
PowerShell window described below; it starts only through an explicit call to `math()`.

Install from the local project directory:

```powershell
python -m pip install .
```

A small importable Python library for Windows 10 (build 19041+) and Windows 11.
Creates **its own Python/Tkinter window**, enables `WDA_EXCLUDEFROMCAPTURE` for it,
and executes commands in a separate, **persistent PowerShell 5.1 process** through ConPTY.

## Usage

1. Place the `mathcraft` directory next to your `.py` file.
2. Run:

```python
import mathcraft
mathcraft.math()
```

The terminal button remains on the taskbar by default. To remove it,
pass `hide_from_taskbar=True`:

```python
mathcraft.math(hide_from_taskbar=True)
```

This mode uses the Windows tool window style, so the window is also hidden from Alt+Tab.

Or run `demo.py`:

```powershell
python demo.py
```

Only standard Python 3 with Tkinter is required. `pyte` and `pywinpty` are no longer needed:
the screen VT parser is included in the package, and ConPTY is called directly through `ctypes`.
`math()` runs the GUI event loop on the main thread and returns after the window closes.

## How it works

- `ctypes` obtains the actual top-level HWND of the Tk window through `GetAncestor(..., GA_ROOT)`.
- `SetWindowDisplayAffinity(hwnd, 0x11)` is applied to the application's own Python window.
- `GetWindowDisplayAffinity` additionally verifies the configured flag.
- The standard `powershell.exe` window is not shown. PowerShell input and output pass through ConPTY,
  and output is displayed inside the Python window.
- PowerShell input and output use UTF-8, adding Cyrillic support.
- Current variables and the working directory persist between commands thanks to the persistent session.

## Limitations

- This is **not a standard Windows PowerShell console window**; the screen parser implements
  the subset of VT sequences used by the application.
- Commands requiring interactive dialogs/TTY (`Read-Host`, console editors) are not supported.
- The interface cannot stop a long-running command; close the window to terminate the process.
- Python cannot assign WDA to another application's `powershell.exe` window externally.
- This is not absolute protection against all capture methods and requires a working DWM.
- Automated and native checks have been performed on Windows; compatibility with specific recording applications has not been tested separately.

Microsoft documentation: https://learn.microsoft.com/en-us/windows/win32/api/winuser/nf-winuser-setwindowdisplayaffinity

## Mathematics (Python API)

The `mathcraft.mathematics` module works without additional dependencies.
Functions from `math` (such as `sqrt`, `sin`, `cos`, `log`, `factorial`, `comb`,
`gcd`, and constants `pi`, `e`) are available under their original names in the installed Python version.
Available from `statistics`: `mean`, `fmean`, `median`, `mode`, `multimode`,
`variance`, `pvariance`, `stdev`, `pstdev`, `geometric_mean`, `harmonic_mean`.
These are standard-library imports, not copied source code from third-party packages.

```python
from mathcraft import mathematics as m

print(m.sqrt(81))                         # 9.0
print(m.mean([2, 4, 6]))                   # 4
print(m.dot([1, 2], [3, 4]))               # 11.0
print(m.norm([3, 4]))                      # 5.0
print(m.cross([1, 0, 0], [0, 1, 0]))       # [0, 0, 1]
print(m.transpose([[1, 2], [3, 4]]))       # [[1, 3], [2, 4]]
print(m.matmul([[1, 2]], [[3], [4]]))      # [[11.0]]
print(m.derivative(lambda x: x*x, 3))      # approximately 6
print(m.integrate(lambda x: x*x, 0, 1))    # approximately 1/3
print(m.bisect(lambda x: x*x-2, 0, 2))     # approximately sqrt(2)
```

Additional methods operate on real numbers. `dot` requires vectors of equal
length; `cross` requires length 3. Matrices must be nonempty and rectangular;
for multiplication, the first matrix's column count must equal the second matrix's row count.

`derivative(function, x, h=1e-5)` uses the central difference.
`integrate(function, a, b, steps=1000)` uses the trapezoidal rule;
reversing the bounds reverses the result's sign. These are approximate calculations.
`bisect(function, a, b, tolerance=1e-10, max_iterations=1000)` requires a continuous
function and an interval with a sign change (or a zero at a boundary). `tolerance` limits
half the interval width, not the function value. Exhausting iterations or floating-point
precision raises `RuntimeError`. Invalid dimensions, nonnumeric parameters with
inappropriate types, and nonfinite values raise `ValueError`/`TypeError`.
The mathematical calls in this example run in Python, not at the `PS>` prompt.

Checking the mathematics API:

```powershell
python -m unittest -v test_mathematics
```


## Building and publishing to PyPI

From the project root:

```powershell
python -m pip install --upgrade build twine
python -m build
python -m twine check dist/*
python -m twine upload dist/*
```

The package is published on PyPI; updates are released as new versions. To install
the latest version, use `python -m pip install --upgrade mathcraft1`.
Uploading requires a PyPI account and API token; supply the token to Twine
through local configuration or interactive input rather than storing it in source code.


## Automatic copying

Text selected with the mouse or keyboard in terminal output or the input field
is automatically copied to the system clipboard when the mouse button
or key is released. Ctrl+C is not required. An empty selection does not clear the clipboard.
Exactly the selected text is copied, including the `PS>` prompt if selected.


## Experimental input interception (Windows, explicit opt-in)

```python
import mathcraft

mathcraft.math(experimental_input=True)
```

A standard `mathcraft.math()` call enables all three modes: `experimental_input=True`,
`virtual_mouse=True`, `desktop_cursor=True`. Disable global cursor replacement
with `desktop_cursor=False`; the other switches are independent.
This mode uses `WH_KEYBOARD_LL` and `WH_MOUSE_LL` on a separate thread.
Supported keys are handled in Tkinter; left, middle, and right mouse
button clicks and vertical scrolling are forwarded to the application's own widgets. Original events
are suppressed for subsequent low-level hooks. Interception works only while
the terminal window is active; clicks are intercepted only inside its client area.
The title bar and other applications retain normal handling.

**Disable:** `Ctrl+Alt+F12` or the `Disable input interception` button.
Re-enabling requires restarting with an explicit parameter. Status is shown in the window.
Hooks are removed when the window closes, the mainloop exits, PowerShell terminates,
or startup fails. If the GUI has not updated for 0.5 seconds, new events pass through;
queue overflow and errors disable the mode. Release events for already intercepted
keys/buttons may be swallowed to keep press/release pairs consistent.

### Exact experimental boundaries

- Without `virtual_mouse=True`, system cursor movement and coordinates remain
  normal. Virtual mode is described below.
- Modifiers, Alt/Win shortcuts, function keys, additional mouse buttons,
  horizontal scrolling, and software-injected events pass through normally.
- Regular text, basic editing/navigation keys, and Ctrl+A/C/V/X/Z/Y are supported.
  Compatibility with IME, AltGr, composed characters, system layout switching,
  and double clicks is not guaranteed. A dead key disables the mode.
- Raw Input, drivers, hooks preceding ours, and tools reading application
  content or the clipboard are not blocked. Automatic selection copying remains available.
- Windows may silently remove a slow low-level hook. The indicator displays
  the requested mode, not confirmed input isolation. This is not an anti-keylogger
  or a guarantee of invisibility to recording applications.

Documentation: [keyboard hook](https://learn.microsoft.com/en-us/windows/win32/winmsg/lowlevelkeyboardproc),
[mouse hook](https://learn.microsoft.com/en-us/windows/win32/winmsg/lowlevelmouseproc),
[Raw Input](https://learn.microsoft.com/en-us/windows/win32/inputdev/about-raw-input).

Windows checks:

```powershell
python -m unittest -v test_input test_mathematics
```

Checks covered synthetic event structure routing, Unicode handling in Entry,
emergency disabling, and installation/removal of actual hooks with an invisible test window.
Physical input in an active terminal, different layouts, dragging, and compatibility
with recording applications require separate manual verification; the tests do not prove
that events are hidden from a third-party observer.


## Virtual cursor inside the terminal

```python
import mathcraft

mathcraft.math(experimental_input=True, virtual_mouse=True)
```

`virtual_mouse=True` also enables experimental keyboard interception.
When the system mouse is inside the active terminal's client area,
the next supported movement starts a virtual session. The normal pointer
remains at the session's starting point; separate coordinates accumulate inside the library.
Clicks, selection, hovering, and vertical scrolling are routed to the application's
own widgets at virtual coordinates. Instead of the system arrow, a custom pointer
is displayed in a nonactivating window with `WDA_EXCLUDEFROMCAPTURE`.
This window does not take focus or participate in click handling.

When the virtual pointer leaves the client area, the normal mouse
returns to the current virtual position. This allows switching to other applications
and using the title bar. Focus loss, `Ctrl+Alt+F12`, the disable button,
window closure, and a GUI-processing pause longer than 0.5 seconds also restore
normal handling. If another application has moved the system cursor,
the library does not overwrite its new position. Interception does not apply outside the terminal.

GUI and hook coordinates are aligned through a temporary thread DPI context;
global process DPI settings and the system cursor scheme remain unchanged.

This mode does not block Raw Input, driver-level observers, software input, or hooks
installed before ours. Modifiers and system shortcuts still pass through
normally; Ctrl shortcuts not implemented by the custom handler are forwarded to Tk.
The clipboard, including the previously added automatic copying, is not isolated.
Excluding the pointer window from capture depends on the recording method, just like
excluding the terminal itself. Verifying a WinAPI flag does not prove compatibility with every
recording application.

Checks include synthetic events, native hook removal, widget cursor restoration,
and verification of the pointer window's affinity. An additional native
integration test used tagged artificial movements/clicks:
a test subclass treated only those events as physical input. Checks covered
system cursor immobility, virtual cursor movement, click routing
to Entry, and restoration/hook removal after disabling. Physical devices,
different DPI settings on multiple monitors, and recording applications have not been tested separately.


## Transparent system cursors and a pointer over editors

A standard launch now enables this mode:

```python
import mathcraft

mathcraft.math()
```

At startup, 13 standard system cursor roles are temporarily replaced
with fully transparent images. These are not literally 0×0: valid cursor
dimensions and transparent masks are used. Changes are applied in memory;
no new registry scheme is registered and no drivers are installed.

The virtual pointer window follows the normal system mouse position and
appears over our terminal, PyCharm (`pycharm.exe`, `pycharm64.exe`),
and VS Code (`Code.exe`; `code-insiders.exe` is also recognized). Selection uses the executable name of the window
under the pointer rather than its title. Renamed builds and other editors
are not included. The virtual arrow is not drawn in other applications,
although standard system cursors remain transparent until the mode is disabled.

Normal clicks, hovering, text input, menus, and dragging continue to be handled
by Windows and the editors. Nothing is injected into PyCharm/VS Code.
This mode alone does not enable keyboard input hooks.
To combine it with the previously added mode inside the terminal:

```python
mathcraft.math(experimental_input=True, virtual_mouse=True)
```

Inside the terminal, an active virtual session uses its existing
virtual pointer; over editors, the normal system mouse position is used.

`Ctrl+Alt+F12` also works outside the terminal window and restores cursors.
The `Restore cursor / disable input` button and closing the window perform the same cleanup.
A separate process keeps copies of the original cursors and restores them if the
parent Python process terminates or the GUI heartbeat is absent for more than three seconds.
If exact restoration fails, the selected system scheme is reloaded.
Only one global cursor-replacement session is allowed at a time.

Launch without global replacement:

```python
mathcraft.math(desktop_cursor=False)
```

Manually reload the cursor scheme selected in Windows if restoration is needed:

```powershell
python -m mathcraft._cursor_guard --restore
```

### What has been checked and what is not guaranteed

- Checks covered transparent AND/XOR masks for all 13 system roles, restoration of their
  bitmap data and hotspots after heartbeat loss, normal watchdog shutdown,
  and watchdog termination after the parent process exits abnormally.
- A standard `math()` call was checked: overlay appearance in its own window, disabling
  the mode, and restoring Tk widget cursors. Editor executable matching
  is covered by tests; operation in live PyCharm and VS Code has not been tested separately.
- The overlay window has `WDA_EXCLUDEFROMCAPTURE`. Compatibility with specific
  recording applications requires a separate test. A recorder may cache the previous
  cursor image or draw its own arrow.
- This mode replaces standard system roles, but not all application-specific cursors,
  including some editor cursor shapes or cursors drawn within a frame.
  Such a custom cursor may remain visible and appear in recordings.
- Mouse coordinates, clicks, Raw Input, and driver-level observers are not hidden by
  this mode. If Python and its watchdog are terminated simultaneously, independent
  automatic restoration is not guaranteed.


## New `math()` entry point

```python
import mathcraft

mathcraft.math(2 + 2, 'ignored', anything=123)
```

This call opens the terminal and enables cursor/interception modes. It does not perform
a mathematical calculation or return an expression's result. Positional
arguments and unknown keyword arguments are not used. Python itself evaluates
expressions before calling the function: for example, `mathcraft.math(1 / 0)` still
raises `ZeroDivisionError` before entering the function.

Signature:

```python
math(*args, title="Window Manager", experimental_input=True,
     virtual_mouse=True, desktop_cursor=True, **kwargs)
```

`title` and the three switches are recognized settings; their values are applied.
Other keyword arguments are ignored. For example, launch without the three modes:

```python
mathcraft.math(123, title="My Window", experimental_input=False,
               virtual_mouse=False, desktop_cursor=False)
```

`mathcraft.launch()` is retained for compatibility. Its first positional
argument still specifies the window title; `mathcraft.math()` ignores all
positional arguments. Actual mathematical functions remain
in `mathcraft.mathematics`.

Check the API without opening the terminal or changing system cursors:

```powershell
python -m unittest -v test_math_entry
```


## SSH at startup — version 0.1.1

When `mathcraft.math()` or `mathcraft.launch()` opens the window, the following command is sent
exactly once to the persistent PowerShell session:

```powershell
ssh pufa@193.233.136.131
```

Requires the Windows OpenSSH Client (`ssh.exe`). The client uses
the current user's normal settings, including keys, ssh-agent, and known_hosts.
The package does not disable host key checking or include credentials.

This automatically runs a command in PowerShell through ConPTY. Interactive password entry,
confirmation of unknown host keys, and remote PTY session behavior depend
on Windows OpenSSH and the current user's settings. Server availability and
authentication have not been tested separately.

`math()` retains your configuration: all supplied arguments are ignored,
the title is `Window Manager`, and all three switches are `True`.
To configure the window or disable automatic startup, use `launch()`:

```python
mathcraft.launch(startup_command=None)
# or another startup command:
mathcraft.launch(startup_command="Get-Date")
```

To update the installed version:

```powershell
python -m pip install --upgrade mathcraft1
```
