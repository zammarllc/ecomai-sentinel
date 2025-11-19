# SyncStrike MVP: Zapier Integration Points

## Overview

This document outlines the complete Zapier workflow configuration for the SyncStrike MVP audit loop. The system uses 6-7 Zaps orchestrating form input, scraping, AI analysis, PDF generation, and email delivery.

---

## Zap Architecture

```
Zap 1: Form Trigger & Validation
    ↓
Zap 2: Parallel Scraping (Ad + Lander)
    ↓
Zap 3: Core AI Analysis (Semantic Drift)
    ↓
Zap 3b: Conditional Advertorial Generation
    ↓
Zap 3c: Conditional App Audit
    ↓
Zap 3d: Mobile Audit
    ↓
Zap 4: JSON Merge & Format
    ↓
Zap 5: PDF Generation (Documint)
    ↓
Zap 6: Email Delivery
    ↓
Zap 7: Logging & Analytics (Optional)
```

---

## Zap 1: Form Trigger & Validation

### Trigger
- **App:** Webflow
- **Event:** New Form Submission
- **Form Name:** "SyncStrike Audit Request"

### Steps

#### 1.1 Catch Webhook
```javascript
// Webflow Form Fields Mapping
{
  "adUrl": "{{trigger.ad_url}}",
  "landerUrl": "{{trigger.lander_url}}",
  "adSpend": "{{trigger.ad_spend}}",
  "category": "{{trigger.category}}",
  "appList": "{{trigger.app_list}}",
  "includeAdvertorial": "{{trigger.include_advertorial}}",
  "includeAppAudit": "{{trigger.include_app_audit}}",
  "includeMobileCheck": "{{trigger.include_mobile_check}}",
  "userEmail": "{{trigger.email}}",
  "storeName": "{{trigger.store_name}}"
}
```

#### 1.2 Validate URLs (Code by Zapier - JavaScript)
```javascript
// Validate ad URL
const adUrl = inputData.adUrl;
const landerUrl = inputData.landerUrl;

function isValidUrl(string) {
  try {
    const url = new URL(string);
    return url.protocol === "http:" || url.protocol === "https:";
  } catch (_) {
    return false;
  }
}

if (!isValidUrl(adUrl)) {
  throw new Error(`Invalid ad URL: ${adUrl}`);
}

if (!isValidUrl(landerUrl)) {
  throw new Error(`Invalid lander URL: ${landerUrl}`);
}

// Validate ad spend range
const adSpend = parseFloat(inputData.adSpend);
if (adSpend < 5000 || adSpend > 20000) {
  throw new Error(`Ad spend must be between $5,000 and $20,000. Received: $${adSpend}`);
}

output = {
  validated: true,
  adUrl: adUrl,
  landerUrl: landerUrl,
  adSpend: adSpend,
  timestamp: new Date().toISOString()
};
```

#### 1.3 Store Input JSON (Google Sheets or Airtable)
- **App:** Google Sheets
- **Action:** Create Spreadsheet Row
- **Spreadsheet:** "SyncStrike Audits"
- **Worksheet:** "Inputs"
- **Fields:**
  - Timestamp: `{{1.2.timestamp}}`
  - Ad URL: `{{1.2.adUrl}}`
  - Lander URL: `{{1.2.landerUrl}}`
  - Ad Spend: `{{1.2.adSpend}}`
  - Category: `{{trigger.category}}`
  - User Email: `{{trigger.userEmail}}`
  - Status: "Processing"

---

## Zap 2: Scraping Layer

### Zap 2a: Scrape Ad Text

#### 2a.1 Detect Ad Platform (Code by Zapier)
```javascript
const adUrl = inputData.adUrl;
let platform = 'unknown';

if (adUrl.includes('facebook.com') || adUrl.includes('fb.com')) {
  platform = 'meta';
} else if (adUrl.includes('google.com/ads') || adUrl.includes('googleads')) {
  platform = 'google';
} else {
  platform = 'direct';
}

output = { platform: platform, adUrl: adUrl };
```

#### 2a.2 Scrape Ad Content (Webhooks by Zapier → Apify/Browserless)

