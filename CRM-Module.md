# CRM Module

This page shows the CRM module setup and workflows in Odoo for HomeCraft Furniture. Quotations, sales orders, and invoices are covered in the Sales module repository: `<link-to-sales-repo>`.

## Pipeline

The CRM Pipeline is a Kanban board with one column per stage: New, Qualified, Need Analysis, Proposal, Negotiation, Won, and Lost. Each column shows the total expected revenue of its opportunities, and each card shows the opportunity name, the expected revenue, the customer, the tags, the priority stars, the next activity, and the salesperson.

![CRM pipeline](screenshots/00-crm-pipeline.png)

## Configuration

### Stages
There are 7 stages. The Won stage is marked as a won stage, so an opportunity that reaches it is counted as won. The stages are shared by all sales teams.
![Stages](screenshots/01-stages.png)

### Sales Teams
There are 3 sales teams: Sales, Point of Sale, and B2B&Corporate Projects. The Sales and B2B&Corporate Projects teams have an email alias that creates leads from incoming emails. The B2B&Corporate Projects team handles the company and project opportunities.
![Sales Teams](screenshots/02-sales-teams.png)

## Opportunities

The list view shows 11 opportunities with a total expected revenue of 1,405,000 LE. Each opportunity has a contact, an email, a salesperson, an expected revenue, and a stage, and there are two opportunities in each of the stages New, Qualified, Need Analysis, Negotiation, and Won, and one in Lost.

![Opportunities list](screenshots/05-opportunities-list.png)

The opportunity Hotel Room Furniture for Nile Star Hotels is in the Negotiation stage, with an expected revenue of 250,000 LE and a probability of 70%. The Quotations button shows the linked quotation. The chatter records the creation of the opportunity, the change of the stage from New to Negotiation, the conversion from Lead to Opportunity, the move from the Sales team to the B2B&Corporate Projects team, and the email sent to the customer.

![Opportunity form](screenshots/06-opportunity-form.png)

### Activities
The My Activities view lists the 4 opportunities that have an activity, for a total expected revenue of 470,000 LE. Activities can be rescheduled, and the customer can be contacted by email or SMS from the same screen.
![Activities](screenshots/07-activities.png)

### Quotation from an Opportunity
The New Quotation button creates quotation S00040 from the opportunity Hotel Room Furniture. The quotation has 6 Single Bed (metal, Beige) and 5 Single Bed (metal, black), both at 9,800 LE with 14% VAT. The untaxed amount is 107,800 LE, the VAT is 15,092 LE, and the total is 122,892 LE, with a margin of 38,500 LE (35.71%). The payment term is Immediate and the pricelist is Default (EGP).

![Quotation from opportunity](screenshots/08-quotation-from-opportunity.png)

### Won and Lost
The Won filter shows the 2 won opportunities: Furnishing Residential Units (300,000 LE) and Bed Room Furniture (85,000 LE), for a total of 385,000 LE.

![Won opportunities](screenshots/09-won.png)

The Lost filter shows the lost opportunity Office&Reception Furniture of Blue Wave Tourism (90,000 LE), which has the LOST ribbon.

![Lost opportunities](screenshots/09b-lost.png)

## Reporting

### Pipeline Analysis
The Pipeline Analysis report shows the expected revenue of the opportunities in each stage: 210k LE in New, 225k LE in Qualified, 145k LE in Need Analysis, 330k LE in Negotiation, 385k LE in Won, and 110k LE in Lost. The report is filtered on Opportunities created in 2026.

![Pipeline Analysis](screenshots/10-pipeline-analysis.png)

### Forecast
The Forecast view groups the opportunities by expected closing month. The first column holds the opportunities without an expected closing date, and the other columns show December 2026 to March 2027. The amounts are weighted by the probability: for example, Hotel Room Furniture shows 175,000 LE, which is 250,000 LE at 70%. The December 2026 column totals 66,252 LE.

![Forecast](screenshots/11-forecast.png)
