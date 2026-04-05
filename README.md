SOFTWARE DESIGN DOCUMENT 

1. Domain Model
1.1 Core Domains
The system is divided into the following logical domains:
Lead & Ingestion Domain
Customer Domain (Account & Contact)
Opportunity Domain
Product & Pricing Domain
Quote & CPQ Domain
Contract Domain
Invoice & Billing Domain
User & Access Control Domain
Metadata & Configuration Domain
Automation & Workflow Domain
Integration Domain
Document Management Domain
Audit & Activity Domain
1.2 Domain Relationships
Lead → Account, Contact, Opportunity (conversion)
Account → Contacts, Opportunities, Contracts, Invoices
Opportunity → Quotes → QuoteLineItems
Quote (Ordered) → Contract → ContractLineItems
Contract → Invoice → InvoiceLineItems
Product → Pricebook → PricebookEntry → QuoteLineItem

2. Bounded Contexts / Modules
Each domain is implemented as a module (within modular monolith):
Module
Responsibility
lead-service
ingestion, enrichment, conversion
account-service
account + hierarchy
contact-service
contact management
opportunity-service
pipeline + stages
product-service
product + bundle
pricing-service
pricebook + price logic
quote-service
CPQ logic
contract-service
contract creation
invoice-service
invoice generation
metadata-service
dynamic fields, layouts
automation-service
triggers, flows
integration-service
connectors
document-service
file storage
auth-service
user + profile
audit-service
tracking


3. Detailed Object Model
3.1 Common System Fields (All Objects)
Field
Type
Notes
id
UUID
primary key
name
string
display
createdDate
timestamp
system
createdBy
userId
system
lastModifiedDate
timestamp
system
lastModifiedBy
userId
system
ownerId
userId
optional
status
enum
lifecycle
tenantId
UUID
multi-tenancy
version
int
optimistic locking


4. Field Definitions (Key Objects)
4.1 Lead
Field
Type
Required
Notes
firstName
string
no


lastName
string
yes


email
string
no


company
string
yes


status
enum
yes
New/Qualified
source
string
no


enrichmentStatus
enum
no


dedupeScore
decimal
no


externalId
string
no


customAttributes
JSON
no
extensible


4.2 Account
Field
Type
accountName
string
billingAddress
JSON
shippingAddress
JSON
parentAccountId
UUID
type
enum
billingEmail
string


4.3 Contact
Field
Type
firstName
string
lastName
string
email
string
phone
string
accountId
UUID
isPrimary
boolean


4.4 Opportunity
Field
Type
accountId
UUID
contactId
UUID
stage
enum
type
enum
amount
decimal
paymentTerms
enum
autoRenewal
boolean
closeDate
date


4.5 Product
Field
Type
productName
string
productType
enum
pricingModel
enum
unitType
enum
isBundle
boolean


4.6 PricebookEntry
Field
Type
productId
UUID
pricebookId
UUID
currency
string
unitPrice
decimal
effectiveFrom
date
effectiveTo
date


4.7 Quote
Field
Type
opportunityId
UUID
isOrdered
boolean
termMonths
int
startDate
date
totalAmount
decimal


4.8 QuoteLineItem
Field
Type
quoteId
UUID
productId
UUID
units
int
unitType
enum
listPrice
decimal
offeredPrice
decimal
discountPercent
decimal
discountAmount
decimal
totalPrice
decimal


4.9 Contract
Field
Type
accountId
UUID
opportunityId
UUID
startDate
date
endDate
date
totalAmount
decimal


4.10 Invoice
Field
Type
contractId
UUID
invoiceDate
date
totalAmount
decimal
currency
string
paymentMethod
string


5. Relationships and Cardinality
Account → Contacts (1:N)
Account → Opportunities (1:N)
Opportunity → Quotes (1:N)
Quote → QuoteLineItems (1:N)
Contract → ContractLineItems (1:N)
Contract → Invoice (1:N)

6. Validation Rules
Examples:
Opportunity cannot move to Closed Won without ordered Quote
Quote must have ≥ 1 QuoteLineItem
Contract must have startDate < endDate
Discount cannot exceed configurable threshold
Email must be valid format

7. State Machines / Lifecycle
7.1 Opportunity Stages
New → Qualified → Proposal → Negotiation → Closed Won / Lost
7.2 Quote
Draft → Proposed → Approved → Ordered
7.3 Contract
Draft → Active → Expired → Terminated
7.4 Invoice
Draft → Generated → Sent → Paid

8. Automation Engine Design
8.1 Structure
Trigger → Condition → Action → Execution

8.2 Execution Types
Sync (validation, defaulting)
Async (notifications, contract creation)
8.3 Example
Event: Opportunity Closed Won
Action:
Create Contract
Create ContractLineItems
Trigger Invoice workflow

9. Metadata Model Design
9.1 Entities
ObjectDefinition
FieldDefinition
LayoutDefinition
ValidationRule
FieldPermission
9.2 Storage
DynamoDB (JSON-based schema)

10. API Specification Outline
10.1 CRUD APIs
GET /accounts
POST /accounts
GET /accounts/{id}
PUT /accounts/{id}
DELETE /accounts/{id}

10.2 Special APIs
POST /leads/ingest
POST /leads/{id}/convert
POST /opportunities/{id}/close
POST /quotes/{id}/order
POST /contracts/generate
POST /invoices/generate


11. UI Page / Component Design
Pages
List Page
Detail Page
CPQ Editor
Admin Console
Components
DataTable
DynamicForm
RelatedList
QuoteGrid

12. CPQ Editor Detailed Design
Flow
Product Selection
Quote Builder
Save/Cancel/Edit
Pricing Calculation
TotalPrice = (ListPrice - Discount) * Units * Term

State
SelectedProducts
PricingState
DraftQuote

13. Pricing Engine Design
Inputs
Product
PricebookEntry
Units
Term
Discounts
Output
ListPrice
FinalPrice

14. Lead Ingestion Pipeline
Flow
API → Mapping → Validation → Deduplication → Store → Event

15. Lead Conversion Design
Lead → Account + Contact + Opportunity
Mapping driven by DataMapping config

16. Opportunity → Contract Automation
Trigger:
IF stage = Closed Won AND orderedQuote exists

Actions:
Create Contract
Copy fields
Create ContractLineItems

17. Invoice Generation Design
Trigger:
Contract Start Date
Flow:
Create Invoice
Create LineItems
Generate PDF
Send Email

18. Authorization Design
Profile → Object → Field permissions
Backend enforcement
UI conditional rendering

19. Error Handling Patterns
Retry (SQS)
Dead Letter Queue
Idempotency keys
Transaction rollback

20. Audit Model
Track:
Field changes
User actions
Automation execution

21. Logging & Observability
Structured logs
Metrics (API latency, errors)
Distributed tracing

22. Test Strategy
Unit tests
Integration tests
API tests
UI tests

23. Deployment Model
Dockerized services
ECS Fargate
CI/CD pipeline
Blue/green deployment

Summary
This design provides:
scalable architecture
flexible metadata-driven model
strong domain separation
event-driven workflows
enterprise-grade extensibility


