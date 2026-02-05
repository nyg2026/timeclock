# Admin Dashboard Security Guide

## Password Protection

The admin dashboard is now password-protected to prevent unauthorized access.

### Default Credentials

**Username:** `admin`  
**Password:** `admin123`

> ⚠️ **IMPORTANT:** Change these default credentials immediately in production!

### How Login Works

1. **Navigate to Admin Dashboard** (`admin.html`)
2. **Login Screen Appears** - You'll see a login form
3. **Enter Credentials** - Use the username and password
4. **Click Login** - If credentials are correct, dashboard loads
5. **Session Management** - You stay logged in for 2 hours of activity
6. **Logout** - Click the "Logout" button to end your session

### Session Features

- **Auto-Login:** If you return within 2 hours, you're automatically logged in
- **Session Timeout:** After 2 hours of inactivity, you must login again
- **Secure Storage:** Session data stored in browser's sessionStorage (cleared when browser closes)
- **Single Device:** Each browser/device needs separate login

## Changing Admin Credentials

### For Testing/Development

Open `admin.html` and find this section in the JavaScript:

```javascript
// Default admin credentials (in production, use hashed passwords with bcrypt)
const ADMIN_CREDENTIALS = {
    username: 'admin',
    password: 'admin123'
};
```

Change to your desired credentials:

```javascript
const ADMIN_CREDENTIALS = {
    username: 'yourUsername',
    password: 'yourSecurePassword'
};
```

### For Production (Recommended)

**IMPORTANT:** Never store plain-text passwords in production!

#### Option 1: Use Backend Authentication

Create a backend API endpoint for authentication:

```javascript
// In admin.html, replace the credential check with API call
document.getElementById('loginForm').addEventListener('submit', async (e) => {
    e.preventDefault();
    
    const username = document.getElementById('loginUsername').value.trim();
    const password = document.getElementById('loginPassword').value;
    
    try {
        const response = await fetch('https://your-api.com/auth/login', {
            method: 'POST',
            headers: { 'Content-Type': 'application/json' },
            body: JSON.stringify({ username, password })
        });
        
        const result = await response.json();
        
        if (result.success) {
            // Store auth token
            sessionStorage.setItem(SESSION_KEY, JSON.stringify({
                username: username,
                token: result.token,
                timestamp: new Date().getTime()
            }));
            showDashboard(username);
        } else {
            showLoginMessage('Invalid credentials', 'error');
        }
    } catch (error) {
        showLoginMessage('Login failed: ' + error.message, 'error');
    }
});
```

#### Option 2: Use Hash-Based Authentication (Client-Side)

Install bcrypt.js for password hashing:

```html
<!-- Add before closing </head> tag -->
<script src="https://cdn.jsdelivr.net/npm/bcryptjs@2.4.3/dist/bcrypt.min.js"></script>
```

Generate password hash:

```javascript
// In browser console, run this once to get your password hash
const bcrypt = dcodeIO.bcrypt;
const hash = bcrypt.hashSync('yourNewPassword', 10);
console.log(hash);
// Copy the hash output
```

Update credentials with hash:

```javascript
const ADMIN_CREDENTIALS = {
    username: 'admin',
    passwordHash: '$2a$10$YourGeneratedHashHere...'
};

// Update login validation
if (username === ADMIN_CREDENTIALS.username && 
    bcrypt.compareSync(password, ADMIN_CREDENTIALS.passwordHash)) {
    // Login successful
}
```

#### Option 3: Multiple Admin Users

Store multiple admin accounts:

```javascript
const ADMIN_USERS = [
    {
        username: 'admin',
        passwordHash: '$2a$10$...',
        role: 'super_admin'
    },
    {
        username: 'manager',
        passwordHash: '$2a$10$...',
        role: 'admin'
    },
    {
        username: 'viewer',
        passwordHash: '$2a$10$...',
        role: 'readonly'
    }
];

// Validation
function authenticateUser(username, password) {
    const user = ADMIN_USERS.find(u => u.username === username);
    if (user && bcrypt.compareSync(password, user.passwordHash)) {
        return user;
    }
    return null;
}
```

## Security Best Practices

### 1. Password Requirements

For production, enforce strong passwords:
- Minimum 12 characters
- Mix of uppercase, lowercase, numbers, and symbols
- No common words or patterns

### 2. HTTPS Only

Always serve the admin dashboard over HTTPS:
- Prevents password interception
- Protects session data
- Essential for production use

### 3. Rate Limiting

Add login attempt limits:

```javascript
let loginAttempts = 0;
const MAX_ATTEMPTS = 5;
const LOCKOUT_TIME = 15 * 60 * 1000; // 15 minutes

document.getElementById('loginForm').addEventListener('submit', (e) => {
    e.preventDefault();
    
    if (loginAttempts >= MAX_ATTEMPTS) {
        showLoginMessage('Too many failed attempts. Try again in 15 minutes.', 'error');
        return;
    }
    
    // ... credential validation ...
    
    if (credentialsInvalid) {
        loginAttempts++;
        showLoginMessage(`Invalid credentials. ${MAX_ATTEMPTS - loginAttempts} attempts remaining`, 'error');
        
        if (loginAttempts >= MAX_ATTEMPTS) {
            setTimeout(() => { loginAttempts = 0; }, LOCKOUT_TIME);
        }
    } else {
        loginAttempts = 0; // Reset on successful login
    }
});
```

