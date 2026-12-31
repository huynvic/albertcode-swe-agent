# FAQ

## Is AlbertCode open source?

No. AlbertCode SWE Agent is proprietary software. This repository is its public home, and these
parts of it are open to contributions:

| In this repository | Not in this repository |
|---|---|
| Documentation and tutorials | The AlbertCode engine: planning, verification, review |
| The bootstrap installer | Model prompts and orchestration |
| Example custom commands and agents | Internal services and APIs |
| Benchmark methodology and published results | Unpublished evaluations |
| Issues, discussions, roadmap, changelog | |

## Does it send my code anywhere?

To the model provider you choose, because the model needs to read the code to work on it. A task
can also search the web, read documentation pages, and use MCP servers you added, each with only
what that step needs; AlbertCode asks before reading a site you did not link to. AlbertCode has no
account to sign in to, and never sends your code to us. With a local model, and no
MCP servers that run elsewhere, your code stays on your machine. See [PRIVACY.md](../PRIVACY.md).

## Does AlbertCode collect usage data?

From version 1.56.0, it sends an anonymous usage count: once when you first run a new version, and
at most once a day when you use it. A count holds only the version, your system, your computer's
chip and the interface you used, with no ID, and nothing about you or your code. From 1.57.0, a
count for a day you use it also says roughly how many of the last 30 days you used it (`1`, `2-5`,
`6-15` or `16+`). The counts are kept
private and never published, shared or sold. To turn counting off, run `albertcode telemetry off`,
or set `ALBERTCODE_TELEMETRY=off` or `DO_NOT_TRACK=1`. See
[Anonymous usage counts](../PRIVACY.md#anonymous-usage-counts).

## Which models can I use?

Major hosted model providers, Kimi, Hugging Face, OpenRouter, any compatible API service, or a local model
through Ollama, LM Studio or vLLM. The model must support tool calling. See [Models](models.md).

## Can it change my files without asking?

Not in the default governed mode: you approve the plan, then the result. Direct mode asks before
each write, unless you set it to *auto*. You choose that explicitly.

## What happens if I edit a file while it's working?

In governed mode it works in an isolated copy, so your edits are safe. If you edit a file the change
also touches, acceptance is refused rather than overwriting your edit.

## Does it work offline?

With a local model, yes, once installed. Installing needs the network, and so do hosted models.

## What does it cost?

AlbertCode SWE is currently available without a platform access fee. Users independently configure
their preferred AI model providers through the Bring Your Own Key (BYOK) approach. Third-party
provider charges may apply.

You can also use a local model. The
[End User Licence Agreement](https://github.com/huynvic/albertcode-swe-agent/blob/main/EULA.md) covers use at work.

## Who makes it?

AlbertCode SWE is an independent personal AI research and software engineering project created by
Huy Nguyen in Australia, exploring autonomous coding agents, governed autonomy, software
verification and human-in-the-loop artificial intelligence. See
[Project Independence](https://github.com/huynvic/albertcode-swe-agent#project-independence).

## Who is responsible for the code it writes?

You are. AI output can be wrong, incomplete or insecure. AlbertCode's plan, isolated copy, checks
and reviews reduce that risk, but they don't remove it, so review and test every change before you
accept it, and before you deploy it. The code AlbertCode writes for you is yours. See the
[End User Licence Agreement](https://github.com/huynvic/albertcode-swe-agent/blob/main/EULA.md), sections 3 and 4.

## Where are the benchmark results?

One self-reported result is published: 39 of the 51 hardest SWE-bench Pro tasks. The
[benchmarks](../benchmarks/README.md) page has it, how results are reported, and why self-reported and
independently verified results are kept apart.

## How do I report a security problem?

Privately, as described in [SECURITY.md](../SECURITY.md). Please don't open a public issue.

## Can I contribute?

Yes, to documentation, examples, the installer, integrations and benchmark reproduction. See
[CONTRIBUTING.md](../CONTRIBUTING.md).
