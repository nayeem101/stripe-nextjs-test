


          
I need to implement subscription details display and unsubscribe functionality in the profile section. This will require creating components to show subscription information and adding a cancellation flow with user confirmation.
        
            
toolName: todo_write
            
status: success
          
Todos updated: 9 items
          
# Implementing Subscription Details and Unsubscribe Functionality

To show subscription details in the profile section and implement unsubscribe functionality with user confirmation, we need to create several components and API routes. Here's how to implement these features:

## 1. Create a Customer Portal API Route

First, let's create an API route to generate a Stripe Customer Portal session, which provides a secure way for users to manage their subscriptions:

```typescript:d:/personal/stripe-nextjs-test/app/api/stripe/portal/route.ts
import { NextRequest, NextResponse } from 'next/server';
import { stripe } from '@/lib/stripe';
import { getCustomerIdFromUserId } from '@/lib/stripe-sync';

export async function POST(req: NextRequest) {
  try {
    const { user_id, return_url } = await req.json();
    
    // Get customer ID from user ID
    const customerId = await getCustomerIdFromUserId(user_id);
    if (!customerId) {
      return NextResponse.json(
        { error: 'Customer not found' },
        { status: 404 }
      );
    }
    
    // Create a billing portal session
    const session = await stripe.billingPortal.sessions.create({
      customer: customerId,
      return_url: return_url,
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

## 2. Create a Direct Cancellation API Route

For a more integrated experience, let's also create a direct cancellation API route:

```typescript:d:/personal/stripe-nextjs-test/app/api/stripe/cancel/route.ts
import { NextRequest, NextResponse } from 'next/server';
import { stripe } from '@/lib/stripe';
import { getCustomerIdFromUserId, syncStripeData } from '@/lib/stripe-sync';
import { supabase } from '@/lib/supabase';

export async function POST(req: NextRequest) {
  try {
    const { user_id, subscription_id, cancel_immediately = false } = await req.json();
    
    // Verify the subscription belongs to the user
    const { data: subscription, error } = await supabase
      .from('subscriptions')
      .select('id')
      .eq('id', subscription_id)
      .eq('user_id', user_id)
      .single();
    
    if (error || !subscription) {
      return NextResponse.json(
        { error: 'Subscription not found or does not belong to user' },
        { status: 404 }
      );
    }
    
    // Cancel the subscription
    if (cancel_immediately) {
      // Cancel immediately
      await stripe.subscriptions.cancel(subscription_id);
    } else {
      // Cancel at period end
      await stripe.subscriptions.update(subscription_id, {
        cancel_at_period_end: true
      });
    }
    
    // Get customer ID and sync the data
    const customerId = await getCustomerIdFromUserId(user_id);
    if (customerId) {
      await syncStripeData(customerId);
    }
    
    return NextResponse.json({ success: true });
  } catch (error: any) {
    console.error('Error cancelling subscription:', error);
    return NextResponse.json(
      { error: error.message },
      { status: 500 }
    );
  }
}
```

## 3. Create a Subscription Details Component

Now, let's create a component to display subscription details:

```typescript:d:/personal/stripe-nextjs-test/components/subscription/SubscriptionDetails.tsx
'use client';

import { useState } from 'react';
import { Subscription } from '@/lib/types';
import { formatDate, formatCurrency } from '@/lib/utils';

interface SubscriptionDetailsProps {
  subscription: Subscription;
  userId: string;
  onCancelled: () => void;
}

