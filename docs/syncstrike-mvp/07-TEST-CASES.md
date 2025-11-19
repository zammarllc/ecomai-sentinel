# SyncStrike MVP: Test Cases

## Overview

This document provides 3 comprehensive test scenarios covering low, medium, and high mismatch cases to validate the SyncStrike audit loop. Each test case includes input data, expected outputs, and validation criteria.

---

## Test Case 1: Low Mismatch Score (~20)

### Scenario Description
Ad and landing page are well-aligned with only minor wording differences. The store already follows best practices for ad-lander consistency.

### Input Data

```json
{
  "adUrl": "https://example.com/test-ad-1",
  "landerUrl": "https://example.com/test-lander-1",
  "adSpend": 10000,
  "category": "beauty",
  "appList": "Loox, Klaviyo, Gorgias",
  "includeAdvertorial": false,
  "includeAppAudit": true,
  "includeMobileCheck": true,
  "userEmail": "test@example.com",
  "storeName": "Perfect Alignment Beauty Co"
}
```

### Mock Scraped Ad Text

```
Headline: Get 40% Off Premium Vitamin C Serum Today

Body:
Transform your skin in just 14 days with our dermatologist-approved Vitamin C serum. 
Clinical studies show visible reduction in fine lines and dark spots.

✓ Free 2-day shipping on all orders
✓ 30-day money-back guarantee
✓ Made in USA with organic ingredients

Limited time offer: 40% off your first order with code GLOW40

CTA: Shop Now & Save 40%
```

### Mock Scraped Lander Content

```html
<h1>Premium Vitamin C Serum - 40% Off First Order</h1>

<div class="hero-banner">
  <p>Transform your skin in 14 days. Use code GLOW40 at checkout.</p>
</div>

<div class="benefits">
  <ul>
    <li>Clinically proven to reduce fine lines</li>
    <li>Dermatologist-approved formula</li>
    <li>Made in USA with organic ingredients</li>
  </ul>
</div>

<div class="trust-signals">
  <span>✓ Free 2-Day Shipping</span>
  <span>✓ 30-Day Money-Back Guarantee</span>
  <span>✓ 50,000+ Happy Customers</span>
</div>

<button class="cta-button">Shop Now & Save 40%</button>
```

### Expected Output

```json
{
  "score": 18,
  "riskLevel": "low",
  "risks": [
    {
      "type": "headline_mismatch",
      "adText": "Get 40% Off Premium Vitamin C Serum Today",
      "landerText": "Premium Vitamin C Serum - 40% Off First Order",
      "severity": 2,
      "description": "Minor wording difference: Ad says 'Get' vs lander says 'Premium' first. Both mention 40% off prominently."
    },
    {
      "type": "urgency_mismatch",
      "adText": "Limited time offer",
      "landerText": "NOT FOUND",
      "severity": 3,
      "description": "Ad mentions 'limited time' but lander doesn't emphasize urgency. Low impact since discount is still shown."
    }
  ],
  "roas": {
    "adSpend": 10000,
    "estimatedCvrLoss": "5%",
    "estimatedLeakage": "$500.00/mo",
    "benchmark": "DTC Beauty: 40% mismatch = 25% CVR drop (extrapolated to 18% score = 5% CVR loss)"
  },
  "fixes": [
    {
      "riskType": "urgency_mismatch",
      "liquid": "<div class=\"urgency-banner\" style=\"background: #FFF3CD; padding: 10px; text-align: center;\">\n  <p>⏰ <strong>Limited Time:</strong> 40% off ends {{ 'now' | date: '%s' | plus: 172800 | date: '%B %d' }}!</p>\n</div>",
      "html": "<div class=\"urgency-banner\" style=\"background: #FFF3CD; padding: 10px; text-align: center;\">\n  <p>⏰ <strong>Limited Time:</strong> 40% off ends in 48 hours!</p>\n</div>",
      "description": "Add countdown or deadline above fold to match ad's urgency messaging. Insert before hero section.",
      "estimatedImpact": "+2-3% CVR",
      "priority": "medium"
    },
    {
      "riskType": "headline_mismatch",
      "liquid": "<h1>{{ product.title }} - Get 40% Off Today</h1>",
      "html": "<h1>Get 40% Off Premium Vitamin C Serum Today</h1>",
      "description": "Match ad headline structure exactly for consistency. Replace existing h1.",
      "estimatedImpact": "+1-2% CVR",
      "priority": "low"
    }
  ],
  "advertorial": {
    "generated": false
  },
  "appAudit": {
    "totalApps": 3,
    "riskLevel": "low",
    "estimatedSpeedImpact": "5%",
    "slowApps": [],
    "redundantApps": [],
    "recommendations": [
      "Excellent app count (3) - well within optimal range (8-12)",
      "No known slow apps detected",
      "Consider adding a reviews app for social proof if not already embedded"
    ]
  },
  "mobile": {
    "navAudit": "Mobile navigation appears functional with no critical issues detected.",
    "issues": [
      {
        "type": "touch_targets_small",
        "description": "Some navigation links may be below the 44x44px touch target minimum",
        "severity": "low"
      }
    ],
    "liquidFix": "<style>\n  @media (max-width: 768px) {\n    nav a, nav button {\n      min-height: 44px;\n      min-width: 44px;\n      padding: 12px 16px;\n    }\n  }\n</style>",
    "cssRecommendations": "Ensure all mobile tap targets meet 44x44px minimum for better UX"
  },
  "trustShield": {
    "recommendations": [
      {
        "type": "trust_badges",
        "description": "Add SSL and payment security badges near checkout button",
        "placement": "Product page, below Add to Cart"
      }
    ],
    "integrationSteps": [
      "1. Trust signals already present - add SSL badge for extra assurance",
      "2. Consider adding press mentions if available"
    ]
  },
  "metadata": {
    "timestamp": "2024-11-19T18:00:00Z",
    "processingTimeSeconds": 35,
    "category": "beauty",
    "storeName": "Perfect Alignment Beauty Co"
  }
}
```

