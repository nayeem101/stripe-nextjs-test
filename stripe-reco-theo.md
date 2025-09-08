


          
I'll check the GitHub repository the user shared for Stripe implementation recommendations and incorporate those best practices into our implementation.
        
            
toolName: web_search
            
status: success
          
query: GitHub t3dotgg stripe-recommendations best practices
          
# Implementing Stripe Subscriptions with Next.js 15 and Supabase

Thank you for sharing the t3dotgg/stripe-recommendations repository. After reviewing it, I'll incorporate these best practices into our implementation plan to avoid common Stripe integration pitfalls.

## Key Insights from t3dotgg's Recommendations

The main issue with Stripe integrations is the "split brain" problem <mcreference link="https://github.com/t3dotgg/stripe-recommendations" index="1">1</mcreference>:

- When a customer checks out, the "state of the purchase" is in Stripe
- You're expected to track this in your database via webhooks
- There are 258+ event types with different data structures
- Event order is not guaranteed, leading to race conditions
- It's easy to have inconsistent states (failed in Stripe but "subscribed" in your app)

The recommended solution is a `syncStripeDataToKV` function that syncs all data for a given Stripe customer to your database <mcreference link="https://github.com/t3dotgg/stripe-recommendations" index="1">1</mcreference>.

## Revised Implementation Plan

Here's how we'll implement the Stripe subscription integration following these best practices:

### 1. Project Structure

```
/
├── app/                      # Next.js App Router
│   ├── api/                  # API Routes
│   │   ├── stripe/
│   │   │   ├── checkout/route.ts    # Create checkout sessions
│   │   │   ├── webhook/route.ts     # Handle webhook events
│   │   │   ├── sync/route.ts        # Sync Stripe data
│   │   │   └── portal/route.ts      # Customer portal sessions
│   ├── success/              # Success page after checkout
│   │   └── page.tsx
│   ├── dashboard/            # Protected routes
│   │   └── page.tsx
│   ├── pricing/              # Public pricing page
│   │   └── page.tsx
│   ├── layout.tsx
│   └── page.tsx              # Home page
├── components/               # React components
│   └── subscription/         # Subscription-related components
├── lib/                      # Utility functions
│   ├── stripe.ts             # Stripe client
│   ├── supabase.ts           # Supabase client
│   └── types.ts              # TypeScript types
└── middleware.ts             # Auth middleware
```

### 2. Core Implementation Strategy

Following t3dotgg's recommended flow <mcreference link="https://github.com/t3dotgg/stripe-recommendations" index="1">1</mcreference>:

1. **Frontend**: "Subscribe" button calls a "generate-stripe-checkout" endpoint
2. **Backend**: 
   - Create/retrieve a Stripe customer
   - Store binding between Stripe's customerId and your app's userId in Supabase
   - Create a checkout session with the customer ID
3. **User**: Makes payment, subscribes, redirects back to /success
4. **Frontend**: On load, triggers a syncStripeData function
5. **Backend**: 
   - Uses userId to get Stripe customerId
   - Calls syncStripeData with customerId
6. **Frontend**: After sync succeeds, redirects user to dashboard
7. **Backend**: On all relevant webhook events, calls syncStripeData with customerId

### 3. Key Files Implementation

#### Stripe Client Setup

```typescript:lib/stripe.ts
import Stripe from 'stripe';

export const stripe = new Stripe(process.env.STRIPE_SECRET_KEY!, {
  apiVersion: '2023-10-16',
  typescript: true,
});

// Load Stripe.js on the client side
export const getStripe = async () => {
  const publishableKey = process.env.NEXT_PUBLIC_STRIPE_PUBLISHABLE_KEY!;
  const stripePromise = (await import('@stripe/stripe-js')).loadStripe(publishableKey);
  return stripePromise;
};
```

#### Supabase Client and Sync Function

