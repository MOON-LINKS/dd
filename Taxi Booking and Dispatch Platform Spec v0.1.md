# [App name]: Taxi Booking & Dispatch Platform for Lebanon

*Product spec v0.1 · December 2026*

## 1. Summary

A booking and dispatch platform that we sell to taxi companies in Lebanon. Riders order a taxi now or for later, and the system works out the route, km, time and price. Depending on the package, the company lets drivers accept orders automatically (like Uber), assigns taxis by hand from a central dashboard, or does both. Prices are calculated in USD and paid in USD, LBP or a mix of the two, using an exchange rate the admin sets in the dashboard.

- **Phase 1:** a web/desktop app for all three dashboards.
- **Phase 2:** mobile apps (rider and driver) for any package that wants them.

## 2. Operating modes (the taxi company picks one)

| Mode | How a taxi gets the order | Best for |
|---|---|---|
| Centralized dispatch | An admin or call-center agent assigns a taxi by hand from a live map or list | Companies that already run a call center |
| Marketplace (Uber-like) | The system offers the order to the best nearby driver, who accepts or declines | App-first companies with many drivers |
| Hybrid | Orders are offered automatically first. Unaccepted, scheduled or special orders go to the manual board, and staff can override any assignment | Most companies as they grow |

Each mode is a separate package with its own price (section 13).

## 3. Dashboards and roles

### 3.1 Rider dashboard (ordering)

- Guests can order with just a phone number. Riders who log in (phone number + one-time code) get history and cashback.
- Order now, or schedule by pickup time or "arrive by" time.
- Before confirming, the rider sees the route, km, time and price in both USD and LBP.
- Payment choice: USD, LBP, or USD + LBP.
- History: every trip with its route, price, the amount paid in each currency, and the receipt.
- Cashback balance (still to be studied, section 8).
- Saved places (home, work), and pickup by dropping a pin with a note (for example "near the pharmacy").

### 3.2 Taxi dashboard (driver)

- Go online or offline.
- Receive offers (marketplace) or assigned orders (dispatch).
- Navigation to the pickup and the destination.
- Trip timer, waiting timer, and a payment screen with a change helper (section 7).
- Upcoming scheduled rides, earnings, and the balance owed to or from the company.

### 3.3 Admin / back-office dashboard

- Live map of taxis and orders, plus a dispatch board for manual assignment.
- Management of clients, drivers, vehicles, prices, exchange rate and fuel price.
- Reports.

### Roles and permissions

| Permission | Company admin | Accountant | Support | Call center |
|---|:---:|:---:|:---:|:---:|
| Set exchange rate, fuel price, prices | ✓ | – | – | – |
| Manage drivers, vehicles, staff | ✓ | – | – | – |
| Add clients and their saved routes | ✓ | – | – | ✓ |
| Create and schedule orders | ✓ | – | – | ✓ |
| Assign taxis by hand | ✓ | – | – | ✓ (if allowed) |
| View trip history | ✓ | Read only | Read only | ✓ |
| View payments | ✓ | Read only | Read only | – |
| Export reports | ✓ | ✓ | – | – |
| Refunds and adjustments | ✓ | – | – | – |

- **Platform super admin:** we keep this role to manage companies, packages and billing.
- **Audit log:** every change to rates, prices and payments is recorded with who made it, when, and the old and new values.

## 4. Orders and scheduling

**Order types:** Now, Scheduled pickup, and Arrive by.

### Arrive-by pickup time

```text
pickup time = arrival time − predicted drive time − buffer
```

- The predicted drive time comes from the Routes API using the planned departure time. When the departure is in the future, Google's traffic-aware routing relies more on historical traffic the further ahead the trip is.
- Calculate twice: first with a typical drive time, then again using the new departure time.
- Example: the rider wants to arrive at 18:00. With a 45-minute drive and a 15-minute buffer, pickup is at 17:00.

### When to send a scheduled order to a driver

```text
send at = pickup time − driver's drive time to pickup − lead time (15–30 min)
```

- In centralized mode, a taxi can be assigned at booking time instead.
- Reminders: the rider gets one the evening before and one 30 minutes before. The driver gets one on assignment and one 15 minutes before leaving.
- The call center is alerted if an order is still unassigned 45 minutes before pickup.

## 5. Maps, distance and directions

