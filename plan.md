


          
I'll implement a Stripe subscription integration for a Next.js 15 and Supabase application. This will involve setting up Stripe's embedded form, configuring webhooks, creating Next.js API routes, and using Supabase for data storage and authentication. Let me first check the project structure to understand what files I need to work with.
        
            
toolName: view_folder
            
status: failed
          
/
          
I need to check the current working directory first to understand the project structure.
        
            
toolName: view_folder
            
status: failed
          
.
          
It seems I don't have permission to list directories. Since this appears to be a new project setup, I'll create the necessary files for implementing a Stripe subscription integration in a Next.js 15 and Supabase application from scratch.
        
            
toolName: todo_write
            
status: success
          
Todos updated: 7 items
          
I'll start by setting up the project structure for a Next.js 15 application with TypeScript. Let me create the necessary files and directories for our Stripe subscription integration.
        
            
toolName: todo_write
            
status: success
          
Todos updated: 7 items
          
# Stripe Subscription Integration with Next.js 15 and Supabase

I'll implement a complete Stripe subscription integration for your Next.js 15 and Supabase application. Let me walk you through the implementation step by step.

## Project Structure

First, let's set up the project structure. Here's how we'll organize our files:

```
/
├── app/                      # Next.js App Router
│   ├── api/                  # API Routes
│   │   ├── stripe/
│   │   │   ├── checkout/route.ts    # Create checkout sessions
│   │   │   ├── webhook/route.ts     # Handle webhook events
│   │   │   └── portal/route.ts      # Customer portal sessions
│   ├── dashboard/            # Protected routes
│   │   ├── page.tsx
│   │   ├── settings/
│   │   │   └── page.tsx      # Subscription management
│   ├── pricing/              # Public pricing page
│   │   └── page.tsx
│   ├── layout.tsx
│   └── page.tsx              # Home page
├── components/               # React components
│   ├── ui/                   # UI components
│   └── subscription/         # Subscription-related components
│       ├── PricingTable.tsx
│       ├── SubscriptionForm.tsx
│       └── SubscriptionStatus.tsx
├── lib/                      # Utility functions
│   ├── stripe.ts             # Stripe client
│   ├── supabase.ts           # Supabase client
│   └── types.ts              # TypeScript types
├── middleware.ts             # Auth middleware
└── package.json
```

## 1. Setting Up Dependencies

Let's start by installing the necessary dependencies:

```bash
npm install stripe @stripe/stripe-js @stripe/react-stripe-js @supabase/supabase-js next react react-dom typescript
```

## 2. TypeScript Types

Let's create our TypeScript types for the project:

```typescript:lib/types.ts
// Subscription status types
export type SubscriptionStatus = 
  | 'trialing'
  | 'active'
  | 'canceled'
  | 'incomplete'
  | 'incomplete_expired'
  | 'past_due'
  | 'unpaid'
  | 'paused';

// Price type
export type Price = {
  id: string;
  product_id: string;
  active: boolean;
  description: string | null;
  unit_amount: number;
  currency: string;
  type: 'one_time' | 'recurring';
  interval: 'day' | 'week' | 'month' | 'year' | null;
  interval_count: number | null;
  trial_period_days: number | null;
  metadata: Record<string, string> | null;
};

// Product type
export type Product = {
  id: string;
  active: boolean;
  name: string;
  description: string | null;
  image: string | null;
  metadata: Record<string, string> | null;
  prices?: Price[];
};

// Customer type
export type Customer = {
  id: string;
  stripe_customer_id: string;
};

// Subscription type
export type Subscription = {
  id: string;
  user_id: string;
  status: SubscriptionStatus;
  metadata: Record<string, string> | null;
  price_id: string;
  quantity: number;
  cancel_at_period_end: boolean;
  created: string;
  current_period_start: string;
  current_period_end: string;
  ended_at: string | null;
  cancel_at: string | null;
  canceled_at: string | null;
  trial_start: string | null;
  trial_end: string | null;
};

// User with subscription
export type UserDetails = {
  id: string;
  email: string;
  role: 'user' | 'premium' | 'admin';
  subscription?: Subscription;
};
```

## 3. Supabase Setup

Let's set up our Supabase client and database schema:

