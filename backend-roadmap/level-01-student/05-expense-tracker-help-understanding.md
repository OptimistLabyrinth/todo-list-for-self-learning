# Project 5: Personal Expense Tracker - Deep Understanding

## What Is This Project?

Build a **command-line expense tracker** that allows users to record, categorize, and analyze their spending. Think of it as a simplified version of Mint, YNAB, or a personal finance spreadsheet.

**Prerequisites**: Complete Project 1 (CLI Task Manager) first. This project uses similar patterns but adds:
- Date handling and filtering
- Numerical calculations and aggregations
- Multiple file format support (JSON + CSV)
- Budget threshold logic

---

## Why This Project?

| Skill | Why It Matters |
|-------|----------------|
| Date Manipulation | Filtering, grouping, time-based logic |
| Data Aggregation | SUM, AVG, GROUP BY - foundation of analytics |
| CSV Parsing | Universal data exchange format |
| Business Logic | Budgets, thresholds, warnings |
| Multiple Formats | Real apps handle various file types |
| Data Validation | Amounts, dates, categories - all need validation |

---

## How Expense Trackers Work

```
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

## Core Commands

### CRUD Operations

| Command | Description | Example |
|---------|-------------|---------|
| `add` | Add new expense | `expense add --amount 20 --category Food --description "Lunch"` |
| `add --date` | Add with specific date | `expense add --amount 50 --category Transport --date 2025-01-15` |
| `list` | List all expenses | `expense list` |
| `update` | Modify expense | `expense update --id 1 --amount 25` |
| `delete` | Remove expense | `expense delete --id 1` |

### Filtering

| Command | Description | Example |
|---------|-------------|---------|
| `list --month` | Filter by month | `expense list --month 1` |
| `list --year` | Filter by year | `expense list --year 2025` |
| `list --month --year` | Specific month/year | `expense list --month 8 --year 2024` |
| `list --category` | Filter by category | `expense list --category Food` |
| `list --from --to` | Date range | `expense list --from 2025-01-01 --to 2025-01-31` |

### Summaries & Reports

| Command | Description | Example |
|---------|-------------|---------|
| `summary` | Total all expenses | `expense summary` |
| `summary --month` | Monthly summary | `expense summary --month 1` |
| `summary --year` | Yearly summary | `expense summary --year 2025` |
| `summary --category` | Category breakdown | `expense summary --category Food` |

### Budget & Import/Export

| Command | Description | Example |
|---------|-------------|---------|
| `budget` | Set monthly budget | `expense budget --amount 500` |
| `budget --category` | Set category budget | `expense budget --category Food --amount 200` |
| `export` | Export to CSV | `expense export --file expenses.csv` |
| `import` | Import from CSV | `expense import --file expenses.csv` |

---

## Expense Categories

| Category | Description | Examples |
|----------|-------------|----------|
| `Food` | Groceries, dining | Lunch, groceries, coffee |
| `Transport` | Getting around | Gas, bus, Uber |
| `Housing` | Home-related | Rent, utilities, repairs |
| `Entertainment` | Fun activities | Movies, games, streaming |
| `Healthcare` | Medical expenses | Doctor, pharmacy, gym |
| `Shopping` | Retail purchases | Clothes, electronics |
| `Utilities` | Regular bills | Internet, phone, electric |
| `Other` | Miscellaneous | Default category |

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
    }
  ],
  "nextId": 2,
  "budget": {
    "monthly": 500.00,
    "categories": {
      "Food": 200.00,
      "Entertainment": 100.00
    }
  }
}
```

### CSV Format

```csv
id,date,category,amount,description
1,2025-01-15,Food,20.50,Lunch at cafe
2,2025-01-16,Transport,50.00,Gas
```

---

## Date Handling - Key Concept

### Date Format

Use ISO 8601: `YYYY-MM-DD`

| Context | Format | Example |
|---------|--------|---------|
| Storage | `YYYY-MM-DD` | `2025-01-15` |
| Display | Human-readable | `Jan 15, 2025` |
| Input | Flexible | `2025-01-15` or `today` |

### Date Operations

| Operation | Purpose | Example |
|-----------|---------|---------|
| Parse | String → Date object | `"2025-01-15"` → Date |
| Format | Date → String | Date → `"Jan 15"` |
| Extract | Get components | Date → month=1, year=2025 |
| Compare | Filter ranges | `date >= startDate` |
| Default | Current date | `today()` |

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

**Important**: `--from/--to` cannot combine with `--month/--year`:
```bash
$ expense list --from 2025-01-01 --month 1
Error: Cannot combine --from/--to with --month/--year. Use one filter type.
```

