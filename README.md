# Remix UI docs

This repository builds and deploys the [Remix](https://github.com/remix-run/remix) UI documentation to GitHub Pages. The UI documentation source and static-site generator live in the Remix monorepo under [`docs/ui/`](https://github.com/remix-run/remix/tree/main/docs/ui).

## Deployment

[`.github/workflows/deploy.yml`](.github/workflows/deploy.yml) checks out the Remix monorepo, prerenders the UI documentation, and deploys the generated site as a GitHub Pages artifact.

Deployments run when:

- This repository receives an `update-ui` repository dispatch from the Remix publish workflow on a release, with `client_payload.ref` set to the release tag.
- The **Deploy Remix UI docs** workflow is run manually with a required `ref` input (a Remix release tag, branch, or commit), from the Actions tab or with:

```sh
gh workflow run deploy.yml -R remix-run/remix-ui-docs -f ref=remix@<version>
```
