---
title: "Multi-Stream LLMs: Unblocking Language Models with Parallel Streams of Thoughts, Inputs and Outputs"
collection: publications
category: conferences
permalink: /publication/2026-05-12-multi-stream
excerpt: 'NeurIPS 2026. With Guinan Su, Yanwu Yang, and Jonas Geiping. Chat models are stuck in one stream: they cannot read while writing, act while thinking, or think while reading. We instruction-tune models to read and write several streams in parallel in a single forward pass. [arXiv](https://arxiv.org/abs/2605.12460).'
date: 2026-05-12
paperurl: 'https://arxiv.org/abs/2605.12460'
---

Even strong agents still exchange one message at a time with the user, with themselves, and with tools. That single stream means the model cannot act while it is still reading, and cannot take in new information while it is writing. We instruction-tune language models so that each forward pass reads several input streams and writes several output streams at once. Parallel streams improve latency, make it easier to separate user, system, and model content, and leave room for internal streams that stay legible when the main chain of thought does not.
