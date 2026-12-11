<p align="center">
  <img src="https://raw.githubusercontent.com/8er8/better-trace/refs/heads/main/assets/logo.png" height="90">
  <br>
  <a href="https://opensource.org/licenses/MIT">
    <img src="https://img.shields.io/badge/License-MIT-Yellow.svg" alt="License: MIT">
  </a>
  <a href="https://pypi.org/project/better-trace">
    <img src="https://img.shields.io/pypi/v/better-trace.svg" alt="PyPI Version">
  </a>
  <a href="https://python.org">
    <img src="https://img.shields.io/badge/python-3.11%2B-blue" alt="Python Version">
  </a>
  <a href="https://github.com/psf/black">
    <img src="https://img.shields.io/badge/formatting-black-black.svg" alt="Code style: black">
  </a>
</p>

<p align="center">
  A Python tool to make tracebacks colorful, context-rich, developer-friendly, and visually easier to read
</p>

## Features
- A colorful traceback powered by rich
- Multiple modes
    - Debug - Gives you helpful debugging information
    - Verbose - Gives a lot of information (Recommended)
    - Context - A balanced view of the traceback
    - Compact - Shows only the last 3 frames, good for quick debugging
    - Minimal - Shows only the last frame, containing the essentials, not for advanced debugging
- Used tags for Debug mode
- Smart suggestions for NameError, AttributeError, ModuleNotFoundError, and ImportError
- Context view (shows the surrounding lines; only for debug, verbose and context mode)
- ExceptionGroup support (with a tree view)
- Thread + Unraisable hooks (Unraisable hooks may not work now.)
- Optional logging to file
- Built-in post mortem debugger (pdb)
- A CLI powered by typer.
- Config file (better_trace_config.toml)

## Installation
Type this command to your shell:  
```bash
python3 -m pip install better-trace
```
> *Note 1*: Requires python >= 3.11; `python3` may not work on windows, so use `python` or `py`

> *Note 2*: You need to create a virtual environment in Linux or macOS to use better-trace because of PEP 668. (See [PEP 668](https://peps.python.org/pep-0668/))

> *Note 3*: Lazy modules require python >= 3.15. It will use standard modules if python < 3.15.

## Installation for contributors
Clone the better-trace github repo and install better-trace (in editable mode)
```bash
git clone https://github.com/8er8/better-trace.git --depth 1
cd better-trace
python3 -m pip install -e .
```

## Quick example
```python 
from better_trace import initialize

initialize()

# a crash
1 / 0
```
## Configuration
```python 
initialize(
    show_locals=True,
    log_exceptions=False,
    debugger=False,
    mode="verbose",
    theme="monokai",
    background_color="default",
    use_config=False
)
```

| Option | Type | Default | Description |
|--------|------|---------|-------------|
| `show_locals` | `bool` | `True` | Shows locals at crash site |
| `log_exceptions` | `bool` | `False` | Logs exceptions to `crash.log` |
| `debugger` | `bool` | `False` | Enables `pdb` post mortem debugging |
| `mode` | `str` | `"verbose"` | Output style (`debug`, `verbose`, `context`, `compact`, `minimal`) |
| `theme` | `str` | `"monokai"` | The syntax highlighting theme |
| `background_color` | `str` | `"default"` | The background color |
| `use_config` | `bool` | `False` | A value to use a setup config provided by a better_trace_config.toml |

## Mode preview

### Debug
Full traceback + locals on every frames + 3 line context + a call stack tree
![Debug mode output](https://github.com/8er8/better-trace/raw/main/assets/better_trace_debug.png)

### Verbose
Full traceback + locals + context
![Verbose mode output](https://github.com/8er8/better-trace/raw/main/assets/better_trace_verbose.png)

### Context
Balanced output with surrounding lines  
![Context mode output](https://github.com/8er8/better-trace/raw/main/assets/better_trace_context.png)

### Compact
Short and readable  
![Compact mode output](https://github.com/8er8/better-trace/raw/main/assets/better_trace_compact.png)

### Minimal
Just the last frame and the error line  
![Minimal mode output](https://github.com/8er8/better-trace/raw/main/assets/better_trace_minimal.png)

## Better-trace demo
```python
from better_trace import demo

demo()
```

## Reverting back
```python
from better_trace import revert

revert()
```

## Before and After

### Before
```text
Traceback (most recent call last):
  File "C:\python\Adamya\a.py", line 10, in <module>
    main()
  File "C:\python\Adamya\a.py", line 7, in main
    print(my_va)
NameError: name 'my_va' is not defined
```

### After
![Better-trace output](https://github.com/8er8/better-trace/raw/main/assets/better_trace_verbose.png)

## Why better-trace?
Because the default python traceback is informative but is really ugly and sometimes hard to read.

But better-trace makes tracebacks easier to read by--
- Making tracebacks easier to read
- Giving more info
- Coloring and syntax higlighting powered by rich
- Five different modes
- And much more 

## Notes
- Optionally requires `rich`
- Works best in modern terminals
- Designed for developer experience (not beginner-oriented)

## Credits

### Main developer
**Adamya Mondal** - creator, designer, and maintainer of this project

### Built with
- Python Standard Library
- rich (Huge credits to developers of rich)

### Inspiration
Python's default traceback is really minimal and even with colors, it doesn't have features like   showing local variables or syntax highlighting or a context view.
So we fixed it to make it more developer-friendly

### Contributions
- **Adamya Mondal** (for being the main dev)
- Open for contributors
> *Note*: Contributors who are willing to contribute better-trace should read the 'Installation for contributors' section

### License
This project is licensed under the MIT license.