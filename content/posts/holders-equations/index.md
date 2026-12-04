---
title: "The Holders' Equations"
date: 2026-12-04T13:32:00+01:00
draft: false
author: "Hamed Ghasemzadeh"
description: "Nine postulates about Bitcoin holders, the laws that follow from them, and what they predict, down to the end game."
tags: ["bitcoin", "money", "markets", "economics"]
categories: ["Essays"]
slug: "the-holders-equations"
math: true
---

In [The Holders Are the Measure](/posts/the-holders-are-the-measure/) I argued that Bitcoin's price is a reading of its holders, not a measure of intrinsic value. This post turns that argument into a model.

The method is borrowed from physics. Einstein did not guess the equations of general relativity. He fixed a few principles and asked which equations they allow. I do the same here: state the postulates, let them remove possibilities one by one, and see what is left.

This is an argument, not financial advice. The model has not yet been tested against data.

## The postulates

1. **Holders are the measure.** The network's value depends only on the state of its holders. There is no outside anchor.
2. **Fixed supply.** Coins are conserved. They only move between holders.
3. **Voluntary trade.** Coins move from lower to higher valuation.
4. **Wealth is complex.** The real part is power in use, the imaginary part is power in reserve. A coin's life shows only when it moves. Coins that never move contribute nothing.
5. **Wealth is not the goal.** Holders take on challenges. The surplus goes to Bitcoin, its only destination.
6. **Scale invariance.** The same law holds for one holder and for any group of holders. Neither the number of coins nor the unit of time matters.
7. **Valuation follows freedom.** A holder's valuation rises with their freedom.
8. **Neutrality.** Wealth has two components, real and imaginary. Neither is favored over the other.
9. **No trade-off.** Obstacles and opportunities are one thing. Tackling an obstacle is an opportunity, and removing one frees capacity for the next. I call them all *challenges*.

One method rule sits beside them: use the simplest form the postulates allow.

## Who counts

A coin's owner becomes visible only when the coin moves. So the model counts only *revealed* holders: those whose coins have moved since some time $t_n$, and who still hold some.

$$
R(t) = \{\, n : t_n \le t,\ s_n > 0 \,\}, \qquad s_n = \frac{c_n}{S}
$$

Here $c_n$ is holder $n$'s coins and $S$ is the fixed supply. Coins that never move are unclaimed. They have no share, no wealth and no reward. We never need to know whether they are lost or patient. If they ever move, their owner enters as a new holder, and only from then on.

## Wealth

Postulate 9 says every challenge you take on builds you up. So the real part of wealth is not spending. It is **capacity** $K_n$: skills, health, tools, businesses, what you can do. The imaginary part is **reserve** $R_n = M s_n$, the value of your bitcoin.

$$
w_n = K_n + i\,R_n
$$

By neutrality, the size of wealth is what counts:

$$
|w_n| = \sqrt{K_n^2 + R_n^2}
$$

## Why complex numbers

Calling wealth "complex" could be a metaphor. It is not. The postulates leave no other choice.

Wealth does two things. It **grows**, and it **converts**: selling bitcoin to build capacity turns reserve into use, and saving surplus into bitcoin turns use into reserve. A pure conversion, with nothing gained or lost, changes the direction of wealth but not its size. Growth changes its size. Whatever number system represents wealth must do both, and the postulates set four conditions on it.

- **C1. Two components (P4).** Wealth is a pair of real numbers: use and reserve.
- **C2. Operations compose (P5).** Growth and conversion act on wealth through a multiplication that distributes over addition and has a "do nothing" element. Ordinary real numbers, pure growth, are included.
- **C3. Neutrality (P8).** The size of wealth counts both parts positively and equally, and pure conversion leaves it unchanged.
- **C4. Nothing is destroyed by conversion (P2).** No nonzero operation can wipe out nonzero wealth.

**There are only three candidates.** Any two-dimensional number system over the reals has a basis $1$ and one extra unit $j$. Its square must be in the system, so $j^2 = a + bj$. Shifting to $e = j - b/2$ gives

$$
e^2 = a + \frac{b^2}{4},
$$

a real number. Rescaling $e$ leaves exactly three cases: $e^2 = 0$, $e^2 = +1$ or $e^2 = -1$.

**Dual numbers, $e^2 = 0$.** Any size that respects multiplication sees only the first part, so the reserve is invisible. That breaks neutrality. Converting twice gives $e \cdot e = 0$: reserve vanishes. That breaks conservation.

**Split-complex numbers, $e^2 = +1$.** The size becomes $x^2 - y^2$, so reserve counts against you. A holder with equal capacity and reserve would have size zero. Nonzero operations can also annihilate wealth: $(1+e)(1-e) = 0$. Both neutrality and conservation fail.

**Complex numbers, $e^2 = -1$.** The size is $x^2 + y^2$, positive and symmetric in both parts. Size multiplies, $|zw| = |z|\,|w|$, so growth composes. An operation of size one only rotates, which is pure conversion with nothing created or lost. Only multiplying by zero destroys anything.

So, given these four conditions, **the complex numbers are the only system that works.** This is a special case of a classical theorem of Frobenius: they are the only two-dimensional number system with no zero divisors.

The multiplication has a plain meaning. Multiplying by $r e^{i\varphi}$ scales by $r$ (growth) and rotates by $\varphi$ (conversion), so one complex number carries both. Multiplying by $i$ is the ninety-degree conversion. Use becomes reserve, $i \cdot K = iK$. Reserve becomes use, $i \cdot iR = -R$: drawing on reserve shows up on the real side as a cost, before a challenge's return turns it into lasting capacity.

What the multiplication does not mean is just as clear. Multiplying two holders' wealth together, $w_1 w_2$, has no meaning. Multiplication acts on wealth through operations like returns and conversions. It does not combine two fortunes. Electrical engineers use complex numbers the same way for alternating current, with real power and reactive power.

The argument can be challenged at C2. Someone could deny that growth and conversion act through a multiplication, and represent wealth as a plain pair with a rotation rule. But that rotation rule is exactly multiplication by $e^{i\varphi}$, so the complex numbers return as the operators, even if not as the wealth itself.

A coin that never moves neither grows nor rotates. It has nothing to multiply. In this algebra, life is change in size or direction, and the unmoving coin has neither.

