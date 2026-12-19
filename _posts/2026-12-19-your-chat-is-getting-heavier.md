---
title: "Your Chat Is Getting Heavier"
date: 2026-12-19 04:00:00 -05:00
categories: [Writing, Research]
tags: [llms, on-device-ai, ios, pie, kv-cache, building-in-public]
image:
  path: /assets/img/previews/your-chat-is-getting-heavier.png
  alt: "Bar chart of memory used by a small language model on an iPhone 16 Pro at 512, 2,048 and 4,096 tokens."
  hide: true
---

Type "hello" to an AI model running on your phone. The word is 5 bytes. What the model keeps in memory after reading it is 112 KiB, about 23,000 times more.

I've been putting language models on my iPhone using [Pie](https://ingim.org/papers/gim2025pie.pdf), an engine from [Prof. Lin Zhong's](https://www.linzhong.org) group at Yale. This week I wanted one number I could trust: how much memory does the chat itself take? Here's the answer in 59 seconds.

<video controls playsinline preload="metadata" width="100%" style="border-radius:12px" poster="/assets/files/research/your-chat-is-getting-heavier/poster.jpg" aria-label="A 59 second silent film with on-screen text showing how a chat's memory grows on an iPhone">
  <source src="/assets/files/research/your-chat-is-getting-heavier/film.mp4" type="video/mp4">
</video>

### Notes on every word

A model breaks text into tokens, which are words or pieces of words. For each one it saves notes so it won't have to read that text again. Those notes are called the KV cache, and every layer of the model keeps its own set. The model I used, Qwen3-0.6B, is tiny, and it still has 28 layers.

### What my phone said

I filled the chat to three lengths on an iPhone 16 Pro, three runs each. The cache came out the same every run: 56 MiB at 512 tokens, 224 at 2,048 and 448 at 4,096. At that last size it was 29% of all the memory the app was using.

<figure class="ml-figure" markdown="0">
  <img src="{% include asset-url.html path='/assets/img/research/your-chat-is-getting-heavier/figure.svg' %}" alt="Chat notes grow in a straight line: 56 MiB at 512 tokens, 224 at 2,048, 448 at 4,096. The projected line passes the model's 548 MiB at about 5,000 tokens." style="width:100%;max-width:100%" loading="lazy">
  <figcaption>The dots are measurements. The dashed part is my projection, and it crosses the size of the model at about 5,000 tokens.</figcaption>
</figure>

The straight line is what got me. Keep chatting, and at around 5,000 tokens the notes should weigh more than the model that wrote them.

Try it with your own message. Type something, then send it 500 times.

<iframe
  class="interactive-embed"
  src="/assets/files/research/your-chat-is-getting-heavier/explorer.html"
  title="Weigh your own message"
  sandbox="allow-scripts"
  width="100%"
  scrolling="no"
  loading="lazy"
></iframe>

### The part I'm still working on

One chat is manageable. But nobody has one chat. You have ten, and you jump between them. If the phone throws the old notes away, it has to reread the whole conversation when you come back. If it keeps them all, it runs out of room.

I have an idea for that, and I'm testing it now. More when it's ready.

*Small print: one phone, one small model, 16-bit cache, on an older version of my iPhone port of Pie. The chats were filled with repeated text, and the phone was running hot, so I'm leaving out the timings.*

<script defer src="/assets/js/interactive-embed-resize.js"></script>
