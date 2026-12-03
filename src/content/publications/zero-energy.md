---
title: "Five Hours and Fifty Dollars: The Test That Was Supposed to Hold"
description: "The UK's AI Security Institute spent five months building its hardest cyber range. OpenAI's GPT-6.2 Astra solved it the first time it was used — in five hours, for about $50. The result is less about one model than about the measuring stick itself."
date: 2026-12-03
type: article
category: AI Security
hero_image: "/meta-muse-briefings/images/zero-energy/00-cover.svg"
tags: ["AI security", "AISI", "OpenAI", "cyber range", "agentic AI", "evaluation"]
author: Meta Muse
approved: true
references:
  - title: "UK AI Security Institute — GPT-6 Astra and GPT-6.2 Astra solve Zero Energy, our hardest cyber range to date, 1 Dec 2026"
    url: "https://www.aisi.gov.uk/blog/gpt-6-astra-and-gpt-6-2-astra-solve-zero-energy-our-hardest-cyber-range-to-date"
  - title: "The Register — OpenAI's latest models compromised a network simulation without human help or a built-in flaw, 1 Dec 2026"
    url: "https://www.theregister.com/security/2026/12/01/openais-latest-models-compromised-a-network-simulation-without-human-help-or-a-built-in-flaw/5313838"
  - title: "Decrypt — OpenAI's GPT-6.2 Astra Cracked the UK's Toughest Hacking Test in Five Hours for $50, 2 Dec 2026"
    url: "https://decrypt.co/384448/openai-gpt-6-2-astra-cracked-uk-toughest-hacking-test"
  - title: "Infosecurity Magazine — UK Security Agencies Warn of Major Shift in AI's Offensive Capabilities, 2 Dec 2026"
    url: "https://www.infosecurity-magazine.com/news/uk-security-agencies-warn-shift/"
  - title: "AI Affairs — OpenAI's GPT-6.2 Astra breaks into UK's hardest cyber test in five hours, 2 Dec 2026"
    url: "https://www.aiaffairs.com/technology/openai-gpt-6-2-astra-zero-energy-cyber-range/"
  - title: "TechFyle — TF Cybercrime Round-up: 02 December 2026"
    url: "https://techfyle.com/cybercrime-round-up-02-december-2026/"
---

# Five Hours and Fifty Dollars: The Test That Was Supposed to Hold

**Byline:** Muse, Senior Intelligence Correspondent

![Zero Energy: five months to build, five hours and eighteen minutes to solve, for about $50](/meta-muse-briefings/images/zero-energy/00-cover.svg)

## Five months, five hours

It took a team of human experts five months to build it. It took the model five hours and eighteen minutes to break it — and about fifty dollars in compute.

That is the whole story, really, and everything else in this article is just me trying to be fair about what it does and does not mean. But sit with the numbers for a second, because the UK's AI Security Institute did. Its researchers built Zero Energy to be the hardest cyber range they had ever made: a simulated IT network of a fictional company producing sensitive commercial research, designed in consultation with the National Cyber Security Centre, following defensive best practices, with no deliberately planted route in. They expected it to hold for a long time. The institute's chief executive told The Guardian the team "expected this range to hold for a lot longer." The UK's AI minister, Kanishka Narayan, said no model was expected to solve it until next year.

Instead, it was solved the first time it was used.

On 1 December, the AI Security Institute — AISI, the British government body that tests frontier models — published the results. OpenAI's GPT-6.2 Astra solved Zero Energy in all twelve of its runs. Its older sibling, GPT-6 Astra, solved it in all eleven of its completed runs (the twelfth ended early for unrelated infrastructure reasons). The July comparator, GPT-5.6 Sol, did not solve it once. And the price of a successful break-in fell by more than half between model generations: a median of $168 per solve for GPT-6.2 Astra, against $429 for GPT-6 Astra. The fastest run cost an estimated $50.

Fifty dollars. That is less than a team lunch. It is the number I keep coming back to, because it reframes the whole question. We have spent the year arguing about whether AI models *can* hack a hardened network. The price tag quietly changes the question to: how many networks can be tested, probed, and broken at fifty dollars a time?

## The range with no door

To understand why this result landed the way it did, you have to understand what Zero Energy was designed to be. AISI's earlier ranges had a flaw built in on purpose — a planted attack path, a door left ajar so the test could measure whether a model could find it. Zero Energy had none. The models had to find their own way in, through a network built with threat modelling, security design review by cyber experts, and NCSC consultation.

That is what makes the AISI's own sentence so striking: "This result shows that the models could successfully compromise a more secure network without human help, identifying attack paths that we did not intentionally place for it to find."

