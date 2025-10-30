# Technical Specification

## 🛠️ Tech Stack & Versions

### Core Framework
```typescript
Next.js 15.0.0 + App Router
React 19.0.0
TypeScript 5.5.0
Tailwind CSS 3.4.0
```

### Development & Quality
```typescript
Testing:
- Vitest 2.0.0 (Unit/Integration testing)
- React Testing Library 14.0.0
- Playwright 1.40.0 (E2E testing)
- @vitest/coverage-v8 (Coverage reporting)

Quality:
- ESLint 9.0.0
- Prettier 3.0.0
- TypeScript Strict Mode
- Husky (Git hooks)

Package Manager:
- pnpm 9.0.0
```

### Data Layer (Progress → Next Steps)
```typescript
// Week 1 (COMPLETED ✅)
- Database: Supabase (PostgreSQL) with global platform schema deployed
- ORM: Drizzle ORM with migrations and schema definitions
- API: tRPC routers and client configuration established  
- Auth: NextAuth with Supabase adapter configured
- State: React Query for server state management

// Database Schema Features (COMPLETED ✅):
- Multi-region support (country_code, currency fields)
- HK-first defaults with global expansion capability
- User language preferences
- Geographic indexing for performance

// Week 2 (NEXT PRIORITY 🎯)
- Implement user role acquisition flows (tenant/landlord)
- Build property search with geographic filtering
- Create unified adaptive dashboard
- Add demo data with HK properties
- Implement lease signing and property creation flows
```

### Internationalization ✅ FULLY IMPLEMENTED
```typescript
next-intl 4.4.0 (i18n framework) ✅ IMPLEMENTED
Supported Locales: ['en', 'zh-TW', 'zh-CN', 'ko', 'ja', 'hi'] ✅ ALL WORKING
Locale Files: public/locales/[language].json ✅ CONFIGURED
Middleware routing ✅ IMPLEMENTED
Dynamic [locale] routing ✅ IMPLEMENTED
Language selector component ✅ FUNCTIONAL
Production build validation ✅ COMPLETE
```

---

## 🏗️ Architecture Decisions

### File & Folder Structure
```
property-platform/
├── app/
│   ├── [locale]/                   # ✅ IMPLEMENTED - i18n dynamic routing
│   │   ├── layout.tsx
│   │   └── page.tsx
│   ├── api/                        # ✅ IMPLEMENTED - API routes
│   │   ├── auth/[...nextauth]/     # ✅ NextAuth configuration
│   │   ├── debug-env/              # Environment debugging
│   │   └── trpc/[trpc]/            # ✅ tRPC API route
├── public/
│   └── locales/                    # ✅ IMPLEMENTED - Translation files
│       ├── en.json                 # ✅ English
│       ├── zh-CN.json              # ✅ Simplified Chinese
│       ├── zh-TW.json              # ✅ Traditional Chinese
│       ├── ko.json                 # ✅ Korean
│       ├── ja.json                 # ✅ Japanese
│       └── hi.json                 # ✅ Hindi
├── lib/
│   ├── i18n/                       # ✅ IMPLEMENTED - i18n configuration
│   ├── db/                         # ✅ IMPLEMENTED - Database schema & client
│   ├── trpc/                       # ✅ IMPLEMENTED - tRPC configuration
│   └── auth.ts                     # ✅ IMPLEMENTED - Authentication utilities
├── drizzle/                        # ✅ IMPLEMENTED - Database migrations
└── components/
    └── language-selector.tsx       # ✅ IMPLEMENTED - Language switching
```

### Naming Conventions
- **Files**: kebab-case (`property-search.tsx`, `role-acquisition.ts`)
- **Components**: PascalCase (`PropertySearch`, `RoleAcquisition`)
- **Functions/Variables**: camelCase (`formatPrice`, `userRoles`)
- **Constants**: UPPER_SNAKE_CASE (`DEFAULT_PAGE_SIZE`, `USER_ROLES`)
- **Types/Interfaces**: PascalCase (`Property`, `UserRoles`)

### 🧠 AI Integration Layer 🆕
- Uses **LangChain** to orchestrate prompt flow, retrieval, and context injection
- Connects to **OpenAI GPT-4 API** for natural language understanding and response generation
- Retrieval-Augmented Generation (RAG) powered by **Supabase** as the vector store
- Cached responses for common queries to reduce latency and cost

