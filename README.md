# Employee Time Clock - Progressive Web App

A comprehensive employee clock in/clock out system with break tracking, admin dashboard, and automated email reporting.

## Features

### Employee Frontend
- **Simple Clock Interface**: Employees enter their 2-3 digit clock number
- **Clock In/Out**: Quick clock in and clock out functionality
- **Break Management**: Start and end breaks (unpaid)
- **Real-time Clock**: Displays current time and date
- **PWA Support**: Installable on mobile devices and works offline
- **Status Indicators**: Visual feedback showing current clock status

### Admin Dashboard
- **Employee Management**: Add, view, and delete employees
- **Employee Information**: Name, mobile, email, clock number, hourly rate
- **Daily Attendance**: View today's attendance with hours worked and earnings
- **Weekly Reports**: Current week summary by employee
- **Monthly Reports**: Current month summary by employee
- **Custom Date Range**: Generate reports for any date range
- **Real-time Stats**: Dashboard with key metrics

### Automated Email Reports
- **Daily Reports**: Automatically generated each day
- **Weekly Reports**: Sent every Sunday at 11:30 PM
- **Monthly Reports**: Sent on last day of month at 11:58 PM
- **Email Format**: Professional tabular format with all attendance details
- **Recipient**: Configured for Nitesh@bombay-palace.co.uk

## Installation

### Local Development

1. **Extract all files** to a folder on your computer

2. **Serve the files** using a local web server:
   ```bash
   # Using Python 3
   python -m http.server 8000
   
   # Using Node.js http-server
   npx http-server -p 8000
   ```

3. **Open in browser**: Navigate to `http://localhost:8000`

### Production Deployment

#### Option 1: Traditional Web Hosting
1. Upload all files to your web hosting via FTP/SFTP
2. Ensure files are in the public_html or www directory
3. Access via your domain name

#### Option 2: Cloud Hosting (Netlify/Vercel)
1. Create account on Netlify or Vercel
2. Connect your Git repository or drag-and-drop files
3. Deploy with one click
4. Get automatic HTTPS and CDN

#### Option 3: GitHub Pages
1. Create GitHub repository
2. Upload files
3. Enable GitHub Pages in repository settings
4. Access via username.github.io/repo-name

### PWA Installation on Mobile

1. Open the app in mobile browser (Chrome/Safari)
2. Look for "Add to Home Screen" prompt
3. Tap "Add" or "Install"
4. App will appear on home screen like a native app
5. Works offline after first visit

## Usage Guide

### For Employees

1. **Open the Time Clock page** (index.html)
2. **Enter your clock number** (2-3 digits provided by admin)
3. **Clock In**: Tap "Clock In" button when starting work
4. **Start Break**: Tap "Start Break" when taking a break
5. **End Break**: Tap "End Break" when returning from break
6. **Clock Out**: Tap "Clock Out" when finishing work
7. **View Status**: Check the status badge to see if you're clocked in, out, or on break

### For Administrators

1. **Access Admin Dashboard** (admin.html)
2. **Add Employees**:
   - Enter name, mobile, email
   - Assign clock number (2-3 digits, unique)
   - Set hourly rate in pounds (£)
   - Click "Add Employee"

3. **View Reports**:
   - **Daily**: Today's attendance records
   - **Weekly**: Current week summary
   - **Monthly**: Current month summary
   - **Custom**: Select date range for specific reports

4. **Manage Employees**:
   - View all employees in table
   - Delete employees if needed
   - See employee status and rates

5. **Email Settings**:
   - Configure email recipient
   - Send test emails
   - Manual report generation

## Data Storage

The system uses **browser localStorage** for data persistence:
- All data stored locally in the browser
- No external database required
- Data persists across sessions
- Each browser has separate data

**Important Notes**:
- Clearing browser data will delete all records
- Different devices/browsers have separate databases
- For production use, consider backend database integration

## Email Integration

### Current Implementation (Demo)
The current system **simulates** email functionality:
- Email content is generated and logged to console
- Scheduling is set up but uses browser timers
- Actual emails are not sent

### Production Email Setup

To enable real email sending, integrate with an email service:

#### Option 1: Backend API with SendGrid
```javascript
// Add to your Node.js backend
const sgMail = require('@sendgrid/mail');
sgMail.setApiKey(process.env.SENDGRID_API_KEY);

const msg = {
  to: 'Nitesh@bombay-palace.co.uk',
  from: 'noreply@yourdomain.com',
  subject: 'Daily Attendance Report',
  html: emailContent
};

sgMail.send(msg);
```

#### Option 2: Backend API with AWS SES
```javascript
const AWS = require('aws-sdk');
const ses = new AWS.SES({ region: 'us-east-1' });

const params = {
  Destination: { ToAddresses: ['Nitesh@bombay-palace.co.uk'] },
  Message: {
    Body: { Html: { Data: emailContent } },
    Subject: { Data: 'Daily Attendance Report' }
  },
  Source: 'noreply@yourdomain.com'
};

ses.sendEmail(params);
```

