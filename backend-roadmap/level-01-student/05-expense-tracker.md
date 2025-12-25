# Project 5: Personal Expense Tracker

## Overview

Build a command-line expense tracker that allows users to record, categorize, and analyze their spending. This project solidifies your file I/O skills while introducing data aggregation, date manipulation, and reporting concepts.

**Prerequisites**: Complete Project 1 (CLI Task Manager) first. This project uses similar patterns but adds:
- Date handling and filtering
- Numerical calculations and aggregations
- Multiple file format support (JSON + CSV)
- Budget threshold logic

---

## Learning Objectives

| Concept | What You'll Learn |
|---------|-------------------|
| **File Parsing** | Reading and writing CSV files |
| **Data Validation** | Validating amounts, dates, categories |
| **Date Manipulation** | Parsing dates, filtering by month/year |
| **Aggregation** | Summing, grouping, calculating averages |
| **Reporting** | Generating summaries and statistics |
| **Business Logic** | Budget thresholds and warnings |
| **Multiple Formats** | JSON storage + CSV import/export |
| **Data Modeling** | Designing expense records |

---

## How Expense Trackers Work

```
┌─────────────────────────────────────────────────────────────────────┐
│                     EXPENSE TRACKING FLOW                           │
└─────────────────────────────────────────────────────────────────────┘

                    ┌──────────────────────┐
                    │    User Input        │
                    │  (CLI Commands)      │
                    └──────────┬───────────┘
                               │
              ┌────────────────┼────────────────┐
              │                │                │
              ▼                ▼                ▼
      ┌───────────┐    ┌───────────┐    ┌───────────┐
      │    Add    │    │   View    │    │  Report   │
      │  Expense  │    │  Expenses │    │  Summary  │
      └─────┬─────┘    └─────┬─────┘    └─────┬─────┘
            │                │                │
            ▼                ▼                ▼
      ┌─────────────────────────────────────────────┐
      │              Data Layer                     │
      │  ┌───────────────┐    ┌─────────────────┐   │
      │  │ expenses.json │    │ Import/Export   │   │
      │  │ (storage)     │◄──►│ expenses.csv    │   │
      │  └───────────────┘    └─────────────────┘   │
      └─────────────────────────────────────────────┘
                               │
                               ▼
                    ┌──────────────────────┐
                    │    Output            │
                    │  (Tables, Summaries) │
                    └──────────────────────┘
```

---

## Requirements

### Functional Requirements

#### Core Commands

| Command | Description | Example |
|---------|-------------|---------|
| `add` | Add a new expense | `expense add --amount 20 --category Food --description "Lunch" --date 2025-01-15` |
| `list` | List all expenses | `expense list` |
| `list --month` | List expenses for a month | `expense list --month 8` |
| `list --year` | List expenses for a year | `expense list --year 2025` |
| `list --month --year` | List expenses for specific month/year | `expense list --month 8 --year 2024` |
| `list --category` | List expenses by category | `expense list --category Food` |
| `list --from --to` | List expenses in date range | `expense list --from 2025-01-01 --to 2025-01-31` |
| `update` | Update an expense | `expense update --id 1 [--amount X] [--category Y] [--description Z] [--date D]` |
| `delete` | Delete an expense | `expense delete --id 1` |
| `summary` | Show total expenses | `expense summary` |
| `summary --month` | Monthly summary | `expense summary --month 8` |
| `summary --year` | Yearly summary | `expense summary --year 2025` |
| `summary --category` | Category summary | `expense summary --category Food` |
| `budget` | Set monthly budget | `expense budget --amount 500` |
| `budget --category` | Set category budget | `expense budget --category Food --amount 200` |
| `export` | Export to CSV | `expense export --file expenses.csv` |
| `import` | Import from CSV | `expense import --file expenses.csv` |

#### Command Notes

| Command | Note |
|---------|------|
| `add --date` | Optional. Defaults to today if omitted |
| `list --from --to` | Cannot combine with `--month`/`--year`. Partial range allowed (`--from` only or `--to` only) |
| `update --id` | If no fields provided, displays current expense details |
| `summary --category` | Shows detailed history and statistics for a single category |

#### Expense Categories

