# Dabba: Clarification Questions for Aniruddha

**Status:** DRAFT for your review. Not yet sent.
**For:** Aniruddha (business and product owner, as understood from the call).
**Source:** Discovery call, with timestamps [mm:ss]. "Ref" numbers point to the master Stakeholder Clarification Document.
**Note:** We are not proposing answers. Where options are listed, they are only prompts for discussion, and none is a recommendation. If something is better answered by Rahul, Mitul or Shatakshi, tell us and we will route it.

## How to use this list

- Section 1 questions (Blocking) need answers before any design or build starts. Section 2 (Important) should be answered before build. Section 3 (Optional) can wait.
- Suggested order for the call: Q1–Q4 (money and scope), then Q5–Q9 (daily rules), then Q10–Q15.
- Short answers are fine. "Not decided yet" is a useful answer, and we will track it as open.

---

# Section 1. Blocking questions

### Q1. Launch date, budget and first-release scope — BLOCKING — Ref: A1
- **Context:** Your sentence "can we get it by…" was cut off [04:37]. Four apps were requested: customer, cook, rider and ops.
- **Question:** What is the target launch date, and is there a budget range? If all four apps cannot be ready together, which capabilities must exist on day one?
- **Options to consider:** all four apps at launch; a subset first; some flows run manually at launch.
- **Why we ask:** Scope and sequencing cannot be planned without it.

### Q2. How a subscription is priced — BLOCKING — Ref: A2
- **Context:** "Subscribe, monthly, money comes in advance" [00:44]. Cooks can change their prices [02:27].
- **Question:** How is a customer's monthly price worked out (for example per meal times working days, a flat amount, or plan tiers)? Are there plan variants?
- **Why we ask:** Billing, refunds, payouts and commission all depend on it.

### Q3. Life of a subscription — BLOCKING — Ref: A3
- **Context:** Monthly, paid in advance [00:44].
- **Question:** How is a "month" defined (calendar month or 30 days from the start date)? Does it renew automatically? What happens to a customer who joins mid-month, cancels, or has unused balance?
- **Why we ask:** This is the backbone of the money flow and of Shatakshi's month-end reconciliation.

### Q4. Commission — BLOCKING — Ref: A4
- **Context:** "Commission on every meal" [03:21].
- **Question:** Is it a percentage or a fixed amount per meal? Is it deducted from the cook or added to the customer price? Is it charged on skipped meals, compensated meals, trial meals and replacement meals?
- **Why we ask:** It drives revenue, cook payouts and finance reports.

### Q5. What is a "working day"? — BLOCKING — Ref: B2
- **Context:** "Subscriber is guaranteed lunch every working day" [02:04].
- **Question:** Which days count (Mon–Fri, Mon–Sat)? Which public holidays are excluded? Whose calendar decides: the customer's office, the cook's, or Dabba's?
- **Why we ask:** It defines billing days and what the guarantee actually covers.

### Q6. The "in time" notice cut-off — BLOCKING — Ref: B1
- **Context:** Customers can skip, pause or redirect "as long as they tell us in time" [00:44]. Rahul says cooks go to the market early [01:06]. You said we can't be very strict, with fever as the example [01:09].
- **Question:** By what time (relative to delivery, or a fixed time the day before) must a customer tell us? Is it the same for every cook and every action?
- **Options to consider:** one global cut-off; a cut-off set per cook; different cut-offs for skip, pause and redirect.
- **Why we ask:** It is the central rule for the customer app and for protecting cooks.

### Q7. Who pays when a customer cancels after the cut-off? — BLOCKING — Ref: C1
- **Context:** Rahul asked "who pays for the sabzi?" [01:17]. The answer was "customer should only pay for what they actually get" [01:19].
- **Question:** If a customer cancels after the cut-off and the cook has already bought groceries, what happens to the customer's charge and to the cook's cost?
- **Options to consider:** the customer pays all or part; the cook absorbs it; Dabba absorbs it; exceptions for specific reasons such as illness.
- **Why we ask:** The two statements conflict, and the app must apply one rule.

### Q8. How does a customer get money or value back for meals not received? — BLOCKING — Ref: C2
- **Context:** Money is collected in advance [00:44], but customers should "only pay for what they actually get" [01:19].
- **Question:** For a skipped, paused or failed meal, should the value go back as a refund to the original payment method, as credit carried forward, or as a deduction from the next month?
- **Why we ask:** Each option has different finance and payment implications.

