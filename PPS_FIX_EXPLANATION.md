# Price-Per-Share (PPS) Fix - Complete Explanation

## The Problem

Your PDF was not showing **distinct price-per-share values for different shareholders**. This is critical because in a cap table:
- Different shareholders have different cost bases
- Each SAFE converts at a different price
- The new round has one price
- Unallocated options get the new round price

### Before the Fix

| Shareholder | PPS Shown in PDF |
|---|---|
| Alice (Founder) | `—` (not shown) |
| SAFE Note 1 | `$0.50` |
| Series Investor | `$1.00` |
| Option Pool | `—` (not shown) |

**Problem:** Founders and option pool didn't display PPS at all, losing critical valuation information.

### After the Fix

| Shareholder | PPS Shown in PDF | Meaning |
|---|---|---|
| Alice (Founder) | `$0.00` | Cost basis: founders didn't buy shares |
| SAFE Note 1 | `$0.50` | Conversion price for this specific SAFE |
| Series Investor | `$1.00` | New round price (all Series investors same) |
| Option Pool | `$1.00` | Valued at new round price |

---

## Why This Matters

Each value represents a different cost basis:

```
Founder (Alice):
  - Owns 6M shares at $0.00 each = $0 invested
  - Valuation: 6M × $0 = $0 (they created value, not bought it)

SAFE Note 1 (Early investor):
  - Converted 500K shares at $0.50 = $250K invested
  - Valuation: 500K × $0.50 = $250K

Series Investor:
  - Bought 2M shares at $1.00 = $2M invested
  - Valuation: 2M × $1.00 = $2M

Option Pool:
  - 1M unallocated shares at $1.00 each = $1M pool value
  - Valuation: 1M × $1.00 = $1M
```

---

## How the Fix Works

### 1. Founder/Common Shareholder PPS = $0.00

```javascript
pricedTable.common.map(r => ({
  // ...
  pps_val: safeFormatPPS(0),  // Always $0 for founders
  pricePerShare: safeFormatPPS(0)
}))
```

Founders didn't purchase shares—they created the company. Cost basis is $0.

### 2. SAFE Holder PPS = Their Conversion Price

```javascript
pricedTable.safes.map(r => ({
  // ...
  pps_val: safeFormatPPS(r.pps),  // Each SAFE's conversion price
  discount: r.discount ? (r.discount * 100).toFixed(0) + "%" : "None",
  cap: safeMatch?.cap || 0
}))
```

Each SAFE has `r.pps` which is calculated from their cap/discount.

### 3. Series Investor PPS = Round Price

```javascript
pricedTable.series.map(r => ({
  // ...
  pps_val: safeFormatPPS(r.pps),  // The new round's price
  investment: r.investment
}))
```

All Series investors in the same round have the same PPS.

### 4. Option Pool PPS = Round Price

```javascript
const roundPPS = pricedConversion.pps;  // Capture round price
// ...
rows.push({
  name: "Option pool",
  // ...
  pps_val: safeFormatPPS(roundPPS),  // Use the new round price
})
```

Unallocated options are valued at the new round price.

---

## Data Now Sent to Your API

Every shareholder row now includes:

```json
{
  "name": "SAFE Note 1",
  "preShares": 0,
  "postShares": 500000,
  "badge": "SAFE",
  "badgeStyle": "border-green-400 text-green-600 bg-green-50",
  "isFounder": false,
  "isSafe": true,
  "isInvestor": false,
  "investment": 250000,
  "cap": 5000000,
  "discount": "20%",
  "type": "Post-money SAFE",
  "pps_val": "$0.50",      // ← Distinct PPS
  "pps": "$0.50",          // ← Distinct PPS
  "pricePerShare": "$0.50" // ← Distinct PPS
}
```

---

## What Your PDF Backend Should Now Display

The PDF template should now be able to show a table like:

```
CAP TABLE POST-ROUND

Name                  | Pre Shares | Post Shares | Ownership % | PPS
Alice (Founder)       | 8,000,000  | 6,000,000   | 60.00%      | $0.00
SAFE Note 1          | 0          | 500,000     | 5.00%       | $0.50
Lead Investor        | 0          | 2,000,000   | 20.00%      | $1.00
Option Pool          | 1,000,000  | 1,000,000   | 10.00%      | $1.00
────────────────────────────────────────────────────────────────────
TOTAL                | 9,000,000  | 10,000,000  | 100.00%     |
```

Each shareholder's **distinct PPS is now visible and properly formatted**.

---

## What to Check in the PDF

After generating the PDF with this fix, verify:

1. ✅ **Founders show `$0.00`** — not blank or "—"
2. ✅ **Each SAFE shows its conversion price** — e.g., SAFE A = $0.50, SAFE B = $0.75
3. ✅ **Series investors show round price** — e.g., $1.00
4. ✅ **Option pool shows round price** — e.g., $1.00
5. ✅ **PPS values are distinct and visible** — no hidden dashes

---

## Testing

**Test Scenario:**

1. Add founder: "Alice" with 8M shares
2. Add SAFE: "Early SAFE" for $250K with 20% discount
3. Add Series investor: "Lead Investor" for $2M
4. Set pre-money valuation: $5M
5. Download PDF

**Expected PDF Result:**
- Alice: $0.00 PPS
- Early SAFE: $0.50 PPS (conversion price from cap/discount)
- Lead Investor: $1.00 PPS (new round price)
- Option Pool: $1.00 PPS (new round price)

All distinct values should be visible in the PDF.

---

## Files Modified

- `script.js`: Updated `prepareReportData()` function to:
  - Set founder PPS to `$0.00`
  - Capture and use the round PPS for option pool
  - Ensure each shareholder type has its distinct PPS value

All PPS values are now properly formatted as `safeFormatPPS()` which displays currency with proper decimals.
