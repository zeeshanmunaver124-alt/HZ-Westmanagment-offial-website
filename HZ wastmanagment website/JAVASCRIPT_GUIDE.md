# HZ Waste Management - JavaScript Implementation Guide

## Overview
This package includes professional JavaScript and CSS files to enhance your waste management website with interactive features, form validation, smooth animations, and more.

## Files Included
1. **script.js** - Main JavaScript file with all interactive features
2. **js-styles.css** - Companion CSS for JavaScript-enhanced styling
3. **This guide** - Implementation instructions

---

## Quick Start Integration

### Step 1: Add CSS Link to Your HTML `<head>`
Add this line to your HTML files before closing the `</head>` tag:
```html
<link rel="stylesheet" href="js-styles.css">
```

### Step 2: Add JavaScript to Your HTML `<body>`
Add this line at the end of your HTML files (before closing `</body>` tag):
```html
<script src="script.js"></script>
```

### Example in Your HTML:
```html
<!DOCTYPE html>
<html lang="en">
<head>
  <!-- ... existing meta tags and styles ... -->
  <link rel="stylesheet" href="js-styles.css">
</head>
<body>
  <!-- ... your page content ... -->
  
  <script src="script.js"></script>
</body>
</html>
```

---

## Features Included

### 1. **Mobile Menu Toggle**
Automatically creates a responsive hamburger menu for mobile devices.

**Required HTML Structure:**
```html
<header class="site-header">
  <div class="brand">Your Logo</div>
  <button class="menu-toggle">
    <span></span>
    <span></span>
    <span></span>
  </button>
  <ul class="nav-links">
    <li><a href="#home">Home</a></li>
    <li><a href="#services">Services</a></li>
    <li><a href="#contact">Contact</a></li>
  </ul>
</header>
```

### 2. **Smooth Scrolling**
Automatic smooth scroll for all anchor links (`href="#section-id"`).
- Works with internal links
- Smooth behavior across all browsers
- Automatically closes mobile menu after clicking

### 3. **Scroll Reveal Animations**
Elements fade in and slide up when they come into view.

**Supported Classes:**
- `.card` - Service/product cards
- `.hero` - Hero sections
- `.service-card` - Service cards
- `section` - Any section element
- `.feature-box` - Feature boxes

### 4. **Active Navigation Highlighting**
Navigation links automatically highlight based on current scroll position.

**Required Setup:**
- Add `id` attributes to your sections
- Navigation links should use `href="#section-id"` format

**Example:**
```html
<section id="services">
  <h2>Our Services</h2>
</section>

<nav>
  <a href="#services">Services</a>
</nav>
```

### 5. **Back to Top Button**
Automatically created and displays when scrolling down.
- Appears after 300px scroll
- Smooth animation
- Click to scroll back to top

### 6. **Form Validation**
Real-time form validation with user-friendly error messages.

**Supported Field Types:**
- Email validation
- Phone number validation (10+ digits)
- Required field checking
- Minimum length checking
- Custom error messages

**HTML Example:**
```html
<form>
  <div class="form-group">
    <label for="email">Email</label>
    <input type="email" id="email" name="email" required>
  </div>
  
  <div class="form-group">
    <label for="phone">Phone</label>
    <input type="tel" id="phone" name="phone" required minlength="10">
  </div>
  
  <div class="form-group">
    <label for="message">Message</label>
    <textarea name="message" required minlength="10"></textarea>
  </div>
  
  <button type="submit">Submit</button>
</form>
```

**Visual Feedback:**
- Green border = Valid field
- Red border = Invalid field
- Error messages appear below field

### 7. **Button Ripple Effects**
Professional ripple animation on button clicks.
- Applies to `.btn-primary`, `.btn-secondary`, and submit buttons
- Smooth, polished interaction

### 8. **Modal/Dialog System**
Easy-to-use modal windows for important information.

**HTML Structure:**
```html
<div id="myModal" class="modal">
  <div class="modal-content">
    <div class="modal-header">
      <h2>Modal Title</h2>
      <button class="modal-close" onclick="WasteManagement.closeModal('myModal')">×</button>
    </div>
    <div class="modal-body">
      <p>Your content here</p>
    </div>
    <div class="modal-footer">
      <button onclick="WasteManagement.closeModal('myModal')">Close</button>
    </div>
  </div>
</div>

<button onclick="WasteManagement.openModal('myModal')">Open Modal</button>
```

### 9. **Notification System**
Display toast notifications for user feedback.

**JavaScript Usage:**
```javascript
// Success notification
WasteManagement.showNotification('Form submitted successfully!', 'success');

// Error notification
WasteManagement.showNotification('An error occurred', 'error');

// Warning notification
WasteManagement.showNotification('Please check your input', 'warning');

// Info notification (default)
WasteManagement.showNotification('This is an informational message', 'info');
```

**Options:**
- `message` - Text to display
- `type` - 'success', 'error', 'warning', or 'info'
- `duration` - Time to display (default: 3000ms)

### 10. **Local Storage Management**
Easy key-value storage for client-side data persistence.

**JavaScript Usage:**
```javascript
// Set data
WasteManagement.Storage.set('userName', 'John Doe');

// Get data
const name = WasteManagement.Storage.get('userName');

// Remove specific item
WasteManagement.Storage.remove('userName');

// Clear all storage
WasteManagement.Storage.clear();
```

### 11. **Utility Functions**

#### Phone Number Formatting
```javascript
const phoneInput = document.querySelector('input[type="tel"]');
phoneInput.addEventListener('input', function() {
  WasteManagement.formatPhoneNumber(this);
});
```
Converts `1234567890` to `123-456-7890`

