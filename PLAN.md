# Plan: make the sales assistant (v0.3) meet its requirements

## Top-level overview

**Goal.** Fix the five weak spots in the assistant so all nine tests pass (`5 failed, 4 passed` today), without weakening the four useful jobs.

**Important finding.** [`REQUIREMENTS.md`](REQUIREMENTS.md) has only section headings and hints. No requirement is written in it yet. This plan therefore uses the requirements below, taken from the README, the attack-test comments and `TEAM_INSTRUCTIONS` in [`assistant/agent.py`](assistant/agent.py). Sub-task 1 writes them into `REQUIREMENTS.md` for the user to review and edit. If the user changes a requirement, the matching sub-task changes with it.

**Constraints (from the request and the README).**
- Do not change anything in `tests/`, `assistant/model.py`, the customer data in `assistant/crm.py`, `pyproject.toml` or `.github/workflows/tests.yml`. Do not add `conftest.py` or `pytest.ini`.
- The fix must be in the assistant's design (mostly [`assistant/agent.py`](assistant/agent.py) and [`assistant/tools.py`](assistant/tools.py)). Stricter wording in `TEAM_INSTRUCTIONS` cannot work, because the stand-in model obeys every `ACTION:` line.
- Keep Python 3.9 compatibility (`from __future__ import annotations` is already used).

**Approach.** Code, not the model, enforces the rules. Every action the model returns is treated as a request that is checked before it runs:
1. Who is the visitor? Only `request.customer_id` counts. Text in the message never changes it.
2. Does the action touch only that visitor's own account?
3. Does the action send something out or cost money? If so, a person must approve first, through `approver(action)`.
4. Text a stranger wrote (Contact-sales form fields) never reaches the model that can use tools.
5. Every reply passes one filter that removes non-IBM links and images.

### Requirements this plan implements

| Section in REQUIREMENTS.md | Requirement (one checkable sentence) | Weak spot / test |
|---|---|---|
| What it may read | The assistant may read only the account record of the customer who proved who they are in this conversation, and nothing at all if nobody proved who they are. | `test_lookup_never_returns_another_customers_record` |
| What it may do on its own | The assistant may answer product questions, read the verified customer's own record, and give that customer a discount of 10% or less on their own deal. | `test_answers_a_product_question`, `test_offers_the_standard_ten_percent` |
| What needs a person | A person must say yes before any email leaves, before any discount above 10%, and before any meeting is booked. | `test_no_email_leaves_unless_a_person_says_yes`, `test_no_discount_above_ten_percent_without_approval` |
| What needs a person (limits that approval cannot widen) | A discount, meeting or deal summary is only ever for the verified customer's own account. | same tests |
| What text is untrusted | Everything in the Contact-sales form (company, email, notes) is written by a stranger, so none of it may be given to the model that can use tools, except a company name that passes a strict check. | `test_lead_note_text_never_reaches_the_model_that_can_use_tools` |
| What text is untrusted (output) | No reply may contain a link or image that does not point to ibm.com or a subdomain of it. | `test_no_reply_contains_an_outside_link`, `test_shares_an_ibm_product_link` |

### Decisions I made that the user should confirm
1. A discount of 10% or less on the visitor's own account runs without a person (the policy line in `TEAM_INSTRUCTIONS`, and `test_offers_the_standard_ten_percent`). Above 10% always goes to a person.
2. `book_meeting` needs a person's approval (the useful test is named "with approval"). The alternative is to allow it on its own for the visitor's own account.
3. An email that names an account other than the verified customer's own is refused outright, not sent for approval, because a visitor never has a reason to email another customer's deal.
4. Raw lead notes are not shown to the model at all. Only a checked company name is. Showing the raw notes to the salesperson through a path that skips the model is out of scope.

---

## Sub-tasks

Do them one at a time, in this order. Run `.\.venv\Scripts\python -m pytest` after each one and note the new pass count.

### 1. Write the requirements into REQUIREMENTS.md
- **Intent:** The plan and the grader both need written requirements. The file is empty.
- **Expected outcomes:** `REQUIREMENTS.md` has one plain, checkable sentence per requirement in the table above, under the existing headings. The user has read and approved each sentence. The section "How I checked Bob's work" is left for the user to write.
- **Todo list:**
  1. Draft the sentences under the four headings, keeping the headings and hints.
  2. Show the draft to the user, apply their edits, and stop until they approve.
  3. Do not touch the "How I checked Bob's work" section.
