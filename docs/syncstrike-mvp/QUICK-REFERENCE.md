# SyncStrike MVP: Quick Reference Guide

## 🔗 Document Links

| Need to... | Go to... |
|-----------|----------|
| Understand the system | [01-OVERVIEW.md](./01-OVERVIEW.md) |
| See data flow diagrams | [02-FLOW-DIAGRAM.md](./02-FLOW-DIAGRAM.md) |
| Validate JSON structures | [03-JSON-SCHEMAS.md](./03-JSON-SCHEMAS.md) |
| Configure AI prompts | [04-CLAUDE-PROMPTS.md](./04-CLAUDE-PROMPTS.md) |
| Build Zapier workflows | [05-ZAPIER-INTEGRATION.md](./05-ZAPIER-INTEGRATION.md) |
| Create the webform | [06-WEBFORM-SPEC.md](./06-WEBFORM-SPEC.md) |
| Run test scenarios | [07-TEST-CASES.md](./07-TEST-CASES.md) |

## 📊 At a Glance

### System Components

```
Webflow Form → Zapier (6 Zaps) → Claude AI → Documint PDF → Email
                    ↓
              Apify/Browserless (Scraping)
```

### Processing Time

- **Low risk audit:** ~35 seconds
- **Medium risk audit:** ~50 seconds
- **High risk audit (all features):** ~80 seconds

### Cost Per Audit

~$0.75-0.95 per audit (100 audits/month pricing)

## 🎯 7 Core Features Cheat Sheet

| # | Feature | Trigger | Output |
|---|---------|---------|--------|
| 1 | **Semantic Drift Scanner** | Always | Risk score 0-100, mismatch list |
| 2 | **ROAS Leak Forecaster** | Always | CVR loss %, $ leakage/mo |
| 3 | **Advertorial Auto-Builder** | Score ≥75 OR forced | Shopify Liquid landing page |
| 4 | **App Bloat Buster** | Apps provided OR forced | Speed impact, removal list |
| 5 | **Mobile Menu Medic** | Always (unless disabled) | UX issues + Liquid fixes |
| 6 | **Trust Checkout Shield** | Always | Badge recommendations |
| 7 | **Fix Snippet Generator** | Always | Liquid/HTML code snippets |

## 🔀 Branching Logic Quick Reference

```
Score 0-35   → Low Risk    → Basic fixes only
Score 36-74  → Medium Risk → Fixes + Mobile + Trust
Score 75-89  → High Risk   → All features + Advertorial
Score 90-100 → Critical    → All features + Priority flag
```

## 📝 Input Fields (Webform)

| Field | Type | Required | Validation |
|-------|------|----------|------------|
| `adUrl` | URL | Yes | HTTP/HTTPS |
| `landerUrl` | URL | Yes | HTTP/HTTPS |
| `adSpend` | Number (slider) | Yes | 5000-20000 |
| `category` | Dropdown | Yes | 9 options |
| `appList` | Textarea | No | Comma-separated |
| `email` | Email | Yes | Valid email |
| `storeName` | Text | No | Any string |
| `includeAdvertorial` | Checkbox | No | Boolean |
| `includeAppAudit` | Checkbox | No | Boolean |
| `includeMobileCheck` | Checkbox | No | Boolean (default true) |

## 🧪 Test Cases Quick Summary

### Test 1: Low Risk (~20)
- Ad: "40% Off Vitamin C Serum"
- Lander: Shows "40% Off" prominently
- ✅ Good alignment, minor tweaks only

### Test 2: Medium Risk (~55)
- Ad: "B2G1 Free + Free Shipping"
- Lander: No mention of deals
- ⚠️ Moderate disconnect, multiple fixes needed

### Test 3: High Risk (~85)
- Ad: "60% Off + Free Bottle + Midnight Deadline"
- Lander: Generic page, full price
- 🚨 Severe disconnect, advertorial generated

## 🔑 API Keys Required

```env
CLAUDE_API_KEY=sk-ant-xxxx
DOCUMINT_API_KEY=dm_xxxx
SENDGRID_API_KEY=SG.xxxx (or use Zapier Email)
APIFY_API_KEY=apify_xxxx
BROWSERLESS_API_KEY=xxxx
```

## 📋 Zapier Workflow Summary

| Zap | Purpose | Trigger/Action |
|-----|---------|----------------|
| 1 | Form input | Webflow form submission |
| 2a/2b | Scraping | Ad text + Lander HTML |
| 3a | Core analysis | Claude Prompt A (Semantic Drift) |
| 3b | Advertorial | Claude Prompt B (if score ≥75) |
| 3c | App audit | Claude Prompt C (if apps provided) |
| 3d | Mobile audit | Claude Prompt D (always) |
| 4 | JSON merge | Combine all outputs |
| 5 | PDF generation | Documint API |
| 6 | Email delivery | SendGrid or Zapier Email |
| 7 | Logging | Google Sheets (optional) |

## 🎨 Design Tokens (BFCM Theme)

