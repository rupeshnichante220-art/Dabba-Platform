# Dabba: Stakeholder Clarification Document

**Status:** DRAFT for internal review. Not yet sent to stakeholders.
**Source:** Discovery call transcript (Aniruddha, Rahul, Mitul, Shatakshi, Vandith) and the earlier structured analysis. Timestamps [mm:ss] refer to that transcript.
**Purpose:** List the gaps that must be closed before design and implementation. This document does not make decisions. Options are listed for discussion only, and none is recommended.

## How to read this document

**Priority**
- **Blocking:** must be answered before implementation starts, because it changes scope, data model or core flows.
- **Important:** should be answered before implementation, because it affects a feature's design or rework risk.
- **Optional:** can be answered later without blocking build.

**Suggested owner.** Questions are routed to the speaker who raised or owns the topic. Owners are inferred from the call, so please redirect where wrong.
- Aniruddha: business and product
- Rahul: operations and cooks
- Mitul: delivery and logistics
- Shatakshi: finance

**Item layout.** Each item gives Reference, Gap, Why it matters, Impact if unclear, Question, and Options. Options are marked "none discussed" where nobody raised any.

**Transcript caveat.** The transcript is auto-generated, and several words are probably mis-transcribed (commission, allergies, Jain, riders, pause, lunch). Please confirm the interpretations in section 15 of the earlier analysis.

---

# Part A. Missing business requirements

### A1. Release scope, timeline and budget — BLOCKING — Owner: Aniruddha
- **Reference:** "So app for customer, for cook, for rider, and one for Rahul's team. Can we get it by…" [04:37]. The sentence was cut off.
- **Gap:** The target date, budget and the first-release scope are unknown. Four apps are requested, and nothing says which features must be in the launch version.
- **Why it matters:** Scope and sequencing cannot be planned without a date and a priority order.
- **Impact if unclear:** Wrong delivery plan, scope disputes, missed launch.
- **Question:** What is the target launch date, and is there a fixed budget? If all four apps cannot be ready by then, which capabilities must exist on day one?
- **Options:** none discussed. Possible axes: all four apps at launch, or a subset; ops tooling first or last; some flows handled manually at launch.

### A2. Subscription plans and pricing structure — BLOCKING — Owner: Aniruddha
- **Reference:** "subscribe, monthly, money comes in advance" [00:44]. "They can change their prices" [02:27].
- **Gap:** No description of what a subscription consists of. Open points: price per meal or per month, plan variants, meal types, how many days per month, what is included.
- **Why it matters:** The pricing model drives billing, refunds, payouts and commission.
- **Impact if unclear:** Billing and reconciliation logic cannot be designed, and rework is likely in payments.
- **Question:** How is the monthly price computed for a customer, and what plan variants exist, if any?
- **Options:** none discussed. Possible shapes include a flat monthly price, price per meal times working days, or tiered plans.

### A3. Subscription lifecycle (renewal, cancellation, mid-month start, termination) — BLOCKING — Owner: Aniruddha
- **Reference:** "monthly, money comes in advance" [00:44].
- **Gap:** Not stated: how the month is defined (calendar or rolling), whether it auto-renews, how mid-month joins are priced, whether a customer can cancel and get a refund, and what happens to unused balance.
- **Why it matters:** This is the backbone of the money flow.
- **Impact if unclear:** Disputes over unused or prepaid balance, and finance errors.
- **Question:** What is the full life of a subscription: start, renew, pause, cancel, expire? What happens to unused prepaid balance at each point?
- **Options:** none discussed.

### A4. Commission model — BLOCKING — Owner: Aniruddha, Shatakshi
- **Reference:** "commission on every meal" [03:21] (transcribed as "permission").
- **Gap:** Rate, fixed amount or percentage, who pays it (deducted from the cook or added to the customer price), and whether it applies to skipped meals, compensated meals, trial meals and replacement meals.
- **Why it matters:** Commission determines revenue, cook payout and reconciliation.
- **Impact if unclear:** Wrong payout, finance disputes, and cooks who object.
- **Question:** How is the commission calculated, and in which situations is it charged or waived?
- **Options:** none discussed.

