\# DispatchTracker requirements



\## Problem



A warehouse plans each day's van runs the day before. Each van has a pallet limit, and each run is a sequence of drops that the driver follows from a paper sheet. Problems seen in practice:



\- Customers want early, afternoon or evening delivery. A slip early in a run hurts the early-window customers most.

\- The order of drops is changed after the plan is made, and nobody can see which later stops are now at risk.

\- Some customers repeatedly delay the driver or are not in. The current fix is a phone call 10 to 20 minutes before arrival, which is too late to change anything.

\- Drivers sometimes collect payment at the drop and sometimes do not. Unpaid invoices are collected on a later run, and one stop can collect several invoices.



\## Users



\- Dispatcher: plans runs, assigns deliveries, reviews risks

\- Driver: follows a run and records arrival, departure and outcome

\- Manager (later): reviews customer reliability and balances



\## Scope



In scope: run planning, time-window and capacity checks, customer reliability, resequence impact, invoices and payments, printable driver sheet, role-based access.



Out of scope: route optimisation, live GPS tracking, real payments, real customer data.



\## Domain rules



\- A run is one driver and one van on one day, and has many deliveries (stops).

\- A driver can have many runs, normally one per day.

\- A delivery belongs to one run and one customer. It has a sequence position, a pallet count and a time window.

\- An invoice belongs to a customer. A payment is an amount collected against an invoice at a delivery.

\- An invoice can have many payments, which allows partial payment. A delivery can collect payments on many invoices.

\- An invoice balance is the amount due minus its payments. It is calculated and never stored.

\- A customer has a standing schedule: weekly or twice weekly, preferred days and a default time band.



\## Functional requirements



1\. Manage customers, vans and drivers.

2\. Create runs and add deliveries to them.

3\. Capacity check: total pallets on a run must not exceed the van limit.

4\. Window check: estimate arrival at each stop and flag any stop that falls outside its window, early windows first.

5\. Customer reliability: use past arrival and wait times and not-in outcomes to add a buffer to that customer's stop.

6\. Resequence impact: show which stops become at risk or safe when the order changes.

7\. Invoices and payments: record payments, and list a customer's outstanding invoices on the driver sheet.

8\. Printable driver sheet that mirrors the paper one.

9\. Roles: dispatcher and driver.



\## Non-functional requirements



\- Business rules are plain C# classes covered by unit tests.

\- Automated build and test on every pull request.

\- Only invented data is stored in the repository.



\## Open questions



\- How is travel time between stops estimated at first? Proposal: a typed-in table, with a map service later.

\- How are time bands defined in hours?

\- Which database to use. To be decided in an architecture decision record.

