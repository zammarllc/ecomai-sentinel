# SyncStrike MVP: JSON Schemas

## Input Schema (Webform Submission)

This schema defines the data structure submitted from the Webflow form to Zapier.

```json
{
  "$schema": "http://json-schema.org/draft-07/schema#",
  "title": "SyncStrike Audit Input",
  "type": "object",
  "required": ["adUrl", "landerUrl", "adSpend", "category"],
  "properties": {
    "adUrl": {
      "type": "string",
      "format": "uri",
      "pattern": "^https?://",
      "description": "URL of the ad to analyze (Meta, Google, or direct link)",
      "examples": [
        "https://www.facebook.com/ads/library/?id=123456789",
        "https://ads.google.com/preview/abc123"
      ]
    },
    "landerUrl": {
      "type": "string",
      "format": "uri",
      "pattern": "^https?://",
      "description": "URL of the landing page",
      "examples": [
        "https://example-store.myshopify.com/products/widget"
      ]
    },
    "adSpend": {
      "type": "number",
      "minimum": 5000,
      "maximum": 20000,
      "description": "Monthly ad spend in USD",
      "examples": [10000, 15000]
    },
    "category": {
      "type": "string",
      "enum": [
        "apparel",
        "beauty",
        "supplements",
        "skincare",
        "fitness",
        "home_goods",
        "jewelry",
        "electronics",
        "other"
      ],
      "description": "Product category for industry benchmarking"
    },
    "appList": {
      "type": "string",
      "description": "Comma-separated list of Shopify app names (optional)",
      "examples": [
        "Loox, Gorgias, Recharge, Klaviyo, Judge.me",
        ""
      ]
    },
    "includeAdvertorial": {
      "type": "boolean",
      "default": false,
      "description": "Force advertorial generation regardless of risk score"
    },
    "includeAppAudit": {
      "type": "boolean",
      "default": false,
      "description": "Force app bloat audit"
    },
    "includeMobileCheck": {
      "type": "boolean",
      "default": true,
      "description": "Include mobile navigation audit"
    },
    "userEmail": {
      "type": "string",
      "format": "email",
      "description": "Email address for report delivery"
    },
    "storeName": {
      "type": "string",
      "description": "Optional store name for personalization"
    }
  }
}
```

### Example Input

```json
{
  "adUrl": "https://www.facebook.com/ads/library/?id=987654321",
  "landerUrl": "https://beautybrand.com/products/serum-ultra",
  "adSpend": 12000,
  "category": "beauty",
  "appList": "Loox, Recharge, Gorgias, Klaviyo, PageFly",
  "includeAdvertorial": true,
  "includeAppAudit": true,
  "includeMobileCheck": true,
  "userEmail": "owner@beautybrand.com",
  "storeName": "Beauty Brand Co"
}
```

---

## Output Schema (Claude Analysis Result)

This schema defines the comprehensive output structure returned by the Claude API analysis and merged by Zapier.

