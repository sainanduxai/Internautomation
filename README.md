# Internautomation
Internautomation description
credentials setup instructions

##  Credential Setup Instructions

This workflow does not contain any API keys, passwords, or authentication tokens.

After importing the workflow into your n8n environment, you must configure your own credentials for the automation to work properly.

Please follow the steps below.

---

### Step 1 — Import Workflow

1. Open your n8n dashboard
2. Go to **Workflows**
3. Click **Import from File**
4. Upload the provided workflow JSON file
5. Save the workflow

---

### Step 2 — Configure Google Sheets Trigger Credential

This credential allows the workflow to detect new internship form submissions.

1. Open node **“Google Sheets Trigger”**
2. Go to **Credentials** section
3. Click **Create New Credential**
4. Select **Google Sheets OAuth2 API**
5. Sign in with your Google account and allow permissions
6. Save the credential

---

###  Step 3 — Configure Google Sheets Update Credential

This credential is used to update the candidate email status in the sheet.

1. Open node **“Update Row in Sheet”**
2. Click **Credentials → Create New**
3. Select **Google Sheets OAuth2 API**
4. Connect your Google account
5. Save

---

###  Step 4 — Configure Email Sending Credential (SMTP)

This credential allows the workflow to send AI-generated email replies.

1. Open node **“Send Email”**
2. Click **Credentials → Create New**
3. Select **SMTP**
4. Enter the following details:

* Host: smtp.gmail.com
* Port: 465
* Secure: true
* User: Your Gmail address
* Password: Gmail App Password

⚠️ Note: You must use a **Gmail App Password**, not your normal Gmail password.

---

###  Step 5 — Configure AI Model Credential (OpenRouter)

This credential allows the AI agent to generate personalized recruitment emails.

1. Open node **“OpenRouter Chat Model”**
2. Click **Credentials → Create New**
3. Paste your **OpenRouter API Key**
4. Save

---

###  Step 6 — Activate and Test Workflow

1. Click **Activate Workflow**
2. Submit a test response through your Google Form
3. Verify that:

   * Candidate receives an automated email
   * EMAIL_STATUS column in Google Sheet updates

---

### ⚠️ Important Notes

* Ensure your Google Form is connected to the same Google Sheet used in the workflow
* Ensure column names in the sheet match workflow configuration
* Ensure EMAIL column is present and used for row matching
* Ensure OpenRouter API key has active usage credits

---

### 🛠 Troubleshooting

**Email not sending**

* Check SMTP credential
* Verify Gmail App Password
* Check Gmail security settings

**Sheet not updating**

* Verify matching column configuration
* Confirm correct Sheet and Tab selection

**AI response not generated**

* Check OpenRouter API key
* Ensure model access is active"
