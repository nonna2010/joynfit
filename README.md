# JoynFit

Artisan healthy desserts website — wholesome, naturally sweetened treats.

**Live site:** https://nonna2010.github.io/joynfit/

## Local preview

Open `index.html` in a browser, or serve the folder:

```bash
python3 -m http.server 8080
```

Then visit http://localhost:8080

## Admin panel

Control any website section from the content admin:

- Open https://nonna2010.github.io/joynfit/admin.html
- After a one-time GitHub token setup, **Save changes** publishes live for every visitor worldwide
- Live content: `cms-content.json`
- Live password: `cms-auth.json`

### One-time: GitHub publish token

So admin edits update the live site for everyone:

1. GitHub → **Settings → Developer settings → Personal access tokens → Fine-grained tokens**
2. Create a token for the `joynfit` repo with **Contents: Read and write**
3. Admin → **Site Settings → GitHub publish token** → paste token → **Save changes**

The token stays only in that browser’s localStorage (not in the public repo).

### Editing

- Change logo, texts, WhatsApp link, fonts, colors, sections, etc.
- Click **Save changes** → publishes to GitHub Pages (usually live in 1–2 minutes)
