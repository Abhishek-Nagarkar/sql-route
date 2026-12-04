# SQL Route: PostgreSQL for interviews

A free, static website that teaches SQL and PostgreSQL around one fictional online grocery store, Nimbu Mart. It includes 13 modules, runnable examples, practice questions with solutions, and an in-browser PostgreSQL playground powered by [PGlite](https://pglite.dev) (PostgreSQL compiled to WebAssembly).

There is no server, database or build step: every file in this folder is static.

## Files

| Path | What it is |
| --- | --- |
| `index.html` | the whole course |
| `nimbu_mart.sql` | schema and sample data (also usable with a normal PostgreSQL install) |
| `pg/` | PGlite runtime: JavaScript, `pglite.wasm`, `initdb.wasm`, `pglite.data` (about 16 MB in total) |

## Run it locally

Browsers do not allow WebAssembly modules to load from `file://`, so serve the folder:

```bash
cd site
python3 -m http.server 8000
# open http://localhost:8000
```

## Deploy it

Any static host works. Keep the folder structure as it is.

**GitHub Pages**
1. Create a public repository and upload the contents of this folder (keep the `pg/` folder).
2. In Settings → Pages, choose "Deploy from a branch", branch `main`, folder `/ (root)`.
3. Your site appears at `https://<username>.github.io/<repository>/` after a minute or two.

**Netlify**
Drag and drop this folder onto app.netlify.com/drop.

**Cloudflare Pages / Vercel**
Create a project from the repository with no build command and output directory `/`.

## Use the data on your own PostgreSQL

```bash
createdb nimbu_mart
psql -d nimbu_mart -f nimbu_mart.sql
```

## Credits

The PostgreSQL playground uses PGlite by ElectricSQL (Apache 2.0 / PostgreSQL licence). Nimbu Mart and all of its data are fictional.
