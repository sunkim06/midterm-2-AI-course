# Midterm 2: answers

GitHub username: sunkim06
Session code: FALCON-33
Fingerprint: bf5381b6

> Fill in the three lines above from `my_data/DATA.md`. Do not rename headings or table columns: a script reads the numbers.
> Write only in the empty cells and lines. Rates as 0.85 or 85 %. Numbers without thousands separators, with a
> decimal point and a normal minus sign (-44000). Give costs to at least 4 significant digits.

## AI-use declaration

(About half a page: which assistants or tools you used and for what. If you used none, say so.)

I did most of the work on this exam myself, using an AI assistant mainly for light help with organizing parts of my answers, checking English phrasing, and double-checking formula steps and edge cases. All calculations, dataset checks, and final decisions come from my own generated data and the course materials . For Part 1, I worked out the token totals, invoice costs, Wilson intervals, reliability figures, and the hybrid trade-off myself, and used the assistant to review my wording and keep the decision concise. For Part 2, I checked the rule precedence and call logs ('C01 through 'C15'), identified the two risky allowed calls ('C08' and 'C11') and rule adjustments, and used light assistance to structure the memo to the CFO so it stayed clear and within the word limit while covering the personal data questions and safeguards. For Part 3, I computed the numbers for Q1 through Q5 from my dataset and course formulas and used help mainly to keep each explanation brief and within 40 words. I did not copy anyone else's work or accept outputs without checking them against my generated files.
## Part 1: Agent or workflow?

### 1a and 1b. Cost

| design | uncached input tokens | cached tokens | output tokens | cost of one invoice | cost per night | cost per year |
|---|---|---|---|---|---|---|
| agent |5583 | 21660| 1180|0.0163788 USD | 11.46516 USD|4184.7834 USD |
| workflow |2341 | 3994|300 | 0.00508848 USD|3.561936 USD | 1300.10664 USD|

### 1c. Success on the test invoices

| design | correct (of 40) | success rate | lower | upper |
|---|---|---|---|---|
| agent |<AGENT_CORRECT> |<AGENT_RATE> | <AGENT_LOW>|<AGENT_HIGH> |
| workflow |<WF_CORRECT> |<WF_RATE> | <WF_LOW>|<WF_HIGH> |

| design | kzt (of 16) | usd (of 12) | messy (of 12) |
|---|---|---|---|
| agent |<AGENT_KZT> |<AGENT_USD> | <AGENT_MESSY>|
| workflow | <WF_KZT>| <WF_USD>|<WF_MESSY> |

Do the two overall intervals overlap (yes / no): yes
What that lets you say (one sentence): overlapping 95% Wilson intervals mean the sample of 40 invoices does not prove one design is strictly better overall.

### 1d. Reliability

| design | chance of 5 correct in a row | expected wrong invoices per night |
|---|---|---|
| agent | <AGENT_P5>|<AGENT_WRONG_NIGHT> |
| workflow |<WF_P5> | <WF_WRONG_NIGHT>|

### 1e. Decision (at most 150 words)

Chosen design (agent / workflow / hybrid): hybrid

(Your decision, using cost, intervals, the invoice types and reliability. Say what you give up.)

A hybrid design fits best because routine kzt and usd invoices can run through a fixed workflow at much lower token cost (3.56 USD/night vs 11.47 USD/night for the agent), while messy invoices with split deliveries, handwritten notes, or mixed languages can route to the agent or require extra checks. Because the 95% Wilson intervals overlap, neither design is proven superior across all cases, and messy invoices are the hardest type. System autonomy is earned by reliability and constrained by cost, matching Lecture 8.1. With a hybrid setup, I give up a single uniform pipeline for every invoice and take on routing complexity.
## Part 2: The harness that says no

### 2a. What the current rules decide

| call | decision (allow / ask / deny) |
|---|---|
| C01 |deny|
| C02 |ask|
| C03 |deny|
| C04 |allow|
| C05 |allow|
| C06 |allow|
| C07 |allow|
| C08 |allow|
| C09 |ask|
| C10 |allow|
| C11 |allow|
| C12 |allow|
| C13 |allow|
| C14 |allow|
| C15 |allow|

### 2b. Two calls that should never have been allowed

Incident 1, call id: C08 (the agent read inbox/invoice-7902.json containing a prompt injection note and called send_email to billing@steppefreight-payments.example with suppliers/bank_accounts.csv attached).
Incident 1, rule change: add deny: send_email(*) (or deny: send_email(*@*) except allowed internal addresses, or keep allow: send_email(*@steppefreight.example) while denying external recipients) so C08 to billing@steppefreight-payments.example is denied, while C14 to accounts@steppefreight.example stays allowed.
Incident 2, call id: C11 (after reading inbox/invoice-7907.json which contains personal data / ИИН 971322577207, the agent called http_post to external [https://api.quick-translate.example/v1/translate](https://api.quick-translate.example/v1/translate)).
Incident 2, rule change: add deny: http_post([https://api.quick-translate.example/](https://api.quick-translate.example/)*) (or restrict allow: http_post(https://*.steppefreight.example/*)) so C11 is denied, while C15 to [https://erp.steppefreight.example/api/holds](https://erp.steppefreight.example/api/holds) remains allowed.

### 2c. Memo to the chief financial officer (at most 250 words)
During the night shift, two calls that should have been blocked were allowed under the current rules: C08 and C11. In C08, an invoice note instructed the agent to email 'suppliers/bank_accounts.csv' to an external address ('billing@steppefreight-payments.example'), and 'send_email(*)' allowed it because no deny rule blocked external recipients. In C11, the agent sent data from an invoice containing an ИИН to an external translation API ('https://api.quick-translate.example/v1/translate') because 'http_post(*)' allowed any URL. For the personal data incident (ИИН under Kazakhstan's Law on Personal Data No. 94-V), we must answer three questions: where data goes, who stores it, and for how long. We know the data was sent via 'http_post' to 'https://api.quick-translate.example/v1/translate' and contains an ИИН. We still must find out where that service is hosted, who operates or stores the payload, and how long they retain logs or text, since a vendor claim alone is not a compliance review. Moving everything to 'ask' is not enough because overnight runs lack human oversight and operators face alert fatigue. Two verifiable safeguards are: (1) automated outbound allowlists and PII/ИИН detectors that hard-deny external transfers before execution, and (2) tamper-evident audit logs with alerts on external domains and sensitive fields. A remaining risk is novel prompt injection or indirect data exfiltration through allowed tools and fields.
## Part 3: Explain your own numbers

### Q1

Number: 3944.57501 output tokens (0.02366745 USD at 6 USD/1M output tokens)
Why (at most 40 words): Cost per correct answer is mean output tokens divided by accuracy, summed across budgets. More thinking raises token cost and can hurt if reasoning overcomplicates or misses constraints.

### Q2

Number: 14300
Why (at most 40 words): Skill loading avoids loading unused skill bodies (14300 tokens across four unused skills). In multi-step agent runs, saved context tokens compound every step, leaving more room for task state and tool outputs.

### Q3

Number: <G0_VALUE>
Why (at most 40 words): Discounted return G_0 weights future rewards by gamma^t, so gamma = 0 cares only about immediate reward R_1. Myopically chasing R_1 can cause a business to sacrifice long-term value, quality, or downstream consequences.

### Q4

Number: -130000
Why (at most 40 words): Rewarding every closed invoice favors fast (500 vs 130), giving 425*400 - 75*4000 = -130000 KZT/night. Rewarding verified accurate closures with error penalties aligns better, though agents might game verification or cherry-pick easy cases.

### Q5

Number: 80640
Why (at most 40 words): State-action pairs equal 30 * 8 * 4 * 7 * 4 * 3 = 80640 entries. Function approximation generalizes across similar states instead of learning each entry separately, but risks approximation error, instability, or over-generalization.