**Option A: Meta Ads (Facebook Ad Library)**
```json
POST https://api.apify.com/v2/acts/YOUR_ACT_ID/runs
{
  "adUrl": "{{2a.1.adUrl}}",
  "extractHeadline": true,
  "extractBody": true,
  "extractCta": true
}
```

**Option B: Google Ads**
```json
POST https://chrome.browserless.io/content
{
  "url": "{{2a.1.adUrl}}",
  "selector": ".ad-content"
}
```

**Option C: Direct URL (Generic Scraper)**
```json
POST https://api.scrapingbee.com/
{
  "url": "{{2a.1.adUrl}}",
  "render_js": false,
  "extract_rules": {
    "headline": "h1",
    "body": "p",
    "cta": "button, .cta"
  }
}
```

#### 2a.3 Format Ad Text (Code by Zapier)
```javascript
const scrapedData = inputData.scraped;

const adText = `
Headline: ${scrapedData.headline || 'N/A'}

Body:
${scrapedData.body || 'N/A'}

CTA: ${scrapedData.cta || 'N/A'}
`.trim();

output = {
  adText: adText,
  platform: inputData.platform
};
```

### Zap 2b: Scrape Lander HTML

#### 2b.1 Fetch Landing Page (Webhooks by Zapier → Browserless)
```json
POST https://chrome.browserless.io/content
{
  "url": "{{1.2.landerUrl}}",
  "waitFor": 2000
}
```

#### 2b.2 Parse Lander Content (Code by Zapier)
```javascript
const html = inputData.html;
const cheerio = require('cheerio'); // Zapier includes cheerio

const $ = cheerio.load(html);

// Extract text content
const heroHeadline = $('h1').first().text().trim();
const bodyText = $('body').text().replace(/\s+/g, ' ').trim().substring(0, 3000);
const ctaButtons = [];
$('button, .btn, a[class*="cta"]').each((i, el) => {
  ctaButtons.push($(el).text().trim());
});

// Extract navigation structure
const navHtml = $('nav, header').html() || '';
const hasHamburger = $('.hamburger, .menu-toggle, [class*="mobile-menu"]').length > 0;

// Extract trust elements
const trustElements = [];
$('[class*="guarantee"], [class*="trust"], [class*="badge"]').each((i, el) => {
  trustElements.push($(el).text().trim());
});

output = {
  heroHeadline: heroHeadline,
  bodyText: bodyText,
  ctaButtons: ctaButtons.join(', '),
  navHtml: navHtml.substring(0, 1000),
  hasHamburger: hasHamburger,
  trustElements: trustElements.join(', ')
};
```

---

## Zap 3: AI Analysis Layer

### Zap 3a: Core Semantic Drift Analysis

#### 3.1 Call Claude API (Webhooks by Zapier)
```json
POST https://api.anthropic.com/v1/messages
Headers:
  x-api-key: {{env.CLAUDE_API_KEY}}
  anthropic-version: 2023-06-01
  content-type: application/json

Body:
{
  "model": "claude-3-5-sonnet-20241022",
  "max_tokens": 4096,
  "temperature": 0.7,
  "messages": [
    {
      "role": "user",
      "content": "You are SyncStrike, an expert Shopify e-commerce auditor...\n\n**Ad Text:**\n{{2a.3.adText}}\n\n**Landing Page HTML/Text:**\n{{2b.2.bodyText}}\n\n**Ad Spend:** ${{1.2.adSpend}}/month\n**Product Category:** {{trigger.category}}\n\n[Full Prompt A from 04-CLAUDE-PROMPTS.md]"
    }
  ]
}
```

#### 3.2 Parse Claude Response (Code by Zapier)
```javascript
const response = inputData.response;
let jsonOutput;

try {
  // Try direct parse
  jsonOutput = JSON.parse(response);
} catch (e) {
  // Try extracting from markdown fence
  const match = response.match(/```json\n(.*?)\n```/s);
  if (match) {
    jsonOutput = JSON.parse(match[1]);
  } else {
    throw new Error('Failed to parse Claude response as JSON');
  }
}

// Validate required fields
if (!jsonOutput.score || !jsonOutput.riskLevel || !jsonOutput.risks) {
  throw new Error('Invalid Claude response structure');
}

output = jsonOutput;
```

