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

Steps for local testing, WIP to add to Wiki.

# ngrock testing
1. Start by [installing ngrock](https://ngrok.com/docs/getting-started/) and add the auth token provided in the dashboard. 
```
ngrok config add-authtoken <TOKEN>
```
2. Load into the dashboard and find the [Cloud Edge -> Edges](https://dashboard.ngrok.com/cloud-edge/edges) tab and create a new Edge, this is to [bypass the ngrock browser warning](https://stackoverflow.com/questions/73017353/how-to-bypass-ngrok-browser-warning/77764864#77764864).
3. In the routes section, Routes -> Request Headers and add the key: `ngrok-skip-browser-warning` and the value: `true`

**Note:** Due to free ngrock account limitations, you **cannot** save the configuration but the request headers still work. 

4. You can then start the tunel by clicking `Start a Tunnel`
5. After starting the tunnel, copy the `Copy and paste the following into your terminal.` field and change the port to the server port(you can start the UASC server by running `yarn dev-server`). 
6. Add the ngrock URL to the [stripe webhook dashboard](https://dashboard.stripe.com/test/webhooks/).
7. Easier to follow steps as below !

## Stripe webhook testing

For local testing, ensure that your .env file has a `STRIPE_LOCAL` or `STRIPE_API_SECRET` key, which stores the stripe local webhook key for testing purposes.

Follow the current [link](https://docs.stripe.com/webhooks#test-webhook) for local testing.
Make sure you have [Stripe CLI installed](https://docs.stripe.com/stripe-cli).

Initial steps to setup stripe:
```
stripe login
```

You will also need to set the `STRIPE_API_KEY` by using the Standard key secret key from the [Stripe developer dashboard](https://dashboard.stripe.com/test/apikeys). Ask for credentials from the relevant person to get access to this.

In three separate terminals:
```
yarn dev-server
```
Terminal two: After running this command, make sure you copy the secret and add it to `.env` under `STRIPE_LOCAL`
```
stripe listen --forward-to localhost:8000/webhook
```
Terminal three
```
stripe trigger checkout.session.completed --add checkout_session:metadata.type=membership --add checkout_session:client_reference_id=REFERENCE_ID_HERE
```

Testing with invalid `metadata` and `client_reference_id` will result in different HTTP error codes. 

To create a UID to test with, head to https://console.firebase.google.com/ and login.

Go into the UASC project. Build->Authentication->Add user. Enter an email and password. Copy the User ID. 

Head over to Firebase Database->Data->Click the `users` collection->Add document->Set the Document ID as the UID and add a field called "membership" set it to "guest". 