## Challenges, load and freedom

Write $L_n$ for the **load**: the value of the challenges holder $n$ takes on per turnover. Part of it is what life brings regardless, $\ell_n$. Part grows with you, because larger wealth lets you take on larger challenges.

$$
L_n = \ell_n + \lambda_n\,|w_n|
$$

**Freedom** is the size of your wealth measured in units of your load:

$$
\Phi_n = \frac{|w_n|}{L_n}
$$

Capacity and reserve count equally. Only the load counts against you. A holder who takes on no challenges at all has unbounded freedom and, as we will see, no influence on value.

For a reserve-heavy holder, freedom is roughly share divided by load: **coins per burden**. A holder with 0.5 BTC and a load of \$10,000 per turnover has half the coins per burden of a holder with the same coins and a load of \$5,000. The second holder is stronger. The same coins sit under half the pressure.

Coins per burden behaves like mass. It is inertia: a heavy holder is hard to push into a forced sale. And it attracts: coins flow from light hands to heavy ones. The total supply of coins is conserved, as mass is.

## Bitcoin's clock

The *turnover time* $T$ is how long it takes for ownership changes to add up to the whole supply. Write $F$ for the money value of all ownership changes per unit of time. Then

$$
T = \frac{M}{F}
$$

If value doubles while trading in money terms stays the same, coins change hands half as fast. Bitcoin's clock comes from the holders' own trading, so it needs no outside clock. I count time in turnovers:

$$
d\tau = \frac{dt}{T}
$$

## The law of motion

Every challenge pays on both sides at once. It builds capacity at rate $\eta_n$, and it brings surplus into Bitcoin at rate $\kappa_n - 1$, where $\kappa_n$ is what your engagement earns back per unit spent. Together they form a single **complex return**:

$$
\rho_n = \eta_n + i\,(\kappa_n - 1)
$$

The law of motion is one complex equation:

$$
\frac{dw_n}{d\tau} = \rho_n\,L_n + i\,s_n\,\frac{dM}{d\tau}, \qquad \sum_{n \in R} (\kappa_n - 1)\,L_n = 0
$$

The first term is what your challenges do for you. The second is the market's shared effect on everyone's reserve. The conservation sum is postulate 2: ownership is zero-sum, so one holder's gain in share is another's loss.

Because the load grows with $|w_n|$, growth compounds. What you keep lets you take on more, and what you take on adds to what you keep.

## The core exists

My earlier article described a central cohort of holders who absorb power through Bitcoin. Does the model predict that such a group exists, or only describe it if it does? The answer is close to the first.

Call a holder **effective** if, turnover after turnover, they bring surplus to Bitcoin and grow through their challenges: $\kappa_n > 1$, $\eta_n > 0$ and $\lambda_n > 0$. The **core** is the set of effective holders.

**Surplus must exist.** The conservation sum says total surplus equals total deficit. If any holder sells because their challenges cost more than they return, someone else must be buying with surplus. Only if every holder had exactly $\kappa = 1$ would nobody trade. Bitcoin trades, so at every moment there are surplus-bringers.

**A core is possible.** For an effective, reserve-heavy holder, share grows at roughly $(\kappa_n - 1)\lambda_n$ per turnover, and it compounds. Their load has two parts: what life brings, $\ell_n$, and what they choose because of their size, $\lambda_n |w_n|$. The two are equal at

$$
|w_h| = \frac{\ell_n}{\lambda_n}
$$

Below this horizon, life's baseline dominates and shocks can force a sale. Above it, chosen challenges dominate, growth sustains itself, and ordinary shocks can no longer force anything.

**Nothing in the model stops it.** Conservation limits how large a core can grow, not whether it forms. Absorption slows as value rises, but share growth never turns negative. The feedback between value and freedom is braked by Bitcoin's own clock, as shown later, which limits the feedback, not the core. Death, inheritance and shocks remove members, not the role.

**One is enough.** By scale invariance, the same law holds for one holder as for a group. A single effective holder is a core. Among millions of holders it takes only one, anywhere, to sustain surplus over time.

Even a small surplus will do. What matters is its sign, not its size. A 1% surplus that persists keeps a holder's share growing in booms and crashes alike. It grows slowly, perhaps half a percent per turnover, but it never stops. A large surplus that comes and goes does less, because one deficit period can push a holder back below the horizon.

Together this gives the claim the rest of this article rests on:

> **A core exists unless effectiveness persists in no one.**

To deny it, one would have to claim that among all of Bitcoin's holders, not one sustains surplus over time. So from here on I take the core as existing, and as growing.

Two limits remain. The core is a role, not a membership list: individuals enter and leave. And the model says nothing about events outside its postulates, such as confiscation, bans or a failure of the protocol.

Whether one person's example spreads, whether others copy what visibly works, is outside the model. If it happens, it changes others' $\kappa$, $\eta$ and $\lambda$, and the collective effects described below follow from the laws.

## The law of measure

The price cancels out of the law of motion, so flows alone cannot set the value. Something else must. The postulates choose it step by step.

1. **Only holders matter (P1).** $M$ is a function of the holders' state.
2. **Neutrality (P8).** Each holder may enter only through the size of their wealth, $|w_n|$.
3. **Units do not matter (P6).** Wealth must be compared with something of the same unit. That something is the load, so each holder enters through their freedom $\Phi_n$.
4. **Valuation follows freedom (P7).** $M$ rises with freedom.
5. **Aggregation without a preferred scale (P6).** The holders' freedoms must be combined into one number in a way that has no built-in scale. A classical result says the only averages with that property are *power means*.
6. **Trade happens at the margin (P3).** Coins are sold by those who value them least, the least free. So the average must weight weakness: the exponent is negative, $-q$ with $q > 0$.
7. **No preferred scale in the response (P6).** Doubling effective freedom must multiply value by the same factor wherever it starts. The only such functions are power laws, with exponent $\beta$.

What is left:

$$
M = V_0 \left[ \sum_{n \in R} s_n\,\Phi_n^{-q} \right]^{-\beta/q}
$$

Every revealed holder counts, in proportion to their share. The weak count most, because a small freedom raised to a negative power is a large number. Moving coins from weak to strong hands lowers the sum and raises the value.

