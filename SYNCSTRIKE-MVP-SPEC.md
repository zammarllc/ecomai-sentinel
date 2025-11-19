# SyncStrike MVP: Flow Specification

## 📍 Location

Complete flow specification documentation is located in:

```
/docs/syncstrike-mvp/
```

## 📚 Documentation Files

1. **[README.md](./docs/syncstrike-mvp/README.md)** - Start here for complete overview
2. **[QUICK-REFERENCE.md](./docs/syncstrike-mvp/QUICK-REFERENCE.md)** - Fast lookup guide
3. **[01-OVERVIEW.md](./docs/syncstrike-mvp/01-OVERVIEW.md)** - System architecture & features
4. **[02-FLOW-DIAGRAM.md](./docs/syncstrike-mvp/02-FLOW-DIAGRAM.md)** - Data flow diagrams (Mermaid)
5. **[03-JSON-SCHEMAS.md](./docs/syncstrike-mvp/03-JSON-SCHEMAS.md)** - Input/output schemas
6. **[04-CLAUDE-PROMPTS.md](./docs/syncstrike-mvp/04-CLAUDE-PROMPTS.md)** - AI prompts (A-D)
7. **[05-ZAPIER-INTEGRATION.md](./docs/syncstrike-mvp/05-ZAPIER-INTEGRATION.md)** - Zapier workflows
8. **[06-WEBFORM-SPEC.md](./docs/syncstrike-mvp/06-WEBFORM-SPEC.md)** - Webflow form specification
9. **[07-TEST-CASES.md](./docs/syncstrike-mvp/07-TEST-CASES.md)** - 3 test scenarios

## 🎯 What is SyncStrike?

SyncStrike is a comprehensive Shopify e-commerce audit system covering **7 core features**:

1. **Semantic Drift Scanner** - Identifies ad-lander mismatches
2. **ROAS Leak Forecaster** - Calculates revenue impact
3. **Advertorial Auto-Builder** - Generates landing page copy
4. **App Bloat Buster** - Audits Shopify app performance
5. **Mobile Menu Medic** - Analyzes mobile navigation
6. **Trust Checkout Shield** - Recommends trust optimizations
7. **Fix Snippet Generator** - Creates Shopify Liquid fixes

## 🚀 Quick Start

### For Developers
```bash
cd docs/syncstrike-mvp/
cat README.md
```

### For Product Managers
Read in order:
1. `README.md` - System overview
2. `01-OVERVIEW.md` - Architecture
3. `02-FLOW-DIAGRAM.md` - Data flow

### For Implementation
1. Review all 9 documentation files
2. Set up Webflow form using `06-WEBFORM-SPEC.md`
3. Configure Zapier using `05-ZAPIER-INTEGRATION.md`
4. Test with scenarios from `07-TEST-CASES.md`

## 📊 System Flow

```
User Input (Webform) → Scraping → Claude AI Analysis → 
Branching Logic → Feature Modules → PDF Generation → Email Delivery
```

**Processing Time:** 30-90 seconds  
**Cost Per Audit:** ~$0.75-0.95 (at 100 audits/month)

## ✅ Deliverables Status

✅ End-to-end audit loop diagram  
✅ JSON input schema (webform)  
✅ JSON output schema (Claude diff)  
✅ DTC Echo AI prompts (Prompts A-D)  
✅ Zapier integration points (6-7 Zaps)  
✅ Webform fields specification  
✅ 3 test cases with expected outputs  

**Status:** COMPLETE - Ready for Task 2 (Zapier Configuration)

## 🔗 External Links

- **Shopify Liquid Docs:** https://shopify.dev/api/liquid
- **Claude API:** https://docs.anthropic.com/
- **Zapier Help:** https://zapier.com/help
- **Documint:** https://documint.me/docs

## 📞 Support

For implementation questions, refer to the comprehensive documentation in `/docs/syncstrike-mvp/`

---

**Version:** 1.0  
**Created:** 2024-11-19  
**Branch:** `syncstrike-mvp-flow-spec-multi-feature-audit-loop`