export default function SubscriptionDetails({ 
  subscription, 
  userId,
  onCancelled 
}: SubscriptionDetailsProps) {
  const [isLoading, setIsLoading] = useState(false);
  const [showCancelModal, setShowCancelModal] = useState(false);
  const [cancelImmediately, setCancelImmediately] = useState(false);
  const [error, setError] = useState<string | null>(null);
  
  // Format the subscription status for display
  const getStatusBadge = (status: string) => {
    const statusMap: Record<string, { color: string, label: string }> = {
      active: { color: 'bg-green-100 text-green-800', label: 'Active' },
      trialing: { color: 'bg-blue-100 text-blue-800', label: 'Trial' },
      canceled: { color: 'bg-gray-100 text-gray-800', label: 'Canceled' },
      incomplete: { color: 'bg-yellow-100 text-yellow-800', label: 'Incomplete' },
      incomplete_expired: { color: 'bg-red-100 text-red-800', label: 'Expired' },
      past_due: { color: 'bg-orange-100 text-orange-800', label: 'Past Due' },
      unpaid: { color: 'bg-red-100 text-red-800', label: 'Unpaid' },
      paused: { color: 'bg-purple-100 text-purple-800', label: 'Paused' },
    };
    
    const { color, label } = statusMap[status] || { color: 'bg-gray-100 text-gray-800', label: status };
    
    return (
      <span className={`inline-flex items-center px-2.5 py-0.5 rounded-full text-xs font-medium ${color}`}>
        {label}
      </span>
    );
  };
  
  // Handle opening the Stripe Customer Portal
  const handleManageSubscription = async () => {
    try {
      setIsLoading(true);
      setError(null);
      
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
      
      if (!response.ok) {
        const data = await response.json();
        throw new Error(data.error || 'Failed to create portal session');
      }
      
      const { url } = await response.json();
      window.location.href = url;
    } catch (err: any) {
      setError(err.message);
      console.error('Error opening customer portal:', err);
    } finally {
      setIsLoading(false);
    }
  };
  
  // Handle direct cancellation
  const handleCancelSubscription = async () => {
    try {
      setIsLoading(true);
      setError(null);
      
      const response = await fetch('/api/stripe/cancel', {
        method: 'POST',
        headers: {
          'Content-Type': 'application/json',
        },
        body: JSON.stringify({
          user_id: userId,
          subscription_id: subscription.id,
          cancel_immediately: cancelImmediately,
        }),
      });
      
      if (!response.ok) {
        const data = await response.json();
        throw new Error(data.error || 'Failed to cancel subscription');
      }
      
      setShowCancelModal(false);
      onCancelled();
    } catch (err: any) {
      setError(err.message);
      console.error('Error cancelling subscription:', err);
    } finally {
      setIsLoading(false);
    }
  };
  
  return (
    <div className="bg-white rounded-lg shadow overflow-hidden">
      <div className="px-4 py-5 sm:p-6">
        <h3 className="text-lg leading-6 font-medium text-gray-900">Subscription Details</h3>
        
        {error && (
          <div className="mt-2 rounded-md bg-red-50 p-4">
            <div className="flex">
              <div className="ml-3">
                <h3 className="text-sm font-medium text-red-800">Error</h3>
                <div className="mt-2 text-sm text-red-700">
                  <p>{error}</p>
                </div>
              </div>
            </div>
          </div>
        )}
        
        <div className="mt-5 border-t border-gray-200">
          <dl className="divide-y divide-gray-200">
            <div className="py-4 sm:grid sm:grid-cols-3 sm:gap-4">
              <dt className="text-sm font-medium text-gray-500">Status</dt>
              <dd className="mt-1 text-sm text-gray-900 sm:mt-0 sm:col-span-2">
                {getStatusBadge(subscription.status)}
                {subscription.cancel_at_period_end && (
                  <span className="ml-2 text-sm text-gray-500">
                    Cancels on {formatDate(subscription.current_period_end)}
                  </span>
                )}
              </dd>
            </div>
            
            <div className="py-4 sm:grid sm:grid-cols-3 sm:gap-4">
              <dt className="text-sm font-medium text-gray-500">Plan</dt>
              <dd className="mt-1 text-sm text-gray-900 sm:mt-0 sm:col-span-2">
                {subscription.price_id}
              </dd>
            </div>
            
            <div className="py-4 sm:grid sm:grid-cols-3 sm:gap-4">
              <dt className="text-sm font-medium text-gray-500">Current period</dt>
              <dd className="mt-1 text-sm text-gray-900 sm:mt-0 sm:col-span-2">
                {formatDate(subscription.current_period_start)} - {formatDate(subscription.current_period_end)}
              </dd>
            </div>
            
            {subscription.trial_end && (
              <div className="py-4 sm:grid sm:grid-cols-3 sm:gap-4">
                <dt className="text-sm font-medium text-gray-500">Trial ends</dt>
                <dd className="mt-1 text-sm text-gray-900 sm:mt-0 sm:col-span-2">
                  {formatDate(subscription.trial_end)}
                </dd>
              </div>
            )}
          </dl>
        </div>
        
        <div className="mt-5 space-y-3 sm:flex sm:space-y-0 sm:space-x-3">
          <button
            type="button"
            onClick={handleManageSubscription}
            disabled={isLoading}
            className="w-full sm:w-auto flex justify-center py-2 px-4 border border-transparent rounded-md shadow-sm text-sm font-medium text-white bg-blue-600 hover:bg-blue-700 focus:outline-none focus:ring-2 focus:ring-offset-2 focus:ring-blue-500 disabled:opacity-50"
          >
            {isLoading ? 'Loading...' : 'Manage in Stripe Portal'}
          </button>
          
          {(subscription.status === 'active' || subscription.status === 'trialing') && !subscription.cancel_at_period_end && (
            <button
              type="button"
              onClick={() => setShowCancelModal(true)}
              disabled={isLoading}
              className="w-full sm:w-auto flex justify-center py-2 px-4 border border-gray-300 rounded-md shadow-sm text-sm font-medium text-gray-700 bg-white hover:bg-gray-50 focus:outline-none focus:ring-2 focus:ring-offset-2 focus:ring-blue-500 disabled:opacity-50"
            >
              Cancel Subscription
            </button>
          )}
        </div>
      </div>
      
      {/* Cancel Confirmation Modal */}
      {showCancelModal && (
        <div className="fixed inset-0 overflow-y-auto z-50">
          <div className="flex items-center justify-center min-h-screen pt-4 px-4 pb-20 text-center sm:block sm:p-0">
            <div className="fixed inset-0 transition-opacity" aria-hidden="true">
              <div className="absolute inset-0 bg-gray-500 opacity-75"></div>
            </div>
            
            <span className="hidden sm:inline-block sm:align-middle sm:h-screen" aria-hidden="true">&#8203;</span>
            
            <div className="inline-block align-bottom bg-white rounded-lg text-left overflow-hidden shadow-xl transform transition-all sm:my-8 sm:align-middle sm:max-w-lg sm:w-full">
              <div className="bg-white px-4 pt-5 pb-4 sm:p-6 sm:pb-4">
                <div className="sm:flex sm:items-start">
                  <div className="mx-auto flex-shrink-0 flex items-center justify-center h-12 w-12 rounded-full bg-red-100 sm:mx-0 sm:h-10 sm:w-10">
                    <svg className="h-6 w-6 text-red-600" xmlns="http://www.w3.org/2000/svg" fill="none" viewBox="0 0 24 24" stroke="currentColor">
                      <path strokeLinecap="round" strokeLinejoin="round" strokeWidth="2" d="M12 9v2m0 4h.01m-6.938 4h13.856c1.54 0 2.502-1.667 1.732-3L13.732 4c-.77-1.333-2.694-1.333-3.464 0L3.34 16c-.77 1.333.192 3 1.732 3z" />
                    </svg>
                  </div>
                  <div className="mt-3 text-center sm:mt-0 sm:ml-4 sm:text-left">
                    <h3 className="text-lg leading-6 font-medium text-gray-900">
                      Cancel Subscription
                    </h3>
                    <div className="mt-2">
                      <p className="text-sm text-gray-500">
                        Are you sure you want to cancel your subscription? This action cannot be undone.
                      </p>
                      
                      <div className="mt-4">
                        <div className="flex items-center">
                          <input
                            id="cancel-end"
                            name="cancel-option"
                            type="radio"
                            checked={!cancelImmediately}
                            onChange={() => setCancelImmediately(false)}
                            className="h-4 w-4 text-blue-600 focus:ring-blue-500 border-gray-300"
                          />
                          <label htmlFor="cancel-end" className="ml-3 block text-sm font-medium text-gray-700">
                            Cancel at end of billing period ({formatDate(subscription.current_period_end)})
                          </label>
                        </div>
                        <div className="mt-2 flex items-center">
                          <input
                            id="cancel-now"
                            name="cancel-option"
                            type="radio"
                            checked={cancelImmediately}
                            onChange={() => setCancelImmediately(true)}
                            className="h-4 w-4 text-blue-600 focus:ring-blue-500 border-gray-300"
                          />
                          <label htmlFor="cancel-now" className="ml-3 block text-sm font-medium text-gray-700">
                            Cancel immediately (no refund)
                          </label>
                        </div>
                      </div>
                    </div>
                  </div>
                </div>
              </div>
              <div className="bg-gray-50 px-4 py-3 sm:px-6 sm:flex sm:flex-row-reverse">
                <button
                  type="button"
                  onClick={handleCancelSubscription}
                  disabled={isLoading}
                  className="w-full inline-flex justify-center rounded-md border border-transparent shadow-sm px-4 py-2 bg-red-600 text-base font-medium text-white hover:bg-red-700 focus:outline-none focus:ring-2 focus:ring-offset-2 focus:ring-red-500 sm:ml-3 sm:w-auto sm:text-sm disabled:opacity-50"
                >
                  {isLoading ? 'Processing...' : 'Confirm Cancellation'}
                </button>
                <button
                  type="button"
                  onClick={() => setShowCancelModal(false)}
                  disabled={isLoading}
                  className="mt-3 w-full inline-flex justify-center rounded-md border border-gray-300 shadow-sm px-4 py-2 bg-white text-base font-medium text-gray-700 hover:bg-gray-50 focus:outline-none focus:ring-2 focus:ring-offset-2 focus:ring-blue-500 sm:mt-0 sm:ml-3 sm:w-auto sm:text-sm disabled:opacity-50"
                >
                  Cancel
                </button>
              </div>
            </div>
          </div>
        </div>
      )}
    </div>
  );
}
```

## 4. Create a Profile Subscription Section

Now, let's create a component for the profile subscription section:

```typescript:d:/personal/stripe-nextjs-test/app/profile/subscriptions/page.tsx
'use client';

