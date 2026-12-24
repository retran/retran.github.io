---
title: "Which AI Tool Wins? Wrong Question."
description: "Every week the internet produces another comparison of Cursor, Claude Code and Copilot. It doesn't matter which one you pick. The thing that decides whether your engineering organization succeeds with AI isn't visible in any tool comparison."
date: 2026-05-27
draft: false
unlisted: false
ogImage: /assets/articles/which-ai-tool-wins.jpg
---

![](/assets/articles/which-ai-tool-wins.jpg)

_Version 2.0, 24 December 2026._

*The views expressed here are my own and do not represent the position of my employer.*

I watched a colleague hunt down a bug one Tuesday afternoon. An agent had refactored the frontend and quietly broken an API contract two layers deeper in the backend. He used Claude Code to trace the missing parameter and VS Code to step through the TypeScript client that called the endpoint. On his second monitor, he was already fixing the mismatch in Cursor.

I asked him why he didn't pick one. He looked at me as if I'd asked why he owns both a screwdriver and a hammer.

He had fifteen years of experience. He could split the problem into pieces and knew which tool to use for each one. Give the same setup to a team that can’t tell whether the answer is right, and you’ve given them three places to look for it.

The colleague and the 400-line diff in Part I come from my own experience. The other opening scenes are composites, including the 03:14 merge, the developer in São Paulo, the migration across 47 services, the Amsterdam team and the board meeting. Most of the people I learned from are experienced practitioners. Part III looks at what happens when nobody on the team can judge the code an agent produces.

