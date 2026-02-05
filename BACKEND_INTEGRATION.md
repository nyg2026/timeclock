# Backend Email Integration Guide

This guide explains how to integrate the frontend PWA with the backend email service for production use.

## Quick Start

### 1. Install Backend Dependencies

```bash
cd backend
npm install
```

### 2. Configure Environment Variables

```bash
# Copy the example file
cp .env.example .env

# Edit .env with your credentials
nano .env
```

### 3. Start the Backend Service

```bash
# Production
npm start

# Development (with auto-reload)
npm run dev
```

### 4. Update Frontend to Use Backend

Add this to your `admin.html` file:

```javascript
// Email configuration
const BACKEND_URL = 'http://localhost:3000'; // Change to your production URL

// Updated sendDailyReport function
async function sendDailyReport() {
    const db = getDatabase();
    const today = new Date().toISOString().split('T')[0];
    const todayAttendance = db.attendance.filter(a => a.date === today);
    
    const reportData = {
        reportType: 'Daily',
        dateRange: today,
        data: {
            attendance: todayAttendance,
            employees: db.employees
        }
    };
    
    try {
        const response = await fetch(`${BACKEND_URL}/api/send-report`, {
            method: 'POST',
            headers: {
                'Content-Type': 'application/json'
            },
            body: JSON.stringify(reportData)
        });
        
        const result = await response.json();
        
        if (result.success) {
            showMessage('emailMessage', 'Daily report sent successfully!', 'success');
        } else {
            showMessage('emailMessage', 'Failed to send report: ' + result.error, 'error');
        }
    } catch (error) {
        console.error('Email send error:', error);
        showMessage('emailMessage', 'Failed to send report: ' + error.message, 'error');
    }
}

// Similarly update sendWeeklyReport and sendMonthlyReport functions
```

## Email Provider Setup

### Option 1: Gmail

1. **Enable 2-Factor Authentication** on your Gmail account
2. **Generate App Password**:
   - Go to Google Account → Security → 2-Step Verification → App passwords
   - Select "Mail" and "Other (Custom name)"
   - Copy the 16-character password
3. **Update .env**:
   ```
   EMAIL_USER=your-email@gmail.com
   EMAIL_PASSWORD=your-16-char-app-password
   ```

### Option 2: SendGrid

1. **Create SendGrid Account**: https://sendgrid.com
2. **Generate API Key**:
   - Settings → API Keys → Create API Key
   - Select "Full Access"
   - Copy the API key
3. **Update backend-email-service.js**:
   ```javascript
   const sgMail = require('@sendgrid/mail');
   sgMail.setApiKey(process.env.SENDGRID_API_KEY);
   
   // In send-report endpoint
   const msg = {
       to: 'Nitesh@bombay-palace.co.uk',
       from: process.env.EMAIL_USER, // Must be verified in SendGrid
       subject: subject,
       html: emailHTML
   };
   await sgMail.send(msg);
   ```
4. **Update .env**:
   ```
   SENDGRID_API_KEY=your-sendgrid-api-key
   EMAIL_USER=noreply@yourdomain.com
   ```

### Option 3: AWS SES

1. **Create AWS Account** and enable SES
2. **Verify Email Addresses**:
   - Verify sender email in SES console
   - Verify recipient email (or move out of sandbox)
3. **Get Access Keys**:
   - IAM → Users → Create user → Attach SES policy
   - Generate access keys
4. **Update backend-email-service.js**:
   ```javascript
   const AWS = require('aws-sdk');
   
   AWS.config.update({
       accessKeyId: process.env.AWS_ACCESS_KEY_ID,
       secretAccessKey: process.env.AWS_SECRET_ACCESS_KEY,
       region: process.env.AWS_REGION
   });
   
   const ses = new AWS.SES();
   
   // In send-report endpoint
   const params = {
       Destination: { ToAddresses: ['Nitesh@bombay-palace.co.uk'] },
       Message: {
           Body: { Html: { Data: emailHTML } },
           Subject: { Data: subject }
       },
       Source: process.env.EMAIL_USER
   };
   await ses.sendEmail(params).promise();
   ```
5. **Update .env**:
   ```
   AWS_ACCESS_KEY_ID=your-access-key
   AWS_SECRET_ACCESS_KEY=your-secret-key
   AWS_REGION=us-east-1
   EMAIL_USER=noreply@yourdomain.com
   ```

## Deployment Options

### Option 1: Heroku

```bash
# Install Heroku CLI
# Create app
heroku create timeclock-email-service

# Set environment variables
heroku config:set EMAIL_USER=your-email@gmail.com
heroku config:set EMAIL_PASSWORD=your-password

# Deploy
git push heroku main

# View logs
heroku logs --tail
```

