<p align="center"><sub>Washington University in St. Louis</sub></p>

<h1 align="center">GitHub Copilot at WashU</h1>

<p align="center"><b>Plans and AI credits, managing context, and getting the most from Copilot without running out</b><br>WashU IT Enterprise AI</p>

> [!WARNING]
> **DRAFT.** Plans and billing were checked against GitHub's docs and WashU's GitHub page in December 2026 and may
> change. For access and current pricing, see [GitHub at WashU](https://it.washu.edu/github/). Before you use any AI
> tool with university data, check **[ai.wustl.edu](https://ai.wustl.edu/)**.

> [!IMPORTANT]
> **Personal accounts aren't covered, even with a @wustl.edu email.** An account you sign up for yourself isn't
> protected by any WashU agreement. Use only the **WashU-managed workspace** you reach through WashU sign-in, and
> remember that only specific tools and APIs are approved for PHI. Check **[ai.wustl.edu](https://ai.wustl.edu/)**.

---

## In one minute

- **Use your WashU-managed GitHub account** (the one that signs in with your WashU Key). A personal GitHub account isn't covered by WashU's agreements, even if it uses your @wustl.edu email.
- **Copilot isn't approved for PHI or confidential data.** Keep it out of your prompts and your repositories. Check [ai.wustl.edu](https://ai.wustl.edu/) for current approvals.
- **Use the minimum data needed, and delete chats when you're done.**
- **Inline code completions are unlimited. Chat and agents use AI credits**, so the model you pick and how much context you send decide how far your credits go.

## Plans and AI credits

Since June 2026, Copilot Business and Enterprise use **GitHub AI credits** instead of request counts.

> [!NOTE]
> The prices and credit amounts below are **GitHub's list prices**, for context. WashU's pricing, plans, and
> eligibility can differ; **[ai.wustl.edu](https://ai.wustl.edu/)** and [GitHub at WashU](https://it.washu.edu/github/) are the authority.

| Plan | GitHub list price | AI credits per user, per month | Best for |
|---|---|---|---|
| **Copilot Business** | $19 per user per month | 1,900 | Everyday coding help in your editor |
| **Copilot Enterprise** (WashU lists it as *Premium*) | $39 per user per month | 3,900 | Heavy use of chat, agents, or higher-cost models |

**How credits work**

- **1 credit = $0.01 of model usage.** Each chat or agent request uses credits based on the model and how many tokens go in and out.
- **Inline completions and next edit suggestions don't use credits.**
- **Chat, the CLI, the cloud agent, and Spaces do.** Bigger models and bigger context use more.
- **Credits reset on the 1st of each month** (00:00 UTC) and don't carry over.
- **Organizations can set budgets** that stop usage when reached. If you run out, ask your department or WashU IT.

**Check your usage**

- **In VS Code:** click the Copilot icon in the status bar to see usage and the reset date.
- **On github.com:** profile picture → **Copilot settings** → **Usage**.

## Get access

1. Request Copilot through WashU IT. See [GitHub at WashU](https://it.washu.edu/github/) for eligibility, plans, and how to request.
2. Install your editor's Copilot extension (for VS Code: GitHub Copilot) and sign in with your **WashU GitHub account**.
3. Confirm the account shown in your editor is your WashU one before you start.

## Make your credits last

| Do this | Why |
|---|---|
| **Use a light or "Auto" model for routine work** | Simple edits, tests, and explanations don't need the largest model |
| **Save large models for hard problems** | They can cost many times more per request |
| **Start a new chat when you change topics** | The whole conversation is sent with every request |
| **Attach only the files you need** | Less context, lower cost, better answers |
| **Plan before you implement** | A short plan is cheaper to fix than a wrong implementation |
| **Keep thinking effort at the default** | Raise it only for genuinely hard problems |
| **Exclude generated and vendor files** | So they don't fill the context |
| **Turn off tools and MCP servers you aren't using** | Each one adds to every request |

More: [Optimize your AI usage](https://docs.github.com/en/copilot/tutorials/optimize-ai-usage) (GitHub docs).

## Manage context

### Give Copilot standing instructions

| File | What it does |
|---|---|
| `.github/copilot-instructions.md` | Repository-wide instructions for every Copilot request in the repo |
| `.github/instructions/NAME.instructions.md` | Instructions for certain paths only, using `applyTo: "**/*.ts"` in the front matter |
| `AGENTS.md` | The cross-tool standard; Copilot uses the nearest one in the folder tree. **Recommended** if your team also uses Claude Code or Codex. See the [AGENTS.md guide](https://github.com/washu-ent-ai-training/guide-agents-md) |

Keep them short: build and test commands, conventions, and "don't" rules. Don't put secrets or internal hostnames in them.

### Add the right context in chat

- Type **`#`** followed by a file or folder name, or use **`#selection`** for highlighted code.
- Use the **Add Context (+)** button, drag files in, or paste an issue or pull request link.
- Attach a screenshot when the problem is visual (requires a model that supports images).
- Use **`/compact`** to summarize a long chat, or start a new session for unrelated work.

### Share context with your team

**Copilot Spaces** collect repositories, files, issues, and notes into a shared space your team can ask questions
about. Questions in a space use AI credits.

### Keep files out

**Content exclusion** (Business and Enterprise) stops Copilot from using chosen files. It isn't a security boundary,
and third-party MCP servers may not respect it, so **keep sensitive files out of the repository** in the first place.

## Two data habits

- **Use the minimum data needed.** Give the tool only the files, rows, and fields the task requires, especially for anything you want to protect. Smaller is safer, and usually gives better answers.
- **Delete chats when you're done.** Clear Copilot Chat sessions you no longer need, and don't keep conversations or transcripts with sensitive context longer than you need them.

## Use agents carefully

- The **cloud agent** can take an issue and open a pull request. It works on its own branch and can't approve or merge its own work.
- **Review every agent pull request** like one from a new teammate: read the diff, run the tests, check new dependencies.
- Workflows on agent pull requests wait for someone with write access to approve them. Read the changes before you click **Approve and run workflows**.

## Code responsibly

- **You're accountable for the code you commit**, whoever wrote it.
- **Check suggestions that match public code.** Depending on your organization's setting, Copilot blocks them or shows references with the source and license.
- **Check every new dependency** is real, maintained, and suitably licensed.
- See [AI Coding: Context, Cost, and Responsible Use](https://github.com/washu-ent-ai-training/guide-ai-coding-practices) for habits that work with any tool.

## Learn more

- [GitHub at WashU](https://it.washu.edu/github/) · [AI tools at WashU](https://ai.wustl.edu/)
- GitHub docs: [Plans](https://docs.github.com/en/copilot/get-started/plans) · [Billing and AI credits](https://docs.github.com/en/copilot/concepts/billing-and-usage/organizations-and-enterprises/billing) · [Monitor usage](https://docs.github.com/en/copilot/how-tos/manage-and-track-spending/monitor-ai-usage) · [Custom instructions](https://docs.github.com/en/copilot/how-tos/configure-custom-instructions/add-repository-instructions) · [Content exclusion](https://docs.github.com/en/copilot/concepts/context/content-exclusion)
- VS Code docs: [Chat context](https://code.visualstudio.com/docs/copilot/chat/copilot-chat-context) · [Optimize usage](https://code.visualstudio.com/docs/agents/guides/optimize-usage)

---

<p align="center"><sub><b>DRAFT</b> · WashU IT Enterprise AI · Washington University in St. Louis<br>
Not affiliated with or endorsed by GitHub. Read-only. For WashU internal use; see <a href="LICENSE">LICENSE</a>.</sub></p>
