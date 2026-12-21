---
title: "The Ceiling Is Set Before Training Starts"
date: 2026-12-21 05:45:06 -05:00
categories: [Writing, Research]
tags: [data-curation, robot-learning, representations, evaluation, forecasting, ai-research, weekly-reads, machine-learning]
math: true
image:
  path: /assets/img/previews/ceiling-set-before-training.png
  alt: "Two demos show the same wrist-camera frame but move in opposite directions."
  hide: true
---

A robot demonstration can succeed and still be bad data. That is the claim at the center of [What Your Policy Cannot See](https://arxiv.org/abs/2612.29411v1), from Chelsea Finn's group, and the number that stuck with me is this: by throwing away 40% of their demonstrations, they improved closed-loop policy success by an average of 20.5 percentage points across six manipulation tasks. Less data, much better robot. The demos they removed were not failures. The human operator did the right thing. The problem was that the policy's camera could not see why it was the right thing.

I keep coming back to that idea because it showed up, in different clothes, in almost everything I read this week. The ceiling on what a system can learn gets set before training starts, at the moment someone decides what the data can contain and what will be counted.

### Successful but unobservable

The framework, called FOCUS, asks a sharp question. Suppose you have the policy's observation (say, a wrist camera) and an auxiliary observation the policy will never get at deployment (say, a third-person camera). If the auxiliary view tells you something about the demonstrated action *beyond* what the policy's view already tells you, then the policy is being asked to imitate a decision it cannot ground. They measure this with conditional mutual information between the auxiliary observation and the action, given the policy observation, and use it to rank demos.

The intuition is clean. Imagine a demonstrator reaching left because they saw an object that is out of frame for the wrist camera. From the policy's point of view, the same image sometimes leads to "go left" and sometimes to "go right." Imitation learning on that data teaches the policy to hedge or guess. Filtering it out is not losing information, it is removing contradictions the policy could never resolve.

<figure class="ml-figure" markdown="0">
  <img src="{% include asset-url.html path='/assets/img/weekly/ceiling-set-before-training/figure.svg' %}" alt="Two demos show the same wrist-camera frame but move in opposite directions, and only the third-person camera shows the cup that decides which way to go. In this toy flow, those demos make up the coral band that gets filtered out, while the demos the wrist camera can explain go on to training." width="720" loading="lazy">
  <figcaption>Two demos show the same wrist-camera frame but move in opposite directions, and only the third-person camera shows the cup that decides which way to go. In this toy flow, those demos make up the coral band that gets filtered out, while the demos the wrist camera can explain go on to training. (Figure generated for this post, inspired by <a href="https://arxiv.org/abs/2612.29411v1">What Your Policy Cannot See: Robot Data Curation via Observability Estimation</a>. Illustrates the FOCUS idea from Gao et al.: rank demos by I(A; O_aux | O_policy) and filter out those whose action is decided by information the policy's camera never sees. Band widths are illustrative, not results from the paper.)</figcaption>
</figure>

The paper reports that its scores generally agree with human judgments of observability across two simulated and four real-robot tasks. I like that they checked against humans, but "generally" is doing some work there, and I would want to see where the scores and the humans disagree. My guess is that the interesting failures are cases where the auxiliary camera is also blind to the relevant thing, like force or friction. Conditional mutual information can only detect what the auxiliary view captures, so FOCUS is really measuring observability relative to a second sensor, not observability in some absolute sense.

### Experts with nothing to specialize on

The same shape appears in a very different corner of ML. In [Scaling Mixture-of-Experts Image Generators with Better Representations](https://arxiv.org/abs/2611.41781v1), Sanja Fidler and coauthors describe what they call the Sparsity Ceiling: when you add more experts to a visual generator while keeping the number activated per token fixed, gains plateau. Their diagnosis is not routing collapse, since the experts stay utilized. It is that representations learned from reconstruction or denoising alone are semantically weak, which "leave the experts little to specialize on."

That phrase is the robot paper again in disguise. An expert can only specialize on distinctions that exist in its input, just as a policy can only imitate actions whose causes are in its observation. Once they ground the generator in a frozen vision encoder or a semantic latent space, going from 256 to 1024 experts reduces unguided FID on ImageNet 256x256 by up to 23%. Their pixel-space text-to-image model activates only 10% of its 11.2B parameters.

What I find genuinely surprising is the framing that sparsity itself was never the bottleneck. I would have guessed that more experts help or they do not, depending on scale. Instead the answer is that capacity is only useful if the representation gives it something to carve up. I want to know if this transfers back to language models, where tokens already carry semantic content. Maybe that is exactly why MoE took off in text first.

Try it yourself below. Drag the slider to change how much of the deciding information the policy's camera actually captures, then toggle the filter and watch which demos get dropped.

<iframe
  class="interactive-embed"
  src="/assets/files/weekly/ceiling-set-before-training/explorer.html"
  title="Can the Camera See Why? A Demo Filtering Race"
  sandbox="allow-scripts"
  width="100%"
  scrolling="no"
  loading="lazy"
></iframe>

### Who builds the environment?

If the setup is where the ceiling gets set, then an obvious move is to hand the setup to an agent. That is roughly what [Cléo](https://arxiv.org/abs/2612.07934v1), with Pieter Abbeel among the authors, proposes. Instead of a "robot-use" agent that deliberates slowly while the robot waits, a "robot-dev" agent does full-stack development with zero task-specific human demos: it builds the environment, generates data, trains a policy, and iterates until the policy deploys in the real world. The reasoning happens during development, and the robot runs a fast policy.

I think the split is smart. Slow thinking at build time, fast reflexes at run time, is a much better match for physical control than asking a language model to reason at every control step. But reading Cléo next to FOCUS raised a question I cannot answer from the abstract: when the agent builds the environment and picks the observations, who checks that the policy can see what it needs? An agent that generates its own data could, in principle, compute something like an observability score on its own demos, since in simulation it has access to every auxiliary view it wants. That feels like a natural pairing someone should try.

### Counting the right things

Ben Recht's retrospective on his seminar, [Beyond the Forecast](https://www.argmin.net/p/beyond-the-forecast), gave me the vocabulary for all of this. Recht writes, "Shoehorning the universe into the prediction game is where all the action happens." Once you turn the world into a ledger of machine-readable data and machine-gradeable outcomes, he argues, everything afterward is mechanical, and "the metric itself determines the algorithm." He calls this the quantification trap of metrical determinism, and he notes in a footnote that AI boosters call the mechanical part "Autoresearch."

That footnote stings a little when read next to Cléo, which automates exactly the mechanical loop. I mostly agree with Recht here, though I would push back slightly: FOCUS is an example of the quantization step itself becoming something you can measure and improve. It does not escape his trap, but it at least asks whether the ledger contains what the decision needs.

[Mathematica Incognita](https://arxiv.org/abs/2612.19017v2), by Sabrina Reguyal and Noah Goodman, is a careful attempt to count something that resists counting: open-ended mathematical exploration. They build self-contained equational theories, let models explore, and measure future utility as the improvement in problem solving when a model gets its own exploration document. They find clear but uneven benefits, plus a shared core and long tail of useful ideas across models. I like this a lot, and I also notice that it proves Recht's point. To evaluate exploration, they had to turn it into problem solving again. The proxy is reasonable, but exploration that opens a new question without helping on the test problems would score zero.

> **Key Point:**
> Whether it is a camera, a latent space, or a scoring rule, the choice of what gets represented decides what can be learned. Optimization only works inside that box.

### What I am taking away

The most useful habit from this week is asking, before anything else, "can the learner even see the thing it is supposed to learn?" A policy cannot imitate what is off-camera. An expert cannot specialize on semantics the representation never formed. A benchmark cannot reward exploration it does not count. I want to try writing down, for any learning problem I look at, what the auxiliary view would be: the extra information that would make the right answer obvious. If that view exists and the model does not have it, more data or more parameters probably will not save it.

### Sources

- [What Your Policy Cannot See: Robot Data Curation via Observability Estimation](https://arxiv.org/abs/2612.29411v1) (Chelsea Finn)
- [Cléo: From Robot-Use To Robot-Dev Agents](https://arxiv.org/abs/2612.07934v1) (Pieter Abbeel)
- [Mathematica Incognita: Characterizing Open-Ended Mathematical Exploration in Language Models](https://arxiv.org/abs/2612.19017v2) (Noah Goodman)
- [Scaling Mixture-of-Experts Image Generators with Better Representations](https://arxiv.org/abs/2611.41781v1) (Sanja Fidler)
- [Beyond the Forecast](https://www.argmin.net/p/beyond-the-forecast) (Ben Recht)

<script defer src="/assets/js/interactive-embed-resize.js"></script>
