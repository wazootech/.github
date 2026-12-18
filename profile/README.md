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
</table>

## Storage Adapters

<table>
<tr>
<td>

<b>[worlds-libsql](https://github.com/wazootech/worlds-sdk-ts/tree/main/packages/libsql)</b><br>
[`@wazootech/worlds-libsql`](https://www.npmjs.com/package/@wazootech/worlds-libsql) — libSQL/Turso adapter

</td>
<td>

<b>[worlds-postgres](https://github.com/wazootech/worlds-sdk-ts/tree/main/packages/postgres)</b><br>
[`@wazootech/worlds-postgres`](https://www.npmjs.com/package/@wazootech/worlds-postgres) — PostgreSQL adapter

</td>
</tr>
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
<tr>
<td>

<b>[worlds-indexeddb](https://github.com/wazootech/worlds-sdk-ts/tree/main/packages/indexeddb)</b><br>
[`@wazootech/worlds-indexeddb`](https://www.npmjs.com/package/@wazootech/worlds-indexeddb) — Browser IndexedDB adapter

</td>
<td>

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

<b>[memsdk-letta](https://github.com/wazootech/memsdk-letta)</b><br>
Letta-backed adapter for memsdk

</td>
</tr>
<tr>
<td>

<b>[memsdk-worlds](https://github.com/wazootech/memsdk-worlds)</b><br>
Worlds-backed adapter for memsdk (WIP)

</td>
<td>

<b>[wazoo-memorybench](https://github.com/wazootech-archive/wazoo-memorybench)</b><br>
Pluggable benchmarking framework for memory and context systems

</td>
</tr>
</table>

Evals Sponsored by [The Little AI Company](The Little AI Company)

## Tools & CLI

<table>
<tr>
<td>

<b>[wazoo-cli](https://github.com/wazootech/wazoo-cli)</b><br>
Command-line client for the Wazoo platform

</td>
<td>

<b>[workspace-cli](https://github.com/wazootech/workspace-cli)</b><br>
[`@wazootech/workspace`](https://www.npmjs.com/package/@wazootech/workspace) — Git-native multi-repo workspace CLI

</td>
</tr>
<tr>
<td>

<b>[wiki](https://github.com/wazootech/wiki)</b><br>
Verifiable, agent-friendly CLI with SHACL validation and SPARQL querying

</td>
<td>

<b>[wiki-templates](https://github.com/wazootech/wiki-templates)</b><br>
Starter templates for Wiki CLI (Quartz, Astro, Next.js, Mintlify, and more)

</td>
</tr>
<tr>
<td>

<b>[linked-markdown](https://github.com/wazootech/linked-markdown)</b><br>
Protocol and spec for linked data through Markdown documents

</td>
<td>

<b>[linked-markdown-ts](https://github.com/wazootech/linked-markdown-ts)</b><br>
[`@wazootech/linked-markdown`](https://www.npmjs.com/package/@wazootech/linked-markdown) — TypeScript implementation

</td>
</tr>
<tr>
<td>

<b>[linked-markdown-py](https://github.com/wazootech/linked-markdown-py)</b><br>
[`linked-markdown`](https://pypi.org/project/linked-markdown/) — Python implementation

</td>
<td>

<b>[commentsh](https://github.com/EthanThatOneKid/commentsh)</b><br>
Comment Shell — run shell commands from inside code comments

</td>
</tr>
</table>

## Agent Integration

<table>
<tr>
<td>

<b>[wazoo-skills](https://github.com/wazootech-archive/wazoo-skills)</b><br>
Agent skills for coding agents (Claude Code, Cursor, OpenCode, Gemini)

</td>
</tr>
</table>

## Internal

<table>
<tr>
<td>

<b>[memory](https://github.com/wazootech/memory)</b><br>
Semantic company brain — version-controlled wiki for strategy and operations

</td>
<td>

<b>[worlds-vps](https://github.com/wazootech-archive/worlds-vps)</b><br>
VPS deployment (dormant — Docker story moved to wazoo-docker)

</td>
</tr>
<tr>
<td>

<b>[wazoo-e2e (archived)](https://github.com/wazootech-archive/wazoo-e2e)</b><br>
Archived: platform smoke QA moved to wazoo-api

</td>
<td>

<b>[memsdk-e2e](https://github.com/wazootech/memsdk-e2e)</b><br>
E2E compatibility tests for the memsdk ecosystem

</td>
</tr>
<tr>
<td>

<b>[wazoo-docker](https://github.com/wazootech-archive/wazoo-docker)</b><br>
Official Docker story: local dev stacks and SDK backend images

</td>
<td>

&nbsp;

</td>
</tr>
</table>

## Websites & Docs

[Console](https://console.wazoo.dev) · [Documentation](https://docs.wazoo.dev) · [Wazoo.dev](https://wazoo.dev)

All projects: [docs.wazoo.dev/projects](https://docs.wazoo.dev/projects)

## Community

[Discord](https://discord.gg/wpaavgRMAE) · [X/Twitter](https://x.com/wazootech) · [LinkedIn](https://www.linkedin.com/company/wazootech/) · [Instagram](https://www.instagram.com/wazootech/)

[Request access](https://forms.gle/Se2rd3Znsr4S7Xz56) to the alpha
