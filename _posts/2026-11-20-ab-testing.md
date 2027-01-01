---
layout: post
title:  "A/B Testing: Statistical Significance and Power"
description: "A first-principles guide to A/B testing: null hypothesis, significance, statistical power, sample size from minimum detectable effect, and avoiding p-hacking."
date:   2026-11-20
categories: [ai]
mathjax: true
redirect_from:
  - /articial_intelligence/2026/11/20/hypothesis-testing.html
  - /artificial_intelligence/2026/11/20/hypothesis-testing.html
---

These are my notes on A/B Testing, also called Hypothesis Testing in Statistics. It goes through what does it mean to test a hypothesis using data, what does the setup look like, what actually gets measured and what can potentially go wrong.

### Treatment vs Control
Suppose there is a treatment that generates metrics from distribution $X_A$ and a control that generates metrics from another distribution $X_B$.

The question to answer in hypothesis testing: Is $X_A$ different from $X_B$. Let us assume that the default (null) hypothesis is that they are the same distribution.

### Hypothesis Testing
We can get samples from both $X_A$ and $X_B$ and compute their respective sample means: $\overline X_A$ and $\overline X_B$. 

Consider the distribution of $\overline X_A - \overline X_B$. We know it is  $\mathcal N(0,\frac{\sigma^2}{n/2})$ if we have $n$ samples of $X_A$ and $n$ samples of $X_B$. Hence we know how far the observed value is from the mean. If the observed value is too extreme, we can reject the null hypothesis.

### Significance
What is the probability that we reject the null hypothesis wrongly? It is when we believe the treatment works when it really does not. This is called Type-I error. 

Any extreme value still has a probability of occurring when the null hypothesis is true. More extreme values are less likely. In hypothesis testing, we set a predefined threshold of such Type-I errors called $\alpha$. This threshold is called Statistical Significance. When the probability of observed extreme value, the p-value $\leq  \alpha$, we consider it statistically significant to reject the null hypothesis. By default, $\alpha=0.05$.

### Power
There is another type of error that is possible. What if we did not reject the null hypothesis when we should have rejected it? It is when the treatment actually works, but we just did not have enough evidence. This is called Type-II error.

The probability threshold of Type-II error is set by $\beta$, with a default of $\beta=0.2$. This means we should be able to identify a good treatment $80\%$ of the time. This fraction is called Statistical Power.

### Sample Size
How many samples do we need to be sure that we can reject the null hypothesis when the treatment is actually effective? 

Intuitively, we would need lot more samples when the treatment is only slightly better than control. Let us assume that $\mu_A  = \mu_B + \Delta$. Then $\overline X_A - \overline X_B$ would be from $\mathcal N(\Delta, \frac{\sigma^2}{n/2})$ instead of being from $\mathcal N(0, \frac{\sigma^2}{n/2})$ as we would have assumed under the null hypothesis. 

The p-value for rejection would be when we observe the sample mean difference is above or beyond $z_{1-\alpha}$ (for a one-sided test). If we know that we did not have enough evidence to reject the null hypothesis, the observed value $D$ lies in the region: 

$$\frac{D}{\sigma / \sqrt\frac{n}{2}} \leq z_{1-\alpha}$$

However, if the alternate hypothesis were true, instead of the null hypothesis, the underlying distribution becomes $\mathcal N(\Delta, \frac{\sigma^2}{n/2})$. The probability of not being able to reject the null hypothesis is supposed to be $\beta$:

$$P(\frac{D}{\sigma/ \sqrt\frac{n}{2}} \leq z_{1-\alpha}) = \beta$$

$$P(\frac{D - \Delta}{\sigma/ \sqrt\frac{n}{2}} \leq z_{1-\alpha} - \frac{\Delta}{\sigma/ \sqrt\frac{n}{2}}) = \beta$$

$$z_{1-\alpha} - \frac{\Delta}{\sigma/ \sqrt\frac{n}{2}}  = z_\beta$$

$$z_{1-\alpha} - z_\beta  =  \frac{\Delta}{\sigma/ \sqrt\frac{n}{2}}$$

We know that: $-z_\beta = z_{1-\beta}$. Applying this to the above gives:

$$z_{1-\alpha} + z_{1-\beta} =  \frac{\Delta}{\sigma/ \sqrt\frac{n}{2}}$$

$$n = 2  (\frac{z_{1-\alpha} + z_{1-\beta}}{\Delta/\sigma})^2 $$

We note that we need higher $n$ if we need lower $\beta$. Similarly, we need a higher $n$ if $\Delta$ is smaller. 

### Minimum Detectable Effect
In design of any hypothesis testing, we assume that $\Delta$ has a lower bound, the Minimum Detectable Effect. Given the Minimum Detectable Effect and the Statistical Power $1 - \beta$, we can then arrive at the minimum sample size $n$ required for the experiment.

### p-Hacking
**Early Stopping:** When we don't use up the sample size decided by the above process, there is a risk of running the experiment till p-value dips below $0.05$ for the first time. If we stop the experiment at this point, we might have got lucky with few samples that indeed react better to the treatment. We might have stopped the experiment too early before we see other samples that don't react as favorably to the treatment. This is one of the classic ways for p-hacking.

**Slicing Data Post-Hoc:** Another way in which p-hacking happens is after running the experiment, we can identify a subgroup on which p-value is below $0.05$. But this might have very less support for evidence and needs re-running the experiment with an updated hypothesis with enough samples.

**Selective reporting:** The most common way of doing p-hacking (not connected to statistical power) is to run multiple independent experiments. If $20$ independent experiments are run, at least one of them would cross p-value of $0.05$. But, if we run the experiment several times, a different hypothesis would come up every time as significant.

For best practice, the hypothesis has to be decided before the experiment. The number of samples have to be decided beforehand from MDE and power. If these choices are changed after the experiment, the statistical significance of the results cannot be trusted.
