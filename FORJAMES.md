# FORJAMES

Audience: Jamie. You already run Nutanix, Citrix, Azure, PowerShell, Terraform, and Ansible. This file is the map of this repo, written from the files on `main` and from commands run in this checkout on 4 Dec 2026. If a sentence does not name a file, a commit, or a command that was actually run, it does not belong here.

This is the first pull request in a short series for learning Git. It only adds this file.

## 1. What this is

Nutanix Vibes is your blog. The pages are HTML, CSS, and images baked ahead of time from markdown, YAML, and templates in this repo, then copied to GitHub Pages, which serves them at `https://nutanixvibes.com`. There is no app server and no database in this repo.

Think of `main` as the production cluster. A branch is a lab clone you can break. A pull request is the change ticket. Merging to `main` is the change window, and `.github/workflows/deploy.yml` is the runbook that builds the files and publishes them. You do not edit the live files by hand.

## 2. Architecture

Astro is the static site generator. `npm run build` (`package.json`) typechecks the templates, reads the content, and writes a folder of plain files named `dist/`. GitHub Actions uploads that folder. GitHub Pages is the web server in front of it. `public/CNAME` is the one-line name `nutanixvibes.com`, and the build copies it to `dist/CNAME`. That file is how the published artifact tells GitHub Pages which custom domain to answer for.

```mermaid
flowchart TD
  subgraph source [Git repo on main]
    posts["src/content/posts/*.md"]
    otherContent["about, certifications, roll call"]
    templates["src/pages, src/layouts, src/components"]
    siteConfig["astro-paper.config.ts and astro.config.ts"]
    publicFiles["public/ including CNAME, og.jpg, favicon.svg"]
  end

  subgraph buildStep [npm run build]
    check["astro check"]
    astroBuild["astro build writes dist/"]
    pagefind["pagefind --site dist"]
    copyIndex["node copy-pagefind.mjs"]
    check --> astroBuild --> pagefind --> copyIndex
  end

  source --> check
  astroBuild --> dist["dist/ HTML, CSS, images, CNAME"]
  pagefind --> dist

  pushMain["git push to main"] --> workflow[".github/workflows/deploy.yml"]
  workflow --> artifact["upload dist as a Pages artifact"]
  artifact --> pages["GitHub Pages"]
  pages --> apex["https://nutanixvibes.com"]
  www["https://www.nutanixvibes.com"] -->|"301, observed 4 Dec 2026"| apex

  otherBranch["push of any other branch"] -.->|"does not match on.push.branches"| workflow
```

How the parts connect:

1. You edit source on a branch and merge it to `main`.
2. The push to `main` starts `.github/workflows/deploy.yml`. The trigger is `push` to `branches: [main]`, plus `workflow_dispatch` if someone starts it by hand from the Actions tab. A feature-branch push does not match that list. That was read from the file. A branch push was not tried.
3. The `build` job checks out the repo, installs Node 22, runs `npm ci`, runs `npm run build`, and uploads `dist` with `actions/upload-pages-artifact@v5`.
4. The `deploy` job runs `actions/deploy-pages@v5` in the GitHub environment named `github-pages`.
5. Pages serves that artifact. The custom domain is not a line of DNS inside this repo. DNS records are not stored here.

Checked against GitHub on 4 Dec 2026, not against a file:

- The Pages API reported `build_type: workflow`, `cname: nutanixvibes.com`, `status: built`, `https_enforced: true`. The certificate it returned covered `nutanixvibes.com` and `www.nutanixvibes.com`, state `approved`, `expires_at` `2027-02-02`.
- `https://nutanixvibes.com/` returned HTTP 200 from `server: GitHub.com`. The title was `Nutanix Vibes`. `last-modified` was `Tue, 01 Dec 2026 02:31:58 GMT`, which lines up with the last successful deploy (workflow run `46561689923`, push of commit `2dd4629` on 1 Dec 2026). The live HTML was not diffed against a local `dist/`.
- `https://www.nutanixvibes.com/` returned HTTP 301 to `https://nutanixvibes.com/`. That redirect is GitHub's, not a rule in `astro.config.ts`.

