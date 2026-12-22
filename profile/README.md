# Aenea Labs

I’m **LaVon Rutledge**. Aenea Labs is where I share some of the software I build in my spare time. I’m interested in multi-agent systems, security engineering, and how people decide when to trust an AI agent.

## Project Aura

I built [**Aura**](https://github.com/aenealabs/aura) to see how AI agents could help fix security issues in code. I describe the problem, and three agents (Coder, Reviewer, and Validator) draft, check, and revise a patch. Every patch requires human approval.

I used AWS for development and testing. I’m still working on connecting scanner findings to the agents and running their patches in an isolated sandbox.

Python 3.11+ · [Project status and test counts](https://github.com/aenealabs/aura/blob/main/docs/PROJECT_STATUS.md) · [Architecture decisions](https://github.com/aenealabs/aura/tree/main/docs/architecture-decisions) · [BSL 1.1](https://github.com/aenealabs/aura/blob/main/LICENSE) (Apache 2.0 from March 23, 2030)

## Python libraries for AI agents

These four packages run on Python 3.9 or later and use only the standard library. I publish them on PyPI under the MIT license.

| Package | What it does | PyPI |
| --- | --- | --- |
| [**polytools**](https://github.com/aenealabs/polytools) | Turns Python type hints into tool definitions for OpenAI, Anthropic, Gemini, and MCP. | [![polytools on PyPI](https://img.shields.io/pypi/v/polytools?color=blue&label=)](https://pypi.org/project/polytools/) |
| [**contexttrim**](https://github.com/aenealabs/contexttrim) | Fits a conversation into a model’s context window and reports what it removed and why. | [![contexttrim on PyPI](https://img.shields.io/pypi/v/contexttrim?color=blue&label=)](https://pypi.org/project/contexttrim/) |
| [**injectionshield**](https://github.com/aenealabs/injectionshield) | Checks web pages, emails, and tool results for signs of prompt injection using offline rules. | [![injectionshield on PyPI](https://img.shields.io/pypi/v/injectionshield?color=blue&label=)](https://pypi.org/project/injectionshield/) |
| [**agentcassette**](https://github.com/aenealabs/agentcassette) | Records an agent run and replays it in tests without calling the model again. | [![agentcassette on PyPI](https://img.shields.io/pypi/v/agentcassette?color=blue&label=)](https://pypi.org/project/agentcassette/) |

## Mission Control

[**Mission Control**](https://github.com/aenealabs/mission-control) brings together five apps I built for people who manage engineering software. The apps use code to calculate results and check citations. AI drafts explanations, and people review the recommendations and make the decisions.

| App | What it does |
| --- | --- |
| [**Leadership Pilot**](https://github.com/aenealabs/leadership-pilot) | Ranks problems raised in interviews and drafts weekly updates with citations. |
| [**PLM Insight**](https://github.com/aenealabs/plm-insight) | Flags duplicate parts, missing export classifications, and errors in bills of materials. It also shows where engineering changes stall. |
| [**Support Pilot**](https://github.com/aenealabs/support-pilot) | Answers questions with citations from the knowledge base and drafts articles for recurring support issues. |
| [**App Portfolio**](https://github.com/aenealabs/app-portfolio) | Highlights unused licenses, upcoming renewals, and applications with overlapping functions. |
| [**Backlog Pilot**](https://github.com/aenealabs/backlog-pilot) | Turns requests into prioritized user stories and maps them to a roadmap based on team capacity. |

[Watch the demo (4:50)](https://github.com/aenealabs/mission-control/blob/main/media/mission-control-suite-demo.mp4) to see how the apps work together using fictional data and recorded AI responses.

## How I build

I use AI coding tools to help develop and maintain these projects. A few principles guide my work, especially when I’m designing for regulated environments.

- **Limit permissions.** Give each agent only the access it needs and define which actions require human approval.
- **Check the evidence.** Use explicit rules to verify numbers, citations, and policy constraints in model output.
- **Make tests repeatable.** Replay recorded interactions so I can test changes against the same inputs.
- **Document decisions.** Keep an audit trail of automated actions and record why I made key design choices.

## What’s next

**SSDLC Checker** will compare evidence from code repositories and backlogs with the practices in the NIST Secure Software Development Framework. I plan to include a link to the supporting evidence for each finding.

---

I named Aenea Labs after Aenea, a character in Dan Simmons’s [*The Rise of Endymion*](https://en.wikipedia.org/wiki/The_Rise_of_Endymion).