Two constants are left open. $V_0$ sets the unit of account. $\beta$ is how strongly value responds to freedom, and $q$ is how strongly the weak dominate. They have to be measured, like $G$ in gravity.

**Time does not appear.** Value depends only on who holds what and how free they are. The calendar is not in the formula, and postulate 6 forbids it. Time enters only through the law of motion, as holders' states change, and through Bitcoin's own clock, which the holders set. If holders' states stopped changing, value would stand still however many years passed.

**Every trade lifts value.** By postulates 3 and 7, every coin sold moves from a less free holder to a freer one, which always lowers the weighted sum. The change in value therefore has two parts: a trade part, which is never negative, and a freedom part, as holders grow stronger or weaker, which can go either way. The core keeps the trade part running. Whether value rises overall depends on whether it beats the shocks that weaken holders.

## The clock brake

Value appears inside the weak holders' freedom, through their reserve. That is the feedback loop: higher value, freer holders, higher value. But value also appears in the clock.

For a reserve-heavy holder,

$$
\Phi_n \approx \frac{M s_n}{C_n\,p\,T} = \frac{s_n\,F}{C_n\,p},
$$

where $C_n p$ is the money value of their challenges per unit of time. **$M$ cancels.** If trading volume does not grow with value, a higher value slows the clock exactly enough to offset its own boost to freedom. The feedback disappears.

In general, trading volume grows partly with value. Write $F \propto M^{\varepsilon}$. Then freedom grows as $M^{\varepsilon}$, and solving the law of measure gives the effective response

$$
\gamma = \frac{\beta}{1 - \varepsilon\beta}, \qquad M \propto x^{\gamma}
$$

where $x$ is the weak holders' coins per burden.

- $\varepsilon = 1$: trading grows fully with value, the coin clock stays constant, and the feedback is full, $\gamma = \beta/(1-\beta)$.
- $\varepsilon = 0$: trading does not grow with value. The brake is complete. $\gamma = \beta$, no feedback.
- In between: partial feedback. The loop is stable only if $\varepsilon\beta < 1$.

$\varepsilon$ is the easiest new number to measure: how strongly on-chain trading volume in dollars rises with network value.

The brake also explains how the core's growth limits itself. As coins concentrate in a core that rarely trades, $\varepsilon$ falls, the brake tightens, growth slows, and entry becomes relatively cheaper, which brings in new holders.

## Special cases

### How much the weak dominate: q

- $q \to \infty$: only the weakest holder matters. $M = V_0\,(\min_n \Phi_n)^\beta$. The network is worth what its weakest seller can carry.
- $q$ around 2 to 5: the weak dominate, but the next weakest also count.
- $q = 1$: a share-weighted harmonic mean. Everyone counts, the weak more.
- $q \to 0$: a geometric mean. Weak and strong count evenly. This would contradict postulate 3.

### Where the weakest holders' wealth lies

- **Mostly capacity.** Freedom is roughly $K/L$. Value follows the real economy: productivity, health, efficiency. There is no feedback, because $M$ does not appear in their freedom.
- **Mostly reserve.** Freedom contains $M$, so value can feed back on itself, as strongly as the clock brake allows.

### The strength of the feedback

- $\varepsilon\beta < 1$: the loop settles. $M$ is finite at every moment. It has no ceiling as long as the weak keep getting stronger.
- $\varepsilon\beta \to 1$: critical. Small changes in the weak holders' strength cause enormous swings.
- $\varepsilon\beta \ge 1$: no stable level. The model would be missing a brake that real markets have.

The feedback is an amplifier, not an engine. The weak getting stronger is what drives growth. The amplifier sets how much value each bit of strengthening produces, in both directions.

### Graves

Coins that never move are outside the sum. They do not raise $M$, they are never credited with it, and they have no freedom to grow. Nothing in the model rewards them.

## Who is rewarded

The core is guaranteed a reward.

- **Ownership, always.** Its members' share grows at every moment, in booms and crashes alike.
- **The form switches with the market.** Share grows at a rate proportional to $1/M$. When value is high, the reward shows up as reserve. When value is low, the same surplus buys much more ownership.
- **Value, over any cycle.** Over any period where $M$ ends at least where it started, their reserve is strictly larger.
- **Real gains.** Their capacity grows with every challenge.

Everyone else is free to choose, and becomes relatively weaker. Holders with no surplus keep a flat share. Holders with a deficit lose share. Those who hold no bitcoin fall behind as every rise in $M$ makes entry more expensive. Ownership is zero-sum, even though products keep improving for everyone.

## What you can see

The reserve is only half the picture. The real side shows up in ordinary life:

- **Less time** to clear the same challenges: $t_n = T / \Phi_n$.
- **More purchasing power:** $B_n = |w_n| / p$, where $p$ is the price of goods.
- **Greater efficiency:** a higher return $\kappa_n$ on what you do.
- **Better health:** health problems are challenges, and tackling them builds capacity.

Cutting consumption that returns nothing raises coins per burden at no cost. Cutting challenges that pay raises coins per burden today but slows growth tomorrow. The model's advice is not to consume less, but to stop spending on what does not come back.

## The weak can grow

Being weak is a position, not a fate. Write $\theta_n$ for the angle of a holder's wealth: near zero if it is mostly capacity, near ninety degrees if it is mostly reserve. The size of wealth grows according to how well the complex return lines up with that direction:

$$
\frac{d|w_n|}{d\tau} = L_n\,\operatorname{Re}\!\big(\rho_n\,e^{-i\theta_n}\big) + s_n \sin\theta_n\,\frac{dM}{d\tau}
$$

Freedom rises whenever size grows. A weak holder becomes stronger in four ways:

- **By bringing surplus.** The law of motion cares how effective you are, not how weak. A weak holder with $\kappa > 1$ gains share like anyone in the core.
- **By building capacity, even with a deficit.** Every challenge builds capacity. A capacity-heavy weak holder can grow in size while losing share. A deficit costs ownership, not necessarily strength.
- **By the rising tide.** When value rises, every reserve grows. Reserve-heavy weak holders are lifted most.
- **By better products.** The same challenges cost less, so loads shrink relative to wealth.

