# All Hands on Tech: Website

The official website for **All Hands on Tech**, an Ohio nonprofit that gives students in grades 9–12 technology education, career readiness, mentorship, and Christian character development.

## Files

```
index.html               the page
style.css                colors, fonts, layout
assets/logo.png          main logo (transparent background)
assets/logo-white.png    white logo for the footer
assets/mark.png          hands icon for the top bar
assets/favicon.png       browser tab icon
assets/apple-touch-icon.png
```

## Publish on GitHub Pages (free, about 5 minutes)

1. Sign in at github.com. You can create a GitHub **organization** named for the nonprofit, such as `allhandsontech`, or use a personal account.
2. Click **New repository** and name it exactly **`<account-name>.github.io`**, for example `allhandsontech.github.io`. Make it **Public**.
3. On the new repo page, click **uploading an existing file**. Drag in `index.html`, `style.css`, `README.md` and the whole `assets` folder. Then click **Commit changes**.
4. Go to **Settings → Pages**. Under "Build and deployment", choose **Deploy from a branch**, set the branch to **main** and the folder to **/ (root)**, then click **Save**.
5. After 1–2 minutes the site is live at **https://`<account-name>`.github.io**.

## Edits to make before sharing

- **Email:** the page uses `hello@allhandsontech.org` as a placeholder. Open `index.html`, find and replace it everywhere with your real email address.
- **Founder photos (optional):** add photos as `assets/taurean.jpg` and `assets/florida.jpg`. Then, in `index.html`, replace `TC` with `<img src="assets/taurean.jpg" alt="Taurean Cook">`, and do the same for `FR`.
- **Tax status:** after the IRS approves your 501(c)(3), you can update the footer line to say so and add a Donate button.

## Custom domain (optional)

If you buy a domain such as `allhandsontech.org`:

1. Go to **Settings → Pages → Custom domain**, enter the domain, and check **Enforce HTTPS**.
2. At your domain registrar, add four `A` records for `@` pointing to `185.199.108.153`, `185.199.109.153`, `185.199.110.153` and `185.199.111.153`.
3. Add a `CNAME` record for `www` pointing to `<account-name>.github.io`.
