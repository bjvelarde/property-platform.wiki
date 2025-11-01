# MiLogia

## 📘 Executive Summary

**MiLogia™** is a globally adaptive, AI-powered property platform built around **RATA™ (Role Acquisition Through Action)** — a proprietary framework where users evolve into tenants, landlords, or multi-role participants through real-world actions, not selections. Whether browsing, leasing, or listing, the platform adapts dynamically to each user’s journey.

Instead of dropdowns and filters, users describe what they want in natural language — and MiLogia returns matched listings instantly. The experience is multilingual, map-based, and role-aware from the start.

### 🔑 Key Innovations
- **RATA™ Framework** — Users acquire roles by signing leases, listing properties, or managing portfolios. No role selection screens.
- **AI-Powered Search** — Natural language input with 3 free queries/day; ad unlocks for extras.
- **Service Marketplace** — Connects landlords with verified property managers and agents.
- **Global-First Design** — Supports 6 languages and migration-focused markets (HK, Mainland China, UK, Canada).
- **Map-Based Visualization** — Role-adaptive map view using MapLibre and geocoding API.
- **Flexible Property Types** — Supports residential, commercial, hospitality, and mixed-use listings.
- **Lean Monetization Strategy** — Ad unlocks offset AI costs; referral fees and SaaS tiers support sustainable growth.

MiLogia is designed to scale across borders, empower small-to-mid-sized property managers, and deliver trust-driven experiences for tenants and landlords alike.

---

## 🏠 Welcome to MiLogia™

**MiLogia™** is a globally adaptive property platform powered by **RATA™ (Role Acquisition Through Action)** — our proprietary framework where users evolve into tenants, landlords, or multi-role participants through real-world actions. No role selection screens. No decision paralysis. Just intuitive progression.

Whether you're browsing listings, signing leases, or listing properties, MiLogia adapts to your journey and unlocks the tools you need — all within a unified, multilingual experience.

---

### 🌟 Core Philosophy: RATA™
**Role Acquisition Through Action** ✅ FOUNDATION ESTABLISHED  
Users evolve naturally through platform usage:
- **Prospects** by default — browsing listings ✅ IMPLEMENTED  
- **Tenants** by signing leases [IN PROGRESS]  
- **Landlords** by listing properties ✅ IMPLEMENTED  
- **Multi-role users** by doing both  
This behavior-driven model mirrors real-world progression and unlocks dynamic platform capabilities.

---

### 🌍 Global-First Design ✅ IMPLEMENTED  
Built for international users and migration-focused markets, with full support for:
- English (en) ✅  
- Traditional Chinese (zh-TW) ✅  
- Simplified Chinese (zh-CN) ✅  
- Korean (ko) ✅  
- Japanese (ja) ✅  
- Hindi (hi) ✅  

Expansion-ready for **Mainland China**, **UK**, and **Canada** — key regions for cross-border property investment, remote tenancy, and migration-driven demand.

---

## 📚 MiLogia Documentation

Welcome to the MiLogia™ platform — a globally adaptive, AI-powered property ecosystem built on the **RATA™ (Role Acquisition Through Action)** framework. This documentation outlines our strategic vision, technical architecture, and user experience flows. Whether you're contributing to development, reviewing business strategy, or preparing investor materials, this is your source of truth.

### Strategic & Planning  
- **[MiLogia Vision & RATA™ Framework](Project-Overview)** — Core philosophy, global expansion strategy, and role-adaptive architecture  
- **[Development Roadmap](Development-Roadmap)** — Timeline from MVP to international pilot programs and commercial mode activation

### Technical & Implementation  
- **[Technical Specifications](Technical-Specifications)** — Supabase schema, LangChain integration, multilingual routing, geolocation logic, and role-adaptive UI  
- **[Active Sprint](Active-Sprint)** — Current development focus, including tenant flows, dashboard logic, and ticketing system

