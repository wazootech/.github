<p align="center">
  <a href="https://docs.wazoo.dev">
    <img src="https://wazoo.dev/assets/wazoo.svg" alt="Wazoo" width="120" />
  </a>
  <br /><br />
  <em>World models as a service for AI agents.</em>
</p>

# Wazoo

## Platform

<table>
<tr>
<td>

<b>[wazoo-api](https://github.com/wazootech/wazoo-api)</b><br>
Control plane: users, Worlds, platform tokens, usage, billing

</td>
<td>

<b>[worlds-api](https://github.com/wazootech/worlds-api)</b><br>
Data plane: search, SPARQL, import, export

</td>
</tr>
<tr>
<td>

<b>[wazoo-console](https://github.com/wazootech/wazoo-console)</b><br>
Management-plane UI (alpha)

</td>
<td>

<b>[wazoo-cli](https://github.com/wazootech/wazoo-cli)</b><br>
Command-line client for the Wazoo platform

</td>
</tr>
<tr>
<td>

<b>[wazoo-twins](https://github.com/wazootech/wazoo-twins)</b><br>
Personal assistant super-agent orchestrated over shared Worlds context

</td>
</tr>
</table>

## SDKs

<table>
<tr>
<td>

<b>[wazoo-client-ts](https://github.com/wazootech-archive/wazoo-client-ts)</b><br>
[`@wazootech/client`](https://www.npmjs.com/package/@wazootech/client) — Management-plane TypeScript SDK

</td>
<td>

<b>[worlds-client-ts](https://github.com/wazootech-archive/worlds-client-ts)</b><br>
[`@wazootech/worlds-client`](https://www.npmjs.com/package/@wazootech/worlds-client) — Generated data-plane HTTP client

</td>
</tr>
<tr>
<td>

<b>[worlds-sdk-ts](https://github.com/wazootech/worlds-sdk-ts)</b><br>
[`@wazootech/worlds-sdk`](https://www.npmjs.com/package/@wazootech/worlds-sdk) — Embeddable Worlds SDK (in-process graph ops)

</td>
<td>

<b>[sparql-engine](https://github.com/wazootech/sparql-engine)</b><br>
[`@wazootech/sparql-engine`](https://www.npmjs.com/package/@wazootech/sparql-engine) — Zero-dependency SPARQL 1.1/1.2 engine

</td>
</tr>
<tr>
<td>

<b>[worlds-kit](https://github.com/wazootech/worlds-kit)</b><br>
[`@wazootech/worlds-kit`](https://www.npmjs.com/package/@wazootech/worlds-kit) — RDF-native React composition framework

</td>
<td>

<b>[wazoo-tools](https://github.com/wazootech/worlds-sdk-ts/tree/main/packages/tools)</b><br>
[`@wazootech/tools`](https://www.npmjs.com/package/@wazootech/tools) — Vercel AI SDK tools for Worlds knowledge graphs

</td>
</tr>
<tr>
<td>

<b>[reasoner](https://github.com/wazootech/reasoner)</b><br>
[`@wazootech/reasoner`](https://www.npmjs.com/package/@wazootech/reasoner) — OWL 2 RL reasoner over RDF/JS quad stores

</td>
<td>

<b>[computer](https://github.com/wazootech/computer)</b><br>
[`@wazootech/computer`](https://www.npmjs.com/package/@wazootech/computer) — Open source, platform-agnostic runtime for team AI agents

</td>
</tr>
</table>

## Storage Adapters

<table>
<tr>
<td>

<b>[worlds-sqlite](https://github.com/wazootech/worlds-sdk-ts/tree/main/packages/sqlite)</b><br>
[`@wazootech/worlds-sqlite`](https://www.npmjs.com/package/@wazootech/worlds-sqlite) — Local SQLite adapter

</td>
<td>

<b>[worlds-cloudflare](https://github.com/wazootech/worlds-sdk-ts/tree/main/packages/cloudflare)</b><br>
[`@wazootech/worlds-cloudflare`](https://www.npmjs.com/package/@wazootech/worlds-cloudflare) — Cloudflare D1 adapter

</td>
</tr>
</table>

## Memory

<table>
<tr>
<td>

<b>[memsdk](https://github.com/wazootech/memsdk)</b><br>
Portable AI memory SDK (Supermemory-compatible interface)

</td>
<td>

<b>[wazoobench](https://github.com/wazootech/wazoobench)</b><br>
Memory-lift benchmark: held-out tasks, pass@1 with and without memory

</td>
</tr>
</table>

Evals Sponsored by [The Little AI Company](https://littleaicompany.com/)

## Tools & CLI

<table>
<tr>
<td>

<b>[workspace-cli](https://github.com/wazootech/workspace-cli)</b><br>
[`@wazootech/workspace`](https://www.npmjs.com/package/@wazootech/workspace) — Git-native multi-repo workspace CLI

</td>
<td>

<b>[wiki](https://github.com/wazootech/wiki)</b><br>
Verifiable, agent-friendly CLI with SHACL validation and SPARQL querying

</td>
</tr>
<tr>
<td>

<b>[linked-markdown](https://github.com/wazootech/linked-markdown)</b><br>
Protocol and spec for linked data through Markdown documents

</td>
<td>

<b>[wstack](https://github.com/wazootech/wstack)</b><br>
Agent skills for how we build Wazoo

</td>
</tr>
<tr>
<td>

<b>[wboard](https://github.com/wazootech/wboard)</b><br>
Live board of who is working on which GitHub work item

</td>
<td>

<b>[botfile](https://github.com/wazootech/botfile)</b><br>
Canonical JSON Schema and manifest specification for AI bots and agents

</td>
</tr>
</table>

## Resources

<table>
<tr>
<td>

<b>[wazoo.dev](https://github.com/wazootech/wazoo.dev)</b><br>
Wazoo's official company website

</td>
<td>

<b>[blog.wazoo.dev](https://github.com/wazootech/blog.wazoo.dev)</b><br>
Wazoo's official blog

</td>
</tr>
<tr>
<td>

<b>[agents-md](https://github.com/wazootech/agents-md)</b><br>
Static wizard that turns a few answers into an opinionated `AGENTS.md`

</td>
</tr>
</table>

## Websites & Docs

[Console](https://console.wazoo.dev) · [Documentation](https://docs.wazoo.dev) · [Wazoo.dev](https://wazoo.dev)

All projects: [docs.wazoo.dev/projects](https://docs.wazoo.dev/projects)

## Community

[Discord](https://discord.gg/wpaavgRMAE) · [X/Twitter](https://x.com/wazootech) · [LinkedIn](https://www.linkedin.com/company/wazootech/) · [Instagram](https://www.instagram.com/wazootech/)

[Request access](https://forms.gle/Se2rd3Znsr4S7Xz56) to the alpha