```typescript:lib/supabase.ts
import { createClient } from '@supabase/supabase-js';
import { Database } from './database.types';

const supabaseUrl = process.env.NEXT_PUBLIC_SUPABASE_URL!;
const supabaseAnonKey = process.env.NEXT_PUBLIC_SUPABASE_ANON_KEY!;

export const supabase = createClient<Database>(supabaseUrl, supabaseAnonKey);

// Helper function to get user with subscription data
export async function getUserWithSubscription(userId: string) {
  const { data: user, error: userError } = await supabase
    .from('users')
    .select('*')
    .eq('id', userId)
    .single();

  if (userError) throw userError;

  const { data: subscription, error: subscriptionError } = await supabase
    .from('subscriptions')
    .select('*, prices(*, products(*))')
    .eq('user_id', userId)
    .in('status', ['trialing', 'active'])
    .single();

  return {
    ...user,
    subscription: subscription || null
  };
}

// Update user role based on subscription status
export async function updateUserRole(userId: string, role: 'user' | 'premium' | 'admin') {
  const { error } = await supabase
    .from('users')
    .update({ role })
    .eq('id', userId);

  if (error) throw error;
}
```

### Supabase Database Schema

Here's the SQL to create the necessary tables in your Supabase database:

```sql
-- Create products table
CREATE TABLE products (
  id TEXT PRIMARY KEY,
  active BOOLEAN,
  name TEXT,
  description TEXT,
  image TEXT,
  metadata JSONB
);

-- Create prices table with relation to products
CREATE TABLE prices (
  id TEXT PRIMARY KEY,
  product_id TEXT REFERENCES products(id),
  active BOOLEAN,
  description TEXT,
  unit_amount INTEGER,
  currency TEXT,
  type TEXT,
  interval TEXT,
  interval_count INTEGER,
  trial_period_days INTEGER,
  metadata JSONB
);

-- Create customers table
CREATE TABLE customers (
  id UUID REFERENCES auth.users(id) PRIMARY KEY,
  stripe_customer_id TEXT
);

-- Create subscriptions table
CREATE TABLE subscriptions (
  id TEXT PRIMARY KEY,
  user_id UUID REFERENCES auth.users(id) NOT NULL,
  status TEXT,
  metadata JSONB,
  price_id TEXT REFERENCES prices(id),
  quantity INTEGER,
  cancel_at_period_end BOOLEAN,
  created TIMESTAMP WITH TIME ZONE,
  current_period_start TIMESTAMP WITH TIME ZONE,
  current_period_end TIMESTAMP WITH TIME ZONE,
  ended_at TIMESTAMP WITH TIME ZONE,
  cancel_at TIMESTAMP WITH TIME ZONE,
  canceled_at TIMESTAMP WITH TIME ZONE,
  trial_start TIMESTAMP WITH TIME ZONE,
  trial_end TIMESTAMP WITH TIME ZONE
);

-- Add role column to users table (if using auth.users)
ALTER TABLE auth.users ADD COLUMN role TEXT DEFAULT 'user';

-- Create RLS policies
ALTER TABLE subscriptions ENABLE ROW LEVEL SECURITY;
CREATE POLICY "Users can view their own subscriptions" ON subscriptions
  FOR SELECT USING (auth.uid() = user_id);

ALTER TABLE customers ENABLE ROW LEVEL SECURITY;
CREATE POLICY "Users can view their own customer record" ON customers
  FOR SELECT USING (auth.uid() = id);
```

## 4. Stripe Integration

Let's set up our Stripe client:

```typescript:lib/stripe.ts
import Stripe from 'stripe';

export const stripe = new Stripe(process.env.STRIPE_SECRET_KEY!, {
  apiVersion: '2023-10-16', // Use the latest API version
  typescript: true,
});

// Load Stripe.js on the client side
export const getStripe = async () => {
  const publishableKey = process.env.NEXT_PUBLIC_STRIPE_PUBLISHABLE_KEY!;
  const stripePromise = (await import('@stripe/stripe-js')).loadStripe(publishableKey);
  return stripePromise;
};
```

## 5. API Routes for Stripe Integration

Now, let's create the API routes for handling Stripe checkout sessions and webhooks:

