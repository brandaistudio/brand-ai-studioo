MANUAL DEPLOYMENT STEPS
-----------------------
1) Create a GitHub repo and push this folder (or upload files directly).
2) Import the repo into Vercel to deploy (Next.js recommended).
3) Set environment variables in Vercel:
   - N8N_WEBHOOK_URL (your n8n webhook)
   - N8N_WEBHOOK_CHAT (optional)
   - OPENAI_API_KEY (optional)
   - NEXT_PUBLIC_STRIPE_KEY, STRIPE_SECRET_KEY (for payments)
   - CLERK_PUBLISHABLE_KEY, CLERK_SECRET_KEY (for auth)
4) Implement server/API routes to forward requests to n8n (or call n8n directly from client via proxy).
5) Import n8n workflow JSON (I can provide) that generates logos, QR codes, bios, and business cards.