### Validation Criteria

✅ **Score Range:** 15-25 (low risk)  
✅ **Risk Level:** "low"  
✅ **CVR Loss:** < 10%  
✅ **Revenue Leak:** < $1,000/mo  
✅ **Advertorial:** NOT generated (score < 75)  
✅ **Fixes:** 1-3 minor optimizations  
✅ **App Audit:** Low risk (3 apps)  
✅ **Processing Time:** < 45 seconds  

---

## Test Case 2: Medium Mismatch Score (~55)

### Scenario Description
Ad makes several promises that aren't immediately visible on the landing page. Moderate disconnect requiring multiple fixes.

### Input Data

```json
{
  "adUrl": "https://example.com/test-ad-2",
  "landerUrl": "https://example.com/test-lander-2",
  "adSpend": 15000,
  "category": "apparel",
  "appList": "",
  "includeAdvertorial": false,
  "includeAppAudit": false,
  "includeMobileCheck": true,
  "userEmail": "test2@example.com",
  "storeName": "Trendy Threads Co"
}
```

### Mock Scraped Ad Text

```
Headline: Buy 2 Get 1 Free + Free Shipping Over $50

Body:
Upgrade your wardrobe with our premium cotton tees. Soft, breathable, and sustainably made.

✓ Buy 2 Get 1 Free (Limited Time)
✓ Free Shipping on Orders Over $50
✓ 100% Organic Cotton
✓ Lifetime Guarantee

Use code: B2G1FREE at checkout

CTA: Shop The Sale
```

### Mock Scraped Lander Content

```html
<h1>Premium Cotton Tees</h1>

<p>Discover the softest t-shirts you'll ever own. Made from 100% organic cotton.</p>

<div class="features">
  <ul>
    <li>Sustainably sourced materials</li>
    <li>Available in 12 colors</li>
    <li>Pre-shrunk for perfect fit</li>
  </ul>
</div>

<button class="add-to-cart">Add to Cart - $29.99</button>

<div class="shipping-info" style="font-size: 12px; color: #999; margin-top: 20px;">
  <p>Shipping calculated at checkout</p>
</div>
```

### Expected Output