```typescript:lib/supabase.ts
import { createClient } from '@supabase/supabase-js';
import { stripe } from './stripe';
import { SubscriptionStatus } from './types';

const supabaseUrl = process.env.NEXT_PUBLIC_SUPABASE_URL!;
const supabaseAnonKey = process.env.NEXT_PUBLIC_SUPABASE_ANON_KEY!;

export const supabase = createClient(supabaseUrl, supabaseAnonKey);

// Get userId from stripeCustomerId
export async function getUserIdFromCustomerId(customerId: string) {
  const { data } = await supabase
    .from('customers')
    .select('user_id')
    .eq('stripe_customer_id', customerId)
    .single();
  
  return data?.user_id;
}

// Get stripeCustomerId from userId
export async function getCustomerIdFromUserId(userId: string) {
  const { data } = await supabase
    .from('customers')
    .select('stripe_customer_id')
    .eq('user_id', userId)
    .single();
  
  return data?.stripe_customer_id;
}

// The critical sync function that keeps Stripe and Supabase in sync
export async function syncStripeData(customerId: string) {
  try {
    // Get customer to retrieve userId from metadata
    const customer = await stripe.customers.retrieve(customerId);
    if (customer.deleted) return null;
    
    // Get userId from customer metadata or from our mapping table
    let userId = (customer.metadata as any).userId;
    if (!userId) {
      userId = await getUserIdFromCustomerId(customerId);
      if (!userId) return null;
    }
    
    // Fetch latest subscription data from Stripe
    const subscriptions = await stripe.subscriptions.list({
      customer: customerId,
      limit: 1,
      status: 'all',
      expand: ['data.default_payment_method'],
    });
    
    // Format subscription data for our database
    let subscriptionData = null;
    
    if (subscriptions.data.length > 0) {
      const subscription = subscriptions.data[0];
      
      subscriptionData = {
        id: subscription.id,
        user_id: userId,
        status: subscription.status as SubscriptionStatus,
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
      await supabase
        .from('subscriptions')
        .upsert(subscriptionData);
      
      // Update user role based on subscription status
      if (subscription.status === 'active' || subscription.status === 'trialing') {
        await supabase
          .from('users')
          .update({ role: 'premium' })
          .eq('id', userId);
      } else {
        await supabase
          .from('users')
          .update({ role: 'user' })
          .eq('id', userId);
      }
    } else {
      // No subscription found, ensure user is downgraded to regular user
      await supabase
        .from('users')
        .update({ role: 'user' })
        .eq('id', userId);
    }
    
    return { userId, subscriptionData };
  } catch (error) {
    console.error('Error syncing Stripe data:', error);
    throw error;
  }
}
```

#### Checkout API Route

```typescript:app/api/stripe/checkout/route.ts
import { NextRequest, NextResponse } from 'next/server';
import { stripe } from '@/lib/stripe';
import { supabase, getCustomerIdFromUserId } from '@/lib/supabase';

export async function POST(req: NextRequest) {
  try {
    const { price_id, success_url, cancel_url, user_id } = await req.json();

    // Get or create customer - CRITICAL STEP
    let stripeCustomerId = await getCustomerIdFromUserId(user_id);

    // If no customer exists, create one
    if (!stripeCustomerId) {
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
        metadata: {
          userId: user_id // Store userId in metadata - CRITICAL
        }
      });

      stripeCustomerId = customer.id;

      // Store the customer ID mapping
      await supabase
        .from('customers')
        .insert({
          user_id: user_id,
          stripe_customer_id: stripeCustomerId
        });
    }

    // Create checkout session with the customer ID - ALWAYS include customer
    const session = await stripe.checkout.sessions.create({
      customer: stripeCustomerId,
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

#### Sync API Route

```typescript:app/api/stripe/sync/route.ts
import { NextRequest, NextResponse } from 'next/server';
import { getCustomerIdFromUserId, syncStripeData } from '@/lib/supabase';