### Q9. Is the lunch guarantee absolute? — BLOCKING — Ref: C3
- **Context:** "That is the promise, it's on the poster" [02:04]. Rahul says never push a cook beyond her capacity [01:51], and cooks sometimes can't cook [02:14].
- **Question:** If a cook is out and no other cook has spare capacity, what should happen? Is the guarantee a hard promise or best-effort?
- **Options to consider:** keep spare capacity or a buffer pool of cooks; refund or compensate when the guarantee fails; treat it as best-effort and reword the poster.
- **Why we ask:** The guarantee and the capacity cap can contradict each other on a bad day.

### Q10. What should "the system should just handle" it mean? — BLOCKING — Ref: B5
- **Context:** When a cook can't cook, "the system should just handle" it [02:27]. Today the team calls other cooks manually [02:14].
- **Question:** Step by step, what should happen when a cook can't cook? Who is eligible as a substitute? Is the customer told or asked? Does the original cook get paid, and does the substitute?
- **Options to consider:** automatic substitution versus ops approval; same cuisine versus any cook; customer informed versus customer consent.
- **Why we ask:** It is the core operational promise and currently a manual process.

### Q11. Compensation: "fairly" — BLOCKING — Ref: B6
- **Context:** Customers should be compensated "fairly" for late, wrong or missing food, and "whoever did the mistake should bear the cost" [03:36]. Mitul noted the rider and the kitchen will blame each other [03:49].
- **Question:** What compensation applies for each failure (late, wrong, missing), in what form (credit, refund, free meal), and how much? How is fault decided when it is unclear?
- **Options to consider:** a fixed schedule; case by case; shared cost when fault is unclear; Dabba absorbs it first and recovers later.
- **Why we ask:** Without rules, every case needs a person to decide.

### Q12. Free trial rules — BLOCKING — Ref: D1
- **Context:** "One guy did the free trial four times" [03:33]. You said that should not happen [03:36].
- **Question:** What is a free trial (how many meals or days)? What identifies "the same customer": phone number, payment method, address, or something else?
- **Why we ask:** Stricter identification prevents abuse but adds friction at sign-up.

### Q13. Launch scale — BLOCKING — Ref: C4
- **Context:** You said "fifteen cooks, two thousand subscribers," and Rahul said "fifty" [04:33–04:37]. We could not tell what "fifty" refers to.
- **Question:** What are the launch numbers for cooks, subscribers, daily meals and riders? What was "fifty"?
- **Our observation, to confirm:** 2,000 subscribers across 15 cooks is about 130 meals per cook per day, which seems high for home cooks.
- **Why we ask:** Scale affects capacity rules, delivery planning and system sizing.

### Q14. Allergies and diets: who is responsible? — BLOCKING — Ref: D3
- **Context:** Some customers have allergies (for example peanut) and some are Jain (no onion, no garlic) [01:29].
- **Question:** Who is responsible for the accuracy of what a cook declares? Should the system block a mismatch, or only show a label? Which allergies and diets must be captured?
- **Why we ask:** It is a safety and liability matter, and it changes how matching works.

### Q15. Serious food-safety complaints — BLOCKING — Ref: F3
- **Context:** Compensation was discussed for late, wrong or missing food [03:36]. A food-safety or allergen incident was not discussed.
- **Question:** What should happen after a serious complaint, such as an allergic reaction? Is the cook suspended, and who is notified and responsible for follow-up?
- **Why we ask:** It needs an escalation path designed in, and it carries real risk.

---

# Section 2. Important questions

### Q16. Service area and cook matching — IMPORTANT — Ref: A6
- **Question:** How is "near by" defined [00:44]? Which cities or areas at launch? Does the customer choose a cook, or does Dabba assign one? Can one subscriber use several cooks?
- **Why we ask:** It shapes search, matching and delivery routes.

### Q17. What is being sold each day? — IMPORTANT — Ref: A7
- **Question:** Is the offering lunch only? Does the customer pick a dish from the cook's weekly menu each day, or does the cook decide? What is the delivery window?
- **Why we ask:** It defines the daily order flow and what "skip" means.

### Q18. Shared subscriptions — IMPORTANT — Ref: B3
- **Context:** Flatmates or a family can share a subscription [01:48]. The transcript is garbled here.
- **Question:** What does sharing look like? Who is the account holder and who pays? Can members have different diets and skip separately?

