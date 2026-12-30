# Olist E-commerce Analytics — BI Case Study

A data analytics coursework project demonstrating relational data preparation, business-intelligence modeling, and dashboard migration across Power BI and Tableau.

This repository is a **documented case study**, based on the actual project presentation. The original PBIX and TWBX workbooks and raw datasets are not included because their files and redistribution rights have not been verified. This is not a reconstructed executable dashboard.

![Project workflow and order-items bridge](docs/project-overview.png)

## Project workflow
- Ingested nine Olist CSVs using Power Query.
- Investigated duplicate ZIP code prefixes in the geolocation reference and applied deduplication to establish a dimension-style relationship. A production implementation should define and validate a meaningful deterministic aggregation policy for nonidentical locations.
- Modeled order-level facts and customer, payment, and review data. Connected product information via the Order Items bridge because Products has no order ID.
- Used safe DAX division, a dedicated calendar for time intelligence, and distinct review ID counts rather than summing star ratings.
- Recreated worksheet-level relationships in Tableau, corrected geographic roles for Brazilian states, and enabled dashboard cross-filter interactions.

```mermaid
flowchart LR
  C[Customers] --> O[Orders]
  O --- P[Payments]
  O --- R[Reviews]
  O --- I[Order Items]
  I --- PD[Products]
```

*Simplified relationship diagram, not a claim about exact workbook cardinalities or all joins.*

## Example DAX from the project
```DAX
AOV = DIVIDE([Total Sales], [Total Orders], 0)
```

Definitions of Total Sales and Total Orders belong in the workbook; ensure the order grain is respected when mixing one-to-many item, payment and review tables. A custom date dimension enables calendar-based measures. The original presentation reported business findings; numeric KPIs are deliberately omitted here because the underlying workbook and calculation grain could not be independently reproduced.

## Tableau migration
Orders → Order Items → Products was represented using relationships rather than accidental row unions. State abbreviations were assigned State/Province geographic roles and interpreted in Brazil. Visuals were arranged using responsive width, sorted by sales, and configured to act as filters.

## Next step for reproducibility
Add the authentic, sanitized PBIX/TWBX after reviewing permissions, workbook parameters, embedded data, and data-source credentials. Document the original dataset's terms without copying raw records. Validate key uniqueness, join cardinality, distinct order counts, and cross-filter behavior.

## Dataset attribution

Original dataset: [Brazilian E-Commerce Public Dataset by Olist](https://www.kaggle.com/olistbr/brazilian-ecommerce/home/), listed under CC BY-NC-SA 4.0. This case study links to the source; the raw dataset is not redistributed.

[Original LinkedIn project post](https://www.linkedin.com/feed/update/urn:li:share:7544092573011738624/).
