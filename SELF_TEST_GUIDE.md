# Self-Test Guide - Verify 1:1 Data Mapping (No Engineer Needed)

You can verify the data mapping yourself by inspecting the network request. No backend access needed.

---

## What You're Testing

**Objective:** Verify that the data sent to the API matches exactly what's displayed in the frontend calculator.

**Steps:**
1. Open the calculator
2. Add test data
3. Open browser DevTools (F12)
4. Look at the network request
5. Compare values to the calculator display
6. Fix any mismatches yourself

---

## Test Case Setup

### Step 1: Add Test Data to Calculator

Add this exact data:

| Type | Name | Shares | Category | Investment | Cap | Discount |
|------|------|--------|----------|------------|-----|----------|
| Founder | Alice | 8,000,000 | Founder | — | — | — |
| SAFE | Early Investor | — | — | $250,000 | $5,000,000 | 20% |
| Series | Lead Investor | — | — | $2,000,000 | — | — |
| Valuation | — | — | — | — | $5,000,000 | — |

### Step 2: Check the Frontend Display

After filling in the data, the calculator table should show:

```
NAME                  | BEFORE | AFTER   | % BEFORE | % AFTER | PPS
Alice (Founder)       | ?      | ?       | ?        | ?       | ?
Early Investor (SAFE) | ?      | ?       | ?        | ?       | ?
Lead Investor         | ?      | ?       | ?        | ?       | ?
Option Pool           | ?      | ?       | ?        | ?       | ?
```

**Write down these values** — we'll compare them to the API request.

---

## Step 3: Inspect the Network Request

### 3.1 Open Browser DevTools

Press **F12** on your keyboard to open Developer Tools.

Click the **Network** tab.

### 3.2 Trigger the PDF Generation

In the calculator, click **"Download Report"** or **"Email Report"**.

Fill in the form (Name, Email, Company).

Click **"Download"** or **"Send"**.

### 3.3 Find the API Request

In the Network tab, look for a request named:
- `generate_pdf` — for download
- `send_email` — for email

Click on it.

### 3.4 View the Request Payload

In the details panel, click the **"Payload"** tab (or scroll down to "Request body").

You should see JSON like:

```json
{
  "report_data": {
    "rows": [
      {
        "name": "Alice (Founder)",
        "preShares": 8000000,
        "postShares": 6000000,
        "preOwnership": "80.00%",
        "postOwnership": "60.00%",
        "pps_val": "—",
        ...
      },
      ...
    ]
  }
}
```

---

## Step 4: Compare Frontend vs API Data

### 4.1 Create a Comparison Table

Open a text editor or spreadsheet. For each row, compare:

**Frontend Table Shows → API Request Contains**

#### Row 1: Alice (Founder)
- **Name** (Frontend) `Alice` → (API) `"name": "Alice (Founder)"`
- **Pre Shares** (Frontend) `8,000,000` → (API) `"preShares": 8000000`
- **Post Shares** (Frontend) `6,000,000` → (API) `"postShares": 6000000`
- **Pre %** (Frontend) `80.00%` → (API) `"preOwnership": "80.00%"`
- **Post %** (Frontend) `60.00%` → (API) `"postOwnership": "60.00%"`
- **PPS** (Frontend) `—` → (API) `"pps_val": "—"`

#### Row 2: Early Investor (SAFE)
- **Name** (Frontend) `Early Investor` → (API) `"name": "Early Investor"`
- **Pre Shares** (Frontend) `—` → (API) `"preShares": 0`
- **Post Shares** (Frontend) `500,000` → (API) `"postShares": 500000`
- **Pre %** (Frontend) `—` → (API) `"preOwnership": "—"`
- **Post %** (Frontend) `5.00%` → (API) `"postOwnership": "5.00%"`
- **PPS** (Frontend) `$0.50` → (API) `"pps_val": "$0.50"`
- **Badge** (Frontend) `SAFE` → (API) `"badge": "SAFE"`
- **Cap** (Frontend) `$5,000,000` → (API) `"cap": 5000000`
- **Discount** (Frontend) `20%` → (API) `"discount": "20%"`

#### Row 3: Lead Investor
- **Name** (Frontend) `Lead Investor` → (API) `"name": "Lead Investor"`
- **Pre Shares** (Frontend) `—` → (API) `"preShares": 0`
- **Post Shares** (Frontend) `2,000,000` → (API) `"postShares": 2000000`
- **Pre %** (Frontend) `—` → (API) `"preOwnership": "—"`
- **Post %** (Frontend) `20.00%` → (API) `"postOwnership": "20.00%"`
- **PPS** (Frontend) `$1.00` → (API) `"pps_val": "$1.00"`
- **Badge** (Frontend) `Investor` → (API) `"badge": "Investor"`
- **Investment** (Frontend) `$2,000,000` → (API) `"investment": 2000000`

