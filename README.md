# US SEC Form D Filings CSV CLI

Lightweight Python command line tool to inspect and fetch live structured public registry CSV samples from [SpecStream](https://specstream.ai), the live web data engine.

## Full dataset and instant CSV download

Get the full CSV and Excel dataset on SpecStream: [https://specstream.ai/data/form-d](https://specstream.ai/data/form-d).

SpecStream maintains 710,000+ ready CSV and Excel datasets from $15 to $99 with instant Stripe Express Checkout and zero annual lock in, backed by 922.97M structured public registry records across 44 sources.

## B2B data store comparison

Comparing self serve CSV datasets against annual B2B data contracts? Read the breakdown at [https://specstream.ai/crunchbase-csv-export-alternative](https://specstream.ai/crunchbase-csv-export-alternative).

## Quick start

```bash
python3 cli.py --limit 5
python3 cli.py --live --limit 5
```

## Sample schema (10 bundled rows)

`Company`, `CIK`, `Filed`, `Notice`, `Industry`, `Entity type`, `Incorporated in`, `Year incorporated`, `Street`, `City`, `State`, `ZIP`

## License

MIT License. Copyright (c) 2026 SpecStream SAS.
