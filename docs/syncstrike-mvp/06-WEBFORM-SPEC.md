# SyncStrike MVP: Webform Specification

## Overview

This document provides the complete specification for the Webflow form that captures user input for the SyncStrike audit system. The form includes validation, BFCM theming, and proper field mapping for Zapier integration.

---

## Form Structure

### Form Name
`syncstrike-audit-request`

### Form Action
Webhook URL from Zapier Trigger (Zap 1)

### Form Method
`POST`

---

## Form Fields

### 1. Ad URL
**Field Name:** `ad_url`  
**Type:** URL input  
**Required:** Yes  
**Validation:** Must be valid HTTP/HTTPS URL  
**Placeholder:** `https://www.facebook.com/ads/library/?id=123456`  
**Help Text:** "Paste the URL of your Facebook, Google, or TikTok ad"

```html
<div class="form-field">
  <label for="ad_url">Ad URL <span class="required">*</span></label>
  <input 
    type="url" 
    id="ad_url" 
    name="ad_url" 
    placeholder="https://www.facebook.com/ads/library/?id=123456"
    required
    pattern="https?://.+"
  />
  <span class="help-text">Paste the URL of your Facebook, Google, or TikTok ad</span>
</div>
```

---

### 2. Landing Page URL
**Field Name:** `lander_url`  
**Type:** URL input  
**Required:** Yes  
**Validation:** Must be valid HTTP/HTTPS URL  
**Placeholder:** `https://yourstore.com/products/widget`  
**Help Text:** "URL of the page your ad traffic lands on"

```html
<div class="form-field">
  <label for="lander_url">Landing Page URL <span class="required">*</span></label>
  <input 
    type="url" 
    id="lander_url" 
    name="lander_url" 
    placeholder="https://yourstore.com/products/widget"
    required
    pattern="https?://.+"
  />
  <span class="help-text">URL of the page your ad traffic lands on</span>
</div>
```

---

### 3. Monthly Ad Spend
**Field Name:** `ad_spend`  
**Type:** Range slider with text display  
**Required:** Yes  
**Min:** 5000  
**Max:** 20000  
**Step:** 500  
**Default:** 10000  
**Display:** Show formatted value (e.g., "$10,000")

```html
<div class="form-field">
  <label for="ad_spend">Monthly Ad Spend <span class="required">*</span></label>
  <div class="slider-container">
    <input 
      type="range" 
      id="ad_spend" 
      name="ad_spend" 
      min="5000" 
      max="20000" 
      step="500" 
      value="10000"
      oninput="updateSpendDisplay(this.value)"
    />
    <div class="slider-value">
      <span id="spend_display">$10,000</span>/month
    </div>
  </div>
  <div class="slider-labels">
    <span>$5k</span>
    <span>$20k</span>
  </div>
</div>

<script>
function updateSpendDisplay(value) {
  const formatted = new Intl.NumberFormat('en-US', {
    style: 'currency',
    currency: 'USD',
    maximumFractionDigits: 0
  }).format(value);
  document.getElementById('spend_display').textContent = formatted;
}
</script>
```

**CSS for Slider:**
```css
.slider-container {
  margin: 15px 0;
}

input[type="range"] {
  width: 100%;
  height: 8px;
  background: linear-gradient(to right, #ff5733 0%, #e74c3c 100%);
  border-radius: 5px;
  outline: none;
  opacity: 0.8;
  transition: opacity 0.2s;
}

input[type="range"]:hover {
  opacity: 1;
}

input[type="range"]::-webkit-slider-thumb {
  appearance: none;
  width: 24px;
  height: 24px;
  background: #ffffff;
  border: 3px solid #e74c3c;
  border-radius: 50%;
  cursor: pointer;
  box-shadow: 0 2px 8px rgba(0,0,0,0.2);
}

.slider-value {
  text-align: center;
  font-size: 24px;
  font-weight: 700;
  color: #e74c3c;
  margin-top: 10px;
}

.slider-labels {
  display: flex;
  justify-content: space-between;
  font-size: 12px;
  color: #666;
  margin-top: 5px;
}
```

---

