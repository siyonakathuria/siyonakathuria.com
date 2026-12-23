# siyonakathuria.com

Siyona's personal site. Plain HTML and CSS, hosted free on GitHub Pages. There is no build step: change a file on `main` and the live site updates within a few minutes.

## Where things are

| File | What it holds |
|---|---|
| `index.html` | All the text and links |
| `styles.css` | Colors, fonts and layout. Colors are listed at the top |
| `img/siyona.jpg` | Photo. Replace it with a file of the same name |
| `CNAME` | The domain. Leave this alone |

## Common changes

- **Turn on Calendly:** in `index.html`, find `data-calendly=""` and paste the link between the quotes. Both "Schedule a meeting" buttons switch over. Until then they open an email.
- **Add a role:** copy an `<article>` block under OTHER ROLES or MAIN ROLES.
- **Add a result to a main role:** put `<p class="result">...</p>` under the organization.

## Domains and email

- `siyonakathuria.com` is the website. `siyonak.com` redirects to it and is used for email (hi@siyonak.com).
- Both domains are registered at Porkbun.
- Do not change the `siyonak.com` MX records unless you are moving the email.
