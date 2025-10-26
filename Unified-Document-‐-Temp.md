# Property Management Platform

## 🏠 Welcome to Property Platform

A revolutionary property management platform where users naturally acquire roles through their actions rather than upfront decisions. Built with international users in mind from day one.

### 🌟 Core Philosophy
**Action-Based Role System** ✅ FOUNDATION ESTABLISHED - No confusing role selection screens. Users organically become:
- **Tenants** by signing leases [IN PROGRESS]
- **Landlords** by listing properties ✅ IMPLEMENTED  
- **Multi-role users** by doing both
- All while starting as **Prospects** exploring options ✅ IMPLEMENTED

### 🌍 International First ✅ IMPLEMENTED
Built with global users in mind, supporting:
- English (primary) ✅
- Traditional Chinese (zh-TW) ✅
- Simplified Chinese (zh-CN) ✅
- Korean (ko) ✅
- Japanese (ja) ✅
- Hindi (hi) ✅

---

## 📚 Documentation

### Strategic & Planning
- **[Project Overview](Project-Overview)** - Vision, business goals, architecture decisions
- **[Development Roadmap](Development-Roadmap)** - Complete timeline from MVP to mature platform

### Technical & Implementation  
- **[Technical Specifications](Technical-Specifications)** - Tech stack, architecture, coding standards, testing strategy
- **[Active Sprint](Active-Sprint)** - What we're working on RIGHT NOW

### User Experience
- **[User Journeys](User-Journeys)** - Detailed user flows, personas, international scenarios

---

## 🚀 Current Status

**Phase:** Week 1 MVP Foundation + Demo Preparation  
**Progress:** ~50% Complete  
**Focus:** Building user journey components and role acquisition flows

### What's Working ✅
- **Internationalization System**: Full i18n with 6 languages implemented and functional ✅
- **Global Database Schema**: Production-ready with country codes, multi-currency support, and language preferences ✅
- **Locale Infrastructure**: JSON translation files in `public/locales/` for en, zh-CN, zh-TW, ko, ja, hi ✅
- **Dynamic Routing**: Next.js App Router with `[locale]` parameter handling ✅
- **Language Selector Component**: Working locale switching with full page reload ✅
- **Database Foundation**: Drizzle ORM with global platform schema deployed to Supabase ✅
- **API Architecture**: tRPC routers and client configuration established ✅
- **Authentication Setup**: NextAuth with Supabase adapter configured ✅
- **Testing Infrastructure**: Vitest, React Testing Library with test utilities ✅
- **Code Quality**: ESLint, Prettier, TypeScript strict mode enforced ✅
- **Technical foundation complete** - Ready for user journey implementation

### What's NOT Implemented Yet ❌
- Prospect property browsing experience
- Unified adaptive dashboard  
- Landlord role acquisition (property creation)
- Tenant role acquisition (lease signing)
- Any user journey flows or UI components

### Next Priority 🎯
- Implement prospect property browsing experience
- Build unified adaptive dashboard
- Create property listing flow for landlord acquisition
- Implement lease signing for tenant acquisition
- Create demo data and presentation materials

### Demo Preparation for Investors 🎯
- [ ] **Fake Property Data**: Curated HK listings for demo purposes
- [ ] **Demo Mode Toggle**: Switch between sample/real data
- [ ] **Presentation Script**: 10-minute investor demo flow
- [ ] **Cyberport Application Package**: Business plan & financials

---

## 🚀 Go-to-Market & User Acquisition Strategy

### Phase 1: Property Manager Partnership Program
- [ ] **Partner Identification**: Target tech-savvy boutique managers
- [ ] **Value Proposition Development**: Operational efficiency + revenue opportunities  
- [ ] **Pilot Program Structure**: 3-month free tier with dedicated support
- [ ] **Data Migration Tools**: CSV/API import for existing portfolios
- [ ] **Co-marketing Framework**: Joint user acquisition campaigns

---

## 📞 Getting Started

New to the project? Start with:
1. **[Project Overview](Project-Overview)** - Understand the vision
2. **[Technical Specifications](Technical-Specifications)** - Review the architecture  
3. **[Active Sprint](Active-Sprint)** - See current work

