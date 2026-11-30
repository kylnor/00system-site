# 00system.com

Marketing site for [00system](https://github.com/kylnor/00system).

- `site/`: the deployable static site. Plain HTML, CSS and a small inline script. No framework, no build step.
- `design-export/`: the raw Claude Design export, kept as the reference design. Not deployed.
- `brand/`: logo, favicon and OG assets copied from the 00system repo at 5c5dba6.

## Preview

```sh
python3 -m http.server -d site
```

Then open http://localhost:8000. Local preview does not apply `site/_headers`.

## Deploy

Cloudflare Pages project `00system-site`, no build command, output directory `site`.

`site/_headers` sets the security headers, including a CSP that allows the one inline
script by its SHA-256 hash. If you edit that script in `site/index.html`, recompute the
hash and update the `script-src` entry, or the copy buttons and terminal animation stop
running in production:

```sh
python3 -c "import re,hashlib,base64;s=open('site/index.html').read();b=re.search(r'<script>(.*?)</script>',s,re.S).group(1);print('sha256-'+base64.b64encode(hashlib.sha256(b.encode()).digest()).decode())"
```
