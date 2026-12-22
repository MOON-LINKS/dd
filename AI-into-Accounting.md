# PROJECT_SPEC.md
Single source of truth for the forecasting platform for Lebanese accounting firms.
Version 1.0, 22 December 2026

---

## 0. Instructions for the AI or developer building this

1. Read the whole document before writing code.
2. Words used here: **MUST** = required, **SHOULD** = do it unless there is a strong reason not to, **LATER** = do not build in the MVP.
3. Where a detail is missing, choose the simplest secure option, record it in `DECISIONS.md`, and continue. Ask the owner only when the choice affects money, legal wording, data privacy or is hard to undo.
4. Section 25 lists open decisions. Each has a default. Use the default until the owner changes it.
5. Never invent tax rates, laws, exchange rates or account codes. Use Section 12, keep them editable, and mark unconfirmed values.
6. Never use real client files in development or tests. Use synthetic or anonymized files.
7. Build in the order in Section 22. The Excel reader comes first because every result depends on it.
8. Do not describe formula-based results as "AI" anywhere in the product.

---

## 1. Product summary

**Working name:** `[PRODUCT_NAME]`

**One sentence:** An accounting firm uploads a client's past records, confirms a few questions, and receives a clean, branded PDF forecasting that client's next 12 months.

**Buyer and user:** accounting firms in Lebanon. The firm's own clients (restaurants, importers, small businesses) receive the PDF but never log in.

**Problem:** Small firms often work from Excel, produce accounts once a year, and have no quick way to give clients a forward-looking report.

**Promise:** Client-ready forecast reports, in the same format for every client, with Lebanese rules, USD/LBP handling and the firm's own branding.

**What it is not:**
- Not accounting or bookkeeping software
- Not tax filing software
- Not an audit or assurance service
- Not a guarantee of future results
- Not a trained machine learning model in the MVP

### Vocabulary
| Term | Meaning |
|---|---|
| Owner / Admin | The person running the platform |
| Firm | An accounting firm that pays |
| Firm user | The accountant who logs in |
| Client | A business served by the firm |
| Slot | Space for one client. This is what the firm pays for |
| Import | One upload session of one or more files |
| Run | One saved forecast with its data, assumptions and results |

---

## 2. Business context

### Pricing
- **$1 per slot per month, billed yearly = $12 per slot per year.**
- Minimum 20 slots = $240 per year.
- No fixed plans are required. The admin types any slot number of 20 or more.
- Shortcuts in the admin panel: 20, 50, 80, 100, Custom.

| Slots | Yearly price |
|---|---|
| 20 | $240 |
| 50 | $600 |
| 81 | $972 |
| 100 | $1,200 |

- **Adding slots mid-year:** `extra_slots × 12 × remaining_months / 12`, with remaining months rounded up. Example: 10 slots with 6 months left = $60.
- The admin can override the final price for any firm. Store both the calculated price and the agreed price.
- Optional volume price, off by default: $0.60 per month for each slot above 50.
- Payment is collected outside the platform (cash or transfer). No card payments in the MVP.
- Optional setup service: $1-2 per client, once, only with the firm's written permission.

### Market notes
- Competitors include Fathom, Jirav, Reach Reporting and Kudwa/Wafeq.
- Fathom was reported at $450/month for 25 companies, with a lighter tier at $67/month for 100 companies. The lighter tier is cheaper per company than this product at 100 clients, so do not claim to be the cheapest.
- Jirav was reported from $50/month.
- The intended advantage is Lebanese rules, Excel-first work, USD/LBP handling, Arabic and English reports, and simplicity. This still needs to be confirmed with real firms.
- Lebanon is a small market. The accountants' association lists a little over 1,700 members, many of whom work at the same firms. Keep country rules separate from the core code so other countries can be added.

### Validation before large spending
1. Get anonymized files for 5 clients from one accountant.
2. Produce one restaurant report and one importer report.
3. Show 5 firms and ask: "Would you pay $1 per client per month, with a $20 minimum?"
4. Ask how many clients they would really add.
5. Continue when at least 2 firms pay in advance.
6. Hide the latest year of data for 10-20 clients, forecast it, and compare with reality and with "same as last year".

---

## 3. Scope

### MVP
- Admin panel: firms, slots, demo, payments, activation, activity log
- Firm login with one active session
- Client slots identified by a code
- Import of `.xlsx`, `.xls` and `.csv`
- Flexible date, number, currency and layout detection
- Totals check
- Category suggestions with accountant confirmation
- Formula-based 12-month forecast with low, likely and high scenarios
- New employee, rent change, equipment, new branch and loan assumptions
- Abnormal month marking
- Data quality score
- "Why this number?" explanations
- PDF with selectable sections, in English or Arabic
- Logo and client name added only in the browser
- Chat-style guided screen
- Undo delete for 24 hours

### LATER
- Forecast vs. actual report (first priority after MVP, important for renewals)
- Automatic email reminders
- Several users per firm
- Internal fee suggestion
- Chronos-2 forecasting option
- PDF import and scanned documents
- Direct connections to accounting programs
- Online card payment
- Anonymous industry benchmarks, with permission
- Local installation
- Full Arabic interface, French interface
- Government bodies and NGOs, which work on budgets
- A model trained on customer data, with separate written permission

### Rejected
- Federated learning: too complex, needs many firms, and is not automatically private
- One separate model per industry
- Saving employee names, ID numbers or bank details
- One-time license sale as the main model

