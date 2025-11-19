# SyncStrike MVP: End-to-End Audit Loop Flow Diagram

## High-Level Flow

```mermaid
flowchart TD
    A[Webflow Form Submission] --> B[Zapier Trigger]
    B --> C{Validate Input}
    C -->|Invalid| D[Error Email]
    C -->|Valid| E[Store Input JSON]
    
    E --> F[Scrape Ad Text]
    E --> G[Scrape Lander HTML]
    
    F --> H{Scraping Success?}
    G --> H
    H -->|No| I[Fallback: Manual Input]
    H -->|Yes| J[Merge Scraped Data]
    
    J --> K[Claude: Semantic Drift Analysis]
    K --> L[Parse Risk Score & Output]
    
    L --> M{Risk Score >= 75?}
    M -->|Yes| N[Claude: Advertorial Builder]
    M -->|No| O[Skip Advertorial]
    
    L --> P{appList Provided?}
    P -->|Yes| Q[Claude: App Bloat Audit]
    P -->|No| R[Skip App Audit]
    
    L --> S[Claude: Mobile Menu Audit]
    L --> T[Generate Trust Shield Recommendations]
    
    N --> U[Merge All Outputs]
    O --> U
    Q --> U
    R --> U
    S --> U
    T --> U
    
    U --> V[Generate PDF Report]
    V --> W[Email to User]
    W --> X[Log Completion]
```

## Detailed Branching Logic

```mermaid
flowchart LR
    A[Risk Score Calculated] --> B{Score Range}
    
    B -->|0-35 Low| C[Basic Fixes Only]
    B -->|36-74 Medium| D[Fixes + Mobile + Trust]
    B -->|75-89 High| E[All Features + Advertorial]
    B -->|90-100 Critical| F[All Features + Priority Flag]
    
    C --> G[Generate Report]
    D --> G
    E --> G
    F --> G
```

## Feature Toggle Logic

```mermaid
flowchart TD
    A[Input Received] --> B{includeAdvertorial?}
    B -->|true| C[Force Advertorial Generation]
    B -->|false| D{Risk Score >= 75?}
    D -->|Yes| C
    D -->|No| E[Skip Advertorial]
    
    A --> F{includeAppAudit?}
    F -->|true| G[Force App Audit]
    F -->|false| H{appList Provided?}
    H -->|Yes| G
    H -->|No| I[Skip App Audit]
    
    A --> J{includeMobileCheck?}
    J -->|true| K[Force Mobile Audit]
    J -->|false| L{Risk Score >= 36?}
    L -->|Yes| K
    L -->|No| M[Skip Mobile Audit]
```

## Data Flow with Zapier Steps

```mermaid
sequenceDiagram
    participant User
    participant Webflow
    participant Zapier
    participant Scraper
    participant Claude
    participant Documint
    participant Email
    
    User->>Webflow: Submit Form
    Webflow->>Zapier: Trigger (Zap 1)
    Zapier->>Zapier: Validate & Store JSON
    
    Zapier->>Scraper: Fetch Ad Text (Zap 2a)
    Zapier->>Scraper: Fetch Lander HTML (Zap 2b)
    Scraper-->>Zapier: Scraped Data
    
    Zapier->>Claude: Prompt A (Drift Analysis) (Zap 3)
    Claude-->>Zapier: Risk Score + Fixes JSON
    
    alt Risk Score >= 75 OR includeAdvertorial
        Zapier->>Claude: Prompt B (Advertorial) (Zap 3b)
        Claude-->>Zapier: Advertorial JSON
    end
    
    alt appList Provided OR includeAppAudit
        Zapier->>Claude: Prompt C (App Audit) (Zap 3c)
        Claude-->>Zapier: App Audit JSON
    end
    
    Zapier->>Claude: Prompt D (Mobile Audit) (Zap 3d)
    Claude-->>Zapier: Mobile Audit JSON
    
    Zapier->>Zapier: Merge All JSON Outputs (Zap 4)
    Zapier->>Documint: Generate PDF (Zap 5)
    Documint-->>Zapier: PDF URL
    
    Zapier->>Email: Send Report (Zap 6)
    Email-->>User: Audit Report Delivered
```

## Scraping Flow

```mermaid
flowchart TD
    A[Ad URL Input] --> B{Ad Platform}
    B -->|Meta/Facebook| C[Meta Graph API or Apify]
    B -->|Google Ads| D[Google Ads API or Puppeteer]
    B -->|Other/Direct| E[Generic HTML Scraper]
    
    C --> F[Extract Headline + Body]
    D --> F
    E --> F
    
    F --> G[Clean & Format Text]
    G --> H[Store in JSON]
    
    I[Lander URL Input] --> J[Fetch Public HTML]
    J --> K[Parse DOM Structure]
    K --> L[Extract Text Content]
    K --> M[Extract Mobile Nav Structure]
    
    L --> N[Store in JSON]
    M --> N
    
    H --> O[Merge Ad + Lander Data]
    N --> O
    O --> P[Pass to Claude]
```

## Error Handling Flow