Growth also gets easier with size, because the baseline load $\ell_n$ weighs less and less. Freedom rises toward $1/\lambda_n$.

The weak who do not grow sell down and leave. The margin keeps being replaced. The network's long-run growth depends on this: value rises only while the weakest keep getting stronger.

## A black hole

The core behaves like a black hole. Coins flow in and almost never leave.

- **Inflow.** Surplus-bringers gain share at every moment.
- **No outflow.** Coins move only to higher valuations, and the core values them most. It almost never sells at the market price.
- **Self-reinforcing.** The load grows with wealth, so the bigger you are, the faster you grow.

The horizon $|w_h| = \ell_n / \lambda_n$ marks its edge. Holders who cross it while bringing surplus rarely fall back.

The black hole cannot swallow everything. Ownership is zero-sum. Its absorption slows as value rises, because each unit of surplus buys less share. It leaks through death, inheritance, large shocks and members who stop taking on challenges. It grows by recruitment, as outsiders cross the horizon themselves. And it is braked by its own clock.

## The core grows its own poor

What happens when the core owns almost everything?

**Every buyer needs a seller.** The conservation sum says total surplus that wants to buy coins must equal total deficit that has to sell them.

**At first, outsiders supply the coins.** While there are weak holders outside the core, their deficits feed the core's surplus. The core grows, the outside shrinks.

**Then the outside runs dry.** The core still produces surplus, and Bitcoin is its only destination. Demand stays. Outside supply disappears.

**Two things give way.** First, value rises sharply: with the outside weak gone, the remaining sellers are strong, and each unit of surplus buys less share. Second, some core members become sellers. The conservation sum must hold, so if outsiders cannot supply the deficits, insiders must, and they do. Their loads grow with their wealth, so they take on very large challenges: ventures, expansions, life events. Large challenges sometimes fail. Heirs do not always inherit the founder's effectiveness. Those members end up with $\kappa < 1$ and start to sell.

**A new weak layer forms inside the core.** These members are poor only relative to the rest of the core. In absolute terms they are far stronger than the old outside. But in the law of measure, the weak layer is what matters. It is now the margin, and it sets $M$.

**The ratchet restarts one level up.** Weak core members sell to strong ones, the weak layer is replaced, and value steps up again.

This is not a quirk. Scale invariance says the same law holds at every scale, so the model predicts nested cohorts: a core within the core within the core, each with its own margin. That nesting is exactly the structure that produces a power-law distribution of holdings.

## The core of the core

The nesting cannot go on forever. Each level needs a buyer and a seller, and there are only so many people. Following it to the bottom gives the model's most exotic predictions. They are also its most speculative.

1. **The depth is logarithmic.** If each level holds a fixed fraction of the level above, the number of levels grows like the logarithm of the number of holders. Millions of holders give a dozen or so levels. The bottom is a handful of people.
2. **Time slows near the center.** Deep cores trade rarely. As coins concentrate, Bitcoin's own clock slows down, an echo of time dilation near a black hole.
3. **The black hole brakes itself.** A slower clock offsets the feedback, as the clock brake shows. Deep concentration slows growth and makes entry relatively cheaper, which recruits outsiders and restarts the flow. Concentration limits itself. The model predicts a balanced distribution, not total capture. Of all the deep-core predictions, this one matters most.
4. **Value becomes granular at the bottom.** With only a few holders in the innermost core, each one's decisions move $M$ in visible steps instead of smoothly.
5. **The power law bends at the top.** Scale invariance cannot hold below a few people, so the straight line of the wealth distribution should curve at its very top. Physicists call this a finite-size effect. It is testable in the distribution of the largest holdings.
6. **The innermost core evaporates.** Deep-core members almost never sell, so their main exit is death and inheritance. The innermost core turns over on the scale of a human generation, a slow, steady leak. No dynasty stays at the center unless every heir keeps bringing surplus.
7. **The endgame freezes, if nothing new arrives.** With two holders left, each is the other's only counterparty. If neither needs to sell, trading stops. Perfect concentration kills the market, which is one more reason it cannot happen.
8. **The internal engine runs out.** Coins are zero-sum, so the weak can hold more coins per burden only by reshuffling shares, by having smaller burdens, or by more money flowing through the market. The ratchet only reshuffles. At the bottom of the nesting, where the remaining holders are few and similar, reshuffling has no direction left. What remains comes from outside the holders: the real world, described below.

## The treadmill is temporary

Could Bitcoin get stuck? Imagine each new generation entering with little cushion, becoming the weak layer, falling off the cliff in the next crash, and being replaced by another generation just as weak. Call it the **treadmill**.

1. A new generation enters and becomes the margin.
2. A shock pushes it off the cliff. It sells at the bottom.
3. The core absorbs its coins cheaply, because share growth is proportional to $1/M$.
4. The next generation enters, and the cycle repeats.

**The treadmill does not freeze value.** A newcomer with a budget $B$ buys a share $s = B/M$, so their reserve is $M s = B$, and their freedom is roughly $B/L$, their budget against their burden. $M$ cancels. Each generation's strength is set by real-world quantities, and on the treadmill, value grows only as fast as each new generation's budget against its burden: the pace of real income, amplified. Underneath, the core still grows. Every flush moves coins from the fallen generation into it, and each generation's losses are the core's gains.

**The treadmill ends itself.** Four effects decide its fate, and the first three are set off by the treadmill itself.

1. **Each flush brakes the next crash.** Every flush moves coins into a core that rarely trades. Trading slows relative to value, $\varepsilon$ falls, the clock brake tightens, and $\gamma$ shrinks. Smaller amplification means shallower crashes, and shallower crashes push fewer newcomers off the cliff.
2. **Newcomers matter less and less.** The core rarely sells, so the float available to new buyers shrinks every cycle, and each generation can buy only a smaller share. In the law of measure a holder's weight is share times weakness to the power $q$. Even if newcomers are as weak as before, their small share means their fall moves value less. The cliff gets lower.
3. **Newcomers arrive stronger.** A newcomer's strength is roughly budget against burden. As real incomes rise and products get cheaper, each generation starts further from the edge.
4. **Leverage can keep the treadmill running.** Borrowing raises a newcomer's burden without raising their real strength, and puts them back at the edge whatever their budget. Financial products that make it easy to buy bitcoin with debt can sustain the treadmill longer than the first three effects would allow.

