# 📧 Email Notification Setup Guide

## Admission Application Email System

Your admission form now automatically sends acceptance emails to students after they submit their application!

---

## ✅ What Happens Now

When a student submits the admission form:
1. **Admission letter is generated** on the page
2. **Automatic email is sent** to the student's email address
3. **Email contains**:
   - Welcome message
   - Application ID
   - Student name
   - Admitted program
   - Issue date
   - University information

---

## 🔧 Setup Instructions (Required)

### Step 1: Create EmailJS Account (Free)

1. Go to [https://www.emailjs.com/](https://www.emailjs.com/)
2. Click **"Sign Up Free"**
3. Create your account (it's free!)

### Step 2: Create Email Service

1. After logging in, go to **Email Services**
2. Click **"Add New Service"**
3. Select your email provider (Gmail, Outlook, etc.)
4. Follow the connection steps
5. Copy your **Service ID** (e.g., `service_abc123`)

### Step 3: Create Email Template

1. Go to **Email Templates**
2. Click **"Create New Template"**
3. Use this template content:

```
Subject: 🎉 Congratulations! You've Been Accepted - {{application_id}}

Dear {{student_name}},

🎉 CONGRATULATIONS! 

We are thrilled to inform you that you have been ACCEPTED to Bugema University!

ADMISSION DETAILS:
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
Application ID: {{application_id}}
Student Name: {{student_name}}
Program: {{program}}
Issue Date: {{issue_date}}
University: {{university_name}}
Department: {{department}}
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

NEXT STEPS:
1. Download and print your admission letter from the portal
2. Prepare your original academic documents
3. Report to the admissions office within 14 days
4. Pay the required admission fees

We welcome you to Bugema University and look forward to seeing you succeed!

Best regards,
Admissions Office
Bugema University
School of Science and Technology
```

4. Save the template and copy your **Template ID** (e.g., `template_xyz789`)

### Step 4: Get Your User ID

1. Go to **Account** (click your name in top right)
2. Find your **User ID** under "API Keys"
3. Copy it (e.g., `user_abc123xyz`)

### Step 5: Update admission.html

Open `admission.html` and replace these values (around line 503):

```javascript
// Replace these 3 values with YOUR actual IDs from EmailJS:
emailjs.init("YOUR_USER_ID");  // Paste your User ID here

emailjs.send('YOUR_SERVICE_ID', 'YOUR_TEMPLATE_ID', templateParams)
//              ↑ Replace this         ↑ Replace this
```

**Example:**
```javascript
emailjs.init("user_abc123xyz");

emailjs.send('service_abc123', 'template_xyz789', templateParams)
```

---

## ✨ Features

- ✅ **Automatic email sending** after form submission
- ✅ **Professional acceptance email** with all details
- ✅ **Welcome message** for accepted students
- ✅ **Notification popup** confirming email was sent
- ✅ **Error handling** if email fails
- ✅ **Free service** (EmailJS free tier: 200 emails/month)

---

## 🎯 Testing

After setup:
1. Open `admission.html` in your browser
2. Fill out the admission form
3. Click "Submit Application"
4. Check your email inbox for the acceptance email!

---

## 📊 EmailJS Free Tier Limits

- **200 emails per month** (free)
- **Unlimited** if you upgrade ($15/month)

For most school admission periods, the free tier is sufficient!

---

## 🆘 Troubleshooting

### Email not sending?
- Check that you replaced all 3 IDs correctly
- Verify your EmailJS service is connected
- Check browser console for error messages

### Email going to spam?
- Ask recipients to check spam folder
- Add your email to their contacts

### Need more than 200 emails/month?
- Upgrade EmailJS plan at $15/month
- Or use multiple EmailJS accounts

---

## 📞 Support

For EmailJS issues: [https://help.emailjs.com/](https://help.emailjs.com/)

---

**Setup Complete!** ✅

Once you've configured the 3 IDs in `admission.html`, your admission system will automatically send acceptance emails to all applicants!