One survey reports that [73% of developers use two or more AI coding tools regularly](https://ivern.ai/blog/state-of-ai-agents-developer-survey-2026) (Ivern AI, n=312, April 2026). The industry keeps asking "which one will win?", and it has asked the same question about editors before. In the 1990s the answer was going to be Visual Studio, in the 2000s Eclipse and in the 2010s VS Code. None of them won. Thirty years later, classical IDEs (integrated development environments), VS Code and Vim/Neovim coexist, because each maps to a different way of thinking about code. The tools diverge because the people who use them think differently.

I've built IDE features at JetBrains, shipped one of the first agentic LLM (large language model) integrations into a production IDE and built developer tooling for 1C, an enterprise platform dominant in CIS (Commonwealth of Independent States) markets. Now I work on the AI layer for Mendix Studio Pro, part of Siemens, where governance is an operational concern, not a theoretical one.

The question "which AI coding tool will win?" assumes that one tool can win. None will, and the reasons why tell you more than the answer does.

---

## What This Article Argues

Here’s the short version.

- If you’re choosing tools for a team, start by asking what your agents can read, what they can change and who checks their work.
- AI coding tools serve three markets: pro-dev, enterprise low-code and citizen-dev. Each serves different people with different failure modes, and AI makes each segment more capable without dissolving the boundaries between them.
- Editors are going in different directions, but they’re starting to share the plumbing. [MCP](https://modelcontextprotocol.io/specification/2025-03-26/basic/index) connects an AI application to tools and data. [ACP](https://agentclientprotocol.com/get-started/introduction) connects editors to coding agents. [A2A](https://a2a-protocol.org/v0.3.0/specification/) lets agents communicate with one another.
- Review can fall behind as teams generate more code. In a [Qodo/Censuswide survey](https://qodo.ai/resources/the-ai-coding-paradox) of 500 US IT engineers, 89% reported an AI-related production incident at their organization. Qodo sells code review software. Part III looks at how much weight to give surveys like this.

Pro-dev, enterprise low-code and citizen-dev aren't segments of one market. They're three markets that happen to share the words "developer tool" and "AI".

By *vibe coding* I mean describing software in natural language and iterating on the output without writing or reading code directly.

Here’s how I tell the three markets apart.

| | **Pro-dev** | **Enterprise low-code** | **Citizen-dev / vibe** |
|---|---|---|---|
| **Who** | Software engineers | Business engineers, IT in large organizations | Non-engineers building for themselves |
| **Core job** | Write and review code, direct agents | Build apps within platform rules | Describe the app and try it out |
| **AI role** | Carry out tasks the engineer defines | Guide the builder through the platform | Turn a description into a working app |
| **Failure mode** | Invented APIs, technical debt, slow reviews | Agents misunderstand the platform’s own language | Hidden security problems, hard-to-fix bugs |
| **Examples** | Claude Code, Cursor, Neovim with agents | Mendix, OutSystems, Salesforce | Lovable, Bolt, v0 |

I’m talking about business software, from web and mobile apps to internal tools. Game engines, kernels, firmware and GPU pipelines deserve an article of their own.

---

## Table of Contents

- [Part I: The Fragmentation](#part-i-the-fragmentation)
  - [What AI Did to Pro-Dev Tools](#what-ai-did-to-pro-dev-tools)
  - [What AI Did to Enterprise Low-Code](#what-ai-did-to-enterprise-low-code)
  - [Citizen-Dev and Vibe Coding](#citizen-dev-and-vibe-coding)
- [Part II: The Convergence](#part-ii-the-convergence)
  - [Spec-Driven Development](#spec-driven-development)
  - [The SCM Platform Absorbs Review](#the-scm-platform-absorbs-the-review-loop)
  - [The Open-Source Undercurrent](#the-open-source-undercurrent)
  - [The Platform Engineering Layer](#the-platform-engineering-layer)
- [Part III: The Enterprise Reality](#part-iii-the-enterprise-reality)
  - [The Governance Gap](#the-governance-gap)
  - [The Legal Layer](#the-legal-layer)
  - [Four Scenarios](#four-scenarios)
  - [What to Watch](#what-to-watch)

---

## Part I: The Fragmentation

### What AI Did to Pro-Dev Tools

Three years ago, my average day looked like this: I wrote code for about five hours, reviewed pull requests for one and spent the rest in meetings, Slack and architecture documents.

Now, on some days, I don't write code at all. I spend hours discussing specs with the agent: clarifying intent, narrowing scope and defining what it mustn't touch. I review agent output for two or three hours, and the rest is still meetings and Slack.

In my own week, and in the teams I talk to that adopted agent workflows, coding dropped from about half of a senior developer's day to about a fifth. I know of no survey that measures this, so treat the numbers as my estimate. The rest of the day is review, architecture, orchestration and spec writing, so the job didn't shrink; it shifted.

That changes what I need from an editor. If I spend three hours reviewing code and one writing it, I care a lot more about how quickly I can trace a change across files.

#### How the editors responded

The old editor war between classical IDEs, VS Code and Vim produced no winner, because each camp holds values the others reject. AI didn't change those values; it gave each camp a new dimension to compete on.

When we shipped LLM features into a production IDE, users didn't first ask "can it write code?" They asked "does it understand my refactoring context?" They wanted the new capability to speak their tool's language, because their way of working with the tool was already fixed.

Here is what happened next in each camp.

VS Code (v1.115 to v1.116, April 2026) added a Companion App, a separate window for agent sessions that run in parallel with the editor. A session can spawn child agents, and MCP bridging lets your terminal agent and your editor agent share tool access. VS Code is turning into an agent host that also edits code.

[Cursor 3](https://cursor.com/blog/cursor-3) rebuilt the product as an "agent-first workspace" with a multi-repo layout: agents fan out to the cloud, and their results flow back to the local machine. Cursor is still a VS Code fork, but it's moving away from upstream fast, betting that an agent-native UX (user experience) requires breaking from the extension model entirely.

Zed went in a different direction with the [Agent Client Protocol](https://zed.dev/acp) (ACP), an open standard that Zed created. Google, with Gemini CLI as the first integration, and JetBrains joined shortly after. ACP does for AI agents what LSP (Language Server Protocol) does for language tooling: any agent that speaks ACP works in any ACP-compatible editor. Thirty agents and ten editors support it, and the list keeps growing, so the protocol now decides more than any single product built on it.

Neovim and Emacs got ACP plugins: CodeCompanion for Neovim and agent-shell.el for Emacs. The gap between Neovim and VS Code collapsed, because both now host the same agents over the same protocol.

Underneath all of this, three protocols are converging: MCP for tool access, ACP for communication between agent and editor and A2A, from Google, for delegation between agents. The editor you use is becoming a UI (user interface) preference on top of shared infrastructure.

#### The terminal agent: a different way of working

With a terminal agent, I describe a task, let it run and review the changes with `git diff`. Then I decide what to keep.

You have no file tree to navigate and no tabs to manage, and no syntax highlighting tempts you into editing single lines when you should be reviewing architecture. The terminal agent makes the code the agent's problem and the review yours.

Claude Code has become the reference implementation in this category, the tool other terminal agents are benchmarked against. [Codex CLI](https://openai.com/index/introducing-codex) (OpenAI, open source, May 2025) offers configurable approval modes and direct API billing: you pay per token, with no subscription. [OpenCode](https://github.com/opencode-ai/opencode) is open source and can cost less, because it routes directly to the model's API with no vendor margin on top.

[Augment](https://augmentcode.com) scored 51.80% on SWE-Bench Pro, above Cursor and Claude Code, with a "Context Engine" built for large enterprise codebases. [Amazon Q Developer](https://aws.amazon.com/q/developer/transform) takes another angle and doesn't try to be general-purpose. Q Developer Transform runs autonomous migrations from Java 8 to Java 17 and from Spring Boot 2 to Spring Boot 3, and Amazon has migrated thirty thousand internal apps with it. It costs [$19 per user per month](https://aws.amazon.com/q/developer/pricing). It isn't the best agent, but it knows enterprise Java and AWS (Amazon Web Services) deeply.

A new workflow is emerging: the editor is open on one side for reviewing diffs and navigating architecture, and the terminal agent runs on the other side. The developer sits between them, reading, deciding and steering, and types very little.

I made this switch in mid-2024. Zellij splits my terminal into panes: one for the agent session, one for the shell and one for test output. I keep Neovim open for when I need to read a file carefully or follow a call chain. The agents handle implementation, and I handle intent and verification.

I saw the difference while reviewing a 400-line change an agent had written for a service migration. The agent chose an *eventually consistent* read. In plain English, if you saved a change and immediately read it back, you might still get the old value. Our business logic needed the new value straight away.

I could easily have made the same mistake writing the code myself. Reading the diff, I had the business rule in mind and spotted it immediately.

I call this the shift from writing to reviewing: AI writes the code, so I can spend my time on the part that requires judgment.

I now spend more time writing `AGENTS.md` files and task specs than writing code, and the work pays back directly. A well-written context file and a precise task spec let the agent produce correct output on the first pass, where it used to take three. I built a [template system](https://github.com/retran/meowary) for this, a structured second brain that feeds context to AI agents. It holds project specs, architecture decisions, coding conventions and team context, all in plain Markdown and indexed for semantic search. When I start an agent session, the agent loads only the context it needs for the current task. The system is file organization with a purpose, and it needs nothing more advanced than that.

#### Classic IDEs: not dead, narrowing

Visual Studio and Eclipse earned their place by helping developers understand and edit large projects. I think that’s becoming a specialty. When I work through an agent, I also care about how easily I can give it the right files, follow its progress and check what changed. A lightweight editor can compete on those things even if it knows less about the language.

Visual Studio (the full IDE, as opposed to VS Code) shipped cloud agent sessions, custom agents defined in `.agent.md` and an enterprise MCP allowlist in April 2026. Its differentiator is a `@debugger` agent that reproduces bugs by driving live runtime execution, which is real debugging where other agents stop at static analysis. It also ships `@profiler`, `@test` and `@modernize`. This is the enterprise .NET and C++ story, and it pulls Visual Studio further away from VS Code.

Eclipse open-sourced its Copilot integration under the MIT license in May 2026. The `eclipse-agents` community project lets Claude Code and Gemini CLI drive Eclipse directly over ACP.

MCP is the common integration layer across all of them. The monolithic IDE becomes an agent host, so its unique value narrows to what can't cross a protocol boundary: deep runtime debugging, profiling and language-specific refactoring in closed ecosystems.

That list gets shorter every year, slowly enough that it's a direction and not a crisis.

Betting against your own product from inside the company that makes it is very hard. So the organizations best placed to build agent-first tools are those with no decade of editor investment to protect.

I haven't opened a full IDE in two years. I didn't decide to stop; I stopped needing to.

---

That's the pro-dev market, one of three, and the other two took different paths.

### What AI Did to Enterprise Low-Code

I expected low-code platforms to compete with external agents. Instead, several have opened up to them while keeping control over what an agent can change.

A metamodel describes the building blocks of an app and how they fit together. An agent can read those definitions, and the platform can reject changes that break its rules.

#### The pattern across all three leaders

Mendix ships MCP Client and MCP Server modules. External agents, such as Claude Code, Codex, Cursor and whatever else you use, can call Mendix app logic over MCP, and Mendix apps can consume external MCP tools. [mx-cli](https://github.com/mendixlabs/mxcli) brings the platform to the terminal, where agents already work: you create, build and deploy Mendix apps from the command line. Maia, the built-in AI assistant, runs on the same foundation. Mendix bets that external agents complement the platform, and that the platform is the governed layer they operate through.

OutSystems announced Enterprise Context Graph in March 2026, with early access in Q2 2026. It's a real-time map of every app, agent, workflow and data dependency in your organization. Claude Code, Codex and Cursor can all operate inside it, under its governance. The announcement puts it this way: "Without it, agents are just guessing." The platform becomes the map the agent navigates by.

Salesforce shipped Hosted MCP Servers to general availability (GA) in April 2026. They expose org data, flows, Apex actions and queries to any MCP client. The existing permission model applies to agent access automatically, so Salesforce needed no new security model: CRUD (create, read, update, delete) permissions, field-level security and sharing rules. Agentforce Builder adds hybrid reasoning through Agent Script, which keeps deterministic logic explicitly separate from LLM prompts. Salesforce builds governance into the structure of the platform.

#### The structural advantage

The metamodel is a map of what the platform understands. It spells out which objects exist, how they relate and which operations are valid. An agent can use that map instead of guessing. In Mendix, for example, [access rules](https://docs.mendix.com/refguide/access-rules/) describe what users can do with particular objects. Someone still has to check whether the rules match the business need.

The agent also has fewer files to navigate. Evidence suggests that reading code, more than writing it, is the central bottleneck for agents. A Mendix or OutSystems app has hundreds of model objects where a coded app has thousands of source files, and fewer nodes mean better traversal and fewer failures from lost context.

Finally, the vendor upgrades the platform, so the app doesn't rot with its dependencies. Agent-generated code decays as libraries evolve: dependencies drift, new versions break the build and nobody applies the security patches. With a platform-managed app, much of that maintenance moves to the vendor.

#### The counterargument

External agents were trained on code in TypeScript, Python and Java, and they saw far less of Mendix's MDL, OutSystems' OML or Salesforce's Apex. A Claude Code instance working on raw TypeScript has better model priors than one working on Mendix microflows, because the training corpus is asymmetric.

Platforms can close this gap with RAG over platform documentation, fine-tuning and few-shot scaffolding, and they're working on all three. The gap is real today, though, and any argument for a structural advantage has to acknowledge it.

A second counterargument: the anecdotes in this section come from platforms that are succeeding. The median enterprise low-code deployment is understaffed, under-documented and two releases behind the current version. It gets less from AI agents, because the agents have less governed structure to work with. The structural advantage is real, but it doesn't come automatically.

#### The de-platforming threat

Vendors don't advertise this: the same AI capability that makes low-code platforms more productive also makes *leaving* legacy platforms economically viable for the first time.

The cost of leaving a custom internal platform or an aging vendor used to be prohibitive. No tool could translate large visual logic graphs or proprietary DSL definitions into a modern platform's model automatically. So organizations stayed on end-of-life systems for years past their expiry date.

AI models change this. Translating a legacy internal workflow engine or an outdated vendor's DSL into Mendix microflows is now a tractable problem. It isn't trivial and the result isn't guaranteed correct, but it's tractable in a way it never was before. Migration tools, such as Amazon Q Developer Transform for Java and Claude Code for general-purpose rewrites, are the early form of this pattern.

AI-assisted migration lowers the cost of arriving on a platform as much as the cost of leaving one. So a platform whose governance model, audit trail and metamodel validation are strong can gain customers from de-platforming, and a weak one can lose them. I have no market data yet on which way these migrations go, and I work for one of these vendors, so weigh this paragraph with that in mind.

So AI coding tools aren't disrupting enterprise low-code platforms; the platforms are integrating them as governed components. The governance layer, made of the metamodel, the permission model and the upgrade path, is what pro-dev tools don't provide and can't easily add. That layer is the platforms' lasting advantage. It has to rest on *value* and not on the *cost of leaving*, because AI-assisted migration is lowering that cost now.

### Citizen-Dev and Vibe Coding

Most people who need an internal tool would happily skip writing code. Give them a way to describe the tool and try it that afternoon, and you can see the appeal of Lovable, Bolt and v0.

The whole interface is the prompt and the preview, with no editor, no file tree and no terminal. AI isn't a feature of these tools; it's the whole tool.

#### What it's good for

A marketing team needs a campaign landing page by Friday. A product manager wants to prototype a user flow before sprint planning. A department head needs an internal survey tool for a quarterly offsite. Each of these apps lives for days or weeks: someone generates it, uses it and discards it.

For these apps, technical debt never comes due, because nobody maintains an app after it's thrown away. The right question isn't whether an engineer would be proud of the code but whether the outcome justified the time spent. For disposable software, vibe coding often answers yes.

#### What it's not good for

[CVE-2025-48757](https://nvd.nist.gov/vuln/detail/CVE-2025-48757) (Lovable, disclosed May 2025, CVSS (Common Vulnerability Scoring System) score 9.3, Critical) describes how Lovable-generated apps routinely shipped without Supabase Row Level Security (RLS) policies. The `anon` key, visible to anyone who opens the browser's developer tools, gave unauthenticated attackers full read and write access to every row in every table.

A scan of 1,645 Lovable showcase apps found 170 projects (10.3%) with critical RLS gaps. Across 303 endpoints they exposed emails, phone numbers, payment details, API keys and developer credentials. The generated code *looked correct*, the app worked in the browser and the user saw nothing wrong. The security risk stayed invisible, because users never inspect database policies they didn't write.

A reported incident in February 2026 allegedly exposed 18,697 user records, including those of 4,538 school students, from a Lovable-built app. Its AI-generated authentication logic was described as inverted: it blocked logged-in users and admitted anonymous visitors. (Source: a security community disclosure; no formal CVE has been assigned, and the vendor hadn't confirmed the details at the time of writing.)

Any tool where the user never sees the code has this problem, because users can't audit what they can't see. And the platform's position is that security is the customer's responsibility.

This doesn't make vibe coding tools wrong for their target segment. It means the segment ends at apps where the user can accept the security risk. Consumer prototypes, internal tools with no sensitive data and event pages fit inside it. Enterprise apps that handle PII (personally identifiable information), financial data or regulated workflows don't.

#### The fusion team bridge

Gartner calls teams that bring business and engineering people together “fusion teams”.

In a fusion team, a principal engineer defines the domain constraints and writes the spec. Business engineers build within those constraints with the low-code or vibe coding tool they prefer. External agents handle migrations, testing and cross-cutting concerns through a CLI (command-line interface) or MCP. The metamodel or the spec is the shared contract between all three.

This is where the three markets meet: they divide the work between them. The pro-dev tool doesn't replace the low-code platform, and the citizen-dev tool doesn't replace the business engineer. Each market does what it does best, coordinated by a spec layer and a governance layer that the principal engineer owns.

A product that tries to serve all three audiences will serve none of them well, because each audience needs a different interface and a different governance model.

---

## Part II: The Convergence

*Three markets diverge at the user level, and shared infrastructure is forming underneath them.*

Put those people on one project and a practical question comes up. Who decides what the agents can see, what they can change and what happens if they get it wrong?

### Spec-Driven Development

The shift from writing to reviewing works only if the agent knows what to build, because a faster executor with no brief produces noise faster. The industry learned this at the same time, from several directions.

Here is a composite case. A developer prompted Claude Code: "Add user authentication to this app." The agent produced 400 lines of plausible authentication code with login forms, session management and token refresh logic. The tests passed, and the code looked right.

Three days later, a penetration test showed that the session tokens never expired. The code was correct by the standards of a generic tutorial and wrong by the team's security requirements, which lived on a Confluence page the agent had never seen.

The agent failed because nobody told it what "authentication" meant in this context, so it interpolated from its training data. The missing spec cost three days and a security incident.

The same thing happens everywhere, and research confirms it: 41.8% of agent failures trace back to gaps in the specification and not to model capability ([via Tian Pan, 2026](https://tianpan.co/blog/2026-04-19-agent-task-specification-gap)). Specs written up front raise implementation fidelity by 11.6% (SLUMP benchmark). The problem was never that AI can't code; it's that AI doesn't know what you want.

Vibe coding shows this in its purest form: prompt, iterate and prompt again, with no spec. The output looks plausible, drifts further from the intent with every iteration and decays as the project grows. The cause is the missing specification, whatever the model's quality, and the industry converged on the answer fast.

#### What spec-driven development is

In spec-driven development (SDD), you write down what “correct” means before the agent starts coding. A ticket can do the job if it describes the expected behavior, edge cases and boundaries. Include what must stay exactly as it is.

The workflow has four steps:

1. Specify: you write the document that defines the task, alone or with the agent. It covers inputs, outputs, invariants, security constraints and performance bounds, for example: "Sessions must expire after 30 minutes of inactivity. Refresh tokens rotate on every use. No token survives a password change."
2. Plan: the agent reads the spec and proposes an implementation plan, naming the files to touch, the architecture and the dependencies involved. You review the plan before any code exists.
3. Implement: the agent writes code against the approved plan, and the spec is the acceptance criterion. When you review the diff, you check it against the spec and not against your sense of what looks right.
4. Verify: the agent generates tests from the spec, independently of the implementation. If the spec says sessions expire after 30 minutes, a test creates a session, waits and asserts that it expired. The test proves that the code meets the spec, which says far more than that it compiles.

The spec lives as a file in the repository and persists across sessions. When a new engineer or a new model touches this code six months later, they read the spec first. They then know what "correct" means without reverse-engineering the implementation.

SDD isn't requirements engineering under a new name. A requirements document describes *what the business wants*. An SDD spec describes *what the agent must produce, in terms specific enough that both the agent and a reviewer can verify compliance*. "Users should be able to log in" is a requirement. "POST /auth/login returns a 200 with a JWT containing user_id and role claims, expiring in 15 minutes, signed with RS256 using the key in VAULT_JWT_KEY" is a spec.

#### Everyone shipped the same idea

Every major AI coding tool now has its own version of SDD:

- [GitHub Spec Kit](https://github.com/github/spec-kit) is an open-source, model-agnostic toolkit from GitHub. Its `specify` CLI installs slash commands into your agent, and they run the loop above: `/speckit.specify`, `/speckit.plan`, `/speckit.tasks` and `/speckit.implement`.
- AWS Kiro keeps the spec, the plan, the tasks and the code in one agentic IDE workspace. AWS's marketing claims an 18-month rearchitecture completed in 76 days; treat that as a vendor demo and not as a reproducible result. The direction is clear whatever the exact numbers.
- Claude Code uses `CLAUDE.md` as a persistent context file. The agent reads it before every session, so your project context, constraints and conventions live in a file the agent consults the way a contractor checks the brief before starting work.
- [Cursor 3](https://cursor.com/blog/cursor-3) combines Plan Mode with `AGENTS.md`, so the spec lives in the editor and needs no separate document.
- Salesforce Agent Script is a DSL that keeps deterministic logic explicitly separate from LLM prompts. It applies the same principle to agent behavior that the other tools apply to code generation.

These companies don't share roadmaps. They reached the same answer independently because the problem is universal: agents without specs produce plausible but wrong code.

That makes the spec more than documentation. It's the artifact the agent works from, the thing the reviewer checks against and the thing that survives when you swap one model for another.

#### Context engineering as a discipline

A long session can bury the one instruction that matters. I separate project rules from the task at hand. A file like `CLAUDE.md` or `AGENTS.md` can tell the agent which conventions to follow and how to run tests. The spec explains what this particular change should do.

#### The model provider lock-in risk

The spec also survives disruption at the model provider, and most teams underestimate how often such disruption happens. Anthropic announced the deprecation of Claude 3 Opus on 2025-06-30 and [retired it on 2026-01-05](https://platform.claude.com/docs/en/about-claude/model-deprecations). Six months' notice is generous by industry standards, and every team pinned to that model still had to migrate. OpenAI's price for GPT-4 dropped 90% in eighteen months, which changed every cost assumption built on the old rate. Google [shut down the PaLM API](https://ai.google.dev/palm_docs/deprecation) for Google AI services in August 2024 in favor of the Gemini API, and every integration built on PaLM had to move.

Teams that tied their workflow to one model ("we use Claude Sonnet for everything") discovered the coupling when the model changed behavior after an upgrade. A refactoring agent that produced clean, idiomatic code on Sonnet 3.5 started generating subtly different patterns on Sonnet 4.0. The tests still passed and the code was correct. But the drift in style made diffs harder to review and broke the team's sense of what their codebase looks like.

Keep the spec and the project rules somewhere the next model can read them. When a provider retires a model, you can rerun a familiar task and compare the results. That’s harder if the important decisions are buried in someone’s chat history.

> *Added 24 December 2026.* On 18 December, [GitHub retired two models from Copilot](https://github.blog/changelog/2026-12-18-github-copilot-models-deprecated-on-december-18-2026/). Some organizations also need an administrator to enable the replacements. I’d check that before scheduling a migration.

A good spec gives the business team, the agent and the person reviewing the pull request the same way to judge the result.

### The SCM Platform Absorbs the Review Loop

A pull request merged at 03:14 on a Tuesday while the engineer who opened it was asleep in Berlin. The agent that wrote the code also reviewed the diff against the repository's conventions, confirmed that CI (continuous integration) passed and triggered the merge. By the time the engineer's alarm went off, the change was in production, and no human had touched it after the first prompt.

This scene is a composite. I've heard versions of it from several teams running GitHub Copilot Enterprise, with different details and the same pattern.

While the editor debate dominated developer Twitter, GitHub and GitLab moved into territory that used to belong to separate code review tools. They absorbed the whole category.

#### GitHub: from feature to infrastructure

[Copilot Code Review](https://github.blog/ai-and-ml/github-copilot/60-million-copilot-code-reviews-and-counting/) launched in April 2025 and grew tenfold in a year. By March 2026 it had run 60 million reviews, and more than 12,000 organizations ran it automatically on every pull request (PR).

In March 2026 the agentic architecture reached GA: the agent retrieves repository context, reads linked issues and plans its review strategy for long PRs. The agentic redesign alone raised positive feedback by 8.1% straight away. In 71% of reviews the agent surfaces actionable feedback, and in the other 29% it says nothing, on purpose, to keep its signal clean.

In May 2026 GitHub added "[Fix with Copilot](https://github.blog/changelog/2026-05-19-easily-apply-copilot-code-review-feedback-with-copilot-cloud-agent/)", which turns review comments into delegated tasks: the coding agent implements the fixes, reviews its own work and updates the PR. On [2026-06-01](https://github.blog/changelog/2026-04-27-github-copilot-code-review-will-start-consuming-github-actions-minutes-on-june-1-2026/) billing moved to Actions minutes, so the review loop is now literally part of CI.

The [one-click fix for failing Actions](https://github.blog/changelog/2026-05-18-one-click-fixes-for-failing-actions-with-copilot-cloud-agent/) (May 2026) lets the Copilot cloud agent investigate a failing CI job, push a fix to the branch and tag it for review. At that point a "code review tool" and a "CI bot" are the same thing.

> *Added 24 December 2026.* On 15 December, [GitHub expanded Agent Merge in the cloud](https://github.blog/changelog/2026-12-15-agent-merge-in-the-cloud-adds-review-fixes-and-easier-rollout-at-scale/). It can now act on review comments and code scanning alerts. If the agent pushes another change after approval, [check your branch rules](https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/managing-protected-branches/about-protected-branches). Does anyone have to review the new diff?

#### GitLab: the full MR lifecycle as one agent

[GitLab Code Review Flow](https://about.gitlab.com/blog/agentic-code-reviews-with-flat-rate-pricing) (March 2026) costs a flat $0.25 per merge request (MR). It works in several agentic steps: it scans the diff, explores the repository context and checks the pipeline and the security findings. GitLab states its positioning openly: standalone tools charge $15-25 per review, and at $0.25 you stop rationing reviews and turn them on for everything.

In [GitLab 19.0](https://about.gitlab.com/blog/transform-mrs-to-automated-workflow) (May 2026), Developer Flow covers the whole MR lifecycle: it addresses reviewer feedback, resolves merge conflicts and splits oversized MRs. One-click rebase-and-merge is in beta. GitLab also runs [Claude Code as an external agent](https://about.gitlab.com/blog/claude-code-and-gitlab): you assign external agents to MRs with an `@mention`.

Code review times rose [91% on teams using AI coding tools](https://about.gitlab.com/blog/agentic-code-reviews-with-flat-rate-pricing), by GitLab's own figure, published alongside the product that answers it. AI made writing code faster and reviewing it slower, because reviewers got much more code and none of it came with the author's context. GitLab bets that the bottleneck disappears if the platform does the review.

#### The dedicated review bots: squeezed but not dead

[CodeRabbit](https://landing.coderabbit.ai) reports 2 million connected repositories, 13 million reviewed PRs and $40M in annual recurring revenue (self-reported, April 2026). It's the most-installed AI app on both the GitHub and GitLab marketplaces.

Qodo Merge uses RAG over the whole codebase for context and defines review policy in YAML. The review enforces your team's rules, where a generic bot applies generic best practices.

Greptile raised a $25M Series A (Benchmark, September 2025). It focuses on what platform reviewers can't do: analyzing cross-file impact in monorepos for PRs that touch 500 or more files.

The survivors share one trait: each does something the platform reviewer can't do by design. Greptile builds a full codebase graph that Copilot review doesn't traverse. Qodo enforces YAML-defined policy against ticket requirements that Copilot review doesn't know about. General-purpose bots whose only feature is "AI review" are losing ground, while specialized bots with deep features keep theirs.

#### Review at the merge button

Automating routine checks buys reviewers time. I’d spend it on the questions a green build can’t answer, like whether a read is allowed to return stale data.

The SCM platforms keep absorbing review, CI and now the fix loop itself, and that pull is exactly why a counter-movement exists: not every team wants to live inside one vendor's platform.

### The Open-Source Undercurrent

Picture a developer in São Paulo refactoring a payment integration with a model running on a laptop. There’s no per-request API bill, though someone still pays for the hardware and power.

Their colleague prefers a hosted agent. Both get their work done. What makes the local option worth the trouble?

Not every team buys a SaaS seat. A parallel ecosystem has matured that most analyst reports miss, and it does three things at once. It keeps commercial prices competitive, it gives compliance-constrained enterprises a real alternative, and it brings open-weight models that are closing the quality gap with frontier models.

#### OpenClaw: the most-starred repo on GitHub

[OpenClaw](https://github.com/openclaw/openclaw) is the most visible example. Peter Steinberger, the founder of PSPDFKit, launched it in November 2025. It gained 60,000 stars in its first 72 hours and crossed 250,000 GitHub stars on 2026-03-03, passing React for the all-time record. It had 374,000 stars as of May 2026. Steinberger joined OpenAI in February 2026, and the project moved to a foundation to stay independent.

OpenClaw is a free, open-source autonomous AI agent that executes tasks through LLMs and uses messaging platforms as its main interface. It supports several providers (Anthropic, OpenAI and local Ollama models) and more than 20 channels, including WhatsApp, Telegram, Discord, Slack and iMessage. Skills are distributed through ClawHub, an npm-style marketplace for JavaScript plugins. `SOUL.md` is its identity file, the equivalent of `CLAUDE.md` for personality and context.

In the ClawHavoc incident (March 2026), three malicious skills on ClawHub were caught executing unauthorized code. The comparison to npm supply chain attacks is exact. An open marketplace for executable agent code carries the same trust risk as an open package registry, so the attackers needed no new technique.

OpenClaw and Claude Code make two different bets, more than they compete on capability. Claude Code bets on a stable Anthropic stack, coding first and the simplicity of a direct API. OpenClaw bets on general-purpose agent infrastructure that works across providers under a foundation's governance. OpenClaw is a community-driven project and not a production-grade enterprise tool, and the ClawHavoc incident shows how far it still has to mature.

One mid-sized refactor session costs about $8 in Claude Sonnet tokens across several iterations. A typical agentic loop consumes 500,000 to 1 million tokens once you count the planning, implementation and self-correction passes. That isn't cheap, and the cost is why the self-hosted path exists.

#### The self-hosted ecosystem

The self-hosted tools share one structural argument: if the model is a commodity, the value lies in the integration layer, and that layer shouldn't tie you to a vendor. Each tool below bets on a different place for the integration layer:

- Cline (VS Code) brings a Cursor-style agent flow to a stock editor and works with any provider. Its bet: the IDE is the integration layer, and the model is swappable.
- Continue is an open-source Copilot replacement with inline autocomplete and chat. With Qwen3-Coder 30B on local Ollama it reaches roughly 60-70% of frontier quality at zero marginal cost. Its bet: autocomplete is a solved problem, and paying $20 a month for it is a market inefficiency.
- Aider is terminal-native and disciplined about git: it makes atomic commits with generated messages. It's arguably the best tool for diff-aware refactors where you want every change in its own commit. Its bet: the integration layer is git itself, meaning diffs, commits and branches.
- OpenHands (formerly OpenDevin) is a fully autonomous agent in a Docker sandbox with a browser, a terminal, an editor and a file system. It's built for long-running delegated tasks you walk away from. Its bet: the integration layer is the whole OS (operating system), and you need no editor.

The four tools give four answers to the question of where the interface between human and agent lives: the editor, the prompt line, the git history or nowhere. This fragmentation is the market discovering that different workflows have different natural boundaries.

Here is what each costs per month. Cline with the Claude Sonnet API costs $15-60 depending on usage, Aider with the Claude Sonnet API $10-40, and Continue with local Ollama (Qwen3-Coder 30B) nothing. Cursor Pro costs $20 or more, and GitHub Copilot Business $10-19 per seat.

The self-hosted path isn't always cheaper in total, because setup and maintenance take engineering time. For teams with strict data residency requirements, air-gapped environments or specific compliance constraints, though, it's the only viable path. For individual developers who own the right hardware, it's often free.

#### The Chinese models enter the stack

Most Western analyst reports leave these models out, but they show up more and more in self-hosted and cost-sensitive environments:

- Qwen Code (Alibaba) is a terminal agent and VS Code extension that supports MCP. Alibaba reports 76.2% on [SWE-Bench Verified](https://swebench.com) for Qwen3.5-397B-A17B, close to frontier models.
- Kimi K2.6 (Moonshot AI) scored 80.2% on SWE-Bench Verified by Moonshot's own report and is available through an API.
- [Trae](https://trae.ai) (ByteDance) is a VS Code fork built as an AI-native IDE, and its Builder mode generates multi-file apps from descriptions. At launch its free tier included GPT-4o and Claude 3.5 Sonnet. Claude models were removed in 2025, and the model list changes often, so check it before you rely on a specific model. Trae has real traction in markets where Cursor's $20 a month is a barrier.
- DeepSeek V4 Pro scored 80.6% on SWE-Bench Verified in DeepSeek's report of April 2026 and has open weights. It's the highest-performing open model for coding tasks, and for teams running self-hosted inference it's the one that closes the gap with Claude and GPT.

All four scores come from the model vendors, and independent runs often land a few points lower. Even so, the claim that open source is significantly worse no longer holds for routine coding tasks. The remaining gap is in long-horizon reasoning across many files and in architectural coherence. For most day-to-day implementation work, open models are viable.

For teams evaluating self-hosted paths, the compliance argument for local inference now has a quality argument behind it. You keep the capability and gain control; what you trade is a vendor invoice for a hardware budget.

#### The VRAM tax

Local inference has a physical limit. The memory you need for a model like Qwen3-Coder 30B depends on how tightly you compress its weights and how much context you keep. Try a real task on the hardware your team owns before buying laptops or GPUs.

Compare the subscription bill with the cost of hardware, maintenance and the time your team spends keeping a local model running.

A compliance-constrained enterprise that reads this section and concludes "we'll just self-host" has a hardware budget conversation ahead that isn't in the IT plan. Calling self-hosting free is wrong, because the cost moved from the vendor invoice to the infrastructure budget and the platform team's calendar.

The open-source ecosystem isn't replacing commercial tools. It keeps commercial prices competitive and gives enterprises a real alternative for their most sensitive codebases.

### The Platform Engineering Layer

Imagine a migration across 47 services. This is a composite example. An engineer writes one spec explaining how to replace a deprecated API call, starts a background agent and goes to lunch. When they come back, the pull request is open and the tests have passed. The agent has flagged the places where the old API didn’t map cleanly to the new one. The engineer spends twenty minutes reviewing those decisions.

Individual developers barely see this trend, and it affects engineering organizations most. While the tool debates ran hot, large engineering organizations built something independent of them: a governed layer that every agent operates through, whichever tool it comes from.

#### What big tech built

Here are three examples from production.

[Uber’s engineering team](https://www.uber.com/us/en/blog/efficient-software-factory/) reported in August 2026 that it attributed more than 70% of pull requests to local or cloud agents. That figure tells us how widely the tools are used. It doesn’t tell us how much of each change a person wrote or reviewed.

Netflix Data Bridge is a unified control plane for data movement that runs 20,000 distinct jobs and 300,000 executions a week. It has three interfaces: a web UI for non-technical users, a GraphQL API for programmatic access and YAML configuration as code for advanced use. It separates what the user intends from how the job runs and enforces governance centrally, so the tool on top is interchangeable and the control plane stays fixed.

Airbnb Skipper is an embedded workflow engine for durable execution. It needs no external runtime, because it uses the service's own database, and it runs more than 15 production use cases. Its design principle is to govern through existing infrastructure with no new layer on top. MCP follows the same instinct: it connects agents to the systems that already exist.

None of these organizations asked which AI tool to standardize on. They asked what their platform exposes to agents and how to govern that access.

#### The commercial version

Internal developer platforms (IDPs) are turning from a service catalog with documentation into a control plane for agents:

- Backstage, Port and Cortex provide the service catalog, golden paths and policy enforcement. They now expose these through MCP servers, so agents can query and act on them.
- [73% of platform teams](https://leanopstech.com/blog/platform-engineering-trends-2026/) have integrated AI assistants into at least one workflow (Cloud Native Computing Foundation (CNCF) Platform Engineering Survey 2026).
- Gartner projects that 80% of large engineering organizations will have platform teams by 2027, up from 45% in 2024.

The composable pattern wins: a portal (Backstage or Port), provisioning (Terraform or Crossplane), delivery (ArgoCD), observability (Grafana or Datadog) and an AI layer. Organizations assemble these parts themselves and don't buy them as a bundle.

#### The reframe

For an individual developer, "which AI coding tool should I use?" is the right question: use the one that fits your way of thinking, your language ecosystem and your workflow.

When I’m choosing for an organization, I ask a different question. **What can an agent do on our platform, and who gets to decide?**

If we switch editors tomorrow, I still want the same access rules, tests and review requirements.

Take a change to customer records. A developer might submit a pull request. A business engineer might edit a workflow in a low-code platform. Someone building their first app might publish it with a click. In each case I want to know who can read the records and who can approve the change. The answers live in different places.

#### The cost nobody budgeted for

The pricing model for AI coding tools is changing under everyone's budgets, and flat-rate subscriptions are ending. Cursor moved to token-based billing above a usage cap. GitHub Copilot Code Review now charges against Actions minutes. Claude Code's Max plan ($200 a month) has hard token ceilings that heavy users hit mid-month. The industry is moving to consumption-based pricing, and consumption grows with agent autonomy, whatever the headcount.

So the more autonomous the agent, the more tokens it burns. A multi-step agentic loop (plan, implement, test, fix, re-test) can consume 500,000 to 2 million tokens per task. Current API rates are $3-15 per million input tokens and $15-75 per million output tokens, depending on the model. At those rates a single complex refactoring session costs $5-30. Multiply that by a team of twenty running agents every day, and the monthly bill looks nothing like "Copilot at $19 a seat".

Autonomous agents in multi-step loops raise the cost further. A review agent flags a test failure. A fix agent writes a patch and pushes it, CI runs, and another agent reads the failure log and retries with a different approach. The human who would have looked at the terminal and stopped the loop is asleep, and the agents keep going.

Agentic loops without a circuit breaker, where agents retry, revert and try again indefinitely, have reportedly produced overnight CI bills of $10,000-50,000 at early adopters. I've heard this from platform engineers at several companies, but no public case study names an organization, so treat the range as hearsay until one does. Only 27% of organizations set hard limits on token usage (CloudBees, 2026), and the rest find out from the invoice.

Platform teams are answering with a new infrastructure discipline. It sets hard token quotas at the organization level and CI minute budgets per agent. It detects loops automatically, halting when the same diff hash arrives twice, and escalates to a human when the retry count passes a threshold. Platform teams building the agent control plane have to treat FinOps (cloud cost management) as a first-class requirement from the start.

AI coding tools were supposed to save engineering time, and they do, but they convert the saved time into infrastructure spend. The budget didn't shrink; it moved from payroll to cloud invoices. Engineering leaders who sold the adoption internally on developer productivity now have to explain a line item that grows with every agent they deploy.

Specs standardize intent, protocols standardize communication and platforms standardize governance. Three markets still serve three kinds of people, but underneath them the infrastructure is shared and the control plane is forming. What stays ungoverned is the gap that Part III covers.

---

## Part III: The Enterprise Reality

*The tools improve fast, and the governance gap grows faster.*

The three markets in Part I diverge by design, and the convergence layer in Part II forms underneath them. Neither addresses what happens when the agents fail, and they do fail.

### The Governance Gap

Imagine a board meeting. The chief information security officer asks the VP of Engineering, “How much of our production code did AI write? And how do we know it works?” The VP can estimate the first number. The second question takes the rest of the meeting.

Vendor marketing promises faster delivery, happier developers and more output per engineer. The production data looks like this.

#### The incident rate

[89%](https://qodo.ai/resources/the-ai-coding-paradox) of enterprise engineering organizations have had at least one AI-related production incident (Qodo/Censuswide, 500 US IT engineers, March 2026). One in four has suffered a complete system outage caused directly by AI-generated code. At the largest enterprises, those with more than 10,000 employees, the outage rate reaches 40%.

[81%](https://cloudbees.com/newsroom) of enterprise technology leaders report production failures tied to AI-generated code (CloudBees, 213 leaders, May 2026).

[43%](https://venturebeat.com/technology/43-of-ai-generated-code-changes-need-debugging-in-production-survey-finds) of AI-generated code changes need manual debugging in production even after passing QA (quality assurance) and staging (Lightrun, 200 SRE (site reliability engineering) and DevOps leaders, 2026).

Most of these numbers come from vendors that sell a fix for the problem they measure. Qodo sells AI code review and test generation, Lightrun sells production debugging, and Sonar (below) sells code quality tooling. That doesn't make the numbers wrong. But a company with a stake in the answer chose each sample and wrote each question, so read the figures as the direction of the problem and not its exact size. They all point the same way, and none of them describes an edge case.

#### The verification bottleneck

In [Sonar’s survey of more than 1,100 developers](https://www.sonarsource.com/blog/state-of-code-developer-survey-report-the-current-reality-of-ai-coding/), respondents estimated that AI helped produce 42% of the code they committed. They expected that share to reach 65% by 2027. Yet 96% said they didn’t fully trust the output. Think back to that service migration. How would a reviewer know which reads had to return the latest value?

Developers spend an average of 38% of their work week, roughly two full days, on debugging, verification and environment-specific troubleshooting linked to AI output (Lightrun).

AI coding tools made writing code faster and everything *after* writing code slower.

#### The testing tautology

Two agents can make the same wrong assumption. If the first writes the implementation and the second copies that assumption into the tests, you can have 90% coverage and still ship the bug.

False coverage is more dangerous than low coverage, because low coverage signals the risk and false coverage hides it. A test written by the same model that wrote the code can't verify that code independently; it only reflects the code back.

The tools that will command a premium in 2027 are those that break this tautology:

- TDD-first agents: Qodo's Alpha Agent applies test-driven development (TDD). Qodo also ran the incident survey above, so weigh this example with that in mind. It generates tests from the spec *before* the implementation, then uses those tests as the acceptance gate for code generation, so the test and the code have different authors by design.
- Formal property-based verification: Hypothesis (Python), fast-check (TypeScript) and jqwik (Java) generate thousands of random inputs against declared invariants, with no LLM heuristics involved. If the property holds, it holds however the code was written.
- Mutation testing: Stryker, pitest and mutmut inject faults into the code and check whether the tests catch them. A suite with 90% coverage and a 40% mutation score misses most of the faults it should catch. Mutation score measures directly whether the existing tests catch faults, which coverage can't show. Property-based tests answer a different question, whether the invariants hold, so the two complement each other.
- Multi-model review: a different model, or a model from a different provider, reviews the code one model wrote; for example, Claude writes and GPT reviews. Their blind spots don't overlap perfectly, so this improves on self-review structurally, though it guarantees nothing.

#### The technical debt no one wrote

A [preprint study](https://arxiv.org/abs/2603.28592), not yet peer-reviewed, analyzed 302,600 verified AI-authored commits across 6,299 repositories and found 484,366 distinct issues they introduced. Code smells made up 89.3% of all issues. More than 15% of commits from every AI coding assistant introduce at least one issue. 22.7% of those issues survive to the latest revision, unfixed and accumulating.

This debt differs structurally from debt that humans write. Suppose agents wrote 65% of a codebase, and humans reviewed it at the architectural level without inspecting line 4052. The codebase then becomes progressively *alien*: correct, working, even well structured, and understood by nobody on the team. When that model version is deprecated and a new model modifies the same file, the new model may not understand the implicit decisions of the old one.

Design decisions that used to live in the team's memory are being replaced by probabilistic artifacts that nobody can explain after the fact.

#### The secrets problem

[64% of valid secrets](https://csoonline.com/article/4171954) found in 2022 were still unrevoked in 2026 (GitGuardian). AI coding speeds up the creation of secrets more than their revocation: developers paste credentials into prompts, and code suggestions reproduce API keys from training data. New secrets appear faster than governance can clean them up.

#### What this means

I’d teach people to write a clear spec and review a change with the same care we put into teaching them to code.

The governance gap differs across the three markets. Enterprise low-code platforms inherit governance layers refined over a decade: permission models, audit logs and deployment controls. Pro-dev tools are retrofitting governance: GitHub's enterprise allowlists, GitLab's audit chains and the concept of [Cycode's AI Bill of Materials (AIBOM)](https://cycode.com/adlc-security). Citizen-dev platforms have almost none of it.

The market that turns governance into a product, where others treat it as a checkbox, wins the enterprise. You can add governance to a tool, but a platform has it by design.

The governance gap has a legal counterpart, and the legal counterpart has deadlines.

### The Legal Layer

Picture a team in Amsterdam using Cursor on individual accounts. Someone copied real customer emails from staging into a test file. If that file goes into a model request, where do those addresses go? Who processes them, under what terms, and for how long? To find out, the team needs to check its settings, [Cursor’s data handling practices](https://trust.cursor.com/faq) and its contract.

The engineer who picked the editor may never have seen the contract. The person who signed it may never have seen a test fixture.

#### EU AI Act: what applies to engineering teams

The [European Commission’s timeline](https://digital-strategy.ec.europa.eu/en/policies/regulatory-framework-ai) separates several dates that matter to engineering teams.

| Date | What takes effect |
|---|---|
| 2025-02-02 | Ban on prohibited practices; AI literacy obligation (already in force) |
| 2025-08-02 | Obligations for GPAI (general-purpose AI) models: technical documentation, copyright, training summary (already in force) |
| 2026-08-02 | Transparency duties for certain systems and content under Article 50 |
| 2027-12-02 and 2028-08-02 | Under the political agreement, high-risk rules for certain Annex III uses and for systems integrated into regulated products, respectively |

Using an assistant to write code doesn’t by itself make a project high-risk. Check what the finished system does. A tool that ranks job applicants raises different questions from one that formats source files. [Article 50](https://eur-lex.europa.eu/eli/reg/2024/1689/oj/eng) doesn’t require a label on every line of AI-assisted code.

If your company also provides a general-purpose AI model, check the provider obligations separately.

#### GDPR is the more immediate risk

Start with the data. Could you replace the real addresses in those tests with synthetic ones? That’s a simple way to apply the [GDPR’s data minimisation principle](https://eur-lex.europa.eu/eli/reg/2016/679/oj/eng).

If a vendor processes personal data on your behalf, check the terms required by Article 28, including any data processing agreement (DPA). Check subprocessors and international transfers separately.

Ask whoever bought the subscriptions to walk you through one actual request, from the editor to the model and back.

#### US policy: deliberately the opposite direction

US Executive Order 14179 directed agencies to remove barriers to AI adoption. Executive Order 14365 called for challenges to certain state laws. The White House’s March 2026 legislative framework sets out proposals. It doesn’t itself override state law.

For a team working across borders, check the scope of each law against the service, the data and the people involved.

#### IP and copyright: the open question

The litigation in *Doe v. GitHub* raises a question developers already face in review. If a suggestion reproduces someone else’s code, what licence conditions come with it?

If a passage looks familiar, check the source and licence before merging it.

Then read the contract for the product you actually use.

- Check which products qualify for Microsoft’s [Customer Copyright Commitment](https://learn.microsoft.com/en-us/copilot/security/faq-data-compliance) and which safeguards you have to enable.
- [OpenAI’s service terms](https://openai.com/policies/service-terms/) include output coverage for certain customers, with exclusions.
- With Anthropic, check which agreement applies to the service and the channel you bought it through.

A claim about training data and a claim about code you shipped are different questions. Ask which one the contract covers.

### Four Scenarios

Here are four ways this could play out, and what would make me change my mind about each.

#### Scenario A: Segmentation holds

This is the most likely outcome. The markets deepen their specialization: pro-dev tools become agent orchestration platforms, and enterprise low-code platforms become the governance layer for every agent working on enterprise data. Citizen-dev tools settle into their segment, useful for disposable software and limited by their security ceiling.

The evidence: 73% of developers use several tools, and the market is fragmenting into eight or more categories. Enterprise budget holders standardize on one or two tools within a segment and none across segments. And IDE history sets a precedent, because classical IDEs, VS Code and Vim still coexist after decades of supposed consolidation.

This scenario weakens if a single agent consistently outperforms specialized tools on their own benchmarks. The same agent would have to win SWE-Bench for pro-dev, metamodel traversal for low-code and no-config onboarding for citizen-dev, all three at once.

#### Scenario B: One agent captures all three

Claude Code or an equivalent expands to the terminal, the IDE, the desktop, the web and mobile and starts serving non-coders, so one tool serves all users.

The current evidence against it is the gap in cognitive style between the terminal-native developer, the visual builder and the person who says "I just want an outcome". That gap is a fundamental difference in how people relate to software, which a better UX won't close. The gap survives even when the same tool is available to all three audiences.

The falsifiable signal: a non-engineer, such as a product manager, a designer or a business analyst, completes a production-grade deployment using only a terminal agent, with nobody helping. If this happens at scale, revisit the entire thesis.

A more likely forcing function is enterprise procurement that mandates one AI tool across the organization as a licensing condition, because IT enforces it whatever the users prefer. Every earlier attempt at this produced shadow tooling and developer attrition, for example Eclipse RCP mandates in the 2000s and VS-only shops in the 2010s. A mandate can reduce the diversity you see, but it has never removed the diversity people practice.

#### Scenario C: Platforms become the layer

Internal developer platforms become control planes for agents. Developers interact with the platform, and the specific tool becomes interchangeable.

This doesn't collapse the three markets; it adds a governed infrastructure layer above all of them. The markets diverge at the user level and converge at the infrastructure level.

Uber’s investment in shared tools is one sign of this. Netflix Data Bridge shows how several interfaces can share one set of controls.

The falsifiable signal: Backstage, Port or Harness IDP ships MCP routing as a default, first-class feature in a GA release. It has to appear in the core product changelog, and a plugin or community extension doesn't count. At that moment the platform layer stops being a pattern that only big tech uses.

My read is that A and C will happen together: the markets diverge at the user level while the infrastructure converges at the platform level, and each movement reinforces the other.

A fourth scenario sits outside the A/B/C frame. A, B and C are market outcomes, and the fourth is a technological condition that changes the probability of all three.

#### Scenario D: On-device AI collapses the cost structure

AI inference moves to the edge: Apple Silicon with 128GB or more of unified memory, dedicated NPUs (neural processing units) and next-generation laptop GPUs. The model runs where the developer sits, with no API call, no vendor and no network latency.

The memory already exists. The Mac Studio with M3 Ultra shipped in March 2025 with up to 512GB of unified memory, and [Apple has since cut the top option to 256GB](https://9to5mac.com/2026/03/05/apple-no-longer-offers-m3-ultra-mac-studio-with-original-highest-ram-configuration/). 256GB is enough to run a 70B-parameter model at full precision with a 200,000-token context window. What keeps the VRAM tax in place is price: a 256GB configuration costs more than the $5,000 line in the signal below, so only developers whose employers buy top-spec hardware escape it today.

If frontier-competitive inference becomes a one-time hardware purchase amortized over three years, the SaaS subscription model loses pricing power. The compliance argument becomes trivial, because no data leaves the machine. Governance gets simpler, because the organization controls the model, the weights and the guardrails.

The current evidence against it: on-device models today (32B parameters) still lag frontier models (400B or more) on long-horizon reasoning across many files. DeepSeek V4 Pro, at 80.6% on SWE-Bench Verified, has open weights, but the gap is closing and hasn't closed. Reasoning at the architecture level and coherence across a codebase still favor models at datacenter scale.

The falsifiable signal: a 70B+ open-weight model running on consumer hardware (a machine under $5,000) comes within 3 percentage points of the Claude and GPT frontier models on SWE-Bench Verified. When that happens, cheap local hardware threatens the subscription model itself.

Scenario D doesn't remove the need for governance, specs and platform engineering, which stay necessary wherever inference runs. A local model without a spec produces the same plausible but wrong code as a cloud model without one. The tool layer gets cheaper, and the discipline layer keeps its price, which is human attention.

### What to Watch

Here’s what I’m watching and what would change my mind.

| Signal | What it updates |
|--------|-----------------|
| ACP adoption reaches all major editors | Protocol convergence confirmed; choice of editor is purely a UX preference |
| A non-engineer deploys to production through a terminal agent, unassisted | Scenario B becomes more likely |
| Enterprise procurement enforces a single AI tool across the organization | Scenario B through forced consolidation |
| Agent swarms reach >80% task completion at enterprise scale | One developer can do much more alone |
| Backstage, Port or Harness ships MCP routing as a GA default | The platform layer becomes a commercial default |
| A big tech company publishes its agent platform architecture openly | IDP vendors accelerate; the advantage of building in-house shrinks |
| A major observability vendor ships tooling for an AI audit plane | Multi-agent debugging moves from custom builds to products |
| An agentic loop incident costing five figures becomes public, naming the organization | FinOps reaches the board; hard token quotas become standard |
| A major vibe coding platform ships a governance tier with audit logs | Citizen-dev moves toward enterprise |
| OutSystems Context Graph reaches 10%+ customer adoption | Platform openness confirmed at scale; the structural advantage moves from claim to data |
| Mitigations for MCP overhead close the cost gap between CLI and MCP to <2x | The cost advantage of the CLI disappears; the governance premium of MCP is justified |
| A 70B+ open-weight model on consumer hardware comes within 3% of the frontier on SWE-Bench | Scenario D: the subscription model comes under heavy pressure; self-hosting becomes the default |

---

I see two jobs for a principal engineer in 2026. One is to make sure people can switch tools without losing the context, checks and review rules they rely on. The other is to leave engineers enough quiet time to think.

The second job is harder to put on a roadmap.

I keep thinking about React, Kafka and the relational model. Each started with someone questioning how we build things. If every hour we save on coding goes straight into reviewing another agent’s output, when do we get to question the design itself?

That’s the time I’d protect.

---

## References

### Data and Research

- Ivern AI, "State of AI Agents in Development" (n=312 developers, April 2026): [ivern.ai](https://ivern.ai/blog/state-of-ai-agents-developer-survey-2026)
- Qodo and Censuswide, "The AI Coding Paradox" (n=500 US IT engineers, March 2026): [qodo.ai/resources/the-ai-coding-paradox](https://qodo.ai/resources/the-ai-coding-paradox)
- Sonar, "State of Code Developer Survey" (n=1,100+ developers, January 2026): [sonarsource.com](https://www.sonarsource.com/blog/state-of-code-developer-survey-report-the-current-reality-of-ai-coding)
- Lightrun, "State of AI-Powered Engineering" (n=200 SRE and DevOps leaders, 2026): [venturebeat.com](https://venturebeat.com/technology/43-of-ai-generated-code-changes-need-debugging-in-production-survey-finds)
- CloudBees, "State of Code Abundance" (n=213 enterprise technology leaders, May 2026): [cloudbees.com/newsroom](https://cloudbees.com/newsroom)
- Study of technical debt introduced by AI (302,600 commits, 6,299 repositories; preprint, not yet peer-reviewed): [arxiv.org/abs/2603.28592](https://arxiv.org/abs/2603.28592)
- Tian Pan, "The Agent Specification Gap" (2026; cites the 41.8% failure rate from specification gaps and the SLUMP benchmark): [tianpan.co](https://tianpan.co/blog/2026-04-19-agent-task-specification-gap)
- GitGuardian, data on secret revocation (64% unrevoked since 2022): [csoonline.com](https://csoonline.com/article/4171954)
- SWE-Bench Verified leaderboard (May 2026): [swebench.com](https://swebench.com)
- CNCF Platform Engineering Survey (73% of platform teams have integrated AI, 2026): [via leanopstech.com](https://leanopstech.com/blog/platform-engineering-trends-2026/)
- Gartner: 80% of large organizations with platform teams by 2027; 84% of organizations with fusion teams (2024)

### Products and Announcements

- GitHub Copilot Code Review (60 million reviews, 12,000 organizations): [github.blog](https://github.blog/ai-and-ml/github-copilot/60-million-copilot-code-reviews-and-counting/)
- GitHub "Fix with Copilot" (May 2026): [github.blog/changelog](https://github.blog/changelog/2026-05-19-easily-apply-copilot-code-review-feedback-with-copilot-cloud-agent/)
- GitHub Copilot Code Review billing moves to Actions minutes (2026-06-01): [github.blog/changelog](https://github.blog/changelog/2026-04-27-github-copilot-code-review-will-start-consuming-github-actions-minutes-on-june-1-2026/)
- GitHub one-click fix for failing Actions (May 2026): [github.blog/changelog](https://github.blog/changelog/2026-05-18-one-click-fixes-for-failing-actions-with-copilot-cloud-agent/)
- GitHub Spec Kit: [github.com/github/spec-kit](https://github.com/github/spec-kit)
- Anthropic model deprecations (Claude 3 Opus retired 2026-01-05): [platform.claude.com](https://platform.claude.com/docs/en/about-claude/model-deprecations)
- Google PaLM API deprecation (August 2024): [ai.google.dev](https://ai.google.dev/palm_docs/deprecation)
- Mac Studio M3 Ultra memory options (9to5Mac, March 2026): [9to5mac.com](https://9to5mac.com/2026/03/05/apple-no-longer-offers-m3-ultra-mac-studio-with-original-highest-ram-configuration/)
- Cursor data use and Privacy Mode: [cursor.com/data-use](https://cursor.com/data-use)
- GitLab Code Review Flow ($0.25 per MR, March 2026): [about.gitlab.com/blog](https://about.gitlab.com/blog/agentic-code-reviews-with-flat-rate-pricing)
- GitLab 19.0 Developer Flow (May 2026): [about.gitlab.com/blog](https://about.gitlab.com/blog/transform-mrs-to-automated-workflow)
- Claude Code as an external agent in GitLab: [about.gitlab.com/blog](https://about.gitlab.com/blog/claude-code-and-gitlab)
- Cursor 3: [cursor.com/blog/cursor-3](https://cursor.com/blog/cursor-3)
- Zed Agent Client Protocol (ACP): [zed.dev/acp](https://zed.dev/acp)
- OpenCode: [github.com/opencode-ai/opencode](https://github.com/opencode-ai/opencode)
- Codex CLI (OpenAI): [openai.com/index/introducing-codex](https://openai.com/index/introducing-codex)
- Augment Code (51.80% on SWE-Bench Pro): [augmentcode.com](https://augmentcode.com)
- Amazon Q Developer Transform: [aws.amazon.com/q/developer/transform](https://aws.amazon.com/q/developer/transform)
- Amazon Q Developer pricing: [aws.amazon.com/q/developer/pricing](https://aws.amazon.com/q/developer/pricing)
- OpenClaw (374,000 stars): [github.com/openclaw/openclaw](https://github.com/openclaw/openclaw)
- Trae IDE (ByteDance): [trae.ai](https://trae.ai)
- CodeRabbit (2 million repositories, $40M in annual recurring revenue): [landing.coderabbit.ai](https://landing.coderabbit.ai)
- Cycode AIBOM and ADLC Security: [cycode.com/adlc-security](https://cycode.com/adlc-security)
- Mendix mx-cli: [github.com/mendixlabs/mxcli](https://github.com/mendixlabs/mxcli)
- Meowary (my context engineering template): [github.com/retran/meowary](https://github.com/retran/meowary)

### Compliance and Legal

- EU AI Act implementation timeline: [ai-act-service-desk.ec.europa.eu](https://ai-act-service-desk.ec.europa.eu/en/ai-act/timeline/timeline-implementation-eu-ai-act)
- CVE-2025-48757 (Lovable RLS vulnerability, CVSS 9.3): [nvd.nist.gov](https://nvd.nist.gov/vuln/detail/CVE-2025-48757)
- *Doe v. GitHub* (court order): [courtlistener.com](https://storage.courtlistener.com/recap/gov.uscourts.cand.407208/gov.uscourts.cand.407208.220.1.pdf)
- US Executive Order 14179 (January 2025), removing barriers to AI adoption: [whitehouse.gov](https://www.whitehouse.gov/presidential-actions/removing-barriers-to-american-leadership-in-artificial-intelligence/)
- US Executive Order 14365 (December 2025), AI Litigation Task Force and state regulation: [whitehouse.gov](https://www.whitehouse.gov/presidential-actions/executive-order-on-artificial-intelligence/)
- White House National AI Legislative Framework (March 2026): [whitehouse.gov](https://www.whitehouse.gov/ostp/news-updates/2026/03/national-ai-legislative-framework/)

### Version history

| Version | Date | Changes |
|---|---|---|
| 2.0 | 2026-12-24 | Clarified the examples and terminology, checked legal and product details, and added two dated notes on GitHub Copilot. |
| 1.0 | 2026-05-27 | First publication. |