---

## 4. Roles and permissions

| Action | Admin | Firm user |
|---|---|---|
| Create, suspend or extend a firm | Yes | No |
| Set slots, price and dates | Yes | No |
| Record a payment | Yes | No |
| See slot count and usage numbers | Yes | Own firm |
| See client financial data | No, not in the admin interface | Own firm |
| Create clients and upload files | No | Yes |
| Approve and export reports | No | Yes |
| Delete client data | Only a full-firm erase request | Own firm |

- No "log in as firm" feature in the MVP.
- The server owner may technically be able to access stored data. Never claim otherwise.
- The database MUST support several users per firm, even though the MVP allows one.

---

## 5. Accounts, login and sessions

### Creating a firm
1. Admin enters firm name, contact, slots, price and status (Demo or Awaiting payment).
2. System creates a one-time invitation link, valid for 48 hours.
3. Admin copies it and sends it by WhatsApp or email.
4. The firm user sets a password and two-step login.
5. The admin never sees or chooses the password.

### Rules
- Hash passwords with Argon2id. Minimum 12 characters. Block commonly leaked passwords.
- Two-step login with an authenticator app, plus recovery codes shown once. Required for everyone.
- A trusted device may skip the second step for 30 days. This does not apply to the admin.
- Password reset: the admin creates a new one-time link after confirming identity.
- One active session per user. **A new login ends the old session.** Show the old device: "You were signed out because this account was used elsewhere."
- Sessions are random tokens stored in Redis and sent in `HttpOnly`, `Secure`, `SameSite=Lax` cookies.
- Idle timeout: 30 minutes for admin, 8 hours for firms. Maximum session: 12 hours for admin, 7 days for firms.
- Limit login attempts by account and by IP address. Use increasing delays instead of permanent lockouts.

### Admin access
- The admin panel uses a separate address reachable **only through a private VPN** (WireGuard or similar).
- Do not rely on the owner's home IP address, because it may change.
- Two-step login is still required inside the VPN.
- Document an emergency path through the hosting provider's console.

---

## 6. Subscription states

| State | Meaning | Allowed |
|---|---|---|
| `invited` | Link sent, not accepted | Set password only |
| `demo` | 1 client, 7 days from first login | Full flow, PDF has a DEMO watermark |
| `awaiting_payment` | Demo ended or not paid | Log in and see payment instructions |
| `active` | Paid and in date | Full use within slot limit |
| `expired` | End date passed, first 30 days | View and download existing reports |
| `locked` | More than 30 days after expiry | Log in, export or delete data only |
| `suspended` | Blocked by admin with a reason | No access |

- Use the Asia/Beirut time zone for dates and store timestamps in UTC.
- A daily job updates states, and every request also checks the current state.
- Demo work is kept when the firm pays.

### Clicking "Paid"
The admin MUST enter amount, currency, date, method, receipt number, slots, start date and end date. The system then:
1. Saves a payment record that cannot be silently edited.
2. Activates the firm.
3. Updates its slots.
4. Writes to the activity log.

Mistakes are fixed with a reversal record and a reason. On renewal, the new year starts at the current end date if the subscription has not expired; otherwise it starts on the payment date.

### Renewal reminders
Show firms expiring in 30 and 7 days on the admin dashboard. Show the firm a banner at the same times.

---

## 7. Slots

- One slot holds one client.
- States: `empty`, `draft`, `locked`, `archived`.
- A client is created with a **code**, such as `C-014`. Warn: "Do not enter a real name. You can add it to the PDF on your computer."
- A slot becomes `locked` after the first approved, non-demo PDF export.
- Before locking, the client can be deleted and the slot reused.
- After locking, the firm has **3 free swaps per subscription year**. The admin can grant more.
- A swap archives the old client as read-only until the subscription ends. It does not delete it.
- Deleting a locked client's data does not free the slot unless a swap is used.
- At renewal, locked clients stay in place. If the firm buys fewer slots, it chooses which clients to keep. Archive the rest for 30 days, then erase them.
- Enforce the slot limit in a database transaction so two simultaneous requests cannot exceed it.

---

## 8. Main user flow

1. Log in and open the client list.
2. Create a client: code, business type (Restaurant, Importer, General), legal form, main currency.
3. Drag and drop one or more files.
4. The app reads them and asks only about what is unclear.
5. Show the totals check.
6. The accountant confirms categories.
7. The accountant marks abnormal months, such as war, closure or a one-time contract.
8. The accountant answers planned-change questions.
9. The app calculates the forecast.
10. The accountant reviews charts, warnings and "Why this number?".
11. The accountant chooses PDF sections and language.
12. The accountant ticks the approval statement.
13. The server creates an unbranded PDF.
14. The browser adds the logo and client name.
15. The finished PDF downloads to the accountant's computer.
16. Later, the firm uploads only new months.

First upload target: 36 months of monthly data or dated transactions. New firms should start with their 5 most important clients.

---

## 9. Excel and CSV reader

**Main rule: suggest, but never guess silently.**

### 9.1 Limits and safety
- Accept `.xlsx`, `.xls`, `.csv`. Reject `.xlsm` and password-protected files with a clear message.
- Maximum 20 MB per file, 50 files per import, 500,000 rows per file.
- Check the real file type, not only the extension.
- Protect against oversized compressed files and malicious XML.
- Never run macros, follow external links or calculate workbook formulas. Read saved values. If saved values are missing, ask the user to open, save and upload again.
- Process files in an isolated worker with time and memory limits.
- Store under a random name.
- Support UTF-8 and Windows-1256 CSV files.

