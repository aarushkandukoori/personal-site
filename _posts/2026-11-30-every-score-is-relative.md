---
title: "Every Score Is Relative to Something You Did Not See"
date: 2026-11-30 05:49:26 -05:00
categories: [Writing, Research]
tags: [evaluation, benchmarks, uncertainty, robotics, theory-of-mind, llms, ai-research, weekly-reads, machine-learning]
math: true
image:
  path: /assets/img/previews/every-score-is-relative.png
  alt: "A toy model: each column of dots is one token, and taller means less sure."
  hide: true
---

Reviewers found that 23 of 113 DeepSWE tasks marked correct solutions as failures. That number, from [Eugene Yan's walk through twelve public evals](https://eugeneyan.com/writing/public-evals), is the one I keep coming back to. It means some fraction of the "failures" on a leaderboard are not failures of the model at all. They are failures of the thing doing the measuring. Once I saw it that way, every other piece I read this week started to look like a version of the same lesson: a score is never just about the model. It is about the model *relative to* something, a grader, a baseline, the tokens around it, and the interesting work is figuring out what that something is.

### A score is also a claim about the grader

Yan breaks every eval task into four parts: an instruction, an environment, a grader, and an optional human reference. Most of us only look at the output of the grader. But his survey says that in eight of the twelve evals studied, there is evidence the grader failed work that should have passed. The most common cause is a check stricter than what the prompt asked for. Reviewers found that 41 of 65 Terminal Bench 4.0 tasks were graded on unstated requirements, and an outside reviewer on OSWorld 2.0 reported checks that failed correct work in 23 of 108 tasks, including a grader whose software could not open the task's own starter file.

What I like about the piece is that it does not let the models off the hook either. The recurring model failures are almost boring: skipping verification, stopping early, dropping requirements stated right in the prompt. On AutomationBench, models processed part of a list and then summarized as if they had finished. So both sides of the eval have the same bug. Neither the agent nor the grader checks its own work against what was actually asked.

### Why all-pass scoring amplifies small mistakes

Many of these benchmarks use all-pass scoring: a task passes only if every test passes. Yan quotes Harvey's reasoning, "there is no partial credit for catching most of the issues," and I agree with the instinct. A legal review that misses two of ten risks is not 80% useful. But the math cuts both ways. If a task has ten checks and each one independently fails a correct solution just 2% of the time, a perfect answer only passes about 82% of the time (0.98 to the tenth power). Add more checks and the ceiling drops further, even though nothing about the model changed.

Drag the sliders below to see how quickly a perfect solution's reported pass rate falls as you add checks or make each check slightly flakier.

<iframe
  class="interactive-embed"
  src="/assets/files/weekly/every-score-is-relative/explorer.html"
  title="Grading 100 Perfect Solutions"
  sandbox="allow-scripts"
  width="100%"
  scrolling="no"
  loading="lazy"
></iframe>

> **Key Point:**
> Under all-pass scoring, grader noise compounds multiplicatively. A benchmark with many strict checks can cap a flawless model well below 100%, and that cap is invisible in the headline number.

### Uncertainty only means something next to its neighbors

The same idea shows up at the token level in [LoRU, from Yuji Zhang, ChengXiang Zhai and colleagues](https://arxiv.org/abs/2611.36630v1). Uncertainty-based hallucination detection tries to flag wrong answers by looking at how unsure the model was while generating. The problem in long reasoning is aggregation: you have uncertainty signals spread across hundreds of tokens, so how do you combine them? The authors find two things. Preceding context can substantially shift the uncertainty assigned to the same downstream answer, and dependence between token uncertainties weakens quickly with distance.

Their fix is simple enough that I wish I had thought of it. Instead of trusting absolute uncertainty, LoRU uses relative ranks, computed within a sliding window of recent tokens. Across 65 settings, it improves AUROC in 76.9% of cases, with an average relative gain of 5.5%. That is a modest gain, and I would want to see what the other 23% of cases look like, since a method that sometimes hurts needs a story for when. But the principle feels right to me. It is the same move as standardizing a test score within a class instead of comparing raw points across classes with different exams.

<figure class="ml-figure" markdown="0">
  <img src="{% include asset-url.html path='/assets/img/weekly/every-score-is-relative/figure.svg' %}" alt="A toy model: each column of dots is one token, and taller means less sure. After a calm lead-in, the answer token has 0.30 raw uncertainty. After a shaky lead-in, the same answer has 0.70. In both cases it is still the 2nd most uncertain of the 8 tokens in its sliding window." width="720" loading="lazy">
  <figcaption>A toy model: each column of dots is one token, and taller means less sure. After a calm lead-in, the answer token has 0.30 raw uncertainty. After a shaky lead-in, the same answer has 0.70. In both cases it is still the 2nd most uncertain of the 8 tokens in its sliding window. (Figure generated for this post, inspired by <a href="https://arxiv.org/abs/2611.36630v1">LoRU: Uncertainty Is Relative in LLM Hallucination Detection</a>. Shows LoRU's idea of ranking uncertainty inside a sliding window instead of trusting raw values. All numbers are made up for illustration.)</figcaption>
</figure>

### The baseline is part of the result

Two robotics papers made me think about which reference point a number is quietly leaning on. [OmniAct, from Xiang Fan, Ranjay Krishna and colleagues](https://arxiv.org/abs/2611.33158v2), trains one manipulation policy across one million procedurally designed robot bodies, conditioning on each robot's kinematic graph (joint positions, motion axes, connectivity) so it can adapt its strategy to the body it has. On 2,000 held-out embodiment-scene episodes it reaches 63.0% success. Compared to pi 0.5 at 17.8%, that sounds like a landslide. Compared to the strongest baseline at 57.9%, it is a solid but much smaller step. Both comparisons are true. Which one you lead with changes the story a reader walks away with. The part I find more exciting is not either number but their observation that the policy learns distinct strategies that exploit or work around each body's capabilities, plus the claim of nearly double the next best method's success on an unseen real robot.

[SpatialToM, from Han Yin, Jiajun Wu, Yejin Choi and colleagues](https://arxiv.org/abs/2611.36849v1), uses a reference point on purpose, which I think is the healthier version. Their benchmark asks vision language models to reconstruct what other agents can see, know, and believe across 1,172 questions in VirtualHome. Giving models oracle physical records raises accuracy from 61.1% to 87.1%. That gap is a diagnostic: it tells you how much of the failure is perception and how much is something deeper. And even with the oracle, models still struggle with belief uncertainty and collaborative action. I keep wondering whether a LoRU-style signal could help here. If a model's uncertainty spiked locally right when it had to attribute a false belief to another agent, that would be a useful flag for exactly the tier where these models break.

### Benchmarks are software now

Yan points out that benchmarks increasingly ship like software, with versioned releases, issues and pull requests. Agents' Last Exam v1.1 retired 30 tasks and revised 57 others. That reframed something small for me: [Simon Willison's sqlite-utils 4.2.2](https://simonwillison.net/2026/Nov/29/sqlite-utils/) is described as "a pretty sizable bugfix release" with contributions from eleven people. Nobody thinks a mature library is finished, and nobody is surprised it needs patches. If evals are software, a grader bug is just a bug, and a score from version 4.0 needs a changelog next to it.

### What I am taking away

The habit I want to build is asking "relative to what?" before I believe a number. Relative to which grader version, which baseline, which context window. If I were to try something next, it would be taking a small public eval and re-grading a sample of its failures by hand, just to estimate its false negative rate before trusting any comparison on it. A score with an unknown reference point is not wrong. It is just unfinished.

### Sources

- [sqlite-utils 4.2.2](https://simonwillison.net/2026/Nov/29/sqlite-utils/) (Simon Willison)
- [SpatialToM: Modeling Multi-Agent Theory of Mind for Embodied Spatial Intelligence](https://arxiv.org/abs/2611.36849v1) (Jiajun Wu)
- [LoRU: Uncertainty Is Relative in LLM Hallucination Detection](https://arxiv.org/abs/2611.36630v1) (ChengXiang Zhai)
- [Lessons from 12 Evals: Where They Break and What to Measure Instead](https://eugeneyan.com/writing/public-evals) (Eugene Yan)
- [OmniAct: One Policy, One Million Embodiments](https://arxiv.org/abs/2611.33158v2) (Ranjay Krishna)

<script defer src="/assets/js/interactive-embed-resize.js"></script>
