# eleventy-explorer-svelte    ![GitHub tag (latest by date)](https://img.shields.io/github/v/tag/tigersway/eleventy-explorer-svelte?style=flat-square) ![GitHub last commit](https://img.shields.io/github/last-commit/tigersway/eleventy-explorer-svelte?style=flat-square) ![GitHub issues](https://img.shields.io/github/issues/tigersway/eleventy-explorer-svelte?style=flat-square)

## A little bit of history

The first [Eleventy-Explorer](https://github.com/TigersWay/eleventy-explorer) was written with eleventy-plugin-serverless — now defunct — and so only worked on Netlify, which I don't use anymore. A new — and of course different — version had to come!

This is now **eleventy-explorer-svelte**: no Eleventy at its core, but still focused on finding what others have been doing.

Built with Svelte v5 on the **Cloudflare Workers** platform, it's a simple SPA, but way faster to build:

- Cloudflare allows concurrency, while Netlify did not,
- the deploy hook to fetch all repos and rebuild everything is included in the same worker.

It's also faster and easier to use, with more filters and a URL that stays nearly the same, so you can bookmark a search.

- Search by developer name, repo name, any topic (even partial), or description,
- Filter by:
  - Topics,
  - Primary language,
  - Archived or not
- Sort by number of stars, number of forks, last push date, or name.

If you like it, if you read all this, if you found a bug, please leave me a comment or even a star. Anything is always welcome!

## Dependencies

- ![vite](https://img.shields.io/github/package-json/dependency-version/tigersway/eleventy-explorer-svelte/dev/vite)
- ![svelte](https://img.shields.io/github/package-json/dependency-version/tigersway/eleventy-explorer-svelte/dev/svelte)
- ![tailwindcss](https://img.shields.io/github/package-json/dependency-version/tigersway/eleventy-explorer-svelte/dev/tailwindcss)
- ![@octokit/core](https://img.shields.io/github/package-json/dependency-version/tigersway/eleventy-explorer-svelte/dev/@octokit/core)

## Exclusions

Since v2.4.0, Eleventy Explorer keeps an `exclude` list for repositories that carry the `eleventy` or `11ty` topic but have nothing to do with Eleventy. If you come across one in the catalog, please open an issue to let me know. The same goes if your own repo was excluded by mistake.

## CHANGELOG

- **v2.4.0** 2026-12-16
  - add topic "buildawesome"
  - add excluded-repos

- **v2.3.3** 2026-09-20
  - Add /static/data/repos.json to .gitignore
  - Break on error when there's repositoryCount wrong or >1000

- **v2.3.2** 2026-09-19
  - Swap @tabler/icons-svelte-runes to unplugin-icons

- **v2.3.1** 2026-09-08
  - Deal a little bit better with the "Secondary Rate Limit" of GitHub
  - Notification through "Cloudflare Queues" of successful/failed builds (same worker)

- **v2.3.0** 2026-09-04
  - Add page 404 (too many scanners)
  - Add robots.txt

- **v2.2.0** 2026-08-23 _More topics_
  - Add eleventy/11ty-website, eleventy/11ty-template & eleventy/11ty-starter topics

- **v2.1.2** 2026-08-22
  - Update README & dependencies

- **v2.1.1** 2026-08-18
  - Sort topics alphabetically, Github doesn't offer any order (fetch-data)
  - @tabler/icons-svelte => @tabler/icons-svelte-runes

- **v2.1.0** 2026-08-11 _URL routing_
  - sv-router (just easier)
  - hydrateFromUrl
  - syncToUrl

- **v2.0.0** 2026-08-10 _Let's start again_
