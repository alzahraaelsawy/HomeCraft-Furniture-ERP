# Inventory Module

This page shows the Inventory module setup and workflows in Odoo for HomeCraft Furniture. Product categories and the product list are covered in the Purchase module repository: `<link-to-purchase-repo>`.

## Overview

The Inventory Overview has one card per operation type, grouped by warehouse. The Cairo warehouse has Receipts (1 to receive), Internal Transfers (1 to process), Delivery Orders (1 to deliver), and PoS Orders (1 to deliver). The Alexandria warehouse has Receipts with 3 operations grouped in 3 batches, and Internal Transfers.

![Inventory overview](screenshots/00-inventory-overview.png)

## Configuration

### Warehouses
The company has three warehouses: Cairo, Alexandria, and Assiut. Each warehouse has its own stock location: CAI/Stock, ALX/Stock, and AST/Stock.
![Warehouses](screenshots/01-warehouses.png)

### Locations
There are 10 locations. Each warehouse has a virtual parent location (CAI, ALX, AST) and an internal stock location under it. The remaining locations are the system locations: Vendors, Customers, Production, and Inventory adjustment (type Inventory Loss). Stock is tracked at the warehouse level, without sub-locations.
![Locations](screenshots/02-locations.png)

### Operation Types
There are 11 operation types. Every warehouse has Receipts, Internal Transfers, and Delivery Orders, and the Cairo and Alexandria warehouses also have PoS Orders.
![Operation Types](screenshots/03-operation-types.png)

### Reordering Rules
There are 8 reordering rules on the three warehouses, each with a minimum and a maximum quantity. The report compares the on-hand and forecasted quantities with the rule, and the To Order column shows the quantity to buy. For the 3-Seater Sofa (Grey) in the Assiut warehouse, the on-hand quantity is 0, so the rule proposes an order of 5 units and shows the Order button.
![Reordering Rules](screenshots/05-reordering-rules.png)

## Operations

### Receipts
The Receipts list shows 81 receipts. Each receipt brings products from a vendor into the warehouse stock location and is linked to its purchase order in the Source Document column. For example, WH/IN/00042 receives purchase order P00057 from Royal Furniture into CAI/Stock, and the same purchase order is billed by BILL/2026/11/0003 in the Accounting module. WH/IN/00039 is a customer return: it brings products back from Customers to CAI/Stock as a return of delivery WH/OUT/00013.

![Receipts](screenshots/09-receipts.png)

### Delivery Orders
The Deliveries list shows 37 delivery orders from the warehouse stock locations to Customers, linked to the sales orders in the Source Document column. The list includes the three warehouses: Cairo (WH/OUT), Alexandria (ALX/OUT), and Assiut (AST/OUT, grouped in batch BATCH/OUT/00006), and a delivery from the point of sale (WH/POS/00001). The statuses are Done and Ready.

![Delivery Orders](screenshots/10-delivery-orders.png)

### Internal Transfers
Seven internal transfers move stock from the Cairo warehouse (CAI/Stock) to the Alexandria (ALX/Stock) and Assiut (AST/Stock) warehouses. Six transfers are Done and one is Ready.

![Internal Transfers](screenshots/11-internal-transfers.png)

### Physical Inventory
The Physical Inventory list shows 132 stock lines (product by location) with the on-hand quantity of each. The scheduled count date is December 31, and the Counted and Difference columns are empty because no count is pending.

![Physical Inventory](screenshots/12-physical-inventory.png)

## Reporting

### Stock
The Stock report lists 76 products with the unit cost, total value, on-hand quantity, free-to-use quantity, incoming quantity, and outgoing quantity. The History, Replenishment, and Locations buttons open the moves, the reordering rule, and the quantity by location of each product.

![Stock report](screenshots/14-stock-report.png)

The total row shows a stock value of 3,942,402.64 LE, with 704 units on hand, 696 free to use, 23 incoming, and 5 outgoing.

![Stock report totals](screenshots/14b-stock-report-totals.png)

### Moves History
The Moves History report lists every stock move with the date, reference, product, source, destination, quantity, and status. The report is filtered on Done and shows 376 moves. The moves in the screenshot are receipts of products from Vendors into CAI/Stock on December 2 (WH/IN/00043 to WH/IN/00046).

![Moves History](screenshots/16-moves-history.png)

### Forecasted Report
The Forecasted Report of the Bedside Table (small) in the Alexandria warehouse shows 5 units on hand, 0 incoming, and 3 outgoing, so the forecasted quantity is 2 units. The value on hand is 7,500 LE. The 3 outgoing units are reserved for sales order S00039 of Mohammed Ali in delivery ALX/OUT/00001. The Replenish and Update Quantity buttons are available on the same screen.

![Forecasted Report](screenshots/17-forecasted.png)