| Category | Description | Examples |
|----------|-------------|----------|
| `Food` | Groceries, dining out | Lunch, groceries, coffee |
| `Transport` | Getting around | Gas, bus fare, Uber |
| `Housing` | Home-related | Rent, utilities, repairs |
| `Entertainment` | Fun activities | Movies, games, streaming |
| `Healthcare` | Medical expenses | Doctor, pharmacy, gym |
| `Shopping` | Retail purchases | Clothes, electronics |
| `Utilities` | Regular bills | Internet, phone, electric |
| `Other` | Miscellaneous | Default category |

### Non-Functional Requirements

| Requirement | Details |
|-------------|---------|
| **JSON storage** | Primary data store in JSON format |
| **CSV support** | Import and export functionality |
| **No external libraries** | Use built-in modules only |
| **Data validation** | Validate amounts, dates, categories |
| **Persistent storage** | Expenses survive program restarts |

---

## Data Model

### Expense Object

```json
{
  "id": 1,
  "amount": 20.50,
  "category": "Food",
  "description": "Lunch at cafe",
  "date": "2025-01-15",
  "createdAt": "2025-01-15T12:30:00Z",
  "updatedAt": "2025-01-15T12:30:00Z"
}
```

### Storage File (expenses.json)

```json
{
  "expenses": [
    {
      "id": 1,
      "amount": 20.50,
      "category": "Food",
      "description": "Lunch at cafe",
      "date": "2025-01-15",
      "createdAt": "2025-01-15T12:30:00Z",
      "updatedAt": "2025-01-15T12:30:00Z"
    },
    {
      "id": 2,
      "amount": 50.00,
      "category": "Transport",
      "description": "Gas",
      "date": "2025-01-16",
      "createdAt": "2025-01-16T08:00:00Z",
      "updatedAt": "2025-01-16T08:00:00Z"
    }
  ],
  "nextId": 3,
  "budget": {
    "monthly": 500.00,
    "categories": {
      "Food": 200.00,
      "Entertainment": 100.00
    }
  },
  "stats": {
    "totalExpenses": 2,
    "totalAmount": 70.50
  }
}
```

### CSV Format (expenses.csv)

```csv
id,date,category,amount,description
1,2025-01-15,Food,20.50,Lunch at cafe
2,2025-01-16,Transport,50.00,Gas
```

---

## Implementation Phases

### Phase 1: Basic CRUD Operations

| Step | Task | Concepts |
|------|------|----------|
| 1.1 | Parse command-line arguments | argv, argument parsing |
| 1.2 | Create expense with `add` | Object creation, file write |
| 1.3 | List all expenses with `list` | File read, formatting |
| 1.4 | Update expense with `update` | Find by ID, modify, save |
| 1.5 | Delete expense with `delete` | Filter, remove, save |
| 1.6 | Auto-generate IDs | Counter management |

### Phase 2: Data Validation

| Step | Task | Concepts |
|------|------|----------|
| 2.1 | Validate amount (positive number) | Type checking, parsing |
| 2.2 | Validate category (from list) | Enum-like validation |
| 2.3 | Validate date format | Date parsing |
| 2.4 | Handle missing fields | Default values |
| 2.5 | Display helpful error messages | User feedback |

### Phase 3: Filtering and Summaries

| Step | Task | Concepts |
|------|------|----------|
| 3.1 | Filter by month | Date extraction, comparison |
| 3.2 | Filter by year | Year extraction, comparison |
| 3.3 | Filter by category | String matching |
| 3.4 | Filter by date range | Date comparison |
| 3.5 | Calculate total expenses | Sum aggregation |
| 3.6 | Calculate monthly totals | Group by month, sum |
| 3.7 | Calculate yearly totals | Group by year, sum |
| 3.8 | Calculate category totals | Group by category, sum |

### Phase 4: Budget Tracking

| Step | Task | Concepts |
|------|------|----------|
| 4.1 | Set monthly budget | Store budget value |
| 4.2 | Set category budgets | Per-category limits |
| 4.3 | Calculate remaining budget | Subtraction, comparison |
| 4.4 | Display budget warnings | Threshold logic |
| 4.5 | Show percentage used | Division, formatting |

### Phase 5: CSV Import/Export

| Step | Task | Concepts |
|------|------|----------|
| 5.1 | Export to CSV format | CSV generation |
| 5.2 | Handle CSV escaping | Commas, quotes in data |
| 5.3 | Import from CSV | CSV parsing |
| 5.4 | Handle duplicate IDs | Conflict resolution |
| 5.5 | Validate imported data | Data integrity |

