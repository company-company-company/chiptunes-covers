# Chiptunes Full-Catalog WebP Cover Pack

Self-contained, zero-API-key compressed WebP box art pack for Chiptunes across all 5 box-art consoles (5721 covers, 557.38 MB total, max 1024px, native aspect ratio preserved).

## Breakdown

- `gb/`: 1355 covers (125.21 MB)
- `nes/`: 1854 covers (193.69 MB)
- `sid/`: 1346 covers (118.91 MB)
- `sms/`: 507 covers (51.97 MB)
- `gen/`: 659 covers (67.6 MB)

## Deploying to Cloudflare R2

```bash
rclone sync ml/data/covers-pack r2:chiptunes-covers --transfers 32 --checkers 32 --header-upload "Cache-Control: public, max-age=31536000, immutable"
```

Then set `COVERS_BASE_URL=https://covers.chiptunes.app` in the server or Worker.

## Mirroring to a GitHub Repository

```bash
cd ml/data/covers-pack
git init && git add . && git commit -m "Initial WebP cover pack"
git remote add origin <your-repo-url>
git push -u origin main
```

Then point `COVERS_BASE_URL=https://cdn.jsdelivr.net/gh/<owner>/<repo>@main` (or raw GitHub URL).

---

Built by [CompanyCompanyCompany](https://companycompany.company) (`* not an actual company`) · [Discord](https://discord.companycompany.company) · [X (@notarealco)](https://x.com/notarealco)
