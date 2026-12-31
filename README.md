<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/hero-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="docs/hero-light.svg">
  <img alt="GitOps delivery drawn by orrery: GitHub Actions bumps the manifests repository, Argo CD syncs GKE, AKS and EKS behind Cloudflare, and Grafana queries them, in official icons" src="docs/hero-dark.svg" width="100%">
</picture>

# orrery

**Architecture, flow and system design diagrams with official AWS, Azure, Google Cloud, Kubernetes, GitHub and IBM icons, still or moving.**<br>
One YAML spec in; SVG, PNG, editable draw.io, a React component and an HTML viewer out.<br>
**[sagargupta.online/orrery](https://sagargupta.online/orrery/)**: every example in light and dark, with its spec and downloads.

[![CI](https://github.com/Sagargupta16/orrery/actions/workflows/ci.yml/badge.svg)](https://github.com/Sagargupta16/orrery/actions/workflows/ci.yml)
![Version](https://img.shields.io/badge/version-0.15.1-2563eb)
![Icons](https://img.shields.io/badge/official_icons-19%2C176-2563eb)
![License](https://img.shields.io/badge/license-MIT-2563eb)
[![npm](https://img.shields.io/npm/v/%40sagargupta1610%2Forrery?label=npm&color=2563eb)](https://www.npmjs.com/package/@sagargupta1610/orrery)

</div>

Ask your agent for a diagram. It writes a short text file, orrery lays it out, measures how it will look where you show it, and draws it with the vendors' own icons.

<p>
<picture>
  <source media="(max-width: 899px) and (prefers-color-scheme: dark)" srcset="docs/readme/install-dark-phone.svg">
  <source media="(max-width: 899px)" srcset="docs/readme/install-light-phone.svg">
  <source media="(prefers-color-scheme: dark)" srcset="docs/readme/install-dark.svg">
  <img src="docs/readme/install-light.svg" width="880" alt="Left, a terminal: claude plugin install orrery --marketplace Sagargupta16/orrery adds the marketplace and installs the plugin. Now in Claude Code: the orrery skill, the commands draw, review, doc and import-image, 9 agents and the hooks. Right, someone asks Claude Code: draw the architecture of this repo. The orrery skill loads, reads the code, gets the plan confirmed with 7 nodes and 6 flows, writes architecture.yaml, measures it with a score of 98.8 out of 100, and draws architecture.svg. A part of that diagram is shown: a Lambda function puts an item in a DynamoDB table and sends a message to an SQS queue.">
</picture>
</p>

```bash
claude plugin install orrery --marketplace Sagargupta16/orrery
```

Then ask: "draw the architecture of this repo". For Codex, Grok Build, GitHub Copilot, Gemini CLI, Kiro, a terminal or a pull request, open the matching part of [Install](#install).

**[How it works](#how-it-works) | [Install](#install) | [Write one yourself](#quick-start) | [Examples](#examples) | [What it draws](#what-you-get) | [The review](#a-review-board-that-measures-before-it-judges) | [Commands](#commands) | [Icons](#icon-packs)**

## How it works

<p>
<picture>
  <source media="(max-width: 899px) and (prefers-color-scheme: dark)" srcset="docs/how-it-works-phone-dark.svg">
  <source media="(max-width: 899px)" srcset="docs/how-it-works-phone-light.svg">
  <source media="(prefers-color-scheme: dark)" srcset="docs/how-it-works-dark.svg">
  <img src="docs/how-it-works-light.svg" width="880" alt="How orrery works, in eight steps. Your agent reads your code and writes diagram.yaml. The orrery CLI validates it and answers with errors and their fix, lays it out without coordinates, and measures it with six scores at 880 px. A patch goes back to the spec. Then it renders with the bundled official icons of AWS, Azure, Google Cloud and Kubernetes, to SVG, PNG, draw.io, React TSX and HTML.">
</picture>
</p>

1. **Your agent reads the code** and the infrastructure, and shows you the plan: services, boundaries, flows, and what it leaves out. You confirm it before a spec exists.
2. **It writes a YAML spec, never coordinates.** The validator answers with the fix for each mistake, and the layout engine places and routes everything.
3. **orrery measures the picture** at the width your readers see: overlaps, crossings, text size, contrast and the vendor's rules, as six scores. A fix is kept only when the score rises and no hard count goes up.
4. **Every format comes from that one spec.** Change a line, render again, and all of them follow.

orrery drew and animated this picture itself: [docs/how-it-works.yaml](docs/how-it-works.yaml) with `animate: relay`.

## Install

<details open>
<summary><b>Claude Code</b></summary>

```bash
claude plugin install orrery --marketplace Sagargupta16/orrery
```

In a shell this needs Claude Code 2.1.292 or later. Inside a session, from 2.1.275 on:

```
/plugin install orrery --marketplace Sagargupta16/orrery
```

In an older version, two commands:

```
/plugin marketplace add Sagargupta16/orrery
/plugin install orrery@orrery
```

Ask in your own words, or call a command:

| Command | Does |
| --- | --- |
| `/orrery:draw <what to draw>` | Plans the figure from your code, asks you to confirm, drafts it and runs the review. |
| `/orrery:review <spec> [width]` | Measures a spec, has reviewer agents read the picture, and keeps the patches that raise the score. |
| `/orrery:doc <topic>` | Writes a design document with one figure per aspect, as HTML, Markdown or Word. |
| `/orrery:import-image <picture>` | Turns a whiteboard photo or a screenshot of a diagram into a spec. |

The plugin also brings the agents that plan, draw and review, and hooks that validate every spec the moment it is written. [Agents that draw from your code](#agents-that-draw-from-your-code) says who does what.

</details>

<details>
<summary><b>Command line, with npx</b></summary>

```bash
npx @sagargupta1610/orrery doctor
npx @sagargupta1610/orrery init aws-three-tier -o diagram.yaml
npx @sagargupta1610/orrery render diagram.yaml -f all --theme both --skin classic --static
npx @sagargupta1610/orrery review diagram.yaml
```

Node.js 22 or newer is all it needs. The npm version comes out with each GitHub release and can be behind `main`; the npm badge at the top shows it, `npx @sagargupta1610/orrery --help` prints it. What needs a newer one than 0.12.2:

- **0.14.0**: the white, still look as the default. Before it, a diagram came out dark and moving unless `--skin classic --theme light --static` (or the same keys in the spec) said otherwise.
- **0.13.0**: `import mermaid` for sequence, ER, state and Gantt diagrams, several specs in one `validate` or `render`, `review --view`, `diff --scale`, specs written inside a `doc` document, and the limits of the MCP server.
- **The icon counts on this page**: they are the catalogs on `main`. 0.12.2 has 373 fewer, seven of them for Azure.

`main` runs from a clone, with nothing to install:

```bash
git clone https://github.com/Sagargupta16/orrery
node orrery/skills/orrery/scripts/orrery.mjs doctor
```

</details>

<details>
<summary><b>GitHub Action, in pull requests</b></summary>

The repository is also a GitHub Action. It validates, renders and reviews every spec, draws what changed in the specs a pull request touches, and keeps one comment on the pull request with the scores and a link to the pictures:

```yaml
on: pull_request
permissions:
  contents: read
  pull-requests: write
jobs:
  diagrams:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v7
      - uses: Sagargupta16/orrery@3e72d97b9f5af8bfb12ffe2463ecfb39f5ae0f4f # v0.12.2
        with:
          specs: docs/**/*.yaml   # git pathspec globs, one per line
          fail-on: error          # or warning, or review (fail when the review does not pass)
```

It runs the npm version of its own release, so pin a [release](https://github.com/Sagargupta16/orrery/releases) and not `main`. `v0.12.2` is the newest one. It runs `npx` inside the pull request's checkout and draws the older look (dark and moving); both changed after it, so move the pin when the next release is out. `width`, `comment`, `version` and `token` are in [action.yml](action.yml).

</details>

<details>
<summary><b>Codex, Grok Build, GitHub Copilot, Gemini CLI, Kiro and other agents</b></summary>

```bash
npx skills add Sagargupta16/orrery            # asks which agents you use
npx skills add Sagargupta16/orrery -a codex   # or name one
```

| Agent | `-a` | Lands in |
| --- | --- | --- |
| [Codex](https://learn.chatgpt.com/docs/build-skills) | `codex` | `.agents/skills/` |
| [Grok Build](https://docs.grok.com/build/agents-window/skills) (formerly Cursor) | `grok` | `.agents/skills/` |
| [GitHub Copilot](https://docs.github.com/en/copilot/concepts/customizations/agent-skills) | `github-copilot` | `.agents/skills/` |
| Gemini CLI | `gemini-cli` | `.agents/skills/` |
| [Kiro](https://kiro.dev/docs/skills/) | `kiro-cli` | `.agents/skills/` |
| Claude Code, without the plugin | `claude-code` | `.claude/skills/` |

Then ask for a diagram in your own words. `$orrery` calls the skill by name in Codex, `/orrery` in Claude Code. Any other agent that reads [Agent Skills](https://agentskills.io) works the same way.

**What you have without the plugin:** the skill folder is complete, with the CLI, the layout engine, the bundled icons, every example and the review rubrics, so drawing, measuring and all formats work. **What is missing:** the `/orrery:` commands, the agents and the hooks. Your agent does the planning and the review passes itself, one after another, as the skill tells it to, and it has to run `validate` where the hook would have done it.

Two other ways in. Both take the newest release, where the command above takes `main`:

```bash
gh skill install Sagargupta16/orrery orrery                        # GitHub CLI, any agent it supports
gemini extensions install https://github.com/Sagargupta16/orrery   # Gemini CLI extension
```

</details>

<details>
<summary><b>MCP server</b></summary>

For any client that speaks the Model Context Protocol. Its tools: authoring guide, validate, render, review, describe, icon search, templates, patch candidates, draw.io link.

```json
{ "mcpServers": { "orrery": { "command": "npx", "args": ["-y", "@sagargupta1610/orrery", "mcp"] } } }
```

That block goes in `.mcp.json` for Claude Code, `~/.gemini/settings.json` for Gemini CLI, `.cursor/mcp.json` for [Grok Build](https://docs.grok.com/build/agents-window/mcp) and `.kiro/settings/mcp.json` for Kiro; Codex takes `[mcp_servers.orrery]` with `command = "npx"` and `args = ["-y", "@sagargupta1610/orrery", "mcp"]` in `~/.codex/config.toml`.

Or let orrery write the entry:

```bash
npx @sagargupta1610/orrery mcp install claude-code
```

It takes `claude-code`, `claude-desktop`, `cursor` for Grok Build, `vscode`, `gemini`, `codex` or `kiro`, and keeps every other server in the file. It writes to the project, or with `user` for every project; for Claude Desktop and Codex your user file is the default.

Each release publishes the server to the MCP Registry as `io.github.Sagargupta16/orrery` and attaches an `.mcpb` bundle for one-click install in Claude Desktop. In hosts that support MCP Apps, a rendered diagram opens in an inline viewer. `orrery mcp --port 8765` serves the same tools over HTTP on 127.0.0.1, where specs are passed as text and nothing is read from or written to disk; a request body over 16 MB gets 413, and past 4 waiting calls the next gets 503. Over either transport a spec may be up to 1 MB with at most 2000 nodes and edges, and a result carries at most 8 MB of outputs.

</details>

## Quick start

Ask your agent for a diagram ("draw the architecture of this repo", "a three-tier web app on AWS across two Availability Zones", "turn this Mermaid flowchart into a Google Cloud diagram"). It writes a spec, validates it, renders it and checks the picture. Or write one yourself:

```yaml
title: Orders API
direction: right
groups:
  cloud:  { type: aws:cloud }
  region: { type: aws:region, label: eu-west-1, in: cloud }
nodes:
  users: { icon: aws:users, label: Customers }
  api:   { icon: aws:api-gateway, in: region }
  fn:    { icon: aws:lambda, label: Create order, in: region }
  table: { icon: aws:dynamodb, label: Orders, in: region }
edges:
  - users -> api: HTTPS
  - api -> fn -> table
```

From a clone (with npm, `npx @sagargupta1610/orrery` in place of `node ...mjs`):

```bash
node skills/orrery/scripts/orrery.mjs render orders.yaml -f svg,png
```

Labels default to the official service names, so `{ icon: aws:lambda }` reads "AWS Lambda". Edges use arrows: `->` solid, `-->` dashed, `..>` dotted, `==>` thick, `<->` both ways, `a -> b, c` to fan out. The full format is in [spec.md](skills/orrery/references/spec.md).

## What you get

| | |
| --- | --- |
| **Architecture** | AWS, Azure, Google Cloud, Kubernetes, IBM Cloud, C4 and system design, in each vendor's own group styles |
| **Flows** | Flowchart (ISO 5807), business process (BPMN 2.0), state machine (UML), org chart or tree, mind map, customer journey |
| **Data and time** | Data model with crow's foot relationships, sequence diagram, roadmap timeline |
| **Starts from** | A sentence, your code, Terraform, CloudFormation, CDK, Docker Compose, Kubernetes manifests, SQL, Mermaid, or a picture orrery drew |
| **Comes out as** | SVG, PNG, `.drawio`, `.drawio.svg`, React TSX, HTML viewer, Mermaid text, sequence diagram of the main path |

The diagram at the top is [docs/hero.yaml](docs/hero.yaml): 42 lines of YAML, laid out and rendered by orrery with no style keys at all. That default follows each vendor's own diagram rules: a white background (or the dark theme when your page is dark), every icon in its own colors, labels under the icons, open arrowheads on orthogonal lines, and no animation. The custom `stage` skin, with its lit tiles and a packet running the main path, and motion in the classic skin are opt-in: `skin: stage`, `animate: packets`, or `--skin stage` and `--animate packets` on the command line.

<details>
<summary><b>Every feature, one by one</b></summary>

- **Official, current icons only.** 19,176 icons: AWS (810), Azure (643), Google Cloud (233), Kubernetes (40), GitHub Octicons (410) and IBM Carbon (2,789), plus 5,618 tech logos, 7,106 neutral symbols and Phosphor (1,527) in six weights for system design and business flows; your own SVGs work too, as `local:` icons drawn and checked with `orrery icons new` and `icons check`. The cloud packs are rebuilt from each vendor's own download, pinned by checksum. Google Cloud products get the icon Google's 2026 guide assigns them; deprecated sets and unofficial redraws of cloud icons are left out.
- **Official conventions.** AWS groups follow the AWS Architecture Icons deck (borders, dashes, corner tiles, label placement, open arrowheads, numbered callouts); Google Cloud and Azure groups are measured from their own reference diagrams. Every value cites its source in [styles.md](skills/orrery/references/styles.md).
- **Business flows too.** `kind:` turns the same spec into an ISO 5807 flowchart, a BPMN 2.0 process with pools, lanes and message flows, a UML state machine, an org chart, a two-sided mind map or a customer journey map with an emotion curve. In the opt-in stage skin a process plays as a BPMN token: it splits at parallel gateways, waits at the join and follows the yes branch.
- **Data models, sequences and roadmaps.** `kind: er` draws tables with typed, keyed rows and crow's foot relationships that meet the rows they join, and `orrery import sql` starts one from your `CREATE TABLE` statements. `kind: sequence` draws a call flow message by message, with replies dashed, activation bars and loop or alt fragments, played in order. `kind: timeline` draws a roadmap by month, quarter or year: lanes, status-styled bars, milestones, dependency arrows and a today marker.
- **Automatic layout you can steer.** The Eclipse Layout Kernel places nested boundaries, routes edges at right angles, joins fan-in and fan-out into trunks and keeps the order you wrote unless that would cross edges. No coordinates to write; when you want a say, `rank: first`, `align: <node>`, `cols: 2` on a group and `layout: { aspect: 4:3 }` pin a node's place in the flow, line nodes up, grid a group's children and keep a figure compact enough to read in a README.
- **One spec, many figures.** `views:` draws an overview and its details from one source (`render --view all`), so they cannot drift apart; `classes:` share presets, `include:` pulls in a frame every figure shares, and `tags:` color and restyle what they mark, with a legend row each.
- **Diagrams that stay true to the code.** `orrery import` starts a spec from Terraform, CloudFormation or CDK output, Docker Compose, Kubernetes manifests or a Mermaid flowchart, sequence, ER, state or gantt diagram, with every node's `evidence:` (the file, line and identifier it came from). `orrery verify` fails when a piece of evidence no longer exists, and `--link` makes each node a commit-pinned link to its code. `orrery diff` shows what changed between two versions as a colored picture, and the GitHub Action posts it, with the review, on every pull request.
- **Diagrams that move when asked.** Still by default, as the vendors draw them. `animate: packets` sends a packet along every edge at one speed and plays the main path as a story, line styles stay as drawn; `animate: flow` gives marching dashes; `skin: stage` animates with relay unless `animate` says otherwise.
- **Two skins, one layout.** The default, `skin: classic`, follows each vendor's own diagram style (white background, icons in their own colors, labels under icons, open arrowheads, orthogonal lines, no animation), for docs that must match the AWS, Azure or Google Cloud deck. The opt-in `stage` skin (`skin: stage`) draws every diagram as an animated scene, dark with `theme: dark`: a hairline grid with one tint, ink tiles with each icon in a muted share of its own vendor color, mono caps labels, dim wires and one story that plays along them. Every position stays the same; light and dark.
- **Eight outputs from one spec.** SVG for READMEs and docs, PNG for slides and chat (3x by default, sharp when zoomed), `.drawio` you can keep editing, `.drawio.svg` (one file that shows as an image anywhere and opens as an editable diagram in draw.io), a TSX component for React sites, a standalone HTML viewer with dark mode, pan and pinch zoom, Mermaid text for wikis that draw only Mermaid, and a sequence diagram of the main path. Every SVG and PNG carries its own spec, so `orrery import picture` turns a picture back into an editable diagram. `orrery doc` puts the figures into a design document as HTML, Markdown or Word.
- **Made for agents.** A skill with a fast path and authoring rules, a JSON Schema, 482 short aliases (`aws:s3`, `azure:aks`, `k8s:deploy`, and business names such as `generic:invoice` and `generic:approval`), ranked icon search, a validator whose every finding names the subject and the fix, an MCP server for clients without skills, and agents that plan a diagram from your code and check it against it.
- **No install.** The CLI, layout engine, PNG renderer, fonts and the official cloud packs ship in the skill folder (12 MB). Logo and glyph sets are not copied in: they load from their own npm libraries the first time a diagram uses them, verified by checksum and cached. Node.js 22 or newer is all it needs.

</details>

## Examples

[`aws-three-tier`](skills/orrery/examples/aws-three-tier.yaml): a VPC across two Availability Zones with public, web and data subnets and an Auto Scaling group drawn across both zones, in the AWS deck's own group styles.

<a href="examples/aws-three-tier.svg"><img src="examples/aws-three-tier.svg" alt="Three-tier web application on AWS across two Availability Zones"></a>

That is one of 77 reference diagrams across AWS (from agents on Bedrock AgentCore to disaster recovery, threat detection, network inspection, migration and contact centers), Azure, Google Cloud, IBM Cloud, Kubernetes, AI and ML, data platforms, CI/CD, C4, system design and business flows (flowcharts, a BPMN process, swimlanes, a state machine, an org chart, a mind map and a customer journey), each rendered from a spec in [skills/orrery/examples](skills/orrery/examples) and checked against the renderer by CI. Browse them all in light and dark, with each spec and every output to download, at **[sagargupta.online/orrery/gallery](https://sagargupta.online/orrery/gallery/)**, or in [examples/README.md](examples/README.md) with the command that renders each one. `orrery init <name>` copies any of them as a starting point.

## Validation that tells you the fix

```text
$ orrery validate orders.yaml
error DG101 node "fn" uses unknown icon "aws:lamda" {"node":"fn","icon":"aws:lamda"}
      fix: use icon "aws:lambda"
      fix: run `orrery icons search lamda`
error DG108 unknown key "lable" in node "db" {"where":"node \"db\"","key":"lable"}
      fix: rename "lable" to "label"
failed: 2 error(s), 0 warning(s)
```

Spec errors (DG1xx) stop the render; composition warnings (DG2xx: an edge through a node, colliding labels, a diagram too wide to read) keep it going unless `--strict` is set. `render --json` writes every file atomically and prints a receipt with the size and SHA-256 of each output.

## A review board that measures before it judges

`orrery review` looks at the diagram at the width readers see it (880 px for a README column) and scores six dimensions: official conventions, layout, grid, arrows and flow, overlap, and size and quality.

```text
$ git show v0.2.1:skills/stackdraw/examples/gitops-kubernetes.yaml > gitops-0.2.yaml
$ orrery review gitops-0.2.yaml --width 880
review gitops-0.2: 1996x850 in a 880px column, seen at 880x375 (scale 0.44, light)
score 84.6/100  FAIL (pass = no blocker or major and score >= 85)
...
blocker quality.label-size node labels render at 5.73px at this width (1996px canvas shown at 0.44x)
        fix: use direction: down so the diagram is narrower
```

That is an example as orrery 0.2 shipped it (the project was called stackdraw then), measured with today's rules. [Today's version](skills/orrery/examples/gitops-kubernetes.yaml) went through the review loop, runs top to bottom so its labels show at full size in the README column, and scores 99.7.

<details>
<summary><b>How the loop decides</b></summary>

In Claude Code, `/orrery:review <spec>` runs the full loop. Code measures everything that can be counted: overlaps, crossings, alignment, zig-zags and avoidable bends, lines that skim an icon, empty or lopsided groups, text size and contrast at display width. Read-only agents run in parallel and judge what cannot be counted:

- `conventions-reviewer` checks the vendor's own rules, quoted from the AWS deck, Azure Well-Architected, Google's icon guide and the C4 notation.
- `flow-reviewer` checks the story the arrows tell.
- `legibility-reviewer` reads the PNG at display size.
- `accuracy-reviewer` checks the diagram against the code and infrastructure it shows, when there is any.

A finding counts only if it cites a measured value, a vendor rule or a source line. Each round, `patch-proposer` agents write two to four candidate patch sets and `orrery patch` tries them all at once; a round is kept only when the best candidate raises the score and no hard count goes up; the loop stops after three rounds or two without progress. Vision models are weak at counting overlaps and intersections, so they never decide those. The rubrics live in [references/review](skills/orrery/references/review/loop.md), so the same passes run inline anywhere the skill is installed without subagents.

</details>

## Agents that draw from your code

In Claude Code, `/orrery:draw <what to draw>` starts from the request and the system itself. A planner reads the code and ties every box and arrow to a file and a line, you confirm the list, authors draft the figure, and a reviewer that does not see the planner's reasoning checks the drawing against the sources.

<details>
<summary><b>Which agent does what</b></summary>

The `kind-router` agent decides which kind each figure is (architecture, flowchart, BPMN process, state machine, tree, mind map, customer journey, data model, sequence or timeline), the closest template and up to three framings, and lists anything no kind can draw with a workaround. When there is code or infrastructure, the `planner` agent reads the infrastructure and code (Terraform, CloudFormation, SAM, CDK output, Kubernetes, Compose, the handlers) and returns every service, boundary and flow with the file and line it came from, marking which flows the infrastructure declares and which the code only implies, plus what it leaves out and why. You confirm that list before any spec exists. `diagram-author` agents then write the specs; a figure of more than 8 nodes is drafted three times (never more than four), one framing each, and the draft with the fewest overlaps, crossings and edges through nodes, then the best score, is kept by measurement alone. Then the spec is validated and run through the review board, where a fourth reviewer, `accuracy-reviewer`, checks the drawing against the sources on its own: invented nodes, dependencies drawn as traffic, arrows pointing the wrong way, services in the wrong subnet. It never sees the planner's reasoning, so it cannot inherit its mistakes.

`/orrery:doc <topic>` writes a design document: the planner picks one figure per aspect (overview, request path, data, deployment, failure handling), `diagram-author` agents draw them in parallel, each is reviewed, and `orrery doc` builds the Markdown into HTML or Word with numbered figures.

Fixes are measured, not argued: `patch-proposer` agents write candidate patch sets under different strategies (fewer arrows, a different structure, better words, the vendor's rules), and `orrery patch` reviews each candidate on its own copy and keeps only the one that scores best without making anything worse. A plugin hook validates every spec the moment an agent writes it, so errors come back with their fixes before anything renders, and a SubagentStop gate sends `diagram-author` and `image-importer` back to work, at most twice, until their spec passes `validate --strict` (and, for `diagram-author`, the measured review). The planning and accuracy rules live in [planning.md](skills/orrery/references/planning.md) and [accuracy.md](skills/orrery/references/review/accuracy.md), so clients without subagents run the same passes in order.

</details>

## Editors and the browser

`orrery lsp` is a language server for spec files: findings on the characters they are about, their fixes as quick fixes, and completion for icon ids, group types and ids. [editors/vscode](editors/vscode/README.md) is a thin VS Code client for it, and any editor that speaks the Language Server Protocol can use the same server. The [playground](https://sagargupta.online/orrery/play/) runs the CLI's own parser, layout, renderers and review in the browser: edit a spec, watch it redraw, download every format, or share a link that carries the spec.

## Commands

The five you need first: `init` copies an example, `validate` finds mistakes and says the fix, `render` draws, `review` scores, `icons search` finds an icon id. `orrery` stands for `npx @sagargupta1610/orrery` or `node <skill folder>/scripts/orrery.mjs`.

<details>
<summary><b>All commands and their options</b></summary>

| Command | Does |
| --- | --- |
| `render <spec> [-o base] [-f svg,png,drawio,drawio.svg,tsx,html,mmd,sequence.svg\|all] [--theme light\|dark\|both] [--skin classic\|stage] [--animate packets\|flow\|relay\|none] [--static] [--view <name>\|all]` | Validate, lay out, render; `--view` draws one of the spec's views, or every view as its own file. |
| `watch <spec> [-o base] [-f svg,png] [--review]` | Render again on every save of the spec, its local icons or its includes, and print the review score each time with `--review`. One spec per watch. |
| `validate <spec...> [--strict] [--json]` | Spec errors and composition warnings, each with fixes; `render` and `validate` take several specs at once (with `-o` a folder). |
| `review <spec> [--width 880] [--theme light\|dark] [--view <name>\|all] [--strict] [--json]` | Score the diagram (or its views) at the width readers see it, at least 200 px; writes `<base>.review.json` and a PNG at that width (plus `<base>.review.look.png`, scaled to fit 1568 px, when that PNG is larger). |
| `patch <spec> <candidates.json> [-o best.yaml] [--width 880]` | Try several candidate patch sets at once, each reviewed on its own copy; keeps the best one that improves the score, with comments and formatting untouched. |
| `doc <design.md> [-f html,md,docx]` | Build a design document: each `<!-- orrery: spec.yaml \| Caption -->` line, or ` ```orrery ` fence holding a spec, becomes a numbered figure (inline SVG in HTML, image files next to Markdown, a picture in Word). |
| `mcp [--port 8765]` | Serve the commands as Model Context Protocol tools over stdio, or HTTP on 127.0.0.1. |
| `mcp install <client> [project\|user] [--force]`, `mcp install --list` | Write the orrery server entry into a client's MCP config, keeping the rest of the file. |
| `diff <before> <after> [-o changes.svg] [--scale 2] [--json]` | What changed between two specs (`git:<ref>:<path>` reads one from git; a ref may not start with `-`): added, removed, renamed and changed nodes, groups and edges, as text, JSON or the new diagram with the changes colored. |
| `verify <spec> [--link] [--commit <sha>] [--json]` | Check that every `evidence:` still points at a real file, line and identifier inside the repository; `--link` sets each node's `url` to a commit-pinned permalink and lists the nodes it skipped (a file not in the commit or changed since, a node from an include). |
| `describe <spec> [--json]` | A plain-text account of the laid-out diagram: groups, nodes, where they sit and what connects to what. |
| `lsp` | The language server for editors, over stdio. |
| `icons search <words> [--pack aws]` | Ranked icon ids with official names. |
| `icons show <id>`, `icons list`, `icons packs` | Browse the catalog and its sources. |
| `icons fetch` | Download and cache the logo and glyph libraries for offline renders. |
| `icons new <name>`, `icons check <file.svg>`, `icons adopt <file.svg> --name <name>` | Draw your own icon on the 24 grid, check it against the drawing rules with a contact sheet in both skins and themes, or bring in someone's SVG as a clean `local:` icon. |
| `styles` | Every group type and node shape. |
| `init [template]` | Start from one of the examples. |
| `import <mermaid\|terraform\|cloudformation\|cdk\|compose\|kubernetes\|sql\|picture> <file> [-o diagram.yaml]` | Start a spec from a Mermaid flowchart, sequence, ER, state or gantt diagram, Terraform, a CloudFormation or CDK template, a Compose file, Kubernetes manifests or a SQL schema (each node with its `evidence:`), or read the spec back out of an SVG or PNG orrery drew. |
| `doctor`, `demo` | Check the install; render every example. |

</details>

## Icon packs

| Pack | Icons | Source | Ships |
| --- | ---: | --- | --- |
| `aws` | 810 | [AWS Architecture Icons](https://aws.amazon.com/architecture/icons/), 2026-07-31 package | bundled |
| `azure` | 643 | [Azure Architecture Icons](https://learn.microsoft.com/en-us/azure/architecture/icons/) V25 | bundled |
| `gcp` | 233 | [Google Cloud icons](https://cloud.google.com/icons), core and category icons mapped to products as in Google's May 2026 guide | bundled |
| `k8s` | 40 | [Kubernetes community icons](https://github.com/kubernetes/community/tree/master/icons) | bundled |
| `github` | 410 | [GitHub Octicons](https://primer.style/octicons) | npm `@primer/octicons` |
| `ibm` | 2,789 | [IBM Carbon icons](https://carbondesignsystem.com/elements/icons/library/), IBM's diagram node icons and product glyphs | npm `@iconify-json/carbon` |
| `logos` | 2,254 | [SVG Logos](https://github.com/gilbarbara/logos) | npm `@iconify-json/logos` |
| `si` | 3,364 | [Simple Icons](https://simpleicons.org) | npm `@iconify-json/simple-icons` |
| `tabler` | 7,106 | [Tabler Icons](https://tabler.io/icons) | npm `@iconify-json/tabler` |
| `ph` | 1,527 | [Phosphor Icons](https://phosphoricons.com), six weights by suffix (`ph:handshake-duotone`) | npm `@iconify-json/ph` |

Bundled packs exist only as vendor downloads, so they ship with the skill and work offline. The npm sets load at render time from a local `node_modules`, the user cache or jsDelivr, checked against a pinned SHA-256; `orrery icons fetch` caches them ahead of time, and [icons.md](skills/orrery/references/icons.md#where-icons-load-from) has the details. Renovate's monthly dependency PR also checks the vendors' pages for new releases and carries the updated packs. Icons, logos and trademarks belong to their owners and are used under the terms listed in [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md); the AWS, Microsoft and Google terms allow them in architecture diagrams.

## Community

Made a diagram with orrery? Share it in [Show and tell](https://github.com/Sagargupta16/orrery/discussions/categories/show-and-tell). Questions go to [Q&A](https://github.com/Sagargupta16/orrery/discussions/categories/q-a), and requests for icons, examples, outputs or styles to [Ideas](https://github.com/Sagargupta16/orrery/discussions/categories/ideas). Found a bug? Open an [issue](https://github.com/Sagargupta16/orrery/issues). If orrery saved you a diagram, a star helps other people find it.

## Development

```bash
pnpm install
pnpm lint
pnpm typecheck
pnpm test
pnpm build                       # src/ -> skills/orrery/scripts/orrery.mjs
pnpm gallery                     # re-render examples/ and docs/
python scripts/build_pictures.py # redraw the install picture (docs/readme/)
node scripts/check-repo.mjs      # dashes, links, counts, doc snippets, gallery freshness
pnpm sync-icons                  # rebuild icon catalogs (--latest re-pins new vendor releases)
node scripts/pack-npm.mjs        # stage the npm package in out/npm (a GitHub release publishes it)
```

See [CONTRIBUTING.md](CONTRIBUTING.md) for how the pieces fit and [SECURITY.md](SECURITY.md) for reporting issues.

## License

Code and docs: [MIT](LICENSE). Icons, fonts and the vendored engines keep their own licenses: [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md).