### Phase 6: Polish

| Step | Task | Concepts |
|------|------|----------|
| 6.1 | Format currency output | Number formatting |
| 6.2 | Create table output | Column alignment |
| 6.3 | Add command help | Usage documentation |
| 6.4 | Handle edge cases | Defensive programming |
| 6.5 | Write README | Documentation |

---

## Example Interactions

### Adding Expenses

```bash
$ expense add --amount 20.50 --category Food --description "Lunch at cafe"
Expense added successfully (ID: 1)

$ expense add --amount 50 --category Transport --description "Gas"
Expense added successfully (ID: 2)

$ expense add --amount 15.99 --category Entertainment --description "Netflix"
Expense added successfully (ID: 3)
```

### Listing Expenses

```bash
$ expense list
ID   Date         Category       Amount    Description
───────────────────────────────────────────────────────────
1    2025-01-15   Food           $20.50    Lunch at cafe
2    2025-01-16   Transport      $50.00    Gas
3    2025-01-16   Entertainment  $15.99    Netflix
───────────────────────────────────────────────────────────
Total: $86.49 (3 expenses)
```

### Filtering by Month

```bash
$ expense list --month 1
Expenses for January 2025:

ID   Date         Category       Amount    Description
───────────────────────────────────────────────────────────
1    2025-01-15   Food           $20.50    Lunch at cafe
2    2025-01-16   Transport      $50.00    Gas
3    2025-01-16   Entertainment  $15.99    Netflix
───────────────────────────────────────────────────────────
Total: $86.49 (3 expenses)
```

### Filtering by Category

```bash
$ expense list --category Food
Expenses in category 'Food':

ID   Date         Category   Amount    Description
───────────────────────────────────────────────────
1    2025-01-15   Food       $20.50    Lunch at cafe
───────────────────────────────────────────────────
Total: $20.50 (1 expense)
```

### Filtering by Date Range

```bash
$ expense list --from 2025-01-01 --to 2025-01-31
Expenses from 2025-01-01 to 2025-01-31:

ID   Date         Category       Amount    Description
───────────────────────────────────────────────────────────
1    2025-01-15   Food           $20.50    Lunch at cafe
2    2025-01-16   Transport      $50.00    Gas
3    2025-01-16   Entertainment  $15.99    Netflix
───────────────────────────────────────────────────────────
Total: $86.49 (3 expenses)

$ expense list --from 2025-01-16
Expenses from 2025-01-16 onwards:

ID   Date         Category       Amount    Description
───────────────────────────────────────────────────────────
2    2025-01-16   Transport      $50.00    Gas
3    2025-01-16   Entertainment  $15.99    Netflix
───────────────────────────────────────────────────────────
Total: $65.99 (2 expenses)

$ expense list --from 2025-01-01 --month 1
Error: Cannot combine --from/--to with --month/--year. Use one filter type.
```

### Summary Reports

```bash
$ expense summary
Expense Summary (All Time)
═══════════════════════════════════════
Total Expenses:    $86.49
Total Records:     3
Average Expense:   $28.83

By Category:
  Food:            $20.50 (23.7%)
  Transport:       $50.00 (57.8%)
  Entertainment:   $15.99 (18.5%)
```

### Monthly Summary

```bash
$ expense summary --month 1
Expense Summary for January 2025
═══════════════════════════════════════
Total Expenses:    $86.49
Budget:            $500.00
Remaining:         $413.51 (82.7%)

By Category:
  Food:            $20.50 / $200.00 (10.3%)
  Transport:       $50.00 (no budget set)
  Entertainment:   $15.99 / $100.00 (16.0%)
```

### Yearly Summary

```bash
$ expense summary --year 2025
Expense Summary for 2025
═══════════════════════════════════════
Total Expenses:    $1,245.67
Total Records:     42
Average Expense:   $29.66

By Month:
  January:         $86.49  (6.9%)
  February:        $125.30 (10.1%)
  March:           $198.45 (15.9%)
  ...

By Category:
  Food:            $320.50 (25.7%)
  Transport:       $280.00 (22.5%)
  Housing:         $450.00 (36.1%)
  Entertainment:   $95.17  (7.6%)
  Other:           $100.00 (8.0%)
```

### Category Summary

