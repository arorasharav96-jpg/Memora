# Setup Guide for Memora

This guide will walk you through setting up Memora from scratch.

## Prerequisites

- Node.js 18+ installed
- Accounts for:
  - Supabase (free tier works)
  - OpenAI (API key required)
  - Clerk (free tier works)
  - Stripe (for payments)

## Step 1: Install Dependencies

```bash
npm install
```

## Step 2: Set Up Supabase

1. Create a new project at [supabase.com](https://supabase.com)
2. Go to SQL Editor and run the schema from `lib/db/schema.sql`
3. Run the function from `lib/db/setup-functions.sql` to create the vector search function
4. Go to Storage and create a new bucket:
   - Name: `documents`
   - Public: Yes
5. Copy your project URL and anon key from Settings > API

## Step 3: Set Up Clerk

1. Create an account at [clerk.com](https://clerk.com)
2. Create a new application
3. Enable Google OAuth provider
4. Add redirect URLs:
   - Development: `http://localhost:3000`
   - Production: `https://your-domain.com`
5. Copy your publishable key and secret key

## Step 4: Set Up OpenAI

1. Get an API key from [platform.openai.com](https://platform.openai.com)
2. Make sure you have credits available

## Step 5: Set Up Stripe

1. Create an account at [stripe.com](https://stripe.com)
2. Create two products:
   - **Pro Plan**: ₹499/month
   - **Business Plan**: ₹1,999/month
3. Create prices for each product (monthly recurring)
4. Copy the price IDs
5. Set up webhook endpoint:
   - URL: `https://your-domain.com/api/stripe/webhook`
   - Events to listen for:
     - `checkout.session.completed`
     - `customer.subscription.updated`
     - `customer.subscription.deleted`
6. Copy the webhook signing secret

## Step 6: Configure Environment Variables

Create a `.env` file in the root directory:

```env
# Clerk
NEXT_PUBLIC_CLERK_PUBLISHABLE_KEY=pk_test_...
CLERK_SECRET_KEY=sk_test_...

# Supabase
NEXT_PUBLIC_SUPABASE_URL=https://your-project.supabase.co
NEXT_PUBLIC_SUPABASE_ANON_KEY=eyJhbGc...
SUPABASE_SERVICE_ROLE_KEY=eyJhbGc...

# OpenAI
OPENAI_API_KEY=sk-...

# Stripe
NEXT_PUBLIC_STRIPE_PUBLISHABLE_KEY=pk_test_...
STRIPE_SECRET_KEY=sk_test_...
STRIPE_WEBHOOK_SECRET=whsec_...
STRIPE_PRO_PRICE_ID=price_...
STRIPE_BUSINESS_PRICE_ID=price_...

# App URL
NEXT_PUBLIC_APP_URL=http://localhost:3000
```

## Step 7: Run the Development Server

```bash
npm run dev
```

Visit [http://localhost:3000](http://localhost:3000)

## Step 8: Test the Application

1. Sign in with Google
2. Upload a PDF or TXT file
3. Wait for processing (check document status)
4. Start a chat and ask questions about your document

## Troubleshooting

### Vector Search Not Working

If you get errors about the `match_document_chunks` function:
1. Go to Supabase SQL Editor
2. Run the SQL from `lib/db/setup-functions.sql`

### Embeddings Not Storing

Make sure:
- The `document_chunks` table has the `embedding` column with type `vector(1536)`
- The pgvector extension is enabled in Supabase

### File Upload Failing

Check:
- Supabase Storage bucket `documents` exists and is public
- File size limits (Supabase free tier has limits)
- File type is supported (PDF, TXT currently)

### Stripe Webhook Not Working

1. Use [Stripe CLI](https://stripe.com/docs/stripe-cli) for local testing:
   ```bash
   stripe listen --forward-to localhost:3000/api/stripe/webhook
   ```
2. Update `STRIPE_WEBHOOK_SECRET` with the webhook secret from CLI

## Production Deployment

1. Push code to GitHub
2. Connect to Vercel
3. Add all environment variables in Vercel dashboard
4. Update Clerk redirect URLs to include production domain
5. Update Stripe webhook URL to production domain
6. Deploy!

