# Erik Rekola

I help people make their websites and APIs work with AI agents. I run [turva.dev](https://turva.dev), where I test what an agent can access and work out what needs changing when it gets stuck.

Alongside the audits I build the tools below. Their code is open source, so you can try them on your own site or see how my site works.

## What I do

Audit, advisory, implementation, MCP server security test, agent operations and MCP server design. Active security testing is an add-on to the audit, priced by quote.

## Start here

| Project | What it does | Try it |
| --- | --- | --- |
| [markdown-parity-check](https://github.com/turva-dev/markdown-parity-check) | Compares the main content of HTML and Markdown pages, with source locations for differences and JSON output for CI. | [npm package](https://www.npmjs.com/package/markdown-parity-check) · [Hosted check, turva.dev pages only](https://turva.dev/markdown-parity-check) |
| [llms-txt-validator](https://github.com/turva-dev/llms-txt-validator) | Checks llms.txt structure from the command line or Node, with JSON output for CI. | [npm package](https://www.npmjs.com/package/turva-llms-txt-validator) · [Hosted validator](https://turva.dev/llms-txt-validator) |
| [turva-worker](https://github.com/turva-dev/turva-worker) | Runs my website, serving HTML and Markdown from shared content sources. It also publishes the site's discovery metadata. | [Live site](https://turva.dev) |
| [turva-mcp](https://github.com/turva-dev/turva-mcp) | Gives MCP clients read-only access to turva.dev's published information and evidence. | [Connect your client](https://github.com/turva-dev/turva-mcp#connect) |

The two command-line tools are available on npm. With Node.js 22 or newer installed, replace the example addresses with your own domain and page:

```sh
npx --yes turva-llms-txt-validator example.com
npx --yes markdown-parity-check --url https://example.com/page
```

The first command checks llms.txt structure. The second compares a page's HTML and Markdown responses. For a separate Markdown address, add `--markdown-url https://example.com/page.md` to the second command. Use the command for your own site, since the hosted comparison only accepts turva.dev pages.

## My website is part of the work

I use turva.dev as a reference implementation. Its [source code and verification instructions](https://github.com/turva-dev/turva-worker) are public, along with [dated measurements and their limits](https://github.com/turva-dev/turva-worker#scanner-results). Anyone can repeat the public checks.

On 2026-12-08, turva.dev scored 100/100 and reached Level 5 on [isitagentready.com](https://isitagentready.com/). It scored 98/100 on the [Internet.nl website test](https://internet.nl/site/turva.dev/) and 90/100 on its [email test](https://internet.nl/mail/turva.dev/). Hardenize passed all 24 categories on its [public report](https://www.hardenize.com/report/turva.dev), and all of these readings are from that one day.

## Guides and writing

I write about what I build and what happens when agents try to use websites. Some places to start:

- [llms.txt explained](https://turva.dev/guides/llms-txt).
- [The /.well-known directory for agent discovery](https://turva.dev/guides/well-known-for-agents).
- [What a website and API agent-readiness audit covers](https://turva.dev/guides/agent-readiness-audit).
- [My own site is my proof of work](https://turva.dev/blog/my-own-site-is-my-proof-of-work).
- [HTML and Markdown can disagree](https://turva.dev/blog/html-and-markdown-can-disagree).
- [Thirty-day follow-up: 201 comparable readings from 210 sites](https://turva.dev/blog/thirty-days-after-the-brief).
- [Website agent readiness, measured on 567 company sites](https://turva.dev/blog/website-agent-readiness-567-sites).

[All guides](https://turva.dev/guides) · [All writing](https://turva.dev/blog)

## How I work

I'm based in Tampere, Finland. I lost my ability to speak in an accident, so there are no calls or meetings and I work only in writing. I explain the findings so the people maintaining a site can follow the reasoning and test the changes themselves.

Send me your website and tell me what you're trying to do. That's enough to start: [info@turva.dev](mailto:info@turva.dev).

[Website](https://turva.dev) · [LinkedIn](https://www.linkedin.com/in/erikrekola/)