```bash
$ expense summary --category Food
Expense Summary for Category: Food
═══════════════════════════════════════
Total Expenses:    $320.50
Total Records:     15
Average Expense:   $21.37
Budget:            $200.00/month

Monthly Breakdown:
  January 2025:    $86.50  (43.3% of budget)
  February 2025:   $125.00 (62.5% of budget)
  March 2025:      $109.00 (54.5% of budget)

Recent Expenses:
  2025-03-15       $25.00    Groceries
  2025-03-12       $18.50    Lunch
  2025-03-08       $32.00    Dinner out
  ...
```

### Budget Management

```bash
$ expense budget --amount 500
Monthly budget set to $500.00

$ expense budget --category Food --amount 200
Budget for 'Food' set to $200.00

$ expense add --amount 250 --category Food --description "Big grocery haul"
Expense added successfully (ID: 4)
⚠️  Warning: You've exceeded your Food budget!
    Spent: $270.50 / Budget: $200.00 (135.3%)
```

### Update and Delete

```bash
$ expense update --id 1
Expense Details (ID: 1)
═══════════════════════════════════════
Amount:       $20.50
Category:     Food
Description:  Lunch at cafe
Date:         2025-01-15
Created:      2025-01-15T12:30:00Z
Updated:      2025-01-15T12:30:00Z

$ expense update --id 1 --amount 25
Expense 1 updated successfully

$ expense update --id 1 --category Transport --description "Taxi to lunch"
Expense 1 updated successfully

$ expense update --id 1 --date 2025-01-14
Expense 1 updated successfully

$ expense delete --id 2
Expense 2 deleted successfully
```

### CSV Export

```bash
$ expense export --file my-expenses.csv
Exported 3 expenses to my-expenses.csv

$ cat my-expenses.csv
id,date,category,amount,description
1,2025-01-15,Food,25.00,Lunch at cafe
3,2025-01-16,Entertainment,15.99,Netflix
4,2025-01-17,Food,250.00,Big grocery haul
```

### CSV Import

```bash
$ expense import --file imported.csv
Imported 5 expenses from imported.csv
  - 3 new expenses added
  - 2 duplicates skipped
```

### Error Handling

```bash
$ expense add --amount -50 --category Food
Error: Amount must be a positive number

$ expense add --amount abc --category Food
Error: Invalid amount format

$ expense add --amount 50 --category InvalidCategory
Error: Invalid category 'InvalidCategory'
Valid categories: Food, Transport, Housing, Entertainment, Healthcare, Shopping, Utilities, Other

$ expense delete --id 999
Error: Expense with ID 999 not found

$ expense list --month 13
Error: Invalid month. Please use 1-12.
```

---

## CSV Handling Deep Dive

### CSV Format Rules

| Rule | Example |
|------|---------|
| Comma-separated values | `field1,field2,field3` |
| First row is header | `id,date,category,amount,description` |
| Quoted fields for commas | `"Lunch, coffee, snacks"` |
| Escaped quotes | `"He said ""hello"""` |
| Line endings | `\n` or `\r\n` |

### CSV Parsing Challenges

| Challenge | Solution |
|-----------|----------|
| Commas in descriptions | Quote the field |
| Quotes in descriptions | Escape with double quotes |
| Empty fields | Allow empty strings |
| Different line endings | Handle both `\n` and `\r\n` |
| Encoding issues | Use UTF-8 |

### Simple CSV Parser (Pseudocode)

```
function parseCSV(content):
    lines = content.split("\n")
    headers = parseCSVLine(lines[0])
    records = []

    for line in lines[1:]:
        if line is not empty:
            values = parseCSVLine(line)
            record = zipToObject(headers, values)
            records.append(record)

    return records

function parseCSVLine(line):
    fields = []
    currentField = ""
    inQuotes = false

    for char in line:
        if char == '"':
            if inQuotes and nextChar == '"':
                currentField += '"'
                skipNextChar()
            else:
                inQuotes = !inQuotes
        else if char == ',' and not inQuotes:
            fields.append(currentField)
            currentField = ""
        else:
            currentField += char

    fields.append(currentField)
    return fields
```

### CSV Generation

```
function generateCSV(records, headers):
    lines = [headers.join(",")]

    for record in records:
        values = []
        for header in headers:
            value = record[header]
            if value contains "," or value contains '"':
                value = '"' + value.replace('"', '""') + '"'
            values.append(value)
        lines.append(values.join(","))

    return lines.join("\n")
```