```json
{
  "score": 56,
  "riskLevel": "medium",
  "risks": [
    {
      "type": "headline_mismatch",
      "adText": "Buy 2 Get 1 Free + Free Shipping Over $50",
      "landerText": "Premium Cotton Tees",
      "severity": 8,
      "description": "Critical disconnect: Ad headline promises B2G1 deal + free shipping, but lander headline is generic product name with no mention of offer."
    },
    {
      "type": "pricing_mismatch",
      "adText": "Buy 2 Get 1 Free",
      "landerText": "NOT FOUND",
      "severity": 9,
      "description": "Ad's primary offer (B2G1 Free) is completely absent from landing page. High-impact conversion killer."
    },
    {
      "type": "shipping_promise_broken",
      "adText": "Free Shipping on Orders Over $50",
      "landerText": "Shipping calculated at checkout",
      "severity": 7,
      "description": "Ad promises free shipping over $50, but lander shows vague 'calculated at checkout' with no mention of free shipping threshold."
    },
    {
      "type": "guarantee_missing",
      "adText": "Lifetime Guarantee",
      "landerText": "NOT FOUND",
      "severity": 6,
      "description": "Ad highlights lifetime guarantee but lander has no guarantee or warranty messaging visible."
    },
    {
      "type": "cta_mismatch",
      "adText": "Use code: B2G1FREE at checkout",
      "landerText": "NOT FOUND",
      "severity": 7,
      "description": "Ad mentions promo code but lander doesn't display code or code input field prominently."
    }
  ],
  "roas": {
    "adSpend": 15000,
    "estimatedCvrLoss": "16%",
    "estimatedLeakage": "$2,400.00/mo",
    "benchmark": "DTC Apparel: 40% mismatch = 25% CVR drop (extrapolated to 56% score = 16% CVR loss)"
  },
  "fixes": [
    {
      "riskType": "pricing_mismatch",
      "liquid": "{% if cart.item_count >= 2 %}\n  <div class=\"promo-banner\" style=\"background: #27AE60; color: white; padding: 15px; text-align: center;\">\n    <h2>🎉 Buy 2 Get 1 Free - Auto Applied!</h2>\n    <p>Add one more item to your cart to activate this offer</p>\n  </div>\n{% endif %}",
      "html": "<div class=\"promo-banner\" style=\"background: #27AE60; color: white; padding: 15px; text-align: center;\">\n  <h2>🎉 Buy 2 Get 1 Free!</h2>\n  <p>Use code: <strong>B2G1FREE</strong> at checkout</p>\n</div>",
      "description": "Add prominent B2G1 banner above fold. Insert at top of product page. Consider automatic discount app integration.",
      "estimatedImpact": "+10-12% CVR",
      "priority": "critical"
    },
    {
      "riskType": "shipping_promise_broken",
      "liquid": "{% if cart.total_price >= 5000 %}\n  <div class=\"free-shipping-badge\" style=\"color: #27AE60; font-weight: bold;\">\n    ✓ Free Shipping Applied!\n  </div>\n{% else %}\n  <div class=\"free-shipping-progress\">\n    <p>Add ${{ 5000 | minus: cart.total_price | money }} more for FREE shipping!</p>\n  </div>\n{% endif %}",
      "html": "<div class=\"shipping-guarantee\" style=\"padding: 10px; background: #E8F5E9; border-left: 4px solid #27AE60;\">\n  <strong>✓ Free Shipping on Orders Over $50</strong>\n</div>",
      "description": "Add free shipping threshold messaging near Add to Cart. Show progress bar if possible.",
      "estimatedImpact": "+5-7% CVR",
      "priority": "high"
    },
    {
      "riskType": "guarantee_missing",
      "liquid": "<div class=\"guarantee-section\" style=\"margin: 20px 0; padding: 15px; border: 2px solid #3498DB; border-radius: 8px;\">\n  <h3>🛡️ Lifetime Guarantee</h3>\n  <p>If your {{ product.title }} ever wears out, we'll replace it free. No questions asked.</p>\n</div>",
      "html": "<div class=\"guarantee-section\" style=\"margin: 20px 0; padding: 15px; border: 2px solid #3498DB;\">\n  <h3>🛡️ Lifetime Guarantee</h3>\n  <p>If your tee ever wears out, we'll replace it free.</p>\n</div>",
      "description": "Add guarantee section below product description or near Add to Cart button.",
      "estimatedImpact": "+3-5% CVR",
      "priority": "high"
    },
    {
      "riskType": "headline_mismatch",
      "liquid": "<h1>{{ product.title }} - Buy 2 Get 1 Free + Free Shipping Over $50</h1>",
      "html": "<h1>Premium Cotton Tees - Buy 2 Get 1 Free + Free Shipping Over $50</h1>",
      "description": "Update h1 to match ad headline structure. Make offer part of main headline.",
      "estimatedImpact": "+4-6% CVR",
      "priority": "critical"
    }
  ],
  "advertorial": {
    "generated": false
  },
  "appAudit": null,
  "mobile": {
    "navAudit": "Mobile navigation has issues with CTA visibility and sticky header.",
    "issues": [
      {
        "type": "cta_not_visible",
        "description": "Add to Cart button scrolls out of view on mobile",
        "severity": "high"
      },
      {
        "type": "no_sticky_header",
        "description": "Navigation header is not sticky, making it hard to navigate back",
        "severity": "medium"
      }
    ],
    "liquidFix": "<!-- Sticky CTA for Mobile -->\n<style>\n  @media (max-width: 768px) {\n    .mobile-sticky-cta {\n      position: fixed;\n      bottom: 0;\n      left: 0;\n      width: 100%;\n      z-index: 1000;\n      background: white;\n      padding: 15px;\n      box-shadow: 0 -2px 10px rgba(0,0,0,0.1);\n    }\n    \n    .mobile-sticky-cta button {\n      width: 100%;\n      padding: 16px;\n      font-size: 18px;\n      background: #27AE60;\n      color: white;\n      border: none;\n      border-radius: 8px;\n    }\n  }\n</style>\n\n<div class=\"mobile-sticky-cta\">\n  <button onclick=\"document.querySelector('.add-to-cart').click()\">\n    Add to Cart - {{ product.price | money }}\n  </button>\n</div>",
    "cssRecommendations": "Add sticky header:\n.site-header {\n  position: fixed;\n  top: 0;\n  width: 100%;\n  z-index: 999;\n}"
  },
  "trustShield": {
    "recommendations": [
      {
        "type": "trust_badges",
        "description": "Add trust badges near Add to Cart (secure checkout, payment icons)",
        "placement": "Product page, below CTA button"
      },
      {
        "type": "customer_reviews",
        "description": "No reviews visible on page - add Loox or Judge.me integration",
        "placement": "Product page, below images"
      }
    ],
    "integrationSteps": [
      "1. Add guarantee badge matching ad promise",
      "2. Install reviews app if not already present",
      "3. Add payment security icons below Add to Cart"
    ]
  },
  "metadata": {
    "timestamp": "2024-11-19T18:05:00Z",
    "processingTimeSeconds": 52,
    "category": "apparel",
    "storeName": "Trendy Threads Co"
  }
}
```

