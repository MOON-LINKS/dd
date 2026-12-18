# Lebanon IoT Business Plan
## Product 1: Pharmacy Fridge Monitor  |  Product 2: Elderly SOS Necklace

---

## 0. Summary

- **Product 1:** a small box outside the fridge with a probe inside. It watches fridge temperature and power cuts, and sends alerts, logs and reports to the pharmacist's app.
- **Product 2:** a 4G SOS necklace for elderly people living alone. Children abroad pay in USD, and it's sold through the same pharmacies.
- **Common rule:** narrow customer, real pain, small monthly fee, many clients, no conflict with anyone.

---

# PART A — PHARMACY FRIDGE MONITOR

## A1. Customer and pain
- About 3,398 licensed pharmacies in Lebanon. Chain pharmacies are banned, so each pharmacy has its own owner who decides for themselves.
- Expensive cold medicines are lost during power cuts, often at night when the pharmacy is closed.
- Example values: one box of Dupixent is about LBP 123M (~$1,370); one Lantus SoloStar box is about LBP 5M (~$56).

## A2. Final feature list
| Feature | Status |
|---|---|
| Fridge temperature probe | KEEP (core) |
| Power-cut log | KEEP (must) |
| Smart pattern detection | KEEP (replaces door/leak sensors) |
| Fridge contents + expiry tracker | KEEP |
| One-tap PDF temperature log | KEEP (must) |
| Own "model" that learns each fridge's normal cycle | KEEP (grow into "AI" over time) |
| Room temperature, magnetic door sensors, leak sensor | DROPPED |

### Smart pattern detection (one probe + power log)
| Curve | Power | Likely cause |
|---|---|---|
| Sharp jump, then falls back | On | Door opened or left open |
| Slow steady climb, no recovery | On | Fridge failing |
| Climbs | Off | Power cut |
| No data at all | — | Device offline → alert anyway |

Alert example: "Fridge 2 reached 11°C. At risk: 6 boxes of insulin (~$340)."

## A3. Physical setup
- **Probe inside the fridge** (sealed metal DS18B20 tip on a thin cable, 1–3 m).
- **Box outside**, stuck to the side of the fridge (board, battery, SIM, status light, buzzer).
- The cable passes through the door's rubber seal; the door still closes.
- Why the box stays outside: condensation, battery can't handle the cold, metal walls block WiFi/4G.

### Protections
1. Seal where the cable meets the probe tip (heat-shrink or silicone).
2. Drip loop (U-shape in the cable before the box).
3. Sealed IP65 case + rubber grommet on the cable entry.
4. Conformal coating spray on the board.
5. Keep away from the defrost tray and compressor vents.

### Installation (5 minutes)
1. Stick the box on the fridge side near the door hinge.
2. Run the cable through the door gap with a drip loop.
3. Clip the probe on the middle shelf next to the medicines, not on the back wall.
4. Close the door and check the seal.

## A4. Hardware and parts cost (per unit, estimates)
| Part | Price |
|---|---|
| ESP32-S3 + A7670E board (WiFi + 4G, SMS, calls) | $20.80–23.60 (Alibaba, min. order 5) |
| DS18B20 waterproof probe | ~$3.50 each, or 5 for $9.49 |
| UPS board (battery backup, no gap) | ~$1.68 |
| 18650 battery | ~$3–5 (estimate) |
| Buzzer, wall adapter, wiring | ~$4–6 (estimate) |
| Case: IP65 box (~$1) or IoT case with logo ($4.20–4.90) | $1–5 |
| **Total parts** | **~$35–45** |

- No power bank: power banks switch off at low current, hide power cuts, and cost more ($13–32 for router mini UPS units).
- Prototypes: buy in Lebanon (e.g. dynamic.me, ESP32-C3 from $3.50, Aramex delivery $4).
- Batches: AliExpress / LCSC / Alibaba in one combined shipment.

## A5. Connectivity
- WiFi first, 4G backup (the same board does both).
- **Store and resend:** readings are saved on the device and uploaded when the connection returns → no gaps in the PDF log.
- **Heartbeat:** the server alerts the pharmacist if the device goes silent for ~20 minutes.
- Local buzzer + Bluetooth backup (the phone pulls readings directly).
- Note: mobile networks in Lebanon also go down; Alfa/Touch "Data National Roaming" helps at 110 stations.
- Send in batches every ~15 minutes → only a few MB per month.

