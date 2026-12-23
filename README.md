# Tavant BD & Inside Sales Command Hub (Vercel + Salesforce + Outlook)

A deploy-ready starter bundle containing the frontend (`index.html`) and two secure Vercel Serverless Functions (`/api/salesforce` and `/api/outlook`).

## 1. Deploy to Vercel (2 minutes)
1. Push this folder to a free GitHub repository.
2. Import the repository at https://vercel.com/new and click **Deploy**.
3. Even before adding API keys, the app works immediately using **Outlook Web deep-links**, downloadable **`.ics` invites**, and **Salesforce Data-Loader CSV export**.

## 2. Enable Live Salesforce Sync (`/api/salesforce`)
1. In **Salesforce Setup → App Manager → New Connected App** (works in a free [Salesforce Developer Org](https://developer.salesforce.com/signup) for testing, or ask your Tavant Salesforce Admin).
2. Enable **OAuth Settings**, add `api` and `refresh_token` scopes (or enable **Client Credentials Flow**).
3. Copy `SF_INSTANCE_URL`, `SF_CLIENT_ID`, `SF_CLIENT_SECRET` (and optional `SF_REFRESH_TOKEN`) into **Vercel → Project Settings → Environment Variables**, then redeploy.

## 3. Enable Live Outlook Sending (`/api/outlook`)
1. In **Microsoft Entra ID → App Registrations → New registration**.
2. Under **API Permissions**, add Microsoft Graph **Application permission** `Mail.Send` (admin consent required) and restrict mailbox access to your rep mailbox via Exchange Application Access Policy.
3. Copy `MS_TENANT_ID`, `MS_CLIENT_ID`, `MS_CLIENT_SECRET`, and `MS_SENDER_UPN` into **Vercel → Project Settings → Environment Variables**, then redeploy.