### Validation Criteria

✅ **Score Range:** 45-65 (medium risk)  
✅ **Risk Level:** "medium"  
✅ **CVR Loss:** 12-20%  
✅ **Revenue Leak:** $1,500-$3,000/mo  
✅ **Advertorial:** NOT generated (score < 75)  
✅ **Fixes:** 4-6 actionable fixes  
✅ **Mobile Issues:** 2-3 identified problems  
✅ **Processing Time:** 45-60 seconds  

---

## Test Case 3: High Mismatch Score (~85)

### Scenario Description
Severe disconnect between ad promises and landing page. Ad is highly specific with urgency and offers, but lander is generic evergreen page with no matching elements.

### Input Data

```json
{
  "adUrl": "https://example.com/test-ad-3",
  "landerUrl": "https://example.com/test-lander-3",
  "adSpend": 18000,
  "category": "supplements",
  "appList": "PageFly, Loox, Judge.me, Yotpo, Klaviyo, Omnisend, Recharge, Bold Subscriptions, Gorgias, Tidio, Privy, Justuno",
  "includeAdvertorial": true,
  "includeAppAudit": true,
  "includeMobileCheck": true,
  "userEmail": "test3@example.com",
  "storeName": "Ultimate Health Supplements"
}
```

### Mock Scraped Ad Text

```
Headline: 🚨 72-Hour Flash Sale: 60% Off + Free Bottle + Free Shipping

Body:
Lose 15 lbs in 30 days with our clinically-proven metabolism booster. 
Featured on Dr. Oz and Good Morning America.

✓ 60% OFF (Today Only)
✓ FREE Extra Bottle (2-for-1)
✓ FREE Priority Shipping
✓ 90-Day Money-Back Guarantee
✓ Clinically tested with 10,000+ success stories

⏰ HURRY: Only 47 bottles left at this price!

Use code: FLASH60 before midnight tonight!

CTA: Claim Your Discount Now →
```

### Mock Scraped Lander Content

```html
<h1>Premium Metabolism Support Supplement</h1>

<img src="product.jpg" alt="Product" />

<p>Support your weight management goals with our advanced formula.</p>

<div class="description">
  <h2>About This Product</h2>
  <p>Our supplement contains natural ingredients to support healthy metabolism and energy levels.</p>
  
  <h3>Ingredients:</h3>
  <ul>
    <li>Green Tea Extract</li>
    <li>Garcinia Cambogia</li>
    <li>Caffeine</li>
  </ul>
</div>

<div class="price">$59.99</div>

<button>Add to Cart</button>

<p style="font-size: 11px; color: #999;">
  *Results may vary. Not intended to diagnose, treat, cure, or prevent any disease.
</p>
```

### Expected Output

