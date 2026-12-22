<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/lockup-on-dark.svg">
    <img src="assets/lockup.svg" height="88" alt="Separe">
  </picture>
</p>

<h3 align="center">For what you publish. And what you don't.</h3>

<p align="center">The open-source content platform and headless CMS for teams and AI agents.<br>Websites, apps and internal knowledge in one place, on your own server.</p>

<p align="center">
  <a href="https://separe.dev"><strong>Website</strong></a> ·
  <a href="https://separe.dev/docs"><strong>Documentation</strong></a> ·
  <a href="https://github.com/separecms/separe/blob/main/docs/getting-started/quick-start.md"><strong>Quick start</strong></a> ·
  <a href="https://github.com/separecms/separe/blob/main/CHANGELOG.md"><strong>Changelog</strong></a>
</p>

<p align="center">
  <a href="https://github.com/separecms/separe">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="assets/studio-dark.png">
      <img src="assets/studio.png" alt="The Separe Studio: visual editing of a live page, with the document editor beside it" width="900">
    </picture>
  </a>
</p>

People work in the Studio, AI agents work over MCP, and both follow the same permissions, drafts and history. Private content never reaches the public API. The schema is TypeScript in your repository, the way Sanity does it.

```bash
npm create separe my-cms
cd my-cms && npm start       # http://localhost:4400/admin/
```

You need [Node.js 24](https://nodejs.org) or newer. With Docker, or on a server: [Install and configure](https://github.com/separecms/separe/blob/main/docs/self-hosting/install-and-configure.md).

## Repositories

- [**separe**](https://github.com/separecms/separe): the server, the Studio, the client, plugins and docs. Start here.
- [**separe-skills**](https://github.com/separecms/separe-skills): skills for coding agents that build on Separe.

## Contact

[Open an issue](https://github.com/separecms/separe/issues/new/choose) for bugs and ideas, write to [separe@separe.dev](mailto:separe@separe.dev) with questions, or follow [@separecms on X](https://x.com/separecms). Report security problems privately, as [SECURITY.md](https://github.com/separecms/separe/blob/main/SECURITY.md) describes.

The server is AGPL-3.0, the client is MIT. © 2026 Jan Horecny
