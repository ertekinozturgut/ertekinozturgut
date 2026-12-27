<p>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/name-dark.svg">
  <img src="./assets/name-light.svg" width="100%" alt="Ertekin Özturgut">
</picture>
</p>

I lead the Next-Generation Digital Solutions unit at Toyota Türkiye. We take problems from the field and build AI into the systems around them. Nine years of .NET, CRM and integration work sit underneath, and a growing share of what I write is TypeScript and React Native.

## What I build with

<p><img src="./assets/stack.svg" width="100%" alt="Seven lines merge into one. TypeScript: React, Next.js, n8n nodes, Supabase, Playwright. .NET: ASP.NET Core, EF Core, SQL Server, SignalR, Razor. Mobile: React Native, Expo, iOS, Android. AI: Azure OpenAI, Semantic Kernel, MCP, Azure AI Studio, RAG. Local LLM: Ollama, Qdrant, Whisper, Qwen, Docker. Automation: Copilot Studio, n8n, Hermes, Power Platform, Codex and Claude. Delivery: Azure DevOps, GitHub Actions, CodeQL, Stryker, ArchUnitNET."></p>

## AI at Toyota Türkiye

<p><img src="./assets/kaizen.svg" width="100%" alt="300+ Kaizen project videos are transcribed on-premise, analysed into KPI and PDCA summaries, and answered by KAI, a Copilot Studio agent."></p>

| Project | What it does | My part |
| --- | --- | --- |
| **HR chatbot** | Toyota Türkiye's first AI system in production | Managed delivery from requirements to go-live |
| **Kaizen Portal** | Turns 300+ project videos into searchable KPI and PDCA summaries, processed on-premise | Led the AI workstream |
| **KAI** | Copilot Studio agent that finds past projects and reuses what they learned | Designed and developed |
| **Lead routing for Lexus** | Reads an incoming lead, works out the intent and suggests a first route to the dealer consultant | Designed and built |
| **Customer sentiment** | Classifies leads, surveys, calls and complaints | Mentored the work |

This code stays private. The projects below are open.

## Projects, running

### [VideoAtlas](https://github.com/ertekinozturgut/ai-powered-video-player)

Ask a recording a question and land on the second that answers it. .NET 10, with speech, language model and embeddings chosen separately.

<p><img src="./assets/videoatlas.webp" width="100%" alt="VideoAtlas recording: a question is typed, the answer quotes two transcript lines, and clicking a source moves the video to that second."></p>
<p><img src="./assets/how-videoatlas.svg" width="100%" alt="Speech becomes timestamped text, text is grouped into topics, and each answer moves the video to the second that supports it."></p>

The project's own interface, recorded in quote-search mode with a sample talk.

### [ai-sdlc-example](https://github.com/ertekinozturgut/ai-sdlc-example)

A deliberately small task board inside a complete AI-native delivery process. When a metric leaves its control band, a script catches it and the next intent is opened.

<p><img src="./assets/sdlc-demo.webp" width="100%" alt="Recording: tasks are added to the board, then a monitoring script reports a 2 sigma breach and the intent file it led to is shown."></p>
<p><img src="./assets/sdlc.svg" width="100%" alt="Plan, design, build, test, deploy and maintain form a closed loop. People approve the key gates, and a production alert opens the next intent."></p>

### [strapi-agent-squad](https://github.com/ertekinozturgut/strapi-agent-squad)

Contract tests and security gates for Strapi 5 and TypeScript. This is its real output on the two test projects in the repository: 12 findings on the vulnerable one, none on the secure one.

<p><img src="./assets/strapi.webp" width="100%" alt="Terminal recording: the scanner lists 12 findings with severity and CWE number on the vulnerable project, then zero findings on the secure project."></p>

### [agent-squad](https://github.com/ertekinozturgut/agent-squad)

Eight AI roles, one task at a time, 175 .NET rules checked with ArchUnitNET, Opengrep, CodeQL, Stryker and Roslyn. There are editions for [Strapi and React](https://github.com/ertekinozturgut/agent-squad-strapi) and for React Native.

<p><img src="./assets/how-agent-squad.svg" width="100%" alt="One task moves from analysis to design, build and review. Review can send it back to build with a reason. Only a task that passes the gate is done."></p>

### [n8n-nodes-azuredevops-advanced](https://github.com/ertekinozturgut/n8n-nodes-azuredevops-advanced)

I kept rebuilding Azure DevOps calls by hand in n8n, so I wrote one TypeScript node for all of them.

<p><img src="./assets/how-n8n-node.svg" width="100%" alt="Any n8n trigger reaches one node. The node offers ten Azure DevOps resources and more than forty operations, then calls the REST API."></p>

## Choosing the automation tool

<p><img src="./assets/switchyard.svg" width="100%" alt="A new task is switched to one of five lanes. Copilot Studio when users already live in Microsoft 365. n8n for many systems, custom logic and your own server. Codex and Claude schedules for recurring work that needs judgement. Hermes for a long job done by a team of agents. Zapier for two SaaS tools and one simple link."></p>

- **Copilot Studio** runs KAI. I wrote about [what its new agent structure gives and takes away](https://www.linkedin.com/pulse/copilot-studio-yeni-agent-yap%C4%B1s%C4%B1-neler-kazand%C4%B1k-ertekin-%C3%B6zturgut-fgwrf/) (Turkish).
- **n8n** is where I go when a flow crosses many systems and needs its own logic, like the Azure DevOps node above.
- **Codex and Claude schedules** are for recurring work that needs judgement, not just a trigger: a review, a check, a report.
- **Hermes** runs my virtual software team: 12 agents, 100+ Kanban tasks, models from 4 providers. The main lesson: a crowd of agents can make the result worse, and process design matters more than headcount.
- **Zapier** is for the links that need no logic of their own.

The long comparison is here: [n8n or Copilot Studio: Lego, or ready-made furniture?](https://www.linkedin.com/pulse/n8n-vs-copilot-studio-lego-mu-haz%C4%B1r-mobilya-m%C4%B1-ertekin-%C3%B6zturgut-dq8if/) (Turkish)

## Local LLM or Azure

<p><img src="./assets/local-or-cloud.svg" width="100%" alt="The same .NET application answers with Ollama on a local machine or Azure OpenAI in the cloud, depending on one setting."></p>

Some data should never leave the building, so I design for both from the start. The provider is a setting, not a rewrite.

- VideoAtlas mixes both: local Whisper for speech, or Azure Speech and Azure OpenAI when scale matters more.
- At DevFest Eskişehir 2026 I showed video search running on a 12 GB gaming GPU with open models and no cloud API.

## Mobile

I work in React Native and Expo for iOS and Android. The latest is an iOS game with automated simulator tests.

If you are moving AI from pilot to daily use, [write to me on LinkedIn](https://www.linkedin.com/in/ertekin-ozturgut/).
