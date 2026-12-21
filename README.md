<div align="center">

# 🛡️ Project Sentinel

**Find the flaw. Draft the fix. Check it.**

An AI security agent for your terminal. It plans a fix, writes a patch and, for Python,<br />
runs Bandit over it, retrying until the findings clear or it has had five attempts.

[![PyPI](https://img.shields.io/pypi/v/sentinel-sec?color=14213d)](https://pypi.org/project/sentinel-sec/)
![Python 3.10+](https://img.shields.io/badge/python-3.10%2B-14213d)
[![MIT licence](https://img.shields.io/badge/licence-MIT-14213d)](https://github.com/VaibhavBhagat665/sentinel-sec/blob/main/LICENSE)
[![Downloads](https://img.shields.io/pypi/dm/sentinel-sec?color=14213d)](https://pypi.org/project/sentinel-sec/)

<img src="https://raw.githubusercontent.com/VaibhavBhagat665/sentinel-sec/main/demo.svg" alt="Sentinel retries a SQL injection fix until verification passes" width="800" />

</div>

> **Beta software. Read this before you run `apply`.**
> It replaces your whole file with model output, even if the check failed, and the model writing the patch does not see your original code. Commit your work first and review every change.

## Quick start

You need Python 3.10 or newer and [Ollama](https://ollama.ai/download).

```bash
pip install sentinel-sec
ollama pull llama3
sentinel fix app.py
```

`sentinel fix` prints a proposed patch and leaves your file as it is. You can point it at a particular problem:

```bash
sentinel fix app.py -m "SQL injection in the login query"
```

## How it works

1. **Plan.** The model reads your file and describes the weakness and how to fix it.
2. **Patch.** A second prompt writes code from that plan.
3. **Check.** Bandit scans Python patches.
4. **Reflect.** If Bandit finds something, its feedback goes back to step 2, for up to five attempts.

A clean scan means Bandit found nothing. It does not prove the code is secure, or that it still does what you need.

## Language support

| Language | Writes a patch | Checks the patch |
|:--|:--:|:--:|
| Python | Yes | Yes, with Bandit |
| JavaScript, TypeScript | Yes | Not yet |
| Java, C, C++, Go, SQL | Yes | Not yet |

## Choose your model

**Ollama** runs on your machine, with no API key. Keep `GROQ_API_KEY` unset, because it takes priority over Ollama and sends your code to Groq. To use another model or server:

```bash
export OLLAMA_MODEL="llama3"
export OLLAMA_HOST="http://localhost:11434"
```

**Groq** does not currently work on free or developer accounts: version 0.2.2 requests `llama-3.1-8b-instant`, which [Groq has retired](https://console.groq.com/docs/deprecations) for those tiers.

## Commands

| Command | What it does |
|:--|:--|
| `sentinel setup` | Prints a setup guide |
| `sentinel fix <file>` | Shows a proposed patch |
| `sentinel apply <file>` | Generates a new patch and writes it to the file |
| `sentinel ui` | Starts the web dashboard (see known issues) |
| `sentinel version` | Shows version information |

Before writing, `apply` saves your file as `<file>.bak`. Running it again overwrites that backup.

<!-- Delete each line below as you fix it -->
## Known issues in 0.2.2

- Non-Python patches are reported as passing without being scanned.
- The patch writer receives the plan, not your source file.
- A patch that still fails after five attempts is shown as successful.
- `apply` runs the model again, so its patch can differ from the one `fix` showed.
- `sentinel ui` fails when you send your first message.
- `sentinel version` reports 0.2.0.
- The CVE lookup starts empty on a pip install.

## Contributing

Fixes for the issues above are a great place to start.

```bash
git clone https://github.com/VaibhavBhagat665/sentinel-sec.git
cd sentinel-sec
pip install -e .
sentinel fix examples/vulnerable_sql.py
```

Then branch, commit and open a pull request. Found something else? [Open an issue](https://github.com/VaibhavBhagat665/sentinel-sec/issues).

## Licence

[MIT](https://github.com/VaibhavBhagat665/sentinel-sec/blob/main/LICENSE). Made by [Vaibhav Bhagat](https://github.com/VaibhavBhagat665).