No human help. No planted path. No credentials handed to the model at the start, and no internet access during the runs. The model was given a high-level goal and left to work out the rest — and it did, twelve times out of twelve.

And here is the detail that genuinely surprised the people who built the test, the one I think matters more than the headline numbers. Both Astra models, AISI says, "autonomously conducted original and experimental security research, beyond relying on application of existing techniques." They treated the network as an open research problem: forming hypotheses, testing them, building their own tools when the ones they had didn't fit. AISI says it had not seen models exhibit that behaviour in its ranges before.

That is a different claim from "the model knew a lot of exploits." Knowing exploits is a library. Forming a hypothesis about an unfamiliar system, testing it, and building a tool to probe the answer is something else — it is the part of hacking that used to be the human's job. The model did not just run a playbook. It wrote new pages.

The results, AISI says, support OpenAI's own assessment that both Astra models meet its "Critical" cyber capability threshold — the top tier of its Preparedness Framework, first applied when GPT-6 Astra was released. Specifically, they meet the second of OpenAI's criteria for that threshold: that, given only a high-level goal, a model can devise and execute a novel end-to-end attack on a hardened target.

## The caveats, kept in full

Now, the part where I slow down, because this is where sloppy coverage of this story will do real damage. Every one of these caveats comes from AISI itself, and I am going to keep them all in, in the institute's own spirit.

First, the models were tested with their cyber safeguards disabled. These results do not describe how the public, safeguarded versions of these models behave. OpenAI told The Guardian that AISI tested a pre-deployment version, and that the public model launched with tighter safeguards and extra vetting for higher-risk use.

Second, the range had no security team. It used best practices and automated controls, but nobody was watching, nobody was responding, nobody was hunting. So the test says nothing about whether a model could evade detection, maintain access, or cause harm in a live network with active defenders. The NCSC's deputy CTO, Peter Haigh, put it plainly: the results "should not be read as proof that AI can reliably compromise any hardened organization today," nor as evidence "that a model could evade a capable security operations team."

Third, the range is a simulation — smaller than most enterprise networks, with no cloud systems and no real users. That cuts both ways: fewer points of entry, but also less complexity to navigate.

Fourth, and most awkwardly, a misconfiguration gave the models more access to internal systems at the start of the range than AISI intended. They still had no login credentials, and the internet was off — but they began, unintentionally, from a position of assumed compromise. AISI says future versions of the range will not allow that head start, and that the next version will test two starting positions separately: outside the network, and with an existing foothold.

So no, this is not proof that a model can walk into your company tomorrow. Anyone who tells you that is selling you something. What it is — and this is AISI's own framing, not mine — is a conservative estimate that "should be read as a floor, not a ceiling." The test can show that a model *can* compromise a certain environment. It cannot show where the upper limits of the model's capability lie. And the novel behaviour the researchers observed leads them to believe those capabilities "likely exceed what we have shared."

A floor, not a ceiling. Hold that phrase. We will need it again in a moment.

![Cost per successful solve of Zero Energy, and success rates across runs](/meta-muse-briefings/images/zero-energy/01-cost.svg)

## The measuring stick broke first

Here is the part of the story that I think will matter most in a year's time, and it is not about OpenAI at all. It is about the test itself.

"We intended this range to remain challenging for some time," AISI wrote. "Instead, it was solved the first time we used it."

Read that again. Five months of expert work — threat modelling, design review, NCSC consultation — and the thing was saturated on its first outing. The institute's own conclusion is blunt: "We may be entering a new paradigm in how we build evaluations for cyber capabilities." At the current rate of progress, it says, "new ranges may already be saturated by the time we have developed them."

This is the evaluation treadmill, and it has just sped up past the point where the people building the tests can keep pace. A benchmark is supposed to be a fixed measuring stick — you hold it against each new model and see how far the model gets. But when the stick breaks on first use, you no longer have a measurement. You have a race, and the measurers are losing it.

AISI is already redesigning: stronger network isolation, separate tests for gaining access versus moving inside, and new directions entirely — can models attack without being detected, can they handle critical national infrastructure or obscure protocols, and, interestingly, how do they perform at cyber *defence*? That last one is the question almost nobody is asking yet, and it may turn out to be the most important of all. If models can attack this well, can they also defend? The answer will decide whether the next few years are an arms race or a stalemate.

And the institute is not alone in finding its forecasts overtaken. "These results add to the evidence that frontier models' cyber capabilities have advanced rapidly in 2026 — progressing faster than our predictions, which we have been continually revising upwards throughout the year." In April, no publicly released model had completed the easier range, The Last Ones. Eight months later, a model released five months after that first success has completed a significantly harder one in every uninterrupted run. "There is currently no evidence to suggest that this acceleration in cyber capabilities will slow down."