`npm run build` is four steps, in this order, from `package.json`:

1. `astro check` typechecks the Astro and TypeScript files.
2. `astro build` writes `dist/`. `astro.config.ts` sets `site` from `astro-paper.config.ts`, so canonical URLs use `https://nutanixvibes.com`.
3. `pagefind --site dist` builds a search index into `dist/pagefind`.
4. `node copy-pagefind.mjs` copies that index to `public/pagefind`. The comment in that file says this is so a later `astro dev` can serve an index you already built. `public/pagefind` is gitignored (`.gitignore`). The deploy uploads `dist`, which already has the index. The copy into `public/` is for local use.

The workflow also sets an environment variable named `SITE_URL` to the public site URL. A search of the tracked source on 4 Dec 2026 found that name only in `.github/workflows/deploy.yml`. The site URL the build actually uses is `site.url` in `astro-paper.config.ts`.

## 3. Codebase map

A file under `src/pages/` becomes a URL. A markdown file under `src/content/posts/` becomes `/{slug}/`, not `/posts/{slug}/`. `getPostUrl` in `src/utils/getPostPaths.ts` says that in a comment: posts stay at `/{slug}/`, the same shape the older Casper theme published. `/posts/` is only the list.

| Path | What it does |
| --- | --- |
| `package.json` | Name, scripts, Node engine (`>=22.23.4`), dependencies. `npm run build` is the script the workflow runs. |
| `package-lock.json` | Exact versions `npm ci` installs. Lockfile version 3. |
| `.nvmrc` | `22.23.4`. A hint for local Node. The workflow does not read this file. |
| `astro-paper.config.ts` | The settings you change for the site: URL, title, description, author, timezone, posts per page, search, social links. |
| `astro.config.ts` | Astro itself: Markdown plugins, sitemap filter, Tailwind, the two Google fonts, legacy redirects, and one optional public env var name, `PUBLIC_GOOGLE_SITE_VERIFICATION`. |
| `src/config.ts` | Fills defaults on top of `astro-paper.config.ts`. The comment at the top says to edit the other file. |
| `src/content.config.ts` | The schema for posts, pages, certifications, and the roll call. Same job as a validation block on a Terraform variable. |
| `src/content/blogPath.ts` | The string `src/content/posts`, shared by the content loader and the sitemap scan. |
| `src/content/posts/` | Six markdown posts. Each built page is `/{filename-without-md}/`. |
| `src/content/pages/about.md` | The About Me prose. Rendered by `src/pages/about.astro`. |
| `src/content/certifications/` | Nine YAML files. Rendered on the About page at `#certifications`, not as their own articles. |
| `src/data/roll-call.yaml` | Fourteen peer blogs. `id` is the sort order. The comment in the file says it is not shown. |
| `src/pages/index.astro` | Home page, `/`. |
| `src/pages/posts/[...page].astro` | The post list, `/posts/` and `/posts/2/` when there is a second page. Page size is `posts.perPage` (4) in `astro-paper.config.ts`. |
| `src/pages/[...slug]/index.astro` | One page per built post. |
| `src/pages/about.astro` | About Me, including the certifications section. |
| `src/pages/certifications.astro` | Not a content page. A noindex meta refresh to `/about#certifications`. |
| `src/pages/roll-call.astro` | `/roll-call/`. |
| `src/pages/search.astro` | Pagefind search box, plus the tag chips. |
| `src/pages/tags/` | Tag index and one page per tag. |
| `src/pages/archives/index.astro` | `/archives/`. |
| `src/pages/rss.xml.ts` | The feed at `/rss.xml`. |
| `src/pages/robots.txt.ts` | `Allow: /` and a sitemap URL. |
| `src/pages/og.png.ts` | Generates `/og.png`. |
| `src/pages/404.astro` | The not-found page. |
| `src/layouts/Layout.astro` | The HTML shell, fonts, canonical URL, favicon links, dark theme on `<html>`. |
| `src/layouts/PostLayout.astro` | The shell around a post. |
| `src/components/Header.astro` | Nav: Posts, About Me, Roll Call, an external CV link, Archives, Search. Labels are in `src/i18n/lang/en.ts`. |
| `src/components/` | The other pieces: cards, footer, tags, pagination, the roll-call card, post meta. |
| `src/styles/theme.css` | Colors. The comment says dark is the default and names the stylesheet they were copied from. |
| `src/styles/global.css` and `src/styles/typography.css` | Layout and type. |
| `src/utils/postFilter.ts` | `postFilter` decides what appears in lists. `shouldBuildPostPage` decides whether `/{slug}/` is written. |
| `src/utils/postVisibility.ts` | `draft === true` and `unlisted === true`. Omitted means not set. |
| `src/utils/getPostPaths.ts` | Post URLs, plus a reserved-name list so a post file cannot take `/about/`, `/posts/`, `/roll-call/`, and the other site paths. |
| `src/assets/images/` | WebP masters. Astro resizes them at build time into `dist/_astro/`. |
| `src/assets/site-images.ts` | Imports the hero and the logo and holds the alt text. |
| `public/CNAME` | `nutanixvibes.com`. |
| `public/og.jpg` | Site-wide fallback share image. `astro-paper.config.ts` sets `site.ogImage` to `og.jpg`. |
| `public/favicon.svg` | The icon `Layout.astro` links as SVG. |
| `public/assets/images/` | `about-hero.jpg` and `cropped-image.jpg`, copied as-is. A search of `src/` found no use of `cropped-image.jpg`. |
| `.github/workflows/deploy.yml` | The only workflow in the repo. Builds `main` and deploys Pages. |
| `docs/LAUNCH-CHECKLIST.md` | A relaunch checklist. Not a page. `src/pages/` does not route it. |
| `scripts/import-wordpress.py` | Reads `imports/nutanixvibes.WordPress.2026-06-21.xml` and writes markdown into `src/content/blog/` with `pubDate` and `categories`. This theme's posts live in `src/content/posts/` and use `pubDatetime` and `tags`. Not run on 4 Dec 2026. The XML was not opened for this guide. |
| `README.md` | Still describes this tree as a throwaway preview whose live site is Casper. That does not match `main`. See section 9. |
| `LICENSE` | MIT. Copyright (c) 2023 Sat Naing. That is the AstroPaper theme license. |
| `copy-pagefind.mjs` | Copies `dist/pagefind` to `public/pagefind` at the end of the build. |
| `tsconfig.json` | Extends `astro/tsconfigs/strict`. |
| `eslint.config.js`, `.prettierrc` | The lint and format rules. Scripts: `npm run lint`, `npm run format:check`. |
| `.gitignore` | Ignores `dist/`, `node_modules/`, `.astro/`, `.env`, `.env.production`, and `public/pagefind`. |
| `.vscode/` | Editor hints: Astro, Prettier, Tailwind, ESLint, and a launch config that runs `astro dev`. |

