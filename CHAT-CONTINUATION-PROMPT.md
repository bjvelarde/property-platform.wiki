# CHAT CONTINUATION PROMPT - PROPERTY MANAGEMENT PLATFORM

## 🚨 **READ THIS ENTIRE CONTEXT BEFORE PROCEEDING**

## 🎯 **IMMEDIATE CONTEXT & STATUS**

**WE ARE IN:** Week 1, Days 6-7 of MVP Foundation  
**CURRENT FOCUS:** Completing tenant role acquisition system  
**URGENT TASK:** Implement lease signing form to finish prospect → tenant journey

## 📚 **DOCUMENTATION AVAILABLE (GitHub Wiki)**

**START HERE:** [Home](https://github.com/bvelarde/property-platform/wiki) - Main navigation hub
- **[Project Overview](https://github.com/bvelarde/property-platform/wiki/Project-Overview)** - Business vision, i18n strategy, architecture decisions
- **[Active Sprint](https://github.com/bvelarde/property-platform/wiki/Active-Sprint)** - EXACTLY what to work on NOW
- **[Technical Specifications](https://github.com/bvelarde/property-platform/wiki/Technical-Specifications)** - Tech stack, testing strategy, coding standards
- **[User Journeys](https://github.com/bvelarde/property-platform/wiki/User-Journeys)** - User flows, i18n scenarios, acceptance criteria
- **[Development Roadmap](https://github.com/bvelarde/property-platform/wiki/Development-Roadmap)** - Full project timeline

## 🏗️ **CRITICAL ARCHITECTURE DECISIONS (DO NOT CHANGE)**

### **Action-Based Role System** 🔒 LOCKED
- No upfront role selection - all users start as "prospects"
- **Tenant**: Automatic when signing lease
- **Landlord**: Automatic when creating property listing  
- **Multi-role**: Users can be prospect + tenant + landlord simultaneously

### **Unified Dashboard** 🔒 LOCKED
- Single `/dashboard` route that adapts to user roles
- Dynamic sections appear based on acquired roles
- No role-specific routes (`/dashboard/landlord`, `/dashboard/tenant` removed)

### **Internationalization First** 🔒 LOCKED
- Support for: EN, ZH-TW, ZH-CN, KO, JA
- Built into architecture from foundation
- Language detection & persistence

### **Coding Standards** 🔒 LOCKED
- **File naming**: kebab-case (`property-search.tsx`)
- **Components**: PascalCase (`PropertySearch`)
- **Exports**: `export default function ComponentName() {}`
- **Apostrophes**: Use `&apos;` in JSX text

## ✅ **WHAT'S COMPLETELY WORKING**

- Prospect browsing (search, filters, cards, detail views)
- Property creation → Landlord role acquisition  
- Unified dashboard with role-based UI
- Code quality (ESLint, TypeScript, Prettier)
- File structure cleanup (removed old role-specific routes)

## 🚨 **IMMEDIATE NEXT TASKS (START HERE)**

### **CRITICAL PATH - Complete Tenant Acquisition**
1. **Implement `lease-signing-form.tsx`** (designed but not built)
2. **Integrate with property detail flow** (add "Sign Lease" button)
3. **Connect tenant role triggers** in properties page
4. **Test prospect → tenant journey** end-to-end

### **TDD/BDD REQUIREMENT** 🆕
- Write tests for every component/feature completed
- Follow BDD patterns from Technical Specifications
- Maintain >70% test coverage for critical paths

## 🛠️ **TECHNICAL CONTEXT**

### **Current Stack**
```typescript
Next.js 15, React 19, TypeScript, Tailwind CSS
LocalStorage (temporary) → Supabase migration in Week 2
Vitest + React Testing Library (TDD/BDD approach)
```

### **File Structure**
```
app/dashboard/page.tsx              # Unified dashboard
app/dashboard/properties/create/page.tsx
app/properties/page.tsx
components/ (all kebab-case)
lib/ (utilities, role-acquisition.ts)
```

### **Testing Strategy** 🆕
- Unit tests: Utilities, pure functions
- Integration tests: Component interactions  
- E2E tests: Critical user journeys
- BDD patterns: Given-When-Then structure

## 📋 **SUCCESS CRITERIA FOR CONTINUATION**

**Before moving to new features, verify:**
- [ ] Lease signing form implemented and working
- [ ] Tenant role acquisition triggers functioning
- [ ] Prospect → tenant journey tested end-to-end
- [ ] Tests written for new functionality
- [ ] No regression in existing features

## 🔗 **QUICK REFERENCES**

- **Role Acquisition Logic**: `lib/role-acquisition.ts`
- **Property Types**: `lib/property-types.ts` 
- **Mock Data**: `lib/property-mock-data.ts`
- **Favorites**: `lib/favorites-utils.ts`

## 🎯 **START DEVELOPMENT WITH**

**Begin by implementing the lease signing form component to complete the tenant acquisition path. Follow TDD/BDD approach - write tests first, then implement functionality.**

---

**THIS CONTEXT ENSURES CONTINUITY - DO NOT PROCEED WITHOUT READING ALL DOCUMENTATION LINKS ABOVE**