---

## Data Aggregation - Core Analytics

### Basic Aggregations

| Operation | Purpose | Example |
|-----------|---------|---------|
| **SUM** | Total amount | `$86.49` |
| **COUNT** | Number of records | `3 expenses` |
| **AVG** | Average expense | `$28.83` |
| **MIN/MAX** | Range | Smallest/largest expense |

### Group By Operations

**Group by Category**:
```
Food:          $320.50 (25.7%)
Transport:     $280.00 (22.5%)
Housing:       $450.00 (36.1%)
Entertainment: $95.17  (7.6%)
```

**Group by Month**:
```
January:   $86.49
February:  $125.30
March:     $198.45
```

### Percentage Calculation

```
function calculatePercentage(amount, total):
    return (amount / total) * 100

# Example:
Food spent: $320.50
Total spent: $1,245.67
Percentage: (320.50 / 1245.67) * 100 = 25.7%
```

---

## Budget Tracking Logic

### Budget Warning Thresholds

| Percentage | Status | Display |
|------------|--------|---------|
| 0-50% | Safe | Normal |
| 51-80% | Caution | Warning |
| 81-100% | Warning | Alert |
| >100% | Over Budget | Critical |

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

## CSV Handling - Deep Dive

### CSV Format Rules

| Rule | Example |
|------|---------|
| Comma-separated | `field1,field2,field3` |
| First row is header | `id,date,category,amount,description` |
| Quoted fields for commas | `"Lunch, coffee, snacks"` |
| Escaped quotes | `"He said ""hello"""` |
| Line endings | `\n` or `\r\n` |

### CSV Parsing Challenges

| Challenge | Problem | Solution |
|-----------|---------|----------|
| Commas in data | `"Lunch, coffee"` | Quote the field |
| Quotes in data | `He said "hello"` | Escape with `""` |
| Empty fields | Missing values | Allow empty strings |
| Line endings | Windows vs Unix | Handle both `\n` and `\r\n` |
| Encoding | Special characters | Use UTF-8 |

### CSV Parser (Pseudocode)

```
function parseCSVLine(line):
    fields = []
    currentField = ""
    inQuotes = false

    for char in line:
        if char == '"':
            if inQuotes and nextChar == '"':
                currentField += '"'    # Escaped quote
                skipNextChar()
            else:
                inQuotes = !inQuotes   # Toggle quote mode
        else if char == ',' and not inQuotes:
            fields.append(currentField)
            currentField = ""
        else:
            currentField += char

    fields.append(currentField)        # Last field
    return fields
```

### Example CSV Edge Cases

```csv
id,date,category,amount,description
1,2025-01-15,Food,20.50,Simple lunch
2,2025-01-16,Food,35.00,"Lunch, coffee, and snacks"
3,2025-01-17,Entertainment,15.99,"Movie ""Inception"""
```

Line 2: Commas in description → quoted
Line 3: Quotes in description → escaped with `""`

---

## Floating Point Precision - Important!

### The Problem

```
0.1 + 0.2 = 0.30000000000000004  ← NOT 0.3!
```

This causes errors in financial calculations:
```
$20.10 + $30.20 = $50.30000000000000004
```

### Solutions

| Solution | How | Example |
|----------|-----|---------|
| **Store as cents (integers)** | Multiply by 100 | `$20.50` → `2050` |
| **Round for display** | Round to 2 decimals | `50.30000...` → `50.30` |
| **Use Decimal library** | Language-specific | Python's `decimal` module |

### Recommended Approach

```
# Storage: Use integers (cents)
{
  "amount": 2050    // $20.50 stored as 2050 cents
}

# Display: Convert back
function formatCurrency(cents):
    dollars = cents / 100
    return "$" + dollars.toFixed(2)

# Input: Convert to cents
function parseCurrency(input):
    return Math.round(parseFloat(input) * 100)
```

---

## Implementation Phases

### Phase 1: Basic CRUD

| Step | Task | Concepts |
|------|------|----------|
| 1.1 | Parse command-line arguments | argv parsing |
| 1.2 | Implement `add` | Object creation, file write |
| 1.3 | Implement `list` | File read, formatting |
| 1.4 | Implement `update` | Find by ID, modify |
| 1.5 | Implement `delete` | Filter, remove |
| 1.6 | Auto-generate IDs | Counter management |

### Phase 2: Data Validation

| Step | Task | Concepts |
|------|------|----------|
| 2.1 | Validate amount | Positive number check |
| 2.2 | Validate category | Enum-like validation |
| 2.3 | Validate date format | Date parsing |
| 2.4 | Handle missing fields | Default values |
| 2.5 | Display error messages | User feedback |

### Phase 3: Filtering & Summaries

| Step | Task | Concepts |
|------|------|----------|
| 3.1 | Filter by month | Date extraction |
| 3.2 | Filter by year | Year comparison |
| 3.3 | Filter by category | String matching |
| 3.4 | Filter by date range | Date comparison |
| 3.5 | Calculate totals | SUM aggregation |
| 3.6 | Calculate monthly totals | GROUP BY month |
| 3.7 | Calculate category totals | GROUP BY category |

### Phase 4: Budget Tracking

| Step | Task | Concepts |
|------|------|----------|
| 4.1 | Set monthly budget | Store value |
| 4.2 | Set category budgets | Per-category limits |
| 4.3 | Calculate remaining | Subtraction |
| 4.4 | Display warnings | Threshold logic |

### Phase 5: CSV Import/Export

| Step | Task | Concepts |
|------|------|----------|
| 5.1 | Export to CSV | CSV generation |
| 5.2 | Handle escaping | Commas, quotes |
| 5.3 | Import from CSV | CSV parsing |
| 5.4 | Handle duplicates | ID conflict resolution |
| 5.5 | Validate imported data | Data integrity |

---

## Common Mistakes to Avoid

| Mistake | Solution |
|---------|----------|
| Floating point errors | Use integers for cents |
| Timezone issues | Store dates as `YYYY-MM-DD` strings |
| Case-sensitive categories | Normalize to lowercase for comparison |
| Not validating on import | Always validate CSV data |
| Overwriting on import | Check for duplicate IDs |
| Hardcoding year | Use current year as default |
| Not quoting CSV fields | Check for commas/quotes/newlines |

---

## Q&A Session

### Question 1: Why store amounts as integers (cents)?

**Answer**: To prevent floating point errors.

```
Floating point problem:
  0.1 + 0.2 = 0.30000000000000004

With cents (integers):
  10 + 20 = 30  ← Always exact!

Display: 30 / 100 = $0.30
```

---

### Question 2: Difference between `--month 1` and `--from/--to`?

**Answer**: `--month 1` means **January** (month number 1), not "past one month".

| Filter | Meaning | Example |
|--------|---------|---------|
| `--month 1` | January of current year | Jan 1-31, 2025 |
| `--month 8 --year 2024` | August of specific year | Aug 1-31, 2024 |
| `--from 2025-01-01 --to 2025-01-31` | Exact date range | Jan 1-31, 2025 |

**Key differences**:

| Aspect | `--month` | `--from/--to` |
|--------|-----------|---------------|
| Precision | Whole month only | Any date range |
| Cross-month | No | Yes |
| Partial month | No | Yes |

---

### Question 3: Why handle commas in CSV fields?

**Answer**: Without quoting, commas break parsing.

```csv
id,date,category,amount,description
1,2025-01-15,Food,20.50,Lunch, coffee, and snacks
```

Parser sees 7 fields instead of 5. Solution: quote the field.

```csv
1,2025-01-15,Food,20.50,"Lunch, coffee, and snacks"
```

---

### Question 4: Why skip duplicate IDs on import?

**Answer**: Multiple strategies exist:

| Strategy | Behavior | Use Case |
|----------|----------|----------|
| **Skip** | Keep existing, ignore imported | Preserve original data |
| **Overwrite** | Replace existing with imported | Trust imported data more |
| **Merge** | Update only non-empty fields | Combine both sources |
| **Rename** | Assign new ID to imported | Keep both records |
| **Error** | Reject entire import | Strict data integrity |

**Skip** is often preferred because it's safe and idempotent.

---

### Question 5: Default year for `--month 1`?

**Answer**: Current year (2025).

```
function filterByMonth(expenses, month, year):
    if year is not provided:
        year = currentYear()    # 2025 (today's year)

    return filter(...)
```

Most intuitive for the common use case.

---

## Error Handling Summary

| Scenario | Message |
|----------|---------|
| Negative amount | "Amount must be a positive number" |
| Non-numeric amount | "Invalid amount format" |
| Invalid category | "Invalid category. Valid: [list]" |
| Invalid date | "Invalid date format. Use YYYY-MM-DD" |
| ID not found | "Expense with ID X not found" |
| Invalid month | "Invalid month. Use 1-12" |
| Conflicting filters | "Cannot combine --from/--to with --month/--year" |
| File not found | "File not found: filename" |
| Invalid CSV | "Invalid CSV format at line X" |