```json
{
  "score": 87,
  "riskLevel": "critical",
  "risks": [
    {
      "type": "headline_mismatch",
      "adText": "🚨 72-Hour Flash Sale: 60% Off + Free Bottle + Free Shipping",
      "landerText": "Premium Metabolism Support Supplement",
      "severity": 10,
      "description": "CRITICAL: Ad headline is urgent with specific offers (60% off, free bottle, free shipping). Lander headline is generic product name with zero mention of any offer. Complete disconnect."
    },
    {
      "type": "pricing_mismatch",
      "adText": "60% OFF (Today Only)",
      "landerText": "$59.99 (no discount shown)",
      "severity": 10,
      "description": "CRITICAL: Ad promises 60% discount but lander shows full price ($59.99) with no discount, strikethrough, or promo code field visible."
    },
    {
      "type": "urgency_mismatch",
      "adText": "⏰ HURRY: Only 47 bottles left at this price! ...before midnight tonight!",
      "landerText": "NOT FOUND",
      "severity": 9,
      "description": "Ad creates extreme urgency (72-hour sale, midnight deadline, 47 left) but lander appears as evergreen page with no urgency signals."
    },
    {
      "type": "shipping_promise_broken",
      "adText": "FREE Priority Shipping",
      "landerText": "NOT FOUND",
      "severity": 8,
      "description": "Ad promises free priority shipping but lander has no shipping information visible."
    },
    {
      "type": "guarantee_missing",
      "adText": "90-Day Money-Back Guarantee",
      "landerText": "NOT FOUND",
      "severity": 7,
      "description": "Ad highlights 90-day guarantee but lander only shows tiny legal disclaimer at bottom."
    },
    {
      "type": "social_proof_missing",
      "adText": "10,000+ success stories",
      "landerText": "NOT FOUND",
      "severity": 8,
      "description": "Ad claims 10,000+ success stories but lander shows zero reviews, testimonials, or social proof."
    },
    {
      "type": "feature_mismatch",
      "adText": "Featured on Dr. Oz and Good Morning America",
      "landerText": "NOT FOUND",
      "severity": 7,
      "description": "Ad leverages authority (Dr. Oz, GMA) but lander has no press mentions or authority signals."
    },
    {
      "type": "cta_mismatch",
      "adText": "Claim Your Discount Now",
      "landerText": "Add to Cart",
      "severity": 6,
      "description": "Ad CTA is benefit-driven ('Claim Discount') while lander uses generic 'Add to Cart' with no mention of discount."
    }
  ],
  "roas": {
    "adSpend": 18000,
    "estimatedCvrLoss": "28%",
    "estimatedLeakage": "$5,040.00/mo",
    "benchmark": "DTC Supplements: 40% mismatch = 25% CVR drop × 1.3 trust multiplier (extrapolated to 87% score = 28% CVR loss)"
  },
  "fixes": [
    {
      "riskType": "headline_mismatch",
      "liquid": "<div class=\"flash-sale-banner\" style=\"background: linear-gradient(135deg, #E74C3C 0%, #C0392B 100%); color: white; padding: 20px; text-align: center;\">\n  <h1 style=\"font-size: 28px; margin: 0;\">🚨 72-Hour Flash Sale: 60% Off + FREE Bottle + FREE Shipping</h1>\n  <p style=\"font-size: 18px; margin: 10px 0 0;\">Use code <strong>FLASH60</strong> at checkout</p>\n</div>",
      "html": "<div class=\"flash-sale-banner\" style=\"background: #E74C3C; color: white; padding: 20px; text-align: center;\">\n  <h1>🚨 72-Hour Flash Sale: 60% Off + FREE Bottle + FREE Shipping</h1>\n  <p>Use code <strong>FLASH60</strong> at checkout</p>\n</div>",
      "description": "CRITICAL FIX: Add prominent flash sale banner at top of page matching ad headline exactly. Replace generic h1.",
      "estimatedImpact": "+15-20% CVR",
      "priority": "critical"
    },
    {
      "riskType": "pricing_mismatch",
      "liquid": "<div class=\"pricing-section\">\n  <p class=\"original-price\" style=\"text-decoration: line-through; color: #999; font-size: 20px;\">$149.99</p>\n  <p class=\"sale-price\" style=\"font-size: 36px; color: #E74C3C; font-weight: bold;\">\n    $59.99 <span style=\"font-size: 18px;\">(60% OFF)</span>\n  </p>\n  <p class=\"bonus\" style=\"color: #27AE60; font-weight: 600;\">+ FREE Extra Bottle (2-for-1)</p>\n</div>",
      "html": "<div class=\"pricing-section\">\n  <p style=\"text-decoration: line-through; color: #999;\">$149.99</p>\n  <p style=\"font-size: 36px; color: #E74C3C; font-weight: bold;\">$59.99 (60% OFF)</p>\n  <p style=\"color: #27AE60; font-weight: 600;\">+ FREE Extra Bottle</p>\n</div>",
      "description": "Show strikethrough original price, highlight discount percentage, and emphasize free bottle offer. Insert above Add to Cart.",
      "estimatedImpact": "+12-15% CVR",
      "priority": "critical"
    },
    {
      "riskType": "urgency_mismatch",
      "liquid": "{% assign now = 'now' | date: '%s' | plus: 0 %}\n{% assign deadline = now | plus: 86400 %}\n<div class=\"countdown-timer\" style=\"background: #FFF3CD; padding: 15px; text-align: center; border: 2px solid #FF9800;\">\n  <p style=\"font-size: 18px; font-weight: bold; margin: 0;\">⏰ FLASH SALE ENDS IN:</p>\n  <div id=\"countdown\" style=\"font-size: 32px; color: #E74C3C; font-weight: bold; margin-top: 10px;\">\n    <span id=\"hours\">23</span>h <span id=\"minutes\">59</span>m <span id=\"seconds\">59</span>s\n  </div>\n  <p style=\"margin: 10px 0 0; color: #D32F2F;\">⚠️ Only <strong>47 bottles</strong> left at this price!</p>\n</div>",
      "html": "<div class=\"countdown-timer\" style=\"background: #FFF3CD; padding: 15px; text-align: center; border: 2px solid #FF9800;\">\n  <p style=\"font-size: 18px; font-weight: bold;\">⏰ FLASH SALE ENDS AT MIDNIGHT!</p>\n  <p style=\"font-size: 24px; color: #E74C3C; font-weight: bold;\">Only 47 bottles left!</p>\n</div>",
      "description": "Add countdown timer and stock scarcity messaging. Place above fold, below hero banner. Use JavaScript for real-time countdown.",
      "estimatedImpact": "+8-10% CVR",
      "priority": "critical"
    },
    {
      "riskType": "social_proof_missing",
      "liquid": "<div class=\"social-proof-section\" style=\"padding: 30px; background: #F8F9FA; text-align: center;\">\n  <h3>Join 10,000+ Success Stories</h3>\n  <div class=\"reviews-summary\" style=\"font-size: 24px; color: #FFB400;\">\n    ⭐⭐⭐⭐⭐ <span style=\"color: #333;\">(4.8/5 from 2,347 reviews)</span>\n  </div>\n  {% if product.metafields.loox.num_reviews > 0 %}\n    <div id=\"loox-reviews\"></div>\n  {% endif %}\n</div>",
      "html": "<div class=\"social-proof-section\" style=\"padding: 30px; background: #F8F9FA; text-align: center;\">\n  <h3>Join 10,000+ Success Stories</h3>\n  <p style=\"font-size: 24px; color: #FFB400;\">⭐⭐⭐⭐⭐ (4.8/5 from 2,347 reviews)</p>\n  <div class=\"testimonials\">\n    <!-- Add customer testimonials here -->\n  </div>\n</div>",
      "description": "Add social proof section with review count and star rating. Integrate with Loox/Judge.me if available. Place mid-page.",
      "estimatedImpact": "+6-8% CVR",
      "priority": "high"
    },
    {
      "riskType": "guarantee_missing",
      "liquid": "<div class=\"guarantee-badge\" style=\"margin: 20px 0; padding: 20px; background: #E8F5E9; border-left: 5px solid #27AE60;\">\n  <h3 style=\"margin: 0 0 10px; color: #27AE60;\">🛡️ 90-Day Money-Back Guarantee</h3>\n  <p style=\"margin: 0;\">Not losing weight? Return it for a full refund—no questions asked. You risk nothing.</p>\n</div>",
      "html": "<div class=\"guarantee-badge\" style=\"padding: 20px; background: #E8F5E9; border-left: 5px solid #27AE60;\">\n  <h3 style=\"color: #27AE60;\">🛡️ 90-Day Money-Back Guarantee</h3>\n  <p>Not losing weight? Full refund—no questions asked.</p>\n</div>",
      "description": "Add prominent guarantee section above or below Add to Cart button. Make it visually distinct with green coloring.",
      "estimatedImpact": "+5-7% CVR",
      "priority": "high"
    }
  ],
  "advertorial": {
    "generated": true,
    "title": "How Sarah Lost 15 Pounds in 30 Days Without Dieting (And You Can Too)",
    "bodyPreview": "Sarah Miller tried everything. Keto. Paleo. Juice cleanses. Countless gym memberships she never used. Nothing worked—until she discovered the metabolism-boosting supplement that changed everything.\n\n\"I was skeptical,\" Sarah admits. \"I've wasted so much money on weight loss products that didn't work. But within the first week, I noticed my energy was through the roof. By week 3, my jeans fit better. By day 30, I'd lost 15 pounds—without changing my diet.\"\n\nSarah's not alone. Over 10,000 people have transformed their bodies using this clinically-proven formula, which was recently featured on Dr. Oz...",
    "liquidTemplate": "{% section 'advertorial-hero' %}\n<section class=\"advertorial-content\" style=\"max-width: 800px; margin: 0 auto; padding: 40px 20px; font-family: Georgia, serif; line-height: 1.8;\">\n  <h1 style=\"font-size: 32px; margin-bottom: 20px;\">How Sarah Lost 15 Pounds in 30 Days Without Dieting (And You Can Too)</h1>\n  \n  <img src=\"{{ section.settings.hero_image }}\" alt=\"Success Story\" style=\"width: 100%; border-radius: 8px; margin-bottom: 30px;\" />\n  \n  <div class=\"story-intro\">\n    <p>Sarah Miller tried everything. Keto. Paleo. Juice cleanses. Countless gym memberships she never used.</p>\n    <p>Nothing worked—until she discovered the metabolism-boosting supplement that changed everything.</p>\n  </div>\n  \n  <div class=\"testimonial-quote\" style=\"background: #F8F9FA; padding: 25px; border-left: 5px solid #E74C3C; margin: 30px 0;\">\n    <p style=\"font-size: 18px; font-style: italic;\">\"I was skeptical. I've wasted so much money on products that didn't work. But within the first week, I noticed my energy was through the roof. By week 3, my jeans fit better. By day 30, I'd lost 15 pounds—without changing my diet.\"</p>\n    <p style=\"margin-top: 15px; font-weight: bold;\">— Sarah M., Verified Customer</p>\n  </div>\n  \n  <h2>The Science Behind the Transformation</h2>\n  <p>Sarah's not alone. Over 10,000 people have transformed their bodies using this clinically-proven formula, recently featured on Dr. Oz and Good Morning America.</p>\n  \n  <div class=\"benefits-list\" style=\"margin: 30px 0;\">\n    <h3>What Makes This Different?</h3>\n    <ul style=\"font-size: 18px; line-height: 2;\">\n      <li>✓ Clinically tested ingredients (Green Tea Extract, Garcinia Cambogia)</li>\n      <li>✓ Boosts metabolism by up to 23% (clinical study, 2023)</li>\n      <li>✓ No jitters, no crash—natural energy support</li>\n      <li>✓ 90-day money-back guarantee (you risk nothing)</li>\n    </ul>\n  </div>\n  \n  <div class=\"urgency-section\" style=\"background: #FFF3CD; padding: 25px; border-radius: 8px; text-align: center; margin: 40px 0;\">\n    <h3 style=\"color: #E74C3C; margin-bottom: 10px;\">🚨 72-Hour Flash Sale: 60% Off</h3>\n    <p style=\"font-size: 18px;\">Use code <strong>FLASH60</strong> at checkout to claim:</p>\n    <ul style=\"list-style: none; padding: 0; font-size: 18px; margin-top: 15px;\">\n      <li>✓ 60% OFF your order</li>\n      <li>✓ FREE extra bottle (2-for-1)</li>\n      <li>✓ FREE priority shipping</li>\n    </ul>\n    <p style=\"margin-top: 20px; font-weight: bold; color: #D32F2F;\">⏰ Only 47 bottles left at this price!</p>\n  </div>\n  \n  <div class=\"cta-section\" style=\"text-align: center; margin: 40px 0;\">\n    <a href=\"#product\" class=\"btn-primary\" style=\"display: inline-block; padding: 20px 50px; background: linear-gradient(135deg, #E74C3C 0%, #C0392B 100%); color: white; text-decoration: none; border-radius: 8px; font-size: 22px; font-weight: bold;\">\n      Claim Your 60% Discount Now →\n    </a>\n    <p style=\"margin-top: 15px; color: #27AE60; font-weight: 600;\">🛡️ Protected by 90-Day Money-Back Guarantee</p>\n  </div>\n</section>",
    "ctaText": "Claim Your 60% Discount Now",
    "ctaColor": "#E74C3C",
    "psychologyHooks": ["social_proof", "FOMO", "authority", "scarcity", "novelty"]
  },
  "appAudit": {
    "totalApps": 12,
    "riskLevel": "medium",
    "estimatedSpeedImpact": "24%",
    "slowApps": ["PageFly", "Privy", "Justuno"],
    "redundantApps": [
      {
        "category": "reviews",
        "apps": ["Loox", "Judge.me", "Yotpo"]
      },
      {
        "category": "email_marketing",
        "apps": ["Klaviyo", "Omnisend"]
      },
      {
        "category": "subscriptions",
        "apps": ["Recharge", "Bold Subscriptions"]
      },
      {
        "category": "live_chat",
        "apps": ["Gorgias", "Tidio"]
      }
    ],
    "recommendations": [
      "CRITICAL: Remove PageFly page builder (120KB+ JS) - use native Shopify sections instead. Estimated speed gain: +8%",
      "Remove Privy AND Justuno (both popup apps) - keep one or use Klaviyo's built-in popups. Estimated speed gain: +6%",
      "Consolidate reviews: Keep ONE of Loox/Judge.me/Yotpo (recommend Loox for photo reviews). Remove others. Gain: +4%",
      "Consolidate email: Keep Klaviyo (superior segmentation), remove Omnisend. Gain: +2%",
      "Consolidate subscriptions: Keep Recharge (market leader), remove Bold. Gain: +2%",
      "Consolidate chat: Keep Gorgias (better Shopify integration), remove Tidio. Gain: +2%",
      "Target app count: Reduce from 12 to 7-8 for optimal performance. Total estimated speed gain: 20-24%"
    ]
  },
  "mobile": {
    "navAudit": "Multiple critical mobile UX issues detected affecting conversion rates.",
    "issues": [
      {
        "type": "cta_not_visible",
        "description": "Add to Cart button scrolls completely out of view on product pages",
        "severity": "high"
      },
      {
        "type": "no_sticky_header",
        "description": "Navigation header not sticky, causing navigation issues",
        "severity": "medium"
      },
      {
        "type": "nav_too_deep",
        "description": "Requires 3+ taps to reach product categories from hamburger menu",
        "severity": "medium"
      }
    ],
    "liquidFix": "<!-- Mobile Sticky CTA -->\n<style>\n  @media (max-width: 768px) {\n    .mobile-sticky-cta {\n      position: fixed;\n      bottom: 0;\n      left: 0;\n      width: 100%;\n      z-index: 1000;\n      background: white;\n      padding: 15px;\n      box-shadow: 0 -4px 15px rgba(0,0,0,0.15);\n    }\n    \n    .mobile-sticky-cta button {\n      width: 100%;\n      padding: 18px;\n      font-size: 18px;\n      font-weight: bold;\n      background: linear-gradient(135deg, #E74C3C 0%, #C0392B 100%);\n      color: white;\n      border: none;\n      border-radius: 8px;\n    }\n    \n    .site-header {\n      position: fixed;\n      top: 0;\n      width: 100%;\n      z-index: 999;\n      background: white;\n      box-shadow: 0 2px 4px rgba(0,0,0,0.1);\n    }\n    \n    body { padding-top: 60px; padding-bottom: 80px; }\n  }\n</style>\n\n<div class=\"mobile-sticky-cta\">\n  <button onclick=\"document.querySelector('.add-to-cart').click()\">\n    🚨 Claim 60% Off - {{ product.price | money }}\n  </button>\n</div>",
    "cssRecommendations": "1. Make header sticky\n2. Add sticky CTA button at bottom\n3. Simplify mobile menu structure (reduce to 2 levels max)\n4. Ensure all touch targets are 44x44px minimum"
  },
  "trustShield": {
    "recommendations": [
      {
        "type": "money_back_guarantee",
        "description": "Prominently display 90-day guarantee (matches ad promise)",
        "placement": "Above and below Add to Cart button"
      },
      {
        "type": "secure_checkout_icons",
        "description": "Add SSL badge and payment security icons",
        "placement": "Near checkout button"
      },
      {
        "type": "press_mentions",
        "description": "Display Dr. Oz and Good Morning America logos (as seen on)",
        "placement": "Hero section or below product title"
      },
      {
        "type": "customer_reviews",
        "description": "Integrate review app prominently (you have 3 installed—pick one!)",
        "placement": "Below product images and mid-page"
      }
    ],
    "integrationSteps": [
      "1. Add guarantee badge above Add to Cart (green background, shield icon)",
      "2. Add 'As Seen On' section with press logos",
      "3. Integrate ONE review app (recommend Loox) prominently",
      "4. Add trust badges (SSL, payment icons) below CTA button",
      "5. Display review star rating in product title area"
    ]
  },
  "metadata": {
    "timestamp": "2024-11-19T18:10:00Z",
    "processingTimeSeconds": 78,
    "category": "supplements",
    "storeName": "Ultimate Health Supplements"
  }
}
```

