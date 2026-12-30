# Regression and migration QA examples
These are synthetic example inputs and reports for two independent, proprietary Apify Actors created by Aaron Watson. The examples are provided for learning and testing; the Actor engines are not included, copied, or licensed by this repository.

## How to catch a one-cent pricing regression
[ReleaseCheck Contract](https://apify.com/cobbled_seacave/releasecheck-contract) compares exact expected values with provided JSON or static HTML. It produces a PASS, FAIL or incomplete report for declared assertions. Use the [checkout totals demo](https://apify.com/cobbled_seacave/releasecheck-contract/examples/validate-json-checkout-totals-before-release), or inspect `releasecheck/cart-totals-correct.json` and `releasecheck/cart-totals-fault.json`. The sample quote and fitness fixtures are fictional as well. Cart report files are actual local-engine outputs from the corresponding fixture tests. A successful Actor run is not a passing comparison.

## How to check that a migration preserved records
[DataLossCheck](https://apify.com/cobbled_seacave/datalosscheck) compares authorized synthetic JSON snapshots with a declared identity, relationship and grouped-total contract. The [replacement-record demo](https://apify.com/cobbled_seacave/datalosscheck/examples/detect-missing-records-after-a-database-migration) is built in. The clean and failing fixtures in `datalosscheck/` are complete comparison inputs. Both snapshots in the replacement example have two orders and 111250 cents in CAD; replacing B with C still causes three findings: missing B, unexpected C, orphaned item reference. The companion report files are actual local outputs of engine v0.1.1. The off-cent and duplicate variants are separate deliberate faults.

## How to run the checks
1. Open the relevant Actor on Apify. Use its bundled Demo mode for a no-report-event sample.
2. For an independent synthetic fixture, paste its entire JSON input via the Actor's JSON input interface. Check the selected mode. Only use fictional data that you are authorized to test.
3. Inspect the result summary and the report in run storage (`REPORT`, as documented in the Actor). Require a complete PASS before taking a release decision. Verify that the report belongs to the intended run and fixture. Do not treat the included sample report as a new test.
4. Run your own application and database tests too. These tools compare supplied results and do not run the underlying app, connect to a database, fetch URLs, execute scripts or certify security.

## Pricing and access
Both products currently charge US$1 per eligible completed comparison report (PASS or FAIL) on paying Apify accounts. Demo and incomplete comparisons do not trigger the report event; platform resource charges and terms may still apply. Review the actual pricing and maximum run charge before execution. This repository does not contact Apify, execute a paid run or contain credentials. The supported public Apify MCP discovery interface can retrieve the exact identifiers `cobbled_seacave/releasecheck-contract` and `cobbled_seacave/datalosscheck`; search placement is not guaranteed.

## Data and rights
Synthetic, non-sensitive data only. Apify can retain inputs and reports; never submit secrets, private customer or health information, or production data. Examples can be copied for personal or commercial testing with attribution. No redistribution of either proprietary engine is authorized. See each Actor's own terms and limitations. No affiliation with any third-party brand is claimed.
