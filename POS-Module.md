# Point of Sale Module

This page shows the Point of Sale module setup and workflows in Odoo for HomeCraft Furniture.

## Configuration

### Dashboard
The Point of Sale dashboard has one card per shop: Cairo Branch and Alexandria Branch. Each card shows the Open Register button and the closing date and balance of the last session.
![Point of Sale dashboard](screenshots/pos-00-dashboard.png)

### Shop Settings
The Cairo Branch accepts Card and Cash payments. Automatically validate order is enabled, and so is Set Maximum Difference with an authorized difference of 100.00, which limits the difference between the expected and the counted money when the session is closed. Tips are enabled with the product [TIPS] Tips.
![Shop settings: payment](screenshots/pos-02-shop-settings.png)

The default sales tax is 14%, the default POS receivable account is 102012 Accounts Receivable (PoS), and the orders are recorded in the Point of Sale journal while the invoices are recorded in the Sales journal.
![Shop settings: accounting](screenshots/pos-02b-shop-settings-accounting.png)

The prices on receipts are tax-included. Price Control restricts the modification of prices to managers, and Line Discounts allow cashiers to set a discount per line. Global Discounts are enabled with the product [DISC] Discount at 10%, and the Promotions, Coupons, Gift Card & Loyalty Program option is enabled. Flexible Pricelists are not enabled.
![Shop settings: pricing](screenshots/pos-02c-shop-settings-pricing.png)

The operation type is Cairo: PoS Orders, which records the product pickings of the shop, and the inventory is updated in real time with each order. Allow Ship Later is not enabled.
![Shop settings: inventory](screenshots/pos-02d-shop-settings-inventory.png)

### Payment Methods
There are four payment methods. Card uses the Bank journal and is available in both shops. Customer Account has no journal. Cash uses the Cash Cairo Shop journal in the Cairo Branch, and Cash Alexandria uses the Cash Alexandria Shop journal in the Alexandria Branch.
![Payment Methods](screenshots/pos-03-payment-methods.png)

## Cashier

### Register
The cashier screen has the Register and Orders tabs, the product categories (Bedroom Furniture, dining room, seaters, and Storage & Organization), the product grid with a search field and a barcode scanner, the order lines on the left, and the Customer and Note buttons.
![Cashier](screenshots/pos-03-cashier-marked.png)

### Order
The order has three lines: Accent Armchair (8,208.00 LE), Contemporary TV Stand Console (9,690.00 LE), and Coffee Table (4,788.00 LE). The taxes are 2,786.00 LE and the total is 22,686.00 LE. The numpad has the Qty, %, and Price modes, and the Payment and Cash buttons are at the bottom.
![Order](screenshots/pos-04-order-marked.png)

### Discount
Selecting the Coffee Table line and using the % button applies a 10% discount, so the line becomes 4,309.20 LE. The taxes become 2,727.20 LE and the total becomes 22,207.20 LE.
![Discount](screenshots/pos-05-discount-marked.png)

### Payment
The payment screen shows the payment methods (Cash and Card), the amount due of 22,207.20 LE, the Cash payment line, and the change of 0.00 LE. The Customer, Invoice, and Tip buttons and the Validate button are on the left.
![Payment](screenshots/pos-06-payment-marked.png)

A second order for the customer Ahmed Hassan has the Invoice option enabled, and the total is 18,810.00 LE. The customer paid 20,000.00 LE in cash, and the screen shows the change.
![Payment with change](screenshots/pos-07-payment-change-marked.png)

### Receipt
After the payment, the screen shows Payment Successful with the buttons to print the receipt and to send it by email to the customer. The receipt shows the three product lines (Chest of Drawers (small), Contemporary TV Stand Console, and Dining Chair (Beige)), the subtotal of 16,500.00 LE, the VAT 14% of 2,310.00 LE, and the total of 18,810.00 LE.
![Receipt](screenshots/pos-08-receipt.png)

### Orders and Refunds
The Orders tab of the cashier lists the paid orders (21 orders), including the refund order 1032 (-205.20 LE). Selecting an order shows its lines and the Details, Invoice, and Print Receipt buttons, and the Refund button refunds the selected products.
![Orders screen](screenshots/pos-09-orders-screen.png)

## Sessions

### Closing Register
The Closing Register window shows 3 orders for a total of 59,827.20 LE. The cash section shows the opening balance of 234,504.00 LE, the payments in cash of 59,827.20 LE, and the counted cash of 294,331.20 LE, with a difference of 0.00 LE. The card payments are 0.00 LE. The Cash In/Out and Daily Sale buttons are available in the same window.
![Closing register](screenshots/pos-10-closing-register.png)

### Sessions List
The Sessions list shows 35 sessions with the starting balance, the ending balance, the theoretical closing balance, and the status, which is Closed & Posted for all of them. For example, the session Alexandria Branch/00034 started with 68,856.00 LE and closed with 114,969.00 LE, and the session Branch 1/00028 closed with 234,504.00 LE against a theoretical balance of 234,604.80 LE.
![Sessions](screenshots/pos-sessions-marked.png)

### Closing Entry
Closing the session creates the journal entry POSS/2026/12/0005 on the Point of Sale journal for the session Cairo Branch/00035. It credits 500001 Sales Account for 35,980.00 LE and 201017 VAT Output for 5,037.20 LE, debits 400100 Cost of Goods Sold and credits 132100 Merchandise Inventory for 25,360.00 LE, and debits 102012 Accounts Receivable (PoS) for the cash payments of 59,827.20 LE. The credit of 18,810.00 LE on the same account is the order that was invoiced to the customer. The total debit equals the total credit (85,187.20 LE).
![Closing entry](screenshots/pos-11-closing-entry.png)

## Orders and Reporting

### Orders
The Orders list shows 27 orders with the session, the date, the point of sale, the receipt number, the customer, the total, the status, and the invoice status. All the orders are Posted. The orders of the session Cairo Branch/00035 are 000001, 000002, and 000003, and order 000002 is Fully Invoiced. The order Branch 1 - 000028 REFUND is a refund of -205.20 LE.
![Orders list](screenshots/pos-12-orders-list.png)

### Orders Analysis
The Orders Analysis report shows the total price of the orders by product category. Home Accessories and Bedroom Furniture are the categories with the highest sales.
![Orders Analysis](screenshots/pos-13-orders-analysis.png)

Customer invoices are covered in the Sales Module screenshots, and the stock moves of the point of sale deliveries are covered in the Inventory Module screenshots.
