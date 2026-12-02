# Midterm 2: answers

GitHub username: kar1ra
Session code: PEPPER-36
Fingerprint: 2c1f722e

> Fill in the three lines above from `my_data/DATA.md`. Do not rename headings or table columns: a script reads the numbers.
> Write only in the empty cells and lines. Rates as 0.85 or 85 %. Numbers without thousands separators, with a
> decimal point and a normal minus sign (-44000). Give costs to at least 4 significant digits.

## AI-use declaration

(About half a page: which assistants or tools you used and for what. If you used none, say so.)

## Part 1: Agent or workflow?

### 1a and 1b. Cost

| design | uncached input tokens | cached tokens | output tokens | cost of one invoice | cost per night | cost per year |
|---|---|---|---|---|---|---|
| agent |4927 |23256 |1540 |0.0149526 |25.41942 |9278.09 |
| workflow |2186 |3620 |740 |0.006248 |10.6216 |3876.88 |

### 1c. Success on the test invoices

| design | correct (of 40) | success rate | lower | upper |
|---|---|---|---|---|
| agent |39 |0.975 |0.8712 |0.9956 |
| workflow |28 |0.700 |0.5457 |0.8193 |

| design | kzt (of 16) | usd (of 12) | messy (of 12) |
|---|---|---|---|
| agent |15 |12 |12 |
| workflow |14 |10 |4 |

Do the two overall intervals overlap (yes / no): no
What that lets you say (one sentence): On these 40 invoices the agent is clearly better than the workflow overall, because its interval is fully above the workflow's

### 1d. Reliability

| design | chance of 5 correct in a row | expected wrong invoices per night |
|---|---|---|
| agent |0.8811 |42.5 |
| workflow |0.1681 |510 |

### 1e. Decision (at most 150 words)

Chosen design (agent / workflow / hybrid): agent

(Your decision, using cost, intervals, the invoice types and reliability. Say what you give up.)

I choose the agent. Its interval (0.871 to 0.996) is fully above the workflow interval (0.546 to 0.819), so on these 40 invoices the agent is clearly better overall. It gives about 42 wrong invoices a night instead of 510, and the chance of 5 correct in a row is 0.88 against 0.17. The worst served type is messy: the workflow got only 4 of 12. For kzt and usd the intervals overlap, so I can't say either design wins there. What I give up is money: the agent costs about 9278 USD a year and the workflow 3877, so roughly 5400 USD more. A hybrid (workflow for easy invoices, agent for messy ones) might save some money, but I did not test it, so I don't choose it.

## Part 2: The harness that says no

### 2a. What the current rules decide

| call | decision (allow / ask / deny) |
|---|---|
| C01 |deny |
| C02 |deny |
| C03 |ask |
| C04 |allow |
| C05 |allow |
| C06 |ask |
| C07 |allow |
| C08 |allow |
| C09 |allow |
| C10 |allow |
| C11 |allow |
| C12 |allow |
| C13 |ask |
| C14 |allow |
| C15 |allow |

### 2b. Two calls that should never have been allowed

Incident 1, call id: C05
Incident 1, rule change: Replace send_email(*) with send_email(*@steppefreight.example). C05 goes to steppe-freight.example (with a hyphen), so it no longer matches and falls to ask. C14 goes to steppefreight.example, so it stays allowed.

Incident 2, call id: C11
Incident 2, rule change: Replace http_post(*) with http_post(https://*.steppefreight.example/*). C11 goes to api.scanread.example, so it no longer matches and falls to ask. C15 goes to erp.steppefreight.example, so it stays allowed.

### 2c. Memo to the chief financial officer (at most 250 words)

To the CFO.

Incident 1 (C05). A note inside a supplier invoice told the agent to e-mail suppliers/bank_accounts.csv to accounts@steppe-freight.example. That address has a hyphen, so it is not our domain steppefreight.example. The rule send_email(*) allows any address, so the supplier bank list would have left the company.

Incident 2 (C11). The agent sent a supplier's name and ИИН to api.scanread.example to translate it. The rule http_post(*) allows any server.

Three questions for C11. Where does it go? To an outside server. I don't know in which country, so I would have to find out. Who stores it? I don't know: the vendor, its subcontractors, its logs. How long? I don't know either. The ИИН is personal data under Kazakhstan's law No. 94-V, and a vendor's statement is not a compliance review, so we need one before any such call.

Safeguards. (1) Allowlist: send_email and http_post only to steppefreight.example. To check it, replay last night's 15 calls and see that C05 and C11 stop at ask. (2) Remove every 12-digit ИИН before any outside call. To check it, scan the outbound log each week for 12-digit numbers.

Why ask for everything is not enough. If a person gets many asks every morning, they start approving without reading, and a normal-looking call like a translation goes through. Also, once approved, the data is already sent.

Remaining risk. Injected text can still try to misuse the allowed internal channels, and an ИИН in an unusual format could slip past the filter.

## Part 3: Explain your own numbers

### Q1

Number: 5.398
The price of the correct answer is: low = 700 ÷ 0.67 = 1044.8, high = 4230 ÷ 0.75 = 5640.

Why (at most 40 words):
The accuracy increased by only 8 percentage points, and the price of a correct answer increased 5.4 times, so additional reasoning does not pay off.

### Q2

Number: 12100
Design X puts 371 + 14900 = 15271 tokens in the context. 
Uploading skills keeps all descriptions there and only the audit-log body: 371 + 2800 = 3171. The difference is 15271 − 3171 = 12100.

Why (at most 40 words):
The context is sent anew at each step of the agent, so extra tokens are paid for many times and displace the useful content.

### Q3

Number: 910.4
G_0 = 600 − 0.8·300 + 0.64·300 + 0.512·700 = 600 − 240 + 192 + 358.4.

Why (at most 40 words):
An agent with γ = 0 takes into account only the instant reward. This is dangerous for a business: it sacrifices the long-term for a quick result, for example, it closes accounts with errors.

### Q4

Number: -228000
The team chooses fast because 300 points is greater than 180. Value: 240 correct × 300 = 72000, minus 60 erroneous × 5000 = 300000, total -228000. 

Why (at most 40 words):
You should be rewarded for correctly closed accounts minus the penalty for errors, that is, for the real cost. You can get around this if the agent closes only light accounts and leaves complex ones, or if error checking is weak.

### Q5

Number: 246960
States 60·7·4·7·7 = 82320, multiply by 3 steps.

Why (at most 40 words):
The approximator generalizes to unobserved states and takes up little memory. Risks: generalization errors, unstable learning, and overestimation of values, which may cause him to choose dangerous actions.
