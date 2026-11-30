# beliyona.com

The landing page for every Beliyona project. One file (`index.html`) plus the logo images in `assets/`. No build step.

## Edit the projects

Open `index.html` and find the block marked **EDIT HERE** near the bottom. Each project in `PROJECTS` becomes one large section on the page, in the order listed.

- To add a project when it goes live, copy one block and change the words, the `url` and the `icon`.
- `note` is optional: a short gold-edged message under the points (used for the December party offer on HYPE). Delete it when the season ends.
- `CONTACT_EMAIL` sets the address behind the "Email Beliyona" button.

## Publish on GitHub Pages

1. Create a public repository (for example `beliyona-site`) and upload these files: `index.html`, `CNAME`, `README.md` and the `assets` folder.
2. In the repository, open **Settings → Pages**. Under **Source** choose **Deploy from a branch**, branch `main`, folder `/ (root)`, and save.
3. Under **Custom domain** check that it says `beliyona.com`, then tick **Enforce HTTPS** once it becomes available.

## DNS at your domain registrar

For the main site, add four **A** records for `@` (the bare domain):

```
185.199.108.153
185.199.109.153
185.199.110.153
185.199.111.153
```

And one **CNAME** record: `www` pointing to `chimmysmallz.github.io`.

For each project subdomain, add a **CNAME** record pointing to `chimmysmallz.github.io` (for example `hype` and `pandastudio`), then set the same custom domain in that project's own repository under **Settings → Pages → Custom domain**.

Keep your existing email (MX) records as they are. They are separate from these.