### 9.2 Layouts to recognize
1. **Transaction ledger or journal:** one row per entry
2. **Trial balance:** one sheet or file per month
3. **Monthly profit and loss:** months across columns
4. **Annual totals only:** limited fallback mode

Detect the header row even when there are titles, blank rows, merged cells or two-row headers above the data. Show a preview and allow manual column selection. Remember the layout for that firm.

### 9.3 Common column names
Recognize English, French and Arabic versions of: date, account number, account name, description, debit, credit, balance, amount, currency, exchange rate, total. Keep the word list in an editable file.

### 9.4 Date rules
Apply in this order:

1. Real Excel date cell: use its date, including support for 1900 and 1904 systems.
2. Clear text such as `2025-04-03` or `3 April 2025`: use it.
3. Text such as `03/04/2025`: check the whole column.
   - Any first number above 12 means DD/MM.
   - Any second number above 12 means MM/DD.
   - Both cases found: mark as mixed and ask.
   - Neither found: test which reading gives a sensible order and matches the period in the sheet or file name.
   - Still unclear: ask once, preselect DD/MM, and require confirmation.
4. A column mixing real dates and text dates may mean Excel already misread some of them. Show a warning.
5. Missing year: check the cell, column header, sheet title, file name, then folder name.
6. Sources disagree: ask.
7. Months without years that pass from December to January: suggest a year change and ask for confirmation.
8. Missing day: use the month only.
9. Reject impossible dates and flag dates in the future or before 2000.

Always show an example: "`03/04/2025` will be read as **3 April 2025**."

Support Arabic-Indic digits, two-digit years, and English, French and Levantine Arabic month names (for example كانون الثاني, شباط, آذار).

Allow folder upload so that the folder name can be used to find the year.

### 9.5 Number rules
- Support `1,234.56`, `1.234,56`, spaces, Arabic digits, currency symbols, trailing minus signs and `(500)` as negative.
- Decide the decimal style from the whole column.
- If `1.234` could mean 1,234 or 1.234, ask.
- Blank means missing, not zero.

### 9.6 Accounting traps
- **Year-to-date balances:** a March balance may include January and February. Detect steadily accumulating accounts, ask, then subtract the previous month.
- **Closing entries:** year-end entries may reset income and expenses to zero. Detect and exclude them after confirmation.
- **Opening balances:** do not count them as income or expense.
- **Totals and subtotals:** exclude them from sums, but use them for checking.
- **Parent and child accounts:** never count both.
- **Signs:** show revenue as positive and costs as positive amounts, whatever the source uses.
- **VAT:** use amounts excluding VAT where possible. Ask if unclear.
- **Duplicate files:** detect identical content.
- **Overlapping periods:** offer Replace, Keep existing, or Cancel. Never add them together automatically.

### 9.7 Totals check
Show: "Your file total: $84,200. We read: $84,200."

- Allowed difference: the larger of $1 or 0.01%.
- For ledgers, also check that debits equal credits.
- If the file has no total, show revenue, cost and profit totals per year and require confirmation.
- **If totals do not match, block the forecast** and show the rows or sheets most likely to be wrong.

### 9.8 Privacy during import
- Raw files may contain names. Keep them encrypted and temporary.
- Save only monthly totals per account and category.
- Do not save descriptions, employee names, ID numbers or bank details.
- For customer, supplier, employee and partner accounts, save the account code without the personal name.
- After import, replace the original file name with a neutral label, such as `File 2 - 2025`.
- Never write file contents to logs or error reports.

---

## 10. Categories

### 10.1 Category list
| Code | Category | Default behavior |
|---|---|---|
| `REV_GOODS` | Sales of goods, food and drinks | Seasonal |
| `REV_SERVICES` | Services | Seasonal |
| `REV_OTHER` | Other income | Manual or average |
| `COST_GOODS` | Food, products, materials | % of revenue |
| `COST_SHIPPING` | Shipping and freight | % of purchases or revenue |
| `COST_CUSTOMS` | Customs | % of purchases, editable |
| `STAFF_SALARY` | Salaries | Fixed plus staff changes |
| `STAFF_SOCIAL` | Employer NSSF | Calculated or historical |
| `RENT` | Rent | Fixed |
| `ELECTRICITY` | Electricity and generator | Seasonal |
| `FUEL_TRANSPORT` | Fuel and transport | Seasonal or % of revenue |
| `TELECOM` | Phone and internet | Fixed |
| `MAINTENANCE` | Repairs and maintenance | Average, one-offs separate |
| `MARKETING` | Marketing | Fixed or % of revenue |
| `PROFESSIONAL` | Accounting and legal fees | Fixed |
| `INSURANCE` | Insurance | Known payment months |
| `OFFICE_SOFTWARE` | Office costs and software | Fixed |
| `FINANCE_COST` | Bank fees and interest | Fixed or loan schedule |
| `TAX_FEES` | Municipal and other fees | Known payment months |
| `DEPRECIATION` | Depreciation | Fixed, non-cash |
| `OTHER_COST` | Other costs | Average |
| `CAPEX` | Equipment | Manual, cash only |
| `LOAN_PRINCIPAL` | Loan repayment | Schedule, cash only |
| `OWNER_DRAWINGS` | Owner withdrawals | Manual, cash only |
| `EXCLUDED` | Not used | None |

