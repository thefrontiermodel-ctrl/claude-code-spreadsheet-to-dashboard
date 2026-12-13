# Sales report: January to November 2026

Source: `sales_clean.csv` (485 orders, after cleaning `sales_raw.csv` and removing 22 duplicate rows). Sample data. There are no December orders yet, so this covers 11 months.

## Headline numbers

- **Revenue: $260,816** from **485 orders**, an **average order of $538**.
- Orders ranged from $24 to $2,748; the middle order was $320.
- About **$23,700 a month** on average.

## What sells

**Two products bring in 61% of the money.** Monitors and headphones sell to fewer buyers than the small items, but each order is worth far more.

| Product | Revenue | Share | Orders | Average order |
|---|---|---|---|---|
| Monitor 27in | $92,069 | 35% | 65 | $1,416 |
| Noise-Cancelling Headphones | $68,212 | 26% | 69 | $989 |
| Webcam HD | $24,773 | 9% | 66 | $375 |
| Mechanical Keyboard | $23,621 | 9% | 45 | $525 |
| Laptop Stand | $16,871 | 6% | 65 | $260 |
| USB-C Hub | $16,381 | 6% | 66 | $248 |
| Desk Lamp | $11,069 | 4% | 57 | $194 |
| Wireless Mouse | $7,821 | 3% | 52 | $150 |

The four cheapest items (stand, hub, lamp, mouse) make up 49% of orders but only 20% of revenue.

## Where and how

- **Regions are close.** North $69,785 (27%), East $67,924 (26%), West $63,556 (24%), South $59,551 (23%). The gap between best and worst is about $10,000.
- **Online and Retail carry the business.** Online $102,065 (39%, 183 orders), Retail $98,847 (38%, 198 orders), Wholesale $59,904 (23%, 104 orders).
- **Wholesale has the biggest average order ($576)**; Retail the smallest ($499).
- Monitors lead in every region and channel except **West and Wholesale, where headphones sell most** (36% of West revenue, 33% of Wholesale).
- Two pockets stand out: **West Online averages $762 an order** and **East Wholesale $698**, against $538 overall.

## When

- **Best month: August, $29,917.** March ($27,920) and September ($26,657) are next.
- **Weakest: October, $19,083**, with the lowest average order of the year ($415). June ($19,862) was also soft.
- November recovered to $22,014.
- Wednesday is the busiest day: 19% of revenue, against 13–15% for each other day.
- Discounted orders are smaller: orders with 10% off average $430, against $574 with no discount.

## Problems in the data to fix

1. **102 orders (21%) have no sales rep**, worth $59,822, more than any single rep sold. Make the rep a required field in the system the data comes from.
2. **14 orders have no quantity**, worth $7,055. They can be filled in: every product sells at one fixed price (e.g. Monitor $229, Headphones $149), so quantity = amount ÷ price after discount.
3. **The export repeats orders.** 22 rows ($14,380) were exact copies; any total taken from the raw file is overstated by 5.5%. Find out why the export repeats rows.
4. **The same thing is typed many ways**: 4 date formats, 13 spellings of 4 regions, "online" vs "Online", trailing spaces in product names, and amounts written as "$1,341.00", "USD 364.50" and "687.00". Fix it at the source with drop-down lists and one date format, so the cleaning isn't needed every month.
5. **Slash dates like 05/01/2026 are ambiguous.** I read them as day/month because 83 of them only make sense that way. Confirm that is how your system writes them.
6. Minor: 2 USB-C Hub orders work out at $39.49 each instead of $39.50, a one-cent rounding difference.
