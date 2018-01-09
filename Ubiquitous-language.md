## Domain
**User (AppUser)** - application user who can submit or review documents based on role. 

**Role (UserRole)** - role of a User that determines what he can do.

Roles:
* **Customer** - default role. A User can create documents and submit them for review
* **Operator** - checks documents for errors before Expert review
* **Expert** - accepts or declines the requests in documents. Expert can also perform actions of Operator and check documents for errors

**Document** - request that is processed by Users. For now Document contents are Title and Body in plain text 

**Document Author** - a User that has created the Document

**Review** - the process of changing the Document Status by users of different Roles

**Document Status** - value that determines the stage of Document review by Users

Document Statuses:
* **Created** - document has been created by a User and not yet submitted for review and can be edited
* **Submitted** - the Author has submitted document and it's now available for Operator review
* **Rejected** - the Operator has found errors in the Document. The Author can edit the Document to fix errors and Submit it again for Operator review
* **Approved** - Operator has reviewed the Document and it doesn't have errors and can be Reviewed by an Expert
* **Accepted** - the Expert has reviewed the Approved Document and accepts the request
* **Declined** - the Expert has reviewed the Approved Document and declines the request

**Status Change**  - entity that represents the specific change of Document Status (stage of the Review). Contains Status that the Document has been changed to, User that has changed the status, date and time of the change and optional **Message** that provides reasoning of the change

## Infrastructure
**AppIdentityUser** and **AppIdentityRole** are not part of the domain and are used for authentication in the application layer