# Learning Notes

Personal knowledge base, published with [Quartz](https://quartz.jzhao.xyz/) on Cloudflare Workers.

## Edit notes

Open `content/` as an [Obsidian](https://obsidian.md/) vault. Quartz supports standard Obsidian Markdown, including wikilinks, embeds, callouts, tags, and frontmatter. Use `draft: true` in frontmatter to keep a note out of the published site.

## Publish

The site is configured for <https://learning-notes.adamaiken89.workers.dev>.

1. Keep `configuration.baseUrl` in `quartz.config.yaml` in sync with the Worker URL or custom domain, without `https://`.
2. Add `CLOUDFLARE_API_TOKEN` and `CLOUDFLARE_ACCOUNT_ID` to the GitHub repository secrets. The API token needs Workers edit permission.
3. Push to `main`. The workflow builds Quartz with `quartz-community/action` and deploys the static output with `cf deploy`.

The first deploy creates the `learning-notes` Worker. Worker name and 404 handling live in `cloudflare.config.ts`.
