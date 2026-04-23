# SAFE Calculator - PDF Data Mapping Fixes

## Critical Issues Fixed

### 1. **MAIN ISSUE: Distinct Price-Per-Share (PPS) Not Captured**
**Before:** 
- Founders showed `pricePerShare: "—"` (hidden)
- Option pool showed `pricePerShare: "—"` (hidden)
- Only SAFEs and Series investors had visible PPS, all others were blank in PDF

**After:** 
- **Founders** now show `$0.00` (cost basis — they didn't buy shares)
- **SAFE Note A** shows its conversion price (e.g., `$0.50`)
- **SAFE Note B** shows its conversion price (e.g., `$0.75`)
- **Series Investor** shows the round price (e.g., `$1.00`)
- **Option Pool** shows the round price (e.g., `$1.00`)

Each shareholder's PPS is now distinct and properly displayed in the PDF.

---

## Supporting Fixes

### 2. **Missing Badge Data for Founder Rows**
**Before:** Founders had `badge: null` and no styling
**After:** Founders now have `badge: "Founder"` with `badgeStyle: "border-purple-400 text-purple-600 bg-purple-50"`

### 3. **Incomplete SAFE Badge Styling**
**Before:** SAFE rows used Tailwind bracket notation (e.g., `border-[#fecaca]`) which may not render correctly
**After:** SAFE rows use standard Tailwind classes with semantic colors:
- MFN SAFE: `border-red-400 text-red-600 bg-red-50`
- Pre-money SAFE: `border-yellow-400 text-yellow-600 bg-yellow-50`
- Post-money SAFE: `border-green-400 text-green-600 bg-green-50`

### 4. **Missing Badge for Series Investors**
**Before:** Series investors had `badge: null` and empty badgeStyle
**After:** Series investors now have `badge: "Investor"` with `badgeStyle: "border-blue-400 text-blue-600 bg-blue-50"`

### 5. **Missing Badge and PPS for Option Pool**
**Before:** Option pool had `badge: null` and `pricePerShare: "—"`
**After:** Option pool has `badge: "ESOP"` with styling and shows the round's PPS value

### 6. **Lead Data Not Captured for Direct PDF Downloads**
**Before:** `downloadPDF()` function sent data without collecting user info
**After:** Both download and email flows now use the same modal to collect:
- First Name
- Last Name  
- Company Name
- Newsletter consent checkbox

## Data Structure Now Sent to API

All report rows now include:

```javascript
{
  name: "string",
  preShares: number,
  postShares: number,
  badge: "Founder" | "SAFE" | "Investor" | "ESOP" | null,
  badgeStyle: "border-{color}-400 text-{color}-600 bg-{color}-50",
  isFounder: boolean,
  isSafe: boolean,
  isInvestor: boolean,
  investment: number (for investors/SAFEs),
  cap: number (for SAFEs),
  discount: string (for SAFEs),
  type: string (for SAFEs),
  pricePerShare: string
}
```

## API Integration Flow

### Download with Lead Capture
1. User clicks "Download Report"
2. Modal opens requesting: first name, last name, company, email
3. Form validates email and required fields
4. Sends to `POST /api/v1/safe_calculator/generate_pdf` with:
   - `report_data` (includes all cap table rows with complete data)
   - `to_email` (user's email)
   - `leadData` (firstName, lastName, companyName, subscribe)
5. API returns PDF as base64
6. Browser downloads PDF file

### Email Flow
1. User clicks "Email Report"
2. Modal opens requesting: first name, last name, company, email(s)
3. Sends to `POST /api/v1/safe_calculator/send_email` with:
   - `report_data` (complete cap table data)
   - `to_email` (primary email)
   - `summaryData` (firstName for email template)
4. API generates PDF server-side and emails it
5. User receives confirmation toast

## Configuration

- **Base URL:** `https://app.equitylist.co`
- **API Key:** Already configured in `safeFetch()` function
- **Content-Type:** `application/json`
- **Auth Header:** `X-API-KEY`

## Testing Checklist

- [ ] Add cap table rows (founders, common stockholders)
- [ ] Add SAFE notes (pre-money, post-money, MFN)
- [ ] Add Series investors
- [ ] Verify badges display correctly in the UI
- [ ] Click "Download" and verify lead form appears
- [ ] Fill form and download PDF
- [ ] Verify PDF contains all cap table data with correct formatting
- [ ] Click "Email" and verify email sends successfully
- [ ] Check that lead data is stored in database
- [ ] Verify PDF in email matches download PDF

## Files Modified

- `script.js`: Updated `prepareReportData()` function to include complete badge and styling data for all row types