- **Route, km and time:** the Routes API returns the road-following path, the distance in meters and the drive time. Traffic-aware routing costs more, because those requests are billed in the Pro tier.
- **Matching drivers (marketplace and hybrid):** Compute Route Matrix ranks nearby drivers by real drive time. It is billed per element, meaning each driver–pickup pair.
- **Display rule:** if Google's routes are shown on a map, it must be a Google map, so every dashboard uses Google Maps.
- **Addresses:** many places are described by landmarks, so pins, notes and saved places come first, and address search second.
- **Measuring actual km:** when charging for actual km, snap the driver's GPS track to the roads before measuring it.

## 6. Pricing engine

### 6.1 Settings in the dashboard

| Setting | Example | Set by |
|---|---|---|
| 1 USD in LBP | 89,000 | Admin, daily if needed |
| Fuel price, 20 L of 95-octane | 2,242,000 LBP | Admin, when the ministry publishes a new list |
| Fuel use per vehicle class | 9 L / 100 km | Company owner |
| Wear and parts cost | $0.06 / km (from the parts calculator) | Company owner |
| Share of km that are paid | 70% | Admin (later measured from trip data) |
| Driver target earnings | $4 per online hour | Company owner |
| Share of online time spent on trips | 60% | Admin (later measured from trip data) |
| Commission / driver share | 20% | Company owner |
| Base fare, minimum fare, booking fee | $1.00, $3.00, $0.50 | Company owner |
| Night and rush-hour multipliers | ×1.2 night, ×1.1 rush hour | Company owner |
| Free waiting, then per minute | 3 min, then $0.10 per minute | Company owner |
| Cancellation fee and grace time | $1.50 after 2 min | Company owner |
| Out-of-town rule | Over 30 km, add 30% of the return drive | Company owner |
| Fixed-price routes (optional) | Flat price to the airport | Company admin |
| Rounding | $0.50 and 5,000 LBP | Admin |

On November 24, 2026, the official price for 20 liters of 95-octane was 2,242,000 LBP. New lists came out on November 17, 20 and 24, so expect about two updates a week.

### 6.2 Suggested rates (the owner accepts or overrides)

```text
fuel per liter (USD)  = (LBP per 20 L ÷ 20) ÷ rate
car cost per km       = (liters per 100 km ÷ 100) × fuel per liter + wear per km
suggested per km      = car cost per km ÷ paid km share ÷ (1 − commission)
suggested per minute  = target per online hour ÷ busy share ÷ 60 ÷ (1 − commission)
wear per km           = Σ (part price ÷ km the part lasts) + yearly fixed costs ÷ km per year
```

**Example:**

- Fuel: (2,242,000 ÷ 20) ÷ 89,000 = $1.26 per liter.
- Car cost: 0.09 × 1.26 + 0.06 = $0.173 per km.
- Per km: 0.173 ÷ 0.7 ÷ 0.8 = $0.31 per km.
- Per minute: 4 ÷ 0.6 ÷ 60 ÷ 0.8 = $0.14 per minute.

The dashboard shows the suggested rates next to the company's current rates, with the price of three sample trips under each. The owner decides whether the suggestion fits his own costs for parts, tires, oil and repairs, using the parts calculator, then accepts it or sets his own rates. Every change is saved with its date.

### 6.3 Trip price

```text
trip        = base + per km × km + per minute × minutes + out-of-town extra
extra       = max(0, km − 30) × per km × 0.3
busy        = min(max(time-of-day multiplier, surge, 1), surge cap)
trip        = max(trip × busy, minimum fare)
wait fee    = max(0, waiting minutes − free minutes) × per waiting minute
total USD   = round up to $0.50 (trip + place fees + booking fee + wait fee − cashback used)
total LBP   = round to nearest 5,000 (total USD × the order's rate)
driver pay  = (trip + wait fee) × (1 − commission) + place fees
company     = total USD − driver pay
```

### 6.4 Quoted price vs final price

- The rider sees one price before ordering, and that price is kept.
- If the rider changes the destination or adds stops, the price is recalculated with the actual km and minutes.
- If the driver takes a much longer route than suggested, the rider still pays the quoted price and the trip is flagged for review.
- A waiting fee is added after the free minutes.

### 6.5 Worked example

Economy class, midday, 24 km, 38 minutes, rate 89,000:

```text
trip        = 1.00 + 0.31 × 24 + 0.14 × 38 = 13.76
total USD   = 13.76 + 0.50 booking fee = 14.26 → $14.50
total LBP   = 14.50 × 89,000 = 1,290,500 → 1,290,000 LBP
driver pay  = 13.76 × 0.8 = $11.01
company     = 14.50 − 11.01 = $3.49
```

### 6.6 Surge (optional, marketplace and hybrid only)

