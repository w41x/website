# w41x.io

Personal website of Alexander Wagner ([@w41x](https://github.com/w41x)), served via GitHub Pages at **https://w41x.io**.

Plain static HTML: no build step, no framework, no cookies, nothing loaded from other servers.

| File | Purpose |
|---|---|
| `index.html` | the whole site (DE/EN, theme switch, role tabs) |
| `impressum.html` | legal notice (§ 5 DDG) |
| `datenschutz.html` | privacy notice |
| `avatar.jpg`, `photo.jpg` | picture card (back / front) |
| `logos/` | WALX and falkOSS logos |
| `favicon.svg` | icon |
| `CNAME` | custom domain for GitHub Pages |

Run locally:

```bash
python3 -m http.server 8741
```

then open http://localhost:8741.