```json
{
  "$schema": "http://json-schema.org/draft-07/schema#",
  "title": "SyncStrike Audit Output",
  "type": "object",
  "required": ["score", "riskLevel", "risks", "roas", "fixes"],
  "properties": {
    "score": {
      "type": "integer",
      "minimum": 0,
      "maximum": 100,
      "description": "Overall mismatch score (0 = perfect match, 100 = complete disconnect)"
    },
    "riskLevel": {
      "type": "string",
      "enum": ["low", "medium", "high", "critical"],
      "description": "Risk classification based on score"
    },
    "risks": {
      "type": "array",
      "description": "Array of identified mismatches",
      "items": {
        "type": "object",
        "required": ["type", "adText", "landerText", "severity", "description"],
        "properties": {
          "type": {
            "type": "string",
            "enum": [
              "headline_mismatch",
              "cta_missing",
              "cta_mismatch",
              "trust_signal_missing",
              "pricing_mismatch",
              "shipping_promise_broken",
              "urgency_mismatch",
              "feature_mismatch",
              "guarantee_missing",
              "social_proof_missing"
            ],
            "description": "Category of mismatch"
          },
          "adText": {
            "type": "string",
            "description": "Relevant text from the ad"
          },
          "landerText": {
            "type": "string",
            "description": "Corresponding text from lander (or 'NOT FOUND')"
          },
          "severity": {
            "type": "integer",
            "minimum": 1,
            "maximum": 10,
            "description": "Impact severity (1 = minor, 10 = critical)"
          },
          "description": {
            "type": "string",
            "description": "Human-readable explanation of the issue"
          }
        }
      }
    },
    "roas": {
      "type": "object",
      "required": ["adSpend", "estimatedCvrLoss", "estimatedLeakage", "benchmark"],
      "properties": {
        "adSpend": {
          "type": "number",
          "description": "Monthly ad spend input"
        },
        "estimatedCvrLoss": {
          "type": "string",
          "pattern": "^\\d+(\\.\\d+)?%$",
          "description": "Estimated conversion rate loss percentage",
          "examples": ["25%", "12.5%"]
        },
        "estimatedLeakage": {
          "type": "string",
          "pattern": "^\\$[\\d,]+(\\.[\\d]{2})?/mo$",
          "description": "Estimated monthly revenue leakage",
          "examples": ["$2,100.00/mo", "$750.50/mo"]
        },
        "benchmark": {
          "type": "string",
          "description": "Industry benchmark reference used for calculation",
          "examples": [
            "DTC Beauty: 40% mismatch = 25% CVR drop",
            "Apparel: 50% mismatch = 30% CVR drop"
          ]
        }
      }
    },
    "fixes": {
      "type": "array",
      "description": "Actionable fix snippets prioritized by ROI",
      "items": {
        "type": "object",
        "required": ["riskType", "liquid", "html", "description"],
        "properties": {
          "riskType": {
            "type": "string",
            "description": "Risk type this fix addresses"
          },
          "liquid": {
            "type": "string",
            "description": "Shopify Liquid code snippet"
          },
          "html": {
            "type": "string",
            "description": "Plain HTML alternative"
          },
          "description": {
            "type": "string",
            "description": "Implementation instructions"
          },
          "estimatedImpact": {
            "type": "string",
            "description": "Expected CVR lift or revenue impact",
            "examples": ["+5-8% CVR", "+$500/mo revenue"]
          },
          "priority": {
            "type": "string",
            "enum": ["critical", "high", "medium", "low"],
            "description": "Implementation priority"
          }
        }
      }
    },
    "advertorial": {
      "type": "object",
      "description": "Auto-generated advertorial (if score >= 75 or explicitly requested)",
      "properties": {
        "generated": {
          "type": "boolean",
          "description": "Whether advertorial was generated"
        },
        "title": {
          "type": "string",
          "description": "Advertorial headline"
        },
        "bodyPreview": {
          "type": "string",
          "maxLength": 500,
          "description": "First 500 characters of body copy"
        },
        "liquidTemplate": {
          "type": "string",
          "description": "Full Shopify Liquid section code"
        },
        "ctaText": {
          "type": "string",
          "description": "Recommended CTA button text"
        },
        "ctaColor": {
          "type": "string",
          "description": "Recommended button color (hex)",
          "pattern": "^#[0-9A-Fa-f]{6}$",
          "examples": ["#FF5733", "#E74C3C"]
        },
        "psychologyHooks": {
          "type": "array",
          "items": {
            "type": "string",
            "enum": ["FOMO", "scarcity", "authority", "social_proof", "novelty", "urgency"]
          },
          "description": "Psychology triggers used in copy"
        }
      }
    },
    "appAudit": {
      "type": "object",
      "description": "Shopify app bloat analysis (if apps provided)",
      "properties": {
        "totalApps": {
          "type": "integer",
          "minimum": 0,
          "description": "Total number of apps detected"
        },
        "riskLevel": {
          "type": "string",
          "enum": ["low", "medium", "high"],
          "description": "Risk level based on app count (>47 = high)"
        },
        "estimatedSpeedImpact": {
          "type": "string",
          "pattern": "^\\d+(\\.\\d+)?%$",
          "description": "Estimated page speed degradation",
          "examples": ["30%", "15.5%"]
        },
        "slowApps": {
          "type": "array",
          "items": {
            "type": "string"
          },
          "description": "List of apps known to cause performance issues"
        },
        "redundantApps": {
          "type": "array",
          "items": {
            "type": "object",
            "properties": {
              "category": {
                "type": "string",
                "description": "Functionality category (e.g., 'reviews', 'email_marketing')"
              },
              "apps": {
                "type": "array",
                "items": {
                  "type": "string"
                },
                "description": "Apps in this category"
              }
            }
          },
          "description": "Groups of apps with overlapping functionality"
        },
        "recommendations": {
          "type": "array",
          "items": {
            "type": "string"
          },
          "description": "Specific removal or consolidation recommendations"
        }
      }
    },
    "mobile": {
      "type": "object",
      "description": "Mobile navigation audit findings",
      "properties": {
        "navAudit": {
          "type": "string",
          "description": "Findings from mobile nav analysis"
        },
        "issues": {
          "type": "array",
          "items": {
            "type": "object",
            "properties": {
              "type": {
                "type": "string",
                "enum": [
                  "no_sticky_header",
                  "hamburger_missing",
                  "cta_not_visible",
                  "nav_too_deep",
                  "touch_targets_small"
                ]
              },
              "description": {
                "type": "string"
              },
              "severity": {
                "type": "string",
                "enum": ["low", "medium", "high"]
              }
            }
          }
        },
        "liquidFix": {
          "type": "string",
          "description": "Responsive navigation Liquid code"
        },
        "cssRecommendations": {
          "type": "string",
          "description": "CSS improvements for mobile UX"
        }
      }
    },
    "trustShield": {
      "type": "object",
      "description": "Trust and checkout optimization recommendations",
      "properties": {
        "recommendations": {
          "type": "array",
          "items": {
            "type": "object",
            "properties": {
              "type": {
                "type": "string",
                "enum": [
                  "trust_badges",
                  "money_back_guarantee",
                  "secure_checkout_icons",
                  "customer_reviews",
                  "press_mentions",
                  "payment_icons"
                ]
              },
              "description": {
                "type": "string"
              },
              "placement": {
                "type": "string",
                "description": "Recommended page location"
              }
            }
          }
        },
        "integrationSteps": {
          "type": "array",
          "items": {
            "type": "string"
          },
          "description": "Step-by-step implementation guide"
        },
        "liquidSnippets": {
          "type": "array",
          "items": {
            "type": "object",
            "properties": {
              "name": {
                "type": "string"
              },
              "code": {
                "type": "string"
              }
            }
          }
        }
      }
    },
    "metadata": {
      "type": "object",
      "description": "Audit metadata",
      "properties": {
        "timestamp": {
          "type": "string",
          "format": "date-time",
          "description": "When the audit was completed"
        },
        "processingTimeSeconds": {
          "type": "number",
          "description": "Total processing time"
        },
        "category": {
          "type": "string",
          "description": "Product category from input"
        },
        "storeName": {
          "type": "string",
          "description": "Store name if provided"
        }
      }
    }
  }
}
```

