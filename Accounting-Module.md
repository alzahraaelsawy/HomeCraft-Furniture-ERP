# Accounting Module

This page shows the Accounting module setup and workflows in Odoo for HomeCraft Furniture.

## Dashboard

The Accounting dashboard summarizes sales, purchases, and the bank and cash journals. The Bank card shows a balance of -645,163.65 LE and a Misc. Operations line of 2,100,000 LE; together they equal the 1,454,836.35 LE balance of account 101001 Bank in the General Ledger below.

![Accounting dashboard](screenshots/00-accounting-dashboard.png)

## Configuration

### Chart of Accounts
The chart of accounts lists 32 accounts with the code, name, type, and whether reconciliation is allowed.
![Chart of Accounts](screenshots/01-chart-of-accounts.png)

### Journals
There are 19 journals: Sales (INV), Purchases (BILL), bank journals (BNK1, BNK2, BNK3), a cash journal (CSH2), and miscellaneous journals for operations, deferred expenses, and loans. Each journal has its own sequence prefix and default account.
![Journals](screenshots/02-journals.png)

### Taxes
There are 30 sales and purchase taxes, including 14% VAT, zero-rated and exempt taxes, stamp tax, schedule taxes, and withholding taxes.
![Taxes](screenshots/03-taxes.png)

### Payment Terms
There are 11 payment terms, from Immediate Payment and fixed-day terms to end-of-month terms, an installment term (30% Now, Balance 60 Days), and an early-payment discount term (2/7 Net 30).
![Payment Terms](screenshots/04-payment-terms.png)

## Customer Invoices

The Invoices list shows 48 customer invoices with the statuses Paid, Posted, In Payment, and Reversed. It also includes credit notes (RINV), such as RINV/2026/00003, which has the same amount as the reversed invoice INV/2026/00033.

![Customer invoices](screenshots/05-customer-invoices-list.png)

Invoice INV/2026/00007 for Mariam Mahmoud: one 6-Seater Dining Table (12,500 LE untaxed, 1,750 LE VAT, 14,250 LE total). The invoice line is split by analytic distribution between the Cairo Branch (20%) and the Alex Branch (80%), and the invoice is fully paid.

![Paid invoice](screenshots/06-customer-invoice-posted.png)

## Vendor Bills

The Bills list shows 16 vendor bills and their payment status, including a reversal (RBILL/2026/10/0001). The three posted bills that are not yet paid total 210,292 LE.

![Vendor bills](screenshots/07b-vendor-bills-list.png)

Bill BILL/2026/11/0003 from Royal Furniture was created from purchase order P00057 (Purchases button). The lines are posted to 132100 Merchandise Inventory. Untaxed amount 44,040 LE, VAT 14% 6,165.60 LE, total 50,205.60 LE, and the bill is fully paid.

![Vendor bill](screenshots/07-vendor-bill.png)

Bill BILL/2026/12/0001 from Elegant Fabrics is still in Draft. It was created from purchase order P00063 with the Immediate Payment term: 5 Large Meeting Tables at 8,333.33 LE, 41,666.65 LE untaxed, 5,833.33 LE VAT, 47,499.98 LE total.

![Draft vendor bill](screenshots/07c-vendor-bill-draft.png)

## Journal Entries

The Journal Entries list shows 164 posted entries across all journals, including the loan reclassification entry MISC3/2026/12/0001 for 4,333,035.67 LE on the Loans journal.

![Journal entries](screenshots/10-journal-entries.png)

Entry PCSH2/2026/00003 on the Cash journal is the payment of invoice INV/2026/00036. It debits 101002 Outstanding Receipts and credits 102011 Accounts Receivable for 80,900.10 LE, and it is reconciled with the invoice.

![Journal entry](screenshots/10-journal-entry.png)

The General Ledger lists every account with its debit, credit, and balance for December 2026. The report is set to All Journals and posted entries.

![General Ledger](screenshots/11-general-ledger.png)

Seven entries dated December 31 are still in Draft, for a total of 4,351,065.46 LE. They are the depreciation of the CNC Router Machine (installments 2 and 3 of 3), the loan reclassification and the principal and interest installment for 12/2026, and the deferral entries of BILL/2026/10/0005, INV/2026/00027, and INV/2026/00026.

![Draft entries](screenshots/11b-unposted-entries.png)

## Trial Balance

The Trial Balance for December 2026 shows the initial balance, debit, credit, and end balance of each account. The report is set to posted entries; the banner notes that unposted journal entries also exist in the period.

![Trial Balance](screenshots/13-trial-balance.png)

The total row shows 4,983,083.62 LE in debit and 4,983,083.62 LE in credit, so the Trial Balance is balanced.

![Trial Balance totals](screenshots/13b-trial-balance-totals.png)

## Profit and Loss

The Profit and Loss report for 2026 shows revenue of 1,560,385.41 LE, operating expenses of 833,580.66 LE, an operating income of 646,369.20 LE, and a net profit of 646,207.96 LE. A banner notes that unposted journal entries also exist in the period.

![Profit and Loss](screenshots/14-profit-and-loss.png)

## Balance Sheet

The Balance Sheet as of 12/02/2026 shows total assets of 11,689,219.96 LE. Liabilities of 5,151,119.04 LE plus equity and earnings of 6,538,100.92 LE give the same total.

![Balance Sheet](screenshots/15-balance-sheet.png)

## Aged Receivable

The Aged Receivable report groups the customer balances by overdue period. The total receivable is 118,081.40 LE, the largest balance belongs to Modern Office Solutions (60,659.40 LE), and no balance is older than 60 days.

![Aged Receivable](screenshots/17-aged-receivable.png)

## Tax Return

The VAT Return (EG) for November 2026 shows standard-rated 14% sales with a base of 333,022.50 LE and a tax of 46,623.15 LE, and standard-rated 14% expenses with a base of 44,040 LE.

![Tax Return](screenshots/16-tax-report.png)

The input VAT of 6,165.60 LE is deducted from the output VAT of 46,623.15 LE, which gives a net VAT due of 40,457.55 LE.

![Net VAT due](screenshots/16b-tax-report-net.png)
