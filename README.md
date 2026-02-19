# ZimHub

A modern, responsive website for ZimHub built with vanilla HTML, CSS, and JavaScript, deployed on Firebase Hosting.

## Features

- Clean, dark-themed design with smooth animations
- Fully responsive layout (mobile, tablet, desktop)
- Scroll-triggered animations via Intersection Observer
- Mobile hamburger navigation
- Contact form with visual feedback
- Firebase Hosting with security headers and caching
- GitHub Actions CI/CD for automatic deployments

## Project Structure

```
brento/
  public/             # Static site files (served by Firebase Hosting)
    index.html        # Main page
    404.html          # Custom 404 page
    css/style.css     # Styles
    js/main.js        # Client-side JavaScript
    assets/           # Static assets (favicon, images)
  firebase.json       # Firebase Hosting configuration
  .firebaserc         # Firebase project settings
  .github/workflows/  # CI/CD pipelines
```

## Local Development

Open `public/index.html` directly in a browser, or use any local server:

```bash
# Using Python
python3 -m http.server 8080 --directory public

# Using Node.js (npx)
npx serve public
```

## Deployment

### Automatic (via GitHub Actions)

Pushing to `main` triggers automatic deployment to Firebase Hosting. Pull requests get preview deployments.

**Setup required:**
1. Add the Firebase service account JSON as a GitHub repository secret named `FIREBASE_SERVICE_ACCOUNT_ZIMHUB`
2. Push to `main` or open a PR

### Manual

```bash
# Install Firebase CLI
npm install -g firebase-tools

# Login to Firebase
firebase login

# Deploy
firebase deploy --only hosting
```

## Firebase Hosting Configuration

The site includes:
- **SPA rewrites**: All routes serve `index.html`
- **Caching**: Static assets cached for 1 year
- **Security headers**: `X-Content-Type-Options`, `X-Frame-Options`, `X-XSS-Protection`, `Referrer-Policy`

## License

MIT
