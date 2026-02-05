# PWA & Service Worker Troubleshooting Guide

## Service Worker Registration Issues

### Common Error: "Service Worker registration failed"

This error is **completely normal** when running the app locally without a proper web server. Here's why and how to fix it:

## Why Service Workers Fail Locally

Service Workers require either:
1. **HTTPS** (secure connection), OR
2. **localhost** (exception for development)

If you're opening the file directly (file:// protocol), Service Workers won't work.

## Solutions

### Option 1: Use a Local Web Server (Recommended)

#### Using Python (Easiest)

```bash
# Python 3
cd /path/to/your/timeclock/files
python -m http.server 8000

# Python 2
python -m SimpleHTTPServer 8000
```

Then open: `http://localhost:8000`

#### Using Node.js http-server

```bash
# Install globally
npm install -g http-server

# Run in your project directory
cd /path/to/your/timeclock/files
http-server -p 8000
```

Then open: `http://localhost:8000`

#### Using PHP

```bash
cd /path/to/your/timeclock/files
php -S localhost:8000
```

Then open: `http://localhost:8000`

#### Using VS Code Live Server Extension

1. Install "Live Server" extension in VS Code
2. Right-click `index.html`
3. Select "Open with Live Server"
4. Automatically opens in browser with proper server

### Option 2: Deploy to Web Hosting

Service Workers work perfectly on any web hosting:

#### Free Hosting Options:
- **Netlify**: Drag and drop deployment
- **Vercel**: Git-based deployment
- **GitHub Pages**: Free static hosting
- **Firebase Hosting**: Google's free tier
- **Surge.sh**: Simple command-line deployment

#### Netlify Deployment (Easiest):
1. Go to https://netlify.com
2. Sign up for free account
3. Drag your project folder to Netlify
4. Get instant HTTPS URL
5. Service Worker works automatically

### Option 3: Disable Service Worker (Not Recommended)

If you really need to run without a server, you can comment out the service worker:

```javascript
// In index.html, comment out this section:
/*
if ('serviceWorker' in navigator) {
    window.addEventListener('load', () => {
        navigator.serviceWorker.register('sw.js')
            .then(reg => {
                console.log('Service Worker registered successfully:', reg.scope);
            })
            .catch(err => {
                console.log('Service Worker registration failed (this is normal in local development):', err);
            });
    });
}
*/
```

**Note**: Without service worker, you lose:
- Offline functionality
- Install to home screen (PWA feature)
- Faster loading (caching)

## Verifying Service Worker Works

### 1. Check Browser Console

Open Developer Tools (F12) → Console

**Success looks like:**
```
Service Worker registered successfully: http://localhost:8000/
```

**Failure looks like:**
```
Service Worker registration failed (this is normal in local development): [error]
```

### 2. Check Application Tab

In Chrome DevTools:
1. Open DevTools (F12)
2. Go to "Application" tab
3. Click "Service Workers" in left sidebar
4. Should see your service worker listed and "activated"

### 3. Test Offline Mode

1. Open app in browser
2. Open DevTools (F12)
3. Go to "Network" tab
4. Check "Offline" checkbox
5. Refresh page
6. If service worker works, page still loads

## Common Issues & Fixes

### Issue: "SecurityError: Failed to register a ServiceWorker"

**Cause**: Trying to use file:// protocol or HTTP (not HTTPS)

**Fix**: 
- Use localhost with a web server, OR
- Deploy to HTTPS hosting

### Issue: Service Worker not updating

**Cause**: Browser cached old version

**Fix**:
```javascript
// In Chrome DevTools → Application → Service Workers
// Click "Unregister" 
// Then click "Update on reload" checkbox
// Refresh page
```

Or clear all site data:
1. DevTools (F12) → Application
2. Click "Clear storage" in left sidebar
3. Click "Clear site data" button
4. Refresh page

### Issue: "The path of the provided scope is not under the max scope"

**Cause**: Service worker file location

**Fix**: 
- Ensure `sw.js` is in the root directory (same level as `index.html`)
- Don't try to register service worker from a subfolder

### Issue: Multiple Service Workers registered

**Cause**: Changed service worker location or registered multiple times

**Fix**:
1. Open DevTools → Application → Service Workers
2. Unregister all service workers
3. Clear storage
4. Refresh and let it register again

