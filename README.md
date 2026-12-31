# Makeitship plugin

Put work on your Makeitship board as tasks — for you, for your agent, or for the Makeitship team — and follow it, from the agent you already use. The plugin adds the Makeitship MCP server and its skills; approving the connection happens in your browser the first time — no keys to paste.

## Claude Code

```
/plugin marketplace add ai-lab-development-bot/makeitship-plugin
/plugin install makeitship@makeitship
```

Then `/mcp`, pick `makeitship`, and approve the connection when it opens platform.makeitship.com.

## Codex

```
codex plugin marketplace add ai-lab-development-bot/makeitship-plugin
codex plugin add makeitship@makeitship
codex mcp login makeitship
```

## Removing

`/plugin uninstall makeitship@makeitship` in Claude Code, `codex plugin remove makeitship@makeitship` in Codex — the server goes with the plugin. A server you added by hand: `claude mcp remove makeitship` / `codex mcp remove makeitship`.

## Board skills

- `create-task` — makes a well-formed task on your board from the conversation: decides whether it is a feature, an enhancement or a bug, investigates what the product does today and what the request entails — in the code when the agent is in the repository, otherwise in the running product through a browser (the way `web-ui-exploratory-qa` opens it), settles the open decisions with you as propositions, and writes the task in the format its type needs (a defect is reported differently from a feature). A decision you already took, or a document you bring, is taken as settled and linked, not reopened. Who does the task is a separate question.
- `work-on-task` — takes a task from the board through to its outcome: reads it and its insight, moves it into work, writes a local implementation plan in which every insight point is a step at its stage, builds, closes every point, and moves the task to done, to review (a pull request or a test build waiting for a check) or leaves it in progress.
- `setup-publishing` — sets up Makeitship's Publish for a project once GitHub is connected on the Releases page: the deploy files for Vercel, Netlify or Cloudflare Workers, a staging copy on the host, the host's key in GitHub and its own deploys turned off — each host step checked against the host's current docs first — then checks the work with the platform's own readiness checks (a bundled script; needs Node) and asks Makeitship to check again until Publish is on. It never merges into the production branch or asks for a key in the chat; a hard case goes to a Makeitship expert as a task.
- `work-with-insights` — reads a task's Development Insights (the points the team's catalog raised for it, each with what to do and why), every point part of the work: each taken critically, placed at its stage, done through the skill it names or disputed with a reason, and reported on; a task from the board is never worked without its insight.
- `track-tasks` — reads the board by its own statuses, what a task says, what it is linked to (sub-tasks, a parent, what blocks it, related tasks, the links on it) and its replies; a comment back, a move between columns, a link between two tasks, a pull request or document attached to one.
- `expert-delegate` — reviews an expert handover on the original task and confirms after you approve it. When work exists, it reviews any directions and progress comment. It uses `create-task` when the request needs an original task.

These skills need the server connected; without it they say so. The board's statuses are your workspace's own (rename, recolour, add your own under Task settings in the dashboard).

## Engineering skills

Development know-how the agent picks up on its own when the task calls for it. These need nothing from Makeitship: no server, no account — each works on its own in any repository.

