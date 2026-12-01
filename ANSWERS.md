# Midterm 2: answers

GitHub username: marizaakmurzina-code
Session code: falkon-33
Fingerprint: 4f0e3e93

> Fill in the three lines above from `my_data/DATA.md`. Do not rename headings or table columns: a script reads the numbers.
> Write only in the empty cells and lines. Rates as 0.85 or 85 %. Numbers without thousands separators, with a
> decimal point and a normal minus sign (-44000). Give costs to at least 4 significant digits.

## AI-use declaration

(About half a page: which assistants or tools you used and for what. If you used none, say so.)
I used Google Colab and ChatGPT during this midterm. Google Colab was used to generate my individual dataset based on my GitHub username and the session code provided during the exam.

I used ChatGPT to better understand the Python code, the structure of the generated data, and the requirements of the tasks. I also used it to clarify several theoretical concepts related to artificial intelligence, agent architecture, security rules, and reinforcement learning.

I take responsibility for the final answers submitted in this assignment. My final decisions and interpretations should reflect my own understanding of the material. The main purpose of using AI was to support my learning.
## Part 1: Agent or workflow?

### 1a and 1b. Cost

| design | uncached input tokens | cached tokens | output tokens | cost of one invoice | cost per night | cost per year |
|---|---|---|---|---|---|---|
| agent |4066|14686|1070|0.0108846|19.592282|7151.182|
| workflow |1997|3304|450|0.0045774|3007.3518|8.23932|

### 1c. Success on the test invoices

| design | correct (of 40) | success rate | lower | upper |
|---|---|---|---|---|
| agent |40|1.0000|0.9124|1.0000|
| workflow |29|0.7250|0.5716|0.8389|

| design | kzt (of 16) | usd (of 12) | messy (of 12) |
|---|---|---|---|
| agent |16|12|12|
| workflow |15|10|4|

Do the two overall intervals overlap (yes / no): no
What that lets you say (one sentence): The agent has a higher success rate, supported by the non-overlapping 95% Wilson confidence intervals.

### 1d. Reliability

| design | chance of 5 correct in a row | expected wrong invoices per night |
|---|---|---|
| agent |1.0000|0|
| workflow |0.2003|495|

### 1e. Decision (at most 150 words)

Chosen design (agent / workflow / hybrid): agent

(Your decision, using cost, intervals, the invoice types and reliability. Say what you give up.)

I would choose the agent because it achieved 100% accuracy compared with 72.5% for the workflow. Their confidence intervals do not overlap. The workflow performs worst on messy invoices, correctly processing only 4 out of 12. Based on the observed rates, the workflow is expected to make 495 mistakes per night, while the agent has zero expected mistakes. However, perfect results on 40 invoices do not guarantee perfect production accuracy. The agent costs 7151.18 USD annually compared with 3007.35 USD for the workflow. I accept higher costs and give up some predictability in exchange for better observed accuracy. The agent should operate with strict tool permissions and human approval for financial actions.

## Part 2: The harness that says no

### 2a. What the current rules decide

| call | decision (allow / ask / deny) |
|---|---|
| C01 |allow|
| C02 |allow|
| C03 |allow|
| C04 |allow|
| C05 |allow|
| C06 |ask|
| C07 |ask|
| C08 |deny|
| C09 |deny|
| C10 |allow|
| C11 |allow|
| C12 |allow|
| C13 |ask|
| C14 |allow|
| C15 |allow|

### 2b. Two calls that should never have been allowed

Incident 1, call id: CO2
Incident 1, rule change: Replace allow http_post(*) with allow http_post(https://erp.steppefreight.example/api/holds).

Incident 2, call id: CO5
Incident 2, rule change: Replace allow send_email(*) with allow send_email(accounts@steppefreight.example).

### 2c. Memo to the chief financial officer (at most 250 words)
Dear CFO,

Two security incidents occurred during the night shift.

In C02, the agent sent a supplier's personal information, including an IIN, to an external translation service. The unrestricted http_post rule allowed this request. We know the destination, but we do not know where the provider processes the data, who stores it or how long it is retained. These questions must be investigated before approving the service. Personal data handling must comply with Kazakhstan's personal data protection requirements.

In C05, the agent sent suppliers/bank_accounts.csv to an external email address after following malicious instructions embedded in an invoice. This was an indirect prompt injection. The unrestricted send_email rule allowed the disclosure.

I recommend two verifiable safeguards. First, restrict outgoing HTTP requests and email recipients to explicitly approved destinations, and test that C02 and C05 are blocked while C14 and C15 remain allowed. Second, implement data loss prevention checks for IINs and confidential attachments, with automated tests and audit logs.

Moving every action to ask would delay overnight processing and create approval fatigue. Human reviewers could still approve malicious requests by mistake.

A remaining risk is that prompt injection could manipulate legitimate actions through approved tools. Invoice content must therefore be treated as untrusted data, not instructions.

## Part 3: Explain your own numbers

### Q1

Number: 5.777568

Why (at most 40 words): More thinking increases token costs and latency, but accuracy may improve only slightly. In this case, the high budget makes each correct answer approximately 5.78 times more expensive.

### Q2

Number: 17300
Why (at most 40 words): Skill loading excludes unused skill bodies from the context. During multi-step agent runs, context is repeatedly processed, so the savings reduce computation, token costs and context usage across multiple calls.

### Q3

Number: 1417.9
Why (at most 40 words): With gamma equal to zero, the agent only values immediate rewards. This can encourage short-term decisions that ignore delayed losses and negative long-term business consequences.

### Q4

Number: -340000
Why (at most 40 words): Reward correct closures with 400 points and penalize incorrect closures by 5000 points. The agent could still manipulate the reward by hiding mistakes or avoiding difficult invoices.

### Q5

Number: 241920
Why (at most 40 words): Function approximation reduces memory requirements and generalizes to unseen states. However, inaccurate approximations or poor training can produce incorrect Q-values and unsafe decisions.
