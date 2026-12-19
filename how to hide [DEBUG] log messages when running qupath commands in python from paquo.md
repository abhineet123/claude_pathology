# Prompt 1
> [!NOTE]
> how to hide [DEBUG] log messages when running qupath commands in python from paquo

Those `[DEBUG]` lines come from QuPath's Java logging (logback) inside the JVM that paquo starts, not from Python's `logging` module, so you need to set the level on the Java side. I haven't run these here, and the details can vary with your paquo and QuPath versions.

## Option 1: QuPath's `LogManager` (simplest)

```python
from paquo.java import LogManager

LogManager.setWarn()   # or .setError() / .setInfo()

from paquo.projects import QuPathProject
# ... your code
```

Run this before your QuPath commands.

## Option 2: set the logback root logger via JPype

Use this if `LogManager` isn't available in your version:

```python
import paquo.java  # makes sure the JVM is started
from jpype import JClass

LoggerFactory = JClass("org.slf4j.LoggerFactory")
Level = JClass("ch.qos.logback.classic.Level")

root = LoggerFactory.getLogger("ROOT")
root.setLevel(Level.WARN)   # or Level.ERROR / Level.INFO
```

You can also silence only one noisy logger instead of everything:

```python
LoggerFactory.getLogger("qupath.lib.images.servers").setLevel(Level.ERROR)
```

## Option 3: the paquo CLI

If the messages appear when you use the `paquo` command line, there is a setting for it in `.paquo.toml`:

```toml
cli_force_log_level_error = true
```

or as an environment variable:

```bash
export PAQUO_CLI_FORCE_LOG_LEVEL_ERROR=true
```

This only affects the CLI, not your own scripts.

If none of these work, tell me your paquo and QuPath versions and paste an example log line.

