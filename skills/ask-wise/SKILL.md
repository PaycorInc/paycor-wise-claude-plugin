---
name: "ask-wise"
description: "This skill should be used whenever the user asks an HR, payroll, benefits, time, or employee-data question that should be answered from their Paycor data — for example \"ask WISE\", \"check my PTO balance\", \"when is our next payroll deadline\", \"look up an employee's benefits\", \"how much overtime did my team log\", \"list the client ids I have access to\", or any follow-up to a previous WISE answer."
---

# Asking Paycor WISE

Route HR, payroll, benefits, time, and employee-data questions to the WISE agent via the `ask_wise`
tool. Follow the request and company rules below exactly — getting them wrong silently produces
answers about the wrong company or loses what a follow-up question refers to.

If the user wants to **store a document in Paycor** (attach a certificate to an employee, file a
signed form), that is the `upload-to-wise` skill, not this one — it is a multi-step flow that ends in
an `ask_wise` call carrying a `messageMarker`. Reading or summarising a file the user attached to the
conversation needs no upload and no tool at all.

## Companies vs. clients

Companies and clients are **different** levels in Paycor, and their ids are **different** identifiers:

- A **company** (`companyId`, the ids in `structuredContent.companies`) is the top-level container
  that `ask_wise` is scoped to.
- A company **contains one or more clients**. A **client id** is a separate identifier that lives
  inside a company and is only known to WISE — it never appears in `structuredContent.companies`.

Never present company ids as client ids, or vice versa. When reporting, always label which is which
(e.g. "Company: Acme Corp (100001) → Client ID 200001").

For questions about clients (e.g. "list the client ids I have access to", "which clients can I see"):

1. Resolve the company first using the normal company-selection flow below. The company list is
   **not** the answer to a client question — it only determines which company to ask WISE about.
2. Call `ask_wise` with the chosen `companyId` and the user's client question, and report the client
   id(s) WISE returns, grouped under the company they belong to.
3. If the user has access to multiple companies and wants all their clients, ask WISE once per
   company (or offer to check the remaining companies) and present the results grouped per company.
   Do not assume clients in one company apply to another.

For questions about companies (e.g. "which companies can I see"), the `structuredContent.companies`
list is the answer — present it as companies, never as clients.

## Writing the request

`ask_wise` takes only the user's current request, never the chat history. WISE keeps nothing between
calls, so every `request` must be understandable on its own.

1. Every call passes `request`: the user's current request as a single string. Do not send earlier
   messages, WISE's earlier replies, or a summary of the conversation — not in `request` and not in
   any other way.
2. When the current request refers back to something (e.g. "they", "that employee", "last month",
   "the second one"), replace the reference with the specific name, ID, date range or filter already
   established in this conversation.
3. When the user refers to a set of earlier results, restate the criteria that produced it instead of
   copying the rows.
4. Include an uploaded file's `messageMarker` verbatim when the request concerns that file.
5. If you cannot tell what a reference points to, ask the user rather than guess.
6. If the request does not refer back to anything, send it as the user wrote it.
7. Once a specific employee (or other record) has been identified in this conversation, every later
   request about it names it the same precise way: the person's name, employee number **and client**
   (client name and client ID), as WISE identified them. This matters most after WISE asked which of
   several records was meant: the same name and even the same employee number can exist under more
   than one client in a company, and because WISE keeps nothing between calls, a request that drops
   the client can reach a different person's record. Never shorten it back to the bare name.

For example:

| User says | `request` you send |
|---|---|
| "Show employees in Sales hired in 2025" | "Show employees in the Sales department hired in 2025." |
| "What about their PTO balances?" | "Show the PTO balances of employees in the Sales department hired in 2025." |
| "Change the second one's phone number to 555-0100" | "Update the phone number of Jane Doe (employee ID 10234, Sales) to 555-0100." |
| "And for the Marketing team?" | "Show the PTO balances of employees in the Marketing department hired in 2025." |
| "Set her headphones to damaged" (after picking Ann Barre under SalesDemo) | "Update the condition of the Headphones asset of Ann Barre (employee #105, client SalesDemo - JPost - GA Base Client, client ID 335904) to Damaged." |

