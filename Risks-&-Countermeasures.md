## Browsing for available items #9

Risks:
- Must ensure accuracy of inventory data, and that inventory is only updated after checkout stage, not browsing.
- Must ensure that an instance of the database is always live, as all items are dynamically generated (via database), and the page could display nothing in case of failure.

Consequences:
- Loss of sales and customers.

Countermeasures:
- Perform database testing.

Risk Importance: High

## Managing your profile #29

Risks:
- Must be careful with database access through the front-end, and ensure no possible SQL injection (or other) potential attacks.
- Must ensure that only the authenticated user can access it's info, as there is sensitive information stored in this pages.
- Cannot allow users (of any kind) to manipulate certain data through the forms (ie primary or foreign keys).

Consequences:
- Loss of confidentiality, customers & sales.

Countermeasures:
- Hashing passwords
- Penetration tests (prevent SQL injection)

Risk Importance: High
