# Publishing this repo — 3 minutes

The repository is already initialised with a commit and a remote. You only need to
create the empty repo on GitHub and push.

## Step 1 — Create the empty repo (60 sec)

Go to **https://github.com/new** and enter:

| Field | Value |
|---|---|
| Repository name | `mrjewels-google-ads-case-study` |
| Description | `26-month e-commerce Google Ads audit — ₹62.9L spend, ₹2.82Cr revenue, 4.48× ROAS. Built from 1.58M search-term rows.` |
| Visibility | **Public** |
| Add a README | **NO — leave unchecked** |
| Add .gitignore | **NO** |
| Add a license | **NO** |

Click **Create repository**. Leave the page open.

## Step 2 — Push (60 sec)

Open a terminal in this folder and run:

```bash
git push -u origin main
```

If Git asks for credentials, use your GitHub username and a
**personal access token** as the password (Settings → Developer settings →
Personal access tokens → Fine-grained tokens → `Contents: Read and write`).

Nothing else to do — the commit, the remote and the branch are already set.

## Step 3 — Turn on GitHub Pages (60 sec)

In the new repo: **Settings → Pages**

| Field | Value |
|---|---|
| Source | Deploy from a branch |
| Branch | `main` |
| Folder | **`/docs`** |

Click **Save**. The dashboard is live in 1–2 minutes at:

**https://dannygrowthmarketing.github.io/mrjewels-google-ads-case-study/**

## Step 4 — Finish the repo page (60 sec)

On the repo home page, click the ⚙ gear next to **About** (top right) and set:

- **Website:** `https://dannygrowthmarketing.github.io/mrjewels-google-ads-case-study/`
- **Topics:** `google-ads` `ppc` `performance-marketing` `ecommerce` `paid-search`
  `marketing-analytics` `case-study` `data-analysis` `roas` `performance-max`
- Tick **Use your GitHub Pages website**

Then **Settings → General → Social preview → Upload an image** and choose
`assets/hero.png`. That is the card that renders when the link is shared on
LinkedIn.

## Optional — pin it to your profile

Profile → **Customize your pins** → select this repo.