Together: the treadmill concentrates coins, which slows the clock, which shrinks the crashes. Newcomers then hold smaller, safer positions and enter stronger, so more of them survive. Survivors who bring surplus cross the horizon, and the treadmill turns into the ratchet. **The treadmill is temporary unless newcomers are systematically over-leveraged.**

**Telling the regimes apart.** Cycle lows rise in both. On the treadmill, they rise only at the pace of real income. On the ratchet, they rise faster, because newcomers survive and the margin truly strengthens. The rate at which lows rise tells which regime Bitcoin is in.

## The end game: money is time

Money is a claim on human time: what people can do in their productive lives, multiplied by how productive that time is. The money that flows through the market grows with the number of living people and with their productivity:

$$
F \propto N \cdot A
$$

where $N$ is the number of people and $A$ is what an hour of human time achieves.

**New money is new birth.** Every generation arrives holding no bitcoin, which makes it weak by definition: a fresh outer layer for the ratchet to sort. Death removes holders, and for the innermost core it is the main exit, through heirs. Births supply newcomers at the edge, deaths release coins from the center. The difference between them is an engine of newcomers that never stops while humanity grows. So the ratchet never reaches the bottom. The sawtooth continues as long as people are born.

**The very long run.** As concentration rises, trading slows relative to value, $\varepsilon$ falls toward zero, and the amplification $\gamma$ falls toward $\beta$. The weak can then grow stronger only as burdens shrink and money flows in, which is to say as humanity adds productive time. Bitcoin's very long-run growth becomes

$$
g_M \;\to\; \beta\,\big(g_A + b - d\big)
$$

**productivity growth plus the birth rate minus the death rate, amplified by β.** Bitcoin's very long-run growth is tied to how fast humanity adds productive time.

This makes the end game demographic. Societies with more newcomers feed the ratchet. Ageing ones starve it. As world population growth slows, and eventually flattens or turns negative, as current projections suggest for later this century, that part of the engine shuts off, and long-run growth should fall toward $\beta$ times productivity growth alone. With $\beta$ around one and real growth of a few percent, that is single digits per year, not 38%.

If money is time, the natural unit of account $V_0$ is human time. Network value $M$ then measures how much human time Bitcoin's holders command. Its value has no outside anchor at any moment, but in the very long run its growth does: the growth of human productive time.

> **So the full end game is a steady state fed by births and drained by deaths, with value growing at the pace of human productive time.**

**Sharper end-game predictions.** Each comes with a way to be proven wrong.

1. **Cycle lows rise and drawdowns shrink.** After each flush the margin is stronger, so every cycle's bottom should be higher than the last. As concentration grows and the clock brake tightens, each crash should be shallower. *Proven wrong if* a cycle low falls below the previous one, or drawdowns grow. Bitcoin's major drawdowns have shrunk from over 90% in its early years to under 80% recently, which is consistent but not proof.
2. **Holdings settle on Zipf's law, exponent one.** Shares are conserved, growth is proportional to size, and holders enter at the edge and leave at the center. Those conditions are known to produce Zipf's law: the second-largest revealed holder holds about half of the largest, the tenth about a tenth. *Proven wrong if* the distribution of revealed holdings settles on an exponent clearly different from one. A bend at the very top is expected.
3. **Growth converges to amplified real growth.** *Proven wrong if* Bitcoin's growth rate stays far above $\beta\,(g_A + b - d)$ indefinitely, with no fall in volatility.
4. **Velocity falls, then levels off.** Turnover time lengthens as coins concentrate, then stabilizes at the Zipf steady state. *Proven wrong if* on-chain velocity rises steadily while concentration grows.
5. **Volatility converges toward that of real assets, amplified by β.** In the end game, swings come only from real-economy shocks.

The first two need no hidden variables, only price history and on-chain holdings. They can be checked now.

## When an issued asset becomes the store of value

Suppose something with an issuer takes Bitcoin's role: a national currency, a stablecoin, a company's token, a copy of Bitcoin with a foundation behind it. People save their surplus in it, as postulate 5 describes. What does the model say awaits them?

An issuer breaks two postulates at once. Supply is no longer fixed (P2), and value now has an outside anchor: the issuer's decisions (P1). Each broken postulate has a price.

**The issuer enters the equations.** Let the issuer create new units at a rate $\iota$ per turnover and keep them, or spend them. Every existing share is diluted:

$$
\frac{ds_n}{d\tau} = (\kappa_n - 1)\,\frac{L_n}{M} \;-\; \iota\, s_n, \qquad \frac{ds_I}{d\tau} = \iota\,(1 - s_I)
$$

where $s_I$ is the issuer's share. The conservation sum no longer holds among holders. Shares leak, steadily, to one party.

**Disaster 1: the silent tax.** Every holder loses share at rate $\iota$, whatever they do. For an effective, reserve-heavy holder, share now grows only if

$$
(\kappa_n - 1)\,\lambda_n > \iota.
$$

The bar for being effective is raised by the issuance rate. A 1% surplus that would build a core in Bitcoin is wiped out by 2% issuance. If issuance is high enough, no one clears the bar, and no core can form at all. The black hole never ignites.

**Disaster 2: the reward goes to the printer, not the producer.** The issuer gains share without taking on challenges, without surplus, without capacity. It is a core that has earned nothing. The model's central reward, ownership flowing to those whose engagement pays, is redirected to the one holder who engages in nothing.

**Disaster 3: the issuer is the biggest weak holder.** An issuer with large obligations, such as debts, deficits or promises, has a heavy load. In the law of measure, influence is share times weakness to the power $q$. A stretched issuer with a growing share dominates the sum. Its burden becomes everyone's burden. The value of everyone's savings follows the issuer's finances, not the holders' strength.

**Disaster 4: the debasement spiral.** An issuer that funds a deficit $D_I$ by issuing must create units worth $D_I$, so

$$
\iota \approx \frac{D_I}{M}.
$$

If value falls, the same deficit needs more issuance. More issuance means more dilution, which weakens holders, which lowers value further. That is the loop the law of measure turns into a spiral, and it is how hyperinflations unfold: the issuer's weakness feeds on itself through the holders.