On 4 Dec 2026 none of the six posts set `unlisted: true`. Three of them set `draft: false` (`citrix-daas-mcp-preview.md`, `nutanix-licensing-plain-english.md`, `wow-forever-nostalgia.md`). The other three omit `draft`. `isDraftPost` in `src/utils/postVisibility.ts` is true only when `draft === true`, so an omitted flag is not a draft.

`unlisted: true` still means: build `/{slug}/`, even if `pubDatetime` is in the future, and leave it out of home, `/posts/`, tags, archives, RSS, the sitemap, Pagefind, and the previous/next links. `draft: true` means the page is not built. Both behaviors are comments in `src/utils/postFilter.ts`. No current post uses either flag to hide itself.

## 4. Tech stack and why each piece was chosen

Versions below are what `package-lock.json` resolved, read on 4 Dec 2026, unless the row says the version was printed by a command.

| Piece | What this repo pins | Why it is here |
| --- | --- | --- |
| Node.js | `.nvmrc` is `22.23.4`. `package.json` `engines` is `>=22.23.4`. This checkout ran `v22.23.5` (npm `10.9.9`). The workflow asks for `node-version: 22`, the major, not the patch in `.nvmrc`. | The floor matches the engine line. Why the workflow says `22` while commit `094bedb` says "Node 24 support" is not explained by the file. That commit's workflow already set `node-version: 22`. |
| Astro | `package.json` `astro` `^7.4.2`. Lockfile resolves `7.4.4`. | Commit `a085d5c` (1 Nov 2026) moved the site onto Astro 7 with the AstroPaper theme. |
| AstroPaper | Not an npm package. The theme files are this repo. `LICENSE` is MIT, Copyright (c) 2023 Sat Naing. Upstream is `https://github.com/satnaing/astro-paper`, linked from `README.md`. | The same commit says the rebuild used AstroPaper, Pagefind, and learning-path fields. The previous theme was Casper (commits `2f84eb6` and `fd3ba09`). A written comparison against any other theme is not in the commit. |
| Tailwind CSS | `tailwindcss` and `@tailwindcss/vite` resolve to `4.3.3`. | `src/styles/theme.css` starts with "Register design tokens for Tailwind v4". It came in with the theme. A separate reason for choosing Tailwind is not recorded. |
| Pagefind | `pagefind` `^1.5.2`, lockfile `1.6.0`. The build log printed `Running Pagefind v1.6.0`. | `astro-paper.config.ts` sets `features.search` to `"pagefind"`. `src/types/config.ts` says `"pagefind" ships in the base template`. No Algolia package is in `package.json`. |
| TypeScript | Lockfile `6.0.3`. `tsconfig.json` extends Astro's strict config. | `astro check` uses it before HTML is written. A separate reason for strict mode is not recorded beyond the extend line. |
| ESLint and Prettier | `eslint` lockfile `10.14.0`. `prettier` is `3.9.3` in `package.json` and the lockfile. | Scripts exist. Both passed on 4 Dec 2026. See section 6. |
| Sharp | `sharp` `^0.35.5`, lockfile `0.35.5`. | Astro's image pipeline uses it. The image commit is `aa8ab74`. |
| `@astrojs/mdx`, sitemap, rss | Lockfile `@astrojs/mdx` `7.0.8`, `@astrojs/sitemap` `3.7.4`, `@astrojs/rss` `4.0.19`. | Wired in `astro.config.ts` (MDX and sitemap) and `src/pages/rss.xml.ts`. |
| Google fonts | Google Sans Code and JetBrains Mono, in the `fonts` block of `astro.config.ts`. | `src/styles/theme.css` maps `--font-app` and `--font-accent` to those two. The build log said `Copying fonts (28 files)`. An offline build was not tried. |
| npm override | `package.json` `overrides` pins `@astrojs/markdown-satteri` to `0.4.6`. | Added in commit `a085d5c`. The commit message does not say why. The longer note that used to be in this file is in git history (`git show 2dd4629:FORJAMES.md`). That failure was not reproduced on 4 Dec 2026. `npm ci` succeeded with the pin in place. |

