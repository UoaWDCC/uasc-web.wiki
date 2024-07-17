Deployment to production is done through workflows:
1. Manually running the [workflow](https://github.com/UoaWDCC/uasc-web/actions/workflows/deploy-client-production.yml) to deploy from the master branch
2. Cron scheduled deployment at `00:00 UTC` (or manual workflow run) from the stable branch [workflow](https://github.com/UoaWDCC/uasc-web/actions/workflows/deploy-client-stable.yml)

## Staging

**Frontend**: https://uasc-ceebc.web.app/

**Backend**: https://wdcc-uasc-api-staging.fly.dev/

## Production

**Frontend**: https://uasc-prod.web.app/

**Backend**: https://wdcc-uasc-api.fly.dev/

## Firebase

We have **two** separate firebase projects for Staging and Prod. The service account for the prod instance will **not** be shared. Contact any of the contributors for access to the *staging* service account or client sdk.