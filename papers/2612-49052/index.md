# Information Freshness With Energy Harvesting and Rateless Coding

- Paper: [2612.49052](https://arxiv.org/abs/2612.49052v1)
- Authors: Subhankar Banerjee, Sennur Ulukus
- Published: 2026-12-30 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #0 · Score: 0.0000
- Topics: none

## Abstract

We consider a status update system consisting of a source, a sampler, a monitor, and an energy harvesting battery at the sampler. The capacity of the battery is $1$ unit of energy and the energy arrivals follow an independent and identically distributed (i.i.d.) Bernoulli process with parameter $p$. The sampler aims to sample fresh update packets from the source and transmit them to the monitor. The communication channel between the sampler and the monitor is error-prone, with the probability of successful transmission being $q$. Each update packet consists of $\ell$ sub-packets, where $\ell\geq2$. At time slot $t$, the sampler can transmit only one sub-packet. The transmitter employs a rateless coding scheme, under which the monitor successfully decodes an update packet after receiving $\ell$ coded sub-packets of that packet. Transmission of a sub-packet requires $1$ unit of energy. When there is no update packet available to transmit, the sampler has to decide whether to sample a fresh update packet or stay idle. When there is an update packet available for transmission and the battery has energy, the sampler has to decide whether to stay idle, transmit another sub-packet of the available packet, or drop that packet, sample a fresh packet and transmit its first sub-packet. We formulate this problem as a Markov decision process (MDP), and identify several structural properties of an optimal policy. We establish the existence of an optimal stationary policy and derive a lower bound of $\frac{\ell+0.11}{pq}$ on the optimal average age of the monitor. We propose a low-complexity policy with a threshold on the age of the monitor and a threshold on the age of the packet, and characterize its average age. With an appropriate choice of thresholds, the policy achieves an approximation factor of at most $\frac{3\ell-1}{2(\ell+0.11)}$.

## Summary (pipeline, original wording)

_No summary generated._