```typescript:app/api/stripe/checkout/route.ts
import { NextRequest, NextResponse } from 'next/server';
import { stripe } from '@/lib/stripe';
import { supabase } from '@/lib/supabase';

export async function POST(req: NextRequest) {
  try {
    const { price_id, success_url, cancel_url, user_id } = await req.json();

    // Get or create customer
    const { data: customerData } = await supabase
      .from('customers')
      .select('stripe_customer_id')
      .eq('id', user_id)
      .single();

    let stripe_customer_id = customerData?.stripe_customer_id;

    // If no customer exists, create one
    if (!stripe_customer_id) {
      const { data: userData } = await supabase
        .from('users')
        .select('email')
        .eq('id', user_id)
        .single();

      if (!userData?.email) {
        return NextResponse.json(
          { error: 'User email not found' },
          { status: 400 }
        );
      }

      const customer = await stripe.customers.create({
        email: userData.email,
        metadata: { user_id }
      });

      stripe_customer_id = customer.id;

      // Save the customer ID
      await supabase
        .from('customers')
        .insert({
          id: user_id,
          stripe_customer_id
        });
    }

    // Create checkout session
    const session = await stripe.checkout.sessions.create({
      customer: stripe_customer_id,
      line_items: [
        {
          price: price_id,
          quantity: 1,
        },
      ],
      mode: 'subscription',
      success_url: success_url,
      cancel_url: cancel_url,
      ui_mode: 'embedded',
      return_url: `${success_url}?session_id={CHECKOUT_SESSION_ID}`,
    });

    return NextResponse.json({ clientSecret: session.client_secret });
  } catch (error: any) {
    console.error('Error creating checkout session:', error);
    return NextResponse.json(
      { error: error.message },
      { status: 500 }
    );
  }
}
```

```typescript:app/api/stripe/webhook/route.ts
import { NextRequest, NextResponse } from 'next/server';
import { stripe } from '@/lib/stripe';
import { supabase } from '@/lib/supabase';
import { updateUserRole } from '@/lib/supabase';

// Disable body parsing, need raw body for Stripe webhook signature verification
export const config = {
  api: {
    bodyParser: false,
  },
};

async function buffer(readable: ReadableStream) {
  const chunks = [];
  for await (const chunk of readable) {
    chunks.push(typeof chunk === 'string' ? Buffer.from(chunk) : chunk);
  }
  return Buffer.concat(chunks);
}

export async function POST(req: NextRequest) {
  try {
    const rawBody = await buffer(req.body as ReadableStream);
    const signature = req.headers.get('stripe-signature')!;

    let event;
    try {
      event = stripe.webhooks.constructEvent(
        rawBody,
        signature,
        process.env.STRIPE_WEBHOOK_SECRET!
      );
    } catch (err: any) {
      console.error(`Webhook signature verification failed: ${err.message}`);
      return NextResponse.json(
        { error: `Webhook signature verification failed` },
        { status: 400 }
      );
    }

    // Handle the event
    switch (event.type) {
      case 'customer.subscription.created':
      case 'customer.subscription.updated':
        await handleSubscriptionChange(event.data.object);
        break;
      case 'customer.subscription.deleted':
        await handleSubscriptionDeletion(event.data.object);
        break;
      default:
        console.log(`Unhandled event type: ${event.type}`);
    }

    return NextResponse.json({ received: true });
  } catch (error: any) {
    console.error('Error handling webhook:', error);
    return NextResponse.json(
      { error: error.message },
      { status: 500 }
    );
  }
}

async function handleSubscriptionChange(subscription: any) {
  // Get customer from subscription
  const customer = await stripe.customers.retrieve(subscription.customer as string);
  const userId = (customer as any).metadata.user_id;

  if (!userId) {
    console.error('No user_id found in customer metadata');
    return;
  }

  // Format the subscription data for our database
  const subscriptionData = {
    id: subscription.id,
    user_id: userId,
    status: subscription.status,
    price_id: subscription.items.data[0].price.id,
    quantity: subscription.items.data[0].quantity,
    cancel_at_period_end: subscription.cancel_at_period_end,
    created: new Date(subscription.created * 1000).toISOString(),
    current_period_start: new Date(subscription.current_period_start * 1000).toISOString(),
    current_period_end: new Date(subscription.current_period_end * 1000).toISOString(),
    ended_at: subscription.ended_at ? new Date(subscription.ended_at * 1000).toISOString() : null,
    cancel_at: subscription.cancel_at ? new Date(subscription.cancel_at * 1000).toISOString() : null,
    canceled_at: subscription.canceled_at ? new Date(subscription.canceled_at * 1000).toISOString() : null,
    trial_start: subscription.trial_start ? new Date(subscription.trial_start * 1000).toISOString() : null,
    trial_end: subscription.trial_end ? new Date(subscription.trial_end * 1000).toISOString() : null,
    metadata: subscription.metadata
  };

  // Upsert the subscription in our database
  const { error } = await supabase
    .from('subscriptions')
    .upsert(subscriptionData);

  if (error) {
    console.error('Error upserting subscription:', error);
    return;
  }

  // Update user role based on subscription status
  if (subscription.status === 'active' || subscription.status === 'trialing') {
    await updateUserRole(userId, 'premium');
  } else {
    await updateUserRole(userId, 'user');
  }
}

async function handleSubscriptionDeletion(subscription: any) {
  // Get customer from subscription
  const customer = await stripe.customers.retrieve(subscription.customer as string);
  const userId = (customer as any).metadata.user_id;

  if (!userId) {
    console.error('No user_id found in customer metadata');
    return;
  }

  // Update the subscription in our database
  const { error } = await supabase
    .from('subscriptions')
    .update({
      status: subscription.status,
      ended_at: new Date(subscription.ended_at * 1000).toISOString(),
    })
    .eq('id', subscription.id);

  if (error) {
    console.error('Error updating subscription:', error);
    return;
  }

  // Downgrade user to regular user
  await updateUserRole(userId, 'user');
}
```