## Testing PWA Installation

### On Desktop (Chrome)

1. Serve app via localhost or HTTPS
2. Look for install icon in address bar (⊕ or computer icon)
3. Click to install
4. App opens in standalone window

### On Android

1. Open app in Chrome
2. Tap menu (⋮) → "Add to Home screen"
3. App icon appears on home screen
4. Tap icon to open in standalone mode

### On iOS/Safari

1. Open app in Safari
2. Tap Share button (⎙)
3. Tap "Add to Home Screen"
4. Icon appears on home screen

## Browser Compatibility

### Service Worker Support:
- ✅ Chrome 40+
- ✅ Firefox 44+
- ✅ Safari 11.1+
- ✅ Edge 17+
- ✅ Opera 27+
- ✅ Samsung Internet 4+

### Not Supported:
- ❌ Internet Explorer (any version)
- ❌ Opera Mini

## Debugging Service Worker

### Enable Verbose Logging

Add to `sw.js`:

```javascript
self.addEventListener('install', (event) => {
  console.log('[SW] Install event:', event);
  // ... rest of code
});

self.addEventListener('fetch', (event) => {
  console.log('[SW] Fetching:', event.request.url);
  // ... rest of code
});

self.addEventListener('activate', (event) => {
  console.log('[SW] Activate event:', event);
  // ... rest of code
});
```

### Force Update Service Worker

```javascript
// In index.html, update registration:
navigator.serviceWorker.register('sw.js')
  .then(reg => {
    // Check for updates every time page loads
    reg.update();
    
    // Listen for updates
    reg.addEventListener('updatefound', () => {
      const newWorker = reg.installing;
      newWorker.addEventListener('statechange', () => {
        if (newWorker.state === 'installed' && navigator.serviceWorker.controller) {
          // New service worker installed, prompt user to reload
          if (confirm('New version available! Reload to update?')) {
            window.location.reload();
          }
        }
      });
    });
  });
```

### Check Cache Contents

In DevTools:
1. Application → Cache Storage
2. Click on your cache name (e.g., "timeclock-v1")
3. See list of cached files
4. Right-click → Delete to clear individual files

## Production Checklist

Before deploying:

- [ ] Test on localhost with web server
- [ ] Verify service worker registers successfully
- [ ] Test offline functionality
- [ ] Test install to home screen
- [ ] Deploy to HTTPS hosting
- [ ] Test on actual mobile devices
- [ ] Verify PWA install works on mobile
- [ ] Check all pages are cached correctly
- [ ] Test cache updates on new deployments
- [ ] Add offline fallback page (optional)

## Quick Fix Summary

**Problem**: Service Worker fails  
**Solution**: Use localhost web server or HTTPS hosting

**Problem**: Can't install PWA  
**Solution**: Must use HTTPS (except localhost)

**Problem**: Old version cached  
**Solution**: Unregister service worker and clear site data

**Problem**: File not caching  
**Solution**: Check `urlsToCache` array in `sw.js`

## Still Having Issues?

1. **Check Browser Console** for specific error messages
2. **Use Incognito/Private mode** to test without cached data
3. **Try different browser** to rule out browser-specific issues
4. **Clear all site data** and start fresh
5. **Verify file locations** (sw.js in root, manifest.json in root)
6. **Check manifest.json** is valid JSON

## Useful DevTools Commands

```javascript
// In browser console:

// Check if service worker is supported
console.log('Service Worker' in navigator);

// Get current service worker
navigator.serviceWorker.getRegistration().then(reg => console.log(reg));

// Unregister service worker
navigator.serviceWorker.getRegistration().then(reg => reg.unregister());

// List all caches
caches.keys().then(keys => console.log(keys));

// Clear all caches
caches.keys().then(keys => Promise.all(keys.map(key => caches.delete(key))));
```

## Additional Resources

- [MDN Service Worker API](https://developer.mozilla.org/en-US/docs/Web/API/Service_Worker_API)
- [Google PWA Documentation](https://web.dev/progressive-web-apps/)
- [Chrome DevTools Service Worker Guide](https://developer.chrome.com/docs/devtools/progressive-web-apps/)

---

Remember: Service Worker errors during local file development are **completely normal**. Just use a local web server and everything will work perfectly!
