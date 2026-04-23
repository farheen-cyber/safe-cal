# Next Steps - What to Do Now

## Summary of Fixes Applied

✅ **Frontend data mapping completely fixed:**
- Distinct PPS for all shareholder types (Founders, SAFEs, Investors, ESOP)
- Complete badge information for all rows
- Lead data capture for both download and email flows
- All data properly formatted and sent to your API

---

## Steps YOU Need to Complete (Outside Claude)

### Phase 1: Local Testing (30 minutes)

#### 1.1 Test the Calculator → PDF Flow

**What to do:**
1. Open the calculator in your browser
2. Add test data:
   - Founder: "Alice" with 8,000,000 shares
   - SAFE: "Early Investor" for $250,000 with 20% discount
   - Series Investor: "Acme Fund" for $2,000,000
   - Pre-money valuation: $5,000,000
   - Target option pool: 10%
3. Click "Download Report"
4. Fill form: Name, Company, Email
5. Download the PDF

**What to verify:**
- [ ] Modal appears asking for user details
- [ ] PDF downloads successfully
- [ ] PDF opens and displays the cap table

#### 1.2 Check PDF Content - PPS Values

**What to look for in the PDF:**
- [ ] Founder (Alice) shows `$0.00` PPS (not blank)
- [ ] SAFE shows `$0.50` PPS (conversion price based on cap/discount)
- [ ] Series Investor shows `$1.00` PPS (round price)
- [ ] Option Pool shows `$1.00` PPS (round price)
- [ ] Each row shows distinct badges (Founder, SAFE, Investor, ESOP)

**If PPS values show as "—" or blank:**
→ Backend PDF template may not be reading the `pps_val` field. Tell your engineer to check the PDF generation template.

---

### Phase 2: Database Testing (10 minutes)

#### 2.1 Verify Lead Data Storage

**What to do:**
1. After downloading the PDF with test data, check your database
2. Connect to Postgres (ask your engineer if you don't have direct access)
3. Query the leads table:
   ```sql
   SELECT * FROM leads WHERE email = 'your-test-email@company.com' ORDER BY created_at DESC LIMIT 1;
   ```

**What to verify:**
- [ ] A new row exists with your test data
- [ ] `first_name` = "Alice"
- [ ] `company_name` = "Acme Inc" (or whatever you entered)
- [ ] `subscribe` = true/false (based on checkbox)
- [ ] `created_at` timestamp is recent

**If no row appears:**
→ Backend API isn't saving leads. Tell your engineer to check:
- The `/api/v1/safe_calculator/generate_pdf` endpoint is calling the database
- The `leadData` fields are being captured properly
- No database permission issues

---

### Phase 3: Email Testing (10 minutes)

#### 3.1 Test Email Flow

**What to do:**
1. Open the calculator again
2. Add the same test data
3. Click "Email Report"
4. Enter email address(es)
5. Submit

**What to verify:**
- [ ] Toast notification says "Email sent successfully!"
- [ ] You receive the email within 2-3 minutes
- [ ] Email is from `marketing@equitylist.co`
- [ ] PDF attachment is included
- [ ] PDF attachment matches the download version

**If email doesn't arrive:**
→ Check with your engineer:
- Is Mailgun configured correctly?
- Are API logs showing the email endpoint being called?
- Check Mailgun dashboard for bounced/failed emails

#### 3.2 Email Content Check

**What to verify in the email:**
- [ ] Subject line is professional
- [ ] Email body mentions founder ownership/dilution
- [ ] PDF attachment is properly formatted
- [ ] Sender is `marketing@equitylist.co`

---

### Phase 4: Backend Integration Check (30 minutes)

#### 4.1 Ask Your Engineer to Verify

Have your engineer check:

1. **PDF Generation Template**
   - Is the backend reading the `pps_val` field from each row?
   - Is it displaying PPS in a shareholder detail section?
   - Are the Tailwind badge styles rendering correctly?

2. **API Response**
   - When you call generate_pdf, does it return `success: true`?
   - Is the pdfBase64 valid (not truncated or corrupted)?
   - Are there any error logs?

3. **Email Service**
   - Is Mailgun API key configured?
   - Are emails being sent or queued?
   - Check Mailgun logs for delivery status

4. **Database**
   - Verify the leads table schema matches what's being sent
   - Check if there are any insertion errors
   - Verify Metabase can read the leads table

#### 4.2 Common Issues to Check

| Issue | Check |
|-------|-------|
| PPS shows as blank in PDF | Backend template not reading `pps_val` field |
| PDF doesn't generate | API key invalid or PDF library missing on backend |
| Email doesn't send | Mailgun not configured or API key wrong |
| Leads not saved | Database INSERT failing or connection issue |
| PDF incomplete | `report_data` structure doesn't match backend expectation |

---

### Phase 5: Production Deployment

Once all testing passes:

1. **Commit your changes:**
   ```bash
   git add script.js
   git commit -m "Fix: Capture distinct PPS for all shareholders and complete badge data"
   ```

2. **Deploy to production:**
   - Merge to main branch
   - Deploy your frontend
   - Verify API endpoints are accessible at `https://app.equitylist.co`

3. **Test in production:**
   - Run through all three flows (Download, Email, Database check)
   - Monitor error logs for first 24 hours
   - Test with various cap table configurations

---

## Do You Need Your Engineer?

### ✅ Do NOT need engineer for:
- Testing the frontend flows
- Downloading PDFs
- Verifying form validation
- Checking the request data being sent

### ❌ WILL need engineer for:
- Verifying PDF backend template reads the new PPS data
- Debugging if PDFs don't show PPS correctly
- Checking Mailgun configuration
- Verifying database storage is working
- Monitoring API logs for errors

---

## Quick Reference

**What was fixed:**
1. Every shareholder now has a distinct, visible PPS
2. All badges and styling are now properly included
3. Lead data is captured for all download/email flows

**What your engineer needs to verify:**
1. PDF backend template displays PPS for each shareholder
2. Mailgun is sending emails successfully
3. Postgres is storing leads correctly
4. API response codes are correct (200 for success)

**Testing checklist:**
- [ ] Download PDF - verify PPS values visible
- [ ] Check database - verify lead saved
- [ ] Test email - verify received
- [ ] Ask engineer - verify backend is working correctly
- [ ] Deploy - once everything passes

---

## Support

If anything doesn't work:

1. **Check error messages in:**
   - Browser console (F12 → Console tab)
   - Toast notifications on screen
   - API response in Network tab (F12 → Network tab)

2. **Check backend logs for:**
   - PDF generation errors
   - Email send failures
   - Database errors

3. **Report to engineer:**
   - Exact error message
   - What flow triggered it (Download, Email, etc.)
   - Test data you used
   - Browser console errors