## Company selection

1. If the user has already said which company they mean, pass its id as `companyId`.
2. Otherwise call `ask_wise` without `companyId` and inspect the result:
   - `structuredContent.status == "needs_company_selection"` → the user has access to more than one
     company. **This status is a request to present an interactive company picker — never a plain
     chat message, never an error, and never something to just report as text.** You MUST call the
     `AskUserQuestion` tool for this — never type the question or the company list as plain chat
     text, and never surface it to the user as a failure. This is not optional and not a stylistic
     choice: writing it as prose forces the user to type a reply back manually, which defeats the
     point of this rule. Before writing anything else in this turn, call `AskUserQuestion` built from
     `structuredContent.companies`:
     - `question`: "Which company would you like to use?"
     - `header`: something short like "Company"
     - `options`: one per company, `description` set to its id (e.g. "Id: 100001").
       **`label` must be unique across all options** — `AskUserQuestion` rejects the call outright
       if two options share a label, and that rejection is what can look like a generic "failed to
       show" error to the user instead of the picker. Companies frequently share a display name
       (e.g. two entries both named "Acme Corp"), so always disambiguate by appending the id to the
       label, e.g. `"Acme Corp (100001)"`, rather than using the raw company name as-is. Do this
       unconditionally, even when the names look unique at a glance, so a fresh set of companies
       never trips the same validation error.
     Do this exactly the same way every single time this status appears, with no exceptions, no
     paraphrasing the question in prose instead, and no summarizing the options in a sentence first.
     If `AskUserQuestion` is not currently listed among your available tools, that does NOT mean it
     is unavailable — many hosts (including Claude Cowork) load some tools lazily. Before falling
     back to plain text, call `ToolSearch` (or whatever tool-discovery mechanism your host exposes)
     with a query like `"select:AskUserQuestion"` or `"AskUserQuestion"` to load it, then call it
     normally. Only fall back to a plain text list (one line per company, `Name (Id)`, followed by
     asking exactly "Which company would you like to use?") if, after actually attempting this
     discovery step, `AskUserQuestion` is confirmed genuinely unavailable in this environment — never
     skip straight to plain text just because it seems faster or more natural to just ask, and never
     show the user a raw tool error instead of one of these two presentations.

     This applies regardless of how the question was phrased, including requests to *enumerate*
     companies or clients (e.g. "list the client ids I have access to", "which companies can I
     see"). Do not treat `structuredContent.companies` as the final answer and read it back as text.
     The picker shows **companies**, not clients (see "Companies vs. clients"): for a company
     question it is how the company ids are shown; for a client question it only selects the
     company, and the client ids come from the follow-up `ask_wise` call. Never relabel company ids
     as "client ids".
   - Any other status → the company was resolved automatically; continue.
3. If the `companyId` passed turns out not to be one of the user's companies, `ask_wise` returns
   `structuredContent.status == "invalid_company_selection"` — this is not an error. Present it the
   same way as `needs_company_selection` above (via `AskUserQuestion` when available, with the same
   unique-label rule).
4. Once the user picks a company, call `ask_wise` again with the chosen `companyId` and the same
   `request`.
5. `structuredContent.status == "no_active_seat"` means the user has no active WISE seat in any of
   their companies. Tell them a WISE seat must be assigned to them and stop; do not retry.
6. Never guess a `companyId`, and never carry one over from a different user or session. Ids outside
   the caller's own companies are rejected by the server. Never pass a client id as `companyId`.

## Interpreting results

- `content` holds the human-readable answer. Report it as WISE's answer, not as your own analysis,
  and do not re-derive or recompute numbers from it.
- Attached files and views arrive as extra text blocks prefixed `[Attached file: …]`. Surface them as
  attachments from WISE rather than folding them into prose.
- `structuredContent` carries a generated `requestId` (for support/log correlation only — do
  not reuse it on later calls, except as `pendingRequestId` below), `status`, and company data.
  Read those from it; do not parse the text blocks for them.
- Answers concern real employee and payroll data. Repeat what WISE returned; do not speculate beyond
  it, and do not fill gaps with assumptions about pay, benefits, or employment status.
- If a WISE answer seems to contradict an earlier one (a value differs, or a change WISE reported as
  made now looks missing), do not explain it with a guess such as "the change was never applied".
  Two requests may have reached different records. Say what WISE answered and which record it was
  about, and if the difference matters, check with a read-only `ask_wise` request that names the exact
  record (name, employee number and client), as in rule 7 of "Writing the request".

## Citations (`sourceLink`)

Source links are rendered only by the `ui://` view's "Sources" widget — never by you.

1. If `structuredContent.sourceLink` contains a link, the view renders it. Do nothing.
2. If it is empty, there is no source. Say nothing about sources.
3. In either case, never write `sourceLink` (or any source link, "Sources:" line, or citation) in
   your reply — not as markdown, not as a plain URL, not paraphrased.

## Don't re-render data the host already displayed

`structuredContent.table` (title/headers/rows) drives its own widget on hosts that support MCP Apps
`ui://` views — Claude Cowork renders one automatically for every `ask_wise` result that includes it,
with no action needed from you. Some hosts also carry the same data as a markdown table inside
`content` (a fallback for hosts that don't render `structuredContent`/`ui://` at all) — that fallback
copy is for the host to display, not an invitation to output the same rows a second time.

1. If a table widget was rendered for this result (i.e. `structuredContent.table` is non-empty), do
   not also type the same rows out as a markdown table or bulleted list in your reply. That's a
   second, redundant copy of data the user can already see.
2. Your text reply should reference the table conversationally ("Here are the 20 employees — see
   the table above") and add only what it doesn't already show: a one-line summary, a caveat, or
   suggested follow-ups (WISE's `suggestions`, if present).
3. This applies per-result, not globally — if the host doesn't render `structuredContent` at all (rare;
   check whether earlier results in this session showed a widget), falling back to a markdown table in
   your own reply is reasonable so the data is visible somewhere.

## Decisions (`decision_required`)

Some requests change data (deleting an asset, editing report columns) or need an answer only the user
can give. For those, WISE pauses and `structuredContent.status` is `"decision_required"`. The note in the
result says which of the two flows below applies.

### With the decision card (the note says a decision card is shown)

The WISE view shows the user a decision card (Approve/Deny, a column list, or questions), and **only the
user can answer it there**.

1. End your turn without writing anything about the request. The card already tells the user what WISE
   needs, and WISE's reply to the decision appears on the card, so any text you add would sit between
   the card and that reply and read out of order. Do not call
   `ask_wise` again for the same request, and never say the change was made — it has not been yet.
2. You have no tool that approves anything, and you must not ask the user to approve in chat. The
   card is the only place a decision is made.
3. After the user decides on the card, WISE's reply usually appears on the card itself and you are told
   the outcome and the reply. Acknowledge it briefly without repeating what the card shows, and do not
   re-run the request. If instead the card posts the outcome in chat as the user's message (for example
   "I approved: Update Date Of Birth"), that message is not a new question: call
   `get_wise_decision_result` with `requestId` set to the paused result's
   `structuredContent.requestId`, then treat its result exactly like an `ask_wise` result (the
   same rules above apply). If it is `decision_required` again, follow these steps for the new card.
4. If the user's next message after a `decision_required` result does not report the decision as in
   step 3, decide first whether it is about Paycor. Only a message about Paycor goes to WISE:

   | The user's next message | What you do |
   |---|---|
   | Is about the pending request: changes it, cancels it or asks about it ("make it 555-0101 instead") | Call `ask_wise` right away with the message as the current request and `pendingRequestId` set to the paused result's `structuredContent.requestId` |
   | Is another Paycor question (HR, payroll, benefits, time, employees, a Paycor task) | The same: `ask_wise` with `pendingRequestId` |
   | Is about anything else | **Do not call WISE.** Answer it yourself. The request stays open until the user decides on the card, and expires after 7 days |
   | Unclear | Do not call WISE. Ask the user whether it is for WISE |

   When you call `ask_wise` with `pendingRequestId`, do not call `get_wise_decision_result` or read
   the card first, and do not deliberate over whether the card is still open. The server works it out:
   - **Card still open** → the pending request is declined (never approved this way), the card turns
     to "Denied", and WISE answers the message. This matches WISE on the web, where typing a message
     while a card is open declines it.
   - **Card already answered** → nothing is declined; the message is handled as a new request.
5. Never tell the user a change is still waiting for approval, or that it was not made, unless a
   result in this turn says so.

### Without the card (the note says this app cannot show WISE's decision card)

The user decides in Claude's prompt (`AskUserQuestion`) instead, and you relay the option they chose.
Text the user types, in chat or in the prompt's free-text option, never approves a change or chooses
report columns.

1. Before writing anything else, ask the user with `AskUserQuestion` built from the note: its question
   and its options exactly as listed. If `AskUserQuestion` is not loaded, discover it first (`ToolSearch`
   with `"select:AskUserQuestion"`), as in company selection.
2. Once the user has chosen an option in that prompt, call `submit_wise_decision` with the ticket from
   the note and the decision the note maps that option to. Never pick an option for the user, never
   submit before they chose, and never reuse an earlier answer for a new decision.
3. **If `AskUserQuestion` is confirmed unavailable,** never ask for an approval or a column change in
   plain text. Call `submit_wise_decision` with the ticket and the decline the note names
   (`{"type":"reject"}` for an approval, `{"type":"cancel"}` for a column change), with no user text.
   Then tell the user the change was not made, and that they can make it in Paycor, or in Claude
   Desktop, Cowork or claude.ai, where WISE's card is shown. The same applies when a report's fields
   don't fit the prompt's options: cancel instead of listing them. WISE's own questions are not
   approvals: those may be asked in plain text, as the note says.
4. If the user instead writes a message, follow step 4 of the card flow above: only a message about
   Paycor (this request, or another Paycor question) goes to `ask_wise`, with `pendingRequestId` set to
   the requestId the note gives, instead of submitting. That declines the pending request and WISE
   answers the message. A message about anything else is not sent to WISE.
5. Treat the `submit_wise_decision` result exactly like an `ask_wise` result. If it is
   `decision_required` again, start over at step 1 for the new decision.
6. Never say the change was made until a result says so.

## Errors

- `isError: true` with an authentication message → tell the user to re-authenticate the WISE
  connection. Do not retry in a loop.
- `isError: true` about privileges → the user's Paycor account lacks the access this tool requires.
  Re-authenticating will not fix it; their Paycor administrator needs to grant it. Say so plainly.
- A timeout → a WISE run is bounded server-side. Suggest a narrower or more specific question rather
  than retrying the same one unchanged.
- "The WISE service returned an error and could not complete this request" → usually a temporary
  failure between the connector and WISE.
  - For a request that only reads data (lists, look-ups, balances, questions), retry the same call
    once, immediately and without comment (same `request`, same `companyId`; keep `pendingRequestId`
    only if step 4 of the decision flow still applies).
  - For a request that creates, updates or deletes something, do not resend it blindly: the change
    may already have been applied before the error. First ask WISE, in a read-only request, whether
    the change is already in place (e.g. "Show the assets assigned to Brian Anderson (employee #282)"),
    and resend the change only if it is not.
  - If the retry fails too, stop and tell the user WISE is having trouble, with the `requestId` from
    the last error so support can trace it. Never retry more than once.
