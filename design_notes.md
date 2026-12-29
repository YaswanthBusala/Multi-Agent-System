# Beaver's Choice: design and evaluation report

## Scope and workflow

The program is a **fictional simulator**, not an integration with payment
processors, warehouses, suppliers or shipping carriers. It accepts and
returns text and uses Pydantic AI with four agents:

1. The **orchestrator** interprets the request into structured items, dates
   and intent. The Python coordinator validates that interpretation and
   directs the sequence.
2. The **inventory agent** calls its inventory tool to check available stock,
   scheduled commitments, supplier lead times and funding.
3. The **quote agent** calls its quote tool to look for historical discount
   patterns and calculate itemized prices.
4. The **sales agent** calls its sales tool to return a quote or record an
   explicitly authorized simulated order.

[workflow.svg](workflow.svg) shows the sequence and the helpers owned by each
worker. The coordinator checks that each required worker tool actually ran;
the model's free-text output cannot itself authorize a database transaction.
In normal text mode, a sale is recorded only after the user sees the quote and
types `ACCEPT`. The evaluation uses explicit command-line flags to assume
acceptance and unverified specifications for its fictional cases.

## Starter functions and tool assignments

| Function | Role |
| --- | --- |
| `generate_sample_inventory` | Creates the seeded subset of the product catalog, including initial stock and minimum levels. |
| `init_database` | Creates the transaction, inventory, request and historical quote tables and loads the CSV data. It replaces tables, so the program invokes it only for a new explicitly requested database or an isolated temporary test database. |
| `get_all_inventory` | Supplies an inventory snapshot to the inventory tool. |
| `get_stock_level` | Supplies per-item stock to the inventory and sales logic. |
| `get_supplier_delivery_date` | Estimates replenishment lead time from the order date and shortage. This is an estimate, not a supplier commitment. |
| `get_cash_balance` | Supplies available cash for purchasing decisions and evaluation reporting. |
| `search_quote_history` | Supplies prior quote explanations for the quote tool's discount policy. |
| `create_transaction` | Writes supplier stock orders and simulated sales. It can use the same SQLite connection as the encompassing transaction. |
| `generate_financial_report` | Provides an internal cash and inventory health report; the evaluation records its inventory value. |
| `run_test_scenarios` | Runs every sample request in chronological order in a temporary database and writes the evaluation CSV. |

The original helper for transaction IDs was changed to obtain the inserted
row ID from the same connection. Invalid transaction values and invalid dates
raise errors instead of silently returning a success-shaped value. The quote
history search now implements its documented any-term matching.

## Decisions and safeguards

- **Stock and timing:** The inventory tool checks present stock and future
  commitments, purchasing only a shortage. All shortages for an order are
  assumed to arrive together on the latest estimated supplier arrival date.
  The simulated customer delivery occurs one day later. The sales tool
  rechecks stock and funding while holding an SQLite `BEGIN IMMEDIATE` lock.
- **Cash:** As approved for this evaluation, the simulated customer pays the
  quoted subtotal on acceptance; supplier purchases are paid when the
  consolidated shipment is received. Stock is added on receipt and deducted
  on simulated customer delivery. A separate `cash_date` keeps cash and stock
  movement dates distinct. Future supplier affordability is checked before
  commit.
- **Transactions:** All lines of an order and replenishment are committed
  together or rolled back. Request IDs and a request fingerprint prevent
  repeat processing or reuse of the same ID with different content.
- **Pricing:** The starter's listed unit price is treated as simulated
  procurement cost. The quote applies a 1.5 multiplier, followed by a 5%
  discount at 500 units; at 1,000 units it applies 10% when a retrieved
  historical explanation contains a discount of at least 10%. Amounts are
  rounded to cents per line. Customer responses state that tax and delivery
  charges are excluded. This heuristic does not establish market
  competitiveness or use unverified historical totals as unit prices.
- **Catalog uncertainty:** The starter does not specify many requested sizes,
  colors, grades and certifications. Normal text mode rejects attributes
  that the model identifies as unverified, but model interpretation is not
  a guarantee that every missing specification will be identified. The
  user-approved evaluation assumes such attributes for
  matching generic products and explicitly lists each assumption in the
  response. Unsupported underlying products, unspecified package
  conversions and impossible deadlines are rejected. These conditional
  simulated orders are not proof that real goods meet the requirements.
- **Security and privacy:** Database values are parameterized; the customer
  text is treated as untrusted input. The model key is read from `.env` or
  the environment and is not included in the submission. Customer-facing
  responses do not include the internal cash balance, historical requests or
  procurement costs. Review quotes and assumptions before any real-world use.

The report's cash and inventory totals are a simplified simulation. They do
not include deferred revenue, payables, tax, shipping charges or other
liabilities, and must not be used as an accounting statement.

## Evaluation

The reproducible command and environment setup are in [README.md](README.md).
The sample evaluation uses all rows in `quote_requests_sample.csv`. Its
recorded outcomes and financial projections are in
[test_results.csv](test_results.csv). Each fulfilled status means
**simulated accepted and scheduled**, not proof of actual shipment or payment.
Future balances are projections calculated when each request was processed;
subsequent requests can change them.

The final run processed all **20** requests: **8** were simulated as accepted
and scheduled, and **12** were left unfulfilled. All eight accepted requests
changed request-date cash. Simulated accepted subtotals were $1,980.57 and
scheduled supplier payments were $1,137.55. Cash in the simulation moved from
$45,059.70 initially to $45,902.72 as of April 17, 2025. The $843.02 difference
is a cash movement, not an accounting profit; tax, shipping and liabilities
are excluded.

For example, request 1 was scheduled for April 2 with a $97.50 subtotal, but
its A4 size, cardstock grade and colors were explicitly assumed. Request 5
received a 10% volume discount and a simulated April 10 delivery estimate,
again with stated size and color assumptions. Request 13 was rejected because
its earliest estimate, April 13, missed the April 10 deadline. Request 2 was
rejected because balloons were not listed, and request 20 because finished
posters and tickets were not catalog products.

These results show that the workflow can coordinate replenishment, bulk
pricing and dated cash records while explaining rejections. They also show a
major weakness: **every accepted case depended on unverified product
specifications**. Actual fulfillment would require confirming those details,
and the model can make extraction or classification errors.

## Verification

The script's `--self-test` checks quantity validation, explicit authorization,
separate payment and inventory dates, future stock commitments and
idempotency without using an API key. Additional checks exercised supplier
funding rollback, date-inclusive stock queries, rejected invalid
transactions, historical search, and the real text interface with an
explicitly accepted simulated quote. The final dataset run uses the
configured Vocareum `gpt-6-luna` endpoint with reasoning disabled. Since a
language model interprets free text, a repeated run can produce different
interpretations or assumptions.

## Improvements

1. Replace the generic starter catalog with verified SKUs, dimensions,
   certifications, packaging and supplier availability. Require confirmation
   whenever an exact match is not available, instead of assuming a match.
2. Add real order, payment, receipt, shipping and cancellation states with
   reconciliation, deferred revenue and supplier liabilities. Integrate with
   actual services only after authorization, security review and testing.
3. Use comparable historical **unit** prices, validated quantities and
   market data rather than extracting discount percentages from unrelated
   historical explanations. Consider minimum margins, tax and delivery
   charges explicitly.
4. Add supplier capacity and transit calendars, proactive reorder thresholds,
   demand forecasts, and human review of ambiguous or adversarial inputs.