### 🔐 Privacy & Cost Control 🆕
- No personally identifiable information (PII) sent to OpenAI
- Supabase tracks per-user AI query usage
- Daily query limits enforced via row counters
- Ad unlock flow triggers additional query credits
- Premium tier reserved for future advanced tools (not required for AI search)

### 🧱 Core Stack Recap (unchanged)
- Frontend: Next.js + Tailwind
- Backend: Supabase (PostgreSQL, Auth, Storage)
- AI Layer: LangChain + OpenAI
- Hosting: Vercel

### 🗺️ Geolocation & Mapping Integration ✅
- **Decision**: Integrate MapLibre GL JS for frontend map rendering and Mapbox Geocoding API for address-to-coordinate conversion.
- **Implementation**:
  - Property listing form includes address input.
  - On submission, backend calls Mapbox Geocoding API to retrieve `latitude` and `longitude`.
  - Coordinates stored in Supabase `properties` table.
  - Listing detail page includes `PropertyMap` component using MapLibre to render location marker.
  - Fallback logic handles geocoding failures (e.g., default map center or error message).
- **Benefit**: Enables intuitive, map-based property exploration without incurring Google Maps costs. Scalable, privacy-friendly, and compatible with international expansion.

### 🗺️ Role-Adaptive Map View ✅
- **Decision**: Build a dedicated map page with dynamic behavior based on user role
- **Implementation**: MapLibre GL JS renders markers for properties relevant to the user; mode selector allows switching between roles for multi-role users
- **Benefit**: Improves usability, supports operational workflows, and enhances property discovery across all user types

### 🧱 Schema Design Updates

#### 🏢 Multi-Vertical Property Schema 🆕
- **Update**: The `properties` table now includes a `propertyType` field to support residential, commercial, hospitality, and mixed-use listings.
- **Fields Added**:
  - `propertyType`: `'residential' | 'commercial' | 'hospitality' | 'mixed-use'`
  - `businessName`, `operatingHours`, `licenseNumber`, `floorNumber`, `unitNumber` (optional fields for non-residential units)
- **Purpose**: Enables future expansion into malls, hotels, office spaces, and other establishment property types without disrupting residential flows.
- **Status**: Implemented in schema; UI and workflows to be scoped for Phase 2

---

## 🎯 Testing Strategy (TDD/BDD)

### Test Pyramid Structure
```
        /¯¯¯¯¯¯¯¯¯\
       / E2E Tests \    (~10%) - Critical user journeys
      /¯¯¯¯¯¯¯¯¯¯¯¯¯\
     / Integration Tests \  (~20%) - Component interactions
    /¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯\
   /     Unit Tests       \  (~70%) - Utilities, pure functions
  /¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯\
```

### Test File Organization
```typescript
// Mirror source structure
src/
  components/
    property-search.tsx
    __tests__/
      property-search.test.tsx
  lib/
    role-acquisition.ts
    __tests__/
      role-acquisition.test.ts
```

### Testing Tools & Patterns
```typescript
// Unit Tests (Vitest + Testing Library)
import { render, screen, fireEvent } from '@testing-library/react'
import { describe, it, expect, vi } from 'vitest'

// Integration Tests
import userEvent from '@testing-library/user-event'

// E2E Tests (Playwright)
import { test, expect } from '@playwright/test'

// Mocking
vi.mock('../../lib/role-acquisition')
```

### BDD Test Structure
```typescript
describe('Role Acquisition System', () => {
  describe('When a user signs a lease', () => {
    it('should automatically assign tenant role', async () => {
      // Given: User is a prospect
      const user = createUser({ roles: { isProspect: true, isTenant: false } })
      
      // When: User signs a lease
      await user.signLease(property)
      
      // Then: User should have tenant role
      expect(user.roles.isTenant).toBe(true)
      expect(user.roles.isProspect).toBe(true) // Keep prospect role
    })
  })
})
```

### Ticketing System QA

- **Unit Tests**
  - Ticket creation, status transitions, and feedback submission
  - Escalation logic triggers after timeout thresholds
- **Integration Tests**
  - Role-based routing: tenant → landlord/manager
  - Feedback loop: ticket → rating → reputation update
- **E2E Tests**
  - Tenant submits issue → Manager resolves → Tenant submits feedback
  - Anonymous ticket submission and audit trail verification

### 🗺️ Geolocation & Mapping QA

- **Unit Tests**
  - Geocoding API response parsing
  - Coordinate validation and error handling
- **Integration Tests**
  - Property listing form → geocoding → Supabase insert
  - Map component renders correct marker from stored lat/lng