---

## Date Handling

### Date Format

Use ISO 8601 format: `YYYY-MM-DD`

| Format | Example | Notes |
|--------|---------|-------|
| Storage | `2025-01-15` | ISO 8601, sortable |
| Display | `Jan 15, 2025` | Human-readable |
| Input | `2025-01-15` or `today` | Flexible parsing |

### Date Operations

| Operation | Purpose | Example |
|-----------|---------|---------|
| Parse date string | Convert to date object | `"2025-01-15"` → Date |
| Format date | Convert to string | Date → `"Jan 15"` |
| Get month/year | Extract components | Date → `(1, 2025)` |
| Compare dates | Filter by range | `date >= startDate` |
| Current date | Default for new expenses | `today()` |

### Month Filtering Logic

```
function filterByMonth(expenses, month, year):
    if year is not provided:
        year = currentYear()

    return expenses.filter(expense =>
        getMonth(expense.date) == month AND
        getYear(expense.date) == year
    )
```

---

## Budget Tracking Logic

### Budget Warning Thresholds

| Percentage | Status | Display |
|------------|--------|---------|
| 0-50% | Safe | Green (normal) |
| 51-80% | Caution | Yellow (⚠️) |
| 81-100% | Warning | Orange (⚠️) |
| >100% | Over Budget | Red (🚨) |

### Budget Calculation

```
function checkBudget(expenses, budget, month):
    spent = sum(filterByMonth(expenses, month).amount)
    remaining = budget - spent
    percentage = (spent / budget) * 100

    return {
        spent: spent,
        remaining: remaining,
        percentage: percentage,
        status: getStatus(percentage)
    }

function getStatus(percentage):
    if percentage > 100:
        return "OVER_BUDGET"
    else if percentage > 80:
        return "WARNING"
    else if percentage > 50:
        return "CAUTION"
    else:
        return "SAFE"
```

---

## Error Handling

| Scenario | Status | Message |
|----------|--------|---------|
| Negative amount | Error | "Amount must be a positive number" |
| Non-numeric amount | Error | "Invalid amount format" |
| Invalid category | Error | "Invalid category. Valid: [list]" |
| Invalid date | Error | "Invalid date format. Use YYYY-MM-DD" |
| ID not found | Error | "Expense with ID X not found" |
| Invalid month | Error | "Invalid month. Use 1-12" |
| Conflicting filters | Error | "Cannot combine --from/--to with --month/--year" |
| File not found (import) | Error | "File not found: filename" |
| Invalid CSV format | Error | "Invalid CSV format at line X" |
| Empty file | Warning | "No expenses found" |

---

## Testing Checklist

### Basic CRUD

- [ ] Add expense with all fields
- [ ] Add expense with minimal fields (defaults applied)
- [ ] List all expenses
- [ ] Update expense amount
- [ ] Update expense category
- [ ] Update expense description
- [ ] Update expense date
- [ ] View expense details (update with no fields)
- [ ] Delete existing expense
- [ ] Delete non-existent expense (error)

### Data Validation

- [ ] Reject negative amount
- [ ] Reject non-numeric amount
- [ ] Reject invalid category
- [ ] Reject invalid date format
- [ ] Accept valid date formats
- [ ] Use today's date as default

### Filtering

- [ ] Filter by month (current year)
- [ ] Filter by month and year
- [ ] Filter by year only
- [ ] Filter by category
- [ ] Filter by date range (--from and --to)
- [ ] Filter by partial date range (--from only)
- [ ] Filter by partial date range (--to only)
- [ ] Reject combining --from/--to with --month/--year
- [ ] Empty filter results

### Summaries

- [ ] Total all expenses
- [ ] Monthly total
- [ ] Yearly total
- [ ] Category summary (summary --category)
- [ ] Category breakdown in summaries
- [ ] Percentage calculations
- [ ] Average expense
- [ ] Monthly breakdown in yearly summary

### Budget

- [ ] Set monthly budget
- [ ] Set category budget
- [ ] Budget warning at 80%
- [ ] Over-budget alert
- [ ] Show remaining budget

### CSV Operations

- [ ] Export all expenses
- [ ] Export to specified file
- [ ] Handle commas in descriptions
- [ ] Handle quotes in descriptions
- [ ] Import from CSV
- [ ] Skip duplicate IDs on import
- [ ] Validate imported data

### Edge Cases