**Disaster 5: success invites abuse.** The issuer's gain from issuing is $\iota M$. The more people store value in its asset, the larger $M$, and the larger the reward for issuing. The temptation to dilute grows with success. An issued store of value is most at risk exactly when it has become most trusted.

**Disaster 6: wealth can be annihilated.** An issuer can freeze, confiscate, blacklist or redenominate. Those are operations that take nonzero wealth to zero: exactly the zero divisors that condition C4 excludes. In an issued asset, the reserve is not protected by its algebra. It is protected only by the issuer's restraint.

**Disaster 7: there is no bottom.** Bitcoin has no issuer that can go bankrupt or print more, so a fall stops when weak hands run out. An issuer can fail. If it does, the anchor it provided disappears, and value can go to zero no matter how strong the holders were.

**Disaster 8: the clock moves outside.** Value now follows the issuer's calendar: policy meetings, issuance schedules, elections, interest-rate decisions. Postulate 6 fails. Holders stop being the measure and become passengers on someone else's timetable.

Each disaster is the price of one broken postulate. Silent tax, rewards to the printer and the debasement spiral come from breaking fixed supply. The stretched issuer, the outside clock and the missing bottom come from breaking "holders are the measure." Annihilation comes from breaking condition C4. Gold avoids every issuer disaster but pays a mild version of the first: new mining dilutes holders by a percent or two a year.

So the model's answer is not that issued assets cannot store value for a while. It is that their holders store it on loan, from an issuer whose interests diverge from theirs most sharply when the asset is most successful.

**Even a tiny dilution is enough.** The danger is a sign, not a size. With fixed supply, any persistent surplus makes a share grow. With dilution, it must beat $\iota$, and most effective holders run on small surpluses, so a small dilution turns them negative. Small rates also compound: relative to no dilution, holders' shares shrink as $e^{-\iota\tau}$. At 2% a year, half is gone in about 35 years. And the issuer's own share follows $s_I \to 1$ for any positive $\iota$. In a fixed-supply asset, the effective core absorbs share by earning it. In a diluted one, the issuer absorbs it automatically.

## Why they sleep, and why it is fatal

Two beliefs keep holders of an issued store of value calm. The model explains both, and shows why acting on them is fatal.

**"It has been fine, so it will be fine."** In the law of measure, the issuer's weight is $s_I\,\Phi_I^{-q}$. While the issuer is healthy, its freedom $\Phi_I$ is high and the term is tiny, even as its share $s_I$ quietly grows. The thing everyone watches, value, does not move. The thing that matters, the issuer's growing share, is invisible. A long calm is therefore consistent both with safety and with danger building, and the observable cannot tell them apart.

Worse, the calm builds the danger. It draws in more savings, which raises the issuer's reward for diluting, $\iota M$. It lets holders lean on their reserve, stop hedging and borrow against it, so their freedom falls without anything testing it. And it makes them alike, so that when the test comes they are weak together, and everyone tries to leave at once. When the issuer finally becomes stretched, $\Phi_I$ falls and the term jumps with the power $q$: a large share that had no visible effect suddenly dominates. Value does not erode. It reprices.

Bitcoin's frequent crashes work the other way. Each sawtooth flush removes weak holders before weakness can build, like small fires that clear underbrush. An issued asset suppresses the small fires, so the fuel accumulates until one fire takes everything. In this model, **calm is the danger and volatility is the protection.**

**"The dilution is small, so it is fine."** Holders count units, not shares. Postulate 6 says the number of units should not matter, but holders of an issued asset watch their balance in units, which may even grow, while their share shrinks. Small rates feel small because compounding is hard to feel, and because the danger is a sign, not a size, as shown above. Given time, any positive dilution moves almost everything to the issuer.

**Why the mistake is fatal.** A reserve exists to give freedom, $\Phi = |w|/L$: the ability to meet challenges without being forced. The holder who trusts an issued reserve counts it at full size. But it can be zeroed, so their $|w|$ was overstated from the start. They then sized their life to the wrong number, because load grows with perceived wealth, $L = \ell + \lambda|w|$. They took on bigger commitments, often debt, and the calm made them reserve-heavy, with little capacity.

Issuers dilute or fail in crises, and crises are when loads rise. So two things happen at once: the reserve collapses, and the load grows. Take a holder with capacity $K = 20$, reserve $R = 100$ and load $L = 20$. Their freedom is about $102/20 \approx 5$: five turnovers of runway. A crisis wipes out the reserve and raises the load to 30. Freedom becomes $20/30 \approx 0.67$, an eightfold fall, below one and below the horizon. The load now exceeds everything they have.

Below the horizon, the holder is forced, and the only thing left to sell is capacity: the business, the tools, the time that would have gone to health and skills, all at crisis prices. The loss on the imaginary side spreads to the real side. Capacity shrinks while the load stays, freedom falls further, and the spiral runs toward zero.

> **A reserve that can disappear exactly when challenges arrive is worse than none, because it leads you to take on a life you cannot carry once it is gone.**

## The Bitcoin power law as a special case

A well-known model describes Bitcoin's price as a power of time since the genesis block in January 2009:

$$
P \propto t^{\,n}
$$

Its most recent formal account, by Santostasi and Perrenod, fits daily prices from 2010 to 2026 with an exponent of about $n = 5.69$ and an $R^2$ of about $0.96$. They explain the exponent through two mechanisms: the number of addresses growing on a scale-free network, and a Metcalfe-type law linking network size to value.

Our model says the opposite about time: value does not depend on it. So how can a curve in time fit so well?

**The 38% comes from it.** If $P \propto t^n$, the growth rate at age $t$ is

$$
g = \frac{n}{t}.
$$

Bitcoin is now about 17.9 years old, so $5.7 / 17.9 \approx 0.32$ a year, or about 38% a year. The 38% is not a constant. It is today's point on a growth rate that keeps falling.

**How our model contains theirs.** Our law of measure says value follows holder strength: $M \propto x^{\gamma}$, where $x$ is the weak holders' coins per burden and $\gamma = \beta/(1 - \varepsilon\beta)$. Suppose three things hold:

