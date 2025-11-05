# Memora - AI Knowledge Organizer

A SaaS application that allows users to upload documents, connect data sources, and chat with their own content using AI-powered semantic search.

## Features

- 🔐 **Authentication**: Clerk-powered Google sign-in
- 📄 **Document Upload**: Support for PDF, TXT, DOCX, and webpage URLs
- 🤖 **AI Chat**: Chat with your documents using GPT-4o and semantic search
- 💳 **Billing**: Stripe integration with Free, Pro (₹499/month), and Business (₹1,999/month) plans
- 📊 **Usage Tracking**: Monitor file uploads and chat usage
- 🎨 **Modern UI**: Built with Next.js 14, TailwindCSS, and shadcn/ui

## Tech Stack

- **Framework**: Next.js 14 (App Router)
- **Styling**: TailwindCSS + shadcn/ui
- **Auth**: Clerk
- **Database**: Supabase (PostgreSQL)
- **Vector Store**: Supabase Vector (pgvector)
- **File Storage**: Supabase Storage
- **AI**: OpenAI GPT-4o + text-embedding-3-small
- **Payments**: Stripe
- **Deployment**: Vercel

## Getting Started

### Prerequisites

- Node.js 18+ and npm/yarn
- Supabase account
- OpenAI API key
- Clerk account
- Stripe account

### Installation

1. Clone the repository:
```bash
git clone <your-repo-url>
cd Memora
```

2. Install dependencies:
```bash
npm install
```

3. Set up environment variables:
```bash
cp .env.example .env
```

Fill in your environment variables:
```env
# Clerk Authentication
NEXT_PUBLIC_CLERK_PUBLISHABLE_KEY=your_clerk_publishable_key
CLERK_SECRET_KEY=your_clerk_secret_key

# Supabase
NEXT_PUBLIC_SUPABASE_URL=your_supabase_url
NEXT_PUBLIC_SUPABASE_ANON_KEY=your_supabase_anon_key
SUPABASE_SERVICE_ROLE_KEY=your_supabase_service_role_key

# OpenAI
OPENAI_API_KEY=your_openai_api_key

# Stripe
NEXT_PUBLIC_STRIPE_PUBLISHABLE_KEY=your_stripe_publishable_key
STRIPE_SECRET_KEY=your_stripe_secret_key
STRIPE_WEBHOOK_SECRET=your_stripe_webhook_secret
STRIPE_PRO_PRICE_ID=your_pro_price_id
STRIPE_BUSINESS_PRICE_ID=your_business_price_id

# App URL
NEXT_PUBLIC_APP_URL=http://localhost:3000
```

4. Set up Supabase:

   - Create a new Supabase project
   - Run the SQL schema from `lib/db/schema.sql` in the Supabase SQL editor
   - Create a storage bucket named `documents` with public access
   - Enable the pgvector extension

5. Set up Clerk:

   - Create a Clerk application
   - Enable Google OAuth provider
   - Configure your redirect URLs

6. Set up Stripe:

   - Create Stripe products and prices for Pro and Business plans
   - Configure webhook endpoint: `https://your-domain.com/api/stripe/webhook`
   - Add webhook events: `checkout.session.completed`, `customer.subscription.updated`, `customer.subscription.deleted`

7. Run the development server:
```bash
npm run dev
```

Open [http://localhost:3000](http://localhost:3000) in your browser.

## Database Schema

The application uses the following main tables:

- `users`: User accounts synced with Clerk
- `documents`: Uploaded documents metadata
- `document_chunks`: Text chunks with vector embeddings
- `chats`: Chat conversations
- `messages`: Chat messages
- `subscriptions`: Stripe subscription data
- `usage`: Monthly usage tracking

## Project Structure

```
Memora/
├── app/
│   ├── (auth)/          # Auth routes (sign-in, sign-up)
│   ├── api/              # API routes
│   │   ├── upload/       # File upload handler
│   │   ├── query/        # Chat query handler
│   │   ├── stripe/       # Stripe checkout & webhooks
│   │   └── account/      # Account management
│   ├── dashboard/        # Dashboard pages
│   │   ├── page.tsx      # Main dashboard
│   │   ├── uploads/      # Uploads page
│   │   ├── chats/        # Chats page
│   │   ├── billing/      # Billing page
│   │   └── settings/     # Settings page
│   └── layout.tsx        # Root layout
├── components/
│   ├── ui/               # shadcn/ui components
│   └── dashboard/        # Dashboard-specific components
├── lib/
│   ├── db/               # Database queries & schema
│   ├── supabase/         # Supabase clients
│   ├── openai.ts         # OpenAI utilities
│   └── stripe.ts         # Stripe configuration
└── middleware.ts         # Clerk middleware
```

## Deployment

### Vercel

1. Push your code to GitHub
2. Import your repository in Vercel
3. Add all environment variables
4. Deploy

### Environment Variables for Production

Make sure to set all environment variables in your Vercel project settings.

## License

MIT

