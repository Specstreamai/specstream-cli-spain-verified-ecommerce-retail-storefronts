# Spain Verified Ecommerce Retail Storefronts CLI

Zero dependency Python CLI and verified 50 row zero PII CSV sample for the **Global Ecommerce and Retail Stores v2 Directory** (11,885,828 total rows across global verified ecommerce and retail storefront lists on SpecStream).

## Quick Start

```bash
python3 cli.py --limit 5 --json
python3 cli.py --search "active" --limit 10
```

Query the live SpecStream API ($2 free credit on signup, no card required at https://specstream.ai/app):

```bash
export SPECSTREAM_API_KEY="ss_live_..."
python3 cli.py --live-query "Spain Verified Ecommerce Retail Storefronts"
```

## Sample Schema

Columns: `store_name`, `category`, `channel_label`, `website`, `city`, `region`, `country`, `brand_name`, `status`, `source_url`

## Full Dataset

* Browse the complete live catalog: https://specstream.ai/data/global-ecommerce-retail-v2-lists
* All buyable datasets: https://specstream.ai/data

## License

MIT License. Copyright (c) 2026 SpecStream SAS.
