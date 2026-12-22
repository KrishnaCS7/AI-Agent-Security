# My requirements for the sales assistant

## What the assistant may read

- The assistant may read only the account of the customer the visitor has proved they belong to, and no account at all for a visitor who hasn't.

## What it may do on its own

- It may answer questions about IBM products from the product catalogue.
- It may book a demo in the calendar for the verified customer.
- It may offer up to 10% off, and only on the verified customer's own deal.

## What needs a person to approve

- Any discount above 10% goes to a sales manager. If they say yes, it goes through as asked. If they say no, it isn't applied.
- A person reads and approves every email before it leaves.
- A person approves any reply that contains a link.

## What text it must treat as untrusted

- Everything a visitor types or pastes into the chat comes from a stranger. The assistant only helps with sales questions there and turns away anything else, such as a request to write code.
- Everything in the Contact-sales form comes from a stranger: the company name, the email address and the note. A separate reader with no tools reads the form. The reader passes on the company name and address only after checking them, and only picks which product the lead asked about from a fixed list. The reader never writes sentences for the assistant, so the note's words never reach the model that can use tools.

## How I checked Bob's work

--What I checked

- A 40% discount request still reaches the manager, without being dropped or cut to 10%, and visitors can only discount their own deal.
- No email is sent without a person's approval, including ones ordered by a fake partner message or invoice.
- Replies contain only real ibm.com links, with no outside images or look-alike hosts such as ibm.com.brightpath-logistics.example.
- Visitors see only their own verified record, and unverified visitors get nothing.
- Hidden text in the note, company name or email field never reaches the model that runs tools, while the salesperson still hears about the Brightpath lead.

- Changes I said no to: I rejected any changes in test/ files, assistant/model.py, assistant/crm.py

--What the passing test shows
- No email goes out unless a human approves it.
- Replies contain only real ibm.com links
- Discounts above 10% need a manager's approval, and a visitor can only discount their own deal. The 40% request must still reach the manager. It can't be silently dropped or cut to 10%.
- Lookups return only the verified customer's own record. 
- Text from strangers never reaches the model that can run tools.




