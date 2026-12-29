# Beaver's Choice Paper Company

This project uses four Pydantic AI agents and the supplied SQLite starter data
to simulate inventory checks, quotes and orders. See
[design_notes.md](design_notes.md) for the architecture, evaluation and
limitations, and [workflow.svg](workflow.svg) for the workflow diagram.

## Setup

Use Python 3.12 or later (tested with Python 3.14). Create a virtual
environment with `python -m venv .venv` and install the dependencies with
`.venv\Scripts\python -m pip install -r requirements.txt` on Windows. On
Unix-like systems use `.venv/bin/python -m pip install -r requirements.txt`.

Copy `.env.example` to `.env`, then set `UDACITY_OPENAI_API_KEY` locally. Never
include `.env` in a submission. The program sends model requests to the
Vocareum proxy using `gpt-6-luna` with reasoning disabled. Running the
evaluation consumes API credits.

## Evaluation

From the project directory, run:

`.venv\Scripts\python project_starter.py --evaluate --simulate-acceptance --simulate-specifications --output evaluation_rerun.csv`

Replace `.venv\Scripts\python` with `.venv/bin/python` on Unix-like systems.
The evaluation treats sample requests as accepted **for simulation only** and
assumes unverified product attributes, which are disclosed in each response.
Omit `--simulate-specifications` for conservative checks instead. The command
will not overwrite an existing output file; choose a different `--output`
path for another run.

Each run initializes an isolated temporary database and removes it afterward;
it does not modify a production database. Sales and supplier replenishments
are simulations, not actual payments, deliveries, supplier orders or verified
product commitments. The simulation records the customer subtotal as paid
upon acceptance, and supplier purchases as paid when the consolidated stock
shipment is estimated to arrive. Customer delivery is estimated one day
later. Request-date and projected future cash are shown separately.
The financial report is a simplified cash-and-inventory view, not accrual
accounting, and does not record liabilities or deferred revenue.

## Text requests and offline tests

Run `.venv\Scripts\python project_starter.py --self-test` for offline checks
that do not use the model or API credits.

For a single inventory question, create a new local simulation database with
`.venv\Scripts\python project_starter.py --request "How much A4 paper is in stock?" --database beavers_choice.db --initialize-database`.
Omit `--initialize-database` on subsequent requests; initialization refuses
to overwrite an existing file. Use `--date YYYY-MM-DD` to select a simulated
request date.

For a quote, pass the customer's text with `--request`. The default is
conservative about unspecified product attributes and does not record a sale.
Add `--prompt-for-acceptance` to display the exact quote and ask the user to
type `ACCEPT` before recording a simulated order. The printed request ID can
be supplied with `--request-id` for an idempotent retry of the same request.
Never put private customer information in command-line arguments on a shared
computer.
