# SyncStrike MVP: Flow Specification Documentation

## 📋 Overview

This directory contains the complete flow specification for the **SyncStrike MVP**, a comprehensive Shopify e-commerce audit system that analyzes ad-lander semantic mismatches across 7 core features and generates actionable fixes with revenue impact forecasts.

## 🎯 What is SyncStrike?

SyncStrike identifies mismatches between advertising promises and landing page delivery that cause conversion rate drops in DTC e-commerce stores. The system:

- Scrapes ad copy and landing page content
- Analyzes semantic drift using Claude AI
- Calculates revenue leakage based on DTC benchmarks
- Generates Shopify Liquid/HTML fixes
- Creates advertorial landing pages for high-risk cases
- Audits Shopify app bloat
- Analyzes mobile navigation issues
- Delivers PDF reports via email

## 📚 Documentation Structure

| Document | Description | Purpose |
|----------|-------------|---------|
| **[01-OVERVIEW.md](./01-OVERVIEW.md)** | High-level system overview | Understand the big picture |
| **[02-FLOW-DIAGRAM.md](./02-FLOW-DIAGRAM.md)** | End-to-end flow diagrams (Mermaid) | Visualize data flow and branching logic |
| **[03-JSON-SCHEMAS.md](./03-JSON-SCHEMAS.md)** | Input/output JSON schemas | Validate data structures |
| **[04-CLAUDE-PROMPTS.md](./04-CLAUDE-PROMPTS.md)** | All Claude AI prompts (A-D) | Configure AI analysis |
| **[05-ZAPIER-INTEGRATION.md](./05-ZAPIER-INTEGRATION.md)** | Complete Zapier workflow config | Build automation |
| **[06-WEBFORM-SPEC.md](./06-WEBFORM-SPEC.md)** | Webflow form specification | Create user input form |
| **[07-TEST-CASES.md](./07-TEST-CASES.md)** | 3 test scenarios with expected outputs | Validate system behavior |

## 🚀 Quick Start

### For Developers

1. **Read in order:**
   - Start with `01-OVERVIEW.md` for context
   - Review `02-FLOW-DIAGRAM.md` to understand data flow
   - Study `03-JSON-SCHEMAS.md` for data structures

2. **Implement components:**
   - Use `04-CLAUDE-PROMPTS.md` to configure AI analysis
   - Follow `05-ZAPIER-INTEGRATION.md` to build automation
   - Build form using `06-WEBFORM-SPEC.md`

3. **Test:**
   - Run the 3 test cases from `07-TEST-CASES.md`
   - Validate outputs against expected results

### For Product Managers

- **System Architecture:** `01-OVERVIEW.md` + `02-FLOW-DIAGRAM.md`
- **Feature Specifications:** `03-JSON-SCHEMAS.md` + `04-CLAUDE-PROMPTS.md`
- **User Experience:** `06-WEBFORM-SPEC.md`
- **QA Requirements:** `07-TEST-CASES.md`

### For Designers

- **Form Design:** `06-WEBFORM-SPEC.md` (includes HTML/CSS)
- **PDF Template:** Use JSON output from `03-JSON-SCHEMAS.md`
- **BFCM Theme:** Red/orange urgency accents throughout

## 🎨 7 Core Features

### 1. Semantic Drift Scanner
**Trigger:** Always runs  
**Purpose:** Identifies mismatches between ad copy and landing page  
**Output:** Risk score (0-100), mismatch types, severity ratings

### 2. ROAS Leak Forecaster
**Trigger:** Always runs  
**Purpose:** Calculates revenue impact from mismatches  
**Output:** CVR loss %, monthly revenue leakage ($)

### 3. Advertorial Auto-Builder
**Trigger:** Risk score >= 75 OR explicitly requested  
**Purpose:** Generates high-converting landing page copy  
**Output:** Shopify Liquid section with advertorial content