#### Option 3: Zapier/Make.com Integration
1. Create webhook in Zapier/Make
2. Send attendance data to webhook
3. Configure email template
4. Set up schedule triggers

### Email Scheduling for Production

For production email scheduling, use:

1. **Cron Jobs** (Linux server)
   ```bash
   # Daily report at midnight
   0 0 * * * node send-daily-report.js
   
   # Weekly report Sunday 11:30 PM
   30 23 * * 0 node send-weekly-report.js
   
   # Monthly report last day 11:58 PM
   58 23 28-31 * * node send-monthly-report.js
   ```

2. **Cloud Functions** (AWS Lambda, Google Cloud Functions)
   - Set up scheduled functions
   - Query database for attendance
   - Send emails via email service

3. **Task Schedulers** (Node-cron, Bull)
   ```javascript
   const cron = require('node-cron');
   
   // Daily at midnight
   cron.schedule('0 0 * * *', () => {
     sendDailyReport();
   });
   
   // Sunday at 11:30 PM
   cron.schedule('30 23 * * 0', () => {
     sendWeeklyReport();
   });
   ```

## Customization

### Changing Colors
Edit CSS variables in both HTML files:
```css
:root {
    --primary: #00d4ff;        /* Main accent color */
    --secondary: #ff3366;      /* Secondary color */
    --bg-dark: #0a0e27;        /* Background color */
    --success: #10b981;        /* Success messages */
    --warning: #f59e0b;        /* Break status */
}
```

### Changing Email Recipient
In admin dashboard:
1. Go to "Email Settings" tab
2. Update email address
3. Changes save automatically

### Adding More Employee Fields
Edit the employee object in admin.html:
```javascript
const employee = {
    id: Date.now().toString(),
    name: document.getElementById('empName').value,
    // Add new fields here
    department: document.getElementById('empDept').value,
    position: document.getElementById('empPosition').value
};
```

## Browser Compatibility

- **Chrome**: Full support (recommended)
- **Firefox**: Full support
- **Safari**: Full support (iOS 11.3+)
- **Edge**: Full support
- **Mobile**: Full PWA support on Android and iOS

## Security Considerations

### For Production Use:

1. **Authentication**: Add admin login system
2. **API Security**: Use HTTPS and API keys
3. **Data Encryption**: Encrypt sensitive data
4. **Access Control**: Role-based permissions
5. **Backup**: Regular database backups
6. **Audit Trail**: Log all admin actions

## Troubleshooting

### Clock number not recognized
- Check employee is added in admin dashboard
- Verify clock number matches exactly
- Check for leading/trailing spaces

### Data not persisting
- Check browser localStorage is enabled
- Don't use private/incognito mode
- Clear cache and try again

### PWA not installing
- Ensure HTTPS is enabled (required for PWA)
- Check manifest.json is accessible
- Use Chrome/Safari for best PWA support

### Email not sending
- Remember: Demo version simulates emails
- Check browser console for email content
- For production, integrate backend email service

## Technical Stack

- **Frontend**: HTML5, CSS3, Vanilla JavaScript
- **Storage**: localStorage API
- **PWA**: Service Workers, Web App Manifest
- **Fonts**: Google Fonts (JetBrains Mono, Urbanist)
- **Icons**: Unicode emoji (no dependencies)

## Database Schema

### Employees
```javascript
{
  id: "string",
  name: "string",
  mobile: "string",
  email: "string",
  clockNumber: "string",
  hourlyRate: number,
  status: "active" | "inactive"
}
```

### Attendance Records
```javascript
{
  employeeNumber: "string",
  employeeName: "string",
  date: "YYYY-MM-DD",
  clockIn: "ISO 8601 timestamp",
  clockOut: "ISO 8601 timestamp",
  breaks: [
    {
      start: "ISO 8601 timestamp",
      end: "ISO 8601 timestamp"
    }
  ],
  totalMinutes: number
}
```

### Current Sessions
```javascript
{
  [employeeNumber]: {
    employeeName: "string",
    clockIn: "ISO 8601 timestamp",
    breaks: [...],
    onBreak: boolean
  }
}
```

## Future Enhancements

- Export reports to Excel/PDF
- Photo capture at clock in/out
- Geolocation tracking
- Overtime calculation
- Holiday/PTO management
- Multi-language support
- Mobile app version
- Biometric authentication
- Shift scheduling
- Push notifications

## Support

For issues or questions:
1. Check troubleshooting section
2. Review browser console for errors
3. Ensure all files are present
4. Verify localStorage is enabled

## License

This is a custom-built system for employee time tracking. Modify as needed for your organization.

---

**Version**: 1.0.0  
**Last Updated**: February 2026  
**Developed for**: Bombay Palace Time Clock System
