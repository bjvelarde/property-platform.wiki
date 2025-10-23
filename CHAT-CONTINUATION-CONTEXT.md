# PROPERTY PLATFORM - CONTINUATION CONTEXT
**Copy and paste this ENTIRE section into your next chat**

## 🚨 **PROJECT STATUS & IMMEDIATE CONTEXT**

### **Current Phase:** Week 1, Days 6-7 - MVP Foundation
**Status:** ~70% Complete - Tenant Role Acquisition INCOMPLETE

### **URGENT: Complete Tenant Journey**
We have landlord path working ✅ but tenant path incomplete 🚨
- **Landlord**: Property creation → automatic role (DONE)
- **Tenant**: Lease signing → automatic role (MISSING)

## 🎯 **IMMEDIATE NEXT TASK**
**Implement `lease-signing-form.tsx` and connect to tenant role acquisition**

## 🏗️ **CRITICAL ARCHITECTURE (DO NOT CHANGE)**

### **Action-Based Role System**
```typescript
// ALL users start as prospects - no upfront role selection
interface UserRoles {
  isProspect: boolean;  // Default true
  isTenant: boolean;    // Auto when signing lease
  isLandlord: boolean;  // Auto when creating property
}
// Users can be prospect + tenant + landlord simultaneously
```

### **Unified Dashboard Only**
- Single `/dashboard` route that adapts to roles
- **REMOVED**: All role-specific routes (`/dashboard/landlord`, `/dashboard/tenant`)
- Dynamic UI shows/hides sections based on acquired roles

### **Internationalization First**
- Support: EN, ZH-TW, ZH-CN, KO, JA
- Use `&apos;` for apostrophes in JSX
- Language detection & persistence

### **Coding Standards**
- **Files**: kebab-case (`property-search.tsx`)
- **Components**: PascalCase (`PropertySearch`) 
- **Export**: `export default function ComponentName() {}`
- **State**: Use lazy initial state, NO `setState` in `useEffect`

## ✅ **WHAT'S WORKING**

### **Completed Components**
- `property-search.tsx` - Search with filters
- `property-card.tsx` - Property preview cards
- `property-detail.tsx` - Full property view with gallery
- `property-create-form.tsx` - Landlord property creation
- `contact-landlord-form.tsx` - Prospect communication
- Unified dashboard with role-based sections

### **Role System Working**
- `role-acquisition.ts` - Role logic utilities
- Landlord acquisition on property creation ✅
- Multi-role support working ✅
- LocalStorage persistence (temporary)

## 🚨 **WHAT'S MISSING - DO THIS FIRST**

### **1. Lease Signing Form** (`components/lease-signing-form.tsx`)
```typescript
// NEED TO IMPLEMENT:
interface LeaseFormData {
  fullName: string;
  email: string;
  phone: string;
  moveInDate: string;
  leaseDuration: string;
  agreedToTerms: boolean;
}
```

### **2. Integrate with Property Detail**
Add "Sign Lease" button to `property-detail.tsx` that opens lease form modal

### **3. Connect Tenant Role Acquisition**
In `app/properties/page.tsx`, handle lease signing success:
```typescript
const handleLeaseSigning = (leaseData) => {
  const newRoles = roleAcquisition.acquireTenantRole(userRoles);
  setUserRoles(newRoles);
  localStorage.setItem('user-roles', JSON.stringify(newRoles));
};
```

### **4. Test Complete Journey**
Prospect → Browse → Sign Lease → Become Tenant → See "My Rentals" in dashboard

## 🧪 **TDD/BDD REQUIREMENT** 
**Write tests for every new component:**
- Unit tests for utilities
- Integration tests for component interactions
- BDD patterns: Given-When-Then structure
- Target: >70% coverage for critical paths

## 📁 **CURRENT FILE STRUCTURE**
```
app/
  dashboard/page.tsx                    # Unified dashboard
  dashboard/properties/create/page.tsx  # Property creation
  properties/page.tsx                   # Property browsing
components/
  property-search.tsx
  property-card.tsx  
  property-detail.tsx
  property-create-form.tsx
  contact-landlord-form.tsx
  # MISSING: lease-signing-form.tsx
lib/
  role-acquisition.ts                   # Role logic
  property-types.ts                     # Type definitions
  property-mock-data.ts                 # Sample data
  favorites-utils.ts                    # LocalStorage favorites
```

## 🔗 **KEY IMPORTS & UTILITIES**

### **Role Acquisition** (already exists)
```typescript
import { roleAcquisition, type UserRoles } from '../../lib/role-acquisition';

// Usage:
const newRoles = roleAcquisition.acquireTenantRole(currentRoles);
```

### **Property Types** (already exists)
```typescript
import type { Property, SearchFilters } from '../../lib/property-types';
```

## 🛠️ **TECH STACK & QUALITY**

### **Current Stack**
```typescript
Next.js 15 + App Router
React 19 + TypeScript 5
Tailwind CSS 3.4
Vitest + React Testing Library (TDD)
ESLint + Prettier (strict enforcement)
```

### **Quality Gates**
- TypeScript strict mode
- ESLint compliance (no unused vars, proper apostrophes)
- kebab-case file naming
- Export default function pattern

## 🎯 **SUCCESS CRITERIA FOR COMPLETION**

**Before moving to new features, verify:**
- [ ] Lease signing form implemented and functional
- [ ] Tenant role acquisition triggers working
- [ ] Prospect → tenant journey tested end-to-end
- [ ] Tests written for new functionality
- [ ] No regression in landlord path
- [ ] Code quality standards maintained

---

**START NEXT CHAT BY IMPLEMENTING `lease-signing-form.tsx` AND CONNECTING TENANT ROLE ACQUISITION**

**FOLLOW TDD/BDD - WRITE TESTS FIRST, THEN IMPLEMENT FUNCTIONALITY**

**RESPECT ARCHITECTURE DECISIONS - NO CHANGES TO ACTION-BASED ROLE SYSTEM**