### Example Output

```json
{
  "score": 78,
  "riskLevel": "high",
  "risks": [
    {
      "type": "headline_mismatch",
      "adText": "Get 50% Off Your First Order!",
      "landerText": "Premium Beauty Serum - Shop Now",
      "severity": 9,
      "description": "Ad promises 50% discount but landing page shows no discount messaging in headline"
    },
    {
      "type": "shipping_promise_broken",
      "adText": "Free 2-Day Shipping",
      "landerText": "NOT FOUND",
      "severity": 8,
      "description": "Ad promises free 2-day shipping but landing page doesn't mention shipping policy"
    },
    {
      "type": "trust_signal_missing",
      "adText": "30-Day Money Back Guarantee",
      "landerText": "NOT FOUND",
      "severity": 7,
      "description": "Ad highlights guarantee but landing page lacks visible trust signals"
    }
  ],
  "roas": {
    "adSpend": 12000,
    "estimatedCvrLoss": "22%",
    "estimatedLeakage": "$2,640.00/mo",
    "benchmark": "DTC Beauty: 40% mismatch = 25% CVR drop (extrapolated to 78% score = 22% CVR loss)"
  },
  "fixes": [
    {
      "riskType": "headline_mismatch",
      "liquid": "{% if customer.tags contains 'first_order' %}\n  <div class=\"discount-banner\">\n    <h2>🎉 50% Off Your First Order!</h2>\n    <p>Use code: FIRST50 at checkout</p>\n  </div>\n{% endif %}",
      "html": "<div class=\"discount-banner\">\n  <h2>🎉 50% Off Your First Order!</h2>\n  <p>Use code: FIRST50 at checkout</p>\n</div>",
      "description": "Add prominent discount banner above fold matching ad promise. Insert in product-template.liquid before {{ product.title }}",
      "estimatedImpact": "+12-15% CVR",
      "priority": "critical"
    },
    {
      "riskType": "shipping_promise_broken",
      "liquid": "<div class=\"shipping-guarantee\">\n  <svg>...</svg>\n  <span>Free 2-Day Shipping on Orders Over $50</span>\n</div>",
      "html": "<div class=\"shipping-guarantee\">\n  <span>✓ Free 2-Day Shipping on Orders Over $50</span>\n</div>",
      "description": "Add shipping promise below Add to Cart button. Style with green checkmark and bold text.",
      "estimatedImpact": "+8-10% CVR",
      "priority": "high"
    }
  ],
  "advertorial": {
    "generated": true,
    "title": "Why 50,000+ Customers Choose Beauty Brand's Serum",
    "bodyPreview": "When Sarah discovered Beauty Brand's Ultra Serum, she was skeptical. Like you, she'd tried countless products that promised results but delivered disappointment. But within 14 days, something remarkable happened...\n\n\"I couldn't believe my eyes,\" Sarah says. \"The fine lines around my eyes were visibly reduced, and my skin felt firmer than it had in years.\"\n\nSarah's story isn't unique. Over 50,000 customers have experienced similar transformations, thanks to our clinically-proven formula...",
    "liquidTemplate": "{% section 'advertorial-hero' %}\n<section class=\"advertorial-content\">\n  <div class=\"container\">\n    <h1>{{ section.settings.title }}</h1>\n    <div class=\"story-content\">\n      {{ section.settings.body | metafield_tag }}\n    </div>\n    <div class=\"cta-section\">\n      <a href=\"#product\" class=\"btn-primary\">{{ section.settings.cta_text }}</a>\n    </div>\n  </div>\n</section>",
    "ctaText": "Claim Your 50% Off + Free Shipping",
    "ctaColor": "#E74C3C",
    "psychologyHooks": ["social_proof", "FOMO", "authority", "novelty"]
  },
  "appAudit": {
    "totalApps": 5,
    "riskLevel": "low",
    "estimatedSpeedImpact": "8%",
    "slowApps": ["PageFly"],
    "redundantApps": [],
    "recommendations": [
      "Consider replacing PageFly with native Shopify sections for faster load times",
      "Current app count (5) is healthy - no immediate concerns"
    ]
  },
  "mobile": {
    "navAudit": "Mobile navigation is functional but could be optimized. Hamburger menu present but CTA button not sticky on scroll.",
    "issues": [
      {
        "type": "cta_not_visible",
        "description": "Primary CTA disappears when user scrolls down product page",
        "severity": "high"
      },
      {
        "type": "nav_too_deep",
        "description": "Mega menu requires 3 taps to reach product categories",
        "severity": "medium"
      }
    ],
    "liquidFix": "<div class=\"mobile-sticky-cta\" style=\"position: fixed; bottom: 0; width: 100%; z-index: 1000;\">\n  <button class=\"btn-primary btn-block\" onclick=\"document.querySelector('.add-to-cart').click()\">\n    Add to Cart - {{ product.price | money }}\n  </button>\n</div>",
    "cssRecommendations": "@media (max-width: 768px) {\n  .mobile-sticky-cta { display: block; }\n  .hamburger-icon { min-width: 44px; min-height: 44px; }\n}"
  },
  "trustShield": {
    "recommendations": [
      {
        "type": "money_back_guarantee",
        "description": "Add 30-day money-back guarantee badge above Add to Cart",
        "placement": "Product page, above fold"
      },
      {
        "type": "secure_checkout_icons",
        "description": "Display SSL and payment security icons near checkout button",
        "placement": "Cart page and product page"
      },
      {
        "type": "customer_reviews",
        "description": "Integrate existing Loox reviews into product page hero section",
        "placement": "Product page, below images"
      }
    ],
    "integrationSteps": [
      "1. Add guarantee badge SVG to theme assets",
      "2. Insert Liquid snippet in product-template.liquid line 47",
      "3. Style with CSS: .guarantee-badge { margin: 20px 0; }",
      "4. Add payment icons below Add to Cart button"
    ],
    "liquidSnippets": [
      {
        "name": "guarantee-badge",
        "code": "<div class=\"guarantee-badge\">\n  <svg>...</svg>\n  <span>30-Day Money-Back Guarantee</span>\n</div>"
      }
    ]
  },
  "metadata": {
    "timestamp": "2024-11-19T18:45:32Z",
    "processingTimeSeconds": 67,
    "category": "beauty",
    "storeName": "Beauty Brand Co"
  }
}
```