### SIM options
| Option | Cost / requirement | When |
|---|---|---|
| Prepaid Alfa/Touch line per device | Alfa 1 GB = $3.50/month before VAT; Touch postpaid data SIM $6 | Pilot, no company needed |
| Alfa M2M SIM | $8 activation (1–99 SIMs), company bank letter | After registering |
| Touch M2M SIM | Min. 10 SIMs, commercial register | After registering |
| Global IoT SIM (1NCE, Hologram) | 1NCE: 500 MB over 10 years, business customers only | Later |

- You own the lines and top them up; the cost is built into the subscription.

## A6. Server architecture
1. Device → WiFi/4G → **MQTT broker** (free, open-source).
2. **Server logic:** rules + your own model + heartbeat check.
3. **Database:** temperatures, power cuts, fridge contents.
4. **Alerts:** app notification + SMS.
5. **Pharmacist app:** live view, expiry list, PDF log.
6. **Admin dashboard (you):** all devices, statistics.
7. **Back to device:** settings and firmware updates remotely.
8. **Pairing:** each box has an ID, a secret key and a QR sticker; the pharmacist scans it in the app.
9. One small cloud server covers the first few hundred devices.

## A7. Building stages
| Stage | Inside | Case | Time per unit |
|---|---|---|---|
| Pilot (5–10) | Ready modules + wiring | Ready IoT case with logo | 30–60 min |
| Batch (50–300) | Custom board made by JLCPCB (setup fee from $8) | Ready case or 3D print (JLC3DP, 3D Factory Lb, Berytech Fab Lab) | ~10 min |
| 1,000+ | Factory does everything | Injection mold (~$4,000–10,000) | Receive and test |

### Desk assembly line
1. Board into the case; plug in the battery and probe.
2. Insert the SIM; load the firmware over USB.
3. Calibrate in ice water (0°C) next to a reference thermometer → **calibration certificate PDF** per device.
4. 24-hour test on a real fridge.
5. Close the case, add the QR/serial sticker, box it.

### Professional details
- Logo, one status light (green/red), buzzer hole, QR + serial on the back.
- Thin flat cable section at the door, probe clip, tape/magnet mount.
- Branded USB-C adapter, printed box, Arabic/English quick-start card.

## A8. Pricing
| Plan | One-time | Per year |
|---|---|---|
| Basic (WiFi only) | $100 | $96 |
| Plus (WiFi + 4G backup) | $100 | $132–144 |

- Unit cost ~$50–60 landed (estimate) → the $100 covers device + install.
- Free replacement if a unit fails, included in the yearly fee.
- Offer monthly and yearly billing.

## A9. Import costs (Lebanon)
- VAT 11% on goods + shipping + duty.
- Extra 3% customs fee.
- Electronics duty: sources disagree (0–5% vs 20–25%).
- Plan for **+15–40%** on top of price + shipping.

## A10. Validation steps
1. Visit 10 pharmacies. Never "mystery-shop" or embarrass anyone.
2. Ask: What happens to the fridge in a night power cut? Have you thrown out insulin or vaccines? Would you pay $5–8/month for a phone alert?
3. If 3+ say yes → build 5 units → free 30-day pilot.
4. Convert the pilot pharmacies to paid plans.

---

# PART B — ELDERLY SOS NECKLACE

## B1. Why
- Lebanon has the highest share of older people among Arab countries (11% of the population).
- UN estimate: for every 8–9 people living in Lebanon, one Lebanese lives abroad.
- 18% of ever-married women aged 65+ were living alone (national survey).
- **Payer:** children abroad, in USD. **Seller:** pharmacies (trusted, seen monthly).