### Option 2: DigitalOcean App Platform

1. Connect GitHub repository
2. Set environment variables in dashboard
3. Deploy automatically on push

### Option 3: AWS EC2

```bash
# SSH into EC2 instance
ssh -i your-key.pem ubuntu@your-ec2-ip

# Install Node.js
curl -fsSL https://deb.nodesource.com/setup_18.x | sudo -E bash -
sudo apt-get install -y nodejs

# Clone repository
git clone your-repo-url
cd timeclock

# Install dependencies
npm install

# Install PM2 for process management
sudo npm install -g pm2

# Start service
pm2 start backend-email-service.js

# Make it run on startup
pm2 startup
pm2 save
```

### Option 4: Docker

Create `Dockerfile`:
```dockerfile
FROM node:18-alpine
WORKDIR /app
COPY package*.json ./
RUN npm install --production
COPY . .
EXPOSE 3000
CMD ["node", "backend-email-service.js"]
```

Create `docker-compose.yml`:
```yaml
version: '3.8'
services:
  email-service:
    build: .
    ports:
      - "3000:3000"
    environment:
      - EMAIL_USER=${EMAIL_USER}
      - EMAIL_PASSWORD=${EMAIL_PASSWORD}
      - PORT=3000
    restart: unless-stopped
```

Deploy:
```bash
docker-compose up -d
```

## Production Checklist

- [ ] Set strong environment variables
- [ ] Use HTTPS for all endpoints
- [ ] Enable CORS only for your domain
- [ ] Set up monitoring (e.g., Sentry, LogRocket)
- [ ] Configure log rotation
- [ ] Set up health checks
- [ ] Test all scheduled jobs
- [ ] Verify email delivery
- [ ] Set up backup emails for failures
- [ ] Monitor email sending limits
- [ ] Configure rate limiting
- [ ] Set up alerts for failures

## Testing

### Test Email Sending

```bash
# Using curl
curl -X POST http://localhost:3000/api/send-report \
  -H "Content-Type: application/json" \
  -d '{
    "reportType": "Test",
    "dateRange": "2024-01-01",
    "data": {
      "attendance": [],
      "employees": []
    }
  }'
```

### Test Scheduled Jobs

```javascript
// Add to backend-email-service.js for testing
app.post('/api/test-daily', async (req, res) => {
  // Manually trigger daily report
});

app.post('/api/test-weekly', async (req, res) => {
  // Manually trigger weekly report
});

app.post('/api/test-monthly', async (req, res) => {
  // Manually trigger monthly report
});
```

## Monitoring

### Log Important Events

```javascript
// Add logging to backend
const winston = require('winston');

const logger = winston.createLogger({
  level: 'info',
  format: winston.format.json(),
  transports: [
    new winston.transports.File({ filename: 'error.log', level: 'error' }),
    new winston.transports.File({ filename: 'combined.log' })
  ]
});

// Log email sends
logger.info('Email sent', { 
  type: reportType, 
  recipient: 'Nitesh@bombay-palace.co.uk',
  timestamp: new Date().toISOString()
});
```

### Set Up Alerts

Use services like:
- **Sentry**: Error tracking
- **UptimeRobot**: Service monitoring
- **PagerDuty**: Alert management

## Troubleshooting

### Emails not sending

1. Check environment variables are set correctly
2. Verify email credentials
3. Check spam folder
4. Review service logs
5. Test SMTP connection
6. Check rate limits

### Scheduled jobs not running

1. Verify cron syntax
2. Check server time zone
3. Ensure process is running (use PM2 or systemd)
4. Check logs for errors
5. Test job manually

### CORS errors

1. Update CORS settings in backend:
   ```javascript
   app.use(cors({
     origin: 'https://yourdomain.com'
   }));
   ```

## Support

For additional help:
1. Check service logs: `pm2 logs` or `docker logs container-name`
2. Verify email provider status
3. Test with curl commands
4. Review error messages in browser console

## Security Best Practices

1. **Never commit .env file** to version control
2. **Use strong passwords** for email accounts
3. **Rotate API keys** regularly
4. **Enable 2FA** on email accounts
5. **Use environment-specific configs**
6. **Monitor for suspicious activity**
7. **Keep dependencies updated**
8. **Use HTTPS only** in production
9. **Implement rate limiting**
10. **Validate all input data**

## Additional Resources

- [Nodemailer Documentation](https://nodemailer.com/)
- [SendGrid Node.js Library](https://github.com/sendgrid/sendgrid-nodejs)
- [AWS SES Developer Guide](https://docs.aws.amazon.com/ses/)
- [Node-cron Documentation](https://github.com/node-cron/node-cron)
- [PM2 Documentation](https://pm2.keymetrics.io/)
