# Messy spreadsheet to dashboard with Claude Code

The free files from the video. Follow along with the same messy file and the same prompts, and check your numbers against mine.

## What's here

| File | What it is |
| --- | --- |
| `sales_raw.csv` | The messy sales export: 507 rows, four date formats, inconsistent region names, amounts stored as text, 22 duplicate orders. **All the data is made up.** |
| `prompts.md` | Every prompt from the video, in order, with the numbers you should see |
| `reference/reference-dashboard.png` | The style reference for the dashboard step (an original design with made-up figures) |
| `example-results/` | What Claude Code made in the video: `sales_clean.csv`, `dashboard.html` (open it in any browser) and `report.md` |

## How to use it

1. You need Claude Code, which comes with a paid Claude plan (Pro or above).
2. Download this folder (green **Code** button, then **Download ZIP**) and unzip it.
3. Delete or move the `example-results` folder, so Claude Code starts from the messy file only.
4. Open a terminal in the folder and type `claude`.
5. Paste the prompts from `prompts.md` one at a time.

## If `claude` isn't found

If your terminal says `command not found: claude` (or "'claude' is not recognized" on Windows), Claude Code isn't installed yet. Install it with Anthropic's setup guide, https://code.claude.com/docs/en/setup, then close the terminal, open a new one in this folder and type `claude` again.

## Using your own data

Swap `sales_raw.csv` for your own export and change the column names in the first prompt; the rest can stay the same. When next month's export arrives, Claude Code will have saved its cleaning steps as a script (`clean_sales.py` in the video), so you can ask it to run that again and rebuild the dashboard. Before you use real customer or company data, check your company's rules on AI tools. Always do the verify step: check the totals before you trust the result.
