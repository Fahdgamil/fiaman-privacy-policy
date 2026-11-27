# FiAman Privacy Policy — public page

Public URL: https://fahdgamil.github.io/fiaman-privacy-policy/

Host: **GitHub Pages** (free, no credit card, no payment).
Source repo: https://github.com/Fahdgamil/fiaman-privacy-policy (public repo
containing only this page — the main FiAman repo stays private).

## Why this host
- Already authenticated as Fahdgamil via `gh`; no new account, no card.
- GitHub Pages is free indefinitely for public repos, serves over HTTPS,
  stable URL, no build credits consumed.
- Rejected: Netlify (costs 15 build credits per deploy; preserve the 120
  remaining for the licence server), Cloudflare Pages / Vercel / Render /
  GitLab Pages (no CLI auth on this VM — would need a fresh account/login
  step), Neocities (new account, less professional subdomain).

## Source of truth
`~/workspace/safety-app/privacy-policy.md` — `index.html` here is a faithful
HTML rendering of that file (same wording, English + Arabic, contact
fahdgamil077@gmail.com as written in the source). Do not edit the policy
wording here alone: update the .md first, then re-render.

## Republish
```bash
cd ~/workspace/safety-app/privacy-policy-site
# edit index.html, then:
git add index.html && git commit -m "Update privacy policy" && git push
# GitHub Pages rebuilds automatically (usually < 1 minute).
```
