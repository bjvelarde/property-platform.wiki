```mermaid
flowchart TD
    A[Visitor Lands on Platform] --> B[Prospect Browses Properties]
    B --> C1[Signs Lease → Becomes Tenant]
    B --> C2[Lists Property → Becomes Landlord]
    C1 --> D1[Access Tenant Dashboard]
    C2 --> D2[Access Landlord Dashboard]
    D1 --> E1[Manage Rentals: Pay Rent, Request Maintenance]
    D2 --> E2[Manage Properties: View Listings, Hire Managers]
    E2 --> F[Connect with Verified Property Managers]
    F --> G[Service Marketplace Engagement]
    G --> H[Revenue Generation via SaaS + Service Fees]
    C1 --> I[Potential to List Property → Multi-role User]
    C2 --> J[Potential to Rent Property → Multi-role User]
    I --> D2
    J --> D1
