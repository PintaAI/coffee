# Coffee Timer PWA

A beautiful coffee-themed focus timer that works as a Progressive Web App (PWA).

## PWA Features

This application includes full PWA functionality without requiring any framework:

- **Offline Support**: Works offline using service worker caching
- **Installable**: Can be installed on mobile and desktop devices
- **App-like Experience**: Runs in standalone mode with its own window
- **Responsive Design**: Optimized for all screen sizes

## Files Added for PWA

1. **sw.js** - Service worker for offline functionality and caching
2. **manifest.json** - Web app manifest with app metadata
3. **browserconfig.xml** - Microsoft browser configuration for Windows tiles

## How to Test PWA

1. Open the application in a modern browser (Chrome, Firefox, Safari, Edge)
2. Look for the "install" icon in the address bar
3. Click to install the app on your device
4. Test offline functionality by disconnecting from internet

## GitHub Pages Deployment

This PWA is optimized for GitHub Pages hosting. All file paths use absolute paths (`/`) to work correctly with GitHub Pages' URL structure.

## Browser Support

- Chrome/Edge: Full PWA support
- Firefox: Full PWA support  
- Safari: Basic PWA support (installable on iOS 11.3+)