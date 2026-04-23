# Example API Request Data

This is what's now being sent to your backend after the fixes.

## POST /api/v1/safe_calculator/generate_pdf

```json
{
  "report_data": {
    "valuation": 5000000,
    "raised": 1000000,
    "safeAmount": 500000,
    "timestamp": "2026-04-23",
    "optionPool": "10%",
    "roundName": "Series A",
    "summary": {
      "ownershipPre": "80.00%",
      "ownershipPost": "60.00%",
      "dilution": "20.00%",
      "postMoney": "$10,000,000",
      "pricePerShare": "$1.00",
      "totalShares": "10,000,000",
      "totalRaised": "$1,000,000"
    },
    "rows": [
      {
        "name": "Alice (Founder)",
        "preShares": 8000000,
        "postShares": 6000000,
        "badge": "Founder",
        "badgeStyle": "border-purple-400 text-purple-600 bg-purple-50",
        "isFounder": true,
        "isSafe": false,
        "isInvestor": false,
        "pps_val": "$0.00",
        "pps": "$0.00",
        "pricePerShare": "$0.00"
      },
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
        "pps_val": "$0.50",
        "pps": "$0.50",
        "pricePerShare": "$0.50"
      },
      {
        "name": "Lead Investor",
        "preShares": 0,
        "postShares": 2000000,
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
  },
  "to_email": "user@company.com",
  "leadData": {
    "firstName": "Alice",
    "lastName": "Smith",
    "companyName": "Acme Inc",
    "subscribe": true
  }
}
```

## POST /api/v1/safe_calculator/send_email

```json
{
  "to_email": "user@company.com",
  "report_data": {
    "valuation": 5000000,
    "raised": 1000000,
    "safeAmount": 500000,
    "timestamp": "2026-04-23",
    "optionPool": "10%",
    "roundName": "Series A",
    "summary": {
      "ownershipPre": "80.00%",
      "ownershipPost": "60.00%",
      "dilution": "20.00%",
      "postMoney": "$10,000,000",
      "pricePerShare": "$1.00",
      "totalShares": "10,000,000",
      "totalRaised": "$1,000,000"
    },
    "rows": [
      {
        "name": "Alice (Founder)",
        "preShares": 8000000,
        "postShares": 6000000,
        "badge": "Founder",
        "badgeStyle": "border-purple-400 text-purple-600 bg-purple-50",
        "isFounder": true,
        "isSafe": false,
        "isInvestor": false,
        "pps_val": "$0.00",
        "pps": "$0.00",
        "pricePerShare": "$0.00"
      },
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
        "pps_val": "$0.50",
        "pps": "$0.50",
        "pricePerShare": "$0.50"
      },
      {
        "name": "Lead Investor",
        "preShares": 0,
        "postShares": 2000000,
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
  },
  "summaryData": {
    "firstName": "Alice"
  }
}
```

## Key Fields Included in Each Row

| Field | Type | Description |
|-------|------|-------------|
| `name` | string | Row name (founder name, "SAFE Note 1", "Lead Investor", etc.) |
| `preShares` | number | Shares before the round |
| `postShares` | number | Shares after the round |
| `badge` | string | Badge type: "Founder", "SAFE", "Investor", "ESOP", or null |
| `badgeStyle` | string | Tailwind badge classes for styling |
| `isFounder` | boolean | True if founder/common stockholder |
| `isSafe` | boolean | True if SAFE note |
| `isInvestor` | boolean | True if series investor |
| `investment` | number | Investment amount (SAFEs and investors only) |
| `cap` | number | SAFE valuation cap (SAFEs only) |
| `discount` | string | SAFE discount percentage (SAFEs only) |
| `type` | string | SAFE type: "Pre-money SAFE", "Post-money SAFE", "MFN-money" |
| `pricePerShare` | string | Price per share (formatted) |

## Data Flow

1. **Calculator is populated** with founders, SAFEs, series investors, option pool
2. **User clicks "Download" or "Email"**
3. **Modal opens** requesting first name, last name, company, email
4. **prepareReportData() is called**:
   - Iterates through cap table rows
   - Formats shares, percentages, pricing
   - Adds complete badge information (was missing before)
   - Returns structured report_data object
5. **API is called** with report_data + leadData
6. **Backend generates/emails PDF** and stores lead in database

All data is now being captured and sent correctly.
