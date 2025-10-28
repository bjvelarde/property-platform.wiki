# Property Management Platform

## 📘 Executive Summary

This project reimagines property search and management through a unified, AI-powered platform. Instead of dropdowns and filters, users describe what they want in natural language — and the system returns matched listings instantly. Whether you're a prospect, tenant, landlord, or manager, the platform adapts to your role dynamically, offering a seamless experience across the rental lifecycle.

Key innovations include:
- **AI-powered search** with 3 free queries/day and ad unlocks for extras
- **Role acquisition through action**, not selection — users become tenants by signing leases, landlords by listing properties
- **Service marketplace** for property managers and agents
- **Supabase backend** with LangChain + OpenAI integration
- **Global-first design** with multilingual support and scalable monetization

The monetization strategy is lean and scalable: ad unlocks offset AI costs, while premium tiers are reserved for high-value tools like analytics and automation. This approach keeps the platform accessible while supporting sustainable growth.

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