### A5. Taxes and invoicing — BLOCKING — Owner: Shatakshi
- **Reference:** "books have to tally at month end. Every rupee" [04:17].
- **Gap:** Nothing about GST or other tax treatment, tax invoices, or who invoices the customer (the platform or the cook) for food that cooks sell.
- **Why it matters:** The tax and legal structure determines what must be recorded per transaction.
- **Impact if unclear:** Wrong data model for money, and compliance exposure.
- **Question:** What taxes apply to meal sales and commission, and who issues the customer invoice? Is there any accountant or legal input available?
- **Options:** none discussed.

### A6. Service area and cook discovery rules — IMPORTANT — Owner: Aniruddha
- **Reference:** "they find a cook near buy" [00:44] (probably "nearby").
- **Gap:** Distance or area rules, which cities at launch, whether customers choose their cook or are assigned one, and whether one subscriber can use several cooks.
- **Why it matters:** This changes search, matching, delivery routing and cook load.
- **Impact if unclear:** Wrong matching logic and uneven loads.
- **Question:** How is "nearby" defined, and who decides which cook serves a customer?
- **Options:** none discussed. Possibilities include customer chooses, platform assigns, or a mix.

### A7. Meal offering model — IMPORTANT — Owner: Aniruddha, Rahul
- **Reference:** "cook puts the menu for the week" [01:51]. "guaranteed lunch" [02:04].
- **Gap:** Whether only lunch is offered, whether customers choose from the week's menu or receive what the cook makes, portions, and the delivery window.
- **Why it matters:** It determines the daily order flow and what a skip means.
- **Impact if unclear:** Misaligned order and menu models.
- **Question:** Is the offering lunch only? Does the customer pick a dish each day, or does the cook decide?
- **Options:** none discussed.

### A8. Cook and rider onboarding, vetting and compliance — IMPORTANT — Owner: Rahul, Mitul
- **Reference:** Cooks and riders are discussed, but nobody describes onboarding.
- **Gap:** Verification, quality or hygiene standards, any food-safety registration or licensing, and rider engagement terms.
- **Why it matters:** Quality, safety and legal exposure.
- **Impact if unclear:** Inconsistent quality, legal risk, and no onboarding screens in the app.
- **Question:** What checks and approvals apply before a cook or rider goes live? Are there any food-safety licensing or registration requirements to consider?
- **Options:** none discussed.

### A9. Rider engagement and pay — IMPORTANT — Owner: Mitul
- **Reference:** "riders pick up from multiple kitchens and drop before lunch" [02:44].
- **Gap:** How riders are paid, rider shifts and capacity, route assignment, and delivery time windows.
- **Impact if unclear:** Delivery planning and cost assumptions are missing.
- **Question:** How are riders engaged and paid, and who decides routes and pickup order?
- **Options:** none discussed.

### A10. Customer support and dispute channel — IMPORTANT — Owner: Rahul
- **Reference:** "all what's up groups" [04:08]. Compensation claims [03:36].
- **Gap:** How customers raise issues and how disputes are resolved.
- **Impact if unclear:** Ops stays on WhatsApp, and the problem the project is meant to solve remains.
- **Question:** Through which channel do customers raise problems, and who resolves them?
- **Options:** none discussed. Possibilities include in-app tickets, chat, phone, or a mix.

### A11. Reporting and dashboards — IMPORTANT — Owner: Rahul, Shatakshi
- **Reference:** "know about a problem before the customer calls us" [04:08]. "Books have to tally" [04:17].
- **Gap:** The required reports, the alerts, and who needs which view.
- **Impact if unclear:** The ops app and finance views will be guesses.
- **Question:** Which problems should trigger an alert, and which reports does each role need daily, weekly and monthly?
- **Options:** none discussed.

### A12. Languages and platforms — OPTIONAL — Owner: Aniruddha
- **Gap:** Languages for each app, and device platforms (Android, iOS, web).
- **Question:** Which languages and device platforms must each app support at launch?

---

# Part B. Ambiguous statements

### B1. "In time" cut-off — BLOCKING — Owner: Rahul, Aniruddha
- **Reference:** "as long as they tell us in time" [00:44]. "in time matters because the cooks go to the market early" [01:06].
- **Gap:** No actual time or rule. Does the cut-off depend on the cook's shopping schedule, a fixed time the day before, or something per cook?
- **Why it matters:** It is the central rule for skip, pause and redirect.
- **Impact if unclear:** Wrong blocking logic, food waste, and customer anger.
- **Question:** By what time, relative to delivery, must a customer notify us? Is it the same for every cook and every action?
- **Options:** none discussed. Possible shapes include a global fixed time, a per-cook cut-off, or different cut-offs per action.