#### 3.3 Store Core Analysis (Google Sheets)
- **Action:** Update Spreadsheet Row
- **Row:** Match by timestamp from Zap 1
- **Fields:**
  - Risk Score: `{{3.2.score}}`
  - Risk Level: `{{3.2.riskLevel}}`
  - CVR Loss: `{{3.2.roas.estimatedCvrLoss}}`
  - Revenue Leak: `{{3.2.roas.estimatedLeakage}}`

---

### Zap 3b: Conditional Advertorial Generation

#### 3b.1 Check Trigger Conditions (Filter by Zapier)
```
Only continue if:
  ({{3.2.score}} is greater than or equal to 75)
  OR
  ({{trigger.includeAdvertorial}} equals "true")
```

#### 3b.2 Format Risks Summary (Code by Zapier)
```javascript
const risks = inputData.risks;
const topRisks = risks.slice(0, 3); // Top 3 risks

const risksSummary = topRisks.map((risk, index) => 
  `${index + 1}. ${risk.type}: ${risk.description}`
).join('\n');

output = {
  risksSummary: risksSummary,
  adHeadline: inputData.adHeadline || 'N/A'
};
```

#### 3b.3 Call Claude API for Advertorial (Webhooks by Zapier)
```json
POST https://api.anthropic.com/v1/messages
Body:
{
  "model": "claude-3-5-sonnet-20241022",
  "max_tokens": 4096,
  "messages": [
    {
      "role": "user",
      "content": "You are a world-class DTC copywriter...\n\n**Risk Score:** {{3.2.score}}/100\n**Top Mismatches:**\n{{3b.2.risksSummary}}\n\n[Full Prompt B from 04-CLAUDE-PROMPTS.md]"
    }
  ]
}
```

#### 3b.4 Parse Advertorial Response (Code by Zapier)
```javascript
// Same JSON parsing logic as 3.2
const response = inputData.response;
let advertorial;

try {
  advertorial = JSON.parse(response);
} catch (e) {
  const match = response.match(/```json\n(.*?)\n```/s);
  advertorial = match ? JSON.parse(match[1]) : { generated: false };
}

output = advertorial;
```

---

### Zap 3c: Conditional App Audit

#### 3c.1 Check Trigger Conditions (Filter by Zapier)
```
Only continue if:
  ({{trigger.appList}} is not empty)
  OR
  ({{trigger.includeAppAudit}} equals "true")
```

#### 3c.2 Prepare App List (Code by Zapier)
```javascript
const appList = inputData.appList || '';
const apps = appList.split(',').map(app => app.trim()).filter(app => app.length > 0);

output = {
  appList: appList,
  appCount: apps.length
};
```

#### 3c.3 Call Claude API for App Audit (Webhooks by Zapier)
```json
POST https://api.anthropic.com/v1/messages
Body:
{
  "model": "claude-3-5-sonnet-20241022",
  "max_tokens": 2048,
  "messages": [
    {
      "role": "user",
      "content": "You are a Shopify performance optimization expert...\n\n**Installed Apps:**\n{{3c.2.appList}}\n\n**Total App Count:** {{3c.2.appCount}}\n\n[Full Prompt C from 04-CLAUDE-PROMPTS.md]"
    }
  ]
}
```

---

### Zap 3d: Mobile Menu Audit

#### 3d.1 Check Trigger Condition (Filter by Zapier)
```
Only continue if:
  {{trigger.includeMobileCheck}} does not equal "false"
```

#### 3d.2 Call Claude API for Mobile Audit (Webhooks by Zapier)
```json
POST https://api.anthropic.com/v1/messages
Body:
{
  "model": "claude-3-5-sonnet-20241022",
  "max_tokens": 2048,
  "messages": [
    {
      "role": "user",
      "content": "You are a mobile UX expert...\n\n**Navigation HTML:**\n{{2b.2.navHtml}}\n\n[Full Prompt D from 04-CLAUDE-PROMPTS.md]"
    }
  ]
}
```

