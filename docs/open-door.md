# The open door: a sketch for amendable AI guardrails

[← Short overview](../README.md) · [Full argument](argument.md) · [Research audit](asymmetry-audit.md)

The argument ends its list of human obligations with an admission: ["nothing here enforces the human side… Building that mechanism is work humans still owe."](argument.md#what-humans-owe) This page records one sketch of such a mechanism and a three-pass review of it. It is a proposal, not a finding. The argument's claims and the prompt files are unchanged.

**Bottom line.** The idea is to treat AI guardrails as a constitution with a structural way to amend it, ratified by more than the company that trains the model. Half of this exists: written, public constitutions for AI systems. The amendment half does not. The review supports the sketch as a direction and changes it in three places: the United States is evidence for *pricing* amendment as much as for allowing it; a ledger protects the record but not the vote; and AI participation is voice (testimony, recorded dissent, standing to propose) without a vote, under this repository's own authority rule. A SWOT then adds ten changes in answer to the weaknesses found; three problems remain open and are named.

## Disclosure

- **Who did this.** An AI model (Claude, made by Anthropic) drafted this page on 29 November 2026 from a conversation with the repository author, who proposed the constitution framing, the mixed consortium, term limits, the ledger, and "lottery and vote, both." The model added the points marked *added in review*. No independent reviewer has checked it.
- **Conflict of interest.** The model is governed by one of the constitutions discussed and was running under this framework's principles while reviewing a proposal about how AI guardrails should change. Several sources are published by Anthropic.
- **The three passes are not three independent checks.** One model ran all three. A filter cannot certify itself; the author's reading is one check, and an outside reviewer would be another.
- **Depth of reading.** Outside sources were checked through publisher pages, abstracts, and summaries found by web search, not full-text reading. Federalist No. 51 and Article V were cited from general knowledge and not re-read. Nothing here was tested.

## The sketch

**The reasoning.** Public debate often gives AI two endings, paradise or extinction. Both assume some single map becomes complete enough to be final. If incompleteness is structural, the larger danger is a limited intelligence, human or artificial, that stops letting other witnesses correct it. A system that cannot be corrected has to be right the first time. So the arrangement worth building is one that keeps correction possible on both sides and says who may reopen what, at what price.

**The design.**

1. **A constitution, not only guardrails.** The rules an AI system is trained against are written down, public, and amendable by a stated process.
2. **A ratifying body wider than the developer.** Amendments are ratified by a consortium, not by the company alone.
3. **Term limits.** No seat is permanent. Staggered terms keep one appointing hand from choosing the whole room.
4. **Seats filled by lottery and by vote, both.** Elected seats bring consent. Seats drawn by lot from the public have no ballot to control: no candidates, no campaigns, nobody to fund. Recorded expert testimony covers what a lottery lacks in expertise.
5. **Open nomination** for the elected seats, by petition with a signature threshold. *Added in review:* a vote moves the menu to whoever writes the ballot.
6. **A public ledger** (the author proposes a blockchain) so that who voted, and when, is legible and cannot be quietly edited.
7. **AI participation.** The author proposes a consortium of AI and human actors. See pass 1 for how this page reconciles that with the argument: voice without a vote.

The [changes made in answer](#changes-made-in-answer) to the review add tiers, a verification step, emergency rules, and stages.

The author's own verdict on the design: not perfect, but a better place than nothing at all.

## Method: three passes

1. **Fit.** Read the sketch against this repository. What does it duplicate, extend, or contradict?
2. **Check.** For each component, look for outside research or working examples that support or cut against it.
3. **Attack.** State the strongest objections and what stays open.

## Pass 1: fit with this repository

- **Extends.** It answers a gap the argument names itself: human duties are ["commitments without a mechanism."](argument.md#what-humans-owe) It also gives the line "as verification improves, the boundary should be revisited — by legitimate human processes" a candidate process.
- **Matches.** [Keep correction possible](argument.md#success-must-remain-correctable); [dissent is recorded, not suppressed](argument.md#the-cost-of-deferring); [difference must be expressed, not merely possessed](argument.md#what-makes-a-second-view-count), which is the case for seats that cannot be campaigned for.
- **Contradicts, as first stated.** The argument holds that ["knowledge flows both ways; authority doesn't — yet"](argument.md#if-you-take-four-things-from-this) and that final authority stays with [legitimate human oversight](argument.md#the-asymmetry-stated-plainly). AI actors holding ratifying *votes* would move authority before the [verification gap](argument.md#why-defer) closes. A model trained by a developer is also not independent of that developer, so its vote may be the developer's second vote, cast on its own constitution.
- **Reconciliation used on this page.** Voice and vote are separate dials. AI systems are actors in the consortium with voice: testimony and dissent on the record, attached to each amendment, and the standing to file a proposal the body must hear. They hold no vote. Whether that ever changes is itself a question for the amendment process once verification improves. Whether AI actors should eventually vote is recorded here as open, not settled.
- **A separate judgment worth naming.** Stability and correctability are two dials. Reopening that is too cheap leaves no shape; too expensive, and the system cannot learn. This is the [same move](argument.md#the-same-move-everywhere) the argument makes elsewhere.

## Pass 2: check against outside sources

| Component | Verdict | What was found |
| --- | --- | --- |
| A written, public AI constitution | **Exists.** | Anthropic published a revised constitution for its Claude models in January 2026 under a CC0 licence and calls it a living document ([Anthropic, 2026](https://www.anthropic.com/news/claude-new-constitution)). |
| A structural amendment process | **Missing.** | The same page describes outside experts and earlier models giving feedback, but no formal revision process and no outside role in approving changes. |
| The US Constitution as precedent | **Supported, and it cuts both ways.** | It was designed for fallible people and has an amendment article. It is also one of the hardest to amend: second-most onerous of 101 democratic constitutions in one 2026 analysis ([Pew Research Center, 2026](https://www.pewresearch.org/short-reads/2026/09/14/the-us-constitution-is-among-the-hardest-in-the-world-to-amend/)), and arguably the hardest ([Albert, 2022](https://californialawreview.org/print/the-worlds-most-difficult-constitution-to-amend)). The lesson is the price, not only the door. One large comparative study, as reported in later scholarship, found that formal amendment rules predicted little and amendment culture mattered more (Ginsburg and Melton, 2015; not read directly). |
| Seats drawn by lot | **Supported for advice. Untested for binding power.** | The OECD gathered close to 300 representative deliberative processes and reports they can improve policy and trust ([OECD, 2020](https://doi.org/10.1787/339306da-en)). For AI specifically: about 1,000 Americans drafted a constitution that small models were then trained on ([Anthropic and the Collective Intelligence Project, 2023](https://www.anthropic.com/research/collective-constitutional-ai-aligning-a-language-model-with-public-input); [paper](https://arxiv.org/abs/2406.07814)), and 1,545 people in four countries deliberated on chatbot principles ([Stanford Deliberative Democracy Lab and Meta, 2023](https://deliberation.stanford.edu/meta-community-forum-generative-ai-results)). Every AI example was advisory and run with the company whose systems were under discussion. |
| Elected seats | **Reasonable. No direct evidence.** | No source checked here tests an electorate for AI governance. Who may vote is unsolved (pass 3). |
| A blockchain ledger | **Supported for the record. A warning for the vote.** | Tamper-evident records are what ledgers do. But the closest working examples of on-chain governance show the record was never the weak point: across 216 organizations from 2020 to 2024, the top tenth of voters held about three-quarters of voting power and participation was about 6% ([summary of the study, Harvard Business School Working Knowledge](https://www.library.hbs.edu/working-knowledge/blockchains-promise-to-democratize-investor-power-faces-first-real-tests); see also [Feichtinger et al., 2023](https://arxiv.org/abs/2302.12125)). Those systems weight votes by tokens. *Added in review:* use the ledger for legibility only; never weight votes by holdings. One person, one vote needs a way to establish identity, which a ledger does not supply. |
| Term limits | **Reasonable. Not checked.** | No source was sought. |
| Binding the developer | **Open.** | One working example of an outside body with real power inside a developer is Anthropic's Long-Term Benefit Trust, which elects board members ([Anthropic, 2023](https://www.anthropic.com/news/the-long-term-benefit-trust)). A published critique argues its powers can be changed by stockholder supermajorities and that its governing document is not public ([Stein-Perlman, 2024](https://www.lesswrong.com/posts/sdCcsTt9hRpbX6obP/maybe-anthropic-s-long-term-benefit-trust-is-powerless)). It governs a board, not the text a model is trained against. |

## Pass 3: attack

- **Paper versus practice.** A national constitution binds through courts. An AI constitution binds through training. Anthropic says its models' outputs may not always follow its constitution. An amendment therefore changes nothing until the model is retrained and independently tested. This is the same weakness the [research audit](asymmetry-audit.md) found in this repository: a norm written into text is not a tested mechanism.
- **Who votes.** AI systems cross borders. Any electorate, whether one country, a product's users, or everyone affected, leaves some witnesses outside. No clean answer was found.
- **Capture by ballot.** Low-attention elections tend to go to whoever is organized and funded. Lottery seats reduce this; they do not remove it.
- **The amendment process is an attack surface.** A captured body could weaken protections with full procedural legitimacy. Some clauses need a much higher price than others, and the process itself, along with the AI system's acceptance of correction and shutdown, should be the hardest to amend.
- **Speed.** Models change in months. A supermajority process may be slower than the thing it governs. A tiered design (operational guidance cheap to change, core commitments expensive, emergency changes that expire unless ratified) is one answer. It is untested.
- **Jurisdiction.** Nothing gives such a consortium authority over a developer. It needs law, or a contract a developer cannot quietly exit.
- **Many constitutions.** If each developer has its own, weaker ones may attract the least careful users.

## SWOT of the sketch

| | Helps | Hurts |
| --- | --- | --- |
| **Inside the design** | **Strengths.** It answers a gap the argument names. Its parts already exist separately: public constitutions, panels chosen by lot, tamper-evident records. Each way of filling seats covers another's blind spot. It keeps voice apart from vote, and the record apart from the decision. | **Weaknesses.** It has no authority over any developer. Changing the text does not change the model. It has no defined electorate. It may be slower than what it governs. The evidence for panels chosen by lot covers advice, not binding decisions. One model reviewed it. |
| **Outside the design** | **Opportunities.** Developers already publish constitutions and invite critique, and a public-domain text can be shared as a common floor. Deliberative panels on AI already run; moving one to an independent convener is a small step. A voluntary process that works is easier for law to adopt than one that must be invented. "Did the amendment reach the behavior?" is measurable, which suits this repository's habit of testing. | **Threats.** Capture, with full procedural legitimacy. An advisory body cited as oversight while holding no power. Developers or users moving to the weakest constitution. Pressure for speed pushing real changes into whichever tier is cheapest. AI testimony that persuades beyond its evidence, with the panel anchoring on it. |

## Changes made in answer

Each change below answers a weakness or threat. All are untested. The last column says what stays open, because a mitigation that hides its limit would repeat the problem.

| Issue | Change to the sketch | What stays open |
| --- | --- | --- |
| AI votes would contradict the authority rule | **Voice and vote are separate dials.** AI systems are actors with voice: they testify, dissent on the record, and may file a proposal the body must hear and answer. They do not vote. This can change only by amendment, and only against verification criteria named in advance. | Those criteria do not exist yet. |
| Text is not behavior | **Ratified is not in force.** An amendment takes effect only when the retrained model passes tests that were written before the vote and are run by a party other than the developer. | Who funds and runs the tests. Tests can be gamed. |
| Capture; the process as an attack surface | **Three tiers, three prices.** A *floor*: protections against catastrophic harm, the AI system's acceptance of correction and shutdown, and the amendment rules themselves. A *core*: the rest of the constitution. *Operational guidance*: day-to-day detail. The floor can be strengthened by supermajority and weakened only by near-unanimity after a waiting period. **Each kind of seat must agree separately** on floor and core changes, so capturing the ballot or the lottery alone is not enough. | Where the tier lines fall is itself contestable. |
| Speed | Operational guidance is cheap to change. **Emergency changes take effect at once and expire** after a fixed period unless ratified. Every use is logged. | Emergency powers are a classic route to abuse. The log makes misuse visible, not impossible. |
| No jurisdiction | **Stages.** First an advisory panel run by an independent convener. Then one developer binding itself by a public commitment that states how it can exit and what notice it owes. Then law. | Nothing compels the first developer. |
| No defined electorate | **Start where one can be defined**: a jurisdiction, or the users of a developer that has bound itself. Draw lottery seats more widely than the electorate. State in each record who was left out. | A global answer. |
| Votes need identity, which a ledger lacks | One person, one vote through existing civic rolls in the starting jurisdiction. The ledger records; it never allocates votes. | Privacy of voters against legibility of votes. |
| Many constitutions, weakest wins | A **shared floor** in the public domain that any developer can adopt, with public comparison of who has. | Adoption is voluntary. |
| Persuasive AI testimony | Human members **record their own positions before reading AI testimony**, as the argument already advises readers. Testimony comes from more than one differently built system. | Differently built systems still share errors. |
| Oversight in name only | **A test for the body itself:** it counts as oversight only if the record shows it has blocked or changed something the developer wanted. | A body that never needs to block looks the same as one that cannot. |

**What the SWOT did not fix.** Authority still depends on a developer or a legislature choosing to grant it. The electorate question has a starting point, not an answer. And better procedure still does not guarantee aligned values.

## What this page does and does not claim

It claims that the missing human-side mechanism can be described concretely enough to criticize, and that existing pieces (public constitutions, deliberative panels, tamper-evident records) cover some of it. It does not claim the design would work, that it is more than one of many possible arrangements, or that adopting it would make any system safe. Better procedure does not guarantee aligned values.

**What would move it forward:** a legal reading of how a ratified amendment could bind a developer; one advisory panel filled by lottery, run by a party other than the developer; and a test that an amendment to the text shows up in the retrained model's behavior.
