---
title: Processor-Sharing Queueing Systems
---

# 1. Index

<!--toc:start-->

- [1. Index](#1-index)
- [2. Processor-Sharing Queueing Systems](#2-processor-sharing-queueing-systems)
  - [2.1. Coxian Distribution](#21-coxian-distribution)
  <!--toc:end-->

# 2. Processor-Sharing Queueing Systems

When modeling computer systems as queueing systems, we would like to
model the tasks that run on a processor as jobs, and the CPU as a server.

In this case, however, tasks **share the processor time**, and do so often equally
through _round-robin scheduling_.

In this case, modeling things in terms of FCFS queueing is not a good idea,
as for $K$ tasks sharing a processor with a service rate $\mu$, it would be
more reasonable to assume that **all jobs are served simultaneously** at a rate
$\mu \over K$, where "_simultaneous service_" is an abstraction for a
_fast-paced time-sharing service_, where the granularity of the time slices
can be neglected.

We call this kind of systems a **processor-sharing queueing system**, or
**M/M/1/PS** in _Kendall's notation_, as opposed to the **M/M/1/FCFS** we
have seen until now.

Luckily, there are interesting results covering PS systems, including networks
of PS systems which admit _product forms_.

In general, PS systems are **easier to analyze**, since they **_do not have queueing_**.

We can still model a M/M/1/PS **through a CTMC**, since inter-arrivals are memoryless,
hence the **number of jobs in the system** should be the only necessary state
characterization:

<img class="" src="./images/qt/ps/MM1-PS-CTMC.png"
      alt="M/M/1-PS CTCM">

We can explain this CTCM as follows:

- When there are **zero jobs**, the only thing that can happen is a new job
  arrival, with a rate $\lambda$ (which is constant for each new arrival).
- When there is **one job**, it has the whole server to itself.
  There is no difference between this case and the one of a _M/M/1/FCFS system holding
  just one job_, hence the arc going to the left has a rate $\mu$.
- When there are **two jobs**, it is as if each was served by a dedicated
  server of rate $\mu \over 2$. Therefore, the arc going to the left is the one
  of an _M/M/2/FCFS system when two jobs are in_, i.e. it has a rate
  of $2 \cdot \frac{\mu}{2} = \mu$.

More in general, when the system is in state $n \ne 0$ , the transition to
$n − 1$ will occur when **the minimum among $n$ (residual) service times expires**.

However, all service times are exponential with a rate $\mu \over n$, hence the
arc going to the left has a rate $n \cdot \frac{\mu}{n} = \mu$.

> [!NOTE]
> When a new job joins the system, the ones already in have already been
> served for a while.  
> However, their residual service time is still exponential, due to the
> memoryless property.

Hence, the CTMC **is the same as an M/M/M/1/FCFS system**, and the
**steady-state distribution** are the same as well:

$$
\rho < 1 \quad \implies \quad p_n = (1-\rho) \cdot \rho^n
$$

And all the various performance metrics are the same as well.

> [!NOTE]
> In this case $E[N_q]$ and $E[W]$ do not make sense, since there is no queueing.

PS systems are (almost) **insensitive to the distribution of service times**.
As long as service times are _Coxian_ (which will soon see), then the results
are the same, and the only relevant parameter is the **Mean Service Time**
$1 \over \mu$.

Therefore, all **M/Cox/1/PS** systems (which in practice means almost all M/G/1/PS
systems) behave like the one above.

## 2.1. Coxian Distribution

**Coxian Distributions** are a particular cases of **Phase-Type distribution**,
which can accommodate pretty much everything, at least in an approximate way.

Imagine that the service includes **at most $n$ stages**, with each on them
taking an _exponential time_ with mean $\mu_i$.

After state $j$, we can either:

- Go to state $j + 1$ with probability $\pi_j$
- Leave the system with probability $1 - \pi_j$

<figure class="">
<img class="100" src="./images/qt/ps/Coxian.png"
      alt="Coxian Distribution">
<figcaption>

Erlang distributions are a particular case of Coxian distributions, where all
the stages have the same mean service time $\mu_i = \mu$ and $\pi_i = 1$ for
$i < n$.

</figcaption>
</figure>

A very important thing about QNs of PS servers is the following thesis, which is
part of the famous **BCMP Theorem**:

> _Open/closed networks_ of **M/Cox/1/PS systems**, _with or without classes_, admit
> a product form, **as long as external arrivals** (if any) are _Poissonian_ and
> _routing_ (possibly per class) is _Markovian_.

This implies that we can study networks of PS systems with **generic service times
_as they were OJNs or CJNs_**, as long as we use the mean value of whatever
service time distribution we have at the nodes.

Over the last decades, more and more QNs have been found to admit product forms:

- Other **service disciplines** (e.g., LCFS with _preemption_ and _resume_)
- QNs where **jobs may change class** with known probabilities
- **Load-Dependent** and **class-dependent** service times at the nodes
- **Special forms** of state-dependent routing
- Special cases of **finite queues** and **blocking**

> [!TIP]
> There is a good chance that any model we came up with can be accommodated in the
> above framework.  
> If in doubt, the professor will be happy to help you out.
