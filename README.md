# AI Generation Platform

A comprehensive full-stack SaaS platform built with Next.js 13 that provides multiple AI-powered content generation tools including conversation, code generation, image creation, video synthesis, and music composition.

## Overview

This platform offers users access to cutting-edge AI services through an intuitive interface with a freemium subscription model. Free tier users receive 5 API requests, after which they can upgrade to a Pro subscription for unlimited access.

## Features

### AI Tools
- **Conversation AI** - Advanced conversational interface powered by OpenAI GPT
- **Code Generation** - AI-assisted code generation and completion
- **Image Generation** - Create images from text descriptions using OpenAI DALL-E
- **Video Generation** - Generate videos using Replicate AI models
- **Music Generation** - Create original music compositions with AI

### Platform Features
- 🎨 Modern, responsive UI with Tailwind CSS and animations
- 🔐 Secure authentication with Clerk (Email, Google, 9+ social providers)
- 💳 Stripe integration for subscription management
- 📊 Usage tracking and API rate limiting
- 💬 Integrated customer support via Crisp Chat
- 🌓 Dark/Light theme support
- 📱 Fully responsive design for all devices
- ⚡ Optimized loading states and error handling
- 🎯 Form validation with React Hook Form and Zod

## Tech Stack

### Frontend
- **Framework:** Next.js 13 (App Router)
- **Language:** TypeScript
- **Styling:** Tailwind CSS
- **UI Components:** shadcn/ui, Radix UI
- **State Management:** Zustand
- **Forms:** React Hook Form
- **Notifications:** React Hot Toast

### Backend
- **API Routes:** Next.js 13 Route Handlers
- **ORM:** Prisma
- **Database:** MySQL (PlanetScale)
- **Authentication:** Clerk
- **Payments:** Stripe

### AI Services
- **OpenAI API** - Conversation, code, and image generation
- **Replicate AI** - Music and video generation

## Prerequisites

- Node.js 18.x or higher
- npm or yarn package manager
- MySQL database (PlanetScale recommended)
- OpenAI API key
- Replicate API token
- Clerk account
- Stripe account

## Installation

### 1. Clone the repository

```bash
git clone <repository-url>
cd ai-saas-nextjs
```

### 2. Install dependencies

```bash
npm install
```

### 3. Configure environment variables

Create a `.env` file in the root directory with the following variables:

```env
# Clerk Authentication
NEXT_PUBLIC_CLERK_PUBLISHABLE_KEY=your_clerk_publishable_key
CLERK_SECRET_KEY=your_clerk_secret_key

# Clerk Routes
NEXT_PUBLIC_CLERK_SIGN_IN_URL=/sign-in
NEXT_PUBLIC_CLERK_SIGN_UP_URL=/sign-up
NEXT_PUBLIC_CLERK_AFTER_SIGN_IN_URL=/dashboard
NEXT_PUBLIC_CLERK_AFTER_SIGN_UP_URL=/dashboard

# AI Services
OPENAI_API_KEY=your_openai_api_key
REPLICATE_API_TOKEN=your_replicate_api_token

# Database
DATABASE_URL=your_database_connection_string

# Stripe
STRIPE_API_KEY=your_stripe_secret_key
STRIPE_WEBHOOK_SECRET=your_stripe_webhook_secret

# Application
NEXT_PUBLIC_APP_URL=http://localhost:3000
```

### 4. Initialize the database

```bash
npx prisma db push
npx prisma generate
```

### 5. Start the development server

```bash
npm run dev
```

The application will be available at `http://localhost:3000`

## Database Management

### Push schema changes
```bash
npx prisma db push
```

### Generate Prisma Client
```bash
npx prisma generate
```

### Open Prisma Studio (Database GUI)
```bash
npx prisma studio
```

### Reset database
```bash
npx prisma migrate reset
```

## Project Structure

```
├── app/
│   ├── (auth)/          # Authentication routes
│   ├── (dashboard)/     # Protected dashboard routes
│   ├── (landing)/       # Public landing page
│   └── api/             # API route handlers
├── components/          # Reusable React components
│   └── ui/             # shadcn/ui components
├── hooks/              # Custom React hooks
├── lib/                # Utility functions and configurations
├── prisma/             # Database schema and migrations
│   └── schema.prisma
└── public/             # Static assets
```

## Available Scripts

| Command | Description |
|---------|-------------|
| `npm run dev` | Start development server |
| `npm run build` | Build for production |
| `npm run start` | Start production server |
| `npm run lint` | Run ESLint |

## API Routes

- `/api/conversation` - OpenAI conversational AI
- `/api/code` - Code generation with OpenAI
- `/api/image` - Image generation with OpenAI DALL-E
- `/api/music` - Music generation with Replicate
- `/api/video` - Video generation with Replicate
- `/api/stripe` - Stripe subscription management
- `/api/webhook` - Stripe webhook handler

## Subscription Model

### Free Tier
- 5 API requests across all tools
- Access to all AI generation features
- Limited usage tracking

### Pro Tier
- Unlimited API requests
- Priority support
- Subscription management via Stripe Customer Portal
- Cancel anytime

## Deployment

This application can be deployed on:
- **Vercel** (Recommended for Next.js)
- **Netlify**
- **Railway**
- Any Node.js hosting platform

### Environment Configuration

Ensure all environment variables are properly configured in your deployment platform. Don't forget to:
1. Set up Stripe webhooks for your production domain
2. Update `NEXT_PUBLIC_APP_URL` to your production URL
3. Configure Clerk production keys
4. Set up production database

## Contributing

Contributions are welcome! Please follow these steps:

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

## License

This project is licensed under the MIT License.

## Support

For support and questions, please use the integrated Crisp chat or open an issue in the repository.

## Acknowledgments

- [Next.js](https://nextjs.org/)
- [OpenAI](https://openai.com/)
- [Replicate](https://replicate.com/)
- [Clerk](https://clerk.com/)
- [Stripe](https://stripe.com/)
- [shadcn/ui](https://ui.shadcn.com/)
- [Prisma](https://www.prisma.io/)