- `unit-testing` — works out what a unit promises and writes or judges its tests against that: asserts the contract, leaves accidents alone, catches assertions that pass whatever the code does.
- `integration-testing` — holds several real parts to what they jointly promise (a flow and its database, components and their store), mocking only where the slice's own code ends. Builds on `unit-testing`.
- `web-ui-exploratory-qa` — explores a running web app in a real browser the way an experienced tester would, screen by screen and in both themes, against the design — the direction chosen on the `design-directions` canvas, or a Figma file — or by experience — what a person would notice, not pixel-perfect verification: fixes the obvious styling slips itself and hands over everything that touches what users see or do as a defect with a proposed fix and its consequence. Drives the browser through the Playwright CLI — nothing to install into the agent, the same locally and in a cloud session (in Codex, outside its sandbox) — and needs the Figma MCP only when the design is in Figma; the skill walks through the setup.
- `design-directions` — when something is easier judged by looking at it (a screen, a flow, a component, or ideas for an illustration to choose between), puts several genuinely different directions side by side on a canvas, built from your product's own look, recommends one and iterates with you until one wins. Also a required step before any change people will see is built (`create-task`, `work-on-task`): the look is picked on the canvas first unless you decline it; a mock-up illustrates a task and never replaces its text.
- `create-asset` — makes any visual asset a request calls for (an illustration, a photo-like picture, part of a scene, a background, a banner, an icon) in your product's style: first checks whether an existing asset, your icon library or your vector graphics are the right answer, decides whether it needs a transparent background, then generates it through Codex — inside Codex, or from any other agent by running Codex itself — checks it, fits it and puts it where it goes. Without Codex it recommends setting it up and asks whether to use another image generator you have or to give you a ready prompt to copy.
- `idle-cpu-audit` — finds what keeps a page busy while nobody touches it (looping animations, marquees, video, 3D scenes, smooth-scroll and animation libraries), measures what each costs, fixes the ones a visitor cannot see first and brings you only the ones that would change what visitors see; without the code it measures the live site and proposes tasks. Every animation it touches, and every one built later, stops when nobody can see it. Needs Node.js and Google Chrome; the skill installs its own measuring scripts.
- `page-speed-audit` — finds what makes a page slow to appear and respond (the PageSpeed score and what real visitors get), fixes the causes a visitor cannot see first and brings you the ones that would change what they see; heavy elements such as 3D scenes start only where the device can carry them. Measures through Google's PageSpeed Insights and Chrome UX Report APIs — it asks you once for a free Google API key and says why. Without the code it measures and proposes tasks.
- `document-implementation` — keeps living reference docs of how each part of the product works and why, written as part of finishing every implementation, each listed in a `docs/INDEX.md` table. In a project that already keeps docs another way, it first proposes the index once and explains what changes.
- `consult-project-docs` — before work on something that exists, reads that table and loads only the few docs the task needs, so the agent neither works blind nor rereads everything.
- `decision-review` — a skeptical read of a specification, a task, an implementation plan or the code itself, at whichever point of the cycle it is: it settles every technical question on its own and brings you only the decisions that change what the product does, each as a proposition in product language.
- `work-with-cms` — on a site whose content lives in a CMS (Sanity first), keeps that content where editors manage it: finds which CMS the project uses, makes sure the CMS's own agent tools are installed (for Sanity, the Sanity Agent Toolkit: its skills and MCP server, whose rules come first), models new pages and blocks in the CMS schema and writes content to the CMS as drafts instead of hard-coding it. Content goes through staging first, like the code, and reaches production with the release: the agent works out how this project carries content there and moves what has to be moved. On Sanity it first checks that the schema is deployed to Sanity and, when it is not, proposes a separate workflow that deploys it after each code deploy, without touching the deploys themselves. Publishing to the live site stays your decision.
- `security-audit` — looks for real security holes in the code (someone reading other customers' data, taking over an account, running code where they should not), for the whole project or for one task's change: isolated agents hunt, fresh ones try to disprove every lead, and only what survives is reported, in product words. It tells you what a run will cost before it starts, then fixes what was found through a fresh agent with an independent check, or hands it on as tasks. Needs the code and Node.js; never probes a live site. Based on Cloudflare's [security-audit-skill](https://github.com/cloudflare/security-audit-skill).

## Without the plugin

Add the server yourself with the server URL from the Connect agent page of your Makeitship dashboard: `claude mcp add --transport http --scope user makeitship <url>`, or `codex mcp add makeitship --url <url>` then `codex mcp login makeitship`. Claude Desktop: Customize → Connectors → Add custom connector with the same URL.

## Third-party material

`plugins/makeitship/skills/security-audit/` is based on Cloudflare's security-audit-skill under the MIT License; see [`THIRD_PARTY_NOTICES.md`](plugins/makeitship/THIRD_PARTY_NOTICES.md).

## Versioning

Semantic versions in the manifests. Tools are only added or gain optional fields; a rename is a new tool plus the old one marked deprecated in its description for one minor release.
