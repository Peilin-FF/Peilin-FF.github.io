---
title: "A Bitter Lesson in Step-Level RL"
excerpt: "A teacher's value says how good a state is for an ideal agent. Step-level credit has to say how good it is for yours."
date: 2026-12-11
topic: agents
tags: [Reinforcement learning, Credit assignment, Value functions]
math: true
---

GRPO credits whole trajectories. On long-horizon tasks most sampled trajectories fail, so most of that signal is zero. Step-level RL samples a group of branches at one state and credits each step instead. That needs a value for the state each branch reaches. I had a teacher that computes this value exactly. It turned out to be the wrong number.

## The setup

At history $$h$$, the policy samples $$K$$ branches: a thought, a belief about the hidden state, and an action. Branch $$k$$ earns $$r_k$$ (success times the turn cost if it answers correctly, 0 otherwise) and reaches $$h'_k$$:

$$
G_k = r_k + V(h'_k), \qquad A_k = G_k - \frac{1}{K}\sum_{j=1}^{K} G_j
$$

In our environments the hidden state has an exact posterior, so a teacher with a short lookahead computes $$V^*(h')$$ for free. It is dense and almost noise-free. Potential-based shaping (Ng et al., 1999) even says it cannot change which policy is optimal.

But shaping is safe only when you sum the whole episode. Step-level credit stops after one step and lets $$V^*(h'_k)$$ stand in for everything that follows. That stand-in assumes two things:

1. *Perfect reading*: the agent extracts everything the observation contains.
2. *Optimal continuation*: from $$h'$$ onward, the rest of the play is optimal.

So $$V^*(h')$$ answers "how good is this state for an ideal agent?". It is **world-relative**. The **realized return** lets the current policy play on from $$h'_k$$ and scores what it actually earns. It is **model-relative**. The advantage is right for your model only where the two agree.

## Where they disagree

**Tabletop blocks.** A look branch reveals an image that shows the answer. The posterior collapses, so $$V^*(h')$$ is high. But our 4B vision-language model reads the blocks at chance; on these turns its belief stayed open or wider than the evidence 52% of the time. With $$V^*$$ as the critic, the look branch gets a large positive advantage, and the agent learns "look, then guess". The credit pays for a reading the model cannot do.

**Sokoban.** The same failure through the second assumption. $$V^*$$ assumes optimal pushing once the information arrives, but the model may not be able to use it. Often it could not even state it: at 24 of 32 states, none of its 32 samples matched the teacher's belief.

**MiniGrid.** In an earlier version, the teacher's step score was the whole reward. The teacher prizes information that an ideal agent would use, so the agent learned to seek it: looks rose from 0.81 to 6.0, and success fell from 0.50 to 0.19.

## The trade-off

<div class="note-table text" markdown="1">

| | teacher's $$V^*(h')$$ | realized continuation |
|---|---|---|
| cost | none, already computed | the remaining turns of the episode |
| noise | low | high: one outcome per continuation |
| bias | toward an ideal agent | none for this model |
| right when | the model can read and play on | reading or downstream play is the limit |

</div>

## Others have hit this

**Process rewards.** PAV ([Setlur et al., 2024](https://arxiv.org/abs/2410.08146)) scores a step by the progress it makes under a *prover* policy. A prover that is too capable "can succeed from any step", so its advantages stop telling good steps from bad ones. Their fix keeps the policy's own value and adds the prover's advantage on top, $$Q^\pi + \alpha A^\mu$$, rather than replacing one with the other. [Qiao et al. (2026)](https://arxiv.org/abs/2610.23223) name the bias directly: when a reward is estimated under one policy and used by another, it is systematically overestimated.

**Privileged critics.** [Baisero and Amato (2022)](https://arxiv.org/abs/2105.11674) show when a critic may use the hidden state $$s$$: it must value the student's own policy and condition on its history, $$V^\pi(h) = \mathbb{E}_{s \mid h}\big[V^\pi(h, s)\big]$$. The hidden state is allowed; an ideal continuation is not. That is exactly the part of $$V^*$$ that breaks.

**Privileged teachers.** LEAP ([Choudhury and Sodhi, 2024](https://arxiv.org/abs/2410.05434)) varies how much an LLM teacher knows. Student success first rises, then drops sharply at the most privileged teacher: "it's more important to be realizable than to provide optimal yet unrealizable corrections."

Our teacher fails a little differently from PAV's prover. It does not go flat; it is confidently wrong wherever the policy lacks an ability. The root is the same in all of these: progress measured under an agent that is not the one being trained.

## What I'm changing

- Use $$V^*$$ by default. It is free and dense.
- Audit it. On a small random share of states in each update, also run the continuation. If $$V^*(h') - G(h')$$ is systematically positive for a task, the teacher misleads there.
- Where reading is the known limit, as on the tabletop tasks, use the realized return from the start.
- In between, continue for $$n$$ turns, then bootstrap with $$V^*$$. $$n = 0$$ is the teacher; running to the end is the realized return.
- Or follow PAV: keep the realized return as the base and add the teacher's centred advantage as a bonus, $$A_k = \hat{A}(G)_k + \alpha\, \hat{A}(V^*)_k$$.
- Or make the teacher student-aware. It already averages over the hidden state, like the hallucinating oracle of [Choudhury et al. (2017)](https://arxiv.org/abs/1705.07834). It should also average over the model's reading errors and run its lookahead with the model's own policy. [A2D](https://arxiv.org/abs/2012.15566) goes further and trains the expert for the student's return.

Every one of these is centred inside the group in the same way, so the rest of the update does not change.

## The lesson

The tempting signal was the one built from the most knowledge: an exact posterior, optimal play, no variance. That is what made it wrong. A value is a statement about an agent, not only about the world, and step-level credit has to be about the agent being trained.

The honest critic has a limit too. It stops paying for a look the model cannot read, but it does not teach the model to read. Raising that floor needs a signal aimed at perception itself. PTD-PO ([Xiang et al., 2026](https://arxiv.org/abs/2606.07000)) is one lead: a privileged tutor hints where to look and what to ignore, without giving the answer. That is the next question.