### 4. Product Category
**Field Name:** `category`  
**Type:** Dropdown select  
**Required:** Yes  
**Default:** "Select category..."  
**Options:**
- Apparel
- Beauty
- Supplements
- Skincare
- Fitness
- Home Goods
- Jewelry
- Electronics
- Other

```html
<div class="form-field">
  <label for="category">Product Category <span class="required">*</span></label>
  <select id="category" name="category" required>
    <option value="" disabled selected>Select category...</option>
    <option value="apparel">Apparel</option>
    <option value="beauty">Beauty</option>
    <option value="supplements">Supplements</option>
    <option value="skincare">Skincare</option>
    <option value="fitness">Fitness</option>
    <option value="home_goods">Home Goods</option>
    <option value="jewelry">Jewelry</option>
    <option value="electronics">Electronics</option>
    <option value="other">Other</option>
  </select>
  <span class="help-text">Helps us apply industry-specific benchmarks</span>
</div>
```

---

### 5. Shopify Apps (Optional)
**Field Name:** `app_list`  
**Type:** Textarea  
**Required:** No  
**Rows:** 3  
**Placeholder:** `Loox, Gorgias, Recharge, Klaviyo...`  
**Help Text:** "Comma-separated list of your Shopify apps (optional - for app bloat audit)"

```html
<div class="form-field">
  <label for="app_list">Shopify Apps <span class="optional">(Optional)</span></label>
  <textarea 
    id="app_list" 
    name="app_list" 
    rows="3"
    placeholder="Loox, Gorgias, Recharge, Klaviyo, Judge.me..."
  ></textarea>
  <span class="help-text">Comma-separated list of your Shopify apps (for app bloat audit)</span>
</div>
```

---

### 6. Email Address
**Field Name:** `email`  
**Type:** Email input  
**Required:** Yes  
**Validation:** Must be valid email format  
**Placeholder:** `you@yourstore.com`  
**Help Text:** "Where should we send your audit report?"

```html
<div class="form-field">
  <label for="email">Email Address <span class="required">*</span></label>
  <input 
    type="email" 
    id="email" 
    name="email" 
    placeholder="you@yourstore.com"
    required
  />
  <span class="help-text">Where should we send your audit report?</span>
</div>
```

---

### 7. Store Name (Optional)
**Field Name:** `store_name`  
**Type:** Text input  
**Required:** No  
**Placeholder:** `Beauty Brand Co`  
**Help Text:** "Used to personalize your report"

```html
<div class="form-field">
  <label for="store_name">Store Name <span class="optional">(Optional)</span></label>
  <input 
    type="text" 
    id="store_name" 
    name="store_name" 
    placeholder="Beauty Brand Co"
  />
  <span class="help-text">Used to personalize your report</span>
</div>
```

---

### 8. Feature Toggles (Optional)
**Field Name:** `include_advertorial`, `include_app_audit`, `include_mobile_check`  
**Type:** Checkboxes  
**Required:** No  
**Default:** All unchecked (auto-detection based on risk score)

```html
<div class="form-field">
  <label>Additional Features <span class="optional">(Optional)</span></label>
  <div class="checkbox-group">
    <label class="checkbox-label">
      <input 
        type="checkbox" 
        id="include_advertorial" 
        name="include_advertorial" 
        value="true"
      />
      <span>Generate Advertorial Landing Page</span>
    </label>
    
    <label class="checkbox-label">
      <input 
        type="checkbox" 
        id="include_app_audit" 
        name="include_app_audit" 
        value="true"
      />
      <span>Force App Bloat Audit</span>
    </label>
    
    <label class="checkbox-label">
      <input 
        type="checkbox" 
        id="include_mobile_check" 
        name="include_mobile_check" 
        value="true"
        checked
      />
      <span>Include Mobile Navigation Audit</span>
    </label>
  </div>
  <span class="help-text">These features auto-trigger based on your audit results, but you can force them here</span>
</div>
```

---

### 9. Submit Button
**Type:** Submit button with loading state  
**Text:** "Analyze My Ad & Lander 🚀"  
**Loading Text:** "Analyzing... ⏳"

