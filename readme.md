# joelvardy.com

Having not updated this for project for over two years I decided to remove any build tools and simply serve static HTML and CSS. I also removed any analytics since I never used it for anything.

## Running this locally

```
php -S 0.0.0.0:8080 -t public
```

## Deploying

Pushing to `main` deploys via GitHub Actions, which assumes the `joelvardy-github-deploy` IAM role over OIDC. It deploys `resources/site.yml` (a no-op when unchanged), then syncs `public/` to S3 and invalidates CloudFront.

The role lives in `resources/github-deploy-role.yml`, and the OIDC provider it shares with my other sites lives in `resources/github-oidc.yml`. Both are deployed by hand, see the commands at the top of those files.

## TODO

- Prettier on everything
- Improve image quality