### User Experience  
- **[User Journeys](User-Journeys)** — RATA™-driven flows for prospects, tenants, landlords, and multi-role users across international contexts  
- **[Issue Reporting & Resolution](User-Journeys#issue-reporting)** — Structured ticketing system with escalation logic, anonymity options, and feedback loops powering reputation scores

### 🛠️ Issue Reporting & Resolution

MiLogia™ includes a structured, trust-driven ticketing system designed to protect tenants, empower landlords, and enable service providers to deliver professional support. This system is tightly integrated with the **RATA™ framework**, ensuring that issue resolution flows adapt to the user's role and responsibilities.

#### 🔧 Key Features

- **Guided Ticket Submission**  
  Tenants report issues (e.g., broken heater, plumbing) via a structured form with optional photo/video upload.

- **Status Tracking**  
  Each ticket includes timestamps, status updates, and resolution logs — visible to tenants, landlords, and managers.

- **Escalation Logic**  
  If no response is received within a defined timeframe, the issue is escalated to platform support or routed to a designated service provider.

- **Anonymity Option**  
  Tenants may submit feedback anonymously to reduce fear of retaliation — especially in sensitive landlord-tenant relationships.

- **Service Routing**  
  Landlords who opt out of direct management can assign verified property managers to handle tenant issues.

- **Review & Reputation System**  
  After resolution, tenants rate responsiveness and professionalism. Ratings contribute to landlord and manager visibility, trust scores, and placement priority in the service marketplace.

---

#### 🧠 Strategic Impact

- Builds **accountability** and **transparency** into the rental experience  
- Enables **delegated management** for landlords  
- Powers **reputation scoring** for service providers  
- Drives **platform engagement** through feedback loops  
- Supports **multi-role users** with differentiated views and permissions

---

## 🚀 Current Status

**Platform:** MiLogia™  
**Framework:** Powered by RATA™ (Role Acquisition Through Action)  
**Phase:** Week 1 MVP Foundation + Demo Preparation  
**Progress:** ~50% Complete  
**Focus:** Building user journey components, role acquisition flows, and demo-ready presentation materials

---

### ✅ What’s Working
- **Internationalization System** — Full i18n with 6 languages implemented and functional  
- **Global Database Schema** — Country codes, multi-currency support, and language preferences  
- **Locale Infrastructure** — JSON translation files in `public/locales/`  
- **Dynamic Routing** — Next.js App Router with `[locale]` parameter  
- **Language Selector Component** — Fully functional locale switching  
- **Database Foundation** — Drizzle ORM schema deployed to Supabase  
- **API Architecture** — tRPC routers and client configuration  
- **Authentication Setup** — NextAuth with Supabase adapter  
- **Testing Infrastructure** — Vitest, React Testing Library  
- **Code Quality** — ESLint, Prettier, TypeScript strict mode  
- **Technical Foundation** — Ready for RATA™-driven user journey implementation  
- **Ticketing System** — Architecture scoped, schema drafted (Supabase + role-based routing)

---

### ❌ Not Yet Implemented
- Prospect property browsing experience  
- Unified adaptive dashboard  
- Tenant role acquisition (lease signing)  
- Full landlord listing flow  
- User journey UI components  
- Ticketing flow with escalation and feedback

---

### 🎯 Next Priorities
- Implement prospect property browsing experience  
- Build unified adaptive dashboard  
- Create property listing flow for landlord acquisition  
- Implement lease signing for tenant acquisition  
- Design and implement ticketing system  
- Build feedback and rating mechanism for service providers and landlords  
- Prepare demo data and investor presentation materials

---

### 🎬 Demo Preparation for Investors
- [ ] Curated HK property data for demo  
- [ ] Demo mode toggle (sample vs. real data)  
- [ ] 10-minute investor presentation script  
- [ ] Cyberport application package (business plan, financials)

---

## 🚀 Go-to-Market & User Acquisition Strategy

MiLogia™ is designed to scale across borders, empower boutique property managers, and serve migration-focused users in Hong Kong, Mainland China, the UK, and Canada. Our strategy blends local traction with international pilot programs — all powered by the RATA™ framework and a service-first marketplace.

---

### Phase 1: Hong Kong Launch + Manager Partnership Program

#### 🎯 Target Segments
- Tech-forward boutique managers (50–200 properties)  
- International-focused agencies with expat expertise  
- Progressive large agencies undergoing digital transformation  

#### 🧲 Value Proposition
- Operational efficiency through cloud-native tools  
- New revenue streams via service marketplace  
- Competitive edge against large agencies with HK$50K+ marketing budgets  
- International reach through multilingual platform and migration-ready UX

#### 🤝 Pilot Program Structure
- 3-month free tier with dedicated onboarding  
- CSV/API import tools for existing portfolios  
- Co-marketing campaigns with partner agencies  
- Feature prioritization input from pilot partners

---

### Phase 2: International Expansion Pilots (UK, Canada, Mainland China)

#### 🌍 Strategic Rationale
- HK buyers actively purchase properties in UK and Canada for migration and investment  
- Mainland Chinese buyers dominate global property markets, including HK, London, and Vancouver  
- Remote purchasing is normalized — MiLogia’s AI search and map-based browsing are ideal for sight-unseen transactions

#### 🧭 Pilot Strategy
- Curated static listings from trusted UK/Canada developers  
- Verified agent onboarding with reputation scoring  
- Migration-focused filters (e.g., school zones, visa eligibility)  
- Regional landing pages with localized UX and language support  
- Legal review checkpoints to maintain SaaS-only compliance

---

## 📞 Getting Started with MiLogia™

Welcome to **MiLogia™** — a globally adaptive property platform powered by **RATA™ (Role Acquisition Through Action)**. Whether you're a developer, strategist, investor, or partner, this section helps you dive in quickly and confidently.

---

### 🧭 New to the Project?
Start here:
1. **[MiLogia Vision & RATA™ Framework](Project-Overview)** — Understand our philosophy and global expansion strategy  
2. **[Technical Specifications](Technical-Specifications)** — Review the architecture, tech stack, and implementation decisions  
3. **[Active Sprint](Active-Sprint)** — See what we’re building right now

---

### 🛠️ Contributing to Development?
Check these first:
- **[Coding Standards](Technical-Specifications#coding-standards)** — Naming conventions, formatting, and architectural patterns  
- **[Testing Strategy](Technical-Specifications#testing-strategy)** — Unit, integration, and role-based flow testing  
- **[File Naming](Technical-Specifications#file-naming-conventions)** — Consistent structure for components, locales, and schemas

---