```html
<div class="form-submit">
  <button type="submit" id="submit_btn" class="btn-primary">
    <span id="submit_text">Analyze My Ad & Lander 🚀</span>
  </button>
  <div id="loading_message" class="loading-message" style="display: none;">
    <div class="spinner"></div>
    <p>Analyzing your ad-lander alignment... This takes 60-90 seconds.</p>
  </div>
</div>

<script>
document.querySelector('form').addEventListener('submit', function(e) {
  const btn = document.getElementById('submit_btn');
  const loadingMsg = document.getElementById('loading_message');
  
  btn.disabled = true;
  btn.style.opacity = '0.5';
  loadingMsg.style.display = 'block';
  
  // Form will submit to Zapier webhook
});
</script>
```

---

## Complete HTML Form

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>SyncStrike Audit Request</title>
  <link rel="stylesheet" href="styles.css">
</head>
<body>
  <div class="form-container">
    <div class="form-header">
      <h1>🎯 SyncStrike Ad-Lander Audit</h1>
      <p class="subtitle">Discover why your ads aren't converting & get Shopify Liquid fixes in 90 seconds</p>
      <div class="bfcm-badge">
        <span>🔥 BFCM SPECIAL: Free audit + priority fixes</span>
      </div>
    </div>
    
    <form 
      id="syncstrike_form" 
      action="YOUR_ZAPIER_WEBHOOK_URL" 
      method="POST"
      class="audit-form"
    >
      <!-- Ad URL -->
      <div class="form-field">
        <label for="ad_url">Ad URL <span class="required">*</span></label>
        <input 
          type="url" 
          id="ad_url" 
          name="ad_url" 
          placeholder="https://www.facebook.com/ads/library/?id=123456"
          required
          pattern="https?://.+"
        />
        <span class="help-text">Paste the URL of your Facebook, Google, or TikTok ad</span>
      </div>
      
      <!-- Landing Page URL -->
      <div class="form-field">
        <label for="lander_url">Landing Page URL <span class="required">*</span></label>
        <input 
          type="url" 
          id="lander_url" 
          name="lander_url" 
          placeholder="https://yourstore.com/products/widget"
          required
          pattern="https?://.+"
        />
        <span class="help-text">URL of the page your ad traffic lands on</span>
      </div>
      
      <!-- Ad Spend Slider -->
      <div class="form-field">
        <label for="ad_spend">Monthly Ad Spend <span class="required">*</span></label>
        <div class="slider-container">
          <input 
            type="range" 
            id="ad_spend" 
            name="ad_spend" 
            min="5000" 
            max="20000" 
            step="500" 
            value="10000"
            oninput="updateSpendDisplay(this.value)"
          />
          <div class="slider-value">
            <span id="spend_display">$10,000</span>/month
          </div>
        </div>
        <div class="slider-labels">
          <span>$5k</span>
          <span>$20k</span>
        </div>
      </div>
      
      <!-- Category Dropdown -->
      <div class="form-field">
        <label for="category">Product Category <span class="required">*</span></label>
        <select id="category" name="category" required>
          <option value="" disabled selected>Select category...</option>
          <option value="apparel">Apparel</option>
          <option value="beauty">Beauty</option>
          <option value="supplements">Supplements</option>
          <option value="skincare">Skincare</option>
          <option value="fitness">Fitness</option>
          <option value="home_goods">Home Goods</option>
          <option value="jewelry">Jewelry</option>
          <option value="electronics">Electronics</option>
          <option value="other">Other</option>
        </select>
        <span class="help-text">Helps us apply industry-specific benchmarks</span>
      </div>
      
      <!-- App List -->
      <div class="form-field">
        <label for="app_list">Shopify Apps <span class="optional">(Optional)</span></label>
        <textarea 
          id="app_list" 
          name="app_list" 
          rows="3"
          placeholder="Loox, Gorgias, Recharge, Klaviyo, Judge.me..."
        ></textarea>
        <span class="help-text">Comma-separated list (for app bloat audit)</span>
      </div>
      
      <!-- Email -->
      <div class="form-field">
        <label for="email">Email Address <span class="required">*</span></label>
        <input 
          type="email" 
          id="email" 
          name="email" 
          placeholder="you@yourstore.com"
          required
        />
        <span class="help-text">Where should we send your audit report?</span>
      </div>
      
      <!-- Store Name -->
      <div class="form-field">
        <label for="store_name">Store Name <span class="optional">(Optional)</span></label>
        <input 
          type="text" 
          id="store_name" 
          name="store_name" 
          placeholder="Beauty Brand Co"
        />
        <span class="help-text">Used to personalize your report</span>
      </div>
      
      <!-- Feature Toggles -->
      <div class="form-field">
        <label>Additional Features <span class="optional">(Optional)</span></label>
        <div class="checkbox-group">
          <label class="checkbox-label">
            <input type="checkbox" name="include_advertorial" value="true" />
            <span>Generate Advertorial Landing Page</span>
          </label>
          
          <label class="checkbox-label">
            <input type="checkbox" name="include_app_audit" value="true" />
            <span>Force App Bloat Audit</span>
          </label>
          
          <label class="checkbox-label">
            <input type="checkbox" name="include_mobile_check" value="true" checked />
            <span>Include Mobile Navigation Audit</span>
          </label>
        </div>
        <span class="help-text">Auto-triggered based on audit results</span>
      </div>
      
      <!-- Submit -->
      <div class="form-submit">
        <button type="submit" id="submit_btn" class="btn-primary">
          Analyze My Ad & Lander 🚀
        </button>
        <div id="loading_message" class="loading-message" style="display: none;">
          <div class="spinner"></div>
          <p>Analyzing your ad-lander alignment... This takes 60-90 seconds.</p>
        </div>
      </div>
      
      <p class="form-footer">
        <small>🔒 Your data is secure. We never share or store your ad content.</small>
      </p>
    </form>
  </div>
  
  <script src="form-validation.js"></script>