import { useState, useEffect } from 'react';
import { useRouter } from 'next/navigation';
import { useUser } from '@/lib/hooks/useUser'; // Assume this hook gets the current user
import SubscriptionDetails from '@/components/subscription/SubscriptionDetails';

export default function SubscriptionsPage() {
  const router = useRouter();
  const { user, subscription, isLoading, error, mutate } = useUser();
  const [isRefreshing, setIsRefreshing] = useState(false);
  
  // Redirect if not logged in
  useEffect(() => {
    if (!isLoading && !user) {
      router.push('/login');
    }
  }, [user, isLoading, router]);
  
  // Handle refreshing subscription data
  const handleRefresh = async () => {
    try {
      setIsRefreshing(true);
      await mutate(); // Refresh user data including subscription
    } finally {
      setIsRefreshing(false);
    }
  };
  
  // Handle subscription cancellation
  const handleSubscriptionCancelled = () => {
    mutate(); // Refresh user data including subscription
  };
  
  if (isLoading) {
    return (
      <div className="flex justify-center items-center min-h-screen">
        <div className="animate-spin rounded-full h-12 w-12 border-t-2 border-b-2 border-blue-500"></div>
      </div>
    );
  }
  
  if (error) {
    return (
      <div className="max-w-4xl mx-auto px-4 py-8">
        <div className="bg-red-50 border-l-4 border-red-400 p-4">
          <div className="flex">
            <div className="flex-shrink-0">
              <svg className="h-5 w-5 text-red-400" xmlns="http://www.w3.org/2000/svg" viewBox="0 0 20 20" fill="currentColor">
                <path fillRule="evenodd" d="M10 18a8 8 0 100-16 8 8 0 000 16zM8.707 7.293a1 1 0 00-1.414 1.414L8.586 10l-1.293 1.293a1 1 0 101.414 1.414L10 11.414l1.293 1.293a1 1 0 001.414-1.414L11.414 10l1.293-1.293a1 1 0 00-1.414-1.414L10 8.586 8.707 7.293z" clipRule="evenodd" />
              </svg>
            </div>
            <div className="ml-3">
              <p className="text-sm text-red-700">
                {error.message || 'An error occurred while loading your subscription information.'}
              </p>
            </div>
          </div>
        </div>
      </div>
    );
  }
  
  return (
    <div className="max-w-4xl mx-auto px-4 py-8">
      <div className="flex justify-between items-center mb-6">
        <h1 className="text-2xl font-bold text-gray-900">Your Subscriptions</h1>
        <button
          onClick={handleRefresh}
          disabled={isRefreshing}
          className="inline-flex items-center px-4 py-2 border border-gray-300 shadow-sm text-sm font-medium rounded-md text-gray-700 bg-white hover:bg-gray-50 focus:outline-none focus:ring-2 focus:ring-offset-2 focus:ring-blue-500 disabled:opacity-50"
        >
          {isRefreshing ? (
            <>
              <svg className="animate-spin -ml-1 mr-2 h-4 w-4 text-gray-700" xmlns="http://www.w3.org/2000/svg" fill="none" viewBox="0 0 24 24">
                <circle className="opacity-25" cx="12" cy="12" r="10" stroke="currentColor" strokeWidth="4"></circle>
                <path className="opacity-75" fill="currentColor" d="M4 12a8 8 0 018-8V0C5.373 0 0 5.373 0 12h4zm2 5.291A7.962 7.962 0 014 12H0c0 3.042 1.135 5.824 3 7.938l3-2.647z"></path>
              </svg>
              Refreshing...
            </>
          ) : 'Refresh'}
        </button>
      </div>
      
      {subscription ? (
        <SubscriptionDetails 
          subscription={subscription} 
          userId={user.id} 
          onCancelled={handleSubscriptionCancelled} 
        />
      ) : (
        <div className="bg-white rounded-lg shadow overflow-hidden">
          <div className="px-4 py-5 sm:p-6">
            <h3 className="text-lg leading-6 font-medium text-gray-900">No active subscription</h3>
            <div className="mt-2 max-w-xl text-sm text-gray-500">
              <p>You don't have an active subscription. Subscribe to access premium features.</p>
            </div>
            <div className="mt-5">
              <button
                type="button"
                onClick={() => router.push('/pricing')}
                className="inline-flex items-center px-4 py-2 border border-transparent shadow-sm text-sm font-medium rounded-md text-white bg-blue-600 hover:bg-blue-700 focus:outline-none focus:ring-2 focus:ring-offset-2 focus:ring-blue-500"
              >
                View Pricing Plans
              </button>
            </div>
          </div>
        </div>
      )}
    </div>
  );
}
```

## 5. Create Utility Functions

Let's add some utility functions for formatting dates and currency:

```typescript:d:/personal/stripe-nextjs-test/lib/utils.ts
// Format date to a readable string
export function formatDate(dateString: string | null): string {
  if (!dateString) return 'N/A';
  
  const date = new Date(dateString);
  return new Intl.DateTimeFormat('en-US', {
    year: 'numeric',
    month: 'short',
    day: 'numeric',
  }).format(date);
}