### 10.2 Suggestion order
1. The firm's earlier confirmed choice for the same account code
2. Lebanese chart of accounts rule
3. Keyword in English, French or Arabic
4. Unmapped: the accountant must choose

- Most Lebanese commercial entities follow a unified chart of accounts. Broadly, class 6 is used for expenses and class 7 for income.
- **Do not hard-code detailed account mappings from memory.** Get the official chart, have a Lebanese accountant check it, and store it as an editable file.
- Show the reason for every suggestion.
- Unmapped accounts above 1% of yearly revenue or costs block the forecast.
- No external AI service is needed in the MVP. If one is added later, send only cleaned account labels, never client names or amounts.

### 10.3 Business types
Business type changes default behavior, questions and tips. It does not change the engine.

- **Restaurant:** food cost %, staff cost %, seasonality, electricity, maintenance
- **Importer:** purchases, shipping, customs, exchange rate, stock warning
- **General:** suitable for one-person and service businesses; hide empty categories

---

## 11. Forecast engine

### 11.1 Principles
- Work in USD by month.
- Forecast each category by its behavior, then calculate totals.
- Always show Low, Likely and High.
- Use the simplest method that performs well.
- The same data and assumptions MUST always give the same result.
- Save the engine version with every run.

### 11.2 Minimum history
| Usable months | Result |
|---|---|
| 36 or more | Full forecast |
| 24-35 | Forecast with reduced seasonality |
| 12-23 | Limited forecast, no learned growth trend |
| 6-11 | Weak: recent average and wide range |
| Under 6 | Block, except for a manual-assumptions budget |

**Annual-only mode:** requires at least 3 years, produces yearly totals only, always labeled Weak, and never invents monthly history.

### 11.3 Cleaning
- Missing months stay missing. Never treat them as zero without confirmation.
- Months marked abnormal are excluded from level, trend and seasonality.
- Suggest unusual months to the accountant, but never remove them automatically.
- Keep one-time items separate.

### 11.4 Candidate methods
**A. Recent average:** average of the last 12 usable months.

**B. Same month last year:** the value 12 months earlier.

**C. Level, damped growth and seasonality:**
```text
L   = average of the last 12 usable months
g   = (sum of last 12 months / sum of previous 12 months) - 1
g   = limited to between -30% and +30%
gd  = 0.5 × g
s_m = seasonal factor for calendar month m, averaging 1 across the year

Forecast for month h = L × s_m × (1 + gd × (h + 5.5) / 12)
```
- Growth needs at least 24 usable months; otherwise `g = 0`.
- If the previous 12-month sum is zero or negative, set `g = 0`.
- Calculate raw seasonal factors as month value divided by that year's average, then average them by calendar month.
- Reduce weak seasonal evidence: `s = 1 + w × (raw_s - 1)`, where `w = min(1, full_years / 3)`.
- Normalize factors to average 1.
- With under 12 usable months, all factors are 1.

**Required tests for method C:**
- 24 months at 1,000 gives 1,000 for every future month.
- 12 months at 1,000 followed by 12 months at 1,100 gives:
  - Month 1: `1,100 × (1 + 0.05 × 6.5 / 12) = 1,129.79`
  - Month 12: `1,100 × (1 + 0.05 × 17.5 / 12) = 1,180.21`

### 11.5 Choosing the method
- With 24 or more months, repeatedly hide past periods, forecast them and measure the error.
- Error measure: `WAPE = sum(|actual - forecast|) / sum(|actual|)`.
- Choose the lowest error. If a complex method improves on a simpler one by under 5%, use the simpler one.
- Always compare with "same as last year". Record when the engine does not beat it.
- With under 24 months, use method A or behavior rules.

### 11.6 Behavior rules
| Behavior | Calculation |
|---|---|
| Fixed | Latest confirmed monthly amount, changed from a chosen date |
| % of revenue | Median ratio over the last 12 usable months × forecast revenue |
| Seasonal | Chosen method from 11.5 |
| Step change | Adds or removes an amount from a chosen month |
| One-off | Accountant enters month and amount |
| Rule-based | Uses the dated rules in Section 12 |

If a one-time or step cost is already in the history, do not add it twice.

### 11.7 Low, Likely and High
- Use 10th and 90th percentile test errors for the revenue range when enough tests exist.
- Minimum range: Good data ±10%, Fair ±20%, Weak ±35%.
- **Low:** low revenue, matching variable costs, and other costs 5% higher. The 5% is editable.
- **Likely:** main forecast.
- **High:** high revenue, matching variable costs, other costs unchanged.
- Never build Low by simply adding the lowest value of every line.
- Call these scenarios, not guaranteed probability ranges.

### 11.8 Totals
```text
Gross profit       = revenue - cost of goods - shipping - customs
Operating profit   = gross profit - operating costs
Profit before tax  = operating profit - finance costs + other income
Estimated tax      = rule-based, when supported
Net profit         = profit before tax - estimated tax
```
Avoid counting other income twice.

**Simplified cash view, optional:**
```text
Closing cash = opening cash + net profit + depreciation
             - equipment - loan repayments - owner drawings + new loans
```
Require opening cash. State that it does not fully model unpaid invoices, stock or supplier credit.