#### Row 4: Option Pool
- **Name** (Frontend) `Option Pool` → (API) `"name": "Option pool"`
- **Pre Shares** (Frontend) `1,000,000` → (API) `"preShares": 1000000`
- **Post Shares** (Frontend) `1,000,000` → (API) `"postShares": 1000000`
- **Pre %** (Frontend) `—` → (API) `"preOwnership": "—"`
- **Post %** (Frontend) `10.00%` → (API) `"postOwnership": "10.00%"`
- **PPS** (Frontend) `$1.00` → (API) `"pps_val": "$1.00"`
- **Badge** (Frontend) `ESOP` → (API) `"badge": "ESOP"`

---

## Step 5: Verify Match

Go through each field:

- ✅ **Match** — The value in the frontend calculator matches the API request
- ❌ **Mismatch** — The value differs (check formatting, dashes, decimals)
- ⚠️ **Missing** — A field is in the API but not shown in the frontend (or vice versa)

### Example Check:

**Frontend shows:** `Alice (Founder)` with PPS `—`

**API contains:**
```json
{
  "name": "Alice (Founder)",
  "pps_val": "—"
}
```

✅ **Match** — Both show "—", perfect 1:1 parity.

---

## Step 6: Document Mismatches

If you find mismatches, note:

1. **Field name** (e.g., "pps_val")
2. **What frontend shows** (e.g., "—")
3. **What API has** (e.g., "$0.00")
4. **Expected** (match frontend)

Example mismatch:
```
Field: pps_val
Frontend: —
API: $0.00
Expected: —
Status: ❌ MISMATCH
```

---

## Step 7: Self-Fix Guide

If you find mismatches, you can fix them in `script.js` by modifying the `prepareReportData()` function.

### Common Mismatches & Fixes

#### Issue 1: PPS Shows as "$0.00" but Frontend Shows "—"

**Fix:** In the rows mapping, check the conditional:
```javascript
const ppsDisplay = postSharesNum > 0 ? safeFormatPPS(r.pps) : "—";
```

Make sure it's using this logic. If not, update it.

#### Issue 2: Ownership Shows a Value but Frontend Shows "—"

**Fix:** Check the ownership calculation:
```javascript
const postOwnPct = postSharesValid && postSharesNum > 0 ? safeFormatPercent(r.ownershipPct || 0) : "—";
```

#### Issue 3: Shares Show Formatted but Should Be Unformatted in API

**Fix:** API should receive numeric values, not strings. Check:
```javascript
"postShares": postSharesNum,  // Should be a number
// NOT
"postShares": "6,000,000"  // Don't format in API
```

---

## Step 8: Validate the PDF

Once API data matches frontend:

1. Download the PDF
2. Open it
3. Look at the cap table in the PDF
4. Compare each field to the frontend calculator
5. Verify 1:1 parity in the PDF too

If PDF shows different values → Backend PDF template needs to be inspected (but you have all the data now).

---

## Checklist for Complete Testing

- [ ] Frontend table displays all rows
- [ ] API request contains all rows
- [ ] All numeric values match (preShares, postShares, investment, cap)
- [ ] All percentage values match (preOwnership, postOwnership)
- [ ] All PPS values match (including "—" where shown)
- [ ] All names match
- [ ] All badges match
- [ ] API request sends numeric values (not formatted strings)
- [ ] PDF displays the cap table correctly

---

## What If You Find Mismatches?

1. **Document the mismatch** — Write down exactly what doesn't match
2. **Look at `prepareReportData()`** in `script.js` — Find the relevant code section
3. **Identify the logic** — See if the calculation is wrong
4. **Fix the code** — Update the condition or calculation
5. **Re-test** — Download PDF again and compare

You can do all of this yourself. No backend access needed.

---

## Support Materials

- **[1TO1_DATA_MAPPING.md](1TO1_DATA_MAPPING.md)** — Full explanation of the data structure
- **[script.js](script.js)** — Contains `prepareReportData()` function you can edit
- **[API_DATA_EXAMPLE.md](API_DATA_EXAMPLE.md)** — Example of complete API request

All the code is yours. You can fix it.