```mermaid
flowchart TD
    A[API Call] --> B{Success?}
    B -->|Yes| C[Process Response]
    B -->|No| D{Retry Count < 3?}
    
    D -->|Yes| E[Wait 5s]
    E --> A
    
    D -->|No| F{Critical Step?}
    F -->|Yes| G[Send Error Email]
    F -->|No| H[Continue with Partial Data]
    
    G --> I[Log Error]
    H --> I
    C --> J[Continue Flow]
```

## PDF Generation Flow

```mermaid
flowchart TD
    A[All JSON Outputs] --> B[Format for PDF Template]
    B --> C[Map to Documint Fields]
    
    C --> D[Generate Executive Summary]
    C --> E[Format Risk Table]
    C --> F[Format Fix Snippets]
    C --> G[Format Advertorial]
    C --> H[Format App Audit]
    C --> I[Format Mobile Audit]
    
    D --> J[Combine Sections]
    E --> J
    F --> J
    G --> J
    H --> J
    I --> J
    
    J --> K[Apply BFCM Theme]
    K --> L[Documint API Call]
    L --> M[Return PDF URL]
    M --> N[Attach to Email]
```

## Input Validation Flow

```mermaid
flowchart TD
    A[Form Submit] --> B{adUrl Valid?}
    B -->|No| C[Error: Invalid Ad URL]
    B -->|Yes| D{landerUrl Valid?}
    
    D -->|No| E[Error: Invalid Lander URL]
    D -->|Yes| F{adSpend in Range?}
    
    F -->|No| G[Error: Spend must be $5k-$20k]
    F -->|Yes| H{category Selected?}
    
    H -->|No| I[Default to 'other']
    H -->|Yes| J[Validation Passed]
    
    C --> K[Return Error to User]
    E --> K
    G --> K
    I --> J
    J --> L[Continue Flow]
```

## Feature Module Architecture

```
┌───────────────────────────────────────────────────────────┐
│                     INPUT PROCESSOR                        │
│  - Validate form data                                      │
│  - Normalize URLs                                          │
│  - Set feature flags                                       │
└────────────────────┬──────────────────────────────────────┘
                     │
                     ▼
┌───────────────────────────────────────────────────────────┐
│                   SCRAPING LAYER                           │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐    │
│  │  Ad Scraper  │  │ Page Scraper │  │ DOM Analyzer │    │
│  └──────────────┘  └──────────────┘  └──────────────┘    │
└────────────────────┬──────────────────────────────────────┘
                     │
                     ▼
┌───────────────────────────────────────────────────────────┐
│                     AI ANALYSIS LAYER                      │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐    │
│  │   Semantic   │  │     ROAS     │  │  Risk Score  │    │
│  │    Drift     │  │  Forecaster  │  │  Calculator  │    │
│  └──────────────┘  └──────────────┘  └──────────────┘    │
└────────────────────┬──────────────────────────────────────┘
                     │
                     ▼
┌───────────────────────────────────────────────────────────┐
│                  FEATURE MODULES (Conditional)             │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐    │
│  │ Advertorial  │  │  App Bloat   │  │Mobile Menu   │    │
│  │   Builder    │  │    Buster    │  │    Medic     │    │
│  └──────────────┘  └──────────────┘  └──────────────┘    │
│  ┌──────────────┐  ┌──────────────┐                       │
│  │Trust Checkout│  │     Fix      │                       │
│  │   Shield     │  │   Snippet    │                       │
│  └──────────────┘  └──────────────┘                       │
└────────────────────┬──────────────────────────────────────┘
                     │
                     ▼
┌───────────────────────────────────────────────────────────┐
│                    OUTPUT GENERATOR                        │
│  - Merge all JSON outputs                                  │
│  - Format for PDF template                                 │
│  - Generate executive summary                              │
└────────────────────┬──────────────────────────────────────┘
                     │
                     ▼
┌───────────────────────────────────────────────────────────┐
│                   DELIVERY LAYER                           │
│  ┌──────────────┐  ┌──────────────┐                       │
│  │ PDF Generator│  │    Email     │                       │
│  │  (Documint)  │  │   Delivery   │                       │
│  └──────────────┘  └──────────────┘                       │
└───────────────────────────────────────────────────────────┘
```

## Timing Estimates

| Step | Estimated Duration | Notes |
|------|-------------------|-------|
| Form Submit → Zapier Trigger | < 1s | Instant |
| Scraping (Ad + Lander) | 5-10s | Depends on page complexity |
| Claude Prompt A (Drift) | 10-20s | Main analysis |
| Claude Prompt B (Advertorial) | 15-25s | If triggered |
| Claude Prompt C (App Audit) | 5-10s | If triggered |
| Claude Prompt D (Mobile) | 5-10s | Always runs |
| PDF Generation | 5-10s | Documint processing |
| Email Delivery | 2-5s | SendGrid/Zapier |
| **Total (All Features)** | **47-90s** | ~1-1.5 minutes |
| **Total (Basic Audit)** | **27-50s** | ~30-45 seconds |
