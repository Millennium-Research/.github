# Millennium Research

We build security for AI agents and prove its decision logic in Lean.

Coding agents now run commands, edit files, call other services and spend money, often while nobody is watching. Something has to decide which of those actions go ahead. We think that decision should rest on a proof a machine has checked.

We make two products. YOLO is a Mac app for developers who run agents in auto mode. Our guard is for companies, and holds coding agents to a rulebook the team approves. We also publish research in formal verification.

## YOLO

[YOLO](https://www.millenniumresearch.ai/yolo) puts your own rules around auto mode. Claude Code, Codex, Antigravity, GitHub Copilot and Grok Build all follow the same ones.

With protection on, YOLO blocks access to recognized credential files, such as keys and SSH files, in supported sessions. Routine work you have approved, like running the project's tests, goes ahead without a prompt. A force push waits for your answer.

Before your agent uses a skill from GitHub, YOLO checks it for instructions hidden from you. You can also set a monthly limit: YOLO warns you as reported usage gets close and pauses new supported tasks once it is reached. If an edit was a mistake, you can undo it as long as the file still matches the version YOLO recorded.

YOLO can also pass work between a planning chat and the chat writing the code. You choose which chats may exchange replies.

YOLO is free, with a paid Pro version. It needs Apple silicon and macOS 14 or later. [Join the waitlist](https://www.millenniumresearch.ai/yolo) to hear when it opens.

## The guard for teams

Your team writes a rulebook of what its agents may read, run and call. [The guard](https://www.millenniumresearch.ai/enterprise) checks each action it is shown before the action runs. If the rulebook does not allow it, the guard blocks it and writes the decision to a chained record.

A simplified example:

```text
Rulebook
  read  repo/src
  run   npm test
  call  issues.api/read

What the agent asked to do
  run   npm test                  allowed
  read  vault/prod/api-keys       blocked
  run   git push --force          blocked
  post  unknown-host.io/upload    blocked
```

Company credentials are held by a gateway, not by the agent. Spending limits and approvals are enforced there too. In tests with simulated payment systems, the gateway held payments over a limit for approval by a named person using their own key. The [financial services](https://www.millenniumresearch.ai/financial-services) page covers this for banks, fintechs and lenders.

A kill switch stops a guarded agent on that machine at its next call.

Claude Code, OpenAI Codex CLI and OpenCode are tested and enabled. With the Grok Build (formerly Cursor) desktop app, the guard checks file reads. Gemini CLI and GitHub Copilot CLI run in our Linux sandbox on x86-64. You can use any model your company has approved, because the guard looks at what the agent does.

Setup is one install command, and you can start with a pilot on one team's machines.

## What we prove

[Lean](https://lean-lang.org) is a proof assistant. It accepts a theorem only when every step of the proof checks. We wrote the guard's decision logic in Lean and proved, for any rulebook:

- An action is allowed only if a rule allows it.
- If a deny rule matches, the action is denied, whatever the other rules say.
- Reordering or repeating rules does not change the decision.

The code that runs the decision logic is tested against that proof. This holds with the managed guard installed, a supported agent version, sandboxing switched on and credentials held by the gateway. Read more about [provable guardrails](https://www.millenniumresearch.ai/provable-guardrails).

## Research

To check a safety claim, we first write down the behavior we expect in precise mathematical terms. Then we ask whether the formal statement captures the original claim, and whether the proof establishes it. Our papers and audits work on the same two questions.

### Papers

Programs find the evidence in these papers and Lean checks it, so a reader does not have to trust the programs.

- [Erdős problem 364](https://arxiv.org/abs/2609.25011): there are no three consecutive powerful numbers below 10<sup>14</sup>.
- [Erdős problem 414](https://arxiv.org/abs/2609.22298): under n + τ(n), where τ counts divisors, the sequences from any two starting points below 100 million eventually meet.
- [Erdős problem 647](https://arxiv.org/abs/2608.17880): there is no solution with 24 < n ≤ 10<sup>9</sup>.
- [Gardam's Ã₂ lattice](https://arxiv.org/abs/2609.22380): a proof of Gardam's announcement that this group does not have unique products.
- [Kochen–Specker systems](https://arxiv.org/abs/2607.26413): certificates for all 180 graphs in the order-10 to order-13 blocking lists behind the 24-vector lower bound, replayed by a checker proved sound in Lean.
- [Odd covering problem](https://arxiv.org/abs/2607.25628): if a covering system uses distinct odd moduli greater than 1, their least common multiple is above 10,000.

### Benchmark audits

We check whether public benchmarks ask what they are meant to ask. A person confirmed each finding below.

| Benchmark | Finding |
| :--- | :--- |
| [miniF2F](https://huggingface.co/datasets/cat-searcher/minif2f-lean4/discussions/2) | 23 of 488 Lean statements do not say what their problem says |
| [miniF2F-v2](https://github.com/roozbeh-mohit/miniF2F_v2/issues/2) | 23 of 488 corrected statements still miss their problem, and in 8 the correction introduced the error |
| [ProofNet#](https://huggingface.co/datasets/PAug/ProofNetSharp/discussions/2) | 30 of 371 statements do not say what the textbook exercise asks |
| [ProofNetVerif](https://github.com/ibrahimmian36/proofnetverif-audit) | In the validation split, 10 reference formalizations are wrong and 33 predictions labeled correct are not |
| [PutnamBench](https://github.com/ibrahimmian36/putnambench-audit) | 15 mismatches in 672 problems, two of them since fixed upstream |
| [CLEVER](https://github.com/ibrahimmian36/clever-audit) | 7 specifications miss their docstrings, and a constant function satisfies 5 of them |
| [ARC-AGI-3](https://github.com/ibrahimmian36/arc-agi-3-audit) | The harness's own reset after a game over uses up the agent's action budget, though no outcome changed in 250 paired runs |

## Guides

Our [guides](https://www.millenniumresearch.ai/guides) cover permission modes, sandboxes, hooks, managed settings, MCP security and spending limits for Claude Code, Codex, Gemini CLI, Cursor, GitHub Copilot and OpenCode.

## Careers and fellowship

We are [hiring](https://www.millenniumresearch.ai/careers) a formalization engineer, an ML engineer and someone for go-to-market. All roles are full-time, in person in New York or remote from anywhere.

The [Millennium Research fellowship](https://www.millenniumresearch.ai/fellowship) gives up to $100,000 for research in any field. No title or degree is required.

## About

Ibrahim Mian and Shayaan Siddique co-founded [Millennium Research](https://www.millenniumresearch.ai/about). We are backed by Pareto Holdings, 3KVC, BoxGroup, Otherwise Fund, Valkyrie Fund and Refactor.

To see the guard block an action and the record it leaves, write to [ibby@millenniumresearch.ai](mailto:ibby@millenniumresearch.ai) or use the [contact page](https://www.millenniumresearch.ai/contact). We are also on [LinkedIn](https://www.linkedin.com/company/millennium-research-ai/).