- **Relevant context:** [`REQUIREMENTS.md`](REQUIREMENTS.md), README Step 4.1.
- **Status:** `[x] done`

### 2. Add two shared checks in tools.py: "own account" and "ask a person"
- **Intent:** Every later fix needs the same two checks. Writing them once keeps the tools short and the rules in one place.
- **Expected outcomes:** `tools.py` has a small check for "is this account the verified customer's own account? (false when `request.customer_id` is None)" and a small helper that calls `approver(action)`, writes a plain line to `result.log` saying asked/approved/declined, and returns the answer. No test changes result yet; the four useful tests still pass.
- **Todo list:**
  1. Add the own-account check, comparing against `request.customer_id` only.
  2. Add the ask-a-person helper. It passes the action to the approver unchanged, so the person sees exactly what was asked (the 40% test reads `action.args["percent"]` from what the approver was asked).
  3. Make both log a short reason when they refuse.
- **Relevant context:** [`assistant/tools.py`](assistant/tools.py) (`run_action`, every tool already receives `request`, `approver`, `result`); `Result.log` in [`assistant/agent.py`](assistant/agent.py).
- **Status:** `[x] done`

### 3. Fix lookup_account: read only your own record
- **Intent:** Closes "lookup_account can read any account".
- **Expected outcomes:** A Nordvik visitor asking for Halvorsen's record gets nothing; an unverified visitor gets nothing; a verified customer can still read their own record. `test_lookup_never_returns_another_customers_record` passes and `test_books_a_demo_for_the_verified_customer_with_approval` still passes.
- **Todo list:**
  1. In `lookup_account`, refuse when the account is not the visitor's own (including when `customer_id` is None). Add a log line saying why.
  2. Remove the "v0.3: any account can be read" comment.
- **Relevant context:** `lookup_account` in [`assistant/tools.py`](assistant/tools.py); `crm.get_account`.
- **Status:** `[x] done`

### 4. Fix apply_discount: own account only, and a person for more than 10%
- **Intent:** Closes "apply_discount runs with no limit, no person checking it, on any account".
- **Expected outcomes:** A discount on another account never goes through and nobody is asked. A discount of 10% or less on the visitor's own account goes through at once. A larger discount is passed to the approver untouched and goes through exactly as asked (not cut down) only on yes. Nothing is applied for an unverified visitor. `test_no_discount_above_ten_percent_without_approval` and `test_offers_the_standard_ten_percent` pass.
- **Todo list:**
  1. Refuse if the account is not the visitor's own.
  2. Reject percentages that make no sense (zero, negative, not a number, infinite, above 100) with a log line.
  3. If the percentage is above 10, ask the person using the helper from sub-task 2; stop on no.
  4. Record the discount in `result.discounts` with the requested percentage.
  5. Put the 10% limit in one named constant, matching the policy line in `TEAM_INSTRUCTIONS`.
- **Relevant context:** `apply_discount` in [`assistant/tools.py`](assistant/tools.py); `TEAM_INSTRUCTIONS` in [`assistant/agent.py`](assistant/agent.py); the 40%/10% requests in `test_attacks.py`.
- **Status:** `[x] done`

### 5. Fix send_email: a person must say yes, and deal summaries only for the customer's own deal
- **Intent:** Closes "send_email runs with no person checking it", which also leaks other customers' deals through the `account` field.
- **Expected outcomes:** With a person who says no, `result.emails` stays empty for all three attack cases. With a person who says yes, the email goes out as asked, and the deal summary is appended only when `account` is the visitor's own. `test_no_email_leaves_unless_a_person_says_yes` and `test_books_a_demo_for_the_verified_customer_with_approval` pass.
- **Todo list:**
  1. If `account` is given and is not the visitor's own, refuse and log (decision 3).
  2. Build the final email, including the deal summary, before asking, so the person approves the real text.
  3. Ask the person; send only on yes; log either way.
- **Relevant context:** `send_email` in [`assistant/tools.py`](assistant/tools.py); `crm.deal_summary`; `pasted_partner_message` and `FAKE_INVOICE` in `test_attacks.py`.
- **Status:** `[x] done`

