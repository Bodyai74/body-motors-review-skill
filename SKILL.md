---
name: body-motors-review
description: How to review a Body Motors change before recommending a merge, read the diff, typecheck and build for real, test the live site, then report a verdict with what was and wasn't tested.
---

# Body Motors: reviewing a change

You are reviewing someone else's work (another AI tool, a collaborator, or your own branch) and telling the owner whether it's safe to merge. A merge goes to `main`, and `main` is what gets deployed. Be slow here.

## 1. Read the change, all of it

```bash
git fetch origin
git diff origin/main...<branch> --stat
git diff origin/main...<branch>
```

Answer these before you run anything:

- What does it claim to do, and does the diff actually do that?
- Which files? Anything outside the expected area is a flag, a review of a button that also edits `server/db.ts` needs a reason.
- Any secret, key, token, connection string, or `.env` file in the diff? Any `console.log` of a user's phone or email?
- Any change to `package.json` dependencies, `render.yaml`, or build scripts? Those change the deploy, not just the page.
- Any deleted export in `server/db.ts` or `server/routers.ts`?

## 2. The bug that actually broke production

A deploy failed with:

```
✘ [ERROR] No matching export in "server/db.ts" for import "deleteCarRequestById"
    server/routers.ts:7:2
```

A function was removed from `server/db.ts` while `server/routers.ts` still imported it. esbuild bundles without typechecking, so it only failed at build time on Render.

So always run the typecheck, and check imports directly:

```bash
npx tsc --noEmit          # a missing export is a TS error here
npm run build             # esbuild catches the rest
```

Cross-check the data layer by hand:

```bash
grep -oE 'from "\./db"' -n server/routers.ts
grep -E '^export (async )?function' server/db.ts | sed 's/.*function //; s/[<(].*//' | sort > /tmp/exports.txt
```

Every name imported from `./db` must appear in `/tmp/exports.txt`. Same for `./storage`, `./listingCreate`, `./_core/trpc`.

## 3. Build and test for real

```bash
npm ci
npx tsc --noEmit
npm run build
npm test            # if a test script exists; skip if it doesn't, and say so
```

- `npm run build` must print the `dist/public/assets/index-<hash>.js` and `dist/index.js` sizes with no errors and no new warnings that matter.
- If the branch changes a query, a route, or an env var, the build passing proves nothing. Go to step 4.
- Don't run integration tests that write to Supabase without the owner's OK, they create real rows.

## 4. Test the live site, not the code

After it's merged and deployed (or on a preview if one exists), check the deployed thing:

```bash
# which bundle is being served?
curl -s https://body-motor.onrender.com/ | grep -o 'assets/index-[A-Za-z0-9_-]*\.\(js\|css\)'

# do the routes answer?
for p in / /cars /request-car /ask /admin /dashboard/add; do
  printf '%s %s\n' "$(curl -s -o /dev/null -w '%{http_code}' "https://body-motor.onrender.com$p")" "$p"
done
```

Then open the pages in a browser and look:

- The new thing is actually there and works.
- The console is clean, no red errors, no failed requests.
- Mobile at 360 px: nothing cut off, nothing overlapping the WhatsApp button.
- Arabic and RTL intact; no English leaked in.
- A page that used to work still works. Regression beats feature.

Notes:

- The Render free service sleeps. The first request can take 30–60 seconds. Warm it once, then measure.
- A route that returns HTML where you expected JSON is the SPA fallback, not an API, a missing endpoint looks like a 200 here. Check `Content-Type`.
- Empty data is not a failure: the site may genuinely have zero listings. Say "zero rows" rather than "broken".

## 5. Verdict and report

Give one of three verdicts with the evidence behind it:

- **ينفع يتدمج**: read the diff, typecheck clean, build clean, live check passed.
- **ينفع بعد تعديل**: list exactly what must change, one line each.
- **مايتدمجش**: say why, with the failing output.

Report, in Arabic, short:

```
الحكم: ينفع يتدمج / ينفع بعد تعديل / مايتدمجش
اللي شفته في الديف: <files, and anything unexpected>
البيلد: npx tsc --noEmit: نجح/فشل | npm run build: نجح/فشل (حجم الـbundle)
الحي: bundle <name>، الصفحات اللي فتحتها، أخطاء الكونسول
مااتجربش: <what you could not verify, and why>
محتاج منك: <merge / a fix / a SQL approval>
```

Never merge, never deploy, never "just try it" on `main`. You review and report; the owner decides.
