---
layout: post
title:  "Causal Self-Attention in Transformers"
description: "How causal self-attention works in transformers: queries, keys and values, scaled dot-product attention, the causal mask, and multi-head attention."
date:   2026-12-26
categories: [ai]
series: "Attention Mechanism"
part: 1
mathjax: true
redirect_from:
  - /artificial_intelligence/2026/12/26/attention-1.html
---
## Table of Contents
This is a multi-part series on Attention Mechanism, based on my own study-notes. To navigate to any other part within this series, click on the corresponding link below.
 - [Part 1: Causal Self-Attention](/ai/causal-self-attention/)
 - [Part 2: KV Cache](/ai/kv-cache/)

## Part 1: Causal Self-Attention
Causal Self-attention allows each token to look at other tokens preceding it and mix information from them into the current token. This mechanism is a fundamental building block of Large Language Models (LLMs).

Self-Attention uses three different learned embeddings per token:
 - **Query**: This is the token embedding to know how similar is the current token to other tokens preceding this token.
 - **Key**: Similar to the query token embedding. To compute the similarity of token-1 and token-2, we use the dot product of token-1's query embedding and token-2's key embedding.
 - **Value**: The token embedding of what to contribute towards other similar tokens.

Given token-$i$, it's similarity to other tokens, preceding it, is computed as:

$$
\begin{align*}
s_{ij} &= q_i \cdot k_j
\end{align*}
$$

The similarity score is turned into a normalized probability using softmax:

$$
\begin{align*}
a_{ij} &= \frac{e^{s_{ij}}}{\sum_{r=1}^{i} e^{s_{ir}}}
\end{align*}
$$

The token embedding $o_i$ of token-$i$ is computed as:

$$
\begin{align*}
o_i &= \sum_{j=1}^{i} a_{ij} v_j 
\end{align*}
$$

There is one small correction to this above equations. For a token embedding of dimension $d$, let us assume that each dimension of the embedding has values independently sampled from normal distribution: $\mathcal{N}(0,1)$. When two such embedding vectors go through a dot product, the individual scalar multiplications are still mean $0$ and variance $1$. With $d$ summations, the resulting dot product is approximately $\mathcal{N}(0,d)$. Thus, using a larger dimension of embeddings, gives a higher variance of the similarity score. The larger values coming from higher variance can saturate the softmax. To normalize the variance of the dot product to 1, we divide by $\sqrt{d}$:

$$
\begin{align*}
s_{ij} &= \frac{q_i \cdot k_j}{\sqrt{d}} \\
a_{ij} &= \frac{e^{s_{ij}}}{\sum_{r=1}^{i} e^{s_{ir}}} \\
o_i &= \sum_{j=1}^{i} a_{ij} v_j 
\end{align*}
$$

### Matrix Version
We now take the scalar version of attention defintions to a matrix version to be able to compute the token embeddings of multiple tokens all at once.

Let us assume we have embeddings of input tokens of $N$ tokens stacked as $N$ $d-$dimensional row vectors. For the first layer, this could be learned dense token embeddings obtained through an embedding lookup. For other layers, this could be token embeddings from the previous layer. Let us call this matrix, $X \in \mathbb{R}^{N \times d}$.  

To get the query, key and value vectors for the tokens, we use 
three different learned projections of each token's hidden representation:

$$
\begin{align*}
Q &= XW_Q \\
K &= XW_K \\
V &= XW_V
\end{align*}
$$

Each of $Q$, $K$, $V$, are matrices consisting of row vectors of token embeddings stacked up in $N \times d$ dimension. To compute the similarity scores, we use:

$$\frac{QK^T}{\sqrt{d}} \in \mathbb{R}^{N \times N}$$

The ${ij}^{th}$ entry of this matrix consists of $q_i \cdot k_j$. But we only need these entries for $j \leq i$. The other entries can be set to $-\infty$, since the softmax would turn $-\infty$ to probability $0$. This is done using a causal mask matrix $M$ that has $M_{ij} = 0$ for $j \leq i$ and $M_{ij} = -\infty$ for $j > i$. Hence, the full output is:

$$O = \text{softmax} \left ( \frac{QK^T}{\sqrt{d}} + M \right )V$$

The softmax operator normalizes each row vector to sum upto $1$.

## Multi-Head Attention

We often would like the model to learn multiple aspects about the same token. Each of these can have their own attention patterns. Compressing all these into a single attention head can be difficult to achieve. For this purpose, we use multiple independent copies of attention mechanism per token:

$$O_h = \text{softmax} \left ( \frac{Q_hK_h^T}{\sqrt{d}} + M \right )V_h$$

Each of these is called an attention head, with its own query, key and value matrices. They all operate in parallel and are trained jointly.

The attention outputs per head are all concatenated and then projected into a single token embedding.

$$O = [O_1 O_2 \ldots O_H] W_O$$

$W_O$ mixes information across heads for the same token. It never mixes across tokens.


### Reference
 - [Attention Is All You Need (2017)](https://arxiv.org/abs/1706.03762): The original Transformer paper. It introduced the Transformer architecture, using causal self-attention mechanism described here and demonstrated that attention-based architectures could replace recurrent neural networks (RNNs) for sequence-to-sequence tasks such as language translation.


**Continue Reading: [Part 2: KV Cache](/ai/kv-cache/)**
