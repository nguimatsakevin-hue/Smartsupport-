# SmartSupport — MVP starter

A responsive Next.js starter for a multilingual AI customer-support SaaS.

## Included
- Marketing homepage and €50/month pricing presentation
- Supabase email/password sign-up and sign-in
- Authenticated dashboard shell
- AI chat API route using OpenAI (server-side key)
- Editable demo business knowledge for chat testing
- Supabase SQL schema with row-level security for workspaces, knowledge, conversations and messages

## Not included / not production-ready yet
- No live payment collection or subscription enforcement
- No WhatsApp, Instagram, Facebook, Telegram or email integrations
- The current dashboard metrics and chat history are demo-only; chat history is not persisted
- No public embeddable website widget yet
- No production billing, refunds, tax handling, rate limiting, abuse controls or full compliance review

## Requirements
- Node.js 20.9 or newer
- A Supabase project
- An OpenAI API key with API billing enabled

## Run locally
1. Install Node.js 20.9+.
2. In this folder run `npm install`.
3. Copy `.env.example` to `.env.local`.
4. Add your Supabase Project URL and anon key.
5. Add your OpenAI API key to `OPENAI_API_KEY` (server-side only).
6. In Supabase SQL Editor, run `supabase/schema.sql`.
7. In Supabase Authentication settings, configure the local redirect URL `http://localhost:3000` and email confirmation settings.
8. Run `npm run dev` and open `http://localhost:3000`.

## Deploy
Deploy the repository to a Next.js-compatible host such as Vercel. Add the same environment variables in the host's project settings. Never commit `.env.local` or expose `OPENAI_API_KEY` in browser code.

## Important security and launch notes
- Configure Supabase email confirmation and production redirect URLs.
- Add rate limits and usage quotas before allowing public AI requests.
- Review the privacy policy, terms, data retention and deletion workflows for your target markets.
- Use a payment provider that explicitly supports merchant onboarding and payouts in the business owner's country. Test recurring billing, cancellations, failed renewals and refunds before launch.
- Do not advertise all channels until each official API integration has been built, approved and tested.
- The €50 price is a proposed plan, not an active checkout.
