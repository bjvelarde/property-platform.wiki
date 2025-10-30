# Property Management Platform

## 📘 Executive Summary

This project reimagines property search and management through a unified, AI-powered platform. Instead of dropdowns and filters, users describe what they want in natural language — and the system returns matched listings instantly. Whether you're a prospect, tenant, landlord, or manager, the platform adapts to your role dynamically, offering a seamless experience across the rental lifecycle.

Key innovations include:
- **AI-powered search** with 3 free queries/day and ad unlocks for extras
- **Role acquisition through action**, not selection — users become tenants by signing leases, landlords by listing properties
- **Service marketplace** for property managers and agents
- **Supabase backend** with LangChain + OpenAI integration
- **Global-first design** with multilingual support and scalable monetization
- **Map-based property visualization** using MapLibre and geocoding API for address-to-location conversion
- **Role-adaptive map view** with dynamic markers and region-aware centering for prospects, tenants, landlords, managers, and agents
- **Flexible property type support** for future expansion into commercial, hospitality, and mixed-use spaces

The monetization strategy is lean and scalable: ad unlocks offset AI costs, referral fees monetize service connections, and premium tiers (including SaaS subscriptions and AI bundles) support high-value users. This approach keeps the platform accessible while supporting sustainable growth.

---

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
- **[Technical Specifications](Technical-Specifications)** – Tech stack, architecture, coding standards, testing strategy, **geolocation & mapping integration**, **role-adaptive map view**
- **[Active Sprint](Active-Sprint)** - What we're working on RIGHT NOW

### User Experience
- **[User Journeys](User-Journeys)** - Detailed user flows, personas, international scenarios
- **[Issue Reporting & Resolution](User-Journeys#issue-reporting)** – Ticketing system for tenants to report property issues, with status tracking, escalation logic, and optional anonymity. Integrated with service provider routing for landlords who delegate management.

### 🛠️ Issue Reporting & Resolution

To address common tenant concerns around reporting property issues — especially in cases where landlords are unresponsive or unfriendly — the platform includes a structured ticketing system:

- **Ticket Submission**: Tenants can report issues (e.g., broken heater, plumbing) via a guided form with optional photo/video upload.
- **Status Tracking**: Each ticket includes timestamps, status updates, and resolution logs.
- **Escalation Logic**: If no response is received within a defined timeframe, the issue is escalated to platform support or routed to a designated service provider.
- **Anonymity Option**: Tenants can choose to submit feedback anonymously to reduce fear of retaliation.
- **Service Routing**: Landlords who opt out of direct management can assign a verified property manager to handle tenant issues.
- **Review & Reputation System**: After resolution, tenants rate responsiveness and professionalism. Ratings contribute to landlord/manager visibility and trust scores.

This system ensures accountability, transparency, and a safer experience for tenants — while giving landlords flexibility to delegate responsibilities.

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
- Ticketing system architecture scoped and schema drafted (Supabase + role-based routing)


### What's NOT Implemented Yet ❌
- Prospect property browsing experience
- Unified adaptive dashboard  
- Landlord role acquisition (property creation)
- Tenant role acquisition (lease signing)
- Any user journey flows or UI components
- Tenant issue reporting system (ticketing flow with escalation and feedback)


### Next Priority 🎯
- Implement prospect property browsing experience
- Build unified adaptive dashboard
- Create property listing flow for landlord acquisition
- Implement lease signing for tenant acquisition
- Create demo data and presentation materials
- Design and implement tenant issue reporting system
- Build feedback and rating mechanism for service providers and landlords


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