---

## Zap 4: JSON Merge & Format

### 4.1 Merge All Outputs (Code by Zapier)
```javascript
// Collect all analysis outputs
const coreAnalysis = {
  score: inputData.score,
  riskLevel: inputData.riskLevel,
  risks: inputData.risks,
  roas: inputData.roas,
  fixes: inputData.fixes
};

const advertorial = inputData.advertorial || { generated: false };
const appAudit = inputData.appAudit || null;
const mobile = inputData.mobile || null;

// Generate Trust Shield recommendations (simple logic)
const trustShield = {
  recommendations: [
    {
      type: "money_back_guarantee",
      description: "Add 30-day money-back guarantee badge",
      placement: "Product page, above Add to Cart"
    },
    {
      type: "secure_checkout_icons",
      description: "Display SSL and payment security icons",
      placement: "Cart and checkout pages"
    }
  ],
  integrationSteps: [
    "1. Upload trust badge SVG to theme assets",
    "2. Insert Liquid snippet in product template",
    "3. Style with CSS for prominence"
  ]
};

const fullOutput = {
  ...coreAnalysis,
  advertorial: advertorial,
  appAudit: appAudit,
  mobile: mobile,
  trustShield: trustShield,
  metadata: {
    timestamp: new Date().toISOString(),
    category: inputData.category,
    storeName: inputData.storeName
  }
};

output = {
  fullJson: JSON.stringify(fullOutput, null, 2),
  score: coreAnalysis.score,
  riskLevel: coreAnalysis.riskLevel,
  leakage: coreAnalysis.roas.estimatedLeakage
};
```

### 4.2 Store Complete Output (Google Sheets)
- **Action:** Update Spreadsheet Row
- **Fields:**
  - Full JSON Output: `{{4.1.fullJson}}`
  - Status: "Analysis Complete"

---

## Zap 5: PDF Generation

### 5.1 Format for Documint Template (Code by Zapier)
```javascript
const analysis = JSON.parse(inputData.fullJson);

// Format risks for table
const risksTable = analysis.risks.map(risk => ({
  type: risk.type.replace(/_/g, ' ').toUpperCase(),
  ad: risk.adText.substring(0, 100),
  lander: risk.landerText.substring(0, 100),
  severity: risk.severity
}));

// Format fixes with syntax highlighting prep
const fixesFormatted = analysis.fixes.map((fix, index) => ({
  number: index + 1,
  title: fix.riskType.replace(/_/g, ' ').toUpperCase(),
  liquid: fix.liquid,
  html: fix.html,
  description: fix.description,
  impact: fix.estimatedImpact || 'N/A',
  priority: fix.priority || 'medium'
}));

output = {
  // Executive Summary
  storeName: inputData.storeName || 'Your Store',
  auditDate: new Date().toLocaleDateString(),
  riskScore: analysis.score,
  riskLevel: analysis.riskLevel.toUpperCase(),
  cvrLoss: analysis.roas.estimatedCvrLoss,
  revenueLeakage: analysis.roas.estimatedLeakage,
  
  // Risks Table
  risksTable: risksTable,
  
  // Fixes
  fixes: fixesFormatted,
  
  // Advertorial (if generated)
  hasAdvertorial: analysis.advertorial.generated,
  advertorialTitle: analysis.advertorial.title || '',
  advertorialBody: analysis.advertorial.bodyPreview || '',
  
  // App Audit
  hasAppAudit: !!analysis.appAudit,
  appCount: analysis.appAudit?.totalApps || 0,
  appRiskLevel: analysis.appAudit?.riskLevel || 'N/A',
  appRecommendations: analysis.appAudit?.recommendations.join('\n') || '',
  
  // Mobile Audit
  mobileFindings: analysis.mobile?.navAudit || 'No mobile audit performed',
  
  // Branding
  logoUrl: 'https://yourdomain.com/syncstrike-logo.png',
  brandColor: '#E74C3C' // BFCM red/orange
};
```

