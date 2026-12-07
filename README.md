# FINDLY — Smart Campus Lost & Found

A single-file interactive prototype for a college startup pitch: QR-tag based lost & found recovery system with a transparent Smart Match engine.

## Live demo flow

1. Open the page → click **Try the live demo**
2. **Report an item** → "I lost something" → Black wireless earbuds → Electronics → Library → **Run Smart Match** → 97% match
3. **Scan a tag** → **Simulate QR scan** → masked owner → send anonymous alert

## Deploy

This is a zero-dependency static site. No build step, no server, no internet needed.

### Vercel
- Import this repo at vercel.com → Framework preset: **Other** → Deploy. Done.
- Or CLI: `npx vercel --prod`

### GitHub
```
git init
git add .
git commit -m "FINDLY prototype"
git branch -M main
git remote add origin https://github.com/<your-username>/findly.git
git push -u origin main
```

## Files

| File | Purpose |
|---|---|
| `index.html` | The entire prototype (HTML + CSS + JS, ~83 KB, no external dependencies) |

## Notes

- All data is demo-only and lives in browser memory — nothing is uploaded or stored.
- The QR code on the sample tag is a real, scannable QR pattern (encodes a placeholder tag URL).
- Demo stats ("240+ tags", "92%") are illustrative — replace with real pilot numbers before presenting.
- Built as one HTML file so it runs offline from a pen drive as a presentation backup.
