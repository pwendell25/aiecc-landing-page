# How to Update ai-careercoaching.com

A step-by-step guide for anyone on the team who updates the landing page. It matches how the
site is actually built and deployed today. It contains no passwords or keys; you sign in with
your own accounts.

## 1. What the site is

| Item | Value |
| --- | --- |
| Live site | https://ai-careercoaching.com/ (Firebase default URL: https://aiecc-landing-page.web.app) |
| GitHub repository | https://github.com/pwendell25/aiecc-landing-page (main branch: `master`) |
| Project folder (Paul's PC) | `D:\Antigravity\AIECC - Landing Page\aiecc-landing` |
| Framework | Next.js 16 (App Router) with React 19, TypeScript, Tailwind CSS 4 |
| Output | Static export (`next.config.ts` sets `output: "export"`); the build writes plain HTML to `out/` |
| Hosting | Firebase Hosting, project `aiecc-landing-page`, serves the `out/` folder (`firebase.json`) |
| Other Firebase parts | Firestore, Cloud Functions (`functions/`) and Auth power the `/admin` mailer. Landing-page updates never touch them. |

You need: Node.js 22, Git, and the Firebase CLI (`npm install -g firebase-tools`, then
`firebase login` with an account that has access to the `aiecc-landing-page` project).

## 2. Where the content lives

Almost all wording is in one file: **`constants/data.ts`**.

| What you want to change | Where |
| --- | --- |
| Discovery call booking link (used by every "Book a Discovery Call" button) | `DISCOVERY_CALL_URL` in `constants/data.ts` |
| Guarantee sentence (word for word, used in the closing section, footer) | `GUARANTEE` in `constants/data.ts` |
| Typical timeframe line | `TYPICAL_DURATION` in `constants/data.ts` |
| Program price | `PROGRAM_PRICE` in `constants/data.ts` |
| Stats, proof points, Randall's credentials, program steps, FAQ, testimonials, logos, videos | Named lists in `constants/data.ts` (`stats`, `heroProof`, `aboutBullets`, `processSteps`, `faqs`, `testimonialWall`, `companies`, `videos`) |
| Hero headline and paragraph | `components/sections/HeroSection.tsx` |
| Closing call-to-action section | `components/sections/CtaSection.tsx` |
| Program section heading, intro paragraph and price line | `components/sections/ProcessSection.tsx` |
| Top navigation | `components/layout/Navbar.tsx` |
| Footer | `components/layout/Footer.tsx` |
| Google search description (SEO) | `metadata` in `app/layout.tsx` |
| Section order | `app/page.tsx` |

Rules that protect the page:
- Never paraphrase the guarantee. Change `GUARANTEE` only when Randall changes the offer.
- Do not reword testimonials. They are copied verbatim from testimonial.to.
- If `DISCOVERY_CALL_URL` is empty, `npm run build` stops with an error on purpose, so a page
  with no real booking link can't be deployed.

## 3. Make a change safely

```powershell
cd "D:\Antigravity\AIECC - Landing Page\aiecc-landing"
git checkout master
git pull
git checkout -b update/short-description
```

Edit the files listed above in any editor (VS Code is fine). Save.

## 4. Preview locally

```powershell
npm install        # first time only, or after package.json changes
npm run dev
```

Open http://localhost:3000. The page reloads as you save. Check:
- Desktop width, and a phone width (Chrome DevTools > device toolbar > 375 px).
- Every "Book a Discovery Call" button opens the booking page.
- FAQ items open and close; "Show all 32 testimonials" expands and collapses; logos and the
  three videos appear.
- No red errors in the browser console (F12 > Console).

Stop the server with `Ctrl+C`.

## 5. Test before deploying

```powershell
npm run lint
npx tsc --noEmit
npm run build
```

All three must finish without errors. `npm run build` refreshes the `out/` folder that gets
deployed. To see exactly what will ship, review the diff:

```powershell
git status
git diff
```

Only the files you meant to change should appear. (`next-env.d.ts` sometimes changes during a
build; undo it with `git checkout -- next-env.d.ts`.)

## 6. Get approval

Nothing goes live without Randall's review. Send him the local screenshots or walk him through
the preview, and record his approval in Todoist.

## 7. Commit and deploy

```powershell
git add <the files you changed>
git commit -m "feat: short description of the change"
git checkout master
git merge update/short-description
git push origin master

npm run build
firebase deploy --only hosting
```

Use `--only hosting`. A plain `firebase deploy` would also redeploy Functions and Firestore
rules, which a content update must never touch.

The deploy updates `.firebase/hosting.*.cache`. Commit that file separately, the same way past
deploys did:

```powershell
git add .firebase
git commit -m "chore: update hosting deploy cache"
git push origin master
```

## 8. Verify the live site

1. Open https://ai-careercoaching.com/ in a private window (to skip the browser cache) and
   hard-refresh with `Ctrl+F5`.
2. Repeat the checks from step 4 on desktop and phone.
3. Confirm the search description: right-click > View page source and check
   `<meta name="description">`. There should be **no** `<meta name="robots" content="noindex">`.
4. Click every "Book a Discovery Call" button once to confirm it opens the right booking page.

### Confirm which version is live

A change is only live once `firebase deploy --only hosting` has run from this project. Running
it locally, pushing a branch, or building a separate prototype does not change the website. To
check what the public site is serving:

```powershell
firebase hosting:channel:list
curl.exe -sI https://ai-careercoaching.com/
```

The `live` channel's "Last Release Time" and the `Last-Modified` header show when the last deploy
happened. If they are older than your change, your change has not been deployed. Then compare
with `git log --oneline -5` on `master` to see which commit that release was built from.

## 9. Roll back if something breaks

Fastest (no code needed):
1. Open the Firebase console > project `aiecc-landing-page` > Hosting.
2. In **Release history**, find the last good release and choose **Rollback**.
   The site switches back within a minute.

From code (when you also want Git to match):

```powershell
git log --oneline            # find the last good commit
git checkout <good-commit>
npm run build
firebase deploy --only hosting
git checkout master
```

Then revert the bad commit on `master` (`git revert <bad-commit>`) and push, so the next
deploy doesn't bring the problem back.

Before the December 2026 discovery-call update, the live release was deployed
from commit `79afac0` (Firebase release dated 2026-12-02 19:11).
