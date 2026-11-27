# Equipment Loan | ServiceNow

I built this scoped application in my ServiceNow Personal Developer Instance
to practise application development through an equipment loan workflow.

A requester can find an available device, save a draft, and submit it for
approval. A manager can approve the request. When the device is returned,
the application records the return date and makes the equipment available again.

<img width="1910" height="393" alt="image" src="https://github.com/user-attachments/assets/a428ebc5-622e-436d-b620-383858413757" />

*The requester selected Approved, but the application blocked the update. Only a manager or an app administrator can approve a loan.*



## How it works

- The Equipment and Loan tables track inventory and requests.
- The LoanValidator Script Include checks equipment availability, overlapping
  reservations, and the requester's active loan count.
- Business Rules validate dates, enforce the 30-day limit, and prevent
  duplicate equipment serial numbers.
- Access Control Lists restrict which loans a requester can read and edit.
- The Register return UI Action triggers the return workflow.

## A scenario I tested

1. A requester saves a draft for an available laptop.
2. The requester tries to approve it. The application blocks the change.
3. The requester submits the same draft for approval.
4. A manager opens and approves the request.

I tested the requester and manager behaviour by impersonating separate users
in my Personal Developer Instance.

## Repository contents

- `update-sets/` — exported ServiceNow configuration, organised by phase.
- `screenshots/` — examples from the application running in my PDI.