### 4. App Bloat Buster
**Trigger:** App list provided OR explicitly requested  
**Purpose:** Audits Shopify apps for performance impact  
**Output:** Speed impact %, removal recommendations

### 5. Mobile Menu Medic
**Trigger:** Always runs (unless disabled)  
**Purpose:** Analyzes mobile navigation UX  
**Output:** Issue list, Liquid fixes for mobile nav

### 6. Trust Checkout Shield
**Trigger:** Always runs  
**Purpose:** Recommends trust badges and checkout optimizations  
**Output:** Badge recommendations, integration steps

### 7. Fix Snippet Generator
**Trigger:** Always runs  
**Purpose:** Creates copy-paste Shopify Liquid/HTML fixes  
**Output:** Prioritized code snippets with impact estimates

## 🔄 Data Flow Summary

```
User Input (Webform)
    ↓
Scraping (Ad + Lander)
    ↓
Claude Analysis (Semantic Drift + ROAS)
    ↓
Branching Logic (Risk-based feature triggers)
    ↓
Feature Modules (Advertorial, App Audit, Mobile, etc.)
    ↓
JSON Merge (Combine all outputs)
    ↓
PDF Generation (Documint)
    ↓
Email Delivery (User receives report)
```

## 📊 Branching Logic

| Risk Score | Risk Level | Features Triggered |
|-----------|------------|-------------------|
| 0-35 | Low | Basic fixes only |
| 36-74 | Medium | Fixes + Mobile + Trust Shield |
| 75-89 | High | All features + Advertorial |
| 90-100 | Critical | All features + Priority flag |

**Additional Triggers:**
- App list provided → App Bloat Buster
- `includeAdvertorial: true` → Force advertorial
- `includeAppAudit: true` → Force app audit
- `includeMobileCheck: false` → Skip mobile audit

## 🧪 Test Cases

Three comprehensive test scenarios validate system behavior:

### Test Case 1: Low Mismatch (~20)
- Ad and lander well-aligned
- Expected: Low risk, minimal fixes, NO advertorial
- Processing time: ~35 seconds

### Test Case 2: Medium Mismatch (~55)
- Moderate disconnects (shipping, guarantees)
- Expected: Medium risk, 4-6 fixes, NO advertorial
- Processing time: ~50 seconds

### Test Case 3: High Mismatch (~85)
- Severe disconnect (ad promises not on lander)
- Expected: High risk, 5-8 fixes, ADVERTORIAL generated
- Processing time: ~80 seconds

See `07-TEST-CASES.md` for full test data and expected outputs.

## 🛠️ Tech Stack

| Component | Technology | Purpose |
|-----------|-----------|---------|
| **Frontend** | Webflow | Form builder |
| **Orchestration** | Zapier | Workflow automation |
| **AI Engine** | Claude 3.5 Sonnet | Semantic analysis |
| **Scraping** | Apify / Browserless | Extract ad + lander content |
| **PDF Generation** | Documint | Report creation |
| **Delivery** | SendGrid / Zapier Email | Report delivery |
| **Storage** | Google Sheets / Airtable | Audit logs |

## 💰 Cost Estimates

For 100 audits/month:

| Service | Cost |
|---------|------|
| Zapier Professional | $19.99 |
| Claude API | $15-25 |
| Scraping Services | $10-20 |
| Documint | $29 |
| SendGrid | Free tier |
| **Total** | **$74-94/mo** |

## ⏱️ Performance Targets

| Metric | Target |
|--------|--------|
| Total processing time | < 90 seconds |
| Claude API success rate | > 95% |
| PDF generation success | > 98% |
| Email delivery rate | > 99% |
| Scraping success rate | > 90% |

## 📝 Implementation Checklist

### Phase 1: Setup
- [ ] Review all documentation files
- [ ] Set up Webflow form (06-WEBFORM-SPEC.md)
- [ ] Configure Zapier account and webhooks
- [ ] Obtain API keys (Claude, Documint, SendGrid, Apify)

