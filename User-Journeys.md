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

---

### 🛠️ Tenant Issue Reporting & Resolution Journey

To address the common hesitation tenants feel when reporting property issues — especially with unresponsive or unfriendly landlords — the platform introduces a structured, transparent issue resolution flow:

#### Step-by-Step Journey:
1. **Tenant Submits Issue**  
   - Via guided form with optional photo/video upload  
   - Examples: “Broken heater in bedroom”, “Leaky faucet in kitchen”

2. **Ticket Created & Tracked**  
   - Timestamped, status-tagged, and visible in tenant dashboard  
   - Statuses: Received → In Progress → Resolved

3. **Routing Logic**  
   - If landlord is managing directly, ticket goes to them  
   - If landlord has delegated to a manager, ticket is routed to that provider  
   - Escalation triggers if no response within X days

4. **Resolution & Feedback**  
   - Tenant rates responsiveness and professionalism  
   - Ratings contribute to landlord/manager reputation score

5. **Reputation Consequences**  
   - Poorly rated providers may lose visibility in search results  
   - High-rated managers gain priority placement in the marketplace

#### Strategic Benefits:
- Tenants feel safe and heard  
- Landlords can delegate without losing control  
- Managers gain operational clarity and performance visibility  
- Platform builds trust through transparency and accountability

---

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

## 🧭 Core User Journeys & Flows

The platform supports dynamic user journeys based on role acquisition through action. Below are the core flows for each role, including future expansion into commercial and hospitality contexts.

---

### 👤 Prospect Journey
- Begins with natural-language property search (AI or traditional)
- Browses vacant listings via list or map view
- Optional: signs up to save favorites or unlock extra AI queries

---

### 🏠 Tenant Journey
- Signs lease digitally to acquire tenant role
- Gains access to tenant dashboard with lease details and ticketing system
- Can report property issues via structured ticket form:
  - Photo/video upload
  - Status tracking
  - Escalation logic if unresolved
  - Optional anonymity
- After resolution, leaves feedback that contributes to landlord/manager reputation

---

### 🧑‍💼 Landlord Journey
- Lists property to acquire landlord role
- Views portfolio via dashboard and map view
- Receives inquiries and manages leases
- Can delegate issue handling to verified managers
- Gains visibility through responsiveness and feedback scores

---

### 🧑‍💼 Manager Journey
- Onboarded as service provider (not a user role)
- Assigned properties by landlords
- Handles tenant tickets via SLA-aware inbox
- Reputation score based on resolution speed and tenant feedback
- Optional: access to analytics and multi-property tools

---

### 🧑‍💼 Agent Journey
- Onboarded as transactional service provider
- Promotes listings and schedules viewings
- Uses map view to visualize assigned listings and inquiry activity
- Optional: route planning and prospect engagement tools

---

### 🏢 Future Journeys: Establishment Properties
- **Merchant Onboarding**: Shop owners lease retail units in malls or mixed-use buildings
- **Hotel Room Management**: Hospitality managers oversee occupancy, maintenance, and booking status
- **Office Space Leasing**: Agents and landlords manage flexible office units with dynamic availability
- **Multi-Tenant SLA Flows**: Managers handle service requests across multiple business tenants with priority routing and analytics

These future journeys will reuse core platform components (e.g., ticketing, map view, reputation scoring) while adapting terminology and workflows to suit commercial and hospitality contexts.

---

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

## 🎯 Journey Diagrams

### 1. **Role Acquisition Flowchart**
  ```mermaid
  graph TD
    A[Prospect] --> B[Signs Lease → Tenant]
    A --> C[Lists Property → Landlord]
    B --> D[Also Lists → Multi-role]
    C --> E[Also Signs → Multi-role]
  ```
---

### 2. **Prospect Journey**
```mermaid
graph TD
  A[Prospect visits platform] --> B[Uses AI search to explore listings]
  B --> C[Finds a suitable property]
  C --> D[Initiates lease signing]
  D --> E[Becomes Tenant]

```

### 3. **Tenant Journey**
```mermaid
graph TD
  A[Tenant logs in] --> B[Views active lease]
  B --> C[Submits service request]
  C --> D[Uses AI to ask about lease terms]
  D --> E[Considers listing own property]
  E --> F[Creates listing → Becomes Multi-role]

```

### 4. **Landlord Journey**
```mermaid
graph TD
  A[Landlord logs in] --> B[Creates property listing]
  B --> C[Uses AI to optimize description]
  C --> D[Manages tenant applications]
  D --> E[Signs lease with tenant]
  E --> F[Uses service marketplace]

```

### 5. **Manager Journey**
```mermaid
graph TD
  A[Manager accesses dashboard] --> B[Views portfolio analytics]
  B --> C[Uses AI for insights]
  C --> D[Responds to service requests]
  D --> E[Coordinates with landlords and tenants]

```

---

### 6. **Multi-Role User Lifecycle**
- Show how a user evolves over time:
  ```mermaid
  graph TD
    A[Prospect] --> B[Tenant]
    B --> C[Landlord]
    C --> D[Multi-role]
    D --> E[Uses service marketplace]
  ```

---

### 7. **AI Search Touchpoint Overlay**
```mermaid
flowchart TD
  subgraph Prospect
    P1[Visits platform]
    P2[Uses AI search to find listings]
  end

  subgraph Tenant
    T1[Reviews lease terms]
    T2[Uses AI to ask about clauses]
  end

  subgraph Landlord
    L1[Creates listing]
    L2[Uses AI to optimize description]
  end

  subgraph Manager
    M1[Views portfolio dashboard]
    M2[Uses AI for insights]
  end

  P2 --> T2
  T2 --> L2
  L2 --> M2

```
---

