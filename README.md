# Materials inventory

Eventual Consistency.
- The idea that at the beginning it'll be slow going
- but over time it'll be tracked correctly.

Idempotency
- This means you never delete.
- It makes it a lot easier when you have the history.

Recommendations
- get access to the codebase.

## User Stories.
- Machinist
  - never touches inventory
- Front Office.
  - They're going to Create Supplier Purchase orders
  - Confirm recieving.
- Shipping and Receiving.
  - Do they put it on a shelf.
    - Recommendation.
      - Put a QR code or number and lebel all of your shelves.
      - You can put a number on the shelf.

## Process

### Creating in the inventory
- A client PO will create a Supplier Purchase Order.
- A supplier purchase order will create a Work Order
- A workorder will modify the material log to remove item
- Once the workorder is in a state that's complete.
- A work order will be used to create the shipping package
  - Shipping package.


## Base requirements here.

- can they uniquely identified
  - heat number
- categorize it
  - different types of metal
  - length and diameter
- suppliers

- current stock

- mill test reports
  - what temperature and what is the composition of the metal.

## Processes.

- What's existing.
  - You have all of the files stored of the suppliers in the past.

- Receive inventory.
  - Suppliers provide a shipping slip.
    - heat number (is for a batch)
    - quantity.
  - Mill Test report
    - the composition of the metal.
  - Price per piece.
  - What if there's a non compliance of the report if it's not what's expected.
  - Approvals.
    - Damage report (notify supplier)
      - This is going to be part of the acceptance process.
    - Wrong Heat number (this is unnacceptable. send back to client)

- Bringing things in.
  - OCR (optical character recognition.) of a file.
  - Are all of the slips the same?
    - yes (easier)
    - no (harder) this option.
      - everyone has own their own style.

- What happens to the metal?
  - The metal is modified to the requirements
    - heat treating
    - other random things.
    - This should be noted for the reports as well.

- Removing items from inventory.
  - is it an app is a computer is it when you receive a Purchase order from a client.
  - When you finish machining it.

- Miscellanous
  - Report of what's in the shop.
  - Total cost in the shop.

- Shipping off.
  - This is what already built do you have access to this.
    - Do you have access to the system only to the systems at the shop.
    - doesn't keep track and only logs the system.
  - A Purchase Order has an associated Work order.

- A Purchase order will always have one to many work Orders.
- You always use a Work Order to machine things
  - Drawing
  - Mill Test Report
  - Dimensional Reports? As you machine it.
  - Part Number
  - Heat Number
  - Quantity and finished length
- Can a work order have multiple Drawing/Mill Test Reports.


## Notes of stuff to take a look at.
- If you're generating files and you want to make it consistent you can use https://docxtpl.readthedocs.io/en/latest/ which is handy uses the