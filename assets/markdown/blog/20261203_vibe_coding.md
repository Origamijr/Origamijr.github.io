---
title: Current Stance on Vibe Coding
date: 2026-12-05
tags: tech, website
---

As per my [previous post](blog:20261122_ai_phd.md), I'm currently trying to update my stance on AI. Since coding is a large part of my research and on of my core hobbies, A part of this process is deciding what I'll do AI coding.

I don't keep it a secret that I dabble in AI generated code. For reasons that I'll need to sit down and think long and hard about later, AI coding feels less unethical than AI art. 

The moment AI started to be capable of coding, I was already using it to ease library usage (particularly matplotlib and ffmpeg), debug blocks of code, and learn new programming languages (rust and lua). 

Sometime in the past year or so, AI became increasing competent in handling large projects without the user even needing to touch code. For personal ethical decisions, I'm vowing to myself to never pay for AI services in their current state, so I've mostly been restricted to just the chat interface and free-tier usage limits. That is to say, I was never really tied into the whole "vibe coding" paradigm as applied to whole projects.

This changed when my workplace got everyone a Claude subscription on our work accounts. When I found out that tokens were a "use it or loose it" type deal, I tried using Claude code to evaluate and partially code some of my projects wholistically, and was pleasantly surprised by their capabilities. In many ways, AI is very much a coding accelerant, rapidly increasing the pace at which I can iterate codebase experiments, tests, and ideas. 

However, it didn't take long to realize that my initial evaluation of AI coding still pretty much held true. As I grew farther from the codebase, I became less able to grok the underlying logic, thus the friction in making small fixes I usually would've been able to make increased. For these small fixes, I would then need to rely on AI again to interpret the fix I want to make, explain what would need to change, and make the change.

In the long term, this process is bad for my understanding of the code base. It's bad for my ability to add features. It's wasteful using LLM tokens to do tasks I really should be capable handling myself in a comparable amount of time.

All this in mind, I think in the current environment, I should at the very least be utilizing AI to code more than I was previously. Perhaps this is in anticipation that the capability to use AI effectively will be an important skill in all the fields I'll find myself in within the next couple years or so. I increasingly hear more stories of hiring managers looking for familiarity with AI systems as a prerequisite for jobs.

By it's very nature, the barrier to entry for using AI is fairly low, but it would be unwise to forgo having a first hand awareness of the methodologies used by most of my peers.

Whether it be ego or inflexibility, I do in fact want to maintain (and improve) my own coding abilities, so the my plan going forward will not involve abandoning coding entirely. So, I need to find the correct balance between coding by myself, and using AI to code.

The challenge that I've found immediately is that the allure of AI coding is incredibly strong. After all, why would you spend a whole day coding a function/feature when you can ask an AI to do it in 5 minutes. Therefore I need to create some sort of contract with myself to place hard limits on AI usage. I'm not clever enough to figure out a robust system to establish a Ulysses pact, but I'll attempt to lay out some simple rules for myself.

1. No paying for AI services.
2. I must fully understand the functionality of all code publicly committed to my personal github.
3. All AI output at the scope of a function and larger in public repositories must be labeled.

I'm already doing 1, so that won't be hard to maintain. What will happen in a year or so, is that I'll lose my workplace supplied Claude subscription, at which point I'll probably work towards switching completely to local models (which will be expensive, but better for privacy and independence).

Rules 2 and 3 are changes I'll have to make. Some repositories (including the repository holding this website) contain a fair degree of functions and files I don't fully understand and don't currently have labeled. That will be changing from this point forward. In the commit posting this blog post, I'll label all vibe coded function/files (which will be most of them), as well as put temporary labels on them as unreviewed.

I have one completely vibe coded public repository (a web tool I wanted to host on github page so I could access on mobile), which I'll be taking private for now. The only other repository that contains some vibe coded code would likely be tabletop-lab, but that repository is getting a full rewrite anyways (as I will detail below).

My work projects will probably lean a bit more on vibe coding without labelling, as unlike my personal projects in my personal github, work projects involve a small degree of time pressures. However, I will still for the most part apply the rule where I must understand the code I write, even if it takes prompting the LLM to break every line of code down slowly.

As for my personal projects, I'm experimenting with three modes of AI coding on three out of four of my ["big four" projects](blog:20260908_big_four).

**Minesweeper:** I've actually already written most of the code, and understand it's functioning to a fair degree (after all I am writing a document on it). What I am using AI here is simply debugging, so mostly my old workflow. I don't expect AI to accelerate my project speed here, but it'll at least handle getting "unstuck".

**Blind playing card sorting:** This project actually doesn't really have public facing code, so here I'm experimenting with full on vibe coding with zero understanding. Parts of this project involve a lot of internal tooling to organize thoughts and files, which are going to be fully vibe coded, but never public.

**Tabletop lab:** I'm experimenting most with AI on this one since it has public facing code, and it's also too early in development for me to stubbornly cling to the existing codebase. The plan here is to handwrite specs, then have an AI completely vibe code the whole project (with architectural decision supervision and heavy Q&A) up to a spec freeze. I'll then have the AI create thorough documentation, and develop a curriculum for me to recreate it's code from scratch step-by-step (where I can then intervene midway if I have a strong disagreement in code structure). This methodology let's me code and understand the whole codebase, while also reducing possible poor architectural decisions that may lead to technical debt. All-in-all, this process will probably be the slowest, but will probably end up with (hopefully) the cleanest final product.

The final project, RASPPPy which has the slowest personal timeline, I'll decide how to handle after another year or so into the first three projects.

In summary, I'll be trying to embrace AI coding by experiment with various workflows to figure out what type of balance I want to strike with AI coding.