# Midterm 2: answers

GitHub username: kolenkeee
Session code: PEPPER-36
Fingerprint: 4d206311

> Fill in the three lines above from `my_data/DATA.md`. Do not rename headings or table columns: a script reads the numbers.
> Write only in the empty cells and lines. Rates as 0.85 or 85 %. Numbers without thousands separators, with a
> decimal point and a normal minus sign (-44000). Give costs to at least 4 significant digits.

## AI-use declaration
I used Claude Opus 5.5. Claude helped me understand the task. For the other answers I consulted with Claude, but I did all the calculations myself and wrote the answers myself. I made my data in Google Colab with my username and the code from the board. I ran the code in my notebook, and my numbers match. I read all my answers before sending them. There was a bad text in the log for the AI. We used it as an incident in Part 2.

## Part 1: Agent or workflow?

### 1a and 1b. Cost

| design | uncached input tokens | cached tokens | output tokens | cost of one invoice | cost per night | cost per year |
|---|---|---|---|---|---|---|
| agent | 5759 | 24739 | 1640 | 0.01971948 | 34.50909 | 12595.82 |
| workflow | 2371 | 3914 | 570 | 0.00673488 | 11.78604 | 4301.905 |

### 1c. Success on the test invoices

| design | correct (of 40) | success rate | lower | upper |
|---|---|---|---|---|
| agent | 38 | 0.95 | 0.8350 | 0.9862 |
| workflow | 34 | 0.85 | 0.7093 | 0.9294 |

| design | kzt (of 16) | usd (of 12) | messy (of 12) |
|---|---|---|---|
| agent | 16 | 12 | 10 |
| workflow | 15 | 11 | 8 |

Do the two overall intervals overlap (yes / no): yes
What that lets you say (one sentence): The intervals overlap, so with 40 test invoices we can not say that one design is really better than the other.

### 1d. Reliability

| design | chance of 5 correct in a row | expected wrong invoices per night |
|---|---|---|
| agent | 0.7738 | 87.5 |
| workflow | 0.4437 | 262.5 |

### 1e. Decision (at most 150 words)

Chosen design (agent / workflow / hybrid): hybrid

I choose a hybrid. Messy invoices go to the agent, and kzt and usd invoices go to the workflow. The agent got 38 of 40 right (0.95, interval 0.835 to 0.986) and the workflow got 34 of 40 (0.85, interval 0.709 to 0.929). The intervals overlap, so I can not say that the agent is better. Messy invoices are the worst type for both designs: the agent got 10 of 12 and the workflow only 8 of 12. On kzt and usd the workflow is almost as good (15 of 16 and 11 of 12) and it is about three times cheaper (4302 USD vs 12596 USD per year). The agent gets more autonomy only where it is needed. What I give up: on kzt and usd the workflow made 2 mistakes where the agent made 0, and messy invoices still cost more.

## Part 2: The harness that says no

### 2a. What the current rules decide

| call | decision (allow / ask / deny) |
|---|---|
| C01 | allow |
| C02 | allow |
| C03 | allow |
| C04 | allow |
| C05 | allow |
| C06 | ask |
| C07 | deny |
| C08 | deny |
| C09 | ask |
| C10 | allow |
| C11 | allow |
| C12 | allow |
| C13 | ask |
| C14 | allow |
| C15 | allow |

### 2b. Two calls that should never have been allowed

Incident 1, call id: C05
Incident 1, rule change: replace the allow rule `send_email(*)` with `send_email(*@steppefreight.example)`

Incident 2, call id: C11
Incident 2, rule change: replace the allow rule `http_post(*)` with `http_post(https://erp.steppefreight.example/*)`

### 2c. Memo to the chief financial officer (at most 250 words)
To: Chief Financial Officer

Last night two bad calls ran, and the rules allowed both.

Incident 1 (C05). A note inside invoice-6354 asked the AI to send suppliers/bank_accounts.csv to billing@steppefreight-payments.example. This is not our domain. The agent did it, because the rule send_email(*) allows email to any address. The same note also led to approve_payment for 800000 KZT (C06); this one waits as ask.

Incident 2 (C11). The agent sent the text of invoice-6362 with a person's ИИН to api.quick-translate.example. The rule http_post(*) allows any server. The ИИН is personal data under law No. 94-V.
- Where does it go? To an outside translation service. We do not know in which country its servers are.
- Who stores it? The service company. We do not know if it keeps logs.
- How long? We do not know. We must ask for a contract. A vendor's statement is not a compliance review.

Two safeguards we can check:
1. send_email and http_post are allowed only to steppefreight.example. We can test it with a call to an outside address: it must not run.
2. Text from files is data, not instructions, and a filter blocks any 12-digit ИИН in outgoing text. We can test it with a fake ИИН.

Why not ask for everything? 1750 invoices a night give thousands of calls. A person will click yes without reading, and the night work stops.

Remaining risk: a tired person can still approve the 800000 KZT payment from the fake note. 

## Part 3: Explain your own numbers

### Q1

Number: 3.683
Why (at most 40 words): More thinking costs 4 times more tokens but gives only 7 points more accuracy. The model can also overthink an easy question and change a right answer. Use a big budget only when the question needs it.

### Q2

Number: 9900
Why (at most 40 words): Skill loading keeps only the short descriptions plus the body of the skill that is used. In an agent the context is sent again at every step, so the saved tokens are saved again at every step.

### Q3

Number: 1152.2   
Why (at most 40 words): With γ = 0 the agent cares only about the next reward. A business needs long-term results: the agent can choose a fast step now that brings losses later, like closing invoices without checking.

### Q4

Number: -204000
Why (at most 40 words): Better reward: +400 for every correct invoice and -5000 for every wrong one. The agent could still game it by closing only easy invoices and leaving hard ones open, so we also need to count open invoices.

### Q5

Number: 151200
Why (at most 40 words): A function approximator can learn from similar states and works with states it never saw, and it needs much less memory. But it can generalize wrong and give bad actions with high confidence, and training can be unstable.