There is no app server, no database, and no client-side content API in this repo.

## 5. Decisions log

Dates are the commit dates. "Why" is the commit message or a comment in the current file. Where the history does not say what was rejected, the cell says so.

| Date | Commit | Decision | Why, as recorded | Alternatives rejected |
| --- | --- | --- | --- | --- |
| 2026-06-21 | `a7fb739` | Initial Astro blog, with a WordPress import. | Subject line only. The body is empty. | Not recorded. |
| 2026-06-21 | `094bedb` | Pages deploy actions at v5 (`upload-pages-artifact` and `deploy-pages`). Checkout and setup-node stay at v4. | Subject says "for Node 24 support." The workflow in that commit already sets `node-version: 22`. | Not recorded. The Node 24 claim and the `22` in the file do not match. |
| 2026-06-22 | `2f84eb6` | Replace the first Astro blog with the Casper theme. | Commit body: migrate posts and About, add GitHub, LinkedIn, X, and email links, keep a GitHub Pages base path. | The previous "default Astro blog" was replaced. Other themes are not named. |
| 2026-06-23 | `fd3ba09` | A second commit whose subject is also "Migrate to Casper Astro theme." | The body repeats the subject. | Not recorded. The two Casper commits were not diffed line by line for this guide. |
| 2026-06-23 | `6c3e966` | Publish at the domain root, not a project subpath. | Commit body: so links, RSS, and assets work on the custom domain. `astro.config.ts` has no `base` key today. | The previous subpath deploy. |
| 2026-11-01 | `a085d5c` | Rebuild on AstroPaper (Astro 7), Nutanix colors, certifications on About, posts kept at `/{slug}/`, old Casper tag, author, and feed URLs redirected, launch checklist added. | Squashed commit body. It also says the GitHub Pages workflow and `CNAME` were left unchanged. Colors: `src/styles/theme.css` comments name the nutanix.com stylesheet read on 1 Nov 2026. Redirects still live in `legacyRedirects` in `astro.config.ts`. | Casper was the theme this replaced. The commit calls the work "a preview." It is on `main` now. |
| 2026-11-01 | `688850c` | Stop publishing `/github-stats/` and `/quest/`. | Commit body. `quest_id` stays in `src/content.config.ts`. Those two names stay in `RESERVED_ROOT_SEGMENTS` in `src/utils/getPostPaths.ts` so a post cannot take them. | Not recorded beyond "stop publishing." |
| 2026-11-02 | `aa8ab74` | Optimized hero, logo, and post covers. | Subject line. Masters are the WebP files in `src/assets/images/`. | Not in the commit subject. |
| 2026-11-02 | `98b23ef` | Add `/roll-call/` for peer blogs. | Subject line. Data is `src/data/roll-call.yaml`. | Not recorded in the subject. |
| 2026-11-02 | `3f769df`, `a14be7b`, `755860b`, `df944c8`, and the home-intro commits the same day | About label becomes "About Me", Start here folds into About, tags move onto Search, CV link added, home and About copy rewritten. | Commit subjects. Current nav is `src/components/Header.astro`. `/start-here` redirects to `/about/` via `retiredRedirects` in `astro.config.ts`. Tag chips are on `src/pages/search.astro`. The CV href is `https://cv.nutanixvibes.com/`. | Not recorded commit by commit. |
| 2026-11-03 | `fac1b1a` | Jeroen Tielen is first on the roll call. | Subject line. He is `id: "01"` in `src/data/roll-call.yaml`. | Not recorded. |
| 2026-11-04 | `8161b1c` | Add `unlisted`. | Commit body, and the comments in `src/utils/postFilter.ts`: the URL is built, lists skip it, `draft: true` is unchanged. | A rejected design is not in the commit message. |
| 2026-11-04 to 2026-12-01 | `#18` through `#26` | New posts landed in small pull requests. Several were merged unlisted or as a draft first, then a later PR published them. | PR titles: `#19` unlisted licensing, `#23` publishes it; `#21` draft WoW post, `#22` publishes it; `#24` unlisted Citrix post, `#25` tone pass still unlisted, `#26` publishes it. | The pattern is in the titles. A written rule of "always two PRs" is not in the repo. |