### 11.9 Scenarios the accountant can enter
- Hire or remove an employee
- Salary change
- Rent change
- Price or sales volume change
- Food or product cost change
- New branch: start month, setup cost, monthly revenue and costs
- Equipment purchase
- New loan: amount, rate, term, start month
- Exchange rate change
- Any custom one-time or monthly item

### 11.10 "Why this number?"
Each category shows the method, history used, excluded months, growth, seasonal effect, assumptions and calculation. Example:

> March electricity: $620. Based on the average of the last 12 usable months ($560) and a March seasonal factor of 1.107. Three abnormal months were excluded.

### 11.11 Data quality score
| Part | Points |
|---|---|
| Usable history: `min(months, 36) / 36 × 50` | 50 |
| No missing months: `20 × (1 - missing share)` | 20 |
| Accounts mapped: `20 × mapped value share` | 20 |
| Totals check passed | 10 |

Good = 80-100, Fair = 50-79, Weak = below 50. Under 12 usable months is always Weak. Under 24 can never be above Fair.

### 11.12 Tips and warnings
Tips come from fixed rules, not AI. They use neutral wording and show the number behind them.

- Cost share increased by more than 3 percentage points
- Forecast cash goes below zero
- One category grows much faster than revenue
- Profit is negative for 3 or more months
- Rent plus salaries exceed an editable share of revenue
- Large unexplained month
- Estimated tax to set aside

Wording: "Food cost rose from 31% to 36% of sales. Consider reviewing supplier prices or portions." Never order the client to act.

### 11.13 Chronos-2, LATER
- Free pretrained model with an Apache 2.0 license and CPU support.
- Hide it behind a setting. Use it only when tests on real client data beat the formulas.
- One study measured about 10 seconds per forecast on CPU. Expect roughly 3-5 minutes per client before testing on the real server.

---

## 12. Lebanese rules

**All values below come from secondary sources and MUST be confirmed by a Lebanese accountant before launch.** Store them in a table with value, ceiling, start date, end date, source, confirmed by and confirmation date.

| Rule | Starting value |
|---|---|
| Employer NSSF, sickness and maternity | 8%, salary ceiling LBP 120,000,000/month |
| Employer NSSF, family allowances | 6%, ceiling LBP 28,000,000/month from 1 May 2026 |
| Employer NSSF, end of service | 8.5%, no ceiling. **Sources disagree** |
| Employee NSSF | 3%, ceiling LBP 120,000,000/month |
| Corporate income tax | 17% for SAL and SARL |
| Business income of individuals | Progressive; brackets must be supplied by an accountant |
| Dividend tax | 10%, information only |
| VAT | 11% standard, not forecast in the MVP |
| Exchange rate | LBP 89,500 per USD, stable since about September 2023 |

- Law 319 and the change to a new pension system may alter end-of-service costs. Check before launch.
- A rule change must never alter an old saved run.
- If a tax rule is unconfirmed or unsupported, show "Not calculated".

### Employee cost formula
```text
sickness_base = min(salary, 120,000,000 / rate)
family_base   = min(salary, 28,000,000 / rate)
employer_nssf = sickness_base × 8% + family_base × 6% + salary × 8.5%
monthly_cost  = salary + employer_nssf
```

**Required test:** salary $800, rate 89,500
- Sickness: $64.00
- Family: $18.77
- End of service: $68.00
- Employer NSSF: $150.77
- Monthly cost: $950.77
- 12-month cost: $11,409.25

This excludes transport, schooling and other allowances. Let the accountant add them.

### Currency
- Keep the original currency total and the converted USD total.
- Use a dated monthly exchange rate table.
- Prefer the file's own USD column when available.
- By default, do not learn from data before September 2023, because the currency collapse distorts it. The accountant may include it with a warning.
- Never mix LBP and USD in one sum.

---

## 13. PDF report

### 13.1 Format
A4, clean business style, readable in black and white, English or Arabic with correct right-to-left layout. Every chart has a title, unit and short explanation.

### 13.2 Sections
| Section | Default | Can be turned off |
|---|---|---|
| Cover and forecast period | On | No |
| One-page summary | On | Yes |
| Revenue forecast | On | Yes |
| Cost forecast by category | On | Yes |
| Profit forecast | On | Yes |
| Low, Likely, High | On | Yes |
| Cash view | Off | Yes |
| Employees and new hires | On if payroll exists | Yes |
| Planned changes | On if used | Yes |
| Seasonality | Off | Yes |
| Warnings | On | Yes |
| Tips and hints | On | Yes |
| Detailed monthly table | Off | Yes |
| Data quality | On | Yes |
| Assumptions and limitations | On | **No** |
| Disclaimer | On | **No** |

- Hide sections with no data.
- Let each firm save its choices as a template.
- If Data quality is turned off but the score is Weak, still mention it under limitations.
- Never include the firm's internal fee suggestion.

### 13.3 Disclaimer
Short version on every page:
> Estimate only. Actual results may differ materially.

Full version:
> This report contains estimates based on past data and the stated assumptions. Actual results may differ materially. It is a planning aid and a way to visualize possible future months. It is not a guarantee, an audit opinion, or financial, tax or legal advice.

A Lebanese lawyer must approve the final English and Arabic wording. The disclaimer reduces risk but does not remove all liability.

### 13.4 Accountant approval
Required before every final export:
> I have reviewed the data, assumptions and results, and I approve this report for sharing.

Record user, time, run ID and wording version.