```typescript:app/api/stripe/portal/route.ts
import { NextRequest, NextResponse } from 'next/server';
import { stripe } from '@/lib/stripe';
import { supabase } from '@/lib/supabase';

export async function POST(req: NextRequest) {
  try {
    const { user_id, return_url } = await req.json();

    // Get customer
    const { data: customerData } = await supabase
      .from('customers')
      .select('stripe_customer_id')
      .eq('id', user_id)
      .single();

    if (!customerData?.stripe_customer_id) {
      return NextResponse.json(
        { error: 'Customer not found' },
        { status: 404 }
      );
    }

    // Create billing portal session
    const session = await stripe.billingPortal.sessions.create({
      customer: customerData.stripe_customer_id,
      return_url,
    });

    return NextResponse.json({ url: session.url });
  } catch (error: any) {
    console.error('Error creating portal session:', error);
    return NextResponse.json(
      { error: error.message },
      { status: 500 }
    );
  }
}
```

## 6. Frontend Components

Now, let's create the frontend components for subscription management:

```typescript:components/subscription/SubscriptionForm.tsx
'use client';

import { useState, useEffect } from 'react';
import { loadStripe } from '@stripe/stripe-js';
import {
  EmbeddedCheckoutProvider,
  EmbeddedCheckout
} from '@stripe/react-stripe-js';

// Make sure to call loadStripe outside of a component's render to avoid
// recreating the Stripe object on every render.
const stripePromise = loadStripe(process.env.NEXT_PUBLIC_STRIPE_PUBLISHABLE_KEY!);

interface SubscriptionFormProps {
  priceId: string;
  userId: string;
  successUrl: string;
  cancelUrl: string;
}

export default function SubscriptionForm({
  priceId,
  userId,
  successUrl,
  cancelUrl
}: SubscriptionFormProps) {
  const [clientSecret, setClientSecret] = useState('');
  const [loading, setLoading] = useState(true);
  const [error, setError] = useState<string | null>(null);

  useEffect(() => {
    // Create a Checkout Session as soon as the page loads
    async function createCheckoutSession() {
      try {
        setLoading(true);
        const response = await fetch('/api/stripe/checkout', {
          method: 'POST',
          headers: {
            'Content-Type': 'application/json',
          },
          body: JSON.stringify({
            price_id: priceId,
            success_url: successUrl,
            cancel_url: cancelUrl,
            user_id: userId,
          }),
        });

        const data = await response.json();
        if (!response.ok) {
          throw new Error(data.error || 'Something went wrong');
        }

        setClientSecret(data.clientSecret);
      } catch (err: any) {
        setError(err.message);
        console.error('Error creating checkout session:', err);
      } finally {
        setLoading(false);
      }
    }

    createCheckoutSession();
  }, [priceId, userId, successUrl, cancelUrl]);

  const options = { clientSecret };

  return (
    <div className="w-full max-w-md mx-auto p-4 border rounded-lg shadow-sm">
      {loading ? (
        <div className="text-center py-4">Loading checkout...</div>
      ) : error ? (
        <div className="text-red-500 py-4">{error}</div>
      ) : (
        <EmbeddedCheckoutProvider stripe={stripePromise} options={options}>
          <EmbeddedCheckout />
        </EmbeddedCheckoutProvider>
      )}
    </div>
  );
}
```

