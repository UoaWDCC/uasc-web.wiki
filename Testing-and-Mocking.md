We may need to mock some resources in cases that we do not want to continuously make network requests (such as in the case of stripe).

## Stripe Example

https://stackoverflow.com/a/72482906
```
jest.mock('stripe', () => {
  const stripe = jest.requireActual('stripe');
  jest.spyOn(stripe.resources.Customers.prototype, 'create')
    .mockImplementation(() => (
      Promise.resolve({id: 'stripe-test-id'})
    ));
  return stripe;
})
```

## Firebase Emulators

We can use the emulator for firebase when doing jest testing, but prefer to play with staging instance if testing manually

use `yarn firebase-test "jest <file name>"` to run a test that requires firestore or firebase auth. Note that file name should be the name not a path

## Stripe Webhook

For local testing, ensure that your .env file has a `STRIPE_LOCAL` or `STRIPE_API_SECRET` key, which stores the stripe local webhook key for testing purposes.

Follow the current [link](https://docs.stripe.com/webhooks#test-webhook) for local testing.