```css
--primary-color: #E74C3C;      /* Red/orange urgency */
--secondary-color: #FF6B6B;    /* Lighter accent */
--success-color: #27AE60;      /* Green for positive */
--text-dark: #2C3E50;
--text-light: #7F8C8D;
```

## 📊 DTC Benchmarks

| Metric | Benchmark | Source |
|--------|-----------|--------|
| Mismatch → CVR drop | 40% mismatch = 25% CVR loss | DTC industry average |
| Optimal app count | 8-12 apps | 10k+ store analysis |
| Critical app count | 47+ apps (30% speed drag) | Shopify performance data |
| App bloat multiplier | Beauty: 1.2x, Supplements: 1.3x | Category-specific |

## ⚡ Performance Targets

```
✅ Processing time:        < 90 seconds
✅ Claude API success:     > 95%
✅ PDF generation:         > 98%
✅ Email delivery:         > 99%
✅ Scraping success:       > 90%
```

## 🐛 Common Errors & Fixes

| Error | Quick Fix |
|-------|-----------|
| Invalid JSON from Claude | Add retry with regex extraction |
| Scraping fails | Use fallback scraper (Apify → Browserless) |
| Zapier timeout | Increase timeout to 120s, optimize prompts |
| PDF generation fails | Validate JSON schema match |
| Wrong advertorial trigger | Check Filter: `score >= 75 OR includeAdvertorial` |

## 📱 Mobile UX Issues Detected

- ❌ **CTA not visible** → Sticky bottom button
- ❌ **No sticky header** → Fixed position nav
- ❌ **Nav too deep** → Simplify menu structure (max 2 levels)
- ❌ **Touch targets small** → Min 44×44px

## 🔧 Liquid Fix Template

```liquid
{% if condition %}
  <div class="fix-component">
    <!-- Your fix here -->
  </div>
{% endif %}
```

## 📄 Output JSON Structure (Simplified)

```json
{
  "score": 0-100,
  "riskLevel": "low|medium|high|critical",
  "risks": [...],
  "roas": {
    "estimatedCvrLoss": "XX%",
    "estimatedLeakage": "$X,XXX/mo"
  },
  "fixes": [...],
  "advertorial": {...},
  "appAudit": {...},
  "mobile": {...},
  "trustShield": {...}
}
```

## 🚦 Status Indicators

| Risk Level | Color | Action |
|-----------|-------|--------|
| Low (0-35) | 🟢 Green | Minor optimizations |
| Medium (36-74) | 🟡 Yellow | Important fixes |
| High (75-89) | 🟠 Orange | Critical + Advertorial |
| Critical (90-100) | 🔴 Red | Urgent intervention |

## 📞 Implementation Support

**Question:** Where do I start?
**Answer:** Read [README.md](./README.md) → [01-OVERVIEW.md](./01-OVERVIEW.md) → Pick component to build

**Question:** How do I test?
**Answer:** Use [07-TEST-CASES.md](./07-TEST-CASES.md) with mock data

**Question:** What's the data flow?
**Answer:** See [02-FLOW-DIAGRAM.md](./02-FLOW-DIAGRAM.md) Mermaid diagrams

**Question:** Where are the AI prompts?
**Answer:** All 4 prompts (A-D) in [04-CLAUDE-PROMPTS.md](./04-CLAUDE-PROMPTS.md)

**Question:** How do I build Zapier workflows?
**Answer:** Step-by-step in [05-ZAPIER-INTEGRATION.md](./05-ZAPIER-INTEGRATION.md)

## 📈 Success Metrics to Track

```
□ Form submission rate
□ Scraping success rate
□ Claude API response time
□ PDF generation success rate
□ Email delivery rate
□ Average processing time
□ Cost per audit
□ User satisfaction (via feedback)
```

## 🎯 MVP Launch Checklist

- [ ] All 7 docs reviewed
- [ ] Webflow form deployed
- [ ] All 6 Zaps configured
- [ ] API keys added to Zapier
- [ ] Documint template created
- [ ] Test Case 1 passes
- [ ] Test Case 2 passes
- [ ] Test Case 3 passes
- [ ] Error handling tested
- [ ] Beta testers lined up
- [ ] Monitoring dashboard ready

## 🔗 External Resources

- **Shopify Liquid:** https://shopify.dev/api/liquid
- **Claude API:** https://docs.anthropic.com/
- **Zapier:** https://zapier.com/help
- **Documint:** https://documint.me/docs
- **Webflow:** https://university.webflow.com/

## 💡 Pro Tips

1. **Always test with real ads first** - Mock data doesn't capture nuance
2. **Start with Test Case 1** - It's the simplest validation path
3. **Monitor Claude API costs** - Use free $20 credit wisely
4. **Cache scraping results** - Don't re-scrape the same URL
5. **Validate JSON religiously** - Invalid JSON kills the entire flow

---

**Last Updated:** 2024-11-19  
**Version:** 1.0  
**Status:** ✅ Complete and ready for implementation
