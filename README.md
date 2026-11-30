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
- Live password is in `cms-auth.json` (default `joynfit`) so it works on every device
- Change it under **Site Settings → Change password**, Save (downloads `cms-auth.json`), then deploy that file for other phones/computers
- Customers can order via **Order Now** — the form opens WhatsApp to `+201036595467` with their details
- Edit texts (EN / AR), images, Instagram URL, WhatsApp number, video, fonts, text colors, and section visibility
- Click **Save changes**, then refresh the public site

Most CMS edits are stored in this browser’s `localStorage`. Use **Export** / **Import** to back up or move content. The admin login password for all devices is the deployed `cms-auth.json`.
