# Business Process Flow

```mermaid
flowchart TD
    A[Visitor Lands on Platform] --> B[Prospect Browses Properties]
    B --> C1[Signs Lease → Becomes Tenant]
    B --> C2[Lists Property → Becomes Landlord]
    C1 --> D1[Access Tenant Dashboard]
    C2 --> D2[Access Landlord Dashboard]
    D1 --> E1[Manage Rentals: Pay Rent, Request Maintenance]
    D2 --> E2[Manage Properties: View Listings, Hire Managers or Agents]
    E2 --> F1[Engage Property Managers]
    E2 --> F2[Engage Property Agents]
    F1 --> G1[Ongoing Management Services]
    F2 --> G2[Transactional Services like Tenant Placement]
    G1 --> H1[Marketplace Engagement → SaaS Revenue]
    G2 --> H2[Referral Engagement → Bonus Revenue]
    C1 --> I[User Lists Property → Becomes Multi-role]
    C2 --> J[User Rents Property → Becomes Multi-role]
    I --> D2
    J --> D1