```typescript:components/subscription/PricingTable.tsx
'use client';

import { useState } from 'react';
import Link from 'next/link';
import { useRouter } from 'next/navigation';
import { Product, Price } from '@/lib/types';

interface PricingTableProps {
  products: Product[];
  userId?: string;
}

export default function PricingTable({ products, userId }: PricingTableProps) {
  const router = useRouter();
  const [selectedInterval, setSelectedInterval] = useState<'month' | 'year'>('month');

  // Filter active products with prices
  const activeProducts = products
    .filter(product => product.active && product.prices?.some(price => price.active))
    .map(product => ({
      ...product,
      prices: product.prices?.filter(
        price => price.active && price.interval === selectedInterval
      )
    }));

  const handleSelectPlan = (priceId: string) => {
    if (!userId) {
      // Redirect to sign in if not authenticated
      router.push(`/signin?redirect=/pricing&price=${priceId}`);
      return;
    }

    // Redirect to checkout page
    router.push(`/checkout?price=${priceId}`);
  };

  return (
    <div className="w-full max-w-6xl mx-auto px-4">
      {/* Interval toggle */}
      <div className="flex justify-center mb-8">
        <div className="inline-flex rounded-md shadow-sm">
          <button
            type="button"
            className={`px-4 py-2 text-sm font-medium rounded-l-md ${
              selectedInterval === 'month'
                ? 'bg-blue-600 text-white'
                : 'bg-white text-gray-700'
            }`}
            onClick={() => setSelectedInterval('month')}
          >
            Monthly
          </button>
          <button
            type="button"
            className={`px-4 py-2 text-sm font-medium rounded-r-md ${
              selectedInterval === 'year'
                ? 'bg-blue-600 text-white'
                : 'bg-white text-gray-700'
            }`}
            onClick={() => setSelectedInterval('year')}
          >
            Yearly
          </button>
        </div>
      </div>

      {/* Pricing cards */}
      <div className="grid md:grid-cols-3 gap-6">
        {activeProducts.map((product) => {
          const price = product.prices?.[0];
          if (!price) return null;

          return (
            <div key={product.id} className="border rounded-lg shadow-sm p-6">
              <h3 className="text-xl font-bold">{product.name}</h3>
              <p className="text-gray-500 mt-2">{product.description}</p>
              
              <div className="mt-4">
                <span className="text-3xl font-bold">
                  {new Intl.NumberFormat('en-US', {
                    style: 'currency',
                    currency: price.currency,
                    minimumFractionDigits: 0,
                  }).format(price.unit_amount / 100)}
                </span>
                <span className="text-gray-500">/{selectedInterval}</span>
              </div>

              <button
                onClick={() => handleSelectPlan(price.id)}
                className="mt-6 w-full bg-blue-600 text-white py-2 px-4 rounded-md hover:bg-blue-700 transition-colors"
              >
                {userId ? 'Select Plan' : 'Sign Up'}
              </button>
            </div>
          );
        })}
      </div>
    </div>
  );
}
```