### Phase 2: Core Implementation
- [ ] Build Zap 1: Form trigger & validation
- [ ] Build Zap 2: Scraping layer (ad + lander)
- [ ] Build Zap 3a: Core semantic analysis
- [ ] Test with mock data

### Phase 3: Feature Modules
- [ ] Build Zap 3b: Advertorial generator
- [ ] Build Zap 3c: App bloat audit
- [ ] Build Zap 3d: Mobile menu audit
- [ ] Implement branching logic (Filters)

### Phase 4: Output & Delivery
- [ ] Build Zap 4: JSON merge & format
- [ ] Create Documint PDF template
- [ ] Build Zap 5: PDF generation
- [ ] Build Zap 6: Email delivery
- [ ] Configure error handling

### Phase 5: Testing
- [ ] Run Test Case 1 (low risk)
- [ ] Run Test Case 2 (medium risk)
- [ ] Run Test Case 3 (high risk)
- [ ] Validate all outputs
- [ ] Test error scenarios

### Phase 6: Launch
- [ ] Beta testing with 3-5 real stores
- [ ] Gather feedback and iterate
- [ ] Performance monitoring setup
- [ ] Documentation for end users
- [ ] Production launch

## 🐛 Troubleshooting

### Common Issues

**Issue:** Zapier webhook not triggering  
**Solution:** Verify Webflow form action URL matches Zapier webhook URL

**Issue:** Claude returns invalid JSON  
**Solution:** Add retry logic with JSON extraction from markdown fences

**Issue:** Scraping fails  
**Solution:** Implement fallback scraper (Apify → Browserless → Manual)

**Issue:** PDF generation fails  
**Solution:** Validate JSON structure matches Documint template fields

**Issue:** High processing time (>120s)  
**Solution:** Run Claude prompts in parallel where possible, cache scraping results

## 📖 Additional Resources

### Industry Benchmarks (DTC)
- **Baseline:** 40% ad-lander mismatch = 25% CVR drop
- **Optimal app count:** 8-12 apps
- **Critical app count:** 47+ apps (30% CVR drag)
- **Shopify performance:** < 3s load time = optimal

### Related Documentation
- [Shopify Liquid Documentation](https://shopify.dev/api/liquid)
- [Claude API Documentation](https://docs.anthropic.com/)
- [Zapier Documentation](https://zapier.com/help)
- [Documint API](https://documint.me/docs)

### Psychology Triggers Used
- **FOMO** (Fear of Missing Out)
- **Scarcity** (Limited stock/time)
- **Authority** (Expert endorsements)
- **Social Proof** (Customer testimonials, review counts)
- **Novelty** (Breakthrough mechanism)
- **Urgency** (Countdown timers, deadlines)

## 🤝 Contributing

This is a specification document for the SyncStrike MVP. To contribute:

1. Read all documentation files
2. Test the 3 test cases
3. Submit feedback on:
   - Missing edge cases
   - Unclear specifications
   - Performance optimizations
   - Additional features

## 📞 Support

For questions about this specification:
- Review the relevant documentation file first
- Check the troubleshooting section
- Refer to test cases for concrete examples

## 🗂️ Version History

| Version | Date | Changes |
|---------|------|---------|
| 1.0 | 2024-11-19 | Initial specification release |

## 📄 License

Internal documentation for SyncStrike MVP implementation.

---

## 🎯 Success Criteria

This specification is considered complete when:

✅ All 7 core features are documented  
✅ JSON schemas are validated  
✅ DTC prompts include benchmarks + leak calculations  
✅ Branching logic is mapped  
✅ Webform fields cover all inputs  
✅ 3 test cases are documented with expected scores  
✅ Zapier step count is estimated (6-7 Zaps)  
✅ Output is ready for Task 2 (Zapier Configuration)  

**Status:** ✅ COMPLETE - Ready for implementation phase

---

**Next Task:** Task 2 - Zapier Workflow Configuration  
**Handoff:** Provide this documentation to Zapier developer for implementation
