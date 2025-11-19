# SyncStrike MVP: Multi-Feature Audit Loop Specification

## Overview

SyncStrike is a comprehensive Shopify e-commerce auditing system that analyzes ad-lander mismatches across 7 core features and generates actionable fixes, revenue impact forecasts, and custom landing pages.

## Core Features

1. **Semantic Drift Scanner** - Identifies mismatches between ad copy and landing page content
2. **ROAS Leak Forecaster** - Calculates revenue impact from ad-lander disconnects using DTC benchmarks
3. **Advertorial Auto-Builder** - Generates high-converting Shopify landing page sections
4. **App Bloat Buster** - Audits installed Shopify apps for performance impact
5. **Mobile Menu Medic** - Analyzes and fixes mobile navigation issues
6. **Trust Checkout Shield** - Recommends trust badges and checkout optimizations
7. **Fix Snippet Generator** - Produces Shopify Liquid and HTML code snippets for identified issues

## System Architecture

```
┌─────────────┐     ┌──────────────┐     ┌─────────────┐     ┌──────────────┐
│   Webflow   │────▶│    Zapier    │────▶│   Claude    │────▶│   Documint   │
│   Webform   │     │ Orchestration│     │   API       │     │   PDF Gen    │
└─────────────┘     └──────────────┘     └─────────────┘     └──────────────┘
                           │                     │                    │
                           │                     │                    │
                           ▼                     ▼                    ▼
                    ┌─────────────┐      ┌─────────────┐     ┌──────────────┐
                    │  Scraping   │      │   AI Risk   │     │    Email     │
                    │  Services   │      │  Analysis   │     │  Delivery    │
                    └─────────────┘      └─────────────┘     └──────────────┘
```

## Data Flow

1. **Input** → User submits audit request via Webflow form
2. **Scrape** → Zapier triggers scraping of ad text and lander HTML
3. **Analyze** → Claude API analyzes content and identifies risks
4. **Branch** → Based on risk score, trigger appropriate feature modules
5. **Generate** → Create fixes, advertorials, and recommendations
6. **Report** → Merge all outputs and generate PDF report
7. **Deliver** → Email report to user

## Branching Logic

| Risk Score | Risk Level | Triggered Features |
|-----------|------------|-------------------|
| 0-35      | Low        | Basic fixes + recommendations |
| 36-74     | Medium     | Fixes + Mobile audit + Trust shield |
| 75-89     | High       | All features + Advertorial builder |
| 90-100    | Critical   | All features + Priority flagging |

**Additional Triggers:**
- `appList` provided → App Bloat Buster
- `includeAdvertorial: true` → Advertorial Auto-Builder
- `includeAppAudit: true` → App Bloat Buster
- `includeMobileCheck: true` → Mobile Menu Medic

## Revenue Impact Calculation

Based on DTC industry benchmarks:

- **40% mismatch** = ~25% CVR drop
- **Formula:** `Monthly Ad Spend × (CVR Loss %) = Revenue Leakage`
- **Example:** $10,000/mo spend × 25% CVR loss = $2,500/mo leakage

## Tech Stack

- **Frontend:** Webflow (form builder)
- **Orchestration:** Zapier (workflow automation)
- **AI Engine:** Claude API (Anthropic)
- **Scraping:** Apify / Browserless
- **PDF Generation:** Documint
- **Delivery:** Email (Zapier or SendGrid)

## Development Phases

1. ✅ **Phase 1:** Flow specification (this document)
2. **Phase 2:** Zapier workflow configuration
3. **Phase 3:** Claude prompt optimization
4. **Phase 4:** PDF template design
5. **Phase 5:** Beta testing with 3 test cases
6. **Phase 6:** Production launch

## Related Documentation

- [End-to-End Flow Diagram](./02-FLOW-DIAGRAM.md)
- [JSON Schemas](./03-JSON-SCHEMAS.md)
- [Claude Prompts](./04-CLAUDE-PROMPTS.md)
- [Zapier Integration](./05-ZAPIER-INTEGRATION.md)
- [Webform Specification](./06-WEBFORM-SPEC.md)
- [Test Cases](./07-TEST-CASES.md)