`features.editPost.enabled` is `false` in `astro-paper.config.ts`. `src/config.ts` defaults that flag to `{ enabled: false }` when it is unset. A reason for leaving it off is not in the config file.

`features.dynamicOgImage` is `true`. The 4 Dec build wrote `dist/og.png`. The route log did not list a `/{slug}/index.png` file for the six posts. `src/pages/[...slug]/index.png.ts` was not walked line by line.

## 6. How to run and test it

From the repo root. Node has to satisfy `package.json` `engines` (`>=22.23.4`). This run used the Node already on the machine, `v22.23.5`, which is newer than `.nvmrc` and still inside the engine range. nvm was not used.

Install and build:

```bash
node -v
npm -v
npm ci
npm run build
```

Results on 4 Dec 2026, from this checkout of `main` at `2dd4629`, before this docs change:

- `node -v` printed `v22.23.5`. `npm -v` printed `10.9.9`.
- `npm ci` exited 0. It added 578 packages and audited 579. It also printed `12 vulnerabilities (11 moderate, 1 critical)`. Nothing was upgraded. See section 9.
- `npm run lint` exited 0.
- `npm run format:check` exited 0. Prettier reported that all matched files use its style.
- `npm run build` exited 0. The script is `astro check && astro build && pagefind --site dist && node copy-pagefind.mjs`.
  - `astro check`: 67 files, 0 errors, 0 warnings, 0 hints.
  - Astro printed `output: "static"` and `directory: .../dist/`. The summary line was `34 page(s) built in 3.16s`.
  - `find dist -name '*.html'` counted 50 HTML files. Pagefind also said it found 50 HTML files. Those two numbers were not reconciled with the "34 page(s)" line.
  - Pagefind v1.6.0 indexed 6 pages and 1385 words, and printed `Ignoring pages without this tag.` It also printed `16 pages found without an <html> element.` Those 16 files were not listed.
  - The log copied 28 font files and wrote 32 optimized WebP files under `dist/_astro/`.
  - `dist/CNAME` was the single line `nutanixvibes.com`. `public/pagefind` existed after the copy step. Both `dist/` and `public/pagefind` are gitignored. They were not committed.
  - The build printed Astro's telemetry notice. Telemetry was not disabled.

