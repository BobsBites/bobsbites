
# Bob's Bites - Netlify CMS ready

This package contains a Vite React starter app configured for Netlify deploy and Netlify CMS.

## Quick local run

1. Install dependencies
```
npm install
```

2. Run locally
```
npm run dev
```

## How to push to your GitHub repo

Assuming your repo is `https://github.com/BobsBites/bobsbites`:

```
git clone https://github.com/BobsBites/bobsbites.git
cd bobsbites
# copy these files into the repo folder (or replace)
# on your machine, unzip the provided package and copy contents in
git add .
git commit -m "Initial Bob's Bites site"
git push origin main
```

## Netlify setup

1. Go to https://app.netlify.com and create a new site from Git.
2. Connect your GitHub account and choose the `bobsbites` repository.
3. Set build command: `npm run build`
4. Set publish directory: `dist`
5. Deploy the site.

## Netlify CMS setup

1. In Netlify dashboard, go to Site settings > Identity and enable Identity.
2. Under Identity, enable Git Gateway (or set up GitHub OAuth).
3. Go to `https://<your-site>/admin` after deployment. Netlify CMS admin page will appear and allow content creation.

Notes:
- Replace placeholder images in `public/` with your actual images.
- Replace `logo.png` in `public/` with your provided logo file.
- For production CMS use, consider using a secure GitHub app or Netlify Identity configuration.

