# TraderPsychology.xyz
A premium editorial website for TraderPsychology.xyz about trading psychology and discipline.

## Run locally

From the repository root, start a static server:

```sh
python3 -m http.server 8000
```

Then open http://localhost:8000.

## Deployment

This is a static HTML site; it has no framework, package manifest, or build step. Pushing to `main` runs `.github/workflows/deploy.yml`, which validates the site and publishes the repository root to GitHub Pages.

The published root includes `CNAME`, which must contain only `traderpsychology.xyz`.

## Namecheap DNS

Configure these records for GitHub Pages (TTL: Automatic):

| Type | Host | Value |
| --- | --- | --- |
| A | @ | 185.199.108.153 |
| A | @ | 185.199.109.153 |
| A | @ | 185.199.110.153 |
| A | @ | 185.199.111.153 |
| CNAME | www | gettraderpsychology-alt.github.io |