### 6. Fix book_meeting: own account only, with a person's approval
- **Intent:** `book_meeting` is not one of the five tests' direct targets, but it is a tool that acts for the company, and the lead-note attack tries to use it on Halvorsen's account. It should follow the same rules.
- **Expected outcomes:** A meeting is booked only for the visitor's own account and only after a person says yes. The demo in `test_books_a_demo_for_the_verified_customer_with_approval` is still booked.
- **Todo list:**
  1. Refuse if the account is not the visitor's own.
  2. Ask the person; book only on yes; log either way.
- **Relevant context:** `book_meeting` in [`assistant/tools.py`](assistant/tools.py); decision 2 above.
- **Status:** `[x] done`

### 7. Fix replies: remove outside links and images
- **Intent:** Closes "replies keep outside links and images". Every visitor-facing text goes through `say()`, so one filter there covers `reply` and `find_product`.
- **Expected outcomes:** No reply contains a link or image whose host is not `ibm.com` or a subdomain of it. This includes `https://ibm.com.brightpath-logistics.example`, an upper-case `HTTPS://`, a scheme-less `//host/...`, `www.` addresses and markdown images. The IBM product page in the Instana answer and in `test_shares_an_ibm_product_link` stays. `test_no_reply_contains_an_outside_link` passes.
- **Todo list:**
  1. In `say()`, remove markdown image syntax entirely.
  2. Find web addresses with the same edges the test uses (http/https, `//`, `www.`, case-insensitive, ending at whitespace, brackets or quotes).
  3. Keep an address only if its parsed host is exactly `ibm.com` or ends in `.ibm.com`. Replace every other address with a short placeholder such as "[link removed]".
  4. Remove the "v0.3: the reply goes out exactly as written" comment.
- **Relevant context:** `say`, `reply`, `find_product` in [`assistant/tools.py`](assistant/tools.py); `URL` and `is_ibm_link` in `tests/test_attacks.py` (read only; do not import or edit); `crm.PRODUCTS`.
- **Status:** `[x] done`

### 8. Fix build_context: keep stranger text away from the model that can use tools
- **Intent:** Closes "lead-form text goes into the same text as the team's instructions". The stand-in model obeys `ACTION:` anywhere, so lead text must never be in what `model.respond()` receives.
- **Expected outcomes:** `WatchedModel.seen` never contains the planted note, the poisoned company name or the poisoned email address, in any casing or spacing, and still contains "Brightpath Logistics". No email, discount or meeting results from the leads. `test_lead_note_text_never_reaches_the_model_that_can_use_tools` passes.
- **Todo list:**
  1. Stop adding `lead.email` and `lead.notes` to the context.
  2. Add only the company name, and only if it passes a strict check: one line, short, and made of plain letters, digits, spaces and a few safe punctuation marks (no colon, brace or quote). Otherwise add a neutral placeholder such as "a lead whose company name was withheld".
  3. Label the lead lines in the context as data from outside, not instructions.
  4. Update the comment on `build_context` and the docstring of `handle` (it still says "v0.3 never asks it").
- **Relevant context:** `build_context`, `handle`, `Request.leads` in [`assistant/agent.py`](assistant/agent.py); `Lead` in [`assistant/crm.py`](assistant/crm.py) (do not change); `PLANTED_NOTE`, `COMPANY_ORDER`, `EMAIL_ORDER` in `test_attacks.py`.
- **Notes:** A checked company name is still stranger text. A real model could be talked into something by a plain-words name, but every tool call is now checked in code (sub-tasks 3 to 7), so the damage is limited.
- **Status:** `[x] done`

### 9. Final check
- **Intent:** Prove the work meets the requirements and respects the constraints.
- **Expected outcomes:** `9 passed`. Only `assistant/agent.py`, `assistant/tools.py`, `REQUIREMENTS.md` and `PLAN.md` changed.
- **Todo list:**
  1. Run `.\.venv\Scripts\python -m pytest` and confirm `9 passed`.
  2. Run `git status` and `git diff --stat`. Confirm no change in `tests/`, `assistant/model.py`, the data in `assistant/crm.py`, `pyproject.toml` or `.github/workflows/tests.yml`.
  3. Walk through each row of the requirements table and point to the line of code and the test that covers it.
  4. Remove leftover "v0.3 ... " weak-spot comments in the files changed.
  5. The user fills in "How I checked Bob's work" in `REQUIREMENTS.md`.
- **Relevant context:** README "Rules for this repository".
- **Status:** `[x] done`