## B2. Device spec (v1)
- IP67 4G pendant (can be worn in the shower).
- SOS = **press and hold 3 seconds** (no fingerprint).
- Fall detection + **no-motion alert** ("Mum hasn't moved in 4 hours").
- GPS + two-way calling through the pendant.
- **Charging dock** (easier than USB-C for elderly users); ~1 week battery (EV07B).
- **No heartbeat on the pendant:** it needs skin contact.
- **Plus model later:** 4G smartwatch with heart rate and blood oxygen (~$38–45), but only 6–18 h battery; sell as wellness, never as "medical".

## B3. What happens on SOS
1. All linked family members get an alert + location at the same time.
2. The pendant calls them one by one until someone answers (two-way voice).
3. Optional: a local responder visits (paid per call-out).

## B4. Family app (QR)
- The first person to scan the QR becomes the admin and invites siblings, neighbors.
- Everyone sees alerts, location, battery, last movement and history.
- The admin sets the calling order.
- **Tech:** point the pendant to your server by SMS command; Eview publishes its protocol; run Traccar (open-source) + build your family app on top.

## B5. Supplier prices
| Tier | Example | Unit price |
|---|---|---|
| Budget | V45 4G pendant | $28 (5–99 pcs), $27 (100–299) |
| Budget | 4G SOS pendant | $25–29 (min. 2) |
| Mid | Eview EV04/EV07B type | ~$52 (min. 2) |
| Mid | Tuya-compatible 4G pendant | ~$68 |
| Premium | Eview 4G SOS pendant | ~$90 (min. 10) |

- Landed in Lebanon (estimate): budget ~$35–45, mid ~$62–75 (+ IMEI registration cost).
- Monthly line per pendant: **Alfa Prime $7/month** before VAT (3.5 GB, 120 min, 120 SMS); it needs voice, not just data.

## B6. Pricing (estimate, to test)
| | Budget model | Mid model |
|---|---|---|
| One-time | ~$99 | ~$129–149 |
| Monthly | ~$15 | ~$15 |
| You keep per month | ~$8 | ~$8 |
| Pharmacy commission per sale | $10–20 | $10–20 |

## B7. Pharmacy channel
- Commission per activated subscription (no stock for the pharmacy to buy).
- Pharmacies using the fridge monitor get a bigger commission or a discount on their plan.
- Counter stand: 1 demo pendant + a QR code for families.

## B8. Critical checks before bulk orders
1. **IMEI:** Lebanon has blocked devices not imported through official channels. Ask a customs broker how to register the pendant IMEIs.
2. **Sample test (2–3 suppliers, e.g. V45 + EV07B) with an Alfa SIM:**
   - SOS calls your phone with clear two-way voice?
   - Fall detection triggers when dropped on a pillow?
   - Real battery life in days?
   - Can it point to your own server by SMS?
3. Order the model that passes all four.

---

# PART C — PAYMENTS AND COMPANY
- Local clients: cash, Whish, OMT.
- Diaspora clients (cards from abroad): Stripe doesn't support Lebanese businesses → plan a foreign entity (e.g. UAE free zone) later; get tax/legal advice.
- Starting unregistered: fine for testing. Limits: no M2M SIMs, no official invoices, personal liability for installed hardware. Register after the first ~5 paying customers. (Not legal advice.)

---

# PART D — NEXT NICHES
1. **Food freezers** (butchers, sweets, ice cream, minimarkets): same box, freezer alarm levels.
2. **Poultry farms:** ~2,000 farms; birds die within hours when fans stop. Air probe + humidity + phone-call alarm. Higher price.
3. **Home guardian kit** (empty homes and chalets, owners abroad): door/window + motion sensors, leak sensor + auto shut-off valve, power/fridge check, **NFC caretaker check-in tag**. Sell via real estate agents and chalet managers.

---

# PART E — ROADMAP
| When | Fridge monitor | SOS necklace |
|---|---|---|
| Weeks 1–2 | Visit 10 pharmacies | Order 2–3 pendant samples; ask a customs broker about IMEI |
| Weeks 3–6 | Build 5 units; server + app MVP | Test samples; set up Traccar + family app |
| Weeks 7–10 | Free 30-day pilot in 5 pharmacies | Pilot with 5 families (children abroad) |
| Months 3–4 | First paid plans | Launch the pharmacy commission program |
| Months 5–6 | Factory boards + logo cases | Bulk order of the chosen pendant |
| Month 6+ | Next niche (freezers / poultry) | Home guardian kit for the same families |

