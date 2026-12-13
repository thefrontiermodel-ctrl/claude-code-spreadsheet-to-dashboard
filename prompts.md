# The prompts

These are the exact prompts used in the video, in order. Paste each one into Claude Code and wait for it to finish before the next.

## Step 1 of 4: Clean

```
I want to know which products, regions and channels make our money. sales_raw.csv is a messy export of our sales. Clean it into a new file, sales_clean.csv, and don't change the original. Make the dates one format, the region and channel names consistent, remove extra spaces, and turn the amounts into plain numbers. Remove rows that are exact duplicates, but tell me how many you found and their total before you delete them. If anything is ambiguous, like the date format, tell me how you decided. List every change with counts at the end.
```

What you should see: 22 exact duplicates worth $14,380.25, and 485 orders left. Dates like 05/01/2026 are read as day first (5 January).

## Step 2 of 4: Verify

```
Check the cleaned file against the raw one. Does the difference in total sales equal exactly what the duplicates added? Show me both totals, and spot-check 3 random orders against the raw file.
```

What you should see: raw total $275,195.89, cleaned total $260,815.64. The difference, $14,380.25, is exactly the duplicates.

## Step 3 of 4: Dashboard

Put a screenshot of a dashboard you like in a folder called `reference` first (one is included).

```
Using sales_clean.csv, design a sales dashboard. Look at the screenshots in the reference folder for the style I like. First make three different layout options as separate HTML files, and don't build the final dashboard yet. Each should show total revenue, orders and average order at the top, then sales by month, product, region and channel. Tell me in one line each how they differ.
```

Open the three files, pick one, then (change the number to your choice):

```
Build option 1 as the final dashboard in one HTML file I can open in a browser or send to someone, with the data inside it. Add filters for region and channel. Use the cleaned data and make sure the totals match sales_clean.csv.
```

What you should see: revenue $260,816, 485 orders, average order $537.76. With Region North and Channel Online: 49 orders, $26,310.

## Step 4 of 4: Report

```
Write a one-page report of what this data says: the headline numbers, what sells, where and how, when, and any problems in the data I should fix. Use plain numbers, no jargon. Save it as report.md.
```

What you should see: two products bring in 61% of revenue; August is the best month and October the worst; 102 orders (23% of revenue) have no sales rep.

Your results may be worded or laid out differently, since Claude Code doesn't write the same thing twice. The numbers should match.