Developing? Check:
- **[Coding Standards](Technical-Specifications#coding-standards)**
- **[Testing Strategy](Technical-Specifications#testing-strategy)**
- **[File Naming](Technical-Specifications#file-naming-conventions)**

---

# Project Overview

## 🏠 Property Management Platform

### Vision
A revolutionary property management platform where users naturally acquire roles through platform usage rather than upfront decisions. Users start as prospects and organically become tenants, landlords, or both based on their actions.

### Core Philosophy
**Action-Based Role System** 🟡 FOUNDATION READY - Technical infrastructure complete, user journeys pending:
- **Tenants** by signing leases ❌ NOT IMPLEMENTED
- **Landlords** by listing properties ❌ NOT IMPLEMENTED  
- **Multi-role users** by doing both ❌ NOT IMPLEMENTED
- All while starting as **Prospects** exploring options ❌ NOT IMPLEMENTED

### Key Differentiators
- **Unified Dashboard**: Single interface that adapts to user&apos;s current roles
- **Natural Progression**: Users discover landlord capabilities through usage, not configuration  
- **Service Marketplace**: Property managers as service providers, not user roles
- **Progressive Permissions**: Keep all acquired capabilities as you gain new roles
- **Global-first Design**: Built with localization from day one, supporting English, Traditional Chinese, Simplified Chinese, Korean, and Japanese

### 🎪 Launch Strategy & Initial Traction

#### Property Manager Partnership Approach
**Target Segments:**
- Tech-forward boutique managers (50-200 properties)
- International-focused agencies with expat expertise
- Progressive large agencies with digital transformation goals

**Incentive Structure:**
- Founding Partner Program with 3-month free platform access
- Reduced commission rates (5% vs industry standard 8-10%)
- Co-development input and feature prioritization
- Joint marketing and case study development

**Success Metrics:**
- 80% portfolio migration from pilot partners
- 30-day reduction in vacancy rates
- 25% increase in international tenant placements

---

## 🎯 Business Objectives

### Primary Goals
1. **User Experience**: Intuitive role discovery without decision paralysis
2. **Platform Growth**: Natural progression from renters to property investors
3. **Network Effects**: Multi-role users driving engagement across platform features
4. **Service Revenue**: Marketplace connecting landlords with professional managers

### Success Metrics

#### User Experience Success
- Low bounce rate for new signups (&lt; 30%)
- High conversion from prospect to tenant/landlord (&gt; 25%)
- Intuitive role discovery (user testing satisfaction &gt; 4/5)
- High retention for multi-role users (&gt; 60% 30-day retention)

#### Business Success  
- Active service marketplace usage (&gt; 15% of landlords hiring managers)
- Platform revenue from service fees (target: 5-10% of transaction volume)
- User lifetime value increase for multi-role users (2-3x single-role users)

#### Technical Success
- Smooth role acquisition triggers (zero user confusion)
- Dynamic UI adapting to user state (&lt; 100ms role-based updates)
- Scalable permission system (supporting 10k+ concurrent users)

### Trust & Safety Objectives
**User Confidence**
- 90% of users feel platform is trustworthy (user surveys)
- <1% fraudulent listing rate
- 24-hour response time for trust & safety issues

**Regulatory Compliance**
- 100% service provider license validation
- Clear capability boundaries enforced
- Audit trails for all admin actions

**Business Impact**  
- 25% higher engagement from verified users
- 40% premium feature adoption from verified providers
- 15% revenue from partnership featured placements

---

## 🌍 Internationalization Strategy

### Localization Approach
- **Primary Language**: English (development and default)
- **Supported Languages**: 
  - English (en) ✅
  - Traditional Chinese (zh-TW) ✅
  - Simplified Chinese (zh-CN) ✅
  - Korean (ko) ✅
  - Japanese (ja) ✅
  - Hindi (hi) ✅

### Implementation Philosophy
- **Built-in from Foundation**: Localization considered in initial architecture decisions
- **User Language Detection**: Automatic based on browser/device settings with manual override
- **Content Structure**: Separation of content from UI components
- **RTL Consideration**: Architecture ready for right-to-left languages if needed

### Business Impact
- **Market Reach**: Immediate access to major Asian property markets
- **User Trust**: Local language support builds credibility in international markets
- **Competitive Advantage**: Fewer property platforms offer comprehensive Asian language support

### Language Preference Strategy

#### Guest Users (Default: English)
- **Detection**: URL parameter only (`/ja`, `/ko`)
- **Persistence**: Session-only (resets on browser close)  
- **Storage**: No localStorage or cookies
- **Fallback**: Always English
- **Rationale**: Privacy-first approach, no unauthorized tracking

#### Authenticated Users
- **Detection**: User profile → URL → Browser → English
- **Persistence**: Permanent (saved to database)
- **Storage**: User profile + session
- **Benefits**: Cross-device synchronization, personalized experience

#### Business Benefits
- **Privacy Compliance**: GDPR-friendly approach
- **Conversion Optimization**: Language saving as sign-up incentive
- **User Experience**: Clear value proposition for registration
- **Technical Simplicity**: Reduced state management complexity

### Implementation Status ✅ COMPLETE
- **Locale Files**: JSON translation files in `public/locales/` for all 6 languages
- **Routing**: Dynamic `[locale]` routing with Next.js App Router
- **Middleware**: next-intl middleware handling locale detection and routing
- **Components**: Language selector with full locale switching capability
- **Production Ready**: SSG prerendering validated for all locale routes

### Current Implementation Status ✅
- **Language Detection**: URL parameter priority (`/ja`, `/ko`) with browser fallback
- **Persistence**: Session-based via URL routing (privacy-first approach)
- **Component**: Functional language selector with full locale switching
- **Technical**: Hydration issues resolved, ESLint compliance achieved

---

## 🏗️ Architecture Decisions

### Critical Technical Decisions

#### 1. Action-Based Role System ✅
- **Decision**: No upfront role selection
- **Implementation**: All users start as prospects, acquire roles through platform actions
- **Benefit**: Eliminates decision paralysis, mirrors real-world behavior

#### 2. Unified Dashboard ✅  
- **Decision**: Single dashboard route that adapts to user&apos;s roles
- **Implementation**: Dynamic navigation based on active roles
- **Benefit**: Consistent user experience, no context switching between roles

#### 3. Property Managers as Service Providers ✅
- **Decision**: Managers are service providers, not user roles
- **Implementation**: Marketplace connecting landlords with professional managers
- **Benefit**: Clear separation, service revenue model, professional onboarding

#### 4. Progressive Permission Model ✅
- **Decision**: Users keep all acquired capabilities
- **Implementation**: Permission escalation without downgrades
- **Benefit**: Encourages platform exploration, respects user investment

#### 5. Internationalization-First Architecture ✅
- **Decision**: Build with localization support from foundation
- **Implementation**: i18n framework integrated early, content separation patterns
- **Benefit**: Reduced technical debt, faster international market expansion

#### 6. Service Provider Architecture Foundation ✅
- **Decision**: Build service provider data models for Phase 2, provide static contact list for MVP
- **Implementation**: Static manager directory with contact info, prepared data structures for future marketplace
- **Benefit**: Validates demand without development complexity, informs Phase 2 feature prioritization

#### 7. Service Provider Type Distinction ✅
- **Decision**: Separate Property Managers (operational) from Property Agents (transactional)
- **Implementation**: Data models support both provider types with clear service differentiation
- **Benefit**: Matches real-world industry structure, enables specialized service offerings

#### 8. Global Platform Schema ✅
- **Decision**: Single unified database supporting multiple regions from launch
- **Implementation**: `country_code`, `currency`, `preferred_language` fields with HK defaults
- **Benefit**: Seamless expansion from HK to Singapore, Japan, etc. without schema changes

---

## 👥 Target Audience

#### Geographic Focus
- **Primary**: English-speaking markets (US, Canada, UK, Australia)
- **Secondary**: Asian markets (Taiwan, Hong Kong, China, South Korea, Japan)
- **User Base**: International property investors, expatriates, multilingual users

### Primary User Personas

#### 1. The Prospect
- **Description**: New user exploring rental options
- **Goals**: Find rental property, understand platform value
- **Journey**: Browse → Contact → Sign Lease → Become Tenant

#### 2. The Renter (Tenant)  
- **Description**: Active tenant managing rental life
- **Goals**: Pay rent, request maintenance, communicate with landlord
- **Acquisition**: Automatic upon lease signing

#### 3. The Property Owner (Landlord)
- **Description**: Individual property owner
- **Goals**: Manage properties, find tenants, hire managers
- **Acquisition**: Automatic upon property listing

#### 4. The Service Provider (Property Manager)
- **Description**: Professional property management service focused on ongoing operations
- **Goals**: Find long-term clients, manage property maintenance, handle tenant relations
- **Services**: Maintenance coordination, rent collection, tenant communications, financial reporting
- **Onboarding**: Verified professional account (Phase 2)
- **MVP Access**: Curated contact list for landlord connections

#### 5. The Transaction Specialist (Property Agent/Agency)
- **Description**: Real estate professionals focused on property transactions
- **Goals**: Facilitate sales/purchases, tenant placement, property listings
- **Services**: Tenant-find services, buyer/seller representation, property marketing, negotiations
- **Revenue Model**: Commission-based (vs. management fees)
- **Timeline**: Transaction-focused (vs. long-term management)
- **Onboarding**: Licensed professional verification (Phase 2+)
- **MVP Access**: Included in curated professional contact list

---

## 🛡️ Trust & Verification Framework

### Multi-Layer Trust Architecture
**Property Verification**
- Phase 1: Legal attestation + address validation (MVP)
- Phase 2: Document verification + public records cross-reference
- Phase 3: Comprehensive verification with insurance backing

**Service Provider Verification** 
- License validation with jurisdictional compliance
- Freemium model: Free basic verification → Paid business features
- Capability restrictions based on professional licensing

**Prospect Verification**
- No upfront verification barriers
- Progressive, incentive-based verification through platform engagement
- Verification unlocks benefits rather than blocking access

**Verified Partnerships**
- Manager ↔ Agency collaboration networks
- Cross-service provider trust clusters
- Admin-verified partnership badges for enhanced credibility

---

## 🚀 Growth Strategy

### User Acquisition Funnel
```
Visitor → Prospect → [Browse Properties] → Optional Paths
     ↓                      ↓
   "Find Rental"        "List Property"
     ↓                      ↓
  Tenant Role           Landlord Role
     ↓                      ↓
[My Rentals]           [My Properties]
```

### Network Effects
- **Tenants becoming Landlords**: Natural progression as users build wealth
- **Landlords hiring Managers**: Platform revenue through service marketplace  
- **Multi-role Engagement**: Increased platform stickiness and lifetime value
- **Referral Opportunities**: Satisfied users referring other property stakeholders

### Monetization Strategy
1. **Service Marketplace Fees**: Percentage of manager service contracts
2. **Premium Features**: Advanced analytics, portfolio management
3. **Partner Integrations**: Insurance, screening services, maintenance providers

---

## 📈 Success Vision

### Short-term (3-6 months)
- Fully functional MVP with core role acquisition
- Initial user base of 1,000+ active users
- Working service marketplace with verified managers

### Medium-term (6-12 months)  
- Mobile applications for iOS and Android
- Advanced features (digital leases, payment processing)
- Geographic expansion beyond initial market

### Long-term (12-24 months)
- AI-powered property recommendations
- Enterprise features for professional landlords
- Market leadership in intuitive property management

## 🚀 Go-to-Market & Funding Strategy

### Phase 1: Proof-of-Concept & Partnerships (Current - 4 weeks)
**Objective**: Secure Cyberport incubation funding + initial partnerships
- [ ] **MVP Completion**: All core role acquisition flows
- [ ] **Demo Preparation**: Curated fake data, investor presentation
- [ ] **Cyberport Application**: Business plan, financial projections, team profiles
- [ ] **Property Manager Partnerships**: 2-3 pilot partners with 500+ real listings
- [ ] **Data Migration Tools**: CSV/API import for partner portfolios

### Phase 2: Market Validation & User Acquisition (Weeks 5-12)  
**Objective**: Prove product-market fit in Hong Kong
- [ ] **Beta Launch**: Limited user testing with real partner data
- [ ] **Co-marketing Campaigns**: Joint acquisition with property managers
- [ ] **Expat Community Targeting**: International tenant acquisition
- [ ] **Feature Refinement**: Based on partner and user feedback
- [ ] **Seed Round Preparation**: Metrics and traction for next funding

### Phase 3: Scale & Monetization (Months 4-12)
**Objective**: Regional expansion and revenue growth
- [ ] **Full Platform Launch**: Hong Kong market with 10+ property managers
- [ ] **Service Marketplace Activation**: Premium features for partners
- [ ] **Revenue Streams**: Marketplace fees (5%), premium features, partnership tiers
- [ ] **International Expansion**: Singapore, Taiwan, Japan based on HK success
- [ ] **Platform Ecosystem**: API partnerships, integration marketplace

### 🎯 Partnership Acquisition Strategy
**Target Segments:**
- **Tier 1**: Tech-savvy boutique managers (50-200 properties)
- **Tier 2**: International-focused agencies (expat expertise)  
- **Tier 3**: Progressive large agencies (digital transformation)

**Founding Partner Benefits:**
- 3-month free platform access
- Reduced commission rates (5% vs industry 8-10%)
- Co-development input and feature prioritization
- Joint marketing and case study development

**Success Metrics:**
- 80% portfolio migration from pilot partners
- 30-day reduction in vacancy rates
- 25% increase in international tenant placements
- 15% service marketplace adoption

---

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

# Development Roadmap

## 🗓️ Phase 0: MVP Foundation (Weeks 1-8) - CURRENT PHASE

### Week 1: Core Foundation & International Prospect Experience ✅ IN PROGRESS
**Status:** ~70% Complete  
**Focus:** Action-based role system, international browsing experience

#### Completed (Week 1a):
- [x] **Project Architecture**: Next.js 15, React 19, TypeScript setup
- [x] **Code Quality Foundation**: ESLint, Prettier, TypeScript strict mode
- [x] **Prospect Browsing**: Property search, filters, cards, detail views
- [x] **Unified Dashboard**: Role-adaptive interface foundation
- [x] **Landlord Path**: Property creation → automatic landlord role
- [x] **File Structure**: kebab-case conventions, clean architecture

#### Week 1b (Completed): ✅ TECHNICAL FOUNDATION
- [x] **Internationalization**: Complete i18n setup with 6 languages, locale files, routing, and language selector
- [x] **Database Foundation**: Drizzle ORM schema, migrations, and configuration
- [x] **API Layer**: tRPC routers, client setup, and server configuration
- [x] **Authentication**: NextAuth with Supabase adapter implementation
- [x] **Testing Infrastructure**: Vitest config, test utilities, and component test structure
- [x] **Code Quality Tools**: ESLint, Prettier, Husky, and lint-staged integration
- [x] **Production Build**: Validated with all locale routes and environment checks

#### Week 1c (Current Focus): 🎯 USER JOURNEY IMPLEMENTATION
- [ ] **Prospect Browsing**: Property search with geographic filtering (HK focus)
- [ ] **Landlord Path**: Property creation → automatic landlord role
- [ ] **Tenant Path**: Lease signing form & role acquisition  
- [ ] **Unified Dashboard**: Role-adaptive interface
- [ ] **End-to-End Validation**: Complete user journey testing
- [ ] **Demo Preparation**: HK property data, presentation script, investor materials

#### Week 1 Success Criteria:
- [x] **Internationalization**: Full i18n system with 6 languages implemented and tested
- [x] **Database Foundation**: Global platform schema deployed and operational ✅
- [x] **API Architecture**: tRPC setup with type-safe endpoints
- [x] **Authentication**: NextAuth configuration with Supabase adapter
- [x] **Testing Infrastructure**: Vitest and testing utilities configured
- [ ] Both role acquisition paths functional and tested
- [ ] Test coverage >70% for critical paths
- [ ] Clean, production-ready codebase with user journeys

### Week 2: Database Migration & Enhanced Roles 🟢 UP NEXT
**Focus:** Replace localStorage with Supabase, complete role system

#### Week 2 Deliverables:
- [ ] **Supabase Integration**
  - User authentication & profiles
  - User roles junction table
  - Property data persistence
  - Favorites migration from localStorage

- [ ] **tRPC Setup**
  - End-to-end type safety
  - API route structure
  - Error handling patterns

- [ ] **Enhanced Role Features**
  - Tenant dashboard with rental management
  - Landlord property management tools
  - Multi-role conflict resolution

- [ ] **Internationalization Deep Dive**
  - Dynamic content translation system
  - Locale-specific formatters (dates, currencies)
  - RTL layout considerations

#### Week 2 Success Criteria:
- [ ] All user data persisted in Supabase
- [ ] Type-safe API layer established
- [ ] Role-specific features fully functional
- [ ] i18n supporting dynamic content

### Week 2-3: Partnership Platform & Data Integration 🟢 UP NEXT
**Focus:** Property manager onboarding tools and data migration

### Week 2-3 Deliverables:
- [ ] **Trust Framework Foundation**
  - Property verification with legal attestation
  - Address validation via Google Maps API
  - Basic trust badge system
- [ ] **Admin Dashboard MVP**
  - Moderation queue and quick actions
  - User and property management tools
  - Basic platform analytics
- [ ] **Service Provider Verification**
  - License upload and manual review workflow
  - Provider capability restrictions based on type
  - Verified partnership request system

#### Week 2-3 Success Criteria:
- [ ] 2-3 pilot partners signed and onboarded
- [ ] 500+ real property listings migrated to platform
- [ ] Partner dashboard with portfolio analytics
- [ ] Data import process under 30 minutes per 100 properties

### Week 3-4: Property Manager Marketplace & Advanced Discovery
**Focus:** Service marketplace, intelligent search, AI features

#### Week 3-4 Deliverables:
- [ ] **Manager Marketplace**
  - Service provider profiles
  - Hiring workflow and contracts
  - Review and rating system
  - Bilingual service matching

- [ ] **Advanced Property Discovery**
  - Geolocation-based search
  - Saved searches and alerts
  - AI-powered recommendations
  - Cross-language search optimization

- [ ] **Communication System**
  - In-app messaging platform
  - Notification system
  - Automated translations for cross-language chats
  - Document sharing

#### Week 3-4 Success Criteria:
- [ ] Functional service marketplace with real transactions
- [ ] Intelligent property discovery working
- [ ] Robust communication platform
- [ ] Advanced i18n features (auto-translation)

### Week 5-6: Payment System & Maintenance Management
**Focus:** Financial transactions, maintenance workflows, mobile readiness

#### Week 5-6 Deliverables:
- [ ] **Payment Infrastructure**
  - Rent collection automation
  - Security deposit handling
  - Multi-currency support
  - Payment history and receipts

- [ ] **Maintenance Management**
  - Maintenance request workflow
  - Vendor management system
  - Emergency contact integration
  - Multi-language support tickets

- [ ] **Mobile Optimization**
  - Responsive design refinement
  - PWA capabilities
  - Mobile-first component patterns
  - Touch-optimized interfaces

#### Week 5-6 Success Criteria:
- [ ] Secure payment processing live
- [ ] Complete maintenance workflow
- [ ] Mobile experience comparable to desktop
- [ ] Financial compliance for target markets

### Week 7-8: Polish, Testing & Launch Preparation
**Focus:** Production readiness, user testing, deployment

#### Week 7-8 Deliverables:
- [ ] **Comprehensive Testing**
  - E2E test suite with Playwright
  - Performance testing (LCP, FID, CLS)
  - Security audit and penetration testing
  - Accessibility compliance (WCAG 2.1 AA)

- [ ] **User Experience Polish**
  - Loading state optimization
  - Error handling refinement
  - Onboarding flows improvement
  - International UX validation

- [ ] **Production Deployment**
  - Environment setup (staging, production)
  - Monitoring and analytics (i18n tracking)
  - CDN configuration for global performance
  - Backup and disaster recovery

- [ ] **Launch Preparation**
  - User documentation (multiple languages)
  - Support team training
  - Marketing materials
  - Beta user onboarding

#### Week 7-8 Success Criteria:
- [ ] All tests passing with >80% coverage
- [ ] Core Web Vitals metrics met
- [ ] Production environment stable
- [ ] Ready for public beta launch

---

## 🚀 Phase 1: Growth & Scaling (Weeks 9-16)

### Week 9-10: Advanced Features & Automation
- [ ] **Lease Management**: Digital signing, renewals, amendments
- [ ] **Financial Reporting**: Income/expense tracking, tax documents
- [ ] **Automation Engine**: Rent reminders, lease expiration alerts
- [ ] **Advanced Analytics**: Property performance, market insights

### Week 11-12: Mobile App Development
- [ ] **React Native Apps**: iOS and Android
- [ ] **Push Notifications**: Role-based alerts
- [ ] **Offline Capabilities**: Critical functions without internet
- [ ] **Mobile-specific Features**: Camera integration for property docs

### Week 13-14: Integration Ecosystem
- [ ] **API Development**: Public API for third-party integrations
- [ ] **Partner Onboarding**: Payment processors, screening services
- [ ] **Marketplace Expansion**: Insurance, moving services, utilities
- [ ] **Webhook System**: Real-time notifications for partners

### Week 15-16: Scale Preparation & International Expansion
- [ ] **Infrastructure Scaling**: Database optimization, global CDN
- [ ] **Team Tools**: Admin dashboard, advanced analytics
- [ ] **Additional Languages**: French, Spanish, German based on user demand
- [ ] **Regional Compliance**: GDPR, local rental regulations

---

## 💎 Phase 2: Platform Maturity (Weeks 17-24)

### Week 17-18: AI & Machine Learning
- [ ] **Predictive Analytics**: Rental price optimization, market trends
- [ ] **Chatbot Support**: AI-powered tenant/landlord assistance
- [ ] **Document Automation**: AI-generated lease agreements, compliance docs
- [ ] **Risk Assessment**: Tenant screening enhancements

### Week 19-20: Enterprise Features
- [ ] **Portfolio Management**: Tools for professional landlords
- [ ] **API Marketplace**: For property management companies
- [ ] **White-label Solutions**: For real estate agencies
- [ ] **Bulk Operations**: Mass property management features

### Week 21-22: Community & Network Effects
- [ ] **Tenant Communities**: Building-specific forums, event coordination
- [ ] **Landlord Networks**: Professional collaboration, best practices
- [ ] **Educational Content**: Property management resources in all languages
- [ ] **Referral Program**: User growth through network effects

### Week 23-24: Platform Evolution & New Markets
- [ ] **Marketplace Expansion**: Home services, furniture rental, renovation
- [ ] **Data Products**: Market insights dashboards, analytics products
- [ ] **Mobile-first Innovations**: AR property tours, digital keys
- [ ] **New Market Entry**: Europe, Southeast Asia based on traction

---

## 🎯 Key Milestones & Success Metrics

### Milestone 1: MVP Launch (End of Week 8)
**Target Date:** [Date TBD]  
**Success Metrics:**
- 1,000+ active users
- 75% user satisfaction score
- < 2% critical bug rate
- 80% test coverage
- 25% conversion from prospect to tenant/landlord

### Milestone 2: Growth Platform (End of Week 16)
**Success Metrics:**
- 10,000+ active users
- Mobile app store rating > 4.5
- 15% of landlords using manager services
- 30% revenue from non-core features
- Support for 7+ languages

### Milestone 3: Mature Platform (End of Week 24)
**Success Metrics:**
- 50,000+ active users
- $1M+ ARR
- 40% market share in initial regions
- 50% of users utilizing AI features
- Enterprise clients contributing 30% of revenue

---

## 🔄 Agile Development Approach

### Sprint Structure
- **Sprint Length**: 1 week
- **Sprint Planning**: Every Monday
- **Sprint Review**: Every Friday
- **Retrospective**: End of each phase

### Definition of Done
- [ ] Code reviewed and approved
- [ ] All tests passing (unit, integration, E2E)
- [ ] TypeScript strict compliance
- [ ] ESLint warnings addressed
- [ ] Internationalization implemented
- [ ] Accessibility requirements met
- [ ] Performance benchmarks achieved
- [ ] Documentation updated

### Quality Gates
```bash
# Pre-merge checks
pnpm type-check    # TypeScript validation
pnpm lint          # ESLint compliance  
pnpm test:unit     # Unit tests
pnpm test:integration # Integration tests
pnpm test:e2e      # E2E tests (critical paths)
pnpm build         # Production build verification
pnpm demo:check    # Demo data validation & presentation readiness
```

---

## 🎪 Feature Prioritization Framework

### P0 - Critical Path (Must Have)
- Role acquisition system (tenant path completion)
- Basic i18n support ✅
- Property browsing & creation ✅
- Unified dashboard ✅
- Property manager contact list ✅
- Basic property verification (legal attestation + address validation)
- Admin moderation tools for content and users
- Service provider license verification workflow
- Trust badge system for all user types

### P1 - Core Platform (Should Have)  
- Maintenance request system
- Communication hub
- Service provider marketplace (Managers + Agents)
- Payment system
- **Property Agent services**: Tenant-find, listing assistance

### P2 - Enhanced Experience (Could Have)
- Rating & reputation system (role-specific: as-tenant, as-landlord, as-provider)
- Multi-provider management per property
- Advanced transaction services (sales/purchases)
- Cross-provider collaboration tools

### P3 - Future Vision (Might Have)
- AR/VR features
- Blockchain integration
- Global expansion features

---

## 🌍 International Expansion Timeline

### Phase 1 (Weeks 1-8): Foundation ✅
- English, Traditional Chinese, Simplified Chinese, Korean, Japanese, Hindi ✅
- Basic i18n infrastructure ✅ IMPLEMENTED
- Content translation framework ✅ ESTABLISHED
- Language selector component ✅ FUNCTIONAL
- Production deployment readiness ✅ VALIDATED

### Phase 2 (Weeks 9-16): Scaling
- French, Spanish, German based on user demand
- Regional compliance (GDPR, etc.)
- Local payment methods

### Phase 3 (Weeks 17-24): Global
- Additional European and Asian languages
- Local market customization
- Regional partnership development

---

## 📊 Resource Planning

### Development Team Growth
- **Weeks 1-8**: 1-2 developers (current)
- **Weeks 9-16**: 3-4 developers + 1 designer
- **Weeks 17-24**: 6-8 developers + 2 designers + PM

### Infrastructure Scaling
- **Initial**: Vercel Pro, Supabase Pro
- **Growth**: AWS/Azure enterprise, dedicated databases
- **Scale**: Multi-region deployment, microservices architecture

---

# User Journeys & Personas

## 👥 User Personas

### 🎯 Core Platform Users

#### 1. The International Prospect (Alex Chen)
- **Role**: Prospect → Potential Tenant
- **Demographics**: 28-year-old software engineer, bilingual (English/Chinese)
- **Location**: San Francisco, but frequently visits family in Taiwan
- **Tech Comfort**: High - expects modern, multilingual digital experiences
- **Goals**: Find rental property, comfortable using platform in preferred language
- **Pain Points**: English-only platforms feel exclusionary, hard to share with non-English speaking family

#### 2. The Multi-Property Owner (Yuki Tanaka)  
- **Role**: Prospect → Landlord → Multi-Role User
- **Demographics**: 45-year-old property investor, Japanese expat
- **Location**: Owns properties in US and Japan
- **Language Preference**: Japanese primary, English professional
- **Goals**: Manage international property portfolio, hire local managers
- **Pain Points**: Different platforms for different countries, language barriers with local tenants

#### 3. The Local Renter (Min-ji Park)
- **Role**: Prospect → Tenant
- **Demographics**: 26-year-old graduate student from South Korea
- **Location**: Studying in Toronto, limited English proficiency
- **Goals**: Find student housing, communicate with landlord in Korean if possible
- **Pain Points**: Difficulty understanding rental agreements in English, limited local Korean-speaking options

### 🏢 Service Providers

#### 4. The Professional Manager (Wei Zhang)
- **Role**: Service Provider (Property Manager)
- **Demographics**: 35-year-old property management professional
- **Location**: Vancouver, serves Chinese and English-speaking clients
- **Goals**: Grow client base, provide bilingual services, build partnerships
- **Pain Points**: Fragmented client communication across language barriers
- **Capabilities**: Maintenance, rent collection, tenant relations
- **Restrictions**: Cannot execute leases, provide legal advice, conduct sales

#### 5. The Transaction Specialist (Li Chen)
- **Role**: Service Provider (Property Agent/Agency)
- **Demographics**: 40-year-old licensed real estate agent
- **Location**: Hong Kong, specializes in international clients
- **Goals**: Tenant placement, lease negotiations, property sales
- **Pain Points**: Limited ongoing management capabilities, need partner networks
- **Capabilities**: Lease signing, tenant placement, property marketing
- **Restrictions**: Cannot manage ongoing operations, handle security deposits

### ⚙️ Platform Operations

#### 6. The Platform Administrator
- **Role**: System Administrator & Trust Guardian
- **Demographics**: Founder/operator (you + wife during MVP)
- **Location**: Platform headquarters
- **Goals**: Maintain platform trust, verify providers, ensure quality, resolve disputes
- **Responsibilities**: Content moderation, user verification, partnership approval, system health
- **Tools**: Admin dashboard, moderation queue, analytics, verification workflows

## 🛡️ Trust & Verification Journeys

### Property Verification Journey
1. **Legal Attestation**: Landlord certifies ownership/authority
2. **Address Validation**: Google Maps API verification
3. **Document Upload**: Optional ownership documents for higher trust
4. **Trust Badge Assignment**: Progressive verification levels

### Service Provider Verification Journey  
1. **License Submission**: Upload professional licenses and certifications
2. **Admin Review**: Manual verification of credentials and capabilities
3. **Capability Assignment**: Feature access based on license type
4. **Partnership Network**: Verified partnerships with complementary providers

### Prospect Verification Journey
1. **Frictionless Entry**: No verification required for browsing
2. **Progressive Verification**: Optional verification through platform engagement
3. **Benefit Unlock**: Priority access, faster responses, trust badges
4. **Reputation Carryover**: Verified status transitions to tenant role

## 🌐 Core User Journeys

### Journey 1: Prospect → Tenant (International Flow)

#### Scenario: Alex finds rental in preferred language
1. LANGUAGE SETUP
   - Alex visits platform (browser set to zh-TW)
   - Platform loads in Traditional Chinese automatically
   - Language selector visible in header

2. PROPERTY DISCOVERY
   - Browse properties with Chinese interface
   - Search filters and labels in Traditional Chinese
   - Property descriptions (if available in Chinese) or English with translation note

3. LEASE SIGNING
   - Contact landlord (message templates in Chinese)
   - Lease agreement available in both English (legal) and Chinese (explanation)
   - Sign lease flow in preferred language

4. ROLE ACQUISITION
   - Automatic tenant role assignment
   - Welcome message in Traditional Chinese
   - "My Rentals" section now available in dashboard

5. ONGOING USAGE
   - All tenant features (rent payments, maintenance) in Chinese
   - Can switch languages without losing context

#### Acceptance Criteria (BDD Format)
```typescript
describe('Prospect to Tenant Journey - International', () => {
  describe('When a Chinese-speaking user signs a lease', () => {
    it('should complete the entire flow in Traditional Chinese', async () => {
      // Given: User with zh-TW browser preference
      const user = createUser({ language: 'zh-TW' })
      
      // When: User completes tenant acquisition
      await user.browseProperties()
      await user.signLease(property)
      
      // Then: All interactions should be in Traditional Chinese
      expect(ui.language).toBe('zh-TW')
      expect(user.roles.isTenant).toBe(true)
      expect(user.preferences.language).toBe('zh-TW')
    })
  })
})
```

### Journey 2: Prospect → Landlord (Cross-border Owner)

#### Scenario: Yuki lists US property from Japan
1. LANGUAGE CONTEXT
   - Yuki accesses platform from Japan (ja preferred)
   - Platform loads in Japanese
   - Can toggle to English for specific legal terms

2. PROPERTY CREATION
   - List property form in Japanese interface
   - Address fields support international formats
   - Currency selection (USD for US property)
   - Legal disclaimers available in both Japanese and English

3. MANAGER HIRING
   - Browse property managers with language filters
   - Search for Japanese-speaking managers in area
   - Communication preferences set to Japanese

4. ROLE ACQUISITION  
   - Automatic landlord role assignment
   - Dashboard now shows "My Properties" in Japanese
   - Management tools localized for Japanese workflow

#### Acceptance Criteria
```typescript
describe('Prospect to Landlord Journey - Cross-border', () => {
  describe('When a Japanese user lists an international property', () => {
    it('should support mixed-language content and international formats', async () => {
      // Given: Japanese user listing US property
      const user = createUser({ language: 'ja', location: 'JP' })
      const property = createProperty({ location: 'US', currency: 'USD' })
      
      // When: User creates property listing
      await user.createPropertyListing(property)
      
      // Then: Interface should handle international context
      expect(ui.language).toBe('ja')
      expect(property.currency).toBe('USD')
      expect(user.roles.isLandlord).toBe(true)
    })
  })
})
```

## 🏢 Service Provider Journeys

### Property Manager Adoption Journey
### **Scenario: Tech-forward Manager Adopts Platform**

#### **1. DISCOVERY & ONBOARDING**
- Receives partnership invitation with demo access
- Attends virtual platform walkthrough
- **Verification Step**: Submits business license and professional certifications
- **Verification Step**: Completes legal attestation of authority to operate
- Signs founding partner agreement
- Receives data migration kit and support
- **Trust Benefit**: Receives "Verified Manager" badge upon admin approval

#### **2. DATA MIGRATION & SETUP**
- Uploads existing portfolio via CSV import
- **Verification Step**: Each property undergoes automatic address validation
- **Verification Step**: Optionally uploads ownership documents for premium "Verified Property" badges
- Validates property data and translations
- Invites existing landlords to platform
- Trains team on new workflow tools
- **Trust Benefit**: Portfolio shows verification progress to build credibility

#### **3. VERIFICATION & CAPABILITY CONFIGURATION**
- **Verification Step**: Admin reviews and approves professional licenses (24-48 hour process)
- **Verification Step**: Platform applies capability restrictions based on license type:
  - ✅ Can do: Maintenance coordination, rent collection, tenant communications
  - ❌ Cannot do: Execute lease agreements, provide legal advice, conduct property sales
- **Partnership Step**: Requests verified partnerships with complementary service providers
- **Partnership Step**: Partnership badges displayed once mutually approved and admin-verified
- Configures service areas and specialties with multi-language support

#### **4. ACTIVE PLATFORM OPERATION**
- Lists new properties with multi-language support
- **Verification Step**: New listings require legal ownership attestation
- **Verification Step**: Optional document upload for instant "Verified Property" status
- Manages tenant applications and communications
- **Trust Benefit**: Verified badges increase tenant inquiry response rates
- Uses portfolio analytics to optimize performance
- Leverages verified partnership network for service gaps

#### **5. BUSINESS GROWTH & SCALING**
- Expands service offerings through verified partnerships
- **Trust Benefit**: Verified status becomes competitive advantage for client acquisition
- Grows international tenant base using multi-language capabilities
- **Monetization Step**: Considers premium features for enhanced visibility and advanced analytics
- Becomes platform success case study for future partners

### **Key Verification Milestones:**
- **Day 1**: Business license submitted, basic profile active
- **Day 2-3**: Admin approval, "Verified Manager" badge awarded
- **Week 1**: Portfolio migration complete, verification progress visible
- **Week 2**: First verified partnerships established
- **Month 1**: Full operational workflow using platform tools
- **Month 2-3**: Premium feature consideration based on ROI

### Partnership Formation Journey
1. **Provider Discovery**: Find complementary service providers
2. **Partnership Request**: Mutual agreement for collaboration
3. **Admin Verification**: Review and approve partnership scope
4. **Trust Integration**: Combined service offerings and shared reputation

## ⚙️ Admin Operation Journeys

### Trust & Safety Moderation Journey
1. **Flag Review**: Investigate reported content/users
2. **Evidence Collection**: Gather relevant information and context
3. **Action Decision**: Suspend, remove, warn, or dismiss
4. **Audit Trail**: Document all actions and reasoning

### Service Provider Verification Journey
1. **Application Review**: Assess license documents and credentials
2. **Capability Mapping**: Assign appropriate feature access
3. **Partnership Approval**: Validate and enable provider collaborations
4. **Ongoing Compliance**: Monitor license expiration and quality

## 🔄 Cross-Role Interaction Journeys

### Multi-Provider Service Delivery
1. **Landlord Requirement**: Needs both management and leasing services
2. **Partner Matching**: Platform suggests verified partner networks
3. **Coordinated Service**: Seamless handoff between manager and agent
4. **Unified Experience**: Single dashboard for landlord oversight

---

## 🌐 Internationalization & Language Journeys

### Language Selection System

#### Initial Language Detection & Selection
```
User Visits Platform
         ↓
Auto-detect browser language (navigator.language)
         ↓
Check supported languages [en, zh-TW, zh-CN, ko, ja, hi]
         ↓
If detected language in supported list → Set as initial language
         ↓
If not supported → Default to English (en)
         ↓
Show language selector in header (accessible on all pages)
         ↓
User can manually change language at any time
```

#### Language Preference Persistence
**Guest Users (Privacy-First)**
1. First visit: Browser detection or default (en)
2. Manual selection: URL parameter persistence only
3. Session-only: Resets on browser close
4. Fallback: Always to English

**Authenticated Users**
1. Sign-in: Load saved preference from profile
2. Manual change: Update profile + URL
3. Cross-device: Synchronized across all sessions
4. Fallback chain: Profile → URL → Browser → English

#### Language Detection Priority (Implemented)
1. URL path parameter (/ja, /ko, etc.) - Highest priority
2. Manual user selection (persisted in URL)
3. Browser language detection (navigator.language)
4. Default to English (en) - Final fallback

### Implementation Status ✅

#### Technical Achievements
- ✅ **6/6 Languages**: Full implementation (en, zh-TW, zh-CN, ko, ja, hi)
- ✅ **Dynamic Routing**: [locale] parameter with Next.js App Router
- ✅ **SSG Prerendering**: Working for all locale routes
- ✅ **Production Ready**: Build validation and deployment
- ✅ **Language Selector**: Functional component with full locale switching
- ✅ **State Management**: Application state maintained during language switches

#### Architecture Features
- **Locale Files**: JSON translation files in `public/locales/`
- **Middleware**: next-intl routing and locale detection
- **Component Integration**: useTranslations hook throughout application
- **Error Handling**: Hydration issues resolved, ESLint compliance

### Cross-Persona Language Scenarios

#### International Prospect (Alex Chen)
- Browser: zh-TW → Auto-loads Traditional Chinese
- Discovers properties with Chinese interface
- Shares listings with family in preferred language

#### Multi-Property Owner (Yuki Tanaka)  
- Primary: Japanese interface for management
- Toggles to English for international legal documents
- Maintains consistent experience across devices

#### Service Provider (Wei Zhang)
- Profile: Bilingual (Chinese/English) service descriptions
- Client Communication: Responds in client's preferred language
- Partnership Coordination: Cross-language collaboration tools

### Advanced Internationalization Features

#### Language-Aware Search & Discovery
```typescript
// Search optimization per language
const searchConfig = {
  en: { fuzzy: true, synonyms: ['apt', 'apartment'] },
  zh: { characterBased: true, pinyinSupport: true },
  ko: { hangulDecomposition: true },
  ja: { romajiSupport: true, kanjiKanaMapping: true }
}
```

#### Content Display & Translation Strategy
**Property Content Hierarchy:**
1. **Original Language**: As uploaded by landlord (highest priority)
2. **Machine Translation**: Google Translate API (immediate fallback)
3. **Professional Translation**: Premium service (future enhancement)
4. **Community Translations**: Crowdsourced (long-term vision)

**User Preference Handling:**
1. Preferred language content when available
2. English fallback with translation indicators
3. Clear labeling of translation quality and source

#### Localized Formatting Standards
```typescript
// Per-locale formatting configuration
const formatters = {
  en: { date: 'MM/DD/YYYY', currency: '$1,234.56', time: '2:30 PM' },
  zh: { date: 'YYYY年MM月DD日', currency: '¥1,234.56', time: '14:30' },
  ko: { date: 'YYYY년 MM월 DD일', currency: '₩1,234', time: '오후 2:30' },
  ja: { date: 'YYYY年MM月DD日', currency: '¥1,235', time: '14時30分' },
  hi: { date: 'DD/MM/YYYY', currency: '₹1,234', time: '14:30' }
}
```

#### Enhanced User Experience Flows

**First-time Visitor Journey:**
1. Platform visit → English default or browser detection
2. Language switch → Immediate interface translation
3. Session persistence → Maintains selection during visit
4. Browser close → Resets to detection on next visit
5. Account creation → Opportunity to set permanent preference

**Registered User Benefits:**
1. Automatic preference loading from profile
2. Cross-device synchronization
3. URL parameter override capability
4. Profile management for language settings

---

## 🎯 Core User Journeys

### Journey 1: Prospect → Tenant (International Flow)

#### Scenario: Alex finds rental in preferred language
1. LANGUAGE SETUP
   - Alex visits platform (browser set to zh-TW)
   - Platform loads in Traditional Chinese automatically
   - Language selector visible in header

2. PROPERTY DISCOVERY
   - Browse properties with Chinese interface
   - Search filters and labels in Traditional Chinese
   - Property descriptions (if available in Chinese) or English with translation note

3. LEASE SIGNING
   - Contact landlord (message templates in Chinese)
   - Lease agreement available in both English (legal) and Chinese (explanation)
   - Sign lease flow in preferred language

4. ROLE ACQUISITION
   - Automatic tenant role assignment
   - Welcome message in Traditional Chinese
   - "My Rentals" section now available in dashboard

5. ONGOING USAGE
   - All tenant features (rent payments, maintenance) in Chinese
   - Can switch languages without losing context

#### Acceptance Criteria (BDD Format)
```typescript
describe('Prospect to Tenant Journey - International', () => {
  describe('When a Chinese-speaking user signs a lease', () => {
    it('should complete the entire flow in Traditional Chinese', async () => {
      // Given: User with zh-TW browser preference
      const user = createUser({ language: 'zh-TW' })
      
      // When: User completes tenant acquisition
      await user.browseProperties()
      await user.signLease(property)
      
      // Then: All interactions should be in Traditional Chinese
      expect(ui.language).toBe('zh-TW')
      expect(user.roles.isTenant).toBe(true)
      expect(user.preferences.language).toBe('zh-TW')
    })
  })
})
```

### Journey 2: Prospect → Landlord (Cross-border Owner)

#### Scenario: Yuki lists US property from Japan
1. LANGUAGE CONTEXT
   - Yuki accesses platform from Japan (ja preferred)
   - Platform loads in Japanese
   - Can toggle to English for specific legal terms

2. PROPERTY CREATION
   - List property form in Japanese interface
   - Address fields support international formats
   - Currency selection (USD for US property)
   - Legal disclaimers available in both Japanese and English

3. MANAGER HIRING
   - Browse property managers with language filters
   - Search for Japanese-speaking managers in area
   - Communication preferences set to Japanese

4. ROLE ACQUISITION  
   - Automatic landlord role assignment
   - Dashboard now shows "My Properties" in Japanese
   - Management tools localized for Japanese workflow

#### Acceptance Criteria
```typescript
describe('Prospect to Landlord Journey - Cross-border', () => {
  describe('When a Japanese user lists an international property', () => {
    it('should support mixed-language content and international formats', async () => {
      // Given: Japanese user listing US property
      const user = createUser({ language: 'ja', location: 'JP' })
      const property = createProperty({ location: 'US', currency: 'USD' })
      
      // When: User creates property listing
      await user.createPropertyListing(property)
      
      // Then: Interface should handle international context
      expect(ui.language).toBe('ja')
      expect(property.currency).toBe('USD')
      expect(user.roles.isLandlord).toBe(true)
    })
  })
})
```

### Journey 3: Multi-language Tenant (Min-ji's Experience)

#### Scenario: Korean student rents in English-speaking city
1. INITIAL SETUP
   - Min-ji sets platform to Korean (ko)
   - All navigation and UI in Korean
   - Property content shows English originals with translation availability

2. PROPERTY SEARCH
   - Search in Korean interface
   - Location search with Korean place name support
   - Filter for Korean-speaking landlords (if available)

3. COMMUNICATION
   - Contact forms with Korean templates
   - Automatic translation options for English responses
   - Preference to connect with bilingual managers

4. LEASE UNDERSTANDING
   - Lease summary in Korean
   - Important legal terms highlighted with explanations
   - Option to consult with Korean-speaking legal service

### Journey 4: Bilingual Service Provider (Wei's Workflow)

#### Scenario: Manager serves clients in multiple languages
1. PROFILE SETUP
   - Wei sets primary language to Chinese (zh-CN)
   - Indicates fluency in English and Chinese
   - Services described in both languages

2. CLIENT MANAGEMENT
   - Receive inquiries in client's preferred language
   - Respond in same language or use translation tools
   - Contract templates available in multiple languages

3. SERVICE DELIVERY
   - Communication logs preserve original language
   - Automated translations for cross-language communication
   - Billing and reports in client's preferred language

---

## 🎯 Investor Demo Journeys

### Demo Flow Structure (10-minute presentation)

**Introduction (1 min)**
- Problem: Traditional platforms = rigid roles + language barriers
- Solution: Action-based roles + built-in internationalization

**Live Demo - User Stories (6 min)**
1. International Prospect (Alex Chen) - 2 min
   - zh-TW interface, property search, contact landlord
2. Role Acquisition (Sarah Johnson) - 2 min  
   - Lease signing → automatic tenant role
3. Multi-role User (Mr. Wong) - 2 min
   - Property listing → landlord role + unified dashboard

**Technical Strength (2 min)**
- Code quality, testing coverage, production readiness
- Scalability architecture, internationalization foundation

**Business Case (1 min)**
- Market opportunity, traction, funding needs

### Demo Success Metrics
- [ ] **Technical**: Zero errors during live demo
- [ ] **User Experience**: Smooth transitions between languages/roles  
- [ ] **Storytelling**: Clear problem-solution narrative
- [ ] **Investor Engagement**: Demonstrates scalable business model

---
