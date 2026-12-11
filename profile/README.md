<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/lockup-on-dark.svg">
    <img src="assets/lockup.svg" height="88" alt="Separe">
  </picture>
</p>

<h3 align="center">The headless CMS for every editor, AI agent and developer.</h3>

<p align="center">Structured content, a polished editing Studio, automations and a built-in MCP server, in one self-hosted Node process.<br>It works like Sanity, on your own server.</p>

<p align="center">
  <a href="https://separe.dev"><strong>Website</strong></a> ·
  <a href="https://separe.dev/docs"><strong>Documentation</strong></a> ·
  <a href="https://github.com/separecms/separe/blob/main/docs/getting-started/quick-start.md"><strong>Quick start</strong></a> ·
  <a href="https://github.com/separecms/separe/blob/main/CHANGELOG.md"><strong>Changelog</strong></a> ·
  <a href="https://x.com/separecms"><strong>X</strong></a> ·
  <a href="mailto:separe@separe.dev"><strong>Contact</strong></a>
</p>

<p align="center">
  <a href="https://github.com/separecms/separe">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="assets/studio-dark.png">
      <img src="assets/studio.png" alt="The Separe Studio: visual editing of a live page, with the document editor beside it" width="900">
    </picture>
  </a>
</p>

## What Separe is

Separe is an open-source headless CMS you run yourself. You define the schema in TypeScript and deploy it from your repository. Editors write and publish in the Studio. Websites query content with GROQ. AI agents work on the same content through a built-in MCP server.

- **The Sanity way, on your own server.** Schema as code, drafts and releases, GROQ, a client shaped like `@sanity/client`, and Next.js helpers shaped like `next-sanity`. No cloud account.
- **Agents are first-class users.** Every feature has an agent path: MCP tools, errors with a hint, dry runs for risky writes, and policies with human approval. Agents draft, people publish.
- **One process, your data.** A single Node.js process on SQLite or Postgres. Start small, and add Postgres and S3 storage when you need them.

## Get started

You need [Node.js 24](https://nodejs.org) or newer.

```bash
npm create separe my-cms
cd my-cms && npm start       # http://localhost:4400/admin/
```

The [Quick start](https://github.com/separecms/separe/blob/main/docs/getting-started/quick-start.md) takes you from an empty folder to a Next.js page. To put Separe on a server, see [Install and configure](https://github.com/separecms/separe/blob/main/docs/self-hosting/install-and-configure.md).

Working with a coding agent? Point it at the [Quickstart for AI coding agents](https://github.com/separecms/separe/blob/main/docs/getting-started/ai-coding-agents.md), or add the skills:

```bash
npx skills add separecms/separe-skills
```

## Top features

<table>
  <tr>
    <td width="50%" valign="top"><h3>Model your content</h3><ul><li>Schema as code, the Sanity way, or built step by step in the Studio</li><li>Sanity's field types and Portable Text, plus video and audio</li><li>Page builders, taxonomies and forms</li></ul></td>
    <td width="50%" valign="top"><h3>Edit</h3><ul><li>Visual editing on your live site</li><li>Notion-style pages with table and board views</li><li>Real-time editing with everyone's carets</li></ul></td>
  </tr>
  <tr>
    <td width="50%" valign="top"><h3>Publish</h3><ul><li>Drafts, history and restore</li><li>Releases and scheduled publishing</li><li>Comments, tasks and notes for the team</li></ul></td>
    <td width="50%" valign="top"><h3>Deliver</h3><ul><li>GROQ queries with generated types</li><li>Next.js, Astro, SvelteKit, Nuxt and more</li><li>Live updates and fast cached reads</li></ul></td>
  </tr>
  <tr>
    <td width="50%" valign="top"><h3>Grow</h3><ul><li>Several languages and websites per project</li><li>SEO and GEO built in</li><li>A firewall for bots and AI crawlers</li></ul></td>
    <td width="50%" valign="top"><h3>Work with AI</h3><ul><li>A built-in MCP server for your agents</li><li>Agents draft, people approve and review</li><li>An assistant, custom agents and automations with AI steps</li></ul></td>
  </tr>
  <tr>
    <td width="50%" valign="top"><h3>Run it yourself</h3><ul><li>One Node process on SQLite or Postgres</li><li>Backups, staging and organizations</li><li>Open source (AGPL), no cloud account</li></ul></td>
    <td width="50%" valign="top"><h3>Extend</h3><ul><li>Plugins for fields, blocks and Studio panels</li><li>MCP tools and automation steps from plugins</li><li>Agent skills for your coding agent</li></ul></td>
  </tr>
</table>

Every feature, with links to its docs: [Features](https://github.com/separecms/separe/blob/main/README.md#features).

## Repositories

| Repository | What it is |
|---|---|
| [**separe**](https://github.com/separecms/separe) | The server, Studio, SDK, CLI, first-party plugins and docs. The source of truth for everything. |
| [**separe-skills**](https://github.com/separecms/separe-skills) | Agent skills for building websites with Separe: schema in code, frontend, forms, images and plugins. Mirrored from `separe` on each release. |

## Packages

| Package | What it is |
|---|---|
| `separe` | The client for websites and plugins: SDK, Next.js helpers and the `separe` CLI. No dependencies. |
| `@separecms/server` | The CMS server with the Studio, the MCP server and the `separe-server` CLI. |
| `create-separe` | `npm create separe` sets up a server. |

## Community and contact

- **Bugs and ideas:** [open an issue](https://github.com/separecms/separe/issues/new/choose).
- **Questions and feedback:** [separe@separe.dev](mailto:separe@separe.dev).
- **News and releases:** follow [@separecms on X](https://x.com/separecms).
- **Security reports:** privately, as [SECURITY.md](https://github.com/separecms/separe/blob/main/SECURITY.md) describes. Never in a public issue.
- **Contributing:** [CONTRIBUTING.md](https://github.com/separecms/separe/blob/main/CONTRIBUTING.md) and the [Code of Conduct](https://github.com/separecms/separe/blob/main/CODE_OF_CONDUCT.md).

## License

The server, the Studio and the first-party plugins are [AGPL-3.0-only](https://github.com/separecms/separe/blob/main/LICENSING.md). The client side is MIT: the `separe` package, `create-separe` and the agent skills. Your website and your plugins can have any license. A commercial license is available.

© 2026 Jan Horecny
