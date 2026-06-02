# carboat.org

Landing page for carboat.org, deployed via Cloudflare Pages.

## Architecture

```
User → carboat.org → Cloudflare Edge
                          │
                          ├─► /* → Pages (this repo)
                          │
                          └─► /api/* → Tunnel → GCP Container
```

## Tech Stack

- **Hosting**: Cloudflare Pages
- **Routing**: Cloudflare Workers
- **Origin**: Cloudflare Tunnel → Google Cloud
- **Security**: Cloudflare WAF + Zero Trust

## Local Development

Simply open `index.html` in a browser, or use a local server:

```bash
# Python
python3 -m http.server 8000

# Node (if you have npx)
npx serve .
```

## Deployment

This site auto-deploys to Cloudflare Pages on push to `main`.

## Structure

```
carboat-web/
├── index.html      # Main HTML
├── styles.css      # Styles
├── main.js         # JavaScript
└── README.md       # This file
```

## License

MIT