---

## Scraped Data Intermediate Schema

This schema represents the intermediate data structure after scraping but before Claude analysis.

```json
{
  "ad": {
    "platform": "meta|google|direct",
    "headline": "string",
    "body": "string",
    "cta": "string",
    "imageUrl": "string (optional)",
    "extractedAt": "timestamp"
  },
  "lander": {
    "url": "string",
    "title": "string",
    "heroHeadline": "string",
    "bodyText": "string",
    "ctaButtons": ["array of button texts"],
    "navStructure": {
      "hasHamburger": "boolean",
      "isSticky": "boolean",
      "menuDepth": "integer"
    },
    "trustElements": ["array of found trust signals"],
    "extractedAt": "timestamp"
  }
}
```

---

## Validation Rules

### Input Validation

- `adUrl` and `landerUrl` must be valid HTTP/HTTPS URLs
- `adSpend` must be between 5000 and 20000
- `category` must be one of the defined enum values
- `appList` if provided, must be comma-separated text
- `userEmail` must be valid email format

### Output Validation

- `score` must be 0-100
- `riskLevel` must match score ranges:
  - 0-35: low
  - 36-74: medium
  - 75-89: high
  - 90-100: critical
- All monetary values must use format `$X,XXX.XX/mo`
- All percentage values must use format `XX%` or `XX.X%`
- `timestamp` must be ISO 8601 format
