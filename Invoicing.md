Invoices (Invoice) contain Entries (InvoiceEntry)
Entries are composed of an entry from the Time table, Price, Qty, Details

An entry for time worked would be:
Time, Price (Selected from BillingRates or entered), Qty and Details

An entry for an expense would be:
Time? (null), Price (cost of expense), Qty and Details

Problem comes from the fact that expenses are incurred while handling a matter.  Need a way to enter expenses as incurred and have those stored up to invoicing time.  No reason to remove them after, just mark them as "billed" in some way.

So, need an expense table.  Will also need a way of tracing which times are billed and under what invoice.

Expense (inherits core) - (e.g., Copies made by 3rd party, filing fees, service fees, etc.)
* Id uuid
* Incurred timestamp
* Paid timestamp - NULLABLE
* Vendor text
* Amount money
* Details text

Fee (inherits core) - (e.g., Copying, Scanning, Faxing, Flat, etc.)
* Id uuid
* Incurred timestamp
* Amount money
* Details text

InvoiceExpense (inherits core)
* Id uuid
* Invoice uuid
* Expense uuid
* Amount money -- allows for adjusting at invoice time by allowing override of Expense.Amount

InvoiceFee (inherits core)
* Id uuid
* Invoice uuid
* Fee uuid
* Amount money -- allows for adjusting at invoice time by allowing override of Fee.Amount
* TaxAmount money

InvoiceTime (inherits core)
* Id uuid
* Invoice uuid
* Time uuid
* Quantity decimal -- allows for fractional qty (1.5 hours, etc.)
* PricePerUnit money
* Details text

Invoice (inherits core)
* Id uuid
* BillTo int -- Contact.Id
* Date timestamp
* Due timestamp
* Subtotal money
* TaxAmount money
* Total money

ExpenseMatter (inherits core)
* Id uuid
* Matter uuid
* Expense uuid

FeeMatter (inherits core)
* Id uuid
* Matter uuid
* Fee uuid
