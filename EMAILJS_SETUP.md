# EmailJS Setup Guide for Contact Form

Your contact form is now configured to send emails to `freefiretv581@gmail.com` using EmailJS. Follow these steps to complete the setup:

## Step 1: Create EmailJS Account
1. Go to [https://www.emailjs.com/](https://www.emailjs.com/)
2. Click "Sign Up" and create a free account
3. Verify your email address

## Step 2: Add Email Service
1. In your EmailJS dashboard, go to "Email Services"
2. Click "Add New Service"
3. Choose your email provider (Gmail recommended)
4. For Gmail:
   - Service ID: `gmail` (or any name you prefer)
   - Connect your Gmail account: `freefiretv581@gmail.com`
   - Follow the authentication process

## Step 3: Create Email Template
1. Go to "Email Templates" in your dashboard
2. Click "Create New Template"
3. Use this template content:

**Template ID**: `contact_form` (you can change this)

**Subject**: `New Contact Form Message from {{from_name}}`

**Content**:
```
Hello,

You have received a new message from your website contact form:

From: {{from_name}}
Email: {{from_email}}
Subject: {{subject}}

Message:
{{message}}

---
This message was sent from your website contact form.
```

4. Save the template

## Step 4: Get Your Keys
1. Go to "Account" > "General"
2. Copy your **Public Key**
3. Go to "Email Services" and copy your **Service ID**
4. Go to "Email Templates" and copy your **Template ID**

## Step 5: Update Your Website
Open your `contact.html` file and replace these placeholders:

1. Replace `YOUR_PUBLIC_KEY` with your actual Public Key
2. Replace `YOUR_SERVICE_ID` with your actual Service ID  
3. Replace `YOUR_TEMPLATE_ID` with your actual Template ID

Example:
```javascript
emailjs.init("user_1234567890abcdef"); // Your Public Key
emailjs.send('gmail', 'contact_form', templateParams) // Service ID, Template ID
```

## Step 6: Test Your Form
1. Open your `contact.html` file in a browser
2. Fill out the contact form
3. Submit it
4. Check `freefiretv581@gmail.com` for the email

## Troubleshooting
- Make sure all IDs match exactly
- Check browser console for any error messages
- Verify your EmailJS account is active
- Ensure Gmail account is properly connected

## Free Tier Limits
- EmailJS free tier allows 200 emails per month
- If you need more, consider upgrading to a paid plan

---
**Note**: Keep your Public Key secure and never share your private keys publicly.
