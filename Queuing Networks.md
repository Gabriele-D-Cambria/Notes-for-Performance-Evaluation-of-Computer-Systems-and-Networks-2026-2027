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
\begin{align*}
  F_A(t) &= 1 - e^{-\lambda \cdot t} \\
  F_B(t) &= 1 - e^{-\mu \cdot t}
\end{align*}
@>>>
\begin{align*}
  L_A(s) &= \frac{\lambda}{\lambda + s} \\
  L_B(s) &= \frac{\mu}{\mu + s}
\end{align*}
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

> In a OJN, under the four hypothesis aboce, if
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

The latter inequality is trivial to explain, since the sum would consider our
job to **go exactly once through each SC**, which is **_completely untrue_**, since
with feedback loops it might pass through an SC more than once and/or not pass
at all through others if probabilistic splitting might happen.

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
