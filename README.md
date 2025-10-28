# BePay Website

A simple and modern website for BePay payment solution with app deep linking support.

## Features

- 📱 Responsive design for all devices
- 🎨 Modern UI with gradient backgrounds
- 🔗 Deep linking configuration for iOS and Android apps
- ⚡ Smooth animations and transitions
- 📝 Contact form
- 🚀 Easy to deploy

## File Structure

```
sample_bepay_app/
├── index.html              # Main HTML file
├── styles.css              # All CSS styles
├── script.js               # JavaScript functionality
├── .well-known/
│   ├── assetlinks.json     # Android App Links configuration
│   └── apple-app-site-association  # iOS Universal Links configuration
└── README.md               # This file
```

## Deep Linking Setup

### Android App Links
The `assetlinks.json` file is configured for Android deep linking:
- Package names: `com.bepay.user` and `com.bepay.user.dev`
- SHA256 certificates are properly configured
- File location: `/.well-known/assetlinks.json`

### iOS Universal Links
The `apple-app-site-association` file is configured for iOS:
- App ID: `ZYY7TKPHNX.com.bepay.money`
- Supported paths: `/transactions-screen/*`, `/explore-screen/*`, `/*`, `/app/*`
- File location: `/.well-known/apple-app-site-association`

## How to Use

### Local Development
1. Open `index.html` in a web browser
2. Or use a local server:
   ```bash
   # Python 3
   python -m http.server 8000
   
   # Node.js (if you have http-server installed)
   npx http-server
   ```
3. Visit `http://localhost:8000`

### Deployment
When deploying to your server:
1. Upload all files to your web server
2. Ensure `.well-known` folder is accessible at the root level
3. Test deep links:
   - Android: `https://yourdomain.com/.well-known/assetlinks.json`
   - iOS: `https://yourdomain.com/.well-known/apple-app-site-association`

### Important Notes for Production
- Both `.well-known` files must be served over HTTPS
- The `apple-app-site-association` file should be served with `Content-Type: application/json`
- No redirects should be in place for `.well-known` paths
- Files should be accessible without authentication

## Customization

### Update App Information
To customize for your app:
1. Update package names in `assetlinks.json`
2. Update SHA256 fingerprints with your app's certificates
3. Update App ID and paths in `apple-app-site-association`
4. Modify colors in `styles.css` (see `:root` variables)
5. Update content in `index.html`

### Color Scheme
Edit CSS variables in `styles.css`:
```css
:root {
    --primary-color: #6366f1;
    --secondary-color: #8b5cf6;
    /* ... more colors */
}
```

## Testing Deep Links

### Android
```bash
adb shell am start -a android.intent.action.VIEW \
  -d "https://yourdomain.com/transactions-screen/123"
```

### iOS
Test using Safari on an iOS device or use the Universal Links validator tools.

## License
MIT License - Feel free to use and modify as needed.
# sample-bepay
# sample-bepay