export async function POST(req: NextRequest) {
  try {
    const { user_id } = await req.json();
    
    // Get customer ID from user ID
    const customerId = await getCustomerIdFromUserId(user_id);
    if (!customerId) {
      return NextResponse.json(
        { error: 'Customer not found' },
        { status: 404 }
      );
    }
    
    // Sync Stripe data to our database
    await syncStripeData(customerId);
    
    return NextResponse.json({ success: true });
  } catch (error: any) {
    console.error('Error syncing Stripe data:', error);
    return NextResponse.json(
      { error: error.message },
      { status: 500 }
    );
  }
}
```

#### Webhook Handler

```typescript:app/api/stripe/webhook/route.ts
import { NextRequest, NextResponse } from 'next/server';
import { stripe } from '@/lib/stripe';
import { syncStripeData } from '@/lib/supabase';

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

    // Get customer ID from the event
    let customerId: string | null = null;
    
    if (event.data.object.customer) {
      customerId = typeof event.data.object.customer === 'string' 
        ? event.data.object.customer 
        : event.data.object.customer.id;
    }
    
    if (!customerId) {
      return NextResponse.json({ received: true });
    }

    // For all relevant events, sync the data
    switch (event.type) {
      case 'customer.subscription.created':
      case 'customer.subscription.updated':
      case 'customer.subscription.deleted':
      case 'customer.subscription.paused':
      case 'customer.subscription.resumed':
      case 'customer.subscription.trial_will_end':
      case 'invoice.paid':
      case 'invoice.payment_failed':
        await syncStripeData(customerId);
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
```

#### Success Page

```typescript:app/success/page.tsx
'use client';

import { useEffect, useState } from 'react';
import { useRouter, useSearchParams } from 'next/navigation';
import { useUser } from '@/lib/hooks/useUser'; // Assume this hook gets the current user

export default function SuccessPage() {
  const router = useRouter();
  const searchParams = useSearchParams();
  const sessionId = searchParams.get('session_id');
  const { user } = useUser();
  const [syncing, setSyncing] = useState(false);
  const [error, setError] = useState<string | null>(null);

  useEffect(() => {
    if (!user || !sessionId) return;

    const syncData = async () => {
      try {
        setSyncing(true);
        
        // Call our sync endpoint
        const response = await fetch('/api/stripe/sync', {
          method: 'POST',
          headers: {
            'Content-Type': 'application/json',
          },
          body: JSON.stringify({
            user_id: user.id,
          }),
        });

        if (!response.ok) {
          const data = await response.json();
          throw new Error(data.error || 'Failed to sync subscription data');
        }

        // Redirect to dashboard after successful sync
        router.push('/dashboard');
      } catch (err: any) {
        setError(err.message);
        console.error('Error syncing data:', err);
      } finally {
        setSyncing(false);
      }
    };

    syncData();
  }, [user, sessionId, router]);

  return (
    <div className="flex flex-col items-center justify-center min-h-screen p-4">
      <h1 className="text-2xl font-bold mb-4">Thank You For Your Subscription!</h1>
      
      {syncing ? (
        <p className="text-gray-600">Finalizing your subscription...</p>
      ) : error ? (
        <div className="text-red-500">
          <p>There was an error processing your subscription: {error}</p>
          <button 
            onClick={() => router.push('/dashboard')}
            className="mt-4 px-4 py-2 bg-blue-600 text-white rounded hover:bg-blue-700"
          >
            Go to Dashboard
          </button>
        </div>
      ) : null}
    </div>
  );
}
```

### 4. Supabase Database Schema

Here's the SQL to create the necessary tables in your Supabase database:

```sql
-- Create customers table to store the mapping between Stripe customers and our users
CREATE TABLE customers (
  id UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
  user_id UUID REFERENCES auth.users(id) NOT NULL,
  stripe_customer_id TEXT NOT NULL,
  created_at TIMESTAMP WITH TIME ZONE DEFAULT NOW()
);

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
ALTER TABLE auth.users ADD COLUMN IF NOT EXISTS role TEXT DEFAULT 'user';

-- Create RLS policies
ALTER TABLE subscriptions ENABLE ROW LEVEL SECURITY;
CREATE POLICY "Users can view their own subscriptions" ON subscriptions
  FOR SELECT USING (auth.uid() = user_id);

ALTER TABLE customers ENABLE ROW LEVEL SECURITY;
CREATE POLICY "Users can view their own customer record" ON customers
  FOR SELECT USING (auth.uid() = user_id);
```

## Key Differences from Standard Implementation

The main differences from a standard Stripe implementation are:

1. **Always create/retrieve a customer before checkout** - This avoids the "ephemeral customer" problem <mcreference link="https://github.com/t3dotgg/stripe-recommendations" index="1">1</mcreference>

2. **Store userId in Stripe customer metadata** - This creates a reliable link between systems <mcreference link="https://github.com/t3dotgg/stripe-recommendations" index="1">1</mcreference>

3. **Use a syncStripeData function** - Instead of handling individual webhook events separately, sync all customer data at once to avoid race conditions <mcreference link="https://github.com/t3dotgg/stripe-recommendations" index="1">1</mcreference>

4. **Sync after successful checkout** - Don't rely solely on webhooks; explicitly sync after checkout completes <mcreference link="https://github.com/t3dotgg/stripe-recommendations" index="1">1</mcreference>

## Next Steps

1. Set up the project structure and install dependencies
2. Create the Supabase database schema
3. Implement the core API routes and sync function
4. Create the frontend components
5. Test the integration with Stripe's test mode
