# fiskl

Connects Claude to your Fiskl accounting data, and adds the domain expertise to work
with it correctly.

This repo is the published build of the `fiskl` production plugin. Source of truth,
build tooling, and the staging (sandbox) variant live in Fiskl's internal repo; this repo
holds only the plugin contents Anthropic's marketplace pulls in for review and serving.

## What the Fiskl server's tools can do

The plugin connects Claude to one remote MCP server, `https://my.fiskl.com/mcp`, run by Fiskl.
You sign in with your Fiskl account and choose on the consent screen which scopes to
grant. The first time you connect, the read scopes are ticked and the write scopes are
not; a write scope starts ticked only if you granted it before or a tool has just asked
for it. A tool works only when your Fiskl role and the granted scopes both allow it, with
one exception: `request_fiskl_feature` needs no scope and works on any connection.

**Read.** Clients, vendors, products, invoices, recurring invoices, quotes, credit notes,
purchase orders, payments, prepayments, ledger transactions and their attachments, fixed
assets, the chart of accounts, taxes and tax registrations, stock, the audit trail, email
delivery history and the financial reports (profit and loss, balance sheet, trial
balance, cash flow, ratios, aging, general ledger, tax report).
`get_transaction_attachment_download_url` returns a link that downloads one attachment
for five minutes without signing in; anyone who has the link in that time can use it.

**Create and change.** With write scopes the tools create clients, vendors, products,
invoices, draft credit notes, ledger transactions and fixed assets, and update clients,
vendors, products, draft invoices and transactions. An update overwrites the values
already stored; `update_invoice` and `update_transaction` replace every field and line.

**Send email outside your company.** These tools send real email to people outside your
company, and a sent email cannot be recalled. The recipient is not limited to the address
stored for the client:

- `send_invoice` emails the invoice and marks it Sent. It goes to the client's primary
  email unless another address is given; any address can be given, with CC and BCC
  addresses on plans that include them, and a free-text message written by Claude.
- `issue_credit_note` finalises a credit note, which posts it to your books and cannot
  be edited afterwards. When a recipient address is given it also emails the credit note
  to that address, with an optional free-text message.
- `resume_recurring_invoice` restarts a paused recurring invoice. If invoice dates were
  missed while it was paused, those invoices are issued, and emailed to the client when
  auto-send is on. One that is already past its due date also sends the client its
  overdue reminders.

**Take payment.** `resume_recurring_invoice` can lead to your client being charged: an
invoice it issues that is already past its due date is charged to the client's saved card
or Direct Debit mandate, when the invoice offers that payment method. `record_payment`,
`mark_invoice_paid`, `apply_credit_note`, `refund_credit_note`, `record_prepayment`,
`apply_prepayment` and `refund_prepayment` record in your books a payment, prepayment or
refund that happened elsewhere; they do not move money.

**Delete.** `remove_transaction_attachment` detaches a file from a transaction; it comes
back only by uploading it again. No tool deletes a whole client, vendor, product,
invoice, payment or transaction, but `update_invoice` and `update_transaction` drop any
line you do not send back.

**Upload files.** `create_expense_upload` and `attach_file_to_transaction` return a
single-use link for sending a receipt, supplier bill or supporting document to Fiskl. An
expense upload is read by Fiskl's AI expense scanner and, depending on your company's
settings, becomes a bill draft or an Accounts Payable transaction posted to your books.
There is no preview of what the scan will record.

**Send a feature request to Fiskl.** `request_fiskl_feature` sends the Fiskl team a
description of something the tools could not do. The text is written by Claude and is
free-form, so it can contain whatever Claude puts in it; the tool's instructions ask
Claude to get your agreement first and to describe the capability, not your data.

**Change access.** No tool creates users, changes roles or permissions, or manages API
keys or connections.

## Keeping you in the loop

Fiskl holds your financial records, so writes are meant to happen with you watching.
These are the safeguards, and where each one stops:

- **Write access is opt-in.** Each write scope is granted, or not, on the consent screen.
  `request_fiskl_feature` is outside this: it needs no scope.
- **Fiskl's own rules apply.** A tool call goes through the same permission checks,
  validation and accounting lock dates as the Fiskl app.
- **Claude's permission prompts.** Whether Claude asks before calling a tool depends on
  your Claude permission settings; a tool you have allowed without asking is called
  without a prompt. Each tool declares whether it only reads or can change data.
- **The skills tell Claude to show a preview and get a yes** before it creates a manual
  entry. That is an instruction to Claude, not something the server checks.

Invoices, ledger transactions and fixed assets each have a preview tool that calculates
the result without saving, and the skills tell Claude to show you that preview and get
your go-ahead before creating. The other writes (clients, vendors, products, payments,
prepayments, credit notes, receipt and bill scans, updates to an existing record, sending
an invoice, resuming a recurring invoice, removing an attachment) have no preview. The skills and tool descriptions are
instructions to Claude, not controls: the server does not require a preview or a
confirmation before any write, so a create tool can be called without one. What Claude
asks before calling a tool depends on your Claude permission settings. Grant only the scopes you want Claude to use.

## Privacy

Whatever a tool returns from your Fiskl company is passed to Claude as part of your
conversation. What Claude sends to a tool is stored by Fiskl as part of your company's
records: the entries it creates and the files you upload.

Some of it leaves your Fiskl company:

- **Email.** An invoice or credit note, and any message Claude writes with it, is sent
  to the recipient, CC and BCC addresses given to the tool, which can be addresses
  outside your client list.
- **Feature requests.** The text of a feature request goes to the Fiskl team, not into
  your company's records. It is free-form, so it contains whatever Claude writes.
- **Download links.** An attachment download link works for five minutes for anyone who
  has it.

Fiskl's handling of your data is covered by the
[privacy policy](https://fiskl.com/privacy-policy).

## Example prompts

- "My gross margin dropped last quarter and I don't know why. Find the transactions
  behind it."
- "Check my books for last month: anything uncategorised, duplicated or missing tax?"
- "Record a 42.50 card payment to Staples for office supplies on 3 December. Show me the
  entry before you save it."

## Troubleshooting

- **"Missing required scope".** The connection was not granted the scope that tool needs.
  Reconnect the Fiskl connector and tick the scope on the consent screen.
- **A tool is missing after an update.** Disconnect and reconnect the connector so Claude
  reloads the tool list.
- **A write is refused.** The error names the field. A date inside a locked accounting
  period, or a feature your Fiskl plan does not include, is refused here as it is in the
  app.
- **Anything else:** support@fiskl.com.

See [help.fiskl.com](https://help.fiskl.com/integrations/public-api/connect-ai-assistant)
for setup and usage.