### Validation Criteria

✅ **Score Range:** 80-90 (high/critical risk)  
✅ **Risk Level:** "high" or "critical"  
✅ **CVR Loss:** 25-30%  
✅ **Revenue Leak:** $4,000-$6,000/mo  
✅ **Advertorial:** MUST be generated (score >= 75)  
✅ **Fixes:** 5-8 critical fixes  
✅ **App Audit:** Medium-high risk with specific removal recommendations  
✅ **Mobile Issues:** Multiple critical issues  
✅ **Processing Time:** 70-90 seconds  

---

## Test Execution Guide

### Running Tests

1. **Set up test environment:**
   - Configure Zapier with test webhook URLs
   - Set Claude API to test mode (if available)
   - Use mock scrapers or record real scrape responses

2. **Execute each test case:**
   ```bash
   # Test Case 1: Low Risk
   curl -X POST https://zapier-webhook-url \
     -H "Content-Type: application/json" \
     -d @test-case-1-input.json

   # Test Case 2: Medium Risk
   curl -X POST https://zapier-webhook-url \
     -H "Content-Type: application/json" \
     -d @test-case-2-input.json

   # Test Case 3: High Risk
   curl -X POST https://zapier-webhook-url \
     -H "Content-Type: application/json" \
     -d @test-case-3-input.json
   ```

