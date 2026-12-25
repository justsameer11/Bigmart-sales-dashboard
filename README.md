# BigMart Outlet Sales Analysis (Excel Dashboard)

An Excel dashboard that shows what products BigMart outlets sell, at what price, and in which type of outlet, to support stocking and pricing decisions.

## Dataset Overview

The data is in the `DATA SET` sheet of `ITM_Dashboard.xlsx`. Each row is one product at one outlet.

| Item | Value |
|---|---|
| Records | 8,523 |
| Columns | 12 |
| Unique products | 1,559 |
| Outlets | 10 |
| Item categories | 16 |
| Outlet establishment years | 1985 to 2009 |

## Data Dictionary

| Column | Description |
|---|---|
| `Item_Identifier` | Product code |
| `Item_Weight` | Weight of the product |
| `Item_Fat_Content` | Low Fat or Regular |
| `Item_Visibility` | Share of display area given to the product |
| `Item_Type` | Product category |
| `Item_MRP` | Maximum retail price (₹) |
| `Outlet_Identifier` | Outlet code |
| `Outlet_Establishment_Year` | Year the outlet was established |
| `Outlet_Size` | Small, Medium, High or Unknown |
| `Outlet_Location_Type` | Tier 1, Tier 2 or Tier 3 |
| `Outlet_Type` | Grocery Store or Supermarket Type1, Type2, Type3 |
| `Item_Outlet_Sales` | Sales of the product at that outlet |

## Dashboard Features

- **KPI cards:** total products (records), average item weight, Low Fat count, average MRP and average visibility
- **Slicers:** outlet location, outlet size, item type and chart metric
- **Charts:** fat content, item type, fat content by tier, outlet size and outlet location
- **Outlet type table:** compares the four outlet types

## Key Insights

- Fruits and Vegetables (1,232) and Snack Foods (1,200) have the most records. Seafood (64) has the fewest.
- Low Fat products make up about 65% of records.
- Supermarket Type1 contributes about 69% of total sales.
- Grocery Stores have the highest average visibility (10.49%) but the lowest average sales per record.
- Average MRP is similar across outlet types (₹140 to ₹142).

## Data Quality Notes

- `Item_Weight` is missing in 1,463 records.
- `Outlet_Size` is Unknown in 2,410 records.
- `Item_Visibility` is zero in 526 records.
- `Item_Fat_Content` has 112 entries written as `low fat` instead of `Low Fat`.

## Tools Used

Microsoft Excel: formulas, pivot tables, charts and slicers.
