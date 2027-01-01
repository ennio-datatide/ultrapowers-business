# Google Tag Manager Implementation Reference

Detailed guide for implementing tracking via Google Tag Manager.

## Contents
- Container Structure (tags, triggers, variables)
- Naming Conventions
- Data Layer Patterns
- Common Tag Configurations (GA4 configuration tag, GA4 event tag, Facebook pixel)
- Preview and Debug
- Workspaces and Versioning
- Consent Management
- Advanced Patterns (tag sequencing, exception handling, custom JavaScript variables)

## Container Structure

### Tags

Tags are code snippets that execute when triggered.

**Common tag types:**
- GA4 Configuration (base setup)
- GA4 Event (custom events)
- Google Ads Conversion
- Facebook Pixel
- LinkedIn Insight Tag
- Custom HTML (for other pixels)

### Triggers

Triggers define when tags fire.

**Built-in triggers:**
- Page View: All Pages, DOM Ready, Window Loaded
- Click: All Elements, Just Links
- Form Submission
- Scroll Depth
- Timer
- Element Visibility

**Custom triggers:**
- Custom Event (from dataLayer)
- Trigger Groups (multiple conditions)

### Variables

Variables capture dynamic values.

**Built-in (enable as needed):**
- Click Text, Click URL, Click ID, Click Classes
- Page Path, Page URL, Page Hostname
- Referrer
- Form Element, Form ID

**User-defined:**
- Data Layer variables
- JavaScript variables
- Lookup tables
- RegEx tables
- Constants

---

## Naming Conventions

### Recommended Format

```
[Type] - [Description] - [Detail]

Tags:
GA4 - Event - Signup Completed
GA4 - Config - Base Configuration
FB - Pixel - Page View
HTML - LiveChat Widget

Triggers:
Click - CTA Button
Submit - Contact Form
View - Pricing Page
Custom - signup_completed

Variables:
DL - user_id
JS - Current Timestamp
LT - Campaign Source Map
```

---

## Data Layer Patterns

### Basic Structure

```javascript
// Initialize (in <head> before GTM)
window.dataLayer = window.dataLayer || [];

// Push event
dataLayer.push({
  'event': 'event_name',
  'property1': 'value1',
  'property2': 'value2'
});
```

### Page Load Data

```javascript
// Set on page load (before GTM container)
window.dataLayer = window.dataLayer || [];
dataLayer.push({
  'pageType': 'product',
  'contentGroup': 'products',
  'user': {
    'loggedIn': true,
    'userId': '12345',
    'userType': 'premium'
  }
});
```

### Form Submission

```javascript
document.querySelector('#contact-form').addEventListener('submit', function() {
  dataLayer.push({
    'event': 'form_submit_attempted',
    'form_name': 'contact',
    'form_location': 'footer'
  });
});
```

*How we'd set it up (Opinion).* This only says that somebody pressed the button. Don't count it as a lead. Once your site has **saved** what was sent, push one of these two events. Never both for the same form, or it counts twice:

```javascript
// Saved contact, demo or quote request
dataLayer.push({
  'event': 'form_submitted',
  'form_name': 'demo_request',
  'form_location': 'pricing'
});

// Saved sign-up
dataLayer.push({
  'event': 'signup_completed',
  'form_name': 'free_class',
  'form_location': 'hero',
  'method': 'email'
});
```

Both carry `form_name`, because the Meta Lead tag below reads it. Create a Data Layer Variable called `DL - form_name` that reads `form_name`.

### Button Click

```javascript
document.querySelector('.cta-button').addEventListener('click', function() {
  dataLayer.push({
    'event': 'cta_clicked',
    'ctaText': this.innerText,
    'ctaLocation': 'hero'
  });
});
```

### E-commerce Events

