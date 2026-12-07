# Email Setup Instructions

The contact form on `/contact` sends submissions straight from the visitor's browser to **Formspree** (form `manrlanz`, `https://formspree.io/f/manrlanz`). No setup is needed on Vercel.

Formspree delivers each submission to the email address set on that form, and keeps a copy in the dashboard at https://formspree.io/forms.

The steps below are for **Resend**, which is only used by the `/api/contact` route. The contact page does not call that route today:

## 1. Get a Resend API Key

1. Go to https://resend.com and sign up for a free account
2. Navigate to API Keys section
3. Create a new API key
4. Copy the API key (starts with `re_`)

## 2. Add API Key to Local Development

Create a `.env.local` file in the root of the project:

```
RESEND_API_KEY=re_your_api_key_here
```

## 3. Add API Key to Vercel

1. Go to your Vercel project dashboard
2. Navigate to Settings → Environment Variables
3. Add a new variable:
   - Name: `RESEND_API_KEY`
   - Value: Your Resend API key
   - Environment: Production, Preview, and Development
4. Save and redeploy your site

## 4. Verify Domain (Optional)

For production use, you'll want to verify your domain in Resend to send from your own email address instead of `onboarding@resend.dev`.

## Testing

Send a message from `/contact`. It should show the thank-you screen and appear in the Formspree dashboard and inbox.