### 4. Session Security

Enhance session security:

```javascript
function createSecureSession(username) {
    const sessionData = {
        username: username,
        timestamp: new Date().getTime(),
        // Add browser fingerprint for additional security
        fingerprint: generateFingerprint()
    };
    
    // Use encrypted storage if available
    const encrypted = encryptData(JSON.stringify(sessionData));
    sessionStorage.setItem(SESSION_KEY, encrypted);
}

function generateFingerprint() {
    // Create browser fingerprint (basic example)
    return btoa(navigator.userAgent + screen.width + screen.height);
}

function validateSession() {
    const session = sessionStorage.getItem(SESSION_KEY);
    if (!session) return false;
    
    const sessionData = JSON.parse(decryptData(session));
    
    // Validate fingerprint
    if (sessionData.fingerprint !== generateFingerprint()) {
        sessionStorage.removeItem(SESSION_KEY);
        return false;
    }
    
    // Validate timestamp
    const now = new Date().getTime();
    if (now - sessionData.timestamp > 2 * 60 * 60 * 1000) {
        sessionStorage.removeItem(SESSION_KEY);
        return false;
    }
    
    return true;
}
```

### 5. Audit Logging

Log all admin access:

```javascript
function logAdminAction(action, details) {
    const db = getDatabase();
    if (!db.auditLog) db.auditLog = [];
    
    db.auditLog.push({
        timestamp: new Date().toISOString(),
        username: getCurrentUser(),
        action: action,
        details: details,
        ip: 'client-side' // In production, capture on backend
    });
    
    saveDatabase(db);
}

// Use throughout admin dashboard
function deleteEmployee(id) {
    // ... delete logic ...
    logAdminAction('DELETE_EMPLOYEE', { employeeId: id });
}
```

## Two-Factor Authentication (Advanced)

For maximum security, implement 2FA:

### Using Email OTP

```javascript
async function sendOTP(email) {
    // Generate 6-digit code
    const otp = Math.floor(100000 + Math.random() * 900000).toString();
    
    // Store temporarily
    sessionStorage.setItem('loginOTP', JSON.stringify({
        code: otp,
        email: email,
        expires: new Date().getTime() + 5 * 60 * 1000 // 5 minutes
    }));
    
    // Send via email API
    await fetch('your-email-api/send-otp', {
        method: 'POST',
        body: JSON.stringify({ email, otp })
    });
}

// After password validation
if (passwordCorrect) {
    await sendOTP(adminEmail);
    showOTPInput();
}

function validateOTP(enteredOTP) {
    const stored = JSON.parse(sessionStorage.getItem('loginOTP'));
    
    if (!stored || new Date().getTime() > stored.expires) {
        return false;
    }
    
    if (enteredOTP === stored.code) {
        sessionStorage.removeItem('loginOTP');
        return true;
    }
    
    return false;
}
```

## Troubleshooting

### Can't Login

1. **Check Credentials:** Ensure caps lock is off, verify username/password
2. **Clear Browser Data:** Sometimes session data gets corrupted
3. **Check Console:** Open browser console (F12) for error messages

### Session Keeps Expiring

- Check your system clock is correct
- Browser may be clearing sessionStorage
- Consider increasing session timeout

### Forgot Password

If you've changed credentials and forgotten them:

1. Open `admin.html` in text editor
2. Find `ADMIN_CREDENTIALS` section
3. Reset to default or create new credentials
4. Save and refresh browser

### Locked Out

If you've enabled rate limiting and are locked out:

1. Wait for lockout period to expire (default 15 minutes)
2. Or clear browser data (sessionStorage/localStorage)
3. Or modify the code to reset `loginAttempts`

## Additional Security Considerations

### 1. Separate Admin Domain

For production, host admin dashboard on separate subdomain:
- Main app: `https://timeclock.example.com`
- Admin: `https://admin.example.com`

### 2. IP Whitelisting

Restrict admin access to specific IP addresses (requires backend):

```javascript
// Backend check
app.post('/auth/login', (req, res) => {
    const clientIP = req.ip;
    const allowedIPs = ['192.168.1.100', '203.0.113.5'];
    
    if (!allowedIPs.includes(clientIP)) {
        return res.status(403).json({ error: 'Access denied' });
    }
    
    // ... continue authentication ...
});
```

### 3. VPN Requirement

Require admins to connect via VPN before accessing dashboard.

### 4. Regular Security Updates

- Update password regularly (every 90 days)
- Review audit logs monthly
- Update access credentials when employees leave
- Monitor for suspicious activity

## Production Deployment Checklist

- [ ] Change default username and password
- [ ] Use HTTPS only
- [ ] Implement password hashing (bcrypt)
- [ ] Add rate limiting for login attempts
- [ ] Enable audit logging
- [ ] Set up backend authentication API
- [ ] Configure session timeout appropriately
- [ ] Test login/logout functionality
- [ ] Add 2FA if handling sensitive data
- [ ] Document credentials securely (password manager)
- [ ] Set up monitoring and alerts
- [ ] Create backup admin account
- [ ] Test account recovery process

## Support

For security concerns or questions about authentication:
1. Review this guide thoroughly
2. Check browser console for errors
3. Test in incognito/private window
4. Verify credentials are correct

---

**Remember:** Security is an ongoing process. Regularly review and update your authentication system as your needs evolve.
