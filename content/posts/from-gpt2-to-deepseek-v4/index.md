---
title: "From GPT-2 to DeepSeek V4 — Part 1: Introduction"
date: 2026-12-27
draft: false
series: "From GPT-2 to DeepSeek V4"
series_order: 1
series_title: "Introduction"
tags: ["llm", "jax", "transformers"]
description: "Rebuilding 8 years of open-source LLMs from scratch in JAX — starting with why transformers beat RNNs and how we'll trace GPT-2 through DeepSeek V4."
---

> "If you can't explain it simply, you don't understand it well enough." — Albert Einstein

In college I built LSTMs with TensorFlow, and spent some time with NLP during my time in big tech. Did a bunch of fine tuning, worked with BERT for query understanding and classification (this was SOTA stuff in 2020!). But since 2021 I never really had a chance to dig into newer frameworks (JAX) and architectures in a meaningful way. I've followed the literature over the past few years, kept up with conference papers, and watched the architectures and methods evolve.

Still, everything just started blending together for both the model architecture (multi-headed attention vs linear attention vs grouped attention vs latent attention, etc, etc) and training — specifically post training (RLHF vs PPO vs GRPO, etc). Apparently there's also something called mid training now — no idea what that's about, hope to learn through this process.

I wanted to go through a primer myself on building & training (mini) transformer models from when they first came out, tracing the history of open source LLMs (GPT-2, Llama 3, Mistral 8x7B, etc), up to the latest DeepSeek V4.1 models to get a better intuition on how they work. Budget? Probably whatever I get from Google Colab on their AI Ultra tier.

A broad overview of what I'm hoping to navigate:

![Hand-drawn timeline of LLM architectures and training methods from 2017 to 2026, spanning GPT-2, Llama 1/2/3, Mistral 8x7B, Qwen 2.5, DeepSeek V2/V3/V4, and SFT through RLHF, PPO, DPO, and GRPO.](llm-timeline.png)

**The goal is to start with the simplest transformer-based LLM from 2018 and slowly catch up to modern day architecture and training.**

![DeepSeek-V4.1-Flash-1017 (552B) architecture diagram showing its causal encoder, decoder, compressed sparse attention, sliding window attention, SwiGLU MoE layers, and Engram lookup.](deepseek-v4-architecture.png)
*DeepSeek-V4.1-Flash architecture diagram by [Sebastian Raschka](https://magazine.sebastianraschka.com/).*

I'm writing this mostly for myself, but it's also relevant for anyone who has dabbled with neural networks and a bit of linear algebra, but stopped keeping up once LLM posts skyrocketed after ChatGPT's release.

## Super quick conceptual refresher on transformers

The core transformer architecture took a while for me to intuitively grok, but it's especially easy to understand by contrasting with what people did before attention. Starting from word vectors, we need a way to encode text that scales to extremely long sequences. The original way people were building this back in the day was with recurrent neural networks, specifically a form known as LSTMs.

Basically an RNN tries to represent the entire history of a sequence with a single hidden state vector `h`, which is an n-dimensional vector.

Imagine we're reading a 500-page, 100,000-word murder mystery book. The clues for who the murderer is are scattered throughout the 500 pages, and at the very end, the text has a final question: *"Therefore, the murderer is \_\_\_"*, and the job of our model is to predict the next word.

In an RNN, we would have run each token through the model to produce the vector `h_100k`, *which needs to encode the entirety of the book*. Consider that when the first 100k tokens were fed into the model, we didn't know what the final question was, since that doesn't come until the end. The final question might have been *"The murder weapon was \_\_\_"*, or even *"The capital city of France is \_\_\_."*

Yet the hidden state vector needs to somehow have encoded the book and all other relevant information for any possible ending.

> Note: There were also practical issues with training an RNN — namely, having to backpropagate across 100k tokens leads to exploding / vanishing gradients and isn't parallelizable, making it impossible to scale. See Mamba for a modern scalable RNN-based LLM.

The transformer architecture, however, does not have this constraint. For the same example, instead of feeding each token in turn and compacting it into a single hidden representation, **we feed the entire book in one go, including the last question**, and then allow the model to construct whatever representation it wants from all tokens at once in order to predict the next token.

TL;DR: in RNNs the entire book has to be **compressed** into a single n-dimensional vector, while for a transformer, there is no compression. As the sequence gets longer, all information is preserved, and can be used during inference for lookup.

![Hand-drawn diagram of an RNN feeding "Alice killed Bob. Charlie discovered the body. The murderer was _" token by token into hidden states h1 through h10, noting that the next word must be predicted from that single final vector.](rnn-hidden-state.png)

Attention is the mechanism by which a transformer model is able to look back and highlight which words are relevant for predicting the next word. Here's a terrible murder mystery that fits in one line to provide an illustrative example:

*"Alice killed Bob. Charlie discovered the body. The murderer was \_\_\_"*

In this case the next token should be "Alice". In order to predict the next token, we can imagine more heavily weighting the importance of certain words:

![Hand-drawn diagram of transformer attention looking back directly from the final position to "Alice", "killed", and "murderer" rather than compressing the sentence into a single hidden state.](transformer-attention.png)

In this case, the words "Alice", "killed", and "murderer" are particularly relevant to making the prediction of "Alice" as the next token, while "Charlie discovered the body" is irrelevant. Ergo, **the model needs to pay more attention to those words.**

So let's go ahead and build it.

## JAX

PyTorch is probably the library you've worked with before, but there's something satisfying about JAX. Because it's a functional automatic differentiation library, the output of every function call is completely deterministic.

This means that we can't do this:

```python
import jax

jax.random.uniform()  # Not allowed!
```

We have to do this:

```python
key = jax.random.key(17)
jax.random.uniform(key)  # Deterministically evaluates to 0.25223148 every time
```

Because there is guaranteed to be no hidden randomness anywhere in the system, the output of a JAX program should be the exact same on every run.

## Can't you just vibe code this?

Absolutely. Also defeats the purpose. Going to try to go through this with all the flaws and bugs a human would have.

## Resources

There are obviously way better online explanations for all of the concepts in this post. I found 3Blue1Brown's [Attention in transformers](https://www.youtube.com/watch?v=eMlx5fFNoYc) particularly helpful, and [Sebastian Raschka's Ahead of AI](https://magazine.sebastianraschka.com/) is a great resource for architecture breakdowns (including the DeepSeek diagram above).