```javascript
// Product view
dataLayer.push({ ecommerce: null }); // Clear previous
dataLayer.push({
  'event': 'view_item',
  'ecommerce': {
    'items': [{
      'item_id': 'SKU123',
      'item_name': 'Product Name',
      'price': 99.99,
      'item_category': 'Category',
      'quantity': 1
    }]
  }
});

// Add to cart
dataLayer.push({ ecommerce: null });
dataLayer.push({
  'event': 'add_to_cart',
  'ecommerce': {
    'items': [{
      'item_id': 'SKU123',
      'item_name': 'Product Name',
      'price': 99.99,
      'quantity': 1
    }]
  }
});

// Purchase
dataLayer.push({ ecommerce: null });
dataLayer.push({
  'event': 'purchase',
  'ecommerce': {
    'transaction_id': 'T12345',
    'value': 99.99,
    'currency': 'USD',
    'tax': 5.00,
    'shipping': 10.00,
    'items': [{
      'item_id': 'SKU123',
      'item_name': 'Product Name',
      'price': 99.99,
      'quantity': 1
    }]
  }
});
```

---

## Common Tag Configurations

### Google Tag ([it took over from](https://support.google.com/tagmanager/answer/13543899?hl=en) the GA4 Configuration tag)

**Tag Type:** Google Tag

**Settings:**
- Measurement ID: G-XXXXXXXX
- Send page view: Checked (for pageviews)
- User Properties: Add any user-level dimensions

**Trigger:** All Pages, or the banner's consent event where consent is needed first (our careful setup, Opinion, here and in the triggers below)

### GA4 Event Tag

**Tag Type:** Google Analytics: GA4 Event

**Settings:**
- Measurement ID: the same G-XXXXXXXX
- Event Name: type it. For the `signup_completed` trigger, type `sign_up`, GA4's own name for it ([Google](https://support.google.com/analytics/answer/9267735?hl=en), read 2027-01-01)
- Event Parameters: Add parameters from dataLayer

**Trigger:** Custom Event with event name match. Where consent is needed first, block it too until the yes

### Facebook Pixel - Base

