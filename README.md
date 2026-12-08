# Mexico luxury-property listing records, site H (January–April 2026): sample and aggregates

1,247 sale listing records from a luxury-property website, for the geographic area of Mexico, collected January 24 to April 3, 2026, in one table with unified columns, INEGI municipality codes and quality flags. This dataset is a free trailer of that table: a 90-row sample, listing counts by state, operation and property type, a coverage map in 0.1° cells, and the data dictionary.

These are listing records of the website, not a list of current offers: all were marked active when collected, which does not confirm that they were still available.

**Full dataset:** 1,247 rows, one per listing; CSV and Parquet, with README and data dictionary. Full file: see [noctivel.com/en/datos/](https://noctivel.com/en/datos/?utm_source=github&utm_medium=dataset&utm_campaign=mexico-luxury-property-site-h-listings-sample) or write to contacto@noctivel.com

## What is in this dataset

| File | What it is |
|---|---|
| `sample.csv` | 90 listing records drawn for this copy from a 100-row selection. It is not representative of the full file |
| `aggregates/listings_by_state_and_operation.csv` | Listings per state and operation, counted on the full file (with INEGI state keys) |
| `aggregates/listings_by_state_and_type.csv` | Listings per state and property type, counted on the full file (with INEGI state keys) |
| `aggregates/coverage_cells_0_1_degree.csv` | One row per 0.1° cell with 25 listings or more, named by its centre: a size class for all listings, for sale and for rent (classes 1 to 9 start at 25, 50, 100, 250, 500, 1,000, 2,500, 5,000, 10,000 listings; 0 means fewer than 25). Listings offered for both count only in the total. No counts, prices or exact coordinates; listings without usable coordinates are left out |
| `data_dictionary.csv` | Each column: type, meaning and share of rows of the full file with a value |
| `LICENSE.txt`, `CHANGELOG.md`, `manifest.sha256` | Sample license, version history and file checksums |

## Coverage of the full file

- 1,247 sale listing records, collected January 24 to April 3, 2026.
- Each row is one sale listing: the status the source gave it, property type, asking price in US dollars, state, municipality (with its official INEGI code), city and coordinates, bedrooms, bathrooms, built and land area, and the creation and last-modification dates the website holds.

## What Noctivel adds

- A short common vocabulary for property type.
- State names written as the 32 federal entities and, where the municipality is known, its official (INEGI) code.
- Municipality names and codes: Consejo Nacional de Población (CONAPO), 2020 municipal marginalization index, published on datos.gob.mx under the Creative Commons Attribution 4.0 licence (CC BY 4.0, https://creativecommons.org/licenses/by/4.0/). Only the names and codes were used, unchanged. Matching each record to a municipality is Noctivel's work, not CONAPO's, and CONAPO does not endorse this product.
- Quality flags on areas and rooms that look implausible, on repeated records and on coordinates, kept and flagged rather than corrected.
- Its own row identifier; no contact columns and no free text in this edition.

## Provenance

Listing facts collected January 24, 2026 to April 3, 2026 by Noctivel's own software from a luxury-property website, for the geographic area of Mexico. The source took no part in the collection and does not endorse this dataset. The data was collected without an account or login, and without a license or agreement with the source. This edition carries no title, description or contact columns.

Full provenance, including the source's name and how the data was collected, is in the data sheet, available on request at contacto@noctivel.com

## Limits

- Asking prices, not the prices at which properties sold; not a property valuation. All are in US dollars because that is what the website was asked for: they may be its own conversion from another currency, at an unknown rate.
- It is the inventory the website showed to our software, not the market: a single website with listings of many agencies, sale listings only, with no guarantee of completeness. Coverage by state is very uneven.
- It is not a snapshot of the market on the collection dates: publication dates run from 2016 to 2026, and 493 records are a year or more older than the collection.
- Where the website asks not to show the address (1,114 records, flagged), the coordinates, when there are any, are rounded to two decimals (about 1 km). Where it held a placeholder point instead of the property's, there are no coordinates.
- On 329 records the last-modification date is on or about the day the record was collected: do not read it as the date the listing changed.
- Values are as published: implausible areas occur (20 records carry 99,999 m², which looks like a placeholder). They are flagged, not corrected; filter on the flag columns before computing averages.
- One source: listings also published on other sites are not matched or removed.
- A fixed-date file, collected January 24 to April 3, 2026: there are no later deliveries and no price history.
- The sample is not representative: do not use it to estimate proportions or prices.

## License

Noctivel grants you a free, non-exclusive license to download this sample and use it to evaluate the data, including in internal analyses and tests. You may not resell or redistribute these rows, in whole or in part. If you publish results computed from them, cite Noctivel. Noctivel licenses its compilation and the layers it adds, and does not claim any license or agreement with the source. The full file is sold under Noctivel's standard license: https://noctivel.com/en/terminos/ This copy is marked: its rows were drawn for this channel and carry identifiers that differ from those of any other copy. No row was invented or altered.

## Citation

Noctivel (2026). Mexico luxury-property listing records, site H: sample and aggregates. Version v2026.12.
