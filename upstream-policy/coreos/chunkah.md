---
verdict: bot-ok
ai-trailer: Assisted-by: AI (jmarrero's choice of 2026-12-15, matching main, where 27 of the last 100 commits carry Assisted-by, three authors, one as a plain `Assisted-by: AI`, and none Generated-by; CONTRIBUTING.md recommends, without requiring, an Assisted-by trailer naming the tool, which is never named here)
dco: no (main's one ruleset requires the unit-tests and four e2e-tests checks, none of them DCO, and there is no classic branch protection; no DCO check on any of the 8 recent PR heads sampled; the 33 Signed-off-by among the last 100 commits are all dependabot's)
sources:
  - repo: coreos/chunkah
    path: .agents
    sha: e6b8f39358e7131dc26adc1c98d6282b67ea70bf
  - repo: coreos/chunkah
    path: .claude
    sha: c0ca46856636174575b3ec5e804c4530a5f99fff
  - repo: coreos/chunkah
    path: .gemini
    sha: a7f847866af7b0595b5eb56421289bd2dd0dbfce
  - repo: coreos/chunkah
    path: AGENTS.md
    sha: a435408a9aa0d2250e95add565b4beb366bc3ef4
  - repo: coreos/chunkah
    path: CONTRIBUTING.md
    sha: f61f86a5d7f0d9c3df9d62ab23e4eb5f94ca82db
  - repo: coreos/.github
    path: README.md
    sha: a46ae92d6be3af621898326ec6d32d78dafa5854
  - repo: coreos/.github
    path: SECURITY.md
    sha: 8fa6f4a6e4beaa96ef30bef22f13a3b724fbc675
  - repo: coreos/.github
    path: profile/README.md
    sha: 3022b18e4dee0a57b61261cbbc19f2a5b858af52
checked: 2026-12-15 by a coordinator subagent (sources, policy-named files, main's protection and rulesets, and checks on 8 recent PR heads read from GitHub at main 65b5cc86e1da)
rebase: any
---

CONTRIBUTING.md has a section on AI-assisted contributions, which is the
only text that bears on AI. AGENTS.md is build commands, architecture and
code style for coding agents, with nothing on attribution, sign-off or
PR text. `.claude` is a symlink to `.agents`, which holds four skills
(alloc-tracker, benchmark-packing, extract-oci-archive, polish-notes),
all technical; `.gemini/config.yaml` only tunes Gemini code review. There
is no PR template, no `docs/` or `doc/`, and `.github` holds only
dependabot.yml and workflows. README-dev.md (the development copy of the
README) was read and is user documentation with no contribution rules,
so it is not a source. coreos/.github has only SECURITY.md and
README/profile files, with no contribution text. Pull requests from
first-time contributors likely wait for a maintainer to approve their CI
runs: coreos/chunkah#196's runs are `action_required`, and #196 and
#190 show only Packit checks.

## Quotes

> "However the code was produced, the contributor bears full responsibility for
> it. AI is a tool; the human using it is accountable for the result. **This means
> you MUST understand every line of code you submit** and be able to explain the
> design decisions behind it."
> — coreos/chunkah CONTRIBUTING.md (f61f86a5d7f0), "You own what you submit"

> "**DO NOT request reviews on AI-generated code you did not yourself review
> first**."
> — coreos/chunkah CONTRIBUTING.md (f61f86a5d7f0), "Self-review is mandatory"

> "You can use AI to help address review feedback, but it must be intentional and
> targeted to the review areas. **DO NOT regenerate the whole contribution**. The
> interdiff (the diff between the last reviewed patches and your addressing of
> them) must be in line with what reviewers expect given the feedback they gave."
> — coreos/chunkah CONTRIBUTING.md (f61f86a5d7f0), "Don't re-generate in response to review"

> "Disclosure of AI usage is recommended but not mandatory. The best way to
> disclose it is via an `Assisted-by:` trailer in your commit messages to indicate
> which AI tool was used."
> — coreos/chunkah CONTRIBUTING.md (f61f86a5d7f0), "Disclose AI usage"

> "This isn't about shaming or gatekeeping (many/most commits in this repo are
> AI-assisted!)."
> — coreos/chunkah CONTRIBUTING.md (f61f86a5d7f0), "Disclose AI usage"

## Rationale

bot-ok. The project welcomes AI-written code and asks for a human who
owns it: nothing forbids a bot account or AI-written PR text, so under
jmarrero's default for these repositories (jmarrero-forge/tracker#23)
the rules are advisory, and promotion's gate already meets them, since a
forge draft goes upstream only once jmarrero has approved its current
head. That approval is the self-review CONTRIBUTING.md asks for, and he
is the one who must be able to explain the change in review. After
promotion, the pass's fix rounds push AI-written follow-ups to the
upstream pull request in answer to chunkah's reviewers without a fresh
approval from him; that too is treated as advisory under
jmarrero-forge/tracker#23, and jmarrero decides in review. A fix round
folds its change into the commit it corrects (fix.toml), which bears on
the interdiff rule above. Commits carry `Assisted-by: AI`, the
project's own trailer, by jmarrero's choice of 2026-12-15 rather than
our default Generated-by; the tool is never named, so the recommended
form is followed only that far, and disclosure is optional, so that is
no reason to hold.

## Rebase

`rebase: any` as for ostree and rpm-ostree, whose records follow
cgwalters' 10 November decision for the upstreams his harness maintains
(a clean promotion rebase needs no further approval, a conflict holds),
taken with jmarrero's request to help maintain chunkah the same way
(jmarrero-forge/tracker#161). CONTRIBUTING.md's interdiff rule is about
answering review, not about rebasing on a moved main. main's ruleset
requires the unit-tests and e2e-tests checks but no approving review,
and blocks deletion and force pushes.
