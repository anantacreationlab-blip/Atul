# Atul Creative - Video Editing Portfolio Website

A minimalistic and professional portfolio website for your video editing business.

## Features

✅ **Email Integration**: Contact form sends all client details directly to `atul.creative09@gmail.com` using FormSubmit.co
✅ **Portfolio Showcase**: Display your video work with embedded YouTube/Vimeo players
✅ **Services Section**: Highlight your video editing services
✅ **Responsive Design**: Works perfectly on all devices (desktop, tablet, mobile)
✅ **Modern UI**: Clean, minimalistic design with smooth animations
✅ **Easy to Customize**: Simple HTML/CSS/JavaScript structure

## Files Included

- `index.html` - Main HTML structure
- `styles.css` - All styling and responsive design
- `script.js` - Interactive features and animations

## Setup Instructions

### 1. First Time Form Activation
Before the contact form works, you need to activate it:
1. Open `index.html` in a browser
2. Fill out the contact form and submit it once
3. Check your email (`atul.creative09@gmail.com`) for an activation link from FormSubmit.co
4. Click the activation link to confirm
5. After activation, all form submissions will be sent to your email

### 2. Customize Your Portfolio Videos
Replace the placeholder YouTube video IDs in `index.html`:

```html
<!-- Find this line in the portfolio section -->
<iframe src="https://www.youtube.com/embed/dQw4w9WgXcQ" ...></iframe>

<!-- Replace with your actual video ID -->
<iframe src="https://www.youtube.com/embed/YOUR_VIDEO_ID" ...></iframe>
```

To get your YouTube video ID:
- From URL: `https://www.youtube.com/watch?v=VIDEO_ID`
- Copy the part after `v=`

### 3. Update Social Media Links
In the footer section of `index.html`, replace `#` with your actual social media URLs:

```html
<a href="YOUR_INSTAGRAM_URL" target="_blank">Instagram</a>
<a href="YOUR_YOUTUBE_URL" target="_blank">YouTube</a>
<a href="YOUR_LINKEDIN_URL" target="_blank">LinkedIn</a>
```

### 4. Optional: Custom Thank You Page
Currently, after form submission, users are redirected to a generic page. To create a custom thank you page:

1. Create a file named `thanks.html` in the same directory
2. Update the `_next` value in the form:
```html
<input type="hidden" name="_next" value="https://yourwebsite.com/thanks.html">
```

Or remove that line to use FormSubmit's default thank you page.

## Hosting Options

### Option 1: GitHub Pages (Free)
1. Push these files to a GitHub repository
2. Go to Settings > Pages
3. Select your branch and save
4. Your site will be live at `https://username.github.io/repo-name`

### Option 2: Netlify (Free)
1. Drag and drop the folder to [Netlify Drop](https://app.netlify.com/drop)
2. Your site will be live instantly

### Option 3: Vercel (Free)
1. Install Vercel CLI: `npm i -g vercel`
2. Run `vercel` in the project directory
3. Follow the prompts

### Option 4: Traditional Hosting
Upload all three files to any web hosting service via FTP.

## FormSubmit.co Features

The contact form uses FormSubmit.co which provides:
- ✅ Free email forwarding
- ✅ Spam protection (honeypot field included)
- ✅ No backend required
- ✅ Automatic CAPTCHA (can be disabled)
- ✅ Email notifications

Additional FormSubmit features you can enable:
- Auto-responses to clients
- File upload support
- Slack/Discord notifications
- CSV/Excel export of submissions

Visit [FormSubmit.co](https://formsubmit.co) for more options.

## Customization Tips

### Change Colors
Edit the CSS variables in `styles.css`:
```css
:root {
    --primary-color: #0a0a0a;      /* Main text color */
    --secondary-color: #ffffff;     /* Background color */
    --accent-color: #3b82f6;        /* Button/highlight color */
    --text-gray: #6b7280;           /* Secondary text color */
}
```

### Add More Portfolio Items
Copy and paste a `.portfolio-item` div in the portfolio section and update the content.

### Modify Services
Edit the `.service-card` sections to match your specific services.

## Support

If you need help:
- FormSubmit documentation: https://formsubmit.co/docs
- For customization questions, you can edit the HTML/CSS files directly

---

**Built with ❤️ for Atul Creative** 