</body>
</html>
```

---

## CSS Styling (styles.css)

```css
/* BFCM Theme: Red/Orange Urgency Accents */

:root {
  --primary-color: #E74C3C;
  --primary-hover: #C0392B;
  --secondary-color: #FF6B6B;
  --background: #F9F9F9;
  --text-dark: #2C3E50;
  --text-light: #7F8C8D;
  --border-color: #DDD;
  --success-color: #27AE60;
}

* {
  box-sizing: border-box;
  margin: 0;
  padding: 0;
}

body {
  font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, Oxygen, Ubuntu, sans-serif;
  background: var(--background);
  color: var(--text-dark);
  padding: 20px;
  line-height: 1.6;
}

.form-container {
  max-width: 600px;
  margin: 0 auto;
  background: white;
  border-radius: 12px;
  box-shadow: 0 4px 20px rgba(0,0,0,0.1);
  overflow: hidden;
}

.form-header {
  background: linear-gradient(135deg, var(--primary-color) 0%, var(--secondary-color) 100%);
  color: white;
  padding: 40px 30px;
  text-align: center;
}

.form-header h1 {
  font-size: 32px;
  margin-bottom: 10px;
}

.subtitle {
  font-size: 16px;
  opacity: 0.95;
  margin-bottom: 20px;
}

.bfcm-badge {
  display: inline-block;
  background: rgba(255, 255, 255, 0.2);
  padding: 10px 20px;
  border-radius: 25px;
  font-size: 14px;
  font-weight: 600;
  backdrop-filter: blur(10px);
}

.audit-form {
  padding: 40px 30px;
}

.form-field {
  margin-bottom: 25px;
}

label {
  display: block;
  font-weight: 600;
  margin-bottom: 8px;
  color: var(--text-dark);
}

.required {
  color: var(--primary-color);
}

.optional {
  color: var(--text-light);
  font-weight: 400;
  font-size: 14px;
}

input[type="url"],
input[type="email"],
input[type="text"],
select,
textarea {
  width: 100%;
  padding: 12px 15px;
  border: 2px solid var(--border-color);
  border-radius: 8px;
  font-size: 16px;
  transition: border-color 0.3s, box-shadow 0.3s;
}

