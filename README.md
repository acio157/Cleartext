# CLEARTEXT

A privacy training game for people who already know the material.

One self-contained HTML file. No build step to play it, no network calls at runtime, no storage APIs required. Open it and it runs.

## The premise

Privacy is adversary-relative. A control that defeats an ad network does nothing against someone who knows your passcode. A control that defeats a former partner does nothing against collection at the infrastructure layer. Any tool that scores your posture on a single axis is telling you something false.

So the game asks three questions. Who is coming. What can they reach. What did your kit actually take away from them.

## How it plays

**A situation.** You are handed a hypothetical as the target: a stealer log with your name on it, an arrest at a protest, an ex-partner who still knows things they should not. Picking it sets the threat model.

**Build.** All 52 controls are shown with no relevance hints and no markings. You spend against a capital budget and you are allowed to be wrong. Greying out the wrong answers means you never get to be wrong, and being wrong is where the lesson is.

**Commit.** The kit scores against the adversaries in your situation, then against all thirteen. The result names each control that closed a route, each one that reached the adversary and changed nothing, and each one that was never in this fight. Each is shown with its description and its sources.

**Route by route.** Every data type, every path to it, what closed and what is still standing. A route that survives says which of four things happened. A control you hold reduces the method, and this data survives the reduction. Or a control exists that closes it and you did not take it. Or controls reach the method and none of them removes this data type. Or nothing is written against the method at all.

**The full suite.** A button showing every control that covers a route in this situation, with the depth of cover on each. Overlapping controls stay in. Overlap is the defence: broker deletion is per-broker and records reappear on a cycle, address confidentiality propagates forward only, a credit freeze does not reach header sale. Four controls on one route are four partial, decaying coverages of something that regenerates.

**Play the collector.** Pick any of the thirteen and run them against the kit you built.

## The model

**Thirteen adversary classes:** commercial ad-tech, organised cybercrime, a lone actor, someone close to you, a stalker, a former intimate partner, an employer or corporate insider, advocacy and campaign research, a civil litigant, private capital, local law enforcement, federal law enforcement, and a SIGINT service.

**Three gates decide whether an adversary can run a method.**

*Legal authority.* None, purchase, civil subpoena, grand jury subpoena, 2703(d), pen/trap, warrant, Title III, FISA, extra-judicial reach.

*Access.* Physical proximity, a place in the social graph, the shared network, an institutional relationship, prior intimate trust, legal or physical custody. Access cannot be compelled or purchased, and authority buys none of it. That separation is why a former partner and a SIGINT service are both hard to defend against, for opposite reasons.

*Attribution.* Whether the corpus shows this class doing this thing. Authority and access answer whether they could. They say nothing about whether they do. For a long time this tool rendered the first as if it were the second, so a housemate could buy a commercial implant. Every adversary-method pair is now graded. **DOCUMENTED** means an entry shows that class doing it. **POSSIBLE** means an entry documents a route by which they get it: a supply channel, a purchase, a retained firm, a recruited insider, a funder. Everything else is dropped. 179 documented, 104 possible. 145 pairs clear the first two gates with the corpus supporting neither grade, and those are listed in the Gaps tab.

**Supply channels** model what one adversary hands to another, and which constraint is lost in the transfer. Criminal to broker, commercial to government, SIGINT to federal, federal to local, capital to intermediary, insider to buyer.

**Exposure is counted in routes.** A route is one method reaching one data type. Counting methods gives 79 to 92 percent for every kit. Counting data types gives 94 to 100 percent. Neither has any gradient. Counting distinct routes to each type does, and it matches how the work is actually reasoned about.

**No path reaches zero.** The residual floor is computed at build time. Every control is applied with budgets ignored, and whatever objective types still land are by construction unreachable.

## Sourcing

Every string a player reads carries its source, expandable in place to the full claim, its class, its as-of date and its URLs.

672 codex entries: 346 primary, 165 secondary, 88 vendor claims, 73 unverified. A vendor's claim about its own product is labelled as one.

Three gates run at build time. A **citation gate** fails the build if any authored string lacks a source. A **prose check** blocks banned constructions, appeals to authority, superlatives, sentences over 28 words, and text clobbered by a bad patch. A **drift check** measures how much of each sentence actually appears in the sources it cites.

Two axes are deliberately absent. **Friction** scored the daily cost of running a control. **Reach** scored the social and professional surface it cost you. Both sets of numbers were the author's judgement, rendered in the same typeface as sourced figures, which makes an opinion look like a finding. Both were removed. The mechanics stay in the code, dormant, and come back per control once each score has a basis that can be cited. Capital is the only cost the model prices, because it is the only one traceable to a real number: a subscription price, a filing fee, a device.

## What is incomplete

The Gaps tab carries 514 sources that could not be reached and 257 items the verifiers named as still missing. It also carries the 145 unattributed adversary-method pairs, four methods with no documented user in any class, and seven methods that have a documented user and no control written against them. A tool that hides its holes reads as more complete than it is.

Three of those seven are containers holding several distinct tactics: retaining a private intelligence firm, using litigation to get discovery, and two minutes with an unlocked phone. That is why no control attaches to them.

## Research provenance

Two multi-agent research passes, thirty agents. Six domains researched in parallel, each adversarially verified by an independent agent prompted to refute rather than confirm, plus a currency sweep and a completeness critic. The critic found blocking integrity failures. One domain's verification was void, the FISA 702 chronology did not close, and several claims were stated with more confidence than their sourcing supported. A second pass remediated those.

A later pass graded all 884 adversary-method pairs against the corpus. A third researched controls for the routes the suite left bare. It declined to propose two of them, DNS filtering and browser-profile separation, because the evidence did not support the claim.

A weekly scheduled sweep re-checks these domains and produces a delta report.

## Save format

Progress exports as `cleartext-progress.json`: level results, codex unlocks, disputed entries with notes, posture configuration, and the opt-out request queue with submission dates and computed deadlines. Identity fields are optional and blank by default.

Every codex entry carries a dispute flag that writes into the save file. The loop is: play, dispute what is wrong, hand the JSON back, reconcile against sources, reissue.

## Build

```
python3 gen_content.py     # authors content against corpus.json, emits content.js
python3 build.py           # runs the prose gate, inlines everything into cleartext.html
node smoke.js              # boots the build, walks a level, screenshots
node balance.js            # solver: confirms every scripted run is clearable
node verify.js             # orphan claim references
```

| file | what it holds |
|---|---|
| `corpus.json` | the verified research corpus |
| `proximate.py` | adversaries, access codes, methods, controls, channels, scenarios |
| `attribution.json` | the adversary-method grading |
| `gen_content.py` | authors game content, computes residual floors, enforces the citation gate |
| `engine.js` | resolution and scoring, holding no facts |
| `ui.js` | screens |
| `prose_check.py` | the build gate on writing |
| `drift_check.py` | how much of each sentence appears in its sources |