### 13.5 Logo and client name privacy
1. The server creates a PDF with empty logo and name areas.
2. The browser downloads it.
3. The accountant chooses a logo and types the client name.
4. The browser adds both and saves the final file locally.
5. Neither is sent to the server, analytics, logs or error tracking.

Technical notes:
- Use `pdf-lib` or similar in the browser.
- Draw the client name on a high-resolution canvas and insert it as an image, because PDF libraries may not shape Arabic letters correctly.
- Convert WebP or SVG logos to PNG through canvas. Maximum 2 MB.
- The logo is temporary by default. "Remember on this device" may store it locally in the browser only.
- No third-party scripts on this page.
- Keep PDF title and metadata generic.

### 13.6 Storage
Do not keep PDFs permanently. Recreate them from the saved run. Temporary server copies expire after 24 hours. The server adds the DEMO watermark, so it cannot be removed through the app.

---

## 14. Interface

### 14.1 Layout
A guided, chat-style workspace:
- **Left:** clients, like a chat list, with search and status
- **Center:** steps shown as messages and action cards
- **Right:** live forecast and PDF preview
- On small screens, show one area at a time

There is no open chat text box in the MVP. The bottom area shows the control needed for the current step.

### 14.2 Cards
1. Upload files or folder
2. Reading progress
3. Date or currency question
4. Totals check
5. Category table with bulk confirmation
6. Abnormal months calendar
7. Planned changes
8. Forecast results
9. PDF tick boxes and template
10. Approval
11. Logo, client name and download

### 14.3 Rules
- Users can return to any earlier step. Changing data marks later steps as outdated.
- Save progress automatically.
- Show real progress stages. Do not use fake typing or fake AI thinking.
- Call it the "forecast engine".
- Use plain errors that say what happened and what to do.
- Let users remove a wrong file before or after import.
- Confirm destructive actions and offer Undo for 24 hours.
- Support keyboard use, visible focus, good contrast and labels that do not depend only on color.
- MVP interface in English, with all text stored for later translation.

### 14.4 Admin screens
- Dashboard: active firms, demos, expiring soon, slots sold and used
- Firm list and firm details
- Create firm
- Slots, price and payment form
- Payment history
- Rules and exchange rates
- Job queue and failed jobs, without financial content
- Activity log

---

## 15. Technical design

| Part | Choice |
|---|---|
| Frontend | Next.js, React, TypeScript, Tailwind CSS |
| Backend | Python, FastAPI, Pydantic |
| Database | PostgreSQL |
| Sessions, limits, queue | Redis |
| Background jobs | RQ or an equally simple Python queue |
| Data | pandas or Polars, openpyxl, xlrd for `.xls` |
| Forecasting | NumPy; statsmodels only if needed |
| Server PDF | Headless Chromium with HTML templates |
| Browser PDF branding | pdf-lib |
| Proxy and HTTPS | Caddy or Nginx |
| Deployment | Docker Compose |

Use current stable versions and pin them.

```text
Browser -> HTTPS proxy -> web app / API -> PostgreSQL
                                      -> Redis -> import worker
                                               -> forecast worker
                                               -> PDF worker
                                      -> encrypted temporary files
Owner -> VPN -> admin panel
```

- Keep one modular codebase. Do not build microservices.
- Forecast code is a separate package with no web or database dependency.
- All forecast logic stays on the server. Users can still copy visible screens and ideas, so never promise that copying is impossible.
- Never put secrets in frontend code.
- Job status is saved in PostgreSQL. Jobs must be safe to retry.

### Suggested folders
```text
/apps/web
/apps/admin
/apps/api
/workers
/packages/importer
/packages/forecast
/packages/rules_lebanon
/packages/reports
/migrations
/tests/fixtures
/docs
```

---

## 16. Database

Use UUIDs, UTC timestamps, exact decimal types for money, and foreign keys. Every firm-owned table has `firm_id`.

| Table | Main fields |
|---|---|
| `firms` | name, contact, state, created_at |
| `users` | firm_id, role, email, password_hash, two-step secret, state |
| `invites` | user_id, token_hash, expires_at, used_at |
| `subscriptions` | firm_id, slots, calculated_price, agreed_price, start, end, swaps_used |
| `payments` | firm_id, amount, currency, method, receipt, paid_at, reversed_by |
| `clients` | firm_id, code, business_type, legal_form, state, locked_at, deleted_at |
| `imports` | firm_id, client_id, state, detected settings, totals result |
| `import_files` | import_id, random storage key, hash, neutral label, delete_at |
| `account_mappings` | firm_id, account_code, category, behavior |
| `monthly_account_totals` | client_id, import_id, month, account_code, currency, amount, usd_amount |
| `month_flags` | client_id, month, reason |
| `assumption_sets` | client_id, version, values |
| `forecast_runs` | client_id, engine version, rules version, input snapshot, quality score |
| `forecast_lines` | run_id, month, category, low, likely, high, explanation |
| `report_templates` | firm_id, selected sections, language |
| `approvals` | run_id, user_id, wording version, approved_at |
| `jobs` | firm_id, type, state, progress, safe error code |
| `rules` | country, key, value, ceiling, start, end, source, confirmed |
| `exchange_rates` | month, pair, rate, source |
| `legal_acceptances` | user_id, document, version, accepted_at |
| `audit_log` | actor, firm_id, action, object ID, time, IP, safe details |

- Saved runs never change. New data creates a new run.
- Enforce firm separation in application code **and** with PostgreSQL row-level security.
- The app and workers use a database role that cannot bypass row-level security.
- Workers set the firm context for every job and clear it afterwards.
- Encrypt two-step login secrets with a key stored outside the database.