### B2. Definition of "working day" — BLOCKING — Owner: Aniruddha
- **Reference:** "guaranteed lunch every working day" [02:04].
- **Gap:** Which days count (Mon–Fri or Mon–Sat), which public holidays are excluded, and whose calendar applies (the customer's office, the cook's, or the platform's).
- **Impact if unclear:** Wrong billing days, and the guarantee can't be measured.
- **Question:** How is a working day defined, and who maintains the holiday calendar?
- **Options:** none discussed.

### B3. Shared subscriptions — IMPORTANT — Owner: Aniruddha
- **Reference:** "flat mates take one subscription together many times, or a family" [01:48] (garbled).
- **Gap:** Unclear whether this means several people sharing one subscription, one person ordering multiple portions, or both. Who is the account holder, how are meals split, and are dietary needs per person?
- **Question:** What does a shared subscription look like in practice? Who pays, who receives, and can members have different diets and skip separately?
- **Options:** none discussed.

### B4. "Redirect to my other office" — IMPORTANT — Owner: Aniruddha, Mitul
- **Reference:** "today send it to my other office" [00:44].
- **Gap:** Whether this is a saved list of addresses or any address, one-day or ongoing, and whether it must be inside the cook's service area.
- **Question:** What limits apply to redirecting, such as number of saved addresses, distance, and notice time?
- **Options:** none discussed.

### B5. "System should just handle" cook failure — BLOCKING — Owner: Rahul, Aniruddha
- **Reference:** "the system should just handle" [02:27]. Previously manual calls [02:14].
- **Gap:** No rule for finding a substitute: who is eligible, whether the cook gets paid, what happens to the original cook's cost, and whether the customer is told or can refuse.
- **Impact if unclear:** The core promise can't be automated.
- **Question:** When a cook cannot cook, what exactly should happen, in order, and what does the customer see?
- **Options:** none discussed. Possible axes: automatic substitute versus ops approval; same-cuisine versus any; customer consent versus none.

### B6. "Fairly" compensated — BLOCKING — Owner: Aniruddha
- **Reference:** "compensated, fairly. And whoever did the mistake should bear the cost" [03:36, 03:53].
- **Gap:** Amounts, forms (credit, refund, free meal), definitions of "late", "wrong" and "not there", and who decides fault.
- **Why it matters:** Rider and kitchen will each blame the other [03:49]. Without a rule, every case needs a human.
- **Impact if unclear:** Inconsistent payouts, disputes, and finance mismatches.
- **Question:** What are the compensation amounts and forms for each failure type, and how is fault decided when it is unclear?
- **Options:** none discussed. Possible axes: fixed schedule versus case by case; shared cost when fault is unclear; platform absorbs.

### B7. Dietary labels — IMPORTANT — Owner: Rahul
- **Reference:** "some have energies, like peanut and all. Some are Jain, no onion no garlic" [01:29] (garbled).
- **Gap:** The list of allergens and diets to support, whether cooks declare them per dish or per kitchen, and whether this is informational or enforced.
- **Question:** Which allergies and diets must be captured, and does the system need to block mismatches or only show a label?
- **Options:** none discussed.

### B8. "Know about a problem before the customer calls" — IMPORTANT — Owner: Rahul
- **Reference:** [04:08].
- **Gap:** What counts as a problem, and what thresholds or signals trigger an alert.
- **Question:** List the top problems your team would want to be alerted on, and how fast.
- **Options:** none discussed.

### B9. Referral "reward" — OPTIONAL — Owner: Aniruddha
- **Reference:** "something, like a reward, we haven't decided" [03:21].
- **Question:** Is referral in the first release, and what is the reward?

---

# Part C. Conflicting requirements and tensions

### C1. Strict versus lenient notice cut-off, and who pays for wasted food — BLOCKING — Owner: Aniruddha, Rahul
- **Reference:** Rahul [01:06] versus Aniruddha [01:09]. "Then who pays for the sabzi?" [01:17] was never answered.
- **Gap:** A late cancellation (fever example) either wastes groceries or breaks "pay only for what you get."
- **Question:** If a customer cancels after the cut-off, what happens to the customer's charge and to the cook's cost?
- **Options:** the customer pays (or partly pays); the cook absorbs; the platform absorbs; exceptions for specific reasons.

### C2. "Pay only for what you actually get" versus advance payment — BLOCKING — Owner: Aniruddha, Shatakshi
- **Reference:** [01:19] versus [00:44].
- **Gap:** Money is collected before meals are delivered, and skipped or failed meals must be returned somehow.
- **Question:** How does the customer get value back for a skipped, paused or failed meal?
- **Options:** credit carried forward; refund to source; deduction from the next month. Each affects finance differently.

### C3. Guarantee versus cook capacity cap — BLOCKING — Owner: Aniruddha, Rahul
- **Reference:** "guaranteed lunch every working day" [02:04] versus "we should never push more than that" [01:51].
- **Gap:** Substitutes also have limits. If every cook is near capacity, the guarantee cannot hold.
- **Question:** Is the guarantee absolute? What happens on a day when no substitute has spare capacity?
- **Options:** keep spare capacity; a buffer pool of cooks; fall back to refund or compensation; define the guarantee as best-effort. The business must choose.

### C4. Launch scale: 15 cooks / 2,000 subscribers versus "fifty" — BLOCKING — Owner: Aniruddha, Rahul
- **Reference:** [04:33–04:37].
- **Gap:** "Fifty" was not explained, and Aniruddha's reply doesn't resolve it. 2,000 subscribers across 15 cooks is also a very large per-cook volume for home cooks **[my observation, to confirm]**.
- **Question:** What are the launch numbers for cooks, subscribers, daily meals and riders, and what does "fifty" refer to?
- **Options:** none discussed.

### C5. Cook-set prices versus platform control — IMPORTANT — Owner: Aniruddha, Shatakshi
- **Reference:** "they can change their prices… we are not going to control" [02:27] versus fixed monthly prepaid subscription [00:44] and commission [03:21].
- **Gap:** If a cook changes a price mid-month, what happens to prepaid subscribers, and does the platform set limits?
- **Question:** When can a cook's price change take effect, and for whom?
- **Options:** applies only to new subscriptions; applies at next renewal; immediate for all; limits or notice period.

### C6. Ratings versus new-cook opportunity — IMPORTANT — Owner: Aniruddha
- **Reference:** [03:53].
- **Gap:** The ranking approach is missing. Rating-based ranking disadvantages new cooks.
- **Question:** How should order allocation or visibility balance quality and fairness to new cooks?
- **Options:** none discussed. Possible approaches: boosts for new cooks for a period; rotation; customer-chosen versus platform-assigned.

### C7. Free trial versus cook capacity and payout — IMPORTANT — Owner: Aniruddha, Rahul, Shatakshi
- **Reference:** free trial for new customers [03:21].
- **Gap:** Who pays the cook for trial meals, and do trial meals use capacity?
- **Question:** Who funds trial meals, and how do they count against capacity and commission?
- **Options:** platform funds; cook funds; shared.

---

# Part D. Missing validation rules

### D1. Free-trial eligibility — BLOCKING — Owner: Aniruddha
- **Reference:** "one guy did the free trial four times" [03:33]. "That should not happen" [03:36].
- **Gap:** What identifies the same person (phone, email, address, payment instrument, device), and trial length, size and conditions.
- **Question:** What defines "same customer" for trial, and how strict should it be?
- **Options:** none discussed. Possible identifiers: phone number, payment instrument, address, ID verification. More checks bring more friction.

### D2. Capacity validation — BLOCKING — Owner: Rahul
- **Reference:** [01:51].
- **Gap:** Is capacity per day, per meal or per week? Can a cook change it, and what if she lowers it below current subscribers? Does a skipped meal free capacity?
- **Question:** How is capacity expressed, and what happens when it is reduced or reached?
- **Options:** none discussed.

### D3. Allergy and diet safety checks — BLOCKING — Owner: Rahul, Aniruddha
- **Reference:** [01:29].
- **Gap:** There is a safety and liability issue if a customer with a peanut allergy is matched to a dish with peanuts. No rule says who is responsible for the accuracy of declarations.
- **Question:** Who is responsible for declared ingredients, and what must the system enforce?
- **Options:** none discussed.

### D4. Skip, pause and redirect limits — IMPORTANT — Owner: Aniruddha
- **Reference:** [00:44].
- **Gap:** Maximum days, pause start and end rules, past dates, overlapping requests, and limits per month.
- **Question:** What limits apply to skip, pause and redirect?
- **Options:** none discussed.

### D5. Menu rules — IMPORTANT — Owner: Rahul
- **Reference:** [01:51].
- **Gap:** The deadline to publish the weekly menu, whether a menu can change after customers have seen it, and what happens if no menu is published.
- **Question:** When must menus be set, and can they change later?
- **Options:** none discussed.

### D6. Delivery confirmation proof — IMPORTANT — Owner: Mitul
- **Reference:** "rider doesn't know if it got marked or not" [03:12].
- **Gap:** What counts as delivered: a tap, a photo, an OTP, or a customer confirmation.
- **Question:** What evidence of delivery is required?
- **Options:** rider tap only; photo; OTP or code; customer confirmation.

### D7. Compensation claim validation — IMPORTANT — Owner: Aniruddha
- **Gap:** The claim window, evidence (photo), and limits per customer.
- **Question:** What rules apply to compensation claims?

### D8. Box return rules — IMPORTANT — Owner: Mitul
- **Reference:** "boxes have to come back, we are losing so many boxes" [02:44].
- **Gap:** When a box is "returned", who is liable for a lost box, the deposit or charge, and how boxes are identified.
- **Question:** How should box ownership and return be tracked, and what happens when one is lost?
- **Options:** none discussed. Possibilities: deposit; fee on loss; no charge but tracking.

### D9. Rating rules — OPTIONAL — Owner: Aniruddha
- **Gap:** Who can rate whom (customer to cook, to rider, cook to customer), one rating per delivery, and edit windows.

### D10. Referral rules — OPTIONAL — Owner: Aniruddha
- **Gap:** Eligibility, fraud limits, and when the reward is granted.

---

# Part E. Missing user scenarios

### E1. Planned cook unavailability (festival, holiday) — IMPORTANT — Owner: Rahul
- **Reference:** "sick, gas cylinder finished, some festival" [02:14].
- **Gap:** A known absence in advance is different from a same-day failure. How far ahead must cooks tell us?
- **Question:** How should planned absences be declared and handled?

### E2. Cook leaves the platform with active subscribers — IMPORTANT — Owner: Rahul
- **Gap:** What happens to prepaid subscriptions and unpaid payouts.
- **Question:** What is the process when a cook stops?

### E3. Customer changes address or office permanently — IMPORTANT — Owner: Aniruddha
- **Gap:** The service area may differ, which could end the cook match.
- **Question:** What happens if the new address is outside the cook's area?

### E4. Delivery handover at restricted offices — BLOCKING — Owner: Mitul
- **Reference:** "some offices don't allow riders past reception" [02:44].
- **Gap:** Where is the meal handed over, who receives it, and what if nobody collects it?
- **Why it matters:** This changes the delivery app flow and the proof of delivery.
- **Question:** For offices that block riders, what is the handover procedure, and how many such offices are there?
- **Options:** none discussed. Possibilities: reception drop; customer comes down; locker or designated point.

### E5. Customer unreachable or absent at delivery — IMPORTANT — Owner: Mitul
- **Gap:** Wait time, retry, and what happens to the food and the charge.
- **Question:** What should riders do when the customer cannot be found?

### E6. Rider unavailable or late — IMPORTANT — Owner: Mitul
- **Gap:** Backup riders, reassignment and escalation.
- **Question:** What happens when a rider cannot do a route?

### E7. Trial customer converts to paid — IMPORTANT — Owner: Aniruddha
- **Gap:** How trial ends, and how conversion and payment happen.

### E8. Ops overrides — IMPORTANT — Owner: Rahul
- **Gap:** Whether ops can reassign cooks, issue credits, or edit orders, and with what approval.
- **Question:** Which manual actions must ops have in the system?

### E9. Cook payout disputes — IMPORTANT — Owner: Shatakshi
- **Gap:** Holds, adjustments and disputes in the weekly payout.
- **Question:** How are disputed payouts handled?

### E10. Multi-kitchen route batching — OPTIONAL — Owner: Mitul
- **Reference:** "riders pick up from multiple kitchens" [02:44].
- **Gap:** Who plans routes and pickup order.

### E11. Account closure and offboarding — OPTIONAL — Owner: Aniruddha
- **Gap:** Customer and cook exit processes.

---

# Part F. Missing error-handling scenarios

### F1. Rider app with no network — BLOCKING — Owner: Mitul
- **Reference:** "in the IT park basement there is no network, the app just hangs" [03:12]. "Rider doesn't know if it got marked or not."
- **Gap:** What should happen offline, how actions sync later, and how conflicts are handled if ops or the customer changed something in the meantime.
- **Impact if unclear:** Lost or duplicate delivery marks and disputes.
- **Question:** What must a rider be able to do offline, and what should the rider see to know an action was recorded?
- **Options:** none discussed. Possibilities: queue actions and sync later; show pending versus confirmed status; limited offline features.

### F2. Payment failures — BLOCKING — Owner: Shatakshi
- **Gap:** Failed charge, double charge, payment taken but subscription not created, and refund failures.
- **Question:** What should happen in each payment failure case, and who reconciles it?

### F3. Wrong or unsafe food incident — BLOCKING — Owner: Rahul, Aniruddha
- **Reference:** "food is late or wrong or not there" [03:36].
- **Gap:** An allergen incident or food-safety complaint has no defined handling, escalation, or cook suspension.
- **Question:** What is the process for a serious food-safety complaint?

### F4. Delivered-but-disputed — IMPORTANT — Owner: Mitul, Aniruddha
- **Gap:** The rider marked delivered, but the customer says it never arrived.
- **Question:** How is this settled, and by whom?

### F5. Notification not seen or failing — IMPORTANT — Owner: Rahul
- **Gap:** If a cook doesn't see an order change, or a customer doesn't get a notice. Cooks need early warning [01:06].
- **Question:** What should happen when a cook or customer does not acknowledge, and which messages are critical?

### F6. Lost or damaged boxes — IMPORTANT — Owner: Mitul
- **Gap:** See D8.

### F7. Reconciliation mismatch and corrections — IMPORTANT — Owner: Shatakshi
- **Reference:** "last month I was off by, I don't even want to say" [04:17].
- **Gap:** How errors are corrected, with what approvals and audit trail.
- **Question:** How should adjustments and corrections be recorded?

### F8. System downtime around delivery time — IMPORTANT — Owner: Rahul
- **Gap:** The fallback if the apps are unavailable in the morning.
- **Question:** What is the manual fallback?

### F9. Conflicting or duplicate customer actions — OPTIONAL — Owner: Aniruddha
- **Gap:** Skip plus pause, double taps, repeated requests.
- **Question:** Which action wins in conflicts?

---

# Part G. Missing security and privacy requirements

### G1. Authentication and accounts — IMPORTANT — Owner: Aniruddha
- **Gap:** Sign-in method per app (phone OTP, email), and account recovery.
- **Question:** How do customers, cooks, riders and ops sign in?

### G2. Role-based access for ops and finance — IMPORTANT — Owner: Rahul, Shatakshi
- **Gap:** Who can see and change what, who can issue refunds, and whether a second person must approve large amounts.
- **Question:** What should each internal role be able to do?

### G3. Personal and health-related data — IMPORTANT — Owner: Aniruddha
- **Reference:** addresses, offices, allergies [01:29].
- **Gap:** Consent, retention, deletion, and the applicable data protection law (for example India's DPDP Act, to be confirmed with legal).
- **Question:** What privacy and retention rules apply, and has legal reviewed them?

### G4. Payment data security — IMPORTANT — Owner: Shatakshi
- **Gap:** Whether card or UPI data would touch our system, or only a gateway.
- **Question:** Which payment methods are in scope, and who is responsible for payment compliance?

### G5. Identity verification of cooks and riders — IMPORTANT — Owner: Rahul, Mitul
- **Gap:** See A8.

### G6. Fraud and abuse — IMPORTANT — Owner: Aniruddha
- **Reference:** repeated free trial [03:33].
- **Gap:** Fake compensation claims, collusion between cooks and riders, and fake ratings.
- **Question:** Which abuse cases worry you most?

### G7. Audit trail — IMPORTANT — Owner: Shatakshi
- **Gap:** Which actions must be logged (money, overrides, refunds, price changes), and for how long.

### G8. What each party can see about the others — IMPORTANT — Owner: Aniruddha
- **Gap:** Whether cooks see customer addresses and phones, and whether customers see cook addresses.
- **Question:** What personal details are shared between parties?

---

# Part H. Missing performance and scalability expectations

### H1. Peak load windows — IMPORTANT — Owner: Rahul
- **Gap:** Busiest times (cut-off times, pre-lunch delivery) and expected concurrent users.
- **Question:** When do you expect the highest traffic?

### H2. Growth plan after launch — OPTIONAL — Owner: Aniruddha
- **Gap:** Expected growth in cooks, subscribers and cities over the first year.

### H3. Availability expectation — IMPORTANT — Owner: Rahul
- **Gap:** Acceptable downtime, especially before lunch.
- **Question:** What is the maximum tolerable outage and when?

### H4. Real-time versus delayed visibility for ops — IMPORTANT — Owner: Rahul
- **Reference:** [04:08].
- **Gap:** How fresh the ops data needs to be (live versus minutes versus daily).

### H5. Rider devices and data usage — IMPORTANT — Owner: Mitul
- **Gap:** Phone models, OS versions, data plans, and battery constraints.
- **Question:** What devices do riders use?

### H6. Data volumes and retention — OPTIONAL — Owner: Shatakshi
- **Gap:** How long to keep orders, payments and audit records.

---

# Part I. Missing integration details

### I1. Payment gateway and methods — BLOCKING — Owner: Shatakshi
- **Gap:** Provider, methods (UPI, cards, wallets), refunds, and settlement timing.
- **Question:** Which payment providers and methods should be supported, and is there an existing relationship?

### I2. Cook payout channel — BLOCKING — Owner: Shatakshi
- **Reference:** weekly payouts [02:27].
- **Gap:** Bank transfer or UPI, who initiates it, and cook bank verification.
- **Question:** How are cooks paid out, and who approves payouts?

### I3. Accounting system — IMPORTANT — Owner: Shatakshi
- **Gap:** Whether data must flow to an accounting tool, or only be exported.
- **Question:** Which accounting tool does finance use, and what exports does it need?

### I4. Notification channels — IMPORTANT — Owner: Rahul
- **Reference:** WhatsApp groups today [04:08].
- **Gap:** Push, SMS, WhatsApp or email, per audience.
- **Question:** Which channels should reach cooks, riders and customers?

### I5. Maps, geocoding and routing — IMPORTANT — Owner: Mitul
- **Gap:** Provider and whether routing is automatic.

### I6. Office reception or visitor systems — IMPORTANT — Owner: Mitul
- **Gap:** Any integration or pre-registration with offices.

### I7. Pilot data migration — IMPORTANT — Owner: Rahul
- **Gap:** Whether pilot customers, cooks and balances must be loaded.
- **Question:** What pilot data exists, and in what form?

### I8. Analytics tools — OPTIONAL — Owner: Aniruddha
- **Gap:** Product analytics or BI needs.

---

# Part J. Edge cases not discussed

### J1. Overlapping absences — IMPORTANT — Owner: Aniruddha, Rahul
- **Gap:** Customer pause overlaps with cook holiday or public holiday. Who is credited?

### J2. Pause spanning month end with prepaid balance — IMPORTANT — Owner: Shatakshi
- **Gap:** How the balance carries across periods.

### J3. Cook reaches capacity; waiting list — IMPORTANT — Owner: Rahul
- **Gap:** What a new subscriber sees when their chosen cook is full.

### J4. Trial meal when the cook cannot cook — IMPORTANT — Owner: Aniruddha
- **Gap:** Whether the trial is consumed, and whether a substitute counts.

### J5. Refund after payout — IMPORTANT — Owner: Shatakshi
- **Gap:** The customer is refunded after the cook has been paid weekly. Who funds it, and is it recovered?

### J6. Cut-off boundary behavior — IMPORTANT — Owner: Rahul
- **Gap:** A request at exactly the cut-off time, clock differences, and the time zone used.
- **Question:** Which clock decides, and how are boundary cases treated?

### J7. Box return when a customer leaves — IMPORTANT — Owner: Mitul
- **Gap:** Collecting boxes when the subscription ends.

### J8. Skip and redirect on the same day — OPTIONAL — Owner: Aniruddha
- **Gap:** Conflicting instructions for one day.

### J9. Many subscribers at one office — OPTIONAL — Owner: Mitul
- **Gap:** Bulk handover and labelling.

### J10. Partial deliveries — OPTIONAL — Owner: Rahul
- **Gap:** A customer gets only part of an order.

---

# Suggested sequence for the next stakeholder call

1. **Business rules that block everything:** A1–A5, B1, B2, B5, B6, C1–C4.
2. **Operations:** D1–D3, E4, F1–F3.
3. **Finance and integrations:** I1, I2, A5.
4. **Everything else:** by priority.

*This document contains no decisions. Every answer must come from the stakeholders.*
