# E-Invoicing API invoice check

GitHub Action that validates the e-invoices your software generates — XRechnung, EN 16931 (UBL/CII), Peppol BIS, ZUGFeRD / Factur-X (XML or PDF), Facturae and KSeF FA(3) — with their official rule sets through the [E-Invoicing API](https://einvoiceengine.com), on every push and pull request. Validity is decided by the official rules, never by an AI model.

## Usage

```yaml
on: [push, pull_request]
permissions:
  contents: read
  pull-requests: write   # only for the PR comment
jobs:
  invoices:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - run: npm test   # or whatever writes your invoices to out/invoices
      - uses: einvoiceengine/einvoice-check@v1
        with:
          folder: out/invoices
          rules: 2026-11              # pin a rule set for reproducible builds
          baseline: einv-baseline.json
        env:
          EINV_KEY: ${{ secrets.EINV_TEST_KEY }}
```

Create a key with the scopes `ci` and `validate` at https://einvoiceengine.com/dashboard/keys (choose "CI pipeline"); a test key works within the free sandbox allowance. Store it as the repository secret `EINV_TEST_KEY`.

## Inputs

| Input | Default | |
|---|---|---|
| `folder` | — | folder with the generated invoices (not needed with `test-set`) |
| `test-set` | | id of a test set stored in your account (dashboard → Test sets); runs it on the server against each document's expected result and the previous run, instead of checking a folder |
| `rules` | `latest` | rule set version to pin, e.g. `2026-11` |
| `baseline` | | baseline file; when it exists only new failures fail the build. Create it once with `node einv-ci.mjs <folder> --baseline einv-baseline.json --update-baseline` |
| `compare-rules` | | also validate with this rule set and list files whose result would change |
| `comment` | `true` | post the summary as a pull request comment |
| `base-url` | `https://einvoiceengine.com` | API address |

The job summary lists every file with its result and the failing rule ids. Documentation: https://einvoiceengine.com/docs/ci

A passing check is a technical validation against the official rules; a recipient or portal may apply further checks. License: MIT.