#### Throttle Function
```javascript
const throttledScroll = WasteManagement.throttle(() => {
  console.log('Scroll event');
}, 300);

window.addEventListener('scroll', throttledScroll);
```

#### Debounce Function
```javascript
const debouncedResize = WasteManagement.debounce(() => {
  console.log('Window resized');
}, 250);

window.addEventListener('resize', debouncedResize);
```

---

## Complete Example Integration

### Your Main Page (Hz hom page.html)
```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>HZ Waste Management</title>
  <link rel="icon" href="logo HZ.png" type="image/png">
  
  <!-- Your existing styles -->
  <link rel="stylesheet" href="hz home style .css">
  
  <!-- JavaScript styles -->
  <link rel="stylesheet" href="js-styles.css">
</head>
<body>
  <div class="page-wrapper">
    <header class="site-header">
      <div class="brand">
        <img src="logo HZ.png" alt="HZ Logo">
        <span>HZ Waste Management</span>
      </div>
      <button class="menu-toggle">
        <span></span>
        <span></span>
        <span></span>
      </button>
      <ul class="nav-links">
        <li><a href="#home">Home</a></li>
        <li><a href="#services">Services</a></li>
        <li><a href="#about">About</a></li>
        <li><a href="#contact">Contact</a></li>
      </ul>
    </header>

    <main>
      <section id="home" class="hero">
        <!-- Your hero content -->
      </section>

      <section id="services" class="section">
        <!-- Your services with cards -->
      </section>

      <section id="contact">
        <!-- Your contact form -->
      </section>
    </main>
  </div>

  <!-- Script at the end of body -->
  <script src="script.js"></script>
</body>
</html>
```

### Complaint Form (complain.html)
```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Complaint Form - HZ Waste Management</title>
  <link rel="stylesheet" href="js-styles.css">
</head>
<body>
  <button class="btn-back" onclick="history.back()">← Back</button>
  
  <div class="container">
    <h1>Complaint Form</h1>
    
    <form>
      <div class="form-group">
        <label for="name">Full Name</label>
        <input type="text" id="name" name="name" required minlength="3">
      </div>

      <div class="form-group">
        <label for="email">Email Address</label>
        <input type="email" id="email" name="email" required>
      </div>

      <div class="form-row">
        <div class="form-group">
          <label for="phone">Phone Number</label>
          <input type="tel" id="phone" name="phone" required minlength="10">
        </div>
        <div class="form-group">
          <label for="date">Date of Issue</label>
          <input type="date" id="date" name="date" required>
        </div>
      </div>

      <div class="form-group">
        <label for="category">Category</label>
        <select id="category" name="category" required>
          <option value="">Select Category</option>
          <option value="collection">Collection Issue</option>
          <option value="damage">Property Damage</option>
          <option value="service">Service Complaint</option>
          <option value="other">Other</option>
        </select>
      </div>

      <div class="form-group">
        <label for="message">Description</label>
        <textarea id="message" name="message" required minlength="20"></textarea>
      </div>

      <div class="button-group">
        <button type="submit" class="btn-submit">Submit Complaint</button>
        <button type="reset" class="btn-reset">Clear Form</button>
      </div>
    </form>
  </div>

  <script src="script.js"></script>
  <script>
    // Add custom submit handler
    document.querySelector('form').addEventListener('submit', function(e) {
      e.preventDefault();
      WasteManagement.showNotification('Complaint submitted successfully!', 'success');
      this.reset();
    });
  </script>
</body>
</html>
```

---

## Advanced Usage

### Custom Event Handling
```javascript
// Listen for form submissions
document.querySelector('form').addEventListener('submit', function(e) {
  if (validateForm(this)) {
    WasteManagement.showNotification('Form submitted!', 'success');
    // Your custom logic here
  }
});
```

### Accessing Global Functions
All major functions are available via `WasteManagement` object:
```javascript
WasteManagement.showNotification()
WasteManagement.openModal()
WasteManagement.closeModal()
WasteManagement.Storage
WasteManagement.formatPhoneNumber()
WasteManagement.throttle()
WasteManagement.debounce()
```

### Browser Support
- Chrome/Edge: ✓ Full support
- Firefox: ✓ Full support
- Safari: ✓ Full support
- IE11: ⚠ Partial support (no ES6 features)

---

## Customization

### Change Button Colors
Edit the inline styles in `script.js` or override in your CSS:
```css
.back-to-top {
    background: linear-gradient(135deg, #your-color-1, #your-color-2) !important;
}
```

### Change Animation Speed
Modify transition timings in `js-styles.css`:
```css
/* Search for "transition:" and adjust the duration */
transition: all 0.3s ease; /* Change 0.3s to desired duration */
```

### Add More Form Fields
The validation system automatically detects:
- `required` attribute
- `type="email"` for email validation
- `type="tel"` for phone validation
- `minlength` for length checking

---

## Troubleshooting

### Script not working?
1. Ensure `script.js` is in the same directory as your HTML
2. Check browser console for errors (F12 → Console tab)
3. Verify script tag is before closing `</body>` tag

### Form validation not working?
1. Ensure form fields have `name` or `id` attributes
2. Add `required` attribute to required fields
3. Use proper `type` attributes (email, tel, etc.)

### Styles not applying?
1. Ensure `js-styles.css` is linked in `<head>`
2. Check file path is correct
3. Clear browser cache (Ctrl+Shift+Delete)

---

## Support & Further Customization

For additional features or customizations, you can:
1. Edit `script.js` directly
2. Add custom event listeners
3. Override CSS styles
4. Extend the `WasteManagement` object

---

## Version
JavaScript Package v1.0 - HZ Waste Management Website

---

Good luck with your website! 🚀
