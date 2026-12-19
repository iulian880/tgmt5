# TGMT5

Desktop app for reviewing Telegram trading signals and routing approved orders to MetaTrader 5.

[![Tests](https://github.com/iulian880/tgmt5/actions/workflows/tests.yml/badge.svg)](https://github.com/iulian880/tgmt5/actions/workflows/tests.yml)
[![Latest release](https://img.shields.io/github/v/release/iulian880/tgmt5)](https://github.com/iulian880/tgmt5/releases/latest)

TGMT5 starts in **MONITOR** mode. Explore the interface with a simulated broker and Telegram feed before connecting an account. Live trading requires explicit opt-in and can result in financial loss. Simulated results do not predict live performance.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/screenshots/01-dashboard.png">
  <img alt="TGMT5 dashboard with simulated account data" src="docs/screenshots/light/01-dashboard.png">
</picture>

## Try the sandbox

**Windows download** · Choose the installer or portable executable from [Releases](https://github.com/iulian880/tgmt5/releases/latest). The build uses a self-signed test certificate. Review [installation and signing](docs/INSTALL_WINDOWS.md) before running a downloaded binary.

**From source** · Use Git, Python 3.12 or newer and a graphical desktop. The sandbox needs no Telegram credentials or MT5 terminal. In Windows PowerShell with Python 3.12 installed, run

```powershell
git clone https://github.com/iulian880/tgmt5.git
cd tgmt5
py -3.12 -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install -e ".[dev]"
python -m tgmt5 --sandbox
```

On macOS or Linux, replace the two PowerShell environment commands with `python3.12 -m venv .venv` and `source .venv/bin/activate`.

For a connected session on Windows, follow the [Telegram setup](docs/TELEGRAM_SETUP.md) and [MT5 demo setup](docs/MT5_DEMO_SETUP.md), then run `python -m tgmt5`. Review the [execution modes and risk settings](docs/USER_GUIDE.md) before enabling orders.

## How a signal moves through TGMT5

1. **Parse** · Telethon delivers messages to a bounded queue. A deterministic parser extracts the symbol, direction, entry, stop and targets. Ambiguous signals can be reviewed manually.
2. **Check** · A single worker serializes broker calls. The risk engine evaluates position size, exposure and loss limits. Account checks run at connection and before trade requests.
3. **Record and reconcile** · The engine records each order leg in SQLite before submission. After an uncertain response it checks broker records before deciding whether to retry.

The desktop interface uses PySide6 and qasync. SQLAlchemy and Alembic manage local state. See the [architecture guide](docs/ARCHITECTURE.md) for the execution state machine and recovery rules.

[Signal review](docs/screenshots/02-signals.png) · [Risk settings](docs/screenshots/04-risk.png) · [Position management](docs/screenshots/03-positions.png) · [Trade history](docs/screenshots/06-history.png)

## Two cases to try without a live account

The [execution tests](tests/test_engine.py) use a simulated broker. One test sends an incomplete message with no stop price. TGMT5 asks for manual review and sends no order. Another simulates a broker accepting the order before the reply times out. Reconciliation finds the open position and the test checks that there was just one submission.

Run both cases in the activated development environment.

```sh
python -m pytest -q tests/test_engine.py -k "ambiguous_goes_to_manual_review or timeout_but_executed"
```

[Check the Windows packaging run](https://github.com/iulian880/tgmt5/actions/workflows/build.yml) for the installer, portable build and sandbox launch check.

## Verification

Run `python -m pytest -q` in the activated development environment. The default suite excludes the [optional demo integration test](tests/test_demo_e2e.py), which requires Windows, explicit consent and demo credentials. It opens and closes a demo order.

[CI](.github/workflows/tests.yml) covers Python 3.12–3.14 on Ubuntu and Windows. The [Windows build](.github/workflows/build.yml) packages both executables and smoke-tests the portable app in sandbox mode.

[Test report and limitations](docs/TEST_REPORT.md) · [Troubleshooting](docs/TROUBLESHOOTING.md) · [Release notes](docs/release-notes)

## License

[MIT](LICENSE) © 2026 Petcu Iulian