```typescript:components/subscription/SubscriptionStatus.tsx
'use client';

import { useState } from 'react';
import { Subscription } from '@/lib/types';

interface SubscriptionStatusProps {
  subscription: Subscription | null;
  userId: string;
}

export default function SubscriptionStatus({ subscription, userId }: SubscriptionStatusProps) {
  const [loading, setLoading] = useState(false);
  const [error, setError] = useState<string | null>(null);

  const handleManageSubscription = async () => {
    try {
      setLoading(true);
      const response = await fetch('/api/stripe/portal', {
        method: 'POST',
        headers: {
          'Content-Type': 'application/json',
        },
        body: JSON.stringify({
          user_id: userId,
          return_url: window.location.href,
        }),
      });

      const data = await response.json();
      if (!response.ok) {
        throw new Error(data.error || 'Something went wrong');
      }

      // Redirect to Stripe Customer Portal
      window.location.href = data.url;
    } catch (err: any) {
      setError(err.message);
      console.error('Error creating portal session:', err);
    } finally {
      setLoading(false);
    }
  };

  if (!subscription) {
    return (
      <div className="p-4 border rounded-lg">
        <h3 className="text-lg font-medium">No active subscription</h3>
        <p className="text-gray-500 mt-2">You don't have an active subscription.</p>
        <a
          href="/pricing"
          className="mt-4 inline-block bg-blue-600 text-white py-2 px-4 rounded-md hover:bg-blue-700 transition-colors"
        >
          View Plans
        </a>
      </div>
    );
  }

  return (
    <div className="p-4 border rounded-lg">
      <h3 className="text-lg font-medium">Subscription Status</h3>
      
      <div className="mt-4 space-y-2">
        <div className="flex justify-between">
          <span className="text-gray-500">Status:</span>
          <span className="font-medium capitalize">{subscription.status}</span>
        </div>
        
        <div className="flex justify-between">
          <span className="text-gray-500">Current period:</span>
          <span className="font-medium">
            {new Date(subscription.current_period_start).toLocaleDateString()} to {new Date(subscription.current_period_end).toLocaleDateString()}
          </span>
        </div>
        
        {subscription.cancel_at_period_end && (
          <div className="bg-amber-50 p-3 rounded-md text-amber-800 text-sm mt-4">
            Your subscription will end on {new Date(subscription.current_period_end).toLocaleDateString()}
          </div>
        )}
      </div>

      <button
        onClick={handleManageSubscription}
        disabled={loading}
        className="mt-6 w-full bg-gray-800 text-white py-2 px-4 rounded-md hover:bg-gray-900 transition-colors disabled:opacity-50"
      >
        {loading ? 'Loading...' : 'Manage Subscription'}
      </button>
      
      {error && <p className="mt-2 text-red-500 text-sm">{error}</p>}
    </div>
  );
}
```

## 7. Auth Middleware for Protected Routes

Let's create a middleware to protect routes based on subscription status:

```typescript:middleware.ts
import { NextRequest, NextResponse } from 'next/server';
import { createMiddlewareClient } from '@supabase/auth-helpers-nextjs';

export async function middleware(req: NextRequest) {
  const res = NextResponse.next();
  const supabase = createMiddlewareClient({ req, res });

  // Check if user is authenticated
  const {
    data: { session },
  } = await supabase.auth.getSession();

  // If no session and trying to access protected routes
  if (!session && req.nextUrl.pathname.startsWith('/dashboard')) {
    const redirectUrl = req.nextUrl.clone();
    redirectUrl.pathname = '/signin';
    redirectUrl.searchParams.set('redirect', req.nextUrl.pathname);
    return NextResponse.redirect(redirectUrl);
  }

  // For premium-only routes, check subscription status
  if (session && req.nextUrl.pathname.startsWith('/dashboard/premium')) {
    // Get user with subscription
    const { data: user } = await supabase
      .from('users')
      .select('role')
      .eq('id', session.user.id)
      .single();

    // If not premium, redirect to upgrade page
    if (user?.role !== 'premium' && user?.role !== 'admin') {
      return NextResponse.redirect(new URL('/pricing', req.url));
    }
  }

  return res;
}

export const config = {
  matcher: [
    '/dashboard/:path*',
    '/pricing',
    '/checkout',
  ],
};
```

## 8. Example Pages

Let's create some example pages to demonstrate the subscription flow:

```typescript:app/pricing/page.tsx
import { supabase } from '@/lib/supabase';
import PricingTable from '@/components/subscription/PricingTable';

async function getProducts() {
  const { data: products, error } = await supabase
    .from('products')
    .select('*, prices(*)')
    .eq('active', true)
    .order('metadata->order', { ascending: true });

  if (error) {
    console.error('Error fetching products:', error);
    return [];
  }

  return products;
}

async function getUserId() {
  const { data: { session } } = await supabase.auth.getSession();
  return session?.user?.id;
}

export default async function PricingPage() {
  const [products, userId] = await Promise.all([
    getProducts(),
    getUserId()
  ]);

  return (
    <div className="py-12">
      <div className="text-center mb-12">
        <h1 className="text-3xl font-bold">Choose Your Plan</h1>
        <p className="text-gray-500 mt-2">Get started with our flexible pricing options</p>
      </div>
      
      <PricingTable products={products} userId={userId} />
    </div>
  );
}
```

