# GCP Spot VM prices: asia-northeast3 (Seoul)

Daily record of Google Cloud Spot VM prices in the `asia-northeast3` (Seoul) region, stored as JSON.

- **Source:** [Spot VMs pricing](https://cloud.google.com/spot-vms/pricing)
- **Schedule:** once a day at 18:00 KST (UTC+9)
- **Unit:** USD per vCPU per month

## Paths

| Path | Content |
|---|---|
| `latest.json` | Most recent prices, overwritten on every update |
| `YYYY/MM.json` | Daily prices for one month, e.g. `2027/01.json` |

Base URL for reading the files:

```
https://raw.githubusercontent.com/banyazavi/gcp-spot-price-history/asia-northeast3/
```

Examples:

```
https://raw.githubusercontent.com/banyazavi/gcp-spot-price-history/asia-northeast3/latest.json
https://raw.githubusercontent.com/banyazavi/gcp-spot-price-history/asia-northeast3/2027/01.json
```

A monthly file is created by the first update of that month, so its URL returns 404 until then.

## JSON structure

The values below are examples, and the price lists are shortened.

### `latest.json`

```json
{
  "region": "asia-northeast3",
  "unit": "USD per vCPU-month",
  "date": "2027-01-01",
  "prices": {
    "e2-standard": 16.22206,
    "n2-standard": 15.71836
  }
}
```

| Field | Type | Description |
|---|---|---|
| `region` | string | Google Cloud region |
| `unit` | string | Unit of every price in the file |
| `date` | string | Date of the prices in KST, `YYYY-MM-DD` |
| `prices` | object | Machine type → price |

### `YYYY/MM.json`

```json
{
  "region": "asia-northeast3",
  "unit": "USD per vCPU-month",
  "prices": {
    "2027-01-01": {"e2-standard": 16.22206, "n2-standard": 15.71836},
    "2027-01-02": {"e2-standard": 16.22206, "n2-standard": 15.71836}
  }
}
```

| Field | Type | Description |
|---|---|---|
| `region` | string | Google Cloud region |
| `unit` | string | Unit of every price in the file |
| `prices` | object | Date in KST (`YYYY-MM-DD`) → machine type → price |

A date is missing if no prices were collected that day. A machine type is missing from a date if its price could not be read.

## Machine types

Each price is the monthly price of the 8-vCPU machine (e.g. `n2-standard-8`) divided by 8.

| Series | Keys |
|---|---|
| E2 | `e2-standard`, `e2-highmem`, `e2-highcpu` |
| N1 | `n1-standard`, `n1-highmem`, `n1-highcpu` |
| N2 | `n2-standard`, `n2-highmem`, `n2-highcpu` |
| N2D | `n2d-standard`, `n2d-highmem`, `n2d-highcpu` |
| N4 | `n4-standard`, `n4-highmem`, `n4-highcpu` |
| C2 | `c2-standard` |
| C2D | `c2d-standard`, `c2d-highmem`, `c2d-highcpu` |
| C3 | `c3-standard`, `c3-highmem`, `c3-highcpu` |
| C4 | `c4-standard`, `c4-highmem`, `c4-highcpu` |
