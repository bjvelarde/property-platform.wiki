# User Journeys

## 👥 User Personas

### 1. The International Prospect (Alex Chen)
- **Demographics**: 28-year-old software engineer, bilingual (English/Chinese)
- **Location**: San Francisco, but frequently visits family in Taiwan
- **Tech Comfort**: High - expects modern, multilingual digital experiences
- **Goals**: Find rental property, comfortable using platform in preferred language
- **Pain Points**: English-only platforms feel exclusionary, hard to share with non-English speaking family

### 2. The Multi-Property Owner (Yuki Tanaka)
- **Demographics**: 45-year-old property investor, Japanese expat
- **Location**: Owns properties in US and Japan
- **Language Preference**: Japanese primary, English professional
- **Goals**: Manage international property portfolio, hire local managers
- **Pain Points**: Different platforms for different countries, language barriers with local tenants

### 3. The Local Renter (Min-ji Park)
- **Demographics**: 26-year-old graduate student from South Korea
- **Location**: Studying in Toronto, limited English proficiency
- **Goals**: Find student housing, communicate with landlord in Korean if possible
- **Pain Points**: Difficulty understanding rental agreements in English, limited local Korean-speaking options

### 4. The Professional Manager (Wei Zhang)
- **Demographics**: 35-year-old property management professional
- **Location**: Vancouver, serves Chinese and English-speaking clients
- **Goals**: Grow client base, provide bilingual services
- **Pain Points**: Fragmented client communication across language barriers

## 🏢 Property Manager Journey

### Scenario: Tech-forward Manager Adopts Platform

#### 1. DISCOVERY & ONBOARDING
- Receives partnership invitation with demo access
- Attends virtual platform walkthrough
- Signs founding partner agreement
- Receives data migration kit and support

#### 2. DATA MIGRATION
- Uploads existing portfolio via CSV import
- Validates property data and translations
- Invites existing landlords to platform
- Trains team on new workflow tools

#### 3. ACTIVE PLATFORM USAGE
- Lists new properties with multi-language support
- Manages tenant applications and communications
- Uses analytics to optimize portfolio performance
- Hires additional services through marketplace

#### 4. BUSINESS GROWTH
- Expands international tenant base
- Reduces vacancy rates through better matching
- Increases service revenue through marketplace
- Becomes case study for platform success

---

## 🌐 Language Selection Journey

### Initial Language Detection & Selection
```
User Visits Platform
         ↓
Auto-detect browser language (navigator.language)
         ↓
Check supported languages [en, zh-TW, zh-CN, ko, ja]
         ↓
If detected language in supported list → Set as initial language
         ↓
If not supported → Default to English (en)
         ↓
Show language selector in header (accessible on all pages)
         ↓
User can manually change language at any time
```

### Language Preference Persistence
```
// User language flow
1. First visit: Use browser detection or default (en)
2. Manual selection: Update preference in localStorage
3. Signed-in users: Save preference to user profile
4. All visits: Respect stored language preference
```

### Current Implementation Status ✅

#### Working Language System
```
// Current implementation flow
User Visits Platform → Auto-detect Browser Language → 
Check Supported Locales [en, zh-TW, zh-CN, ko, ja, hi] → 
Set Initial Language → Render Application

// Manual switching with full page reload
Language Selector → Locale Route Change (/en → /ja) → 
Full Application Re-render → Maintained Application State

#### Technical Achievements
- ✅ 6/6 languages implemented and functional
- ✅ SSG prerendering working for all locale routes
- ✅ Hydration errors resolved
- ✅ ESLint import/order compliance
- ✅ Production build validation

#### Language Detection Priority (Implemented)
1. URL path parameter (/ja, /ko, etc.)
2. Manual user selection (persisted in URL)
3. Browser language detection (navigator.language)
4. Default to English (en)
---

## 🎯 Core User Journeys

### Journey 1: Prospect → Tenant (International Flow)

#### Scenario: Alex finds rental in preferred language
```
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
```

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
```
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
```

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
```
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
```

### Journey 4: Bilingual Service Provider (Wei's Workflow)

#### Scenario: Manager serves clients in multiple languages
```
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
```

---

## 🌍 Internationalization-Specific Features

### Language-Aware Search
```typescript
// Search considerations per language
const searchConfig = {
  en: { fuzzy: true, synonyms: ['apt', 'apartment'] },
  zh: { characterBased: true, pinyinSupport: true },
  ko: { hangulDecomposition: true },
  ja: { romajiSupport: true, kanjiKanaMapping: true }
}
```

### Language Preference Flow

**First-time Visitor Experience:**
1. Visits platform → Sees English (default)
2. Switches to Japanese → Uses Japanese for current session
3. Closes browser → Returns to English default on next visit
4. Signs up → Prompted to set permanent language preference

**Registered User Experience:**
1. Signs in → Automatically loads saved language preference  
2. All sessions and devices respect user setting
3. Can temporarily override via URL parameters
4. Manages preference in user profile settings

### Content Display Strategy
```
PROPERTY CONTENT HIERARCHY:
1. Original language (as uploaded by landlord)
2. Machine translation (Google Translate API)
3. Human translation (professional service - premium)
4. Community translations (crowdsourced - future)

USER PREFERENCE:
1. Preferred language if available
2. Fallback to English with translation option
3. Indicate translation quality/source
```

### Date, Time & Currency Formatting
```typescript
// Per-locale formatting
const formatters = {
  en: { date: 'MM/DD/YYYY', currency: '$1,234.56', time: '2:30 PM' },
  zh: { date: 'YYYY年MM月DD日', currency: '¥1,234.56', time: '14:30' },
  ko: { date: 'YYYY년 MM월 DD일', currency: '₩1,234', time: '오후 2:30' },
  ja: { date: 'YYYY年MM月DD日', currency: '¥1,235', time: '14時30分' }
}
```

---

## 🧪 Test Scenarios for International Journeys

### Language Switching Tests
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

### RTL Language Considerations (Future)
```typescript
describe('RTL Language Support', () => {
  it('should adjust layout for RTL languages', () => {
    // Future: Arabic, Hebrew support
    const { container } = render(<Dashboard language="ar" />)
    expect(container).toHaveStyle('direction: rtl')
  })
})
```

### Localized Form Validation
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

---

## 📊 Success Metrics for International Journeys

### Language Adoption
- **Primary Metric**: % of users using non-English interfaces (> 20% target)
- **Retention**: Do non-English users have similar retention to English users?
- **Completion**: Conversion rates by language (should be comparable)

### User Satisfaction
- **CSAT Scores**: By language group
- **Support Tickets**: Language-related issues per 1000 users
- **Feature Usage**: Are international features being utilized?

### Business Impact
- **Geographic Expansion**: User growth in target regions
- **Service Utilization**: Manager hiring across language barriers
- **Revenue**: Premium features adoption by language group

---

## 🔧 Technical Implementation Notes

### Language Detection Priority
```typescript
1. User manual selection (highest priority)
2. User profile preference (if authenticated)
3. localStorage preference (previous visit)
4. Browser language detection
5. Default to English
```

### Content Fallback Strategy
```typescript
// If translation missing, show:
1. Original content (if understandable)
2. English fallback with translation indicator
3. Placeholder with "Translation coming soon"
```

### Performance Considerations
- Bundle splitting by language
- Lazy loading of translation files
- CDN for static locale files
- Caching strategies per language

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