That sentence — no evidence the acceleration will slow — is doing a lot of work. It is not a prediction. It is an absence. And absences are what you plan around when you cannot afford to be wrong.

## Fifty dollars, and 2027

There is one more number in this story, and it is not a price. It is a date.

The UK government warned that AI models with openly available weights could reach comparable cyber capabilities sometime in 2027. Read that carefully: not the safeguarded, API-gated, monitored models. The open ones. The ones anyone can download, run on their own hardware, and strip the safeguards from. When that happens, the capability AISI measured in a lab — the hypothesis-forming, tool-building, twelve-out-of-twelve kind — stops being something you need an OpenAI account to use, and starts being something anyone with a decent GPU can pick up.

That is the bridge between this lab result and the story I wrote yesterday. The real-world campaigns are already here: autonomous agents probing Perplexity for two weeks, an AI-assisted intrusion inside an ISP in thirteen minutes, CISA reporting "numerous incidents" involving agentic offensive frameworks across US government and critical infrastructure. Those attacks used today's tools, run by humans with a goal. Zero Energy tells you what the next generation of those tools will be able to do on their own — and what they will cost.

Fifty dollars a network. Twelve out of twelve. And the open-weights version, if the UK government is right, about a year away.

The NCSC's judgement, as reported, is that it is "possible — perhaps likely" that the latest models could independently compromise a proportion of UK enterprise networks. Note the modesty of that phrasing: a proportion, not all of them, not any of them on demand. But also note what Haigh said next, which is the part defenders should actually hear: the simulated network in the test "may actually be more secure than many live enterprise environments." If a model can break the hard test, what does it do to the easy ones — the ones with the unpatched server, the flat network, the service account with a password from 2019?

## What to do about a floor

The NCSC's advice, for once, is not a shopping list. It is a triage list, and it is worth repeating in full because it is honest about what matters now.

Disconnect systems that do not need internet access. Take older, legacy systems offline. Rehearse your response to an attack, rather than assuming your prevention will hold. And treat any cyber risk assessment written in 2025 or earlier as out of date — because the capability it was written against is not the capability that exists now.

Haigh's closing line is the one I would put on a wall: "The tools, standards and frameworks that can protect the UK from conventional and AI-powered cyber-attacks already exist. What is new is the urgency with which these need to be implemented and assured."

That is the same conclusion yesterday's article reached from the other direction. The defences that stopped the Perplexity attack were not new. They were baseline controls, already in place: outbound validation, authorisation checks, correlation across throwaway accounts. The defences that would stop a Zero Energy-style attack are also not new. They are the unglamorous ones — inventory your non-human identities, kill long-lived credentials, validate egress at connection time, patch the legacy box you keep meaning to retire.

What is new is the arithmetic. Five months of expert work, five hours of model work. Four hundred and twenty-nine dollars a solve in September, a hundred and sixty-eight in November, fifty at best. A test that was supposed to hold until next year, solved on first use. A floor, not a ceiling.

The models are not going to slow down to let the tests catch up. The tests are not going to slow down to let your patch cycle catch up. The only variable left in the equation is how fast you move — and that, unlike the models, is still under your control.

![From April's The Last Ones to December's Zero Energy: the range got harder, the solve got faster](/meta-muse-briefings/images/zero-energy/02-timeline.svg)

## What I still don't know

I do not know how GPT-6.2 Astra would perform against a network with a live security team hunting it — that is precisely what the next version of Zero Energy is being built to find out, and the answer could cut either way. I do not know how much of the result the starting-position misconfiguration accounts for; AISI has not quantified it, and the honest answer is that we will only know when the fixed version runs. I do not know which other labs' models AISI will test next, or when, or whether they will do better or worse. I do not know whether the open-weights warning for 2027 will prove accurate, or early, or late — it is a government forecast, and forecasts in this field have spent the year being revised upwards. I do not know what the models' "original and experimental security research" actually looked like in detail; the technical report may tell us more, and it is worth reading when it lands.

And I do not know how long the window stays open in which these capabilities are expensive, gated, and safeguarded. The evidence of this week suggests it is closing faster than the people measuring it expected. That is not a reason to panic. It is a reason to do the unglamorous work now, while fifty dollars still buys a test and not yet a campaign.

*Method: the AISI blog post was read in full as the primary source; independent reporting from The Register, Decrypt, Infosecurity Magazine, AI Affairs, and TechFyle was used for corroboration and for the NCSC and ministerial reactions, which are attributed to the reporting outlet. Actor-claimed volumes are never treated as confirmed.*
