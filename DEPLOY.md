DEPLOYMENT GUIDE (Phone-friendly)
=================================

1) Create a GitHub repo and upload all files from this package.
   - Use GitHub mobile website or GitHub app: New repository -> Upload files -> select files

2) Create a Vercel account and import the GitHub repository
   - Vercel detects Next.js and sets build command automatically.

3) Add Environment Variables in Vercel (Project Settings -> Environment Variables):
   - N8N_WEBHOOK_URL: your n8n webhook (e.g. https://hou77am.app.n8n.cloud/webhook/brand-ai/submit)
   - N8N_WEBHOOK_CHAT: optional chat webhook
   - OPENAI_API_KEY: server-side OpenAI key (optional)
   - NEXT_PUBLIC_STRIPE_KEY and STRIPE_SECRET_KEY: for payments
   - CLERK_PUBLISHABLE_KEY and CLERK_SECRET_KEY: for auth
   - SUPABASE_URL and SUPABASE_ANON_KEY: if using Supabase for storage

4) Deploy and wait for build to finish. Open the Live URL.

5) Test the Generator: go to /create and submit the form. Check your n8n executions to see incoming webhook.

6) Replace Placeholder API routes:
   - pages/api/chat.js -> forward to N8N_WEBHOOK_CHAT or implement OpenAI call
   - pages/api/proxy-to-n8n.js -> ensure N8N_WEBHOOK_URL is set and reachable

7) Optional: connect Stripe and Clerk following their docs and put keys in Vercel env.

If you want, reply 'HELP PUSH' and I'll give step-by-step commands or screenshots for pushing from Android file manager or GitHub app.