```typescript:app/checkout/page.tsx
import { redirect } from 'next/navigation';
import { supabase } from '@/lib/supabase';
import SubscriptionForm from '@/components/subscription/SubscriptionForm';

interface CheckoutPageProps {
  searchParams: { price?: string };
}

async function getUserId() {
  const { data: { session } } = await supabase.auth.getSession();
  return session?.user?.id;
}

export default async function CheckoutPage({ searchParams }: CheckoutPageProps) {
  const priceId = searchParams.price;
  const userId = await getUserId();

  // Redirect if no price ID or user is not authenticated
  if (!priceId) {
    redirect('/pricing');
  }

  if (!userId) {
    redirect(`/signin?redirect=/checkout&price=${priceId}`);
  }

  // Get price details
  const { data: price } = await supabase
    .from('prices')
    .select('*, products(*)')
    .eq('id', priceId)
    .single();

  if (!price) {
    redirect('/pricing');
  }

  const successUrl = `${process.env.NEXT_PUBLIC_SITE_URL}/dashboard/settings?success=true`;
  const cancelUrl = `${process.env.NEXT_PUBLIC_SITE_URL}/pricing?canceled=true`;

  return (
    <div className="py-12">
      <div className="text-center mb-8">
        <h1 className="text-2xl font-bold">Subscribe to {price.products.name}</h1>
        <p className="text-gray-500 mt-2">{price.products.description}</p>
      </div>
      
      <SubscriptionForm
        priceId={priceId}
        userId={userId}
        successUrl={successUrl}
        cancelUrl={cancelUrl}
      />
    </div>
  );
}
```

```typescript:app/dashboard/settings/page.tsx
import { supabase, getUserWithSubscription } from '@/lib/supabase';
import SubscriptionStatus from '@/components/subscription/SubscriptionStatus';

async function getUserData() {
  const { data: { session } } = await supabase.auth.getSession();
  if (!session?.user) return null;
  
  return getUserWithSubscription(session.user.id);
}

export default async function SettingsPage() {
  const user = await getUserData();
  
  if (!user) {
    return <div>Please sign in to view this page</div>;
  }

  return (
    <div className="py-8">
      <h1 className="text-2xl font-bold mb-6">Account Settings</h1>
      
      <div className="grid md:grid-cols-2 gap-8">
        <div>
          <h2 className="text-xl font-semibold mb-4">Profile</h2>
          <div className="p-4 border rounded-lg">
            <div className="space-y-4">
              <div>
                <label className="block text-sm font-medium text-gray-700">Email</label>
                <div className="mt-1">{user.email}</div>
              </div>
              <div>
                <label className="block text-sm font-medium text-gray-700">Account Type</label>
                <div className="mt-1 capitalize">{user.role}</div>
              </div>
            </div>
          </div>
        </div>
        
        <div>
          <h2 className="text-xl font-semibold mb-4">Subscription</h2>
          <SubscriptionStatus 
            subscription={user.subscription} 
            userId={user.id} 
          />
        </div>
      </div>
    </div>
  );
}
```

## 9. Environment Variables

Make sure to set up the following environment variables in your `.env.local` file:

```
# Stripe
NEXT_PUBLIC_STRIPE_PUBLISHABLE_KEY=pk_test_your_publishable_key
STRIPE_SECRET_KEY=sk_test_your_secret_key
STRIPE_WEBHOOK_SECRET=whsec_your_webhook_secret

# Supabase
NEXT_PUBLIC_SUPABASE_URL=your_supabase_url
NEXT_PUBLIC_SUPABASE_ANON_KEY=your_supabase_anon_key

# Site URL
NEXT_PUBLIC_SITE_URL=http://localhost:3000
```

## 10. Testing the Integration

To test the integration:

1. Create products and prices in your Stripe dashboard
2. Set up a webhook endpoint using Stripe CLI or a service like ngrok
3. Test the subscription flow by going to the pricing page and selecting a plan
4. Verify that webhooks are properly updating your Supabase database
5. Test subscription management through the customer portal

## Conclusion

You now have a complete Stripe subscription integration with Next.js 15 and Supabase. This implementation includes:

- Secure payment collection with Stripe's embedded form
- Real-time subscription updates via webhooks
- Role-based access control
- TypeScript typing for improved developer experience
- Customer portal for subscription management

This setup provides a solid foundation for implementing subscription-based features in your application. You can extend it by adding more subscription tiers, implementing usage-based billing, or adding additional features based on subscription status.