---

## 17. API outline

```text
POST   /auth/accept-invite
POST   /auth/login
POST   /auth/verify-2fa
POST   /auth/logout
GET    /me

GET    /clients
POST   /clients
PATCH  /clients/{id}
DELETE /clients/{id}
POST   /clients/{id}/restore
POST   /clients/{id}/swap

POST   /clients/{id}/imports
GET    /imports/{id}
POST   /imports/{id}/answers
POST   /imports/{id}/confirm
DELETE /imports/{id}

GET    /clients/{id}/mappings
PUT    /clients/{id}/mappings
PUT    /clients/{id}/month-flags
PUT    /clients/{id}/assumptions

POST   /clients/{id}/forecasts
GET    /forecasts/{id}
GET    /forecasts/{id}/lines/{line}/explanation
POST   /forecasts/{id}/approve
POST   /forecasts/{id}/exports
GET    /exports/{id}/download

GET    /jobs/{id}
GET    /firm/export
POST   /firm/delete-request

Admin, VPN only:
GET/POST/PATCH /admin/firms
POST  /admin/firms/{id}/invite
POST  /admin/firms/{id}/payments
POST  /admin/payments/{id}/reverse
POST  /admin/firms/{id}/slots
POST  /admin/firms/{id}/suspend
GET/POST /admin/rules
GET   /admin/audit
```

Check login, subscription state, firm ownership and input on every request. Return the same "not found" answer for another firm's object. Add CSRF protection and duplicate-request protection for payments and exports.

---

## 18. Security

- HTTPS everywhere and secure browser headers, including a strict content security policy
- Encryption for storage and backups, with keys kept separately
- Only ports 80 and 443 public; admin and SSH through VPN
- PostgreSQL and Redis never exposed to the internet
- SSH keys only, automatic security updates, non-root containers
- Upload checks from Section 9.1
- Escape spreadsheet formulas in any exported CSV or Excel file
- PDF renderer has no internet access and escapes all user text
- Dependency and secret scanning
- Alerts for repeated failed logins, failed backups, full disk and queue failures
- Written incident plan with contact and notification steps
- Outside security test before large-scale use

**Allowed claim:** "Your data is encrypted, separated from other firms, and never used for training without permission."

**Forbidden claims:** "100% secure", "impossible to hack", "we cannot see anything", "nobody can copy our system".

---

## 19. Data retention

| Data | Rule |
|---|---|
| Raw uploads | Delete once the import is confirmed, or after 7 days at most |
| Monthly totals and forecasts | Keep while the account is active, or until deleted |
| Deleted clients and imports | Undo for 24 hours, then erase |
| Temporary PDFs | 24 hours |
| Logo and client name | Never received by the server |
| Locked firm | Erase 90 days after expiry, with prior notices |
| Backups | Expire after 30 days |
| Payments and legal acceptances | Period to be confirmed by a lawyer or accountant |
| Activity log | 12 months by default |

Tell users that erased data may remain in encrypted backups for up to 30 days. After restoring a backup, reapply later deletions.

### Training permission
- Separate checkbox, **off by default**.
- Not required to use the product and not hidden in the terms.
- State what is used, why, and how to withdraw.
- The firm may also need its clients' consent.
- Removing names may not make data anonymous.
- The MVP does not train on customer data at all.

---

## 20. Legal documents

Prepare drafts for review by a Lebanese lawyer:
1. Privacy Policy
2. Terms and Conditions
3. Data processing agreement between the platform and each firm
4. Report disclaimer
5. Cookie notice, if needed
6. Optional training permission
7. Refund and cancellation policy

They should cover service limits, accountant responsibility, client permission, data location, retention, deletion, security incidents, payment, renewal, suspension, liability limits, contact details and governing law.

The lawyer must also check:
- Whether Law 81/2018 requires a declaration to the Ministry of Economy and Trade
- Whether data can be hosted outside Lebanon
- Accountant confidentiality rules
- Whether professional rules apply to accountants sharing forecasts
- Arabic versions and which language controls

Record the version and time each user accepts. Ask again after important changes.

---

## 21. Hosting

- **Development:** local computer with synthetic files.
- **Launch:** Hostinger KVM 2, 2 virtual CPUs and 8 GB RAM. Price seen in December 2026: $8.99/month with 24 months paid upfront ($215.76), then $14.99/month. Check again before buying.
- **Location:** Germany or France, after legal review.
- No GPU is needed.
- Do not use shared web hosting.
- Buy only when a firm agrees to pay or needs online testing.
- The host slows servers after several hours of heavy CPU use, so limit simultaneous jobs and spread large batches.

**Starting limits:** 1 import job, 1 forecast job and 1 PDF job at a time. Give each firm a fair turn in the queue.

**Targets to test:** formula report with PDF in under 60 seconds for 95% of jobs; 50,000-row import in under 60 seconds.

**Unverified capacity estimate:** 2,000-5,000 clients using formulas, or 500-1,000 with Chronos-2. Load-test before relying on it.

**Backups:** host's weekly backup, plus a daily encrypted database backup in another location. Test a restore every 3 months.

---

## 22. Build order

