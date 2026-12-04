---
layout: page
title: Description
permalink: /description/
feature-img: "assets/img/header/hanoi.jpg"
tags: [aim, scope, motivation, impact]
---

Welcome to the
**2nd International Workshop on "Causal Learning and Reasoning in Agents and Multiagent Systems" (CLaRAMAS)**,
hosted by the [26th International Conference on Agents and Multiagent Systems (AAMAS)](https://warwick.ac.uk/fac/sci/dcs/aamas2027/) ☺️

#### Aim

This workshop aims to foster cross-disciplinary exchange 
and synergistic collaboration between two complementary communities: 
the AAMAS community 🤖, 
    focused on advancing the **engineering of autonomous agents and MAS**, 
and the Causal Learning and Reasoning (CLR) community 🔎, 
    dedicated to developing models and methods for **causal discovery and inference**. 

The overarching goal is to **bridge these communities** by exploring the following open questions: 

  * 🤔 *How CLR techniques can enhance agent-based decision-making?* ❓
  * ❓ *How agent-oriented perspectives can inform the operational deployment of causal models in real-world applications?* 🤔

To this end, the workshop also seeks to engage practitioners from industry, robotics, and in general applied AI, 
where the deployment of **physically or digitally embodied agents** demands the strict guarantees of 
safety, accountability, and causal understanding that purely correlational systems currently lack. 

#### Scope

The concept of an "agent" represents a foundational abstraction in software engineering,
encapsulating the notion of agency---namely,
the capacity of a software entity to bring about effects
in pursuit of specific goals
within its operating environment.
Exercising agency requires the ability to interpret the structure and dynamics of that environment
and to anticipate its responses to the agent's actions.
In essence,

> **agency hinges on understanding and leveraging the causal relationships
> among observable and controllable variables** (e.g., through sensors and actuators).

Such causal reasoning is indispensable for planning actions
that reliably achieve intended objectives---a principle reinforced by recent research
on causal inference and planning in emerging "agentic AI" systems and physical AI agents.

This requirement extends naturally to **Multi-Agent Systems (MAS)**,
a cornerstone of distributed artificial intelligence,
where multiple agents coexist and interact within a shared environment.
These interactions (whether cooperative or competitive) contribute to individual and systemic goals,
either through direct communication or indirect influence through the environment.
Consequently,

> **effective coordination in multi-agent settings depends on a causal understanding of interdependencies**
> among agents' behaviors.

Only by modeling these reciprocal influences
-- effectively developing a causal "Theory of Mind" to understand not just what other agents do,
but why their internal states and environment prompt those actions –
can agents achieve robust and purposeful cooperation (or competition) toward their objectives.

#### Motivation

> ⚠️ However, this fundamental role of causal modelling of the agent-environment and agent-agent relationships
> is **not yet widely and deeply discussed in the AAMAS community**,
> despite the pressing need for such models to overcome current bottlenecks in agent scalability, safety, and alignment.
> As autonomous agents increasingly transition from closed simulations to open, non-stationary, human-in-the-loop environments,
> the **reliance on purely correlational or implicitly causal methods is reaching its structural limits**.

Although Causal Learning and Reasoning (CLR) methods 
-- encompassing techniques for discovering qualitative cause-effect relationships 
(i.e., which variables influence others), 
quantifying their strength (how much a variable influences another), 
and exploiting them for tasks such as planning, inference, and prediction -- 
are rapidly expanding beyond their traditional domains (e.g., medicine, econometrics) into computer science, 
their integration into agent and MAS engineering remains limited.

In fact, 

> 👉 current approaches largely rely on **implicit or naïve causal modeling**. 😔 

For example, the plan library of a BDI agent constitutes an implicit causal model 
reflecting the developer's assumptions about environmental dynamics 
and the expected effects of actions on goal achievement. 
However, no theoretically grounded causal model is explicitly constructed or learned, 
nor is any formal representation made available to the agent for observation, refinement, or manipulation. 

Similarly, most learning-based agents, including those built with Reinforcement Learning (RL) 
-- where the causal notion of intervention aligns naturally with agents' actions -- 
encode causal knowledge implicitly within learned policies rather than through explicit, interpretable causal models. 

Furthermore, the recent surge in Large Language Model (LLM)-based agents highlights this gap even more: 
while these agents excel at semantic reasoning and planning-as-text, 
their lack of grounded causal models frequently leads to hallucinations, cascading planning failures, 
and an inability to reliably anticipate the consequences of interventions in complex software or physical environments.

#### Expected impact

> 👉 The availability of an **explicit, 
> computationally grounded causal model** 
> would bring several key advantages for agent and MAS engineering. 😃 
 
  1. 🧠 It would provide a **unified framework 
for prediction, planning, and diagnosis** of agent behavior, 
based on principled reasoning about the consequences of actions 
and the causes of observed effects. 
  2. 💡 It would enable richer forms of reasoning, 
including **interventional** (*"What if I do this?"*) 
and **counterfactual** (*"What if I had acted differently in that situation?"*) analyses.
  3. 🤝 It would facilitate **seamless integration between learning-based and programming-based approaches**, 
as causal models can be partially designed and then 
completed, expanded, or refined by learning from data. 
  4. 💪 It would **enhance decision-making robustness** 
in environments characterized by noise and spurious correlations, 
mitigating risks of erroneous decision-making. 
  5. 🏭 It would facilitate **out-of-distribution (OOD) generalization and sim-to-real transfer**, 
allowing agents to seamlessly adapt their learned causal knowledge to environments 
with shifted observational distributions but identical underlying causal mechanics.
  6. 🔍 It would **improve the transparency and trustworthiness** 
of learned behaviors, offering interpretable models 
that support verification and accountability.

---

If you are persuaded that CRL can notably improve the way we build 
autonomous agents and multi-agent systems, 
and that agents andmulti-agent systems poseunique challenges 
and raise peculiar opportunitiesfor building andexploiting causal reasoning, 
📝 **consider submitting a paper** 📝 to join this new and promising research direction.

Check the detailed [Call for Papers](/claramas2026/cfp).

---