1. Holder strength grows as a power of time, $x \propto t^{k}$. That is roughly what happens if newcomers join along a scale-free growth curve and the ratchet sorts them.
2. The amplification $\gamma$ stays constant: no change in $\beta$ or $\varepsilon$.
3. No shock pushes holders off that path for long.

Then

$$
M \propto t^{\,\gamma k}, \qquad n = \gamma\,k.
$$

The power law in time is what our model looks like when holder strength happens to grow as a power of time and the amplifier stays fixed. Time appears only through that path. The account through addresses and Metcalfe's law is one particular story of how $x$ grows. In recent years, with supply growing only slowly, price and network value move almost together, so the same exponent applies to both.

**When it breaks.** Each of the three conditions can fail, and the model says when.

- **The amplifier weakens.** As coins concentrate, trading slows relative to value, $\varepsilon$ falls, the clock brake tightens, and $\gamma$ shrinks. The time exponent should then drift down instead of staying fixed. Independent tests have found that the fitted exponent changes by nearly a factor of three across reasonable choices of the time origin, and that the data cannot tell the power law apart from a stack of S-curves. Both findings fit the view that time is not the fundamental variable.
- **Holder strength leaves the power-of-time path.** A shock that raises many burdens, or a wave of stretched newcomers, pushes value away from the line. For the time model these deviations are noise. Here they are changes in holder strength, and they can be measured.
- **The end game differs.** A power law in time drives growth toward zero, since $n/t \to 0$. Our end game levels off at a small constant rate, $\beta\,(g_A + b - d)$, the pace of human productive time. With $\beta$ near one and real growth of about 3% a year, the two growth rates are equal when $5.7/t = 0.03$, about 190 years after 2009. Before then, the time power law grows faster. After then, our model does. Demography can bring the crossing earlier or push it later.
- **Holder strength stalls.** If the weak stop getting stronger, our model says value stalls, however many years pass. The time model says it keeps climbing.

**The decisive test.** Put both time and holder strength into one regression for log value. If our model is right, time adds nothing once holder strength is in. If time keeps explaining value on its own, our model is wrong.

So the Bitcoin power law is not a rival. It is a good description of the young market, a special case of a model in which the holders, not the calendar, are the measure.

## What 38% a year says

Suppose Bitcoin's network value grew about 38% a year on average, $g_M = \ln 1.38 \approx 0.32$. As the previous section shows, that is the present growth rate of the time power law. The law of measure links it to $g_x$, the growth of the weak holders' coins per burden: $g_M = \gamma\, g_x$. Solving for $\beta$:

$$
\beta = \frac{g_M}{g_x + \varepsilon\, g_M}
$$

If the weak holders' wealth were mostly capacity, their freedom could grow only a few percent a year, and value would have to respond about ten times as strongly as freedom. That is implausible. **So Bitcoin's growth must run mainly through the reserve side.**

With full feedback, $\varepsilon = 1$:

| Weak holders' coins per burden grows | Implied β | A 20% drop in their freedom costs |
|---|---|---|
| 38% a year | 0.5 | about 20% |
| 20% a year | 0.62 | about 45% |
| 10% a year | 0.77 | about 63% |
| 5% a year | 0.87 | about 82% |
| barely at all | near 1 | almost everything |

With a clock brake the same growth needs a larger $\beta$. If coins per burden grew 10% a year:

| Trading grows with value, ε | Implied β | Stable? |
|---|---|---|
| 1 | 0.77 | yes |
| 0.5 | 1.26 | yes, $\varepsilon\beta = 0.63$ |
| 0 | 3.4 | yes, no feedback |

So the full-feedback table is a lower bound for $\beta$. A 38% growth rate points to strong amplification, deep cycles and steep recoveries, and measuring $\varepsilon$ is the first step to pinning down $\beta$. It also describes a young market, far from the end game, where growth is driven by the ratchet and feedback rather than by the slow growth of human productive time.

## Predictions

These are the claims the data could prove wrong.

1. **Ownership flows to surplus-bringers.** Coin share moves to active holders whose engagement earns more than it costs. Holders who never move stay flat. Deficit holders shrink.
2. **Value moves in a sawtooth.** It rises slowly between shocks as weak holders sell out, and drops sharply when many weaken at once.
3. **Value follows the strength of the weak.** Log network value tracks the weakness-weighted freedom of holder groups along a straight line.
4. **Deep cycles mean strong feedback.** Strong amplification shows up as large drawdowns and recoveries driven by small changes at the margin.
5. **Never-moved coins do not matter.** They do not affect value, whether lost or patient.
6. **No ceiling, conditionally.** Value keeps rising only while the weakest keep getting stronger in coins per burden. If that stalls, value plateaus.
7. **Fragility is visible beforehand.** Rising burdens on the weak, such as leverage, debt and stretched new buyers, come before crashes.
8. **Only Bitcoin.** Assets with an issuer or new supply, including copies of Bitcoin, should not follow these laws.
9. **The core persists.** The same holders keep gaining share across cycles.
10. **Cycle lows rise and drawdowns shrink.**
11. **Holdings follow Zipf's law.**
12. **Long-run growth follows human productive time,** $\beta\,(g_A + b - d)$.
13. **Time adds nothing once holder strength is known.** The exponent of the time power law drifts down as concentration grows.
14. **Each flush brakes the next crash.** Concentration after a flush slows the clock and shrinks the next drawdown.
15. **Newcomers matter less and less.** The share of supply bought by each new generation shrinks from cycle to cycle, and so does the effect of its fall on value.
16. **Newcomers arrive stronger.** Each generation's budget against its burden rises with real income and cheaper products, so more of each new cohort survives the next crash. On-chain, more coins bought near a top stay unmoved after the following bottom.
17. **Leverage sustains the treadmill.** Where newcomers buy with debt, flushes stay deep and lows rise only at the pace of real income. Where they do not, the treadmill gives way to the ratchet.
18. **Issued stores of value build no lasting core.** Where issuance exceeds what effective holders can out-earn, share flows to the issuer instead of to the effective.
19. **Issued stores of value follow their issuer's finances.** Their value tracks the issuer's deficits and policy calendar, not the holders' strength.
20. **The more trusted an issued store of value, the stronger the pull to dilute it.**
21. **Calm is not evidence of safety.** The longer an issued store of value goes untested, the larger and more sudden its eventual repricing.
22. **Losses on an issued reserve spread to capacity.** When an issued reserve fails in a crisis, its holders are forced to sell real capacity, such as businesses, tools and time, at crisis prices.