| Stage | Result | Finished when |
|---|---|---|
| 1. Excel reader | Files become checked monthly totals | All reader tests pass |
| 2. Categories and engine | Repeatable forecast | Formula tests pass and results are explained |
| 3. PDF | English and Arabic reports with tick boxes | Logo and name never leave the browser |
| 4. Accounts and slots | Admin, demo, payments, sessions | Permission and state tests pass |
| 5. Guided interface | Full chat-style flow | An accountant finishes without help |
| 6. Security and launch | Server, backups, legal documents | Launch checklist passes |

Stages 1-3 can run locally without accounts.

---

## 23. Required tests

**Reader**
- DD/MM, MM/DD, unclear and mixed dates
- Missing year found in sheet, file or folder name, including conflicts
- Arabic, French and English months, Arabic digits
- Decimal styles, negative numbers, USD and LBP
- Merged cells, subtotals, hidden sheets, empty rows
- Year-to-date balances and closing entries
- Duplicate files and overlapping months
- Corrupt, protected, oversized and malicious files
- Total mismatch blocks the forecast

**Forecast**
- Exact tests in Sections 11.4 and 12
- Zero revenue, one-person business, missing months, abnormal months
- No double counting of planned changes
- Low revenue is never above Likely, and Likely is never above High
- Same input gives the same output

**Accounts**
- Firm A can never access Firm B's clients, files, jobs or PDFs
- New login ends the old session
- Demo stops after 7 days and 1 client
- 81-slot price is $972; 10 slots for 6 months is $60
- Simultaneous requests cannot exceed the slot limit
- Slot lock, swaps, expiry, renewal and payment reversal

**PDF and privacy**
- Network inspection shows that no logo or client name is sent
- Disclaimer and assumptions cannot be disabled
- Arabic text and long names display correctly
- Demo watermark is present
- Logs contain no names or financial rows
- Raw files are deleted on schedule

---

## 24. Launch checklist

- [ ] Lebanese accountant confirmed the chart of accounts, tax and NSSF rules
- [ ] Lawyer reviewed the legal documents, Law 81/2018 and hosting location
- [ ] Forecast tested on at least 10 anonymized clients
- [ ] Results compared with "same as last year"
- [ ] Firm separation tested
- [ ] Backup restored successfully
- [ ] Admin works only through VPN with two-step login
- [ ] Raw file deletion verified
- [ ] English and Arabic PDFs reviewed by an accountant
- [ ] Incident plan ready
- [ ] First 5-10 firms scheduled for guided setup on their own computers

**If the forecast does not beat "same as last year", sell reports, explanations and scenarios. Do not market prediction accuracy.**

### Measures to track
Demo-to-paid rate, clients added per firm, time to first PDF, import failure rate, reports per client, forecast error, support requests and renewal rate.

---

## 25. Open decisions and defaults

| Question | Default |
|---|---|
| Product name and domain | `[PRODUCT_NAME]` |
| Business name and contact details | Placeholder |
| Interface language | English first |
| PDF languages | English and Arabic |
| Supported local program | Generic Excel first; choose after seeing real files |
| Users per firm | 1 |
| Swaps per year | 3 |
| Demo | 7 days and 1 client |
| Access after expiry | 30 days, view and download only |
| Volume discount | Off |
| Refund rules | Lawyer and owner to decide |
| VAT and receipts for the subscription | Accountant to confirm |
| Colors and branding | Neutral, professional, easy to change |

---

## 26. Sources and confidence

Checked in December 2026. Verify again before launch.

| Topic | Source |
|---|---|
| NSSF rates and ceilings | https://azka.tech/blog/lebanon-payroll-guide/ |
| NSSF source disagreement | https://balancebrightness.com/blog/nssf-lebanon-contributions |
| Pension change | https://www.globalexpansion.com/countrypedia/lebanon |
| Corporate tax | https://www.deloitte.com/content/dam/assets-shared/docs/services/tax/2026/dttl-tax-lebanonhighlights-2026.pdf |
| General tax rates | https://university.heavnn.io/tax-landscape-overview-of-lebanon/ |
| VAT | https://balancebrightness.com/blog/vat-in-lebanon |
| Unified chart of accounts | https://www.tradeclub.standardbank.com/portal/en/market-potential/lebanon/accounting |
| Exchange rate | https://blog.blominvestbank.com/wp-content/uploads/2026/08/The-Purchasing-Power-Parity-and-Lebanese-Exchange-Rates.pdf |
| Law 81/2018, page last reviewed 2022 | https://www.dlapiperdataprotection.com/index.html?t=law&c=LB |
| Accountants' association | https://en.wikipedia.org/wiki/Lebanese_Association_of_Certified_Public_Accountants |
| Competitor prices | https://ustechautomations.com/resources/blog/best-accounting-firm-forecasting-tools-2027 |
| Simple methods vs. machine learning | https://pmc.ncbi.nlm.nih.gov/articles/PMC5870978 |
| Small business forecast error | https://arxiv.org/pdf/2005.00718 |
| Chronos-2 | https://huggingface.co/amazon/chronos-2 |
| Chronos-2 CPU speed | https://arxiv.org/pdf/2609.18588 |
| Hosting plans | https://www.hostinger.com/vps-hosting |
| Hosting CPU limits | https://www.hostinger.com/support/how-cpu-credits-work-on-hostinger-vps/ |

**Owner's estimates, not verified facts:** report speed, server capacity, demand, conversion and total running cost.

**Design defaults to tune with real data:** growth limits, damping, scenario ranges, quality score and warning thresholds.

---

END OF SPECIFICATION