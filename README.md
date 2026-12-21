---
license: mit
pretty_name: Golf Simulator Hardware Specs and Costs
language:
- en
tags:
- golf simulator
- launch monitor
- golf simulator specs
- projector
- hitting mat
- open data
- tco
size_categories:
- 1K<n<10K
configs:
- config_name: products
  data_files:
  - split: train
    path: products.csv
  default: true
- config_name: sources
  data_files:
  - split: train
    path: sources.csv
---

# Golf Simulator Hardware Specs and Costs

Citation-backed specifications for indoor golf simulator hardware: launch monitors, projectors, enclosures and screens, hitting mats, simulator software and garage accessories. Lengths are in millimeters, weights in grams and prices in USD. Includes room clearance thresholds, 3-year standalone cost, software unlock rules and a per-claim citation file.

Source: [GolfSimWiki](https://golfsimwiki.com/) · [Data page](https://golfsimwiki.com/data/)

## Files

| File | Format | Rows | Size (KB) |
|---|---|---|---|
| `products.csv` | csv | 93 | 55 |
| `sources.csv` | csv | 1502 | 294 |
| `catalog.json` | json | 93 | 884 |

## Schema

### `products.csv`

| Column | Type | Empty | Examples |
|---|---|---|---|
| `slug` | string | 0% | `carls-ceiling-safety-foam-baffles`, `carls-side-net-extensions`, `chamberlain-rjo101-wall-mount-opener` |
| `category` | string | 0% | `accessory`, `enclosure`, `launch-monitor` |
| `brand_slug` | string | 0% | `carls-place`, `chamberlain`, `liftmaster` |
| `brand_name` | string | 0% | `Carl's Place`, `Chamberlain`, `LiftMaster` |
| `model_name` | string | 0% | `Carl's Safety Baffles (Ceiling Sky-Shot…`, `Carl's Net Wall Extensions (Pair)`, `RJO101 Ultra-Quiet Wall-Mount Garage Do…` |
| `availability` | string | 0% | `current`, `discontinued` |
| `release_year` | integer | 29% | `2022`, `2023`, `2021` |
| `predecessor_slug` | string | 91% | `flightscope-mevo-plus`, `foresight-gcquad`, `rapsodo-mlm1` |
| `msrp_usd` | number | 0% | `42.5`, `139.95`, `549.99` |
| `base_vendor_annual_usd` | integer | 0% | `0` |
| `three_year_base_cost_usd` | number | 0% | `42.5`, `139.95`, `549.99` |
| `software_billing_mode` | string | 86% | `hybrid`, `annual`, `one_time` |
| `software_annual_usd` | number | 86% | `159.99`, `200`, `300` |
| `software_lifetime_usd` | number | 97% | `349.99`, `500`, `2000` |
| `last_verified_at` | date | 0% | `2026-12-07`, `2026-12-08`, `2026-12-19` |
| `summary_fact` | string | 0% | `Hanging fabric-and-foam ceiling baffles…`, `Weighted-base triangular side shank net…`, `DIY-friendly retail jackshaft garage do…` |
| `present_parameters_json` | string | 0% | `{"accessory_kind":"ceiling_baffle","sol…`, `{"accessory_kind":"side_netting","solve…`, `{"accessory_kind":"jackshaft_opener","r…` |

### `sources.csv`

| Column | Type | Empty | Examples |
|---|---|---|---|
| `record_type` | string | 0% | `product_msrp`, `parameter`, `retailer_listing` |
| `subject_slug` | string | 0% | `carls-ceiling-safety-foam-baffles`, `carls-side-net-extensions`, `chamberlain-rjo101-wall-mount-opener` |
| `field_key` | string | 0% | `msrp_usd`, `accessory_kind`, `solves_obstacle` |
| `status_or_level` | string | 0% | `42.5`, `present`, `listing` |
| `source_kind` | string | 0% | `official`, `retailer`, `manual` |
| `source_url` | string | 0% | `https://shop.carlofet.com/golf-simulato…`, `https://shop.carlofet.com/golf-simulato…`, `https://shop.carlofet.com/golf-simulato…` |
| `checked_at` | date | 0% | `2026-12-07`, `2026-12-08`, `2026-12-19` |
| `excerpt` | string | 0% | `Carl's Safety Baffles $42.50`, `Safety Baffles hang from the enclosure …`, `Knocks down high-launch shots before st…` |

### `catalog.json`

Top-level keys: generatedAt (string), brands (31 items), categories (6 items), products (93 items), softwareCompatibility (194 items), retailers (6 items), curatedVsPairs (44 items), guides (10 items), hubs (4 items), spaceRequirementPages (15 items). The columns below describe `products`.

| Column | Type | Empty | Examples |
|---|---|---|---|
| `slug` | string | 0% | `carls-ceiling-safety-foam-baffles`, `carls-side-net-extensions`, `chamberlain-rjo101-wall-mount-opener` |
| `category` | string | 0% | `accessory`, `enclosure`, `launch-monitor` |
| `brandSlug` | string | 0% | `carls-place`, `chamberlain`, `liftmaster` |
| `brandName` | string | 0% | `Carl's Place`, `Chamberlain`, `LiftMaster` |
| `modelName` | string | 0% | `Carl's Safety Baffles (Ceiling Sky-Shot…`, `Carl's Net Wall Extensions (Pair)`, `RJO101 Ultra-Quiet Wall-Mount Garage Do…` |
| `availability` | string | 0% | `current`, `discontinued` |
| `releaseYear` | integer | 29% | `2022`, `2023`, `2021` |
| `predecessorSlug` | string | 91% | `flightscope-mevo-plus`, `foresight-gcquad`, `rapsodo-mlm1` |
| `msrpUsd` | number | 0% | `42.5`, `139.95`, `549.99` |
| `msrpSource` | object | 0% | `{"url": "https://shop.carlofet.com/golf…`, `{"url": "https://shop.carlofet.com/golf…`, `{"url": "https://www.chamberlain.com/wa…` |
| `baseVendorAnnualUsd` | integer | 0% | `0` |
| `summaryFact` | string | 0% | `Hanging fabric-and-foam ceiling baffles…`, `Weighted-base triangular side shank net…`, `DIY-friendly retail jackshaft garage do…` |
| `lastVerifiedAt` | string | 0% | `2026-12-07`, `2026-12-08`, `2026-12-19` |
| `images` | array | 0% | `[{"sha256": "59560c73487a57c203d90c369f…`, `[{"sha256": "599f4ada9a10728ebabacf906c…`, `[{"sha256": "4cc54d02b54b70e70bee6b39dd…` |
| `parameters` | object | 0% | `{"accessory_kind": {"status": "present"…`, `{"accessory_kind": {"status": "present"…`, `{"accessory_kind": {"status": "present"…` |
| `retailerListings` | array | 0% | `[{"retailerId": "carls-place", "url": "…`, `[{"retailerId": "carls-place", "url": "…`, `[{"retailerId": "official", "url": "htt…` |
| `softwareBillingMode` | string | 86% | `hybrid`, `annual`, `one_time` |
| `softwareAnnualUsd` | number | 86% | `159.99`, `200`, `300` |
| `softwareLifetimeUsd` | number | 97% | `349.99`, `500`, `2000` |

## How it is collected and updated

GolfSimWiki collects and verifies these values and publishes them as open data at https://golfsimwiki.com/data/. This dataset is a copy of those files, downloaded from the live site. A script checks the site on a schedule (weekly) and publishes a new version only when the file contents change.

## License

[MIT License](https://opensource.org/licenses/MIT). Please attribute the data to the source site:

> Data from GolfSimWiki (https://golfsimwiki.com)

## Citation

```bibtex
@misc{golf_simulator_hardware_specs_2026,
  title        = {Golf Simulator Hardware Specs and Costs},
  author       = {{GolfSimWiki}},
  year         = {2026},
  howpublished = {\url{https://golfsimwiki.com/}},
  note         = {Dataset, data published at https://golfsimwiki.com/data/}
}
```

## Last updated

Data last changed on 2026-12-21.

Row counts: `products.csv` 93, `sources.csv` 1502, `catalog.json` 93.

## Also available on

- [GitHub](https://github.com/evepupil/golf-simulator-hardware-specs)
- [Hugging Face](https://huggingface.co/datasets/evepupil/golf-simulator-hardware-specs)
- [Kaggle](https://www.kaggle.com/datasets/yeton92479/golf-simulator-hardware-specs)