## Surprising predictions

Some predictions run against common intuition.

1. **Price can rise with no new money.** Value depends on who holds the coins, not on how much money arrives. When weak holders sell to strong ones, the weakness-weighted sum falls and $M$ rises, with flat inflows and no new buyers.
2. **More trading raises value.** A faster turnover shortens $T$, which makes each holder's load per turnover smaller, so freedom and value rise. The usual intuition about money says the opposite: faster circulation means each unit is worth less.
3. **The most influential holder is the biggest weak one, not the biggest one.** A holder's influence is share times weakness to the power $q$. A large holder carrying heavy debt can move the network's value more than everyone else combined. Size alone is not power. Size with weakness is danger.
4. **Your strength is a public good.** Reducing your burden or building capacity raises $M$ for everyone. Becoming stretched lowers it for everyone.
5. **Crashes accelerate concentration.** Share growth is proportional to $1/M$, so the core takes the most ownership when value is lowest. Crashes do not reset the game. They feed the black hole.
6. **The bold are never fully free.** Freedom rises toward $1/\lambda$. Holders who take on ever larger challenges grow fastest but have a lower ceiling on freedom. Those who take on little are freer but grow slowly. There is no trade-off between obstacles and opportunities, but there is one between growth and freedom.
7. **Volatility depends on what the weak own.** When the weakest holders' wealth is mostly reserve, feedback is strong and swings are wild. If the margin shifts toward capacity-heavy holders, such as productive businesses, the feedback weakens and Bitcoin calms down, even at the same $\beta$.
8. **Waking coins lower value, even without a sale.** When old coins move for the first time, their owner enters the sum and $M$ dips slightly, even if they never sell. Holders who stop taking on challenges drift out of it, because their freedom becomes unbounded.
9. **The core eventually grows its own poor.** Once most coins sit in the core, insiders become the sellers and the ratchet restarts one level up.
10. **The black hole brakes itself.** Concentration slows Bitcoin's clock, which weakens the feedback and limits further concentration.
11. **Bitcoin's long-run fate is demographic.** Births feed the ratchet and deaths release the core. Societies with more newcomers feed the ratchet, and ageing ones starve it.
12. **Value does not depend on time.** Time alone raises nothing. If holders stop changing, value stands still, whatever the calendar says.
13. **The treadmill ends itself.** Flushing weak generations concentrates coins, which shrinks future crashes and lets later generations survive. Only leverage keeps it running.
14. **In an issued store of value, the issuer is the biggest weak holder.** Its burden becomes everyone's, and the asset is most at risk when it is most trusted.
15. **Calm is the danger and volatility is the protection.** Bitcoin's frequent crashes clear weakness before it builds. An issued asset's long calm lets it pile up unseen.

The first, second, seventh, tenth, eleventh, twelfth, thirteenth, fourteenth and fifteenth are the most striking.

## Use cases

- **Market diagnosis.** A fragility gauge from the weakest cohorts' load against their coins, to tell which phase of the cycle the market is in, and whether Bitcoin is on the treadmill or the ratchet.
- **A personal lens.** Grow freedom, not coin count. Take on challenges that produce surplus, keep capacity and reserve in balance, never become the weak seller, avoid debt that raises your burden, size your commitments to a reserve that cannot be zeroed, and be able to absorb coins when others cannot.
- **Comparing stores of value.** Check any candidate against the postulates. Each one it breaks has a known price.
- **Scenario analysis.** Simulate shocks, $\beta$, $q$, $\varepsilon$ and issuance $\iota$ to see how deep falls or how fast recoveries could be.
- **Research.** Estimate $\varepsilon$, $\beta$ and $q$ from on-chain cohort data and compare cycles.
- **Writing and teaching.** A precise vocabulary for the claim that the holders are the measure.

## What it does not do

The model does not forecast the price. It relates value to quantities that are hard to observe. Individual holders' loads and capacities are invisible. Only behavior shows. The model also has no law for how $\kappa$, $\eta$ and $\lambda$ change over time. Needs, earnings and shocks come from outside it.

## How to test it

Start with what needs no hidden variables. Check whether cycle lows rise and drawdowns shrink, from price history. Check whether revealed holdings follow Zipf's law, from on-chain balances. Check whether the exponent of the time power law drifts down when fitted over successive windows.

Then the treadmill. Compare how fast cycle lows rise with real income growth. Track the share of supply bought by each new buyer cohort, and how much of it survives the next crash unmoved. Compare cycles with high and low leverage among new buyers.

Then issued assets. Compare stores of value with and without issuers: whether a persistent group of holders gains share, whether value tracks holder strength or the issuer's finances, and whether long calm periods are followed by larger repricings.

Then $\varepsilon$: regress the log of on-chain trading volume in dollars, adjusted for transfers that are not changes of owner, on the log of network value.

Then the core. Follow holder groups across cycles and check whether the same entities keep gaining share. Persistent gainers confirm a core. If the gainers keep changing, effectiveness is luck, and the core is only a statistical layer.

Then the law of measure. The data comes in groups, such as coin age bands, not individual people. The spectrum form takes groups directly. Estimate each group's freedom from on-chain proxies and fit

$$
\ln M = \ln V_0 - \frac{\beta}{q} \ln \sum_k s_k\,\Phi_k^{-q}
$$

across Bitcoin's history. Finally, add log time to the same regression. If our model is right, time adds nothing. If the fit holds with stable $\beta$ and $q$, the model has earned some trust. If not, one of the postulates needs revisiting. Scale invariance is the most likely to hold only over a range.

## References

- G. Santostasi and S. Perrenod (2026), the power-law model of Bitcoin's price in time.
- [Testing the Bitcoin power law with the Clauset–Shalizi–Newman protocol](https://arxiv.org/html/2605.21316) (arXiv 2605.21316).
- [Deceleration without identification: testing a power-law trend in Bitcoin prices under persistent noise](https://arxiv.org/pdf/2611.13962) (arXiv 2611.13962).
