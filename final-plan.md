


          
Since you already have Supabase auth and middleware set up, I'll focus on implementing the Stripe subscription integration following the recommendations in stripe-reco-theo.md. Let's first check what files we need to create or update.
        
            
toolName: view_files
            
status: success
          
            
filePath: d:/personal/stripe-nextjs-test/stripe-reco-theo.md
          
Let me continue reading the rest of the file to understand the full implementation plan.
        
            
toolName: view_files
            
status: success
          
            
filePath: d:/personal/stripe-nextjs-test/stripe-reco-theo.md
          
Let me finish reading the implementation plan to understand what we need to update in the existing project.
        
            
toolName: view_files
            
status: success
          
            
filePath: d:/personal/stripe-nextjs-test/stripe-reco-theo.md
          
Now I need to check the current project structure to understand what files already exist and what needs to be created or updated.
        
            
toolName: view_folder
            
status: success
          
d:/personal/stripe-nextjs-test
          
I need to check if there's any existing code in the project besides the documentation files.
        
            
toolName: view_files
            
status: success
          
            
filePath: d:/personal/stripe-nextjs-test/plan.md
          
Let me continue reading the plan.md file to understand what's already been planned for this project.
        
            
toolName: view_files
            
status: success
          
            
filePath: d:/personal/stripe-nextjs-test/plan.md
          
I'll continue reading the plan.md file to understand what's already been planned, then determine what needs to be updated based on the t3dotgg recommendations.
        
            
toolName: view_files
            
status: success
          
            
filePath: d:/personal/stripe-nextjs-test/plan.md
          
I'll check one more section of the plan.md file to understand what's already been planned for the API routes, then I'll provide a response on what needs to be updated based on the t3dotgg recommendations.
        
            
toolName: view_files
            
status: success
          
            
filePath: d:/personal/stripe-nextjs-test/plan.md
          
I'll check one more section of the plan.md file to understand the webhook implementation, then provide a response on what needs to be updated based on the t3dotgg recommendations.
        
            
toolName: view_files
            
status: success
          
            
filePath: d:/personal/stripe-nextjs-test/plan.md
          
I've reviewed enough of the plan.md file to understand the current implementation plan. Now I'll provide a response on what needs to be updated based on the t3dotgg recommendations.
        
            
toolName: todo_write
            
status: success
          
Todos updated: 7 items
          
# Updates Needed Based on t3dotgg's Stripe Recommendations

Since you already have Supabase auth and middleware set up, we need to focus on implementing the Stripe subscription integration following the best practices from t3dotgg's recommendations. Here are the key updates needed:

## 1. Database Schema Updates

The current schema in your plan is close to what's needed, but we should make these changes:

```sql
-- Update customers table structure to match t3dotgg's recommendations
CREATE TABLE customers (
  id UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
  user_id UUID REFERENCES auth.users(id) NOT NULL,
  stripe_customer_id TEXT NOT NULL,
  created_at TIMESTAMP WITH TIME ZONE DEFAULT NOW()
);

-- Update RLS policy for customers table
ALTER TABLE customers ENABLE ROW LEVEL SECURITY;
CREATE POLICY "Users can view their own customer record" ON customers
  FOR SELECT USING (auth.uid() = user_id);
```

The key difference is separating the `id` from the `user_id` to allow for more flexibility.

## 2. Add a Sync Function

The most important update is adding a dedicated sync function that handles all Stripe data synchronization in one place:

```typescript:lib/stripe-sync.ts
import { stripe } from './stripe';
import { supabase } from './supabase';
import { SubscriptionStatus } from './types';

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

## 3. Update Webhook Handler

Replace the current webhook handler with one that uses the sync function for all events:

```typescript:app/api/stripe/webhook/route.ts
import { NextRequest, NextResponse } from 'next/server';
import { stripe } from '@/lib/stripe';
import { syncStripeData } from '@/lib/stripe-sync';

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

## 4. Add a Sync API Route

Create a new API route for explicit syncing after checkout:

```typescript:app/api/stripe/sync/route.ts
import { NextRequest, NextResponse } from 'next/server';
import { getCustomerIdFromUserId, syncStripeData } from '@/lib/stripe-sync';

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

## 5. Update Checkout API Route

Update the checkout API route to ensure we always create/retrieve a customer before checkout:

```typescript:app/api/stripe/checkout/route.ts
import { NextRequest, NextResponse } from 'next/server';
import { stripe } from '@/lib/stripe';
import { supabase } from '@/lib/supabase';
import { getCustomerIdFromUserId } from '@/lib/stripe-sync';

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

## 6. Add a Success Page with Explicit Sync

Create a success page that explicitly syncs data after checkout:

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

## Key Differences from Your Current Plan

1. **Centralized Sync Function**: Instead of handling subscription changes in separate functions, we use a single `syncStripeData` function that handles all synchronization logic.

2. **Explicit Sync After Checkout**: We added a dedicated sync API route and call it explicitly after checkout completes.

3. **Customer Metadata**: We store the userId in the Stripe customer metadata for a more reliable link between systems.

4. **Broader Event Handling**: The webhook handler now responds to more event types, all using the same sync function.

5. **Customer Table Structure**: The customers table has been updated to have a separate primary key from the user_id for more flexibility.

## Next Steps

1. Implement the database schema changes in Supabase
2. Create the new files and update existing ones as outlined above
3. Test the integration with Stripe's test mode
4. Verify that subscriptions are properly synced after checkout and webhook events

These changes will help you avoid the "split brain" problem that t3dotgg identified, where your application and Stripe can get out of sync due to race conditions and event ordering issues.