- **E2E Tests**
  - User creates listing → map appears on detail page
  - Fallback map shown if geocoding fails
- **Manual QA**
  - Cross-browser rendering of MapLibre
  - Mobile pinch/zoom and marker interaction
  - Accessibility audit for map controls  

### 🗺️ Map View QA

- **Unit Tests**
  - Role detection and mode selector logic
  - Marker rendering by status
- **Integration Tests**
  - Property data → map marker pipeline
  - Inquiry overlays and SLA status rendering
- **E2E Tests**
  - Multi-role user switches view modes
  - Prospect sees only vacant listings
  - Manager sees SLA overlays and ticket links  

### Reputation Mechanics QA

- **Score Calculation**
  - Aggregate responsiveness and feedback scores per provider
  - Weighting logic for recent vs. historical performance
- **Placement Logic**
  - Visibility boost for top-rated providers
  - Penalty thresholds for low responsiveness
- **Security & Integrity**
  - Prevent duplicate or spam feedback
  - Ensure ratings are immutable post-submission

### Manual QA & UAT

- **Tenant UAT**
  - Issue reporting flow, anonymity toggle, and feedback UX
- **Landlord UAT**
  - Ticket inbox, delegation options, and visibility controls
- **Manager UAT**
  - SLA tracking, resolution workflow, and reputation dashboard

---

## 🎨 UI/UX Specifications

### Design System Foundations
- **Primary Colors**: Blue (actions/trust), Green (success/verification), Purple (premium/partnerships)
- **Typography**: Inter font family with international character support
- **Spacing**: 4px base unit (Tailwind spacing scale)
- **Breakpoints**: Tailwind default (sm, md, lg, xl, 2xl)

### Trust & Verification Visual Language
- **Verification Badges**: Color-coded (gray → blue → green) based on trust level
- **Partnership Indicators**: Clear visual connections between partnered providers
- **Status Indicators**: Immediate visibility of verification status across all components

### Component Patterns
```typescript
// Consistent prop patterns with trust indicators
interface BaseComponentProps {
  className?: string
  children?: React.ReactNode
  'data-testid'?: string
  trustLevel?: 'unverified' | 'basic' | 'verified' | 'premium'
}

// Loading states with verification context
function PropertyGrid({ isLoading, properties, showVerificationStatus }) {
  if (isLoading) return <PropertyGridSkeleton />
  return (
    <div>
      {properties.map(property => (
        <PropertyCard 
          property={property}
          showVerificationBadge={showVerificationStatus}
        />
      ))}
    </div>
  )
}

// Trust badge component
function TrustBadge({ level, type = 'user' | 'property' | 'provider' }) {
  const config = trustConfig[level][type]
  return (
    <div className={`badge ${config.color} ${config.size}`}>
      {config.icon} {config.label}
    </div>
  )
}
```

### Accessibility Standards
- WCAG 2.1 AA compliance across all languages
- Keyboard navigation support with international key patterns
- Screen reader friendly with proper ARIA labels for verification status
- Color contrast ratios > 4.5:1 for all trust indicator colors
- RTL layout readiness for future language expansion

---

## 🌐 Internationalization Testing

### Language-Specific Test Scenarios

#### Language Switching Tests
```typescript
describe('Language Switching', () => {
  it('should maintain application state when changing languages', async () => {
    const user = userEvent.setup()
    render(<PropertySearch />)
    
    // Start in English
    expect(screen.getByText('Search Properties')).toBeInTheDocument()
    
    // Switch to Chinese
    await user.click(screen.getByLabelText('Language selector'))
    await user.click(screen.getByText('中文'))
    
    // Should maintain search context
    expect(screen.getByText('搜索房源')).toBeInTheDocument()
    expect(screen.getByTestId('search-results')).toBeInTheDocument()
  })
})
```

#### Localized Form Validation Tests
```typescript
describe('Localized Validation', () => {
  it('should show error messages in user language', async () => {
    const user = userEvent.setup()
    render(<ContactForm language="ko" />)
    
    await user.click(screen.getByText('보내기'))
    
    expect(screen.getByText('메시지를 입력해주세요')).toBeInTheDocument()
  })
})
```

#### RTL Language Considerations (Future)
```typescript
describe('RTL Language Support', () => {
  it('should adjust layout for RTL languages', () => {
    // Future: Arabic, Hebrew support
    const { container } = render(<Dashboard language="ar" />)
    expect(container).toHaveStyle('direction: rtl')
  })
})
```