input:focus,
select:focus,
textarea:focus {
  outline: none;
  border-color: var(--primary-color);
  box-shadow: 0 0 0 3px rgba(231, 76, 60, 0.1);
}

.help-text {
  display: block;
  font-size: 13px;
  color: var(--text-light);
  margin-top: 6px;
}

/* Slider Styles */
.slider-container {
  margin: 15px 0;
}

input[type="range"] {
  width: 100%;
  height: 8px;
  background: linear-gradient(to right, #ff5733 0%, #e74c3c 100%);
  border-radius: 5px;
  outline: none;
  opacity: 0.8;
  transition: opacity 0.2s;
}

input[type="range"]:hover {
  opacity: 1;
}

input[type="range"]::-webkit-slider-thumb {
  appearance: none;
  width: 24px;
  height: 24px;
  background: #ffffff;
  border: 3px solid var(--primary-color);
  border-radius: 50%;
  cursor: pointer;
  box-shadow: 0 2px 8px rgba(0,0,0,0.2);
}

input[type="range"]::-moz-range-thumb {
  width: 24px;
  height: 24px;
  background: #ffffff;
  border: 3px solid var(--primary-color);
  border-radius: 50%;
  cursor: pointer;
  box-shadow: 0 2px 8px rgba(0,0,0,0.2);
}

.slider-value {
  text-align: center;
  font-size: 28px;
  font-weight: 700;
  color: var(--primary-color);
  margin-top: 10px;
}

.slider-labels {
  display: flex;
  justify-content: space-between;
  font-size: 12px;
  color: var(--text-light);
  margin-top: 5px;
}

/* Checkbox Styles */
.checkbox-group {
  display: flex;
  flex-direction: column;
  gap: 12px;
}

.checkbox-label {
  display: flex;
  align-items: center;
  cursor: pointer;
  font-weight: 400;
}

.checkbox-label input[type="checkbox"] {
  width: 20px;
  height: 20px;
  margin-right: 10px;
  cursor: pointer;
}

/* Submit Button */
.form-submit {
  margin-top: 35px;
}

.btn-primary {
  width: 100%;
  padding: 16px 30px;
  background: linear-gradient(135deg, var(--primary-color) 0%, var(--secondary-color) 100%);
  color: white;
  border: none;
  border-radius: 8px;
  font-size: 18px;
  font-weight: 600;
  cursor: pointer;
  transition: transform 0.2s, box-shadow 0.2s;
  box-shadow: 0 4px 15px rgba(231, 76, 60, 0.3);
}

.btn-primary:hover {
  transform: translateY(-2px);
  box-shadow: 0 6px 20px rgba(231, 76, 60, 0.4);
}

.btn-primary:active {
  transform: translateY(0);
}

.btn-primary:disabled {
  cursor: not-allowed;
  opacity: 0.6;
}

.loading-message {
  text-align: center;
  margin-top: 20px;
  color: var(--text-light);
}

.spinner {
  width: 40px;
  height: 40px;
  margin: 0 auto 15px;
  border: 4px solid var(--border-color);
  border-top-color: var(--primary-color);
  border-radius: 50%;
  animation: spin 1s linear infinite;
}

@keyframes spin {
  to { transform: rotate(360deg); }
}

.form-footer {
  text-align: center;
  margin-top: 20px;
  color: var(--text-light);
}

/* Responsive */
@media (max-width: 768px) {
  .form-container {
    border-radius: 0;
  }
  
  .form-header {
    padding: 30px 20px;
  }
  
  .form-header h1 {
    font-size: 24px;
  }
  
  .audit-form {
    padding: 30px 20px;
  }
}
```

---

## JavaScript Validation (form-validation.js)

```javascript
// Form validation and submission handling

function updateSpendDisplay(value) {
  const formatted = new Intl.NumberFormat('en-US', {
    style: 'currency',
    currency: 'USD',
    maximumFractionDigits: 0
  }).format(value);
  document.getElementById('spend_display').textContent = formatted;
}

document.getElementById('syncstrike_form').addEventListener('submit', function(e) {
  e.preventDefault();
  
  // Validate URLs
  const adUrl = document.getElementById('ad_url').value;
  const landerUrl = document.getElementById('lander_url').value;
  
  if (!isValidUrl(adUrl)) {
    alert('Please enter a valid Ad URL starting with http:// or https://');
    return false;
  }
  
  if (!isValidUrl(landerUrl)) {
    alert('Please enter a valid Landing Page URL starting with http:// or https://');
    return false;
  }
  
  // Show loading state
  const btn = document.getElementById('submit_btn');
  const loadingMsg = document.getElementById('loading_message');
  
  btn.disabled = true;
  btn.style.opacity = '0.5';
  loadingMsg.style.display = 'block';
  
  // Submit form
  this.submit();
});

function isValidUrl(string) {
  try {
    const url = new URL(string);
    return url.protocol === "http:" || url.protocol === "https:";
  } catch (_) {
    return false;
  }
}
```

---

## Webflow Integration Instructions

### Step 1: Create Form in Webflow

1. Add a **Form Block** to your page
2. Set form name to `syncstrike-audit-request`
3. Add custom fields matching the HTML structure above
4. Use Webflow's native field types where possible

### Step 2: Add Custom Code

In Webflow Page Settings > Custom Code (Before `</body>`):

```html
<script>
// Slider update function
function updateSpendDisplay(value) {
  const formatted = new Intl.NumberFormat('en-US', {
    style: 'currency',
    currency: 'USD',
    maximumFractionDigits: 0
  }).format(value);
  document.getElementById('spend_display').textContent = formatted;
}

// Form submission handling
document.querySelector('form[name="syncstrike-audit-request"]').addEventListener('submit', function(e) {
  const btn = this.querySelector('button[type="submit"]');
  btn.disabled = true;
  btn.textContent = 'Analyzing... ⏳';
});
</script>
```

### Step 3: Connect Zapier Webhook

1. Copy webhook URL from Zapier (Zap 1 trigger)
2. In Webflow Form Settings:
   - **Action:** Set to webhook URL
   - **Method:** POST
   - **Success Message:** "Audit in progress! Check your email in 2 minutes."
   - **Error Message:** "Oops! Something went wrong. Please try again or email support@syncstrike.com"

---

## Testing Checklist

Before launch:

✅ Test all required field validations  
✅ Test URL pattern validation (http/https)  
✅ Test email format validation  
✅ Test slider updates display value  
✅ Test form submission to Zapier webhook  
✅ Test success/error messages  
✅ Test mobile responsiveness  
✅ Test loading state display  
✅ Test with invalid URLs (should show error)  
✅ Test with ad spend outside range (should constrain)  

---

## Success & Error Pages

### Success Page (Redirect After Submit)

```html
<div class="success-container">
  <div class="success-icon">✅</div>
  <h1>Audit in Progress!</h1>
  <p>We're analyzing your ad-lander alignment right now.</p>
  <p><strong>Your report will arrive via email in 60-90 seconds.</strong></p>
  
  <div class="what-next">
    <h3>While You Wait:</h3>
    <ul>
      <li>📊 Check your email for the full PDF report</li>
      <li>🔧 Review the top 3 priority fixes first</li>
      <li>💡 Copy-paste Liquid snippets directly into Shopify</li>
      <li>📈 Expect 8-15% CVR lift within 7 days</li>
    </ul>
  </div>
  
  <a href="https://docs.syncstrike.com" class="btn-secondary">Read Implementation Docs</a>
</div>
```

### Error Page

```html
<div class="error-container">
  <div class="error-icon">❌</div>
  <h1>Oops! Something Went Wrong</h1>
  <p>We couldn't process your audit request.</p>
  
  <div class="error-reasons">
    <h3>Common Issues:</h3>
    <ul>
      <li>Invalid ad URL (must be a public Facebook/Google ad link)</li>
      <li>Landing page URL not accessible (check if it's password-protected)</li>
      <li>Server timeout (our system is experiencing high demand)</li>
    </ul>
  </div>
  
  <a href="/" class="btn-primary">Try Again</a>
  <a href="mailto:support@syncstrike.com" class="btn-secondary">Contact Support</a>
</div>
```