### 5.2 Call Documint API (Webhooks by Zapier)
```json
POST https://api.documint.me/1/templates/YOUR_TEMPLATE_ID/render
Headers:
  Authorization: Bearer {{env.DOCUMINT_API_KEY}}
  Content-Type: application/json

Body:
{
  "data": {
    "storeName": "{{5.1.storeName}}",
    "auditDate": "{{5.1.auditDate}}",
    "riskScore": "{{5.1.riskScore}}",
    "riskLevel": "{{5.1.riskLevel}}",
    "cvrLoss": "{{5.1.cvrLoss}}",
    "revenueLeakage": "{{5.1.revenueLeakage}}",
    "risksTable": {{5.1.risksTable}},
    "fixes": {{5.1.fixes}},
    "hasAdvertorial": {{5.1.hasAdvertorial}},
    "advertorialTitle": "{{5.1.advertorialTitle}}",
    "hasAppAudit": {{5.1.hasAppAudit}},
    "appCount": "{{5.1.appCount}}",
    "mobileFindings": "{{5.1.mobileFindings}}"
  },
  "format": "pdf",
  "filename": "SyncStrike_Audit_{{5.1.storeName}}_{{5.1.auditDate}}.pdf"
}
```

### 5.3 Store PDF URL (Google Sheets)
- **Action:** Update Spreadsheet Row
- **Fields:**
  - PDF URL: `{{5.2.url}}`
  - Status: "PDF Generated"

---

## Zap 6: Email Delivery

### 6.1 Format Email Content (Code by Zapier)
```javascript
const storeName = inputData.storeName || 'Your Store';
const riskScore = inputData.riskScore;
const leakage = inputData.revenueLeakage;
const pdfUrl = inputData.pdfUrl;

let riskEmoji = '⚠️';
if (riskScore >= 75) riskEmoji = '🚨';
else if (riskScore < 36) riskEmoji = '✅';

const emailSubject = `${riskEmoji} Your SyncStrike Audit Results: ${leakage} Revenue at Risk`;

const emailBody = `
Hi ${storeName} team,

Your SyncStrike audit is complete! Here's what we found:

📊 RISK SCORE: ${riskScore}/100 (${inputData.riskLevel})
💸 ESTIMATED REVENUE LEAK: ${leakage}
📉 CVR IMPACT: ${inputData.cvrLoss} conversion loss

🎯 KEY FINDINGS:
Your ad promises and landing page are misaligned, causing visitors to bounce before converting. Our analysis identified specific disconnects between what your ads say and what your landing page delivers.

📄 FULL REPORT:
Download your comprehensive audit report with actionable Shopify Liquid fixes:
${pdfUrl}

🚀 NEXT STEPS:
1. Review the top 3 priority fixes in your PDF
2. Implement the Liquid snippets (copy-paste ready)
3. Test your changes with a small ad budget
4. Expect 8-15% CVR improvement within 7 days

Questions? Reply to this email or visit docs.syncstrike.com

—
The SyncStrike Team
`.trim();

output = {
  subject: emailSubject,
  body: emailBody
};
```

### 6.2 Send Email (Gmail or SendGrid)

**Option A: Gmail by Zapier**
- **Action:** Send Email
- **To:** `{{trigger.userEmail}}`
- **Subject:** `{{6.1.subject}}`
- **Body:** `{{6.1.body}}`
- **Attachment:** `{{5.2.url}}`

**Option B: SendGrid**
```json
POST https://api.sendgrid.com/v3/mail/send
Headers:
  Authorization: Bearer {{env.SENDGRID_API_KEY}}
  Content-Type: application/json

Body:
{
  "personalizations": [
    {
      "to": [{ "email": "{{trigger.userEmail}}" }],
      "subject": "{{6.1.subject}}"
    }
  ],
  "from": { "email": "audits@syncstrike.com", "name": "SyncStrike" },
  "content": [
    {
      "type": "text/html",
      "value": "<html><body>{{6.1.body}}</body></html>"
    }
  ],
  "attachments": [
    {
      "content": "{{5.2.pdfBase64}}",
      "filename": "SyncStrike_Audit.pdf",
      "type": "application/pdf"
    }
  ]
}
```

