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

- Open http://localhost:8080/admin.html
- Live password is in `cms-auth.json` so it works on every device
- Live site content (logo, images, texts, etc.) is in `cms-content.json`
- After **Save changes**, `cms-content.json` downloads — deploy it so other computers/networks see logo and media updates
- Change password under **Site Settings**, Save (downloads `cms-auth.json`), then deploy for other devices
- Customers can order via **Order Now** — the form opens WhatsApp with their details
- Edit texts (EN / AR), images, Instagram URL, WhatsApp number, video, fonts, text colors, and section visibility

Admin edits save in this browser first. Deploy `cms-content.json` (and `cms-auth.json` for password) so every device gets the same site.