- [ ] Empty expense list
- [ ] Very large amounts
- [ ] Decimal precision (cents)
- [ ] Unicode in descriptions
- [ ] Very long descriptions
- [ ] Future dates
- [ ] Past dates (years ago)
- [ ] Month with no expenses

---

## Stretch Goals (Optional Enhancements)

| Enhancement | What You'll Learn |
|-------------|-------------------|
| Recurring expenses | Scheduling, templates |
| Multiple currencies | Currency conversion |
| Tags/labels | Many-to-many relationships |
| Charts (ASCII) | Data visualization |
| Backup/restore | Data management |
| Search by description | Text search |
| Date range reports | Complex filtering |
| Split expenses | Transaction handling |
| Attachments (receipts) | File references |
| Interactive mode | REPL pattern |

---

## Project Structure (Suggested)

```
expense-tracker/
├── README.md
├── expense.js (or expense.py, expense.go, etc.)
├── expenses.json (auto-generated)
└── exports/
    └── (CSV exports go here)
```

For larger implementations:

```
expense-tracker/
├── README.md
├── src/
│   ├── main.js
│   ├── commands/
│   │   ├── add.js
│   │   ├── list.js
│   │   ├── update.js
│   │   ├── delete.js
│   │   ├── summary.js
│   │   ├── budget.js
│   │   └── csv.js
│   ├── services/
│   │   ├── expense-service.js
│   │   ├── budget-service.js
│   │   └── storage.js
│   └── utils/
│       ├── validator.js
│       ├── formatter.js
│       ├── csv-parser.js
│       └── date-utils.js
├── data/
│   └── expenses.json
└── exports/
```

---

## Success Criteria

You have completed this project when:

1. All CRUD operations work correctly
2. Expenses persist in JSON file
3. Filtering by month and category works
4. Summary reports show correct totals
5. Budget warnings display appropriately
6. CSV export generates valid files
7. CSV import handles edge cases
8. All validations work properly
9. You can explain date filtering logic
10. You can explain CSV parsing challenges

---

## Common Mistakes to Avoid

| Mistake | Solution |
|---------|----------|
| Floating point errors | Use integers for cents (e.g., 2050 = $20.50) |
| Timezone issues | Store dates in UTC, display in local |
| Case-sensitive categories | Normalize to lowercase for comparison |
| Not validating on import | Always validate CSV data |
| Overwriting on import | Merge or skip duplicates |
| Losing precision | Keep full decimal places in storage |
| Hardcoding year | Use current year as default |
| Not quoting CSV fields | Always check for commas/quotes |

---

## Financial Best Practices Reference

### Common Budget Categories

Based on the 50/30/20 rule:

| Category | Type | Suggested % |
|----------|------|-------------|
| Housing | Need | 25-30% |
| Food | Need | 10-15% |
| Transport | Need | 10-15% |
| Utilities | Need | 5-10% |
| Healthcare | Need | 5-10% |
| Entertainment | Want | 5-10% |
| Shopping | Want | 5-10% |
| Savings | Savings | 20% |

### The 50/30/20 Rule

| Category | Percentage | Description |
|----------|------------|-------------|
| Needs | 50% | Essential expenses (housing, food, utilities) |
| Wants | 30% | Non-essential (entertainment, dining out) |
| Savings | 20% | Savings and debt repayment |

---

## Resources

### Project References
- [Expense Tracker - roadmap.sh](https://roadmap.sh/projects/expense-tracker)
- [Building a CSV-Based Expense Tracker in Python](https://titusgitari.com/building-a-simple-csv-based-expense-tracker-in-python-step-by-step/)
- [Expense Tracker CLI in .NET](https://medium.com/@fz3hra/net-creating-an-expense-tracker-cli-ed31209a5c03)

### CSV Handling
- [CSV Format Specification (RFC 4180)](https://datatracker.ietf.org/doc/html/rfc4180)
- [Python CSV Module](https://docs.python.org/3/library/csv.html)
- [Node.js CSV Parsing](https://nodejs.org/api/readline.html)

### Budgeting
- [50/30/20 Rule - UNFCU](https://www.unfcu.org/financial-wellness/50-30-20-rule/)
- [Budget Categories - Quicken](https://www.quicken.com/blog/budget-categories/)
- [Personal Budget Categories - Intuit](https://www.intuit.com/blog/budgeting/include-budget/)
