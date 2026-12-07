# StarCare Pharmacy — Demonstration Prototype

A single static page demonstrating the customer experience proposed in Pillar S of the StarCareRx
S.T.A.R. Plan (DECA BMOR 2026-27). All patient names, prescriptions, orders, and point balances are
fictional. This is not a live pharmacy system and is not connected to any pharmacy system.

No backend, no build step, no framework. One `index.html` plus three image assets.

## Run locally

```bash
python3 -m http.server 8000 --directory .
# open http://127.0.0.1:8000
```

## Deploy

Connected to Vercel from this repository. Framework preset **Other**, no build command, no output
directory (the site is at the repository root). `vercel.json` only adds clean URLs and immutable
cache headers for `/assets`.

## Governance

This repository holds the app only. The product and brand intent, governing principles, build plan,
test cases, and acceptance checklist live in the study repo:
`https://github.com/Adityator235/decabmor` (`APP-PROTOTYPE-SPEC.md` and `docs/`). Read
`docs/CONSTITUTION.md` there before changing anything here.