`/posts/2/index.html` was in `dist/` because `posts.perPage` is 4 and there are 6 posts.

### Smoke test

This is the check to re-run after a build. It was run on 4 Dec 2026.

```bash
npm run preview -- --host 127.0.0.1 --port 4321
```

In another terminal:

```bash
for path in / /about/ /posts/ /posts/2/ /roll-call/ /search/ /rss.xml /feed.xml/ /certifications/ /start-here/ /citrix-daas-mcp-preview/ /prism-central-tip-use-the-view-by-dropdown-for-faster-vm-audits/ /robots.txt /tags/ /favicon.svg /favicon.ico; do
  code=$(curl -s -o /dev/null -w "%{http_code}" "http://127.0.0.1:4321${path}")
  echo "$code $path"
done
```

Every path returned HTTP 200 except `/favicon.ico`, which returned 404. `public/` has `favicon.svg` and no `favicon.ico`. `src/layouts/Layout.astro` links both.

`/feed.xml/` returned a small HTML page whose title is `Redirecting to: /rss.xml`, with `noindex` and a canonical link to `https://nutanixvibes.com/rss.xml`. `/rss.xml` started with an RSS document titled `Nutanix Vibes`. `/robots.txt` allowed `/` and pointed at `https://nutanixvibes.com/sitemap-index.xml`.

Not part of that smoke test: a browser, typing into search, the light/dark toggle, a phone-width window, a screen reader, `npm run dev`, the WordPress importer, and a GitHub Actions run. Search can be empty in `astro dev` until `dist/pagefind` exists. `src/pages/search.astro` is the Pagefind UI. The dev server was not started.

## 7. How a change goes live

The repo is `nutanixguy/nutanixvibes`. The default branch is `main`. GitHub allows squash merge, merge commits, and rebase merge (`allow_squash_merge`, `allow_merge_commit`, and `allow_rebase_merge` are all true). `delete_branch_on_merge` is false, so the head branch stays on GitHub after a merge unless you delete it. Recent changes landed as one commit on `main` whose subject is the PR title plus `(#number)`. That is what GitHub writes for a squash merge. The merge button itself was not watched.

Branch protection could not be read. The API returned 403. This guide does not know whether GitHub will block the merge button until someone else approves.

Do this from a clone of the repo. The example branch name is yours to pick. Recent branches have used both plain names (`publish-citrix-daas-mcp-post`) and `cursor/...` names.

```bash
git checkout main
git pull origin main
git checkout -b describe-the-change

# edit the files. then look at what you actually changed:
git status
git diff

git add path/to/the-file
git commit -m "Short line that says what changed"
git push -u origin HEAD

gh pr create --base main --title "Short line that says what changed" --body "What changed, why, and how you checked it."
```

Then, on GitHub:

