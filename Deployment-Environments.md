## How to deploy client

Deployment to production is done through workflows:
1. Create a [_pull request_](https://github.com/UoaWDCC/uasc-web/compare/stable...master) from `master` to `stable` and merge
2. Cron scheduled deployment of the `stable` branch every 30 minutes or dispatch of [`deploy-client-production.yml`](https://github.com/UoaWDCC/uasc-web/actions/workflows/deploy-client-production.yml)

## How to deploy back-end

You will have to dispatch [`deploy-server.production.yml`](https://github.com/UoaWDCC/uasc-web/actions/workflows/deploy-server.production.yml) manually.

## Staging

**Frontend**: https://uasc-ceebc.web.app/

**Backend**: https://wdcc-uasc-api-staging.fly.dev/

## Production

**Frontend**: https://uasc-prod.web.app/
- Available at https://uasc.co.nz

**Backend**: https://wdcc-uasc-api.fly.dev/

## Firebase

We have **two** separate firebase projects for Staging and Prod. The service account for the prod instance will **not** be shared. Contact any of the contributors for access to the *staging* service account or client sdk.