3. **Validate outputs:**
   - Check email delivery
   - Verify PDF generation
   - Review JSON outputs against expected schemas
   - Validate score ranges and risk levels
   - Confirm advertorial generation triggers correctly

### Success Metrics

| Metric | Target | Pass/Fail |
|--------|--------|-----------|
| All 3 tests complete without errors | 100% | |
| Score ranges match expected | ±5 points | |
| Risk levels correct | Exact match | |
| Advertorial triggers correctly | Test 3 only | |
| PDF generated | All tests | |
| Email delivered | < 3 minutes | |
| Processing time | < 90 seconds | |

---

## Troubleshooting Common Issues

### Issue: Score doesn't match expected range

**Cause:** Claude's analysis may vary slightly based on interpretation

**Solution:** Adjust benchmarks or provide more explicit scoring guidelines in prompt

### Issue: Advertorial not generating for Test 3

**Cause:** Filter conditions in Zap 3b not configured correctly

**Solution:** Verify Filter by Zapier step checks `score >= 75 OR includeAdvertorial == true`

### Issue: App audit missing redundant apps

**Cause:** Claude may not recognize all app names

**Solution:** Update Prompt C with comprehensive app database

### Issue: PDF generation fails

**Cause:** JSON structure mismatch with Documint template

**Solution:** Validate JSON schema and update template field mappings

