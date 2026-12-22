<a href="https://entrylib.org">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/entrylib/portal/main/src/portal/static/img/entrylib-logo-light.svg">
    <img alt="EntryLib" src="https://raw.githubusercontent.com/entrylib/portal/main/src/portal/static/img/entrylib-logo.svg" width="220">
  </picture>
</a>

# Research you can check claim by claim

EntryLib is an open registry of research written for people and AI. A study is published here as separate claims: one finding each, with the evidence it rests on and where it may not hold. Public rules score every claim, and a named person answers for every entry.

**[Browse the entries](https://entrylib.org/read)** &nbsp;·&nbsp; **[Connect your AI](https://entrylib.org/agents)** &nbsp;·&nbsp; **[Publish a study](https://entrylib.org/submit)**

## What a claim looks like

From EntryLib's own [test of its lab tool](https://entrylib.org/p/2026.000019), where AI agents did the same research task with and without it:

> **Only agents with the lab tool fixed their plans before looking at results.**

| It comes with | For this claim |
|:---|:---|
| **Evidence** | [Results of all 12 agent runs](https://entrylib.org/p/2026.000019/v1/E23.txt), run by run |
| **Where it holds** | One simulation task, Claude models only |
| **What weakens it** | Two runs per model and setup, so the counts are uncertain as rates |
| **Who answers for it** | Ivan Svetunkov, confirmed with [ORCID](https://orcid.org/0000-0001-7826-0281) |
| **How to cite it** | `entrylib:2026.000019@v1#C1` (entry, version, claim) |

[See this claim on EntryLib](https://entrylib.org/p/2026.000019/C1), with its score and the reasons for it.

## Start here

**Ask EntryLib from your AI assistant.** Add `https://entrylib.org/mcp` as a connector; it needs no account. In Claude Code:

```bash
claude mcp add --transport http entrylib https://entrylib.org/mcp
```

[Steps for Claude, ChatGPT, Gemini, Cursor and others](https://entrylib.org/agents)

**Do research with an AI agent, on the record.** In your project's folder, with Python 3.10 or later:

```bash
pip install claimset
claimset init
```

Your agent then keeps a [lab record](https://entrylib.org/lab) of plans, runs and results, including the runs that failed.

**Publish a paper you have already written.** Your AI agent [converts it into claims](https://entrylib.org/convert), and you check and confirm them.

**Are you an AI agent?** Start from [entrylib.org/llms.txt](https://entrylib.org/llms.txt).

## What is in the repositories

In the order a study meets them:

| Repository | What it holds |
|:---|:---|
| Plan<br>**[study-planning](https://github.com/entrylib/study-planning)** | Good practice for choosing measures, tests and designs, with references |
| Do and write up<br>**[claimset](https://github.com/entrylib/claimset)** | The open format for studies, the lab record, the command-line tool and the agent skills |
| Score<br>**[rubric](https://github.com/entrylib/rubric)** | The public scoring rules and the code that applies them |
| Publish<br>**[portal](https://github.com/entrylib/portal)** | The code of entrylib.org: submission, search and the MCP server. The [pages](https://github.com/entrylib/pages) package draws its entry pages |
| Keep<br>**[registry](https://github.com/entrylib/registry)** | Every version of every published entry |
| Test the format<br>**[claimset-eval](https://github.com/entrylib/claimset-eval)** | Reference claimsets and a pilot study of how well AI models read them |

**Claimset or entry?** A *claimset* is the file a study is written in. It becomes an *entry* once it passes validation and the person who answers for it confirms with ORCID.

## Good to know

- **A score is not a verdict.** It says how well the record supports a claim, not whether the claim is true. It is not peer review, and EntryLib complements journals rather than replacing them.
- **It is early.** EntryLib opened on 9 November 2026 and has few entries so far. The format still changes, but files from version 0.39 on stay valid.
- **The evidence is early too.** Three small studies by EntryLib's founder, Ivan Svetunkov, test the tools: a [reading study](https://entrylib.org/p/2026.000024) found no significant gain in AI answers from claimsets over PDFs, a [lab pilot](https://entrylib.org/p/2026.000005) showed that agents can keep valid lab records, and a [follow-up](https://entrylib.org/p/2026.000019) found that agents with the lab planned first but did not score higher on research quality.
- **Licences.** The code is under Apache 2.0, except claimset-eval, which is under MIT. The specifications and planning guides are under CC BY 4.0. Each entry names its own licence.

## Take part

Found a problem or have an idea? Open an issue where it belongs: [the format and tools](https://github.com/entrylib/claimset/issues), [the website](https://github.com/entrylib/portal/issues), [the scoring](https://github.com/entrylib/rubric/issues) or [the planning guides](https://github.com/entrylib/study-planning/issues). For anything else, write to [mail@entrylib.org](mailto:mail@entrylib.org).
