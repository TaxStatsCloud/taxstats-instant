---
name: getting-started
description: Use when someone first connects TaxStats or asks what they can do with their TaxStats books in Claude.
---

# Getting started with TaxStats

1. Call `list_my_businesses`. If the login holds more than one business, ask which one to work on and pass its `company_id` to every later call.
2. Say plainly what this login can do: `may_prepare_changes` is false for a viewer, who can read the books but cannot prepare changes.
3. Offer three or four questions that fit the business, for example:
   - "How did we do last month?" (`get_financial_summary`, `run_report`)
   - "Who owes us money?" (`list_unpaid_invoices`)
   - "What is left to reconcile?" (`get_uncategorised_lines`, `get_bank_reconciliation`)
   - "When is our next VAT return due?" (`get_company_deadlines`, `get_vat_position`)
   - "What questions are waiting for me?" (`list_questions_waiting`)
   - For a limited company: "How much is in my director's loan account?" (`get_directors_loan_and_dividends`)
   - For a Self Assessment customer: "How much tax do I owe so far?" (`get_sa_tax_so_far`)
4. Explain how changes work, once: Claude prepares a change and an owner or admin approves it in TaxStats from the link Claude gives. Nothing is changed in the books until then. Changes it can prepare include a quote for a customer (`prepare_quote`, saved as a draft and not sent) and a business mileage claim (`record_mileage`, at HMRC's approved rates, for the person asking).
5. Answers to questions (`answer_question`) and messages (`send_message`) are not changes: they reach whoever looks after the account straight away. They work only if the person ticked "Answer questions ... and send messages" when connecting; if a call is refused for that permission, tell them to disconnect and reconnect TaxStats and tick it.
6. Whenever you tell the person about their tax (what they owe, their VAT, a filing), say once: "This is information from the business's own records on TaxStats, not professional tax, accounting or legal advice. For advice on your own position, speak to a qualified accountant or tax adviser."

If the person asks for something no tool does, say so and offer `suggest_feature_to_taxstats` with their request in their own words.
