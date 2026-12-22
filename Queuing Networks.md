---
title: Queuing Networks
---

# 1. Index

<!--toc:start-->

- [1. Index](#1-index)
- [2. Queuing Networks](#2-queuing-networks)
  - [2.1. Description of a Queueing Network](#21-description-of-a-queueing-network)
  - [2.2. Characterizing the output](#22-characterizing-the-output)
  - [2.3. Queuing Networks with Burke's Theorem](#23-queuing-networks-with-burkes-theorem)
    - [2.3.1. QN with Feedback Loops](#231-qn-with-feedback-loops)
  - [2.4. General Result for Open QNs](#24-general-result-for-open-qns)
    - [2.4.1. Example: Several MM1 SCs](#241-example-several-mm1-scs)
  - [2.5. Closed Queueing Networks](#25-closed-queueing-networks)
    - [2.5.1. Gordon and Newell's Theorem](#251-gordon-and-newells-theorem)
    - [2.5.2. Example: Two M/M/1 SCs](#252-example-two-mm1-scs)
    - [2.5.3. Buzen's Convolution Algorithm](#253-buzens-convolution-algorithm)
    - [2.5.4. Performance Indexes](#254-performance-indexes)
    - [2.5.5. Example: CJN with 5 SCs and 8 jobs](#255-example-cjn-with-5-scs-and-8-jobs)
  - [2.6. Classed Queueing Networks](#26-classed-queueing-networks)
    - [2.6.1. Isolation](#261-isolation)
    - [2.6.2. Classed MM1](#262-classed-mm1)
    - [2.6.3. Classed OJNs](#263-classed-ojns)
    - [2.6.4. Exercise: Response times in a routed network](#264-exercise-response-times-in-a-routed-network)
  - [2.7. Closing Remarks on Queueing Networks](#27-closing-remarks-on-queueing-networks)
  <!--toc:end-->

# 2. Queuing Networks

So far we have examined queuing system in _isolation_.

However, queuing theory allows us to deal with systems composed by **several queue-server
sub.-systems**, which are called **_Queueing Networks (QN)_**.

Queuing Networks can be either:

- **Open**: these _do interact with the external environment_, which injects jobs
  (**external arrivals**) and absorbs jobs leaving the QN. In these, the number
  of jobs in the system **is a variable**.
  Discovering that number is in fact the main purpose of the analysis.
- **Closed**: there is no interaction with the external world. The number of
  jobs in the system is **constant and it is an input datum**.
  In these, we normally want to measure the **throughput**.

A typical example of a queueing network is the following:

<figure class="">
<img class="100" src="./images/qn/transactional-server.png"
      alt="Transactional Server"/>
<figcaption>

This is called **Transactional Server**.

</figcaption>
</figure>

The server has **one** CPU and two **I/O** devices.

Since jobs arrive from outside, this is an **open network**.

When they arrive, the jobs first spend some exponentially-distributed random
time on the CPU (with mean $1/\mu_1$).

After that they can either:

- **Leave**: with a probability $\pi_0$
- **Queue for I/O 1**: with a probability $\pi_1$
- **Queue for I/O 2**: with a probability $\pi_2$

It is obvious that $\pi_0 + \pi_1 + \pi_2 = 1$.

After being processed at an I/O device, a job comes back to the CPU, starting over
again.

Therefore, a job may pay **several visits** to the same service center before
leaving the network.

In the above model, all SCs have been assumed to be **M/M/1**, but it does not
have to be so.
For instance, if we have a multicore CPU modeling it as an **M/M/C** would be
more appropriate.

We may want to add a delay center on the link coming back from the
I/O devices to the CPU, to model some interaction with users
(e.g., the need to press a key), etc.

**Closed QNs** are more difficult to envisage.
One way to picture them is to figure out an _open QN_ and then **connect its output
to its input**.

This models a situation where a system **admits a finite number $k$ of jobs simultaneously**,
and as soon as one leaves the network, another one replaces it.

A typical case of a system modeled using a closed QN is a **multiprogrammed system**,
where the number of processes is constant.

Another case is modeling **network paths** (e.g. to solve **flow-control** problems).

For instance, a network path can be modeled by a chain of servers, where flow control
is modeled by _fixing the number of packets_ to the flow-control window size.

In a closed QN like this, we want to know the throughput (i.e., how fast packets
circulate).

<img class="" src="./images/qn/closed-queueing-network.png"
      alt="Closed Queueing Network"/>

## 2.1. Description of a Queueing Network

To describe a Queueing Network we first need to specify:

- The **network topology**, which can be represented by a **directed graph**, where
  $M$ is the number of SCs in the network.
- The rates of the **external arrival at each SC**, with at least one which admits
  external arrivals (for open QNs), calling them $\gamma_i$.  
  We can define the **external arrival vector** $\gamma$ as:
  $$
    \underline{\gamma} = \begin{bmatrix} \gamma_1 \\ \gamma_2 \\ \vdots \\
      \gamma_M \end{bmatrix}
  $$
- The **service rates** at each SC $\mu_i$, and the **number of servers** $C_i$.
  They can also be expressed as vectors.
- The **routing matrix** $\Pi$, whose entries $\pi_{i,j}$ are the probabilities
  that a job leaving $SC_i$ will reach $SC_j$.  
   If $\;\displaystyle\sum_{j=1}^{M} \pi_{i,j} < 1$, then
  $\pi_{i,0} = 1 - \displaystyle\sum_{j=1}^{M} \pi_{i,j}$ is the probability
  that a job will leave the QN after visiting $SC_i$.

The **state** of the network at given time $t$ will be a **column vector**:

$$
\underline{n}(t) = \begin{bmatrix}
  n_1(t) \\
  n_2(t) \\
  \vdots \\
  n_M(t)
\end{bmatrix}
$$

Where each $n_i(t)$ represents the **number of jobs** at $SC_i$ at time $t$.

If the network admits a _steady state_, that we can also associate to it
a vector composed of the SS probabilities of each state:

$$
\underline{n} = \begin{bmatrix}
  n_1 \\
  n_2 \\
  \vdots \\
  n_M
\end{bmatrix}
$$

In other words, we will define first the JPMF (Joint Probability Mass Function)
of RVs $N_1, N_2, \ldots, N_M$, each one representing the number of jobs at $SC_i$:

$$
p_{\underline{n}} = \begin{bmatrix}
  p_{n_1} \\
  p_{n_2} \\
  \vdots \\
  p_{n_M}
\end{bmatrix}
= P \Set{N_1 = n_1, N_2 = n_2, \ldots, N_M = n_M}
$$

## 2.2. Characterizing the output

In a QN, the output of a SC constitutes **part of the input of another SC**.

Before anything else, we need to characterize the output of a SC.

Consider a **M/M/1** SC at the steady state whose inter-arrival times are
distributed as $F_A(t) = 1 - e^{-\lambda \cdot t}$, and whose service times are
distributed as $F_B(t) = 1 - e^{-\mu \cdot t}$.

> [!NOTE]
> We will see that the result will hold for any M/M/C, even with $C \to +\infty$.

<div class="grid2">
<div class="">

To compute the distribution of **inter-departure times** $F_D(t) = P\Set{D \leq
t}$, we can leverage the Total Probability law:

$$
F_D(t) = P{D \leq t} = P\Set{D \leq t | n > 0} \cdot P{n > 0} +
P\Set{D \leq t | n = 0} \cdot P{n = 0}
$$

Let's discuss this two terms separately:

- $P\Set{D \leq t | n > 0}$: when $n > 0$, the next job will start service **as
  soon as the previous one leaves**.  
  Therefore, the inter-departure times are distributed **as service times**:
  $$
    P\Set{D \leq t | n > 0} = F_B(t) = 1 - e^{-\mu \cdot t}
  $$
- $P\Set{D \leq t | n = 0}$: when $n = 0$, a job departing at time $t_0$ will leave
  the system **empty**.
  Therefore, the inter-departure times consists of **two contributions**: one
  (residual) **inter-arrival time**, and one **service time**.
  However, residual inter-arrival are distributed the same as inter-arrival
  (memoryless property), thus:
  $$
    P\Set{D \leq t | n = 0} = P\Set{A + B \leq t}
  $$

Furthermore, we can note that $P\Set{n > 0} = \rho$ and $P\Set{n = 0} = 1 - \rho$.

</div>
<div class="">
<img class="80" src="./images/qn/queueing-network-characterization.png"
      alt="Queueing Network Characterization"/>
</div>
</div>

Therefore, we have:

$$
F_D{t} = P\Set{D \leq t} = F_B(t) \cdot \rho + P\Set{A + B \leq t} \cdot (1 - \rho)
$$

To write $P\Set{A + B \leq t}$ simply, we can **switch from the probability
domain to the Laplace-Space domain**, we can take advantage of the **_convolution
property_**:

$$
L_{A+B} = L_{A} \cdot L_B, \qquad \text{if } A \text{ and } B \text{ are independent}
$$

Now, we can compute the Laplace transform of $F_A(t)$ and $F_B(t)$:

$$
\begin{CD}
\begin{aligned}
  F_A(t) &= 1 - e^{-\lambda \cdot t} \\
  F_B(t) &= 1 - e^{-\mu \cdot t}
\end{aligned}
@>>>
\begin{aligned}
  L_A(s) &= \frac{\lambda}{\lambda + s} \\
  L_B(s) &= \frac{\mu}{\mu + s}
\end{aligned}
\end{CD}
$$

Hence, we can compute the Laplace transform of $F_D(t)$:

$$
\begin{align*}
  L_D &= L_B \cdot \rho + L_{A+B} \cdot (1 - \rho) \\
  &= \frac{\mu}{\mu + s} \cdot \rho + \frac{\lambda}{\lambda + s} \cdot
\frac{\mu}{\mu + s} \cdot (1 - \rho) \\
  &=\frac{\lambda}{\mu + s} + \frac{\mu}{\mu + s} \cdot
\frac{\lambda}{\lambda + s} \cdot  \frac{\mu - \lambda}{\mu} \\
  &= \frac{\lambda}{\mu + s} \cdot \left( 1 + \frac{\mu - \lambda}{\lambda +
s}\right) \\
  &= \frac{\lambda}{\mu + s} \cdot \frac{\mu + s}{\lambda + s} \\
  &= \frac{\lambda}{\lambda + s}
  &= L_A(s)
\end{align*}
$$

Since LSTs are _univocal_ this can only mean that:

$$
  F_D(t) = F_A(t) = 1 - e^{-\lambda \cdot t}
$$

Meaning that the **inter-departure times** are distributed as the **inter-arrival
times**.

> [!NOTE]
> This does not mean that **inter-arrival times between two jobs are preserved at
> their departure**,, But only that the inter-departure time of those two jobs
> will be drawn from the same distribution as the inter-arrival one.

This result is **general**, and holds for **M/M/C** systems, for any value of
C, and it is called **_Burke's Theorem_**. (a.k.a. $M \to M$ property):

> Given an M/M/C system in a steady state, whose average arrival is $\lambda$, then:
>
> 1. The \*_departure process_ is a Poisson one, with a rate $\lambda$
> 2. $\forall t$, the number of jobs in the system $n(t)$ is **independent**
>    of the inter-departure times in $[0, t)$

Burke's theorem has a straightforward consequence.

<div class="grid2">
<div class="">

Take a **tandem** QN like the one in the figure on the right, consisting
of two M/M/1 SCs.

In the latter, the arrivals at $SC_2$ are **Poisson process** with a rate $\lambda$,
and $n_1(t)$ is independent of what happens downstream (in particular of $n_2(t)$).

This means that:

$$
p_{\underline{n}} = p(n_1, n_2) = p_1(n_1) \cdot p_2(n_2)
$$

Where $p_i(n_i)$ denotes \_"The probability that $n_i$ jobs are at $SC_i$",
i.e., the PMF for node $i$.

</div>
<div class="">
<img class="70" src="./images/qn/tandem-queueing-network.png"
      alt="Tandem Queueing Network"/>
</div>
</div>

Meaning that we can say that such a network has a **_product form_**.

> [!IMPORTANT]
> We can write **joint, network-wide SS probabilities** as
> **_the product of per-SC SS probabilities_**.

## 2.3. Queuing Networks with Burke's Theorem

Apart from the one already mentioned, Burke's Theorem has many other important
consequences.

For instance, let's take any **acyclic network** with **probabilistic routing**,
where each SC is an M/M/C.

> [!NOTE]
> _Acyclic_ means that there are no loops in the network, i.e., a job cannot visit
> the same SC more than once.

<img class="" src="./images/qn/acyclic-queueing-network.png"
      alt="Acyclic Queueing Network"/>

We know that the output of $SC_1$ is a _Poisson process_ with rate $\lambda$
because of Burke's theorem.

To characterize the input to $SC_2$ and $SC_3$, we have to find a way to
**split probabilistically** the output of $SC_1$ into two flows, one for each SC.

This operation and its complementary (to merge two or more processes into
one) are quite common in queuing theory, and they are called **_probabilistic
splitting_** and **_super-imposition_**.

<img class="" src="./images/qn/splitting-merging.png"
      alt="Splitting and Merging"/>

We can observe that the **super-imposition of independent Poisson processes**
is itself a **Poisson process**, with a rate equal to the sum of the rates.

The next arrival, will then occur when the **shortest (residual) inter-arrival
time** expires, however we now that _residual_ is immaterial because of the
memoryless property, and the minimum of two independent exponential RVs is itself
an exponential RV, with a rate equal to the sum of the two rates.

Therefore, the _super-imposition_ of two or more independent Poisson
processes with rates $\lambda_i$ is:

$$
\lambda = \sum_{i=1}^{N} \lambda_i
$$

Instead, if a Poisson process is **split probabilistically** into two or more
flows, the resulting flows are themself **Poisson processes** with rates equal
to the original rate multiplied by the probability of each flow.

$$
\lambda_i = \lambda \cdot \pi_i, \qquad \sum_{i=1}^{N} \pi_i = 1
$$

Thus, returning to the Network above, we can say that:

- By Burke's theorem, the output process of $SC_1$ is Poisson with rate $\lambda$.
- Arrival at $SC_2$ are Poisson with rate $\lambda \cdot \pi_{1}$, and
  arrival at $SC_3$ are Poisson with rate $\lambda \cdot (1 - \pi_1)$.
- By Burke's theorem, the number of jobs at each SC is independent;
- Arrivals at $SC_4$ are Poisson with a rate $\pi_1 \cdot \pi_2 \cdot \lambda$
  and those at $SC_5$ are Poisson with a rate
  $(\pi_1 \cdot (1 - \pi_2) + (1 - \pi_1)) \cdot \lambda =
  (1 - \pi_1 - \pi_2) \cdot \lambda$

All the above SCs are M/M/C where the arrival and service rates are known, therefore
we can compute **stability conditions for each of them, _in isolation_**, under
the respective stability conditions.

Burke's Theorem will guarantee that, if all stability conditions are verified
simultaneously, then:

$$
p_{\underline{n}} = p(n_1, n_2, n_3, n_4, n_5) = \prod_{i=1}^{5} p_i(n_i)
$$

Furthermore, also computing $E[N_i]$ and $E[R_i]$ is easy using Little's Law to
each SC, producing:

$$
\begin{align*}
  E[N] = \displaystyle\sum_{i=1}^{5} E[N_i] \\
  E[R] = \frac{E[N]}{\lambda}
\end{align*}
$$

> [!CAUTION]
> This result holds only if **queues are infinite**, which is a requirement
> of Burke's theorem.

### 2.3.1. QN with Feedback Loops

<img class="" src="./images/qn/feedback-loop-queueing-network.png"
      alt="Feedback Loop Queueing Network"/>

Let us consider now a **closed QN**, with a **feedback loop** such as the
one in the figure, where:

- Jobs are sent back to $SC_1$ with a probability $\pi$
- Jobs leave the network with a probability $1 - \pi$

We know that the super-imposition of **independent Poisson processes** is itself
a **Poisson process**, with a rat, however the _external arrivals_ and the
_feedback loop arrivals_ are **_by no means independent_**.

This is clearly shown by the picture above, where we can see that with $\lambda
\ll \mu$ and $\pi \sim 1$, one external arrival will trigger a burst of arrivals
at the feedback loop (on average $1/(1 - \pi)$), whose average spacing is a service
time $\frac{1}{\mu}$.

Moreover, the arrival process at $SC_1$ is **not a Poisson process**, while the
**departure process _still is_**, with a rate $\gamma \cdot (1 - \pi)$.

This result is very surprising, but as long as the external arrivals are Poisson,
then even QNs with feedback arcs, _still admit a product form solution_.

## 2.4. General Result for Open QNs

The condition under which an open network admits a product form can be found
by first defining an **open Jackson's Network**: a **directed graph** whose nodes
are M/M/C SCs, and whose arcs represent _routing_ among SCs.

Each arc has a weight equal to the routing probability $\pi_{i,j}$ (i.e., the
probability that a job leaving $SC_i$ will reach $SC_j$).

We call $\pi_{i,0}$ the probability that a job will leave the network after visiting
$SC_i$.

Of course $\sum_{j=0}^{M} \pi_{i,j} = 1$, and $\pi_{i,j}$ **must be
_independent_ of the network's state**.

Finally, at each SC, external arrivals are Poisson Distribution with a rate $\gamma_i$.

We can use a vector $\mathbf{\underline{\gamma}}$ to represent the external
arrival rates at each SC, which **must not be identically null**:

$$
\mathbf{\underline{\gamma}} = \begin{bmatrix}
  \gamma_1 \\
  \vdots \\
  \gamma_M
\end{bmatrix}
$$

To sum the four hypothesis that define a **Open Jackson's Network (OJN)**:

1. $M$ M/M/$C_i$ SCs, where at each $SC_i$, the $C_i$ severs have a service rate
   $\mu_i$
2. Poisson external arrivals $\mathbf{\underline{\gamma}}$
3. **Markovian routing**, i.e., the routing probabilities are state-independent;
4. **Arcs are traversed in zero time** (the only delay is at the nodes).

This kind of networks **admit a product form** as per the following theorem:

> In a OJN, under the four hypothesis above, if
> $\rho_i = \frac{\lambda_i} {C_i \cdot \mu_i}\; \forall i$, then it is:
>
> $$
> p_{\underline{n}} = p(n_1, ..., p_M) = \prod_{i=1}^{M} p_i(n_i)
> $$
>
> Where:
>
> $$
> p_i(n_i) = \begin{cases}
>  p_i(0) \cdot \frac{(C_i \cdot \rho_i)^{n_i}}{n_i!} & n_i \le C_i \\
>  p_i(0) \cdot \frac{C_i^{C_i} \cdot \rho_i^{n_i}}{C_i!} & n_i \geq C_i
> \end{cases}
> $$
>
> Are the probabilities of an M/M/$C_i$ system whose servers have a rate $\mu_i$.
> If $C_i= 1$, the SS probabilities collapse to $(1 - \rho_i) \cdot \rho_i^{n_i}$.

The only missing tile in the above theorem are the **arrival rates** $\lambda_i$
at each SC, which are assumed to be known.

This is not that big of a problem, since calculating them is quite straightforward.

A job arrives at $SC_i$ because either:

- Is a new job from outside, with a rate $\gamma_i$
- It was leaving $SC_j$ and was routed to $SC_i$, according to a probability
  $\pi_{j,i}$.

The above equality can be written in a matrix form:

$$
\underline{\lambda} = \underline{\gamma} + \mathbf{\Pi}^T \cdot \underline{\lambda}
$$

This means that the arrival rates can be computed by solving the matrix equation:

$$
\underline{\lambda} = (\mathbf{I} - \mathbf{\Pi}^T)^{-1} \cdot \underline{\gamma}
$$

Note that, we can also take advantage on a sort of "Equilibrium Equation",
where:

$$
\begin{CD}
{
\sum_{i=1}^M \lambda_i = \sum_{i=1}^{M} \gamma_i + \sum_{i=1}^M
  \sum_{j=1}^M \pi_{i,j} \cdot \lambda_j
} \\
@VVV \\
{
  \sum_{j=1}^M \lambda_j \cdot \pi_{j,0} = \sum_{i=1}^M \gamma_i
}
\end{CD}
$$

Which confirms that, at SS, the aggregate input and output rates for the QN
must be the same.

> [!NOTE]
> The complete passages in between can be found in the official notes.

In this case, when applying Little's Theorem to calculate the _Mean Response Time_,
we have to consider **the sum of all the outside throughput entering the system**.

$$
E[R] = \frac{E[N]}{\sum\gamma} \neq \sum_{i=1}{m+1} E[R_i]
$$

The latter inequality is trivial to explain. Were this equality true,
the sum would consider our job to **go exactly once through each SC**.
However, this statement is **_completely untrue_**: since there are one or more
feedback loops, a single job might pass through an SC more than once and/or not
pass at all through others, due to the probabilistic splitting.

For this reason, we introduce the **Mean Residence Time** at $SC_i$ as:

$$
E[T_i] = E[R_i] \cdot E[V_i]
$$

Where $E[V_i]$ is the **Mean Number of Visits** to $SC_i$ by a job, which can be
computed from the new definition of the _Mean Response Time_:

$$
\begin{align*}
  E[R] &= \frac{E[N]}{\gamma_{tot}}
    = \frac{\displaystyle\sum_{i=1}^{M} E[N_i]}{\gamma_{tot}} \\
    &= \displaystyle\sum_{i=1}^{M} \frac{E[N_i]}{\lambda_i} \cdot
\frac{\lambda_i}{\gamma_{tot}} \\
    &= \sum_{i=1}^{M} E[R_i] \cdot E[V_i] = \sum_{i=1}^{M} E[T_i]
\end{align*}
$$

### 2.4.1. Example: Several MM1 SCs

Let's analyse this network, which consists of $m + 1$ M/M/1 SCs.

<img class="40" src="./images/qn/m-mm1-sc-example.png"
      alt="m+1 MM1 SC example">

Te routing matrix and the external arrivals are the following:

$$
\mathbf{\Pi} = \begin{bmatrix}
  0 & 0 & \cdots & 0 & 1 \\
  0 & 0 & \cdots & 0 & 1 \\
  \vdots & \vdots & \ddots & \vdots & 1 \\
  0 & 0 & \cdots & 0 & 1 \\
  \pi_1 & \pi_2 & \cdots & \pi_m & 0 \\
\end{bmatrix} \qquad \qquad
\underline{\gamma} = \begin{bmatrix}
  0 \\
  0 \\
  \vdots \\
  0 \\
  \gamma
\end{bmatrix}
$$

Rather than inverting the matrix $(\mathbf{I} - \mathbf{\Pi}^T)^{-1}$, we can
solve it faster by considering **I/O Balance**:

$$
\gamma = \lambda_{m+1} \cdot \pi_0 \implies \lambda_{m+1} = \frac{\gamma}{\pi_0}
$$

Moreover, we can start from here and deducing from the graph that:

$$
\lambda_i = \lambda_{m+1} \cdot \pi_i = \frac{\gamma}{\pi_0} \cdot \pi_i, \quad
1 \le i \le m
$$

Thus the stability conditions of the network are that the ones of each node are
respected, meaning:

$$
\begin{cases}
  \rho_i = \frac{\gamma}{\mu_i} \cdot \frac{\pi_i}{\pi_0} < 1 & 1 \le i \le m \\
  \rho_{m+1} = \frac{\gamma}{\mu_{m+1} \cdot \pi_0} < 1 &
\end{cases}
$$

And if these conditions hold, then it is, for _Jackson's Theorem_:

$$
p_{\underline{n}} = p(n_1, \ldots, n_{m+1}) = \prod_{i=1}^{m+1} p_i(n_i) =
  \prod_{i=1}^{m+1} (1 - \rho_i) \cdot \rho_i^{n_i}
$$

Given the above, we can easily compute some performance metrics:

$$
\begin{align*}
  E[N] &= \displaystyle\sum_{i=1}^{m+1} E[N_i] = \displaystyle\sum_{i=1}^{m+1}
\frac{\rho_i}{1 - \rho_i} \\ E[N_q] &= \displaystyle\sum_{i=1}^{m+1} E[N_{q_i}]
= \displaystyle\sum_{i=1}^{m+1} (E[N_i] - \rho_i) = \displaystyle\sum_{i=1}^{m+1}
\frac{\rho_i^2}{1 - \rho_i}
\end{align*}
$$

We can also compute the OJN's response time and the individual residence times,
knowing that:

$$
\lambda_i = \begin{cases}
  \gamma \cdot \frac{\pi_i}{\pi_0} & 1 \le i \le m \\
  \frac{\gamma}{\pi_0} & i = m + 1
\end{cases}
\qquad \qquad
\rho_i = \begin{cases}
  \frac{\gamma}{\mu_i} \cdot \frac{\pi_i}{\pi_0} & 1 \le i \le m \\
  \frac{\gamma}{\mu_{i} \cdot \pi_0} & i = m + 1
\end{cases}
$$

Thus, the calculation are straightforward:

$$
E[N_i] = \frac{\rho_i}{1 - \rho_i} = \begin{cases}
  \frac{\gamma \cdot \pi_i }{\mu_i \cdot \pi_0 - \gamma \cdot \pi_i} & 1 \le i
\le m \\
  \frac{\gamma}{\mu_{i} \pi_0 - \gamma} & i = m + 1
\end{cases}
$$

Through Little's Law, we can compute the residence times:

$$
E[R] = \frac{E[N]}{\gamma_{tot}} = \frac{1}{\gamma} \cdot
  \left[\left(\displaystyle\sum_{i=1}^{m} \frac{\gamma \cdot \pi_i }{\mu_i
\cdot \pi_0 - \gamma \cdot \pi_i} \right) + \frac{\gamma}{\mu_{i} \pi_0 - \gamma}\right]
  = \left(\displaystyle\sum_{i=1}^{m} \frac{\pi_i }{\mu_i
\cdot \pi_0 - \gamma \cdot \pi_i} \right) + \frac{1}{\mu_{i} \pi_0 - \gamma}
$$

We can obtain this same result by computing the mean number of visits and
their mean residence times:

$$
E[V_i] = \frac{\lambda_i}{\gamma} = \begin{cases}
  \frac{\pi_i}{\pi_0} & 1 \le i \le m \\
  \frac{1}{\pi_0} & i = m + 1
\end{cases}
\qquad \qquad
E[R_i] = \frac{1}{\lambda_i} \cdot \frac{\rho_i}{1 - \rho_i} = \begin{cases}
  \frac{1}{\mu_i - \gamma \cdot \frac{\pi_i}{\pi_0}} & 1 \le i \le m \\
  \frac{1}{\mu_{i} - \frac{\gamma}{\pi_0}} & i = m + 1
\end{cases}
$$

Hence:

$$
E[T_i] = E[V_i] \cdot E[R_i] = \begin{cases}
  \frac{\pi_i}{\mu_i \cdot \pi_0 - \gamma \cdot \pi_i} & 1 \le i \le m \\
  \frac{1}{\mu_i \cdot \mu_0 - \gamma} & i = m+1
\end{cases}
$$

## 2.5. Closed Queueing Networks

**Closed Jackson's Networks** are characterized by the fact than there are **no
external arrivals/departures**, meaning that the _number of jobs in the
network a constant_ $K$, given as an input parameter.

Everything else stays the same as the open case.

Since the number of jobs is fixed, the **state space $\varepsilon$ is finite**.
The fact that it is finite, it does not mean it is small, in fact we can
compute its cardinality as follows:

$$
\vert \varepsilon \vert = \binom{K + M - 1}{M - 1}
$$

Where $M$ is the number of SCs in the network, and $K$ is the number of jobs.

We can explain this formula by thinking that our model is the same as thinking
of inserting $M - 1$ "dividers" in a line of $K + M - 1$ elements, i.e. all the
possible ways to separate $K$ items into $M$ subsets.

Since CJNs are a variations of OJNs, we may attempt to use the same solution
procedure, keeping in mind that now $\gamma_i = 0$ and $\pi_{i,0} = 0$
$\forall i$.

However, we notice immediately that the result is an **homogeneous system**:

$$
\mathbf{\underline{\lambda}} = \mathbf{\Pi}^T \cdot \mathbf{\underline{\lambda}}
$$

Hence, it admits:

- No solution (except the null one), if the routing matrix
  $\mathbf{\underline{I}} - \mathbf{\underline{\Pi}}^T$ has full rank
- Infinite solutions otherwise.

Luckily, we are in the second case, since $\pi_{i,0} = 0$ and
$\sum_{j=1}^{M} \pi_{i,j} = 1$ $\forall i$, which leaves us with **infinite solutions\***.

In particular, given a solution:

$$
\mathbf{\underline{e}} = \begin{bmatrix}
  e_1 \\
  e_2 \\
  \vdots \\
  e_M
\end{bmatrix}
$$

Then $k \cdot \mathbf{\underline{e}}$ is also a solution for any $k \in \R$, meaning
that we can only obtain solutions which depend on a **multiplying constant**.

Hence, all we need to do is to _get rid of it_.

### 2.5.1. Gordon and Newell's Theorem

In a CJN, take **any solution** to the system:

$$
\mathbf{\underline{\lambda}} = \mathbf{\Pi}^T \cdot \mathbf{\underline{\lambda}}
$$

And call it:

$$
\mathbf{\underline{e}} = \begin{bmatrix}
  e_1 \\
  e_2 \\
  \vdots \\
  e_M
\end{bmatrix}
$$

Call $\rho_i = \frac{e_i}{\mu_i}$, then:

$$
p_{\underline{n}} = p(n_1, \ldots, n_M) = \frac{1}{G(M, K)} \cdot
\prod_{i=1}^{M} f_i(n_i)
$$

Where:

$$
f_i(n_i) = \begin{cases}
  \frac{(C_i \cdot \rho_i)^{n_i}}{n_i!} & n_i \le C_i \\
  \frac{C_i^{C_i} \cdot \rho_i^{n_i}}{C_i!} & n_i \geq C_i
\end{cases}
$$

And $G(M,K)$ is a _normalizing constant_ such that:

$$
\sum_{\underline{n} \in E} p_{\underline{n}} = 1
\qquad \Leftrightarrow
\qquad G(M, K) = \sum_{\underline{n} \in \varepsilon} \left(\prod_{i=1}^{M} f_i(n_i)\right)
$$

Of course, if a SC is an M/M/1, then $f_i(n_i) = \rho_i^{n_i}$.

Note that the expressions $f_i(n_i)$ are **almost** the SS probabilities of an
M/M/C system, but they are **not normalized** (multiplying factor $p_i(0)$).
This happens before the normalization has been delegated to the **normalizing
constant** $G(M, K)$.

> [!WARNING]
> The fact that we can compute this constant by summing the product of the
> $f_i(n_i)$ over all the states $\underline{n} \in \varepsilon$ does not
> imply that it is the most efficient way to compute it.
>
> Even if we tried pushing though all the calculations, we could still incur
> the risk of **numerical instability**.

Luckily, there is an **efficient algorithm to compute $G(M, K)$**.

### 2.5.2. Example: Two M/M/1 SCs

<div class="grid2">
<div class="">

To explain it, suppose we have a system like the one on the right, with $M = 2$
M/M/1 SCs.

The routing matrix is trivial:

$$
\mathbf{\Pi} = \begin{bmatrix}
  0 & 1 \\
  1 & 0
\end{bmatrix}
$$

Hence the solutions are immediate as:

$$
\mathbf{\underline{e}} = \begin{bmatrix}
  e_1 \\
  e_2
\end{bmatrix} = e \cdot \begin{bmatrix}
  1 \\
  1
\end{bmatrix}
$$

</div>
<div class="">
<img class="80" src="./images/qn/two-mm1-sc-example.png"
      alt="Two M/M/1 SCs Example"/>
</div>
</div>

The fact that we can choose **any** value for $e$ and still have a solution
means that we can choose it to be **convenient** for our calculations.

In particular, we can choose $e = \mu_1$ (or with $e = \mu_2$), which gives us:

$$
\underline{\rho} = \begin{bmatrix}
  \frac{\mu_1}{\mu_1} \\
  \frac{\mu_1}{\mu_2}
\end{bmatrix} = \begin{bmatrix}
  1 \\
  \frac{\mu_1}{\mu_2}
\end{bmatrix}
$$

By GN's theorem, we get:

$$
p(n_1, n_2) = \frac{1}{G(2, K)} \cdot 1^{n_1} \cdot \left(\frac{\mu_1}{\mu_2}\right)^{n_2}
$$

Remembering that $n_1 + n_2 = K$, we can write $n_1 = K - n_2 = K - n$
with $n_2 = n$, and thus:

$$
p(K,n, n) = \frac{1}{G(2, K)} \cdot \left(\frac{\mu_1}{\mu_2}\right)^{n}
$$

In this case, it is quite easy to compute $G(M, K)$ from the formula, since
we are dealing with a relatively small cardinality of the state space, and we
can write:

$$
\begin{align*}
  G(2, K) &= \displaystyle\sum_{\underline{n} \in \varepsilon}
\left(\displaystyle\prod_{i=1}^{2} f_i(n_i)\right) \\
  &= \displaystyle\sum_{n=0}^{K} \left(\frac{\mu_1}{\mu_2}\right)^{n} \\
  &= \frac{1 - \left(\frac{\mu_1}{\mu_2}\right)^{K+1}}{1 - \frac{\mu_1}{\mu_2}}
&& \mu_1 \ne \mu_2
\end{align*}
$$

Thus, the resulting SS probabilities are:

$$
p(K - n, n) = \frac{1 - \frac{\mu_1}{\mu_2}}{1 -
\left(\frac{\mu_1}{\mu_2}\right)^{K+1}} \cdot \left(\frac{\mu_1}{\mu_2}\right)^{n}
$$

This is intuitively clear:

- $\mu_1 > \mu_2$ ($SC_1$ is **faster** than $SC_2$): it is more likely to find
  many jobs at $SC_2$ (i.e., $p(K- n, n)$ should _increase_ with $n$).
- $\mu_1 < \mu_2$ ($SC_1$ is **slower** than $SC_2$): it is more likely to find
  few jobs at $SC_2$ (i.e., $p(K- n, n)$ should _decrease_ with $n$).
- $\mu_1 = \mu_2$ ($SC_1$ is **the same as** $SC_2$): it is $G(2, K) = K + 1$,
  meaning _each state is equally likely_.

### 2.5.3. Buzen's Convolution Algorithm

This algorithm allows us to compute $G(M, K)$ for **M/M/C** systems efficiently,
however we will see the _simplified version_ for **M/M/1** systems.

It allows to be completed in $O(M \cdot K)$ steps, and can be computed by hand or,
even better, using Excel.

For a CJN of M/M/1 SCs, the algorithm starts from the definition of $G(M, K)$:

$$
G(M, K) = \sum_{\underline{n} \in \varepsilon} \prod_{i=1}^{M} f_i(n_i)
$$

And starts setting apart all the vectors in $\varepsilon$ whose last component
is $n_M = 0$, and those whose is not.

$$
G(M, K) =
\sum_{\substack{\underline{n} \in \varepsilon \\ n_M = 0}} \prod_{i=1}^{M}
f_i(n_i) +
\sum_{\substack{\underline{n} \in \varepsilon \\ n_M > 0}} \prod_{i=1}^{M} f_i(n_i)
= \sum_{\substack{\underline{n} \in \varepsilon \\ n_M = 0}} \prod_{i=1}^{M - 1}
\rho_i^{n_i} +
\sum_{\substack{\underline{n} \in \varepsilon \\ n_M \ge 1 }} \prod_{i=1}^{M} \rho_i^{n_i}
$$

We can rewrite the last term in the product of the second addendum as
$\rho_M^{n_M} = \rho_M \cdot \rho_M^{\hat{n_M}}$ with $\hat{n_M} \ge 0$:

$$
G(M, K) =
\sum_{\substack{\underline{n} \in \varepsilon \\ n_M = 0}} \prod_{i=1}^{M - 1}
\rho_i^{n_i} +
\rho_M \cdot \sum_{\substack{\underline{n} \in \varepsilon \\ \hat{n_M} \ge 0
}} \left( \prod_{i=1}^{M - 1} \rho_i^{n_i} \cdot \rho_M^{\hat{n_M}} \right)
$$

We can observe that:

- The first addendum is the **normalizing constant** of a CJN with $K$ jobs and
  $M - 1$ SCs, thus $G(M-1, K)$
- The second addendum is the **normalizing constant** of a CJN with $K - 1$ jobs
  and $M$ SCs, multiplied by $\rho_M$, thus $\rho_M \cdot G(M, K - 1)$

This means that we can express $G(M, K)$ as a **recursion**:

$$
G(M, K) = G(M - 1, K) + \rho_M \cdot G(M, K - 1)
$$

To compute the _initial conditions_ of the above formula, we need to compute:

- $G(1, k)$: the CJN with **one SC** and $k$ jobs, which includes **only one
  state**, where _we have $k$ jobs at the one and only SC_, thus:
  $$
    G(1, k) = \sum_{\underline{n} \in \varepsilon} \prod_{i=1}^{1} f_i(n_i) =
      f_1(k) = \rho_1^k
  $$
- $G(j, 0)$: the normalizing constant of a CJN with $j$ SCs and **no jobs**,
  which includes again **only one state**, where _all the SCs are empty_, thus:
  $$
    G(j, 0) = \sum_{\underline{n} \in \varepsilon} \prod_{i=1}^{j} f_i(n_i) =
      \prod_{i=1}^{j} \rho_i^0 = 1
  $$

Given the above initialization, we can run the algorithm with the help on a simple
**table** with $K +1$ rows $(0$ to $K$ included$)$ and $M$ columns:

<img class="" src="./images/qn/buzen-convolution-algorithm.png"
      alt="Buzen's Convolution Algorithm"/>

Once the first row and column have been initialized, we start filling the table
from the **top-left corder**, going down for the whole column, and then move
right (and so on...).

In each cell, the only operation is to **multiply the value above** by the one **at
the heading of the column**, and **add the result with the value on the left**.

At the end, the required constant $G(M, K)$ will appear at the bottom-right
corner.

If the values start to get _numerically unstable_, we might want to
**scale up/down** the solution we chose solving the routing
equation.

> [!TIP]
> A good choice to maintain stability is to select an initial solution
> such that $\rho_i \approx 1$.  
> On Excel, we can just reference $\rho_i$ to some cell in which we put our initial
> solution, avoiding the need to recompute all the values in the table.

### 2.5.4. Performance Indexes

Given $G(M, K)$ we can compute $p_{\underline{n}}$ for every vector
$\underline{n} \in \varepsilon$.

This means that we can _compute all the performance indexes_ of the CJN _very easily_,
just by involving ratios of $G(i, j)$ for some indexes $i, j$.

Let's start by computing the CDF $F_i(j) = P\Set{N_i \leq j}$ and PMF
$p_i(j) = P\Set{N_i = j}$ of the number of jobs at $SC_i$.

We can easily compute first $P\Set{N_i \geq j}$, by "setting apart" $j$ jobs
at $SC_i$, and then repeating the same reasoning of Buzen's algorithm:

$$
\begin{align*}
P\Set{N_i \geq j} &= \sum_{\substack{\underline{n} \in \varepsilon \\ n_i \ge j}}
p_{\underline{n}} \\
  &= \frac{1}{G(M, K)} \cdot
\sum_{\substack{\underline{n} \in \varepsilon \\ n_i \ge j}}
\prod_{h=1}^{M} p_h^{n_h} \\
  &= \frac{1}{G(M, K)} \cdot
\sum_{\substack{\underline{n} \in \varepsilon \\ n_i \ge j}} \left(
\prod_{\substack{h=1 \\ h \ne i}}^{M} p_h^{n_h} \cdot p_i^{\hat{n_i} + j} \right)
&& \hat{n_i} = n_i - j \ge 0 \\
&= \frac{G(M, K - j)}{G(M, K)} \cdot p_i^j
\end{align*}
$$

Both $G(M, K - j)$ and $G(M, K)$ can be computed with Buzen's algorithm,
meaning that we can easily compute:

$$
\begin{align*}
  F_i(j) &= P\Set{N_i \le j} =  1 - P\Set{N_i \ge j + 1} =
1 - \frac{G(M, K - (j + 1))}{G(M, K)} \cdot p_i^{j + 1} \\
  p_i(j) &= P\Set{N_i = j} = P\Set{N_i \ge j} - P\Set{N_i \ge j + 1} =
  \frac{p_i^j}{G(M-K)} \cdot [G(M, K -j) - \rho_i \cdot G(M, K - (j + 1))]
\end{align*}
$$

> [!NOTE]
> If we define $G(M, x) = 0$ when $x < 0$, then we can also compute both CDF
> and PMF with $j = K$.

From $p_i(j)$ we can compute $E[N_i]$:

$$
\begin{align*}
  E[N_i] &= \sum_{j = 1}^{K} j \cdot p_i(j) \\
  &= \sum_{j = 1}^{K} j \cdot \frac{p_i^j}{G(M-K)} \cdot [G(M, K -j) - \rho_i
\cdot G(M, K - (j + 1))] \\
  &\vdots && \text{For full steps, see the official notes} \\
  &= \frac{1}{G(M, K)} \cdot \left[\sum_{h=1}^{K} p_i^h \cdot G(M, K - h) \right]
\end{align*}
$$

Similarly, we can compute **joint probabilities** for two or more SCs (e.g.,
$P{N \geq j, N_l \geq m}$), by setting apart $j$ jobs at $SC_i$ and
$m$ jobs at $SC_l$, and then repeating the same reasoning of Buzen's
algorithm, obtaining the following result:

$$
  P\Set{N_i \ge j, N_l \ge m} = \frac{G(M, K - (j + m)}{G(M, K)} \cdot \rho_i^j
\cdot \rho_l^m
$$

Likewise, we can compute the **utilization of one or more SCs** are busy:

$$
\begin{align*}
  U_i &= P\Set{N_i \geq 1} = \rho_i \cdot \frac{G(M, K - 1)}{G(M, K)} \\
  U_{i,l} &= P\Set{N_i \geq 1, N_l \geq 1} = \rho_i \cdot \rho_l \cdot
\frac{G(M, K - 2)}{G(M, K)}
\end{align*}
$$

The throughput of a busy $SC_i$ is equal to $\mu_i$, hence:

$$
\gamma_i = \mu_i \cdot U_i = \frac{G(M, K-1)}{G(M, K)} \cdot \mu_i \cdot \rho_i
$$

Last, but not least, the response time can be computed through Little's Law, as:

$$
E[R_i] = \frac{E[N_i]}{\gamma_i} = \frac{1}{e_i \cdot G(M, K - 1)} \cdot
  \left[\sum_{h=1}^{K} p_i^h \cdot G(M, K - h) \right]
$$

### 2.5.5. Example: CJN with 5 SCs and 8 jobs

> Consider a CJN with $M = 5$ idential SCs in a tandem, having $K = 8$
> circulating jobs.
>
> Compute:
>
> 1. The _Mean Number of Jobs_ at each SC
> 1. The _Mean Response Time_ and the _Mean Circuit Time_ for each SC
> 1. The probability that **all SCs** are simultaneously busy

<img class="" src="./images/qn/cjn-5-sc-8-jobs.png"
      alt="CJN with 5 SCs and 8 jobs"/>

The routing for this network is:

$$
\mathbf{\underline{\Pi}} = \begin{bmatrix}
  0 & 1 & 0 & 0 & 0 \\
  0 & 0 & 1 & 0 & 0 \\
  0 & 0 & 0 & 1 & 0 \\
  0 & 0 & 0 & 0 & 1 \\
  1 & 0 & 0 & 0 & 0
\end{bmatrix} \qquad \qquad
\mathbf{\underline{e}} = \begin{bmatrix}
  k \\
  k \\
  k \\
  k \\
  k
\end{bmatrix}
$$

Thus, we may set $e_i = \mu$, which leads to having:

$$
\mathbf{\underline{\rho}} = \begin{bmatrix}
  1 \\
  1 \\
  1 \\
  1 \\
  1
\end{bmatrix}
$$

This means that the SS probabilities will be **uniform**:

$$
p_{\underline{n}} = \frac{1}{G(5, 8)} \cdot \prod_{i=1}^{M} 1^{n_i} =
  \frac{1}{G(5, 8)}
$$

Moreover, in this particular case it is also easy to compute $G(5, 8)$ by its
definition:

$$
G(M, K) = \sum_{\underline{n} \in \varepsilon} \prod_{i=1}^{M} 1^{n_i} =
  \vert \varepsilon \vert = \binom{K + M - 1}{M - 1} = \binom{12}{4} = 495
$$

However, we still run Buzen's algorithm, both as a _cross-check_ and because _we
need intermediate values_ to compute the performance indexes

<img class="30" src="./images/qn/buzen-convolution-algorithm-5-sc-8-jobs.png"
      alt="Buzen's Convolution Algorithm for CJN with 5 SCs and 8 jobs"/>

Now, we can compute the _Mean Number of Jobs_ at each SC:

$$
\begin{align*}
E[N_i] &= \frac{1}{G(M, K)} \cdot \left[\sum_{h=1}^{K} p_i^h \cdot G(M, K - h)
\right] \\
  &= \frac{1}{G(M, K)} \cdot \left[\sum_{h=1}^{K} G(M, K - h) \right] \\
  &\vdots \\
  &= \frac{8}{5}
\end{align*}
$$

> [!NOTE]
> This result could have been obtained by symmetry: since all the SCs are identical,
> the _Mean Number of Jobs_ at each SC **must be the same** and its sum must be
> equal to the total number of jobs in the network, i.e. $K = 8$.

The utilization of each SC is:

$$
U_i = P\Set{N_i \geq 1} = \rho_i \cdot \frac{G(M, K-1)}{G(M, K)} =
  \frac{330}{495} = \frac{2}{3}
$$

Thus, the throughput of each SC is:

$$
\gamma_i = \mu_i \cdot U_i = \frac{2}{3} \cdot \mu
$$

Meaning that the _Mean Response Time_ at each SC is:

$$
E[R_i] = \frac{E[N_i]}{\gamma_i} = \frac{8/5}{2/3 \cdot \mu}
= \frac{12}{5 \cdot \mu} = \frac{12}{5} \cdot E[t_s]
$$

Thus, the _Mean Circuit Time_ is:

$$
E[\text{circuit time}] = M \cdot E[R_i] = 5 \cdot \frac{12}{5} \cdot E[t_s] =
12 \cdot E[t_s]
$$

This result has an intuitive explanation: each job has to be served **$M$
times** in a full circuit.
While traveling along the circuit it will find ahead of itself **other $K - 1$ jobs**.

Therefore, the average cycle time should be $M + K - 1 = 8 + 5 - 1 = 12$

Lastly, the probability that all the SCs are simultaneously busy is:

$$
\frac{G(M, K - M)}{G(M, K)} \cdot \prod_{i=1}^{M} \rho_i =
  \frac{G(5, 3)}{G(5, 8)} \cdot 1^5 = \frac{35}{495} = \frac{7}{99}
$$

## 2.6. Classed Queueing Networks

The fact that OJN and CJN have **probabilistic routing** is somewhat unpleasant.

Quite often, systems that we would like to model have _flows and routes_ rather
that _probabilistic routing_.

This kind of QNs offer service to **several classes of jobs**, with each route
depending **on a different class**.

For example, we could have a _computer network_ composed of several flows which
traverse a number of routers. In this case, each flow will have its own
**fixed** route, potentially different from the others.

The same model can be also used to represent a _manufacturing system_ with
several products, each of which has its own assembly line.

In this case, we would model product lines as **classes of jobs**, assembly
points as **service centers** and the consequence of assembly points to be
visited as a **fixed per-class route**.

<figure class="">
<img class="100" src="./images/qn/classed-queueing-network.png"
      alt="Classed Queueing Network Example"/>
<figcaption>

We have two flows: the first $R_1$ traverses $SC_1 \to SC_2 \to SC_3$, while the
second $R_2$ traverses $SC_3 \to SC_2 \to SC_4 \to SC_5$.

</figcaption>
</figure>

In this case, there is _no probabilistic routing_, meaning that **all jobs**
belonging to flow 1 will follow $R_1$, and all packets belonging to flow 2 will
follow $R_2$.

In this case _Jackson's hypothesis_ of Markovian routing **does not hold anymore**.

Instead, if we assume that **routing probabilities depend on the class of a job**,
we can just assign different classes to each flow, and write down one routing
matrix for each class.

In the case of the image above:

$$
\mathbf{\underline{\Pi}_1} = \begin{bmatrix}
  0 & 1 & 0 & 0 & 0 \\
  0 & 0 & 1 & 0 & 0 \\
  0 & 0 & 0 & 0 & 0 \\
  0 & 0 & 0 & 0 & 0 \\
  0 & 0 & 0 & 0 & 0 \\
\end{bmatrix} \qquad \qquad
\mathbf{\underline{\Pi}_2} = \begin{bmatrix}
  0 & 0 & 0 & 0 & 0 \\
  0 & 0 & 0 & 1 & 0 \\
  0 & 1 & 0 & 0 & 0 \\
  0 & 0 & 0 & 0 & 1 \\
  0 & 0 & 0 & 0 & 0 \\
\end{bmatrix}
$$

### 2.6.1. Isolation

The problem is now to understand how to express the state of a SC given that
not only we have the number of jobs in the systems, but also that jobs belong
to different classes.

For this reason, we need a _new notation_ to describe a state:

$$
S = \left(c^{(1)}, c^{(2)}, \ldots, c^{(n)}\right)
$$

Meaning that job 1 is of class $c^{(1)}$, job 2 is of class $c^{(2)}$, and so on.

This implies that this next section will be notationally heavy, although conceptually
simple.

> [!NOTE]
> All the following result are given without proof.  
> If you need one, consult any QT book.

### 2.6.2. Classed MM1

> Take an **M/M/1** SC with $c$ classes $1, 2, \ldots, c$.
>
> Assume that the arrival process of each class $j$ are _independent_, and call
> $lambda^{(j)}$ their arrival rate.
>
> Let $\lambda = \sum_{j=1}^{c} \lambda^{(j)}$ be the total arrival rate, and
> $\rho = \frac{\lambda}{\mu}$ the total utilization.
>
> Then, if $\rho < 1$, we have:
>
> $$
> p_s = \frac{1}{\mu^n} \cdot \prod_{j=1}^{c} \lambda^{\left(n^{(j)}\right)}
> \cdot (1 - \rho)
> $$

In other words, to obtain the SS probability of a state $S$, we have to **multiply
the arrival rates** of the class that each job belongs to.
Everything else is unchanged with respect to the formula for an
un-classed M/M/1.

Note that:

1. If we have only one class, the above formula collapses to the classical
   M/M/1’s, meaning it only depends on the overall number of jobs
1. In a classed system, the probability **is the same for any two states with the
   same number of jobs per class, arranged in a different order**, since the product
   at the numerator is commutative.  
   Therefore, it depends only on the number of jobs of each class and not on their
   position in the queue.

This second property allow us to find a useful corollary:

> The probability that a classed M/M/1 SC has $n$ jobs overall is:
>
> $$
> P\Set{n \text{ jobs at } SC} = \rho^{n} \cdot (1 - \rho)
> $$

### 2.6.3. Classed OJNs

> In a classed OJN of M/M/1 SCs, as long as $\rho_i < 1$ $1 \le 1 \le M$,
> steady-state probabilities admit a product form:
>
> $$
> p_{\Set{S_1, S_2, \ldots, S_M}} = \prod_{i=1}^{M} p_{\Set{S_i}}
> $$
>
> Where $p_{S_i}$ are those of the previous theorem.

However, we do not know the arrival rates $\lambda_i$ at each SC, since they
depend on the routing probabilities and the arrival rates of each class.

Hence, we have a second part of this theorem:

> In order to compute $\lambda_i = \displaystyle\sum_{j=1}^c \lambda_i^{(j)}$, the
> arrival rate $\lambda_i^{(j)}$ of class $j$ jobs at $SC_i$ must be determined
> by solving $c$ \_times the per-class versions of arrival-rate equations:
>
> $$
> \mathbf{\underline{\lambda}}^{(j)} = \mathbf{\underline{Pi}}^{(j)T} \cdot \mathbf{\underline{\lambda}}^{(j)}
> $$

Which once again produces a corollary for the number of jobs:

> The probability of finding $\underline{n} = \left(n_1, n_2, \ldots, n_M\right)$
> jobs at the $M$ SCs of whichever class, has a product form:
>
> $$
> p_{\underline{n}} = \prod_{i=1}^{M} P\Set{n_i \text{ jobs at } SC_i} =
>   \prod_{i=1}^{M} \rho_i^{n_i} \cdot (1 - \rho_i)
> $$

This means that the only added complication when dealing with _classed OJNs_ is
that we have to compute the arrival rates **for each class individually**, and
then **aggregate them** into per-SC arrival rates.

All things considered, the analysis of _classed QNs_ is not conceptually more
difficult, but just requires a few more computations.

### 2.6.4. Exercise: Response times in a routed network

<img class="" src="./images/qn/classed-queueing-network-exercise.png"
      alt="Classed Queueing Network Exercise"/>

Let's take into consideration once again the exercise before:

- Flow 1 traverses $SC_1 \to SC_2 \to SC_3$, call it route $R_1$.
- Flow 2 traverses $SC_3 \to SC_2 \to SC_4 \to SC_5$, call it route $R_2$.

Our goal is to compute the **average end-to-end delay** for packets of each flow.

Calling $\gamma^{(i)}$ the arrival rate of each flow, we can immediately obtain
its values at each SC through visual inspection:

- Flow 1: $\lambda_1^{(1)} = \lambda_2^{(1)} = \lambda_3^{(1)} = \gamma^{(1)}$
  and $\lambda_4^{(1)} = \lambda_5^{(1)} = 0$
- Flow 2: $\lambda_3^{(2)} = \lambda_2^{(2)} = \lambda_4^{(2)} = \lambda_5^{(2)}
  = \gamma^{(2)}$ and $\lambda_1^{(2)} = 0$

Thus, we can compute the per-SC arrival rate values:

$$
\begin{align*}
  \lambda_1&=\lambda_1^{(1)}+\lambda_1^{(2)}=\gamma^{(1)}+0=\gamma^{(1)}\\
  \lambda_2&=\lambda_2^{(1)}+\lambda_2^{(2)}=\gamma^{(1)}+\gamma^{(2)}\\
  \lambda_3&=\lambda_3^{(1)}+\lambda_3^{(2)}=\gamma^{(1)}+\gamma^{(2)}\\
  \lambda_4&=\lambda_4^{(1)}+\lambda_4^{(2)}=0+\gamma^{(2)}=\gamma^{(2)}\\
  \lambda_5&=\lambda_5^{(1)}+\lambda_5^{(2)}=0+\gamma^{(2)}=\gamma^{(2)}
\end{align*}
$$

Assuming that $\lambda_i < \mu_i$ $\forall i$, the _mean number of jobs at each
SC_ is **finite**, hence the _Mean Response Time_ at each SC can be computed
with Little's Law:

$$
E[R_i] = \frac{\rho_i}{1 - \rho_1} \cdot \frac{1}{\lambda_i} =
  \frac{1}{\mu_i - \lambda_i}
$$

Therefore, we get:

$$
\begin{align*}
  E[R] &= \frac{1}{\mu_1 - \gamma^{(1)}} + \frac{1}{\mu_2 - (\gamma^{(1)} + \gamma^{(2)})}
  \frac{1}{\mu_3 - (\gamma^{(1)} + \gamma^{(2)})} && \text{Flow 1} \\
  E[R] &= \frac{1}{\mu_3 - (\gamma^{(1)} + \gamma^{(2)})} + \frac{1}{\mu_2 -
(\gamma^{(1)} + \gamma^{(2)})} + \frac{1}{\mu_4 - \gamma^{(2)}} +
\frac{1}{\mu_5 - \gamma^{(2)}} && \text{Flow 2}
\end{align*}
$$

> [!WARNING]
> We cannot obtain the same result modeling the above network as an OJN,
> since we would need to choose probabilities (namely $\pi_{2,4}$ and $\pi_{2,3}$)
> arbitrarily.  
> The probability that a packet leaving $SC_2$ is routed to $SC_3$ or $SC_4$ is
> **not probabilistic**, but it depends on its belonging to flow 1 or flow 2.
>
> Therefore, routing would **not be state-independent**, and we would not be able
> to use _Jackson's Theorem_.

## 2.7. Closing Remarks on Queueing Networks

All the QNs we have discussed so far have **service centers with FCFS queueing**.

In order to analyze FCFS QNs, we **require that _service times are exponential_**,
otherwise we simply cannot perform the analysis, since without exponential service
times there is no product form.

In practice, FCFS queueing is typical of:

- **Computer networks**: where jobs are packets and they are transmitted atomically
- **Human systems**: where jobs are in fact human beings, and they are served
  atomically too.

FCFS QNs (especially classed ones) are good models for the above systems.  
In a computer network, servers model the links between routers.
If packets have **constant size**, the _exponential service time hypothesis
does not hold_, yet the results we obtain through Markovian analysis
(e.g., $E[R]$) can still be useful as **upper bounds** of those we would compute
in the real systems.

Therefore, QT may give us interesting results _even when its hypotheses are not
met_.

Even **class-dependent routing** is a nice modeling tool, since it allows us to
model per-flow network routing.

The assumption that the service time depends on the server, and not on the class,
is somewhat limiting. We would like to have **class-dependent service times**, but
unfortunately these models do not allow it.

> [!NOTE]
> We have dealt with **open classed QNs** only, however the product form extends
> to **closed classed QNs**, and to **mixed classed QNs** (i.e., those that are
> open with respect to one class and closed with respect to another).
>
> These generalizations can be found on most QT books.