### Q19. Redirecting a day's delivery — IMPORTANT — Ref: B4
- **Context:** "Today send it to my other office" [00:44].
- **Question:** Is this a saved list of addresses or any address? Is there a distance limit, and how much notice is needed?

### Q20. When a cook changes her price — IMPORTANT — Ref: C5
- **Context:** Cooks can change prices and Dabba will not control them [02:27]. Customers prepay monthly [00:44].
- **Question:** When does a price change take effect, and for whom?
- **Options to consider:** new subscriptions only; at the next renewal; immediately for everyone; limits or a notice period.

### Q21. Ratings and new cooks — IMPORTANT — Ref: C6
- **Context:** Good cooks should get more orders, but new cooks need a chance [03:53].
- **Question:** How should order allocation or visibility balance quality and fairness to new cooks?
- **Options to consider:** a temporary boost for new cooks; rotation; customer-chosen versus platform-assigned.

### Q22. Who funds trial meals? — IMPORTANT — Ref: C7
- **Question:** Who pays the cook for a free-trial meal? Does a trial meal count against the cook's capacity and attract commission?
- **Options to consider:** Dabba funds it; the cook funds it; shared.

### Q23. Trial when the cook cannot cook — IMPORTANT — Ref: J4
- **Question:** If a trial customer's cook is out and a substitute cooks, does the trial meal count as used?

### Q24. Skip, pause and redirect limits — IMPORTANT — Ref: D4
- **Question:** What limits apply: maximum days, pause start and end rules, a monthly cap, and whether past dates can be changed?

### Q25. Moving offices or addresses — IMPORTANT — Ref: E3
- **Question:** If a customer permanently changes address and the new one is outside the cook's area, what should happen to the subscription?

### Q26. Trial to paid — IMPORTANT — Ref: E7
- **Question:** How does a trial end and convert to a paid subscription? Is a reminder required?

### Q27. Overlapping absences — IMPORTANT — Ref: J1
- **Question:** If a customer pause overlaps a cook's holiday or a public holiday, who is credited, and for which days?

### Q28. Delivered but disputed — IMPORTANT — Ref: F4
- **Question:** If the rider marks a meal delivered and the customer says it never arrived, who decides and how?

### Q29. Sign-in — IMPORTANT — Ref: G1
- **Question:** How should customers, cooks, riders and ops sign in (phone OTP, email, something else)?

### Q30. Privacy, consent and legal review — IMPORTANT — Ref: G3
- **Context:** The system will hold addresses, office locations and allergy information [01:29].
- **Question:** Has legal reviewed what personal and health-related data may be collected, and what retention and deletion rules apply? Which data protection law applies in your view?

### Q31. Abuse and fraud — IMPORTANT — Ref: G6
- **Context:** The repeated free trial [03:33].
- **Question:** Beyond trial abuse, which cases worry you most (fake compensation claims, cook and rider collusion, fake ratings)?

### Q32. What parties can see about each other — IMPORTANT — Ref: G8
- **Question:** Do cooks see customers' addresses and phone numbers? Do customers see cooks' addresses? Do riders see either?

---

# Section 3. Optional questions

These can be answered later.

- **Q33 (A12):** Which languages and device platforms (Android, iOS, web) must each app support at launch?
- **Q34 (B9, D10):** Is the referral reward in the first release? If so, what is the reward and what eligibility and fraud limits apply?
- **Q35 (D9):** Who can rate whom (customer to cook, to rider, cook to customer)? One rating per delivery? Can ratings be edited?
- **Q36 (E11):** What happens when a customer or cook leaves the platform, including pending balances and payouts?
- **Q37 (F9, J8):** If a customer sends conflicting instructions for one day (for example skip plus redirect), which one wins?
- **Q38 (H2):** What growth do you expect in cooks, subscribers and cities over the first year?
- **Q39 (I8):** Do you need product analytics or BI beyond the ops and finance reports?

---

# Routed elsewhere

These items touch your decisions but are better answered by others, and we will ask them there: taxes and invoicing, payment gateway and cook payouts (Shatakshi); capacity rules, menu rules and ops alerts (Rahul); delivery handover, rider offline behavior, box tracking and rider pay (Mitul).

*This list contains no decisions. Every answer must come from you.*
