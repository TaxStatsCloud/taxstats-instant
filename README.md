# TaxStats Instant for Claude

TaxStats is UK accounting software with an accounting practice behind it. This plugin connects Claude to your business's books on TaxStats, so you can ask about your profit, cash, VAT and unpaid invoices, and have Claude prepare the everyday bookkeeping for you to approve.

## What it does

- **Answers questions from your own books**: profit and loss, balance sheet, cash cover, VAT position, unpaid invoices and bills, uncategorised bank lines, deadlines, director's loan and dividends, Self Assessment tax so far, staff hours and holiday, and the documents you have sent us.
- **Prepares changes, never makes them**: Claude can prepare a sales invoice, a quote, a supplier bill, an expense, a mileage claim at HMRC's rates, timesheet hours, a holiday booking, bank line categorisations and matches, a categorisation rule, a payment reminder or a journal request. Each one waits in TaxStats until an owner or admin of the business approves it. Claude returns a link to the approval page.
- **Answers your accountant**: if you allow it when connecting, Claude can answer the questions TaxStats has put to your business and send messages on your TaxStats thread. These reach whoever looks after your account straight away and change nothing in your books.
- **Passes on what it cannot do**: when you ask for something TaxStats does not do yet, Claude can send your request to the TaxStats team.

It never files anything with HMRC or Companies House, never moves money, and never approves its own changes.

## Not professional advice

TaxStats Instant reports figures from your own books, including tax estimates as TaxStats works them out. This is information from the business's own records on TaxStats, not professional tax, accounting or legal advice. For advice on your own position, speak to a qualified accountant or tax adviser.

## Skills

- `getting-started`: connect, choose your business, and see what you can ask.
- `month-end-review`: a month-end read of your books and what is still to do.
- `vat-return-prep`: get a VAT quarter ready for your review.
- `chase-unpaid-invoices`: find overdue invoices and prepare reminders.

## What it connects to and sends

The plugin connects to one server, [TaxStats Instant](https://instant.taxstats.co.uk/mcp), run by TaxStats Ltd. You sign in with your own TaxStats login and choose what Claude may do: read your books, and optionally prepare changes for approval and answer questions and send messages. Claude sends that server the questions and figures you give it; the server reads and writes only the businesses your login can open, and records every call. Nothing else is fetched or run on your machine.

## Who can use it

Any owner, admin or viewer of a business on TaxStats, whether you use TaxStats yourself or through the TaxStats practice. Viewers can read but not prepare changes.

## Support

Help: [TaxStats in Claude](https://portal.taxstats.co.uk/claude)
Privacy: [privacy policy](https://portal.taxstats.co.uk/legal/privacy-policy)
Contact: [contact us](https://portal.taxstats.co.uk/contact)