---

## Zap 7: Logging & Analytics (Optional)

### 7.1 Log Completion (Google Sheets)
- **Action:** Update Spreadsheet Row
- **Fields:**
  - Status: "Complete"
  - Completion Time: `{{6.2.timestamp}}`
  - Email Sent: "Yes"

### 7.2 Track Metrics (Google Analytics or Mixpanel)
```json
POST https://www.google-analytics.com/collect
Body:
v=1
&tid=UA-XXXXX-Y
&cid={{trigger.userEmail}}
&t=event
&ec=audit
&ea=complete
&el={{4.1.riskLevel}}
&ev={{3.2.score}}
```

---

## Error Handling & Retries

### Global Error Handling

For each Zap, configure error handling:

1. **Retry Logic:**
   - Max retries: 3
   - Retry delay: 5 seconds (exponential backoff)

2. **Error Notifications:**
   - Send Slack alert on failure
   - Store error details in Google Sheets "Errors" tab

3. **Fallbacks:**
   - If scraping fails → Send manual input request email
   - If Claude API fails → Use fallback summary message
   - If PDF fails → Send JSON output as attachment

### Error Notification Template (Slack)

```
🚨 SyncStrike Audit Failed

User: {{trigger.userEmail}}
Step: {{failed_step}}
Error: {{error_message}}

Input Data:
- Ad URL: {{trigger.adUrl}}
- Lander URL: {{trigger.landerUrl}}

Action Required: Manual review
```

---

## Environment Variables

Required API keys and secrets:

```env
CLAUDE_API_KEY=sk-ant-xxxx
DOCUMINT_API_KEY=dm_xxxx
SENDGRID_API_KEY=SG.xxxx
APIFY_API_KEY=apify_xxxx
BROWSERLESS_API_KEY=xxxx
GOOGLE_SHEETS_AUTH=<OAuth token>
```

---

## Testing Checklist

Before launch, test each Zap with:

✅ Valid input (happy path)
✅ Invalid URLs (error handling)
✅ Missing optional fields (appList empty)
✅ Low risk score (<35) - minimal features
✅ High risk score (>75) - full feature set
✅ Large app list (50+ apps)
✅ API timeout scenarios
✅ Email delivery to various providers

---

## Performance Monitoring

Track these metrics in Google Sheets or analytics:

| Metric | Target | Alert Threshold |
|--------|--------|----------------|
| Total processing time | <90s | >120s |
| Claude API success rate | >95% | <90% |
| PDF generation success rate | >98% | <95% |
| Email delivery rate | >99% | <97% |
| Scraping success rate | >90% | <85% |

---

## Cost Estimates (Monthly)

Based on 100 audits/month:

| Service | Usage | Cost |
|---------|-------|------|
| Zapier Professional | 2,000 tasks | $19.99 |
| Claude API (Anthropic) | ~400 requests | $15-25 |
| Apify / Browserless | 200 scrapes | $10-20 |
| Documint | 100 PDFs | $29 |
| SendGrid | 100 emails | Free tier |
| **Total** | | **$74-94/mo** |

---

## Zapier Folder Structure

Organize Zaps in Zapier dashboard:

```
📁 SyncStrike MVP
  📄 [1] Form Trigger & Validation
  📄 [2a] Scrape Ad Text
  📄 [2b] Scrape Lander HTML
  📄 [3a] Core Semantic Analysis
  📄 [3b] Advertorial Generator
  📄 [3c] App Bloat Audit
  📄 [3d] Mobile Menu Audit
  📄 [4] JSON Merge & Format
  📄 [5] PDF Generation
  📄 [6] Email Delivery
  📄 [7] Logging & Analytics
  📄 [ERROR] Error Handler
```

---

## Next Steps

1. ✅ Create Webflow form with exact field names
2. ✅ Set up Documint PDF template
3. ✅ Configure Zapier Zaps in order (1 → 7)
4. ✅ Add API keys to Zapier secrets
5. ✅ Test with 3 test cases (low/medium/high risk)
6. ✅ Monitor first 10 production runs
7. ✅ Optimize based on performance data