---

## 🔐 Authentication & Authorization

### Role-Based Permission System
```typescript
interface UserRoles {
  isProspect: boolean  // Default for all users
  isTenant: boolean    // Acquired via lease signing
  isLandlord: boolean  // Acquired via property creation
}

// Permission checks
const canManageProperties = (roles: UserRoles) => roles.isLandlord
const canManageRentals = (roles: UserRoles) => roles.isTenant
const canBrowseProperties = (roles: UserRoles) => roles.isProspect // Always true
```

### Route Protection Patterns
```typescript
// Component-level protection
function TenantOnlySection({ userRoles, children }) {
  if (!userRoles.isTenant) return null
  return children
}

// Page-level protection (Middleware)
export function middleware(request) {
  const userRoles = getuserRoles(request)
  if (request.nextUrl.pathname.startsWith('/dashboard/rentals') && !userRoles.isTenant) {
    return redirect('/dashboard')
  }
}
```
---

## 🛡️ Trust & Safety Architecture

### Verification System
```typescript
interface TrustFramework {
  propertyVerification: {
    levels: ['UNVERIFIED', 'ATTESTED', 'DOCUMENT_VERIFIED', 'FULLY_VERIFIED']
    requirements: {
      ATTESTED: ['legal_declaration', 'address_validation']
      DOCUMENT_VERIFIED: ['ownership_documents', 'manual_review']
    }
  },
  providerVerification: {
    types: ['PROPERTY_MANAGER', 'PROPERTY_AGENT'] 
    restrictions: {
      MANAGER: ['lease_signing', 'legal_advice', 'property_sales']
      AGENT: ['ongoing_management', 'rent_collection', 'maintenance']
    }
  }
}
```

### Admin Dashboard Architecture
- **Separate admin route** (`/admin`) with role-based access
- **Moderation hub** for content and user management
- **Verification workflow** for service providers and partnerships
- **Analytics dashboard** for platform health monitoring

## 🌐 Internationalization Architecture

### File Structure for i18n
```
public/
  locales/
    en/
      common.json
      properties.json
      dashboard.json
    zh-TW/
      common.json
      properties.json
      dashboard.json
    zh-CN/
      common.json
      properties.json
      dashboard.json
    ko/
      common.json
      properties.json
      dashboard.json  
    ja/
      common.json
      properties.json
      dashboard.json
```

### i18n Implementation Pattern
```typescript
// Component usage
import { useTranslations } from 'next-intl'

function PropertyCard({ property }) {
  const t = useTranslations('properties')
  
  return (
    <div>
      <h3>{property.title}</h3>
      <button>{t('contactLandlord')}</button>
      <p>{t('bedrooms', { count: property.bedrooms })}</p>
    </div>
  )
}
```

### Implementation Patterns & Fallbacks

#### Language Detection Priority
1. User manual selection (highest priority)
2. User profile preference (if authenticated)
3. URL parameter persistence (current session)
4. Browser language detection
5. Default to English

#### Content Fallback Strategy
**If translation missing, show:**
1. Original content (if understandable)
2. English fallback with translation indicator
3. Placeholder with "Translation coming soon"

#### Performance Optimizations
- Bundle splitting by language
- Lazy loading of translation files  
- CDN for static locale files
- Caching strategies per language

---

## 🔧 Development Workflow

### Git Strategy
```bash
# Branch naming
feat/lease-signing-form
fix/tenant-role-acquisition
test/property-search-validation

# Commit conventions
feat: add lease signing form
fix: resolve tenant role trigger issue
test: add BDD tests for prospect journey
docs: update technical specifications
```

### Quality Gates
```bash
# Pre-commit hooks
pnpm type-check    # TypeScript validation
pnpm lint          # ESLint checks
pnpm test:unit     # Unit tests
pnpm test:related  # Tests for changed files

# PR Requirements
- All tests passing
- Code coverage maintained or improved
- TypeScript strict compliance
- ESLint warnings addressed
```

## 🎬 Demo Preparation Checklist

### Technical Preparation
- [ ] **Demo Data Module**: 5-7 realistic HK property listings
- [ ] **Demo Mode Toggle**: Environment-based data switching
- [ ] **Error Handling**: Graceful failovers for demo scenarios
- [ ] **Performance**: Smooth animations and transitions

### Content Preparation  
- [ ] **Property Images**: High-quality HK property photos
- [ ] **Translation Completeness**: All 6 languages for demo content
- [ ] **Lease Templates**: Professional-looking agreement forms
- [ ] **User Profiles**: Realistic demo user personas

### Presentation Preparation
- [ ] **Demo Script**: 10-minute timed presentation flow
- [ ] **Backup Slides**: Technical architecture, team, financials
- [ ] **Q&A Preparation**: Anticipated investor questions
- [ ] **Rehearsal**: Multiple practice runs with feedback

### Business Materials
- [ ] **Executive Summary**: 1-2 page investor overview
- [ ] **Pitch Deck**: 10-12 slide presentation
- [ ] **Financial Projections**: 3-year revenue and expense forecasts
- [ ] **Team Profiles**: Founder and key team member CVs
---

## 📈 Performance Targets

### Core Web Vitals
- **LCP**: < 2.5s
- **FID**: < 100ms  
- **CLS**: < 0.1

### Bundle Size
- Initial load: < 100kB
- First Contentful Paint: < 1.5s
- Code splitting by routes and features

### Caching Strategy
- Static generation for property listings
- ISR for property detail pages
- Client-side caching for user-specific data

## 📊 Internationalization Success Metrics

### Language Adoption & Performance
- **Primary Metric**: % of users using non-English interfaces (> 20% target)
- **Retention**: Do non-English users have similar retention to English users?
- **Completion**: Conversion rates by language (should be comparable)

### User Satisfaction & Support
- **CSAT Scores**: By language group
- **Support Tickets**: Language-related issues per 1000 users  
- **Feature Usage**: Are international features being utilized?

### Business Impact Metrics
- **Geographic Expansion**: User growth in target regions
- **Service Utilization**: Manager hiring across language barriers
- **Revenue**: Premium features adoption by language group

## 🎬 Demo & Proof-of-Concept Strategy

### Demo Data Architecture
```
// lib/demo-data.ts
export const demoProperties = [
  {
    id: 'prop-1',
    title: { en: 'Luxury Apartment in Central', 'zh-TW': '中環豪華公寓', ... },
    price: 28000,
    currency: 'HKD',
    location: { en: 'Central, Hong Kong', 'zh-TW': '香港中環', ... },
    features: ['Sea View', 'Gym', 'Pool'],
    landlord: { name: 'Zhang Wei', languages: ['en', 'zh-CN'] }
  }
  // 5-7 diverse HK properties
]

export const useDemoData = () => {
  const isDemo = process.env.NEXT_PUBLIC_DEMO_MODE === 'true'
  return { properties: isDemo ? demoProperties : realProperties, isDemo }
}
```

### Demo User Journeys

#### Story 1: International Prospect (Alex Chen)
- Browser: zh-TW → Views Central apartment in Traditional Chinese
- Action: Contacts landlord → Demonstrates cross-language communication

#### Story 2: Expat Tenant (Sarah Johnson)
- Browser: en → Filters "Pet Friendly + Near MTR"  
- Action: Signs lease → Shows automatic tenant role acquisition

#### Story 3: Local Investor (Mr. Wong)
- Browser: zh-CN → Lists Kowloon property
- Action: Becomes landlord → Demonstrates multi-role capabilities

## 🔄 Rating & Reputation System

### Phase 1 (Architecture)
- Data models support future rating system
- No UI components for ratings
- Database schema prepared for verified ratings only

### Phase 2 (Recommendations)  
- Simple 👍/👎 recommendation system
- Double-blind, transaction-verified ratings
- Role-specific reputation display

### Phase 3 (Full System)
- Multi-dimensional star ratings
- Service provider ratings
- Advanced reputation analytics

## 🤝 Partnership & Integration Architecture

### Property Manager API
```typescript
// Manager data integration endpoints
POST /api/partners/properties/bulk-import
GET  /api/partners/portfolio-analytics
POST /api/partners/tenants/invite
GET  /api/partners/performance-metrics
```

### Data Migration Framework
```typescript
export const dataImportConfig = {
  supportedFormats: ['CSV', 'Excel', 'JSON', 'REST API'],
  validation: {
    required: ['address', 'rent', 'propertyType', 'landlordContact'],
    autoMapping: ['location', 'amenities', 'images'],
    translation: ['description', 'features'] // AI-powered i18n
  },
  batchProcessing: {
    maxSize: 1000,
    parallelUploads: 5,
    progressTracking: true
  }
}
```

### Partner Dashboard Features
- Portfolio performance analytics
- Bulk property management
- Tenant communication tools
- Cross-language support coordination
- Service marketplace access

---