```text
ratio = ride requests in the last 10 min ÷ max(free drivers, 1)      (per zone)
under 1.2 → ×1.0 · 1.2–1.5 → ×1.2 · 1.5–2.0 → ×1.4 · over 2.0 → ×1.7 (never above ×2.0)
```

Start without surge, and turn it on only once there are enough drivers and data.

## 7. Currency: USD first, LBP for the rest

### 7.1 Exchange rate field

- The field reads `1 USD = ___ LBP` (for example 89,000). Only admins can change it, and it can change daily.
- A new rate applies to new orders only. Each order keeps the rate it was created with, and the receipt shows it.
- A change of more than 5% from the previous rate needs confirmation. This catches typos such as 8,900 instead of 89,000.
- For reference, the market rate averaged about 89,590 LBP per dollar over the past 30 days.

### 7.2 Hybrid payment (the payment screen starts with USD)

```text
USD part = whole dollars the rider pays (suggested: the whole-dollar part of the fare)
LBP part = round to nearest 5,000 ((fare − USD part) × rate)
```

For a $14.50 fare at 89,000:

- $10 + 400,000 LBP, because (14.50 − 10) × 89,000 = 400,500, which rounds to 400,000.
- $14 + 45,000 LBP, because 0.50 × 89,000 = 44,500, which rounds to 45,000.
- All in LBP: 1,290,000 LBP.

### 7.3 Change

```text
overpaid (USD) = USD paid + LBP paid ÷ rate − fare
change         = whole dollars of "overpaid" in USD bills + the rest in LBP (nearest 5,000)
```

- Example: the rider pays $20 for a $14.50 fare and gets back $5 + 45,000 LBP.
- If the driver has no dollar bills, all the change is in LBP: 5.50 × 89,000 = 489,500, which rounds to 490,000 LBP.

### 7.4 Recording payments

Each payment stores the USD amount, the LBP amount, the rate, and the total value in USD. Accountants can then see both currencies and one total.

### 7.5 Legal points to confirm with a lawyer before launch

- When Lebanon let shops price in dollars in 2023, the permission was exceptional and temporary, and customers kept the option to pay in either LBP or USD. Supermarkets also had to post the daily exchange rate.
- In January 2026, the tourism ministry cancelled dollar pricing for restaurants and hotels, so their prices must now be approved in LBP. A registered parallel dollar price list is still allowed.
- So: always accept LBP, always show the LBP amount and the rate, and check whether the LBP price has to be the official price for transport. Starting the payment screen with USD is a design choice that should be checked against these rules.

## 8. Accounts, history and cashback (cashback to be studied)

**Accounts:** the call center can create accounts for clients who order by phone, so their history builds up too.

**History:** trips, routes, prices, payments by currency, receipts, and cashback earned and used.

**Cashback:**

```text
earned = min(cashback % × fare paid, cap per trip)        added after the trip is completed and paid
used   = min(balance, max share × next fare), in steps of $0.50
```

Cashback is applied on a later trip, then deducted from the balance. Balances are kept as ledger entries and never overwritten. Driver pay doesn't change, because the company funds the cashback. Unused cashback expires after a set number of days.

**Questions to study:**

- The percentage and caps.
- Who funds it.
- How long before it expires.
- Whether cash trips earn it.
- Fraud through multiple phone numbers.
- Reversing it on refunds.
- Accounting for unused balances as money owed.
- Small amounts being lost to rounding, which is why it's used in $0.50 steps.

## 9. Money flow and driver settlement

Driver share model, set per company: commission percentage, fixed daily fee, or salary (for company-owned cars).

```text
company share of a trip = total − driver pay
cash trip:          driver balance −= company share   (the driver is holding the company's money)
wallet/card trip:   driver balance += driver pay
```

- Settle weekly. Block new orders when a driver's balance falls below a limit (for example −$50).
- Drivers can settle in cash at the office or through a wallet app. Whish Money presents itself as Lebanon's leading e-wallet, and OMT Pay wallets can be funded in LBP or USD with free local transfers. Ask both whether they offer business accounts or integrations.

## 10. Matching (marketplace and hybrid)

```text
candidates = available drivers within X km (straight line), nearest 3–5
score      = drive time to pickup (min) − 0.1 × time waiting without an order (min)
```

- The order goes to the driver with the lowest score, who has 15 seconds to accept before it moves to the next driver.
- After 3 tries, it goes to the manual board (hybrid) or the search area widens (marketplace).
- The waiting-time term spreads orders fairly: a driver who has waited 30 minutes gets a 3-minute advantage.

## 11. Tools

| Area | Tool | Used for |
|---|---|---|
| Rider and driver apps | Flutter | One codebase for iOS, Android, web and desktop |
| Dashboards | Flutter web/desktop (shares code with the apps) or a web framework | Admin, call center, accountant and support screens |
| Backend and pricing engine | Node.js | Quotes, final prices, matching, scheduling |
| Database | PostgreSQL + PostGIS | Trips, payments, balances, location queries |
| Live updates | Redis + WebSockets | Driver positions, dispatch board, live tracking |
| Scheduled jobs | A job queue (for example BullMQ) | Scheduled rides, reminders, unassigned alerts |
| Maps and routing | Google Maps Platform: Routes API, Route Matrix, Maps JavaScript API, Maps SDK, Places, Geocoding, Roads | Directions, km, drive times, matching, maps, address search, GPS snapping |
| Cheaper fallback | OSRM (self-hosted) | Matching and snapping at high volume |
| Location | geolocator (Flutter) | Driver tracking, including in the background on mobile |
| Notifications | Firebase Cloud Messaging | Driver offers, rider updates |
| Login | One-time codes by SMS or WhatsApp | Rider and staff accounts |
| Wallets | Whish Money, OMT Pay | Driver settlement, optionally rider payments |
| Reports | CSV/Excel export | Accountants |
| Hosting | Cloud server with daily backups | Everything above |

## 12. Running costs (our side)

### Google Maps Platform

| Service | Used for | Free each month, then |
|---|---|---|
| Routes: Compute Routes Essentials | Price quotes without live traffic | 10,000, then $5 per 1,000 |
| Routes: Compute Routes Pro | Traffic-aware price quotes | 5,000, then $10 per 1,000 |
| Compute Route Matrix Essentials | Driver matching | 10,000, then $5 per 1,000 |
| Dynamic Maps (web) | Each map load in a browser | 10,000, then $7 per 1,000 |
| Maps SDK (mobile) | Maps inside the mobile apps | Free, unlimited |
| Autocomplete | Address search | 10,000, then $2.83 per 1,000 |
| Geocoding | Turning a pin into an address | 10,000, then $5 per 1,000 |
| Roads: Route Traveled | Snapping GPS tracks to roads | 5,000, then $10 per 1,000 |

**Example month:** a 30-car hybrid company with 9,000 trips.

- 13,500 traffic-aware quotes: (13,500 − 5,000) × $10 per 1,000 = $85
- Matching against 3 drivers per order, so 27,000 pairs: (27,000 − 10,000) × $5 per 1,000 = $85
- 15,000 web map loads: (15,000 − 10,000) × $7 per 1,000 = $35
- 20,000 address searches: (20,000 − 10,000) × $2.83 per 1,000 ≈ $28

**Total: about $233 a month.** This drops with the mobile apps, because maps there are free.

Google adds up usage across all projects on the same billing account. If every client company runs on our account, they all share one set of free amounts. Either give each company its own Google billing account, or pass Google usage on at cost.

### Other costs

- App stores: Apple charges $99 a year and Google Play $25 once.
- Hosting, SMS/WhatsApp codes, and support time.

## 13. Selling price

### What similar products charge (international)

- **TaxiCaller:** $28 per vehicle per month, no setup fee, with discounts for larger fleets.
- **TaxiDex:** $15 per driver per month for dispatch and admin only, or $25 with branded driver and passenger apps. A third plan has no monthly fee and takes 10% of every ride.
- **Mobisoft:** $10 per driver per month plus a one-time $3,000 setup, with branded apps included.
- **Yelowsoft:** from $149 a month including 500 trips, then $0.39 per extra trip, plus a $999 setup fee.
- **Exicube Taxi Prime:** $249 to $749 a month, with setup fees of $2,099 to $4,199.

### Proposed prices for Lebanon (a starting point to test with the first clients)

| Package | One-time setup | Monthly |
|---|---|---|
| Centralized dispatch (web/desktop) | $800 | $8 per vehicle, minimum $120 |
| Marketplace (web/desktop) | $1,500 | $12 per vehicle, minimum $200 |
| Hybrid (web/desktop) | $2,000 | $15 per vehicle, minimum $250 |
| Mobile apps add-on (branded rider + driver apps, iOS and Android) | $2,000 per brand | +$4 per vehicle, minimum $100 |

### Terms and add-ons

- **Setup covers:** configuration, importing drivers, vehicles and clients, Arabic/English setup, and staff training.
- **At cost:** Google usage above the free amounts, plus SMS/WhatsApp codes (unless the company uses its own Google account).
- **Small fleets:** a pay-per-trip option at $0.10 per completed trip, capped at the package's per-vehicle price.
- **Prepaying a year:** 2 months free.
- **Custom features:** quoted separately.
- Marketplace and hybrid work much better with the mobile driver app (section 15), so offer them with the mobile add-on at a reduced setup fee (for example $1,000 instead of $2,000).

