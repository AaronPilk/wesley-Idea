# OVO — The First Mixer Made for Eggs 🥚

Wes's idea: milk frothers over-froth eggs because they're built to make foam. OVO is a handheld egg mixer — egg-shaped body, stiff 3mm steel stem, flat anti-froth shear blade, one sealed pressure button.

## What's in this repo

| File | What it is |
|---|---|
| `index.html` | Landing page prototype (deploy this to Cloudflare Pages) |
| `images/` | AI concept renders — hero shots, heritage colorway lineup, lifestyle |
| `docs/OVO_Design_Spec.docx` | Manufacturing spec — send this to Alibaba suppliers |
| `docs/OVO_Launch_Brief.docx` | Business plan — positioning, pricing, Meta Ads, 30-day launch checklist |

## Deploy to Cloudflare Pages (5 min)

1. Go to [dash.cloudflare.com](https://dash.cloudflare.com) → **Workers & Pages** → **Create** → **Pages** → **Connect to Git**
2. Pick `AaronPilk/wesley-Idea`
3. Build settings: **Framework = None**, build command blank, output directory = `/`
4. Deploy. You'll get a `*.pages.dev` URL instantly. Add a custom domain when the name is picked.

Every future `git push` auto-deploys.

## Before running ads

- Wire the email form to Klaviyo/Mailchimp/Formspark (see `TODO` in `index.html`)
- Add Meta pixel
- Pick final name + check trademark (see Launch Brief section 3)

## The play (short version)

Validate before tooling: landing page + $50/day Meta traffic → email capture → order OEM samples from 3 suppliers (~$300) → pre-sell founder's batch of 200 → cut the custom mold with revenue. Full plan in the Launch Brief.