// Format currency
export function formatCurrency(amount: number, currency: string = 'USD'): string {
  return new Intl.NumberFormat('en-US', {
    style: 'currency',
    currency,
    minimumFractionDigits: 2,
  }).format(amount / 100); // Stripe amounts are in cents
}
```

## 6. Update User Hook

Make sure your user hook fetches subscription data:

```typescript:d:/personal/stripe-nextjs-test/lib/hooks/useUser.ts
import { useState, useEffect } from 'react';
import { supabase } from '@/lib/supabase';
import { UserDetails, Subscription } from '@/lib/types';

export function useUser() {
  const [user, setUser] = useState<UserDetails | null>(null);
  const [subscription, setSubscription] = useState<Subscription | null>(null);
  const [isLoading, setIsLoading] = useState(true);
  const [error, setError] = useState<Error | null>(null);

  async function fetchUserData() {
    try {
      setIsLoading(true);
      setError(null);
      
      // Get the current user
      const { data: { session } } = await supabase.auth.getSession();
      
      if (!session?.user) {
        setUser(null);
        setSubscription(null);
        return;
      }
      
      // Get user details
      const { data: userData, error: userError } = await supabase
        .from('users')
        .select('*')
        .eq('id', session.user.id)
        .single();
      
      if (userError) throw userError;
      
      // Get subscription details
      const { data: subscriptionData, error: subscriptionError } = await supabase
        .from('subscriptions')
        .select('*')
        .eq('user_id', session.user.id)
        .in('status', ['trialing', 'active'])
        .order('created', { ascending: false })
        .limit(1)
        .single();
      
      // It's okay if there's no subscription
      if (subscriptionError && subscriptionError.code !== 'PGRST116') {
        throw subscriptionError;
      }
      
      setUser(userData as UserDetails);
      setSubscription(subscriptionData as Subscription | null);
    } catch (err: any) {
      console.error('Error fetching user data:', err);
      setError(err);
    } finally {
      setIsLoading(false);
    }
  }

  useEffect(() => {
    fetchUserData();
    
    // Set up auth state change listener
    const { data: authListener } = supabase.auth.onAuthStateChange(() => {
      fetchUserData();
    });
    
    return () => {
      authListener.subscription.unsubscribe();
    };
  }, []);

  return {
    user,
    subscription,
    isLoading,
    error,
    mutate: fetchUserData
  };
}
```

## Integration with Existing Project

Since you already have Supabase auth and middleware set up, you'll need to:

1. Create the database schema for subscriptions if you haven't already
2. Implement the Stripe API integration for checkout sessions
3. Set up the webhook handler for Stripe events
4. Add these new components to your existing profile section

The components and API routes provided above will give users the ability to:

1. View their current subscription details
2. Cancel their subscription with confirmation (either immediately or at the end of the billing period)
3. Manage their subscription through the Stripe Customer Portal

This implementation follows the best practices from t3dotgg's recommendations, particularly using the sync function to ensure data consistency between Stripe and your database.