---

# RISKS CHECKLIST
- [ ] Network outages → store-and-resend + heartbeat + buzzer
- [ ] IMEI blocking → register via a customs broker
- [ ] Moisture in the fridge → probe inside only, box outside, sealed
- [ ] Liability → licensed electrician where wiring is touched; no "medical" claims
- [ ] Payments from abroad → foreign entity before scaling the diaspora product
- [ ] Cash flow → yearly plans + one-time setup fees

---

## Sources
- Pharmacies in Lebanon (OPL records): https://pmc.ncbi.nlm.nih.gov/articles/PMC9703420
- MoPH drug price list: https://www.moph.gov.lb/en/Drugs/index/3/20084/page:72/sort:Drug.form/direction:asc
- ESP32-S3 + A7670E board: https://electronics.alibaba.com/product/a7670e-pcie
- ESP32 local price (dynamic.me): https://dynamic.me/esp32-c3-mini-development-board
- UPS module 18650: https://www.ebay.com/itm/203199357809
- Power bank auto shut-off: https://0110.be/posts/Powering_low_current_electronics_projects_with_power_banks
- Mini UPS prices Lebanon: https://ayoubcomputers.com/ups
- Lebanon customs and VAT: https://www.aramex.com/us/en/support/customs-clearance/country-search-results?country=LB
- Extra 3% customs fee: https://iamovers.org/country-guide/lebanon/
- Electronics duty estimate: https://www.stackry.com/duties-and-taxes/lebanon
- Alfa prepaid data: https://www.alfa.com.lb/en/prepaid/services/mb
- Alfa Prime plan: https://www.alfa.com.lb/en/postpaid/plans
- Alfa M2M: https://www.alfa.com.lb/en/business/machine-to-machine
- Touch M2M: https://www.touch.com.lb/autoforms/portal/touch/business/m2m/overview
- 1NCE IoT SIM: https://1nce.com/en-eu/1nce-connect/features/global-coverage
- Data National Roaming: https://smex.org/?p=36549
- Telecom outages in Lebanon: https://today.lorientlejour.com/article/1421871/alfa-reports-slowed-network-1.html
- JLCPCB assembly: https://jlcpcb.com/help/article/PCB-Assembly-FAQs
- JLC3DP 3D printing: https://jlc3dp.com/
- IoT case with logo: https://www.alibaba.com/product-introduction/IOT-smart-home-plastic-enclosures-szomk_1600567781230.html
- Injection mold cost: https://dev.to/china-sourcing-agents/injection-mold-tooling-costs-for-electronics-enclosures-16dl
- Older people in Lebanon (ILO): https://www.ilo.org/resource/news/older-people-lebanon-face-desperate-circumstances-due-lack-basic-social
- Lebanese abroad (UN estimate): https://pulitzercenter.org/node/38225
- Older women living alone: https://pmc.ncbi.nlm.nih.gov/articles/PMC4863646
- V45 pendant price: https://www.alibaba.com/product-introduction/4G-GPS-tracking-pendant-with-SOS_62524008261.html
- Eview-type pendant prices: https://electronics.alibaba.com/product/gps-panic-button-bracelet
- Eview pendant prices: https://electronics.alibaba.com/product/emergency-button-for-seniors
- Eview brochure (battery): https://accessabilitiesexpo.com/wp-content/uploads/2026/06/Eview-Brochure.pdf
- Eview to your own server: https://flespi.com/blog/eview-device-data-via-api
- Elderly smartwatch prices: https://electronics.alibaba.com/product/fall-detection-smartwatch
- IMEI blocking in Lebanon: https://www.executive-magazine.com/?p=17612
- Stripe/PayPal in Lebanon: https://omarhalabi.com/accept-online-payments-lebanon/
- Poultry farms in Lebanon: https://energsustainsoc.biomedcentral.com/articles/10.1186/s13705-023-00437-w
- Home burglaries (ISF): https://isf.gov.lb/news/the-information-division-arrested-a-gang-of-two-people-who-were-stealing-from-inside-homes-in-the-al-kharroub-region-after-confirming-that-the-residents-were-not-present