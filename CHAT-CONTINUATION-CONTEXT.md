**Copy and paste this ENTIRE section into your next chat**

## 🚨 **PROJECT STATUS & IMMEDIATE CONTEXT**

### **Current Phase:** Week 1, Days 6-7 - MVP Foundation  
**Status:** ~70% Complete - **TESTING & i18n GAPS IDENTIFIED**

### **CRITICAL GAPS TO ADDRESS BEFORE NEW FEATURES**
1. **Missing Unit Tests** for existing components 🧪
2. **Incomplete Internationalization** setup 🌍
3. **Tenant Role Acquisition** not implemented 🚨

## 🎯 **IMMEDIATE NEXT TASKS (Priority Order)**

### **PHASE 1: TESTING GAP CLOSURE** (DO FIRST)
**Add missing unit tests for existing components:**
- [ ] `property-search.tsx` - Search functionality tests
- [ ] `property-card.tsx` - UI and interaction tests  
- [ ] `property-detail.tsx` - Modal and gallery tests
- [ ] `property-create-form.tsx` - Form validation tests
- [ ] `contact-landlord-form.tsx` - Modal and submission tests
- [ ] `role-acquisition.ts` - Utility function tests
- [ ] Dashboard role-based section tests

### **PHASE 2: i18n FOUNDATION** (DO SECOND)
**Implement basic internationalization:**
- [ ] Set up `next-intl` or chosen i18n framework
- [ ] Create locale files structure for EN, ZH-TW, ZH-CN, KO, JA
- [ ] Add language selector component to header
- [ ] Implement basic text translations for existing components
- [ ] Test language switching functionality

### **PHASE 3: TENANT ACQUISITION** (DO LAST)
**Only after testing and i18n are solid:**
- [ ] Implement `lease-signing-form.tsx` 
- [ ] Integrate with property detail flow
- [ ] Connect tenant role acquisition triggers
- [ ] Test complete prospect → tenant journey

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

## ✅ **WHAT'S WORKING (NEEDS TESTS)**

### **Completed Components That Need Tests**
- `property-search.tsx` - Search with filters
- `property-card.tsx` - Property preview cards  
- `property-detail.tsx` - Full property view with gallery
- `property-create-form.tsx` - Landlord property creation
- `contact-landlord-form.tsx` - Prospect communication
- Unified dashboard with role-based sections
- `role-acquisition.ts` - Role logic utilities

## 🧪 **TDD/BDD REQUIREMENTS** 

### **Testing Strategy**
```typescript
// BDD Pattern for ALL tests
describe('Component/Feature', () => {
  describe('When user performs action', () => {
    it('should expected behavior', () => {
      // Given - setup
      // When - action  
      // Then - assertion
    })
  })
})
```

### **Test Coverage Goals**
- **Critical paths**: >90% coverage
- **Utilities**: >80% coverage  
- **Components**: >70% coverage
- **Overall**: >80% coverage

### **Testing Tools**
- Vitest + React Testing Library
- User Event for interactions
- MSW for API mocking (future)
- Coverage reporting with v8

## 🌍 **i18n IMPLEMENTATION REQUIREMENTS**

### **Basic Structure**
```
public/locales/
  en/common.json
  zh-TW/common.json  
  zh-CN/common.json
  ko/common.json
  ja/common.json
```

### **Initial Translation Keys Needed**
- Navigation items
- Form labels and placeholders
- Button texts
- Error messages
- Role-based section titles

## 📁 **CURRENT FILE STRUCTURE**
```
app/
  dashboard/page.tsx                    # Unified dashboard
  dashboard/properties/create/page.tsx  # Property creation
  properties/page.tsx                   # Property browsing
components/
  property-search.tsx     ← NEEDS TESTS
  property-card.tsx       ← NEEDS TESTS
  property-detail.tsx     ← NEEDS TESTS  
  property-create-form.tsx ← NEEDS TESTS
  contact-landlord-form.tsx ← NEEDS TESTS
lib/
  role-acquisition.ts     ← NEEDS TESTS
  property-types.ts       ← Type definitions
  property-mock-data.ts   ← Sample data
  favorites-utils.ts      ← LocalStorage favorites
tests/
  __tests__/              ← TEST FILES GO HERE
    components/
    lib/
```

## 🛠️ **TECH STACK & QUALITY**

### **Current Stack**
```typescript
Next.js 15 + App Router
React 19 + TypeScript 5
Tailwind CSS 3.4
Vitest + React Testing Library (USE THIS)
ESLint + Prettier (strict enforcement)
```

### **Quality Gates** (MUST PASS)
- TypeScript strict mode
- ESLint compliance 
- kebab-case file naming
- Test coverage requirements
- i18n implementation

## 🎯 **SUCCESS CRITERIA FOR CONTINUATION**

**Before implementing lease signing form, verify:**
- [ ] All existing components have unit tests
- [ ] Test coverage >80% for critical paths
- [ ] Basic i18n framework implemented
- [ ] Language switching working
- [ ] All tests passing in CI/CD
- [ ] No regression in existing functionality

---

**START NEXT CHAT BY:**
1. **Adding missing unit tests for existing components**
2. **Implementing basic i18n foundation**  
3. **Only THEN proceed to lease signing form**

**FOLLOW TDD/BDD - TESTS FIRST, IMPLEMENTATION SECOND**

**RESPECT ARCHITECTURE DECISIONS - NO CHANGES TO ACTION-BASED ROLE SYSTEM**