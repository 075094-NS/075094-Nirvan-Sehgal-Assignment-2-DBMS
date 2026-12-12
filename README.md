# 075094 Nirvan Sehgal – Assignment 2 DBMS
**Two business problems, analysed with MongoDB queries** · Olist Brazilian e-commerce data (real, anonymised orders)

> **How this repository is packed:** GitHub's browser upload limits file size, so the project folder is stored as 12 zip parts (each under 7 MB).
> Download all twelve and unzip them into the same place; together they recreate the folder `075094-Nirvan-Sehgal-Assignment-2-DBMS/` (33 files).
> - `part01` – scripts, MongoDB queries, outputs, README and report
> - `part02`–`part07` – cleaned data (5 order files, products and sellers)
> - `part08`–`part12` – original Olist CSV files, licence and checksums
> The report (`075094-Nirvan-Sehgal-Assignment-2-DBMS.docx`) and this README are also uploaded unzipped.


Full report: `075094-Nirvan-Sehgal-Assignment-2-DBMS.docx`

## Problems
| | Problem 1 – Late deliveries | Problem 2 – Seller quality |
| --- | --- | --- |
| Stakeholder | Head of Logistics | Seller Relations (marketplace) manager |
| Decision | Which customer states to prioritise for carrier/route fixes and delivery-estimate changes | Which established sellers to put in a quality-improvement programme |
| Population | Delivered orders with a delivery date, purchased Jan 2017 – Aug 2018 (96,203) | Same, single-seller orders with a usable review (94,299; 2,922 sellers) |
| Metric | Late-delivery rate = late orders / delivered orders (%) | Low-review rate = orders whose latest review is 1–2 stars / reviewed orders (%) |
| Threshold | States ranked only with ≥ 500 orders | Sellers ranked only with ≥ 50 orders; flagged at ≥ 2 × platform rate (24.67%) |

## Data source and preparation
- Source: Olist, `github.com/olist/work-at-olist-data` (`/datasets`), MIT licence (`data/raw/LICENSE_olist_MIT.txt`).
  The same data is published on Kaggle as *Brazilian E-Commerce Public Dataset by Olist*.
- Raw files: `data/raw/*.csv` (checksums in `SHA256SUMS.txt`; `scripts/download_data.py` re-downloads and verifies them).
- Cleaning: `scripts/clean_data.py` runs the quality checks, applies 23 documented steps and re-runs the checks.
  Nothing is deleted; problem records are repaired, set to null with a flag, or kept with a flag.
  Evidence: `outputs/validation_before.csv`, `outputs/validation_after.csv`, `outputs/cleaning_log.csv`, `outputs/reconciliation.txt`.
- Clean data: `data/clean/orders_1..5.json` (one document per order, with customer, items, payments and reviews embedded),
  `products.json`, `sellers.json` (referenced from `orders.items`).

## Setup and query order
Requirements: Python 3.9+ with pandas (only to re-run cleaning), MongoDB 5.0+ (tested on 9.0.9), mongosh or MongoDB Compass.
```
python scripts/clean_data.py                          # optional: rebuilds data/clean and outputs
mongosh --quiet --file mongo/01_load_and_check.js     # load into database olist_a2, indexes, integrity checks
mongosh --quiet --file mongo/02_problem1_delivery.js  # Problem 1
mongosh --quiet --file mongo/03_problem2_sellers.js   # Problem 2
python scripts/reference_results.py                   # optional: independent pandas cross-check
```
In MongoDB Compass the scripts can also be pasted into the built-in mongosh shell (they fall back to
`C:/Users/nirva/Documents/075094-Nirvan-Sehgal-Assignment-2-DBMS`; edit `BASE` if the folder is elsewhere).
Each script saves its output in `outputs/` (`01_load_output.txt`, `02_problem1_output.txt`, `03_problem2_output.txt`).

## Expected results
- Load: 99,441 orders, 112,650 items, 103,886 payments, 99,224 reviews; item price total 13,591,643.70 BRL; all integrity checks 0.
- Problem 1: 6,531 of 96,203 orders late (6.79%). Highest rates: MA 17.53%, CE 13.83%, BA 12.17%, RJ 12.14%.
  RJ and SP hold 22.9% and 27.8% of all late orders. Late orders average 2.27 stars vs 4.29 on time.
- Problem 2: platform low-review rate 12.34%; 408 sellers eligible; 20 flagged (2,981 orders, 3.48% of GMV,
  7.86% of all low reviews); 9 of them stay above the flag line even on on-time orders.
- Every reconciliation line prints `matchesNational: true` / `matchesPlatform: true`.

## Limitations
Observational data from one marketplace, 2017–2018; "late" is measured against Olist's own estimated date;
review scores are associated with lateness but the data cannot prove cause; multi-seller orders (1,272) and
orders without a usable review are excluded from Problem 2; with 408 sellers tested about 1–2 could be flagged by chance.

AI use: drafted with the help of Claude (Anthropic); I ran every script and checked every result.
