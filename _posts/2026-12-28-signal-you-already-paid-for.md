---
title: "The Signal You Already Paid For"
date: 2026-12-28 05:45:04 -05:00
categories: [Writing, Research]
tags: [reinforcement-learning, optimization, continual-learning, multimodal-reasoning, evals, ai-research, weekly-reads, machine-learning]
math: true
image:
  path: /assets/img/previews/signal-you-already-paid-for.png
  alt: "Two scatters of the same toy optimizer state, each laid over an 8-level low-bit grid."
  hide: true
---

A deployed model can answer a billion questions in a day and finish the day as exactly the same model it was that morning. The [Berkeley AI Research post on population serving](https://bair.berkeley.edu/blog/2026/12/21/population-serving/) makes this point bluntly: "Nothing it saw, nothing it got right, nothing it got wrong, leaves any trace on its parameters." The compute that went into those answers is spent and gone. Once I noticed that framing, I saw it in most of what I read this week. The interesting move usually was not more compute or a bigger model. It was taking a signal the system already produces and putting it into a form the system can learn from.

### Inference as a training environment

The population serving idea is almost too simple. You do not serve everyone the same weights. You serve N copies of one source model, each with a little Gaussian noise added. Each copy gets scored on the real traffic it happens to receive, and every so often the copies are merged into a new source model. This is Evolution Strategies, and the appeal is that it only needs forward passes, which the model is already running to answer people. The authors argue that backpropagation during deployment would make inference more expensive, and in a compute-bound world that is a non-starter.

What surprised me is how messy their test conditions are. Earlier ES results, they note, assumed every perturbation saw the same data, decoded greedily and was scored by a perfect verifier. Deployment breaks all three. Even so, they report that ES learns with a group size of 1, which GRPO-style methods cannot do. With many reward verdicts flipped at random, the model keeps most of the gain it gets with a perfect judge, and fixing the verifier partway through recovers most of what was lost.

The number I keep coming back to is the cost: general benchmark scores fell in almost every run, by as much as 29 points, before anchored weight decay removed most of that loss. That is a big drop. It is a good reminder that "the model improves from use" and "the model gets better" are not the same claim.

<iframe
  class="interactive-embed"
  src="/assets/files/weekly/signal-you-already-paid-for/explorer.html"
  title="Learning from live traffic with a noisy judge"
  sandbox="allow-scripts"
  width="100%"
  scrolling="no"
  loading="lazy"
></iframe>

Drag the slider above and watch how forgiving the averaging is. Each perturbation's fitness is an average over a lot of traffic, so random flips mostly cancel out. My doubt is the word *random*. Real verifier errors are rarely coin flips. They are systematic: a judge that likes long answers, or one that misses a certain kind of bug. Averaging does not cancel a bias. I would want to see the same experiment with errors that are correlated with some feature of the response.

### Change the coordinates, not the effort

[ReAdam](https://arxiv.org/abs/2612.29311v1), from Darshan Prabhu, Dan Jurafsky and Preethi Jyothi, does the same kind of thing for optimizer memory. Adam stores first and second moments, and those raw numbers are unbounded and full of outliers, so quantizing them to low bits takes elaborate schemes. Most prior work asks how to compress those numbers better. ReAdam asks whether you should be storing those numbers at all. It splits the state into a gradient scale (they find the square root of the second moment works especially well) and a normalized quantity that corresponds directly to Adam's effective update. It is the same optimizer written in different coordinates, and the new coordinates compress much more easily.

<figure class="ml-figure" markdown="0">
  <img src="{% include asset-url.html path='/assets/img/weekly/signal-you-already-paid-for/figure.svg' %}" alt="Two scatters of the same toy optimizer state, each laid over an 8-level low-bit grid. On the left, Adam's raw moments crowd into two levels while three orange outliers stretch the range. On the right, ReAdam's scale and normalized update spread across a bounded band, so every level gets used and the same three points sit inside it." width="720" loading="lazy">
  <figcaption>Two scatters of the same toy optimizer state, each laid over an 8-level low-bit grid. On the left, Adam's raw moments crowd into two levels while three orange outliers stretch the range. On the right, ReAdam's scale and normalized update spread across a bounded band, so every level gets used and the same three points sit inside it. (Figure generated for this post, inspired by <a href="https://arxiv.org/abs/2612.29311v1">ReAdam: Reformulating Adam for Low-bit Quantization</a>. Illustrates ReAdam's reformulation of Adam's state into a gradient scale (square root of the second moment) plus a normalized update. The points are made up; only the 5.3% figure comes from the paper.)</figcaption>
</figure>

I love this as an idea. It is the same lesson as standardizing features before you fit a regression: a better representation can make the problem easy. I am less excited by the headline number. Matching existing low-bit optimizers while saving 5.3% relative optimizer-state memory is real but modest. To me the bigger claim is conceptual: when a quantity is hard to store, look for a parameterization where its range is naturally bounded. I would want to try that same split on other stateful things that get quantized.

### Giving the critic the answer key

[Semi-Privileged Critics](https://arxiv.org/abs/2612.23433v1), from Pieter Abbeel's group with Jitendra Malik, Angjoo Kanazawa, Abhishek Gupta and others, does this for robot learning. A frontier vision-language model watches the robot and produces two things: a binary reward when it verifies that a subtask is done, and text descriptions of task-relevant state, which are fed *only to the critic*. The policy never sees them. Across dish loading, pulling credit cards out of thin holders, putting phones into cases, clearing a table and unscrewing bottle caps, they report higher success and 2.64x execution throughput on average.

The asymmetry is the clever part. The critic only exists during training, so it can lean on information the deployed policy will never have. The intermediate rewards shorten the horizon that TD learning has to bootstrap across. The text attributes hand the critic features it would otherwise have to learn from raw pixels. This rhymes with population serving: in both cases a judge produces the signal, and in both cases the method depends on how much you trust that judge. The VLM decides what counts as "subtask complete." I would like to know how often it is wrong, and whether those errors look random or systematic.

### Two routes are better than one

[ThinkMorph-MiHa](https://arxiv.org/abs/2612.27115v3), from Xinkun Wang, Linjie Li, Jiawei Gu and Ranjay Krishna, trains one model that can answer directly, reason in text, imagine intermediate images or call visual tools. The trick that caught my eye is in the data. Every route is demonstrated on the *same* questions, so the model cannot learn that "this dataset means use tools." A small share of trajectories also switch routes after the first one fails. On a navigation benchmark, when the first visual step fails, training on those switching trajectories takes accuracy from 44.7% to 65.2%.

That is the same idea in another form: the failed attempt is a signal, and most models throw it away. The authors also report that RL with only a final-answer reward shifts the model toward the visual routes. I find that more interesting than the benchmark average, because nobody told it to prefer them.

### The judge is the bottleneck

Eugene Yan's [2026 year in review](https://eugeneyan.com/writing/2026-review) is mostly about family and a new job, and I do not want to stretch it into a research paper. But one line fit this week. He writes that he has been "running and digging into evals and reading lots of transcripts," and his talk titles include "Lessons from 12 Evals: Where They Break and What to Measure Instead." Put that next to the other pieces and the pattern is clear: population serving, SPC and MiHa's RL stage all learn from a judge. The better these methods get at squeezing learning out of a signal, the more the quality of that signal decides everything.

### What I am taking away

The flashy question is usually "how do we get more compute or more data?" I think the better question this week was "what signal am I already producing and not using?" It might be forward passes during serving, a better way to write down Adam's state, features only the critic needs, or a failed first try. My open question is the judge. Every one of these methods gets more efficient at learning from feedback, and that means a wrong verifier does more damage, faster. If I tried any of this, I would start by making the verifier's errors deliberately biased and measuring how far the learning drifts.

### Sources

- [Mind and Hand: Unifying Visual Imagination and Tool Use for Visual Reasoning](https://arxiv.org/abs/2612.27115v3) (Ranjay Krishna)
- [2026 Year in Review](https://eugeneyan.com/writing/2026-review) (Eugene Yan)
- [Semi-Privileged Critics for Real-World RL](https://arxiv.org/abs/2612.23433v1) (Pieter Abbeel)
- [ReAdam: Reformulating Adam for Low-bit Quantization](https://arxiv.org/abs/2612.29311v1) (Dan Jurafsky)
- [Learning Continually from Inference Compute](https://bair.berkeley.edu/blog/2026/12/21/population-serving/) (Berkeley AI Research)

<script defer src="/assets/js/interactive-embed-resize.js"></script>
