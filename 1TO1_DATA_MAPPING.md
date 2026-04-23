# 1:1 Frontend to PDF Data Mapping

## The Principle

**Whatever displays in the frontend calculator table should display identically in the PDF.**

No transformations. No "fixing" missing values. Exact match.

---

## Frontend Table Display

The calculator displays this table:

```
NAME                  | SHARES (BEFORE) | SHARES (AFTER) | % (BEFORE) | % (AFTER) | PPS
─────────────────────────────────────────────────────────────────────────────────────
Alice (Founder)       | 8,000,000       | 6,000,000      | 80.00%     | 60.00%    | —
SAFE Note 1           | —               | 500,000        | —          | 5.00%     | $0.50
Series Investor       | —               | 2,000,000      | —          | 20.00%    | $1.00
Option Pool           | 1,000,000       | 1,000,000      | —          | 10.00%    | $1.00
─────────────────────────────────────────────────────────────────────────────────────
TOTAL                 | 9,000,000       | 10,000,000     | 100.00%    | 100.00%   |
```

### Display Rules (from `renderBreakdownTable()`)

1. **Name**: `post.name || pre.name || "—"`
2. **Pre Shares**: `safeFormatNumber(pre.shares)` or "—" if pre.shares is 0
3. **Post Shares**: `safeFormatNumber(post.shares)` or "—" if post.shares is 0
4. **Pre %**: 
   - If `preSharesValid && !pre.isVirtual && pre.shares > 0`: show `safeFormatPercent(pre.ownershipPct)`
   - Otherwise: show `"—"`
5. **Post %**: 
   - If `postSharesValid && post.shares > 0`: show `safeFormatPercent(post.ownershipPct)`
   - Otherwise: show `"—"`
6. **PPS**:
   - If `post.shares > 0`: show `safeFormatPPS(post.pps_val)`
   - Otherwise: show `"—"`

---

## Data Now Sent to PDF API

The `prepareReportData()` function now captures this exact data structure:

```json
{
  "rows": [
    {
      "name": "Alice (Founder)",
      "preShares": 8000000,
      "postShares": 6000000,
      "preOwnership": "80.00%",
      "postOwnership": "60.00%",
      "badge": "Founder",
      "badgeStyle": "border-purple-400 text-purple-600 bg-purple-50",
      "isFounder": true,
      "isSafe": false,
      "isInvestor": false,
      "pps_val": "—",
      "pps": "—",
      "pricePerShare": "—"
    },
    {
      "name": "SAFE Note 1",
      "preShares": 0,
      "postShares": 500000,
      "preOwnership": "—",
      "postOwnership": "5.00%",
      "badge": "SAFE",
      "badgeStyle": "border-green-400 text-green-600 bg-green-50",
      "isFounder": false,
      "isSafe": true,
      "isInvestor": false,
      "investment": 250000,
      "cap": 5000000,
      "discount": "20%",
      "type": "Post-money SAFE",
      "pps_val": "$0.50",
      "pps": "$0.50",
      "pricePerShare": "$0.50"
    },
    {
      "name": "Series Investor",
      "preShares": 0,
      "postShares": 2000000,
      "preOwnership": "—",
      "postOwnership": "20.00%",
      "badge": "Investor",
      "badgeStyle": "border-blue-400 text-blue-600 bg-blue-50",
      "isFounder": false,
      "isSafe": false,
      "isInvestor": true,
      "investment": 2000000,
      "pps_val": "$1.00",
      "pps": "$1.00",
      "pricePerShare": "$1.00"
    },
    {
      "name": "Option pool",
      "preShares": 1000000,
      "postShares": 1000000,
      "preOwnership": "—",
      "postOwnership": "10.00%",
      "badge": "ESOP",
      "badgeStyle": "border-yellow-400 text-yellow-600 bg-yellow-50",
      "isFounder": false,
      "isSafe": false,
      "isInvestor": false,
      "pps_val": "$1.00",
      "pps": "$1.00",
      "pricePerShare": "$1.00"
    }
  ]
}
```

---

## Key Fields for 1:1 Parity

| Field | Frontend Logic | PDF Field |
|-------|---|---|
| `name` | Display text | Should display as-is |
| `preShares` | Formatted number | Should display as-is |
| `postShares` | Formatted number | Should display as-is |
| `preOwnership` | Percent or "—" | Should display as-is |
| `postOwnership` | Percent or "—" | Should display as-is |
| `pps_val` | Formatted PPS or "—" | Should display as-is |
| `badge` | "Founder", "SAFE", "Investor", "ESOP", or null | Should display with styling |
| `badgeStyle` | Tailwind classes | Should apply to badge |

---

## Conditional Logic for "—" Values

The following use conditional logic to show "—":

### PPS Shows as "—" When:
```javascript
post.shares <= 0
```

So:
- Founders with 0 post-shares → "—"
- Pre-money SAFEs with 0 post-shares → "—"
- Anything with 0 post-shares → "—"

### Pre-Ownership Shows as "—" When:
```javascript
!preSharesValid || pre.isVirtual || pre.shares <= 0
```

Typically:
- SAFEs (no pre-round shares) → "—"
- Series investors (no pre-round shares) → "—"
- New option pool (no pre-round) → "—"

### Post-Ownership Shows as "—" When:
```javascript
!postSharesValid || post.shares <= 0
```

Typically:
- Unallocated rows → "—"

---

## PDF Template Requirements

The PDF backend should render:

```
SHAREHOLDER BREAKDOWN

Name            Shares (Before)  Shares (After)  % Before  % After  Price/Share
─────────────────────────────────────────────────────────────────────────────
{name}          {preShares}      {postShares}    {preOwnershop} {postOwnership} {pps_val}
[badge: {badge}] with style {badgeStyle}
[For SAFEs: Cap: {cap}, Discount: {discount}, Type: {type}]
[For Investors: Investment: {investment}]
```

**Critical:** Every field value should be displayed exactly as received. No transformation.

---

## Example: If Frontend Shows "—", PDF Must Show "—"

**Scenario:** Alice is a founder with all her shares vesting. In post-round, she has shares, so:

```javascript
// Frontend calculation
const ppsLabel = post.shares > 0 ? safeFormatPPS(post.pps_val) : "—";
// Result: post.shares = 6,000,000 > 0, so ppsLabel might be "$0.00" or "—" depending on pps_val

// What's sent to PDF
{
  "pps_val": "—",  // Because Alice didn't buy shares (pps_val is undefined/null)
  "pps": "—",
  "pricePerShare": "—"
}

// PDF must display
Price/Share: —
```

**Not:**
```
Price/Share: $0.00  // This would be WRONG - doesn't match frontend
```

---

## Testing Checklist

After generating the PDF:

- [ ] Every row name matches the calculator
- [ ] Pre-shares match the calculator (including "—" where shown)
- [ ] Post-shares match the calculator (including "—" where shown)
- [ ] Pre-% matches the calculator (including "—")
- [ ] Post-% matches the calculator (including "—")
- [ ] PPS matches the calculator (including "—")
- [ ] Badges are displayed correctly
- [ ] Badge styling matches the color scheme

If any field doesn't match → there's a data mapping issue that needs fixing.

---

## Files Modified

- `script.js`: Updated `prepareReportData()` to capture:
  - `preOwnership` and `postOwnership` fields
  - Correct "—" logic for all fields based on share counts
  - Exact conditional logic matching `renderBreakdownTable()`
