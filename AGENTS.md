# AI agent guidelines

## Project

**github-readme-streak-stats** is a service that draws one SVG card with the total contributions, the current streak and the longest streak of a GitHub user. It runs on PHP and Vercel, at https://github-readme-streak-stats.nixrajput.com. The profile README of nixrajput shows its card.

Most of the code is by Jonah Lawrence and other contributors of [DenverCoder1/github-readme-streak-stats](https://github.com/DenverCoder1/github-readme-streak-stats). Change as little of it as possible, so that a sync with the original stays easy.

## Rules

1. Keep every license text, copyright line and credit to the original authors, in `LICENSE`, the README, the demo and the code.
2. A merge into `main` deploys to production. A broken deploy breaks the profile page.
3. A card must look the same after an update. If a change is not meant to change the cards, compare the SVG text from before and after.
4. Sync from the branch `vercel` of the original repo, not from its `main`. Only `vercel` has the folder `api/` that Vercel serves.
5. Vercel makes one function of each PHP file under `api/`, and a deployment has a limit for them. So `.vercelignore` leaves out `api/demo/`. If you add a library file to `api/`, add its name to the 404 rule in `vercel.json` too.
6. Escape every text from the URL or from GitHub before it goes into the SVG. Use `escapeXml` from `api/card.php`.
7. Errors and the landing page have a cache time of 5 minutes. Cards have 24 hours. Never give an error the long cache time.
8. An error card has the HTTP status 200, because GitHub does not show the picture otherwise. So look at the card itself when you check a deploy.

## Versions of PHP

- Vercel: the runtime `vercel-php` in `vercel.json` decides. Version 0.9.0 uses PHP 8.5.
- CI and `action.yml` read `.php-version`. It must name the PHP version of the Vercel runtime.
- Keep both Dockerfiles at the same minor version of PHP. Refuse a Dependabot PR that changes only them to a newer one.

## Checks

```bash
composer install
composer test
npm ci
composer lint
```

- CI runs the tests only.
- 5 tests in `tests/StatsTest.php` call GitHub's API and need a token in `TOKEN`. Without it, that file stops the whole run before the first test. Never write a token into a file that Git tracks.
- `composer lint` reports 3 old files: `README.md`, `api/index.php` and `api/demo/index.php`. Do not add new ones.

## CI

- The job `build` in `.github/workflows/ci.yml` is the required check. Do not rename it.
- Pin each action to a full commit SHA, with the version in a comment.
- Give each workflow `permissions` and a `concurrency` group. Give each job `timeout-minutes`.
- Set `persist-credentials: false` on each checkout.
- Never use `pull_request_target`.
- Dependabot does not see the runtime in `vercel.json`. Update it by hand.

## Conventions

- Write Conventional Commits. Use the imperative, at most 50 characters and no trailing period. `.gitmessage` has the format.
- `main` changes only through a squash-merged PR. The PR title becomes the commit message.
- This repo has no changelog and no releases.
- Write one line per paragraph and per list item in Markdown. Never wrap a paragraph at a fixed column.
- Never use an em dash. Use a hyphen or two sentences.
- Write comments that explain why, not what.
