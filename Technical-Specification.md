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

### Data Layer (Current → Target)
```typescript
// Week 1 (Current)
LocalStorage (temporary state)
Mock authentication
Static mock data

// Week 2 (Target)
Supabase (PostgreSQL)
Drizzle ORM
tRPC (end-to-end type safety)
React Query (server state management)
Supabase Auth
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

---

## 💾 Data Layer Architecture

### Current (Week 1) - Local Storage
```typescript
// Temporary data persistence
localStorage.setItem('user-roles', JSON.stringify(roles))
localStorage.setItem('property-favorites', JSON.stringify(favorites))
```

### Target (Week 2) - Supabase + tRPC
```typescript
// Database Schema (Simplified)
users (id, email, created_at)
user_roles (id, user_id, role, acquired_at, is_active)
properties (id, title, landlord_id, price, created_at)
favorites (id, user_id, property_id, created_at)

// tRPC Router Structure
appRouter
  .query('properties.list', ...)
  .mutation('properties.create', ...)
  .query('user.getRoles', ...)
  .mutation('user.acquireRole', ...)
```

---

## 🎨 UI/UX Specifications

### Design System
- **Primary Colors**: Blue (actions), Green (success), Purple (premium)
- **Typography**: Inter font family
- **Spacing**: 4px base unit (Tailwind spacing scale)
- **Breakpoints**: Tailwind default (sm, md, lg, xl, 2xl)

### Component Patterns
```typescript
// Consistent prop patterns
interface BaseComponentProps {
  className?: string
  children?: React.ReactNode
  'data-testid'?: string
}

// Loading states
function PropertyGrid({ isLoading, properties }) {
  if (isLoading) return <PropertyGridSkeleton />
  return <div>{/* properties */}</div>
}
```

### Accessibility Standards
- WCAG 2.1 AA compliance
- Keyboard navigation support
- Screen reader friendly
- Color contrast ratios > 4.5:1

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