A Custom HTML tag like this one doesn't check consent by itself. Before publishing it, open the tag's Consent Settings, choose "Require additional consent for tag to fire" and add `ad_storage`. Google says that an unset tag performs no additional checks ([Tag Manager help](https://support.google.com/tagmanager/answer/10718549?hl=en), read 2027-01-01). Keep it off too for browsers that send Global Privacy Control or Do Not Track (Opinion, and the law for some businesses).

**Tag Type:** Custom HTML

```html
<script>
  !function(f,b,e,v,n,t,s)
  {if(f.fbq)return;n=f.fbq=function(){n.callMethod?
  n.callMethod.apply(n,arguments):n.queue.push(arguments)};
  if(!f._fbq)f._fbq=n;n.push=n;n.loaded=!0;n.version='2.0';
  n.queue=[];t=b.createElement(e);t.async=!0;
  t.src=v;s=b.getElementsByTagName(e)[0];
  s.parentNode.insertBefore(t,s)}(window, document,'script',
  'https://connect.facebook.net/en_US/fbevents.js');
  fbq('init', 'YOUR_PIXEL_ID');
  fbq('track', 'PageView');
</script>
```

**Trigger:** the consent event of your banner's template, once per page (below, "Consent Management"). Never All Pages where consent is required.

### Facebook Pixel - Event

**Tag Type:** Custom HTML

```html
<script>
  fbq('track', 'Lead', {
    content_name: '{{DL - form_name}}'
  });
</script>
```

**Trigger (Opinion):** one Custom Event trigger for both saved events. Event name `^(form_submitted|signup_completed)$`, with "Use regex matching" ticked. Keep `form_submit_attempted` out. The tag has the same consent setting as the base pixel, which must have loaded first. If some forms aren't leads, such as a support request, add a condition on `DL - form_name`.

---

## Preview and Debug

### Preview Mode

1. Click "Preview" in GTM
2. Enter site URL
3. GTM debug panel opens at bottom

**What to check:**
- Tags fired on this event
- Tags not fired (and why)
- Variables and their values
- Data layer contents

### Debug Tips

**Tag not firing:**
- Check trigger conditions
- Verify data layer push
- Check tag sequencing

**Wrong variable value:**
- Check data layer structure
- Verify variable path (nested objects)
- Check timing (data may not exist yet)

**Multiple firings:**
- Check trigger uniqueness
- Look for duplicate tags
- Check tag firing options

---

## Workspaces and Versioning

### Workspaces

Use workspaces for team collaboration:
- Default workspace for production
- Separate workspaces for large changes
- Merge when ready

### Version Management

**Best practices:**
- Name every version descriptively
- Add notes explaining changes
- Review changes before publish
- Keep production version noted

**Version notes example:**
```
v15: Added purchase conversion tracking
- New tag: GA4 - Event - Purchase
- New trigger: Custom Event - purchase
- New variables: DL - transaction_id, DL - value
- Tested: Chrome, Safari, Mobile
```

---

## Consent Management

Use a consent banner that already has a ready-made template for Tag Manager. Don't write your own: the order of the messages, saving the choice and taking it back are easy to get wrong. This is the careful setup (our choice, Opinion, except where a source is named), and the one to start from with visitors in the EU:

1. The banner's template runs on **Consent Initialization** and sets everything to denied.
2. **Nothing loads before a yes.** GA4, its event tags included, waits for analytics consent, and every ad tag for ads consent. Google calls this basic consent mode. In its advanced mode, Google's tags load at once and send measurements without cookies even after a no ([Google](https://developers.google.com/tag-platform/security/concepts/consent-mode), read 2027-01-01).
3. Set "Require additional consent for tag to fire" by hand on every tag, because a banner's event can also fire after a no: `analytics_storage` on the Google tag and each GA4 event tag, `ad_storage` on every ad tag, Custom HTML included. Turn on Consent Overview in Admin to see which ones are missing it.
4. **Global Privacy Control or Do Not Track:** keep ad tags and GA4 off, also after a yes, and count the page in your own record without an identifier. Check that the banner has a setting for it.
5. **Taking the yes back** is as easy as giving it ([GDPR, article 7(3)](https://gdpr-info.eu/art-7-gdpr/), read 2027-01-01). From then on nothing is sent, by the page or by your server, also from an ad library that had already loaded. Save the new choice first, stop events your server still has waiting, then reload the page.

Test in Preview and in the browser's network tab (Opinion), which shows what the page really sends. What your server sends is in its own logs or the server container's Preview:

| Case | GA4 | Ad pixel |
|---|---|---|
| No choice yet, or refused | Nothing | Nothing |
| Accepted analytics only | Yes | Nothing |
| Accepted everything | Yes | Once per page |
| Accepted everything, with Global Privacy Control on | Nothing | Nothing |
| Accepted, then taken back, then a form is sent | Nothing | Nothing |

---

## Advanced Patterns

### Tag Sequencing

**Setup tags to fire in order:**
Tag Configuration > Advanced Settings > Tag Sequencing

**Use cases:**
- Config tag before event tags
- Pixel initialization before tracking
- Cleanup after conversion

### Exception Handling

**Trigger exceptions** - Prevent tag from firing:
- Exclude certain pages
- Exclude internal traffic
- Exclude during testing

### Custom JavaScript Variables

```javascript
// Get URL parameter
function() {
  var params = new URLSearchParams(window.location.search);
  return params.get('campaign') || '(not set)';
}

// Get cookie value
function() {
  var match = document.cookie.match('(^|;) ?user_id=([^;]*)(;|$)');
  return match ? match[2] : null;
}

// Get data from page
function() {
  var el = document.querySelector('.product-price');
  return el ? parseFloat(el.textContent.replace('$', '')) : 0;
}
```