**Why these numbers:** they're below international per-vehicle prices ($25–28) to fit local budgets. The setup fee pays for onboarding in person. Mobile is a separate add-on because store apps need yearly upkeep.

**Example:** a 30-car hybrid company with mobile apps pays $3,000 setup (\$2,000 + $1,000), then 30 × (\$15 + $4) = $570 a month, plus Google usage at cost (about $233 in the example in section 12).

## 14. Potential wins

- Fits how people pay in Lebanon: USD first, LBP for the rest, with change worked out automatically.
- One rate field and one fuel field keep every price up to date.
- Prices come from clear equations, and the company still has the final say.
- The call center, scheduling and arrive-by booking serve customers who phone in or book ahead.
- One product with three packages, so a company can start with dispatch and upgrade later.
- Rider history and cashback build loyalty, and accountants get clean reports in both currencies.
- Flutter code is shared across web, desktop and mobile, and maps in the mobile apps are free.
- Real trip data later replaces the estimated shares (paid km, busy time), so the suggested rates get more accurate.

## 15. Gaps, risks and open decisions

### Gaps and risks

- **Driver dashboard as a website on iPhone:** WebKit engineers have said iOS doesn't keep websites running in the background with the screen off. Push notifications on iPhone only work after the site is added to the Home Screen. This is fine for manual dispatch, but marketplace and hybrid need the mobile driver app.
- **Exchange rate typos:** handled by the 5% check, a confirmation step and the audit log.
- **Cash commission:** drivers can build up debt. Handled by debt limits and weekly settlement.
- **Cashback:** risks of fraud, money owed on unused balances, and amounts lost to rounding.
- **Legal:** accepting and displaying LBP, transport licensing, and privacy of riders' location history.
- **Google costs:** they grow with quotes and matching. Handle with a billing account per company or passing costs on, and use OSRM as a cheaper fallback.
- **Addresses:** handled with pins, notes and saved places. The call center needs map search.
- **Internet or power outages:** fall back to the call center, let drivers confirm by phone, and resync the app afterwards.
- **Multiple companies:** keep each company's data separate, with backups.
- **Arabic and English:** screens need right-to-left layouts.

### Open decisions

- Which mode to build first. Recommended: dispatch, then hybrid.
- For scheduled rides, whether to lock the price at booking or at dispatch, since the rate or fuel price may change overnight.
- Rounding direction for fares and change, and who absorbs the difference.
- Driver share model for each company.
- Who holds the Google billing account.
- Cashback rules, after the study.

## 16. Roadmap

### Phase 1, web/desktop

- Dispatch mode with call center tools.
- Scheduling and arrive-by booking.
- Pricing engine with suggested rates.
- USD/LBP and hybrid payments.
- Accounts and history.
- Roles and audit log.
- Reports.

### Phase 2, mobile

- Rider and driver apps in Flutter.
- Background tracking and push notifications.
- Marketplace and hybrid automation.

### Phase 3, growth

- Cashback.
- Wallet integrations.
- Surge pricing.
- Analytics.

## References

- [Google Maps Platform price list](https://developers.google.com/maps/billing-and-pricing/pricing)
- [Routes API usage and billing](https://developers.google.com/maps/documentation/routes/usage-and-billing)
- [Routes API policies](https://developers.google.com/maps/documentation/routes/policies)
- [Routes API traffic options](https://developers.google.com/maps/documentation/routes/config_trade_offs)
- [Lebanon fuel prices, November 24, 2026](https://en.libnanews.com/fuels-in-lebanon-prices-fall-on-november-24/)
- [USD/LBP rate](https://moneyexchangerate.org/currencyexchange/usd/lbp)
- [2023 decision on dollar pricing](https://www.lbcgroup.tv/news/economy/690020/minister-of-economy-issues-dollar-pricing-decision/en)
- [January 2026 tourism circular](https://www.lbcgroup.tv/news/lebanon-news/901468/tourism-minister-scraps-dollar-pricing-at-tourism-establishments-manda/en)
- [TaxiCaller pricing](https://www.taxicaller.com/us/en/pricing)
- [Taxi software price comparison (includes TaxiDex)](https://stfalcon.com/en/blog/post/taxi-app-development-cost)
- [Apple Developer Program fee](https://developer.apple.com/help/account/membership/program-enrollment/)
