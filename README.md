# Artisan Photography - Landing Page

A professional and elegant landing page website for a photography business.

## Features

✨ **Modern & Elegant Design**
- Beautiful hero section with stunning background image
- Smooth animations and transitions
- Professional color palette (gold/brown accents)
- Responsive design that works on all devices

📸 **Key Sections**
- **Hero**: Eye-catching introduction with call-to-action
- **Portfolio**: Masonry-style grid showcasing photography work
- **Services**: Three main service offerings with detailed features
- **About**: Company information with statistics
- **Testimonials**: Client reviews with photos
- **Contact**: Contact form and business information

🎨 **Design Elements**
- Google Fonts: Playfair Display & Montserrat
- High-quality images from Unsplash
- Smooth scroll navigation
- Hover effects and animations
- Mobile-responsive hamburger menu

## How to Use

1. **Open the Website**
   - Simply double-click on `index.html` to open in your browser
   - Or right-click and choose "Open with" your preferred browser

2. **Customize Content**
   - Edit `index.html` to change text, titles, and content
   - Modify `styles.css` to adjust colors, fonts, and styling
   - Update business information in the contact section

3. **Replace Images** (Optional)
   - Current images are loaded from Unsplash CDN (always available online)
   - To use your own images:
     - Place images in the `images/` folder
     - Update image URLs in `index.html`

## Customization Guide

### Change Colors
In `styles.css`, modify the CSS variables:
```css
:root {
    --primary-color: #2c2c2c;      /* Main dark color */
    --secondary-color: #d4a574;    /* Gold/accent color */
    --accent-color: #8b7355;       /* Secondary accent */
}
```

### Change Business Information
In `index.html`, search for and update:
- Business name: "ARTISAN"
- Email: hello@artisanphoto.com
- Phone: +1 (555) 123-4567
- Address: 123 Creative Ave, Studio City, CA 90210

### Add Your Own Images
Replace the Unsplash URLs with your own image paths:
```html
<!-- Example -->
<img src="images/your-photo.jpg" alt="Description">
```

## File Structure

```
photography-website/
│
├── index.html          # Main HTML file
├── styles.css          # All styling
├── script.js           # Interactive features
├── images/            # Folder for your images
└── README.md          # This file
```

## Features Included

- ✅ Smooth scroll navigation
- ✅ Mobile responsive design
- ✅ Contact form with validation
- ✅ Animated elements on scroll
- ✅ Portfolio grid with hover effects
- ✅ Statistics counter animation
- ✅ Testimonial cards
- ✅ Social media links
- ✅ Professional typography

## Browser Compatibility

Works on all modern browsers:
- Chrome
- Firefox
- Safari
- Edge

## Tips for Going Live

1. **Get a Domain Name**: Purchase from GoDaddy, Namecheap, etc.
2. **Get Hosting**: Use services like:
   - Netlify (Free, easy deployment)
   - Vercel (Free for static sites)
   - GitHub Pages (Free)
   - Traditional hosting (Bluehost, SiteGround)

3. **Upload Files**: Upload all files to your hosting service

4. **Connect Contact Form**:
   - Use services like Formspree, Netlify Forms, or EmailJS
   - Or integrate with backend service

## Support

For questions or customization help, refer to:
- HTML/CSS documentation: [MDN Web Docs](https://developer.mozilla.org)
- Hosting guides: Check your hosting provider's documentation

---

**Note**: This is a static website template. The contact form currently shows a success message but doesn't send emails. You'll need to integrate with a backend service or email API for actual form submissions.

Enjoy your new photography website! 📸✨