---

## Automated Testing Script (Optional)

```javascript
// test-runner.js
const axios = require('axios');

const testCases = [
  { name: 'Low Risk', file: './test-case-1-input.json', expectedScore: 20 },
  { name: 'Medium Risk', file: './test-case-2-input.json', expectedScore: 55 },
  { name: 'High Risk', file: './test-case-3-input.json', expectedScore: 85 }
];

async function runTests() {
  for (const test of testCases) {
    console.log(`Running: ${test.name}...`);
    
    const input = require(test.file);
    const response = await axios.post(process.env.ZAPIER_WEBHOOK_URL, input);
    
    // Wait for processing
    await new Promise(resolve => setTimeout(resolve, 90000)); // 90 seconds
    
    // Validate output (check Google Sheets or email)
    const output = await fetchOutput(test.name);
    
    if (Math.abs(output.score - test.expectedScore) <= 5) {
      console.log(`✅ ${test.name} PASSED (Score: ${output.score})`);
    } else {
      console.log(`❌ ${test.name} FAILED (Expected: ${test.expectedScore}, Got: ${output.score})`);
    }
  }
}

runTests();
```

---

## Next Steps After Testing

1. ✅ Review test results and outputs
2. ✅ Adjust Claude prompts if needed
3. ✅ Refine JSON schemas based on actual outputs
4. ✅ Update Documint PDF template
5. ✅ Test with real ad URLs (3-5 live stores)
6. ✅ Gather beta user feedback
7. ✅ Launch MVP to production