1. Open the pull request and read the diff. That is the review. This series is yours to merge. Do not merge a PR you have not read.
2. Merge it into `main`. A squash merge keeps the history as one commit per PR, which is what `#19` through `#26` look like. A merge commit or a rebase is also allowed by the repo settings.
3. The push to `main` starts "Deploy to GitHub Pages" (`.github/workflows/deploy.yml`). Watch it under the Actions tab: `https://github.com/nutanixguy/nutanixvibes/actions`.
4. When both jobs are green, request `https://nutanixvibes.com/` again. The last deploy before this guide (1 Dec 2026, run `46561689923`) finished in 54 seconds with jobs `build` and `deploy` both successful. A later run can take a different amount of time.

`concurrency` in the workflow is `group: pages` and `cancel-in-progress: false`. A second push waits. It does not cancel a deploy that is already running.

`workflow_dispatch` is also in the `on:` block, so the same workflow can be started by hand without a new commit. That button was not used on 4 Dec 2026.

A rollback, if you need one, is another commit on `main` (a revert of the bad commit, then a push). That push runs the same workflow and publishes `dist/` from the reverted tree. A rollback was not practiced.

Do not commit `dist/`, `node_modules/`, `public/pagefind/`, or a `.env` file. `.gitignore` already excludes them. Do not put secrets in a commit. Env var names are fine. Values are not.

## 8. Lessons learned

None from this series yet. This file is the first PR.

After the next change, add a few lines here: what surprised you, what you checked, and what you will do differently.

## 9. Open questions / known gaps

- `README.md` still says this branch is a throwaway preview and that the live site is Casper on `main`. `package.json` `description` still says "preview." Both are stale. `main` is the AstroPaper site, and GitHub Pages is serving it. They were not edited in this PR.
- `docs/LAUNCH-CHECKLIST.md` is written as a pre-cutover list. The site is already on the custom domain. The boxes were not re-checked.
- `npm ci` reported 12 vulnerabilities: 11 moderate and 1 critical. The critical one is `cross-spawn`, advisory title "Command injection on Windows when spawning batch files." This checkout and the workflow both use Linux (`ubuntu-latest` in `deploy.yml`). Whether that advisory matters here was not judged. Dependencies were not changed.
- There is no pull-request CI workflow. The only workflow deploys `main`. Lint and format run locally, or not at all.
- The workflow installs Node `22`, not the patch in `.nvmrc`. Which patch the 1 Dec 2026 Actions run installed was not read from the log.
- `SITE_URL` in the workflow is unused by the site. Easy to think a change there changes canonical URLs. It does not. Change `site.url` in `astro-paper.config.ts` instead.
- `astro.config.ts` declares an optional env var named `PUBLIC_GOOGLE_SITE_VERIFICATION`. The workflow does not set it. The local `dist/index.html` from this build had no `google-site-verification` string. The live HTML was not checked for that tag.
- `src/layouts/Layout.astro` requests `favicon.ico`. The preview returned 404. `public/favicon.ico` does not exist. `favicon.svg` returned 200. The ico file was not added.
- `public/assets/images/cropped-image.jpg` is in the repo. Nothing under `src/` references that filename. It was not deleted.
- `scripts/import-wordpress.py` writes a different folder and different frontmatter than the current posts. Running it would not produce posts this theme accepts. It was not run, and the WordPress XML was not opened.
- Astro's summary said 34 pages. The disk had 50 HTML files, which is also what Pagefind counted. The difference was not explained.
- Pagefind warned about 16 pages with no `<html>` element. Those files were not identified. It indexed 6 pages, matching the six posts, because only posts set `data-pagefind-body` (`src/pages/[...slug]/index.astro`). About, roll call, and the other pages are not in the search index. A search query was not typed.
- The Pages certificate the API returned expires `2027-02-02`. This repo does not say who renews it. Renewal was not confirmed.
- DNS for `nutanixvibes.com` is not in the repo. The HTTPS check showed GitHub answering the name. The zone itself was not read.
- Branch protection was unreadable (HTTP 403). Required reviewers, if any, are unknown.
- The old text of this file, through commit `2dd4629`, is a long lab notebook that still calls the tree a preview branch. It has contrast ratios, browser notes, and third-party HTTP checks that were not repeated. Read it with `git show 2dd4629:FORJAMES.md` if you need that history. Do not treat it as the current map.
