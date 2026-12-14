---
title: "Slow and missing clients: when the round cannot wait"
date: 2026-12-14
type: article
topics: [federated-learning, machine-learning, iot-edge]
tags: ["Federated learning", "Stragglers", "System heterogeneity", "Client selection", "Asynchronous federated learning", "FedBuff"]
description: "Why some clients answer late and others never answer, what it costs to wait for them or to drop them, and how client selection, lighter workloads and asynchronous aggregation keep federated training moving."
series: fl-challenges
part: 4
---

Federated averaging (FedAvg) describes a tidy round. The server picks some clients. Each of them trains the model and sends an update back. The server averages the updates and starts again.

Real clients are not tidy. Some answer late, because their processor is weak or their connection is poor. Some start the round and never finish it, because the user picked up the phone. Some are not there at all: the phone is in a pocket, the satellite is below the horizon.

The previous post left a warning: a synchronous round lasts as long as its slowest client, and no compressor fixes that. This post is about those clients: why they are slow or missing, what it costs to wait for them or to drop them, and how to keep federated learning (FL) moving anyway.

## Three kinds of trouble

Li et al. call the root cause systems heterogeneity [1]. Devices differ in hardware, network connection and battery level. Only a small fraction of them is active at any time, and an active device can drop out in the middle of a round. It helps to separate three cases.

| | What happens | Typical causes | What the server sees |
|---|---|---|---|
| **Slow client** (straggler) | It finishes, but late | Weak processor, slow uplink, a lot of local data | A round that drags on |
| **Dropout** | It starts and never finishes | The user picks up the phone, the battery runs low, the link breaks | A missing update |
| **Absent client** | It cannot be selected at all | Not idle, not charging, no free network; a satellite out of view | A population that changes with the hour |

![Three panels, each with a server at the top and one client at the bottom. Slow: an old phone with an hourglass, whose update is still on its way to the server. Dropout: a phone with an empty battery, whose upload line breaks before it reaches the server. Absent: a satellite below the horizon, grayed out, with no line to the server.](/images/blog/2026/slow-and-missing-clients-when-the-round-cannot-wait/fl-slow-kinds.jpg "Three ways a client lets a round down: it answers late, it never finishes, or it is not there to be selected.")

**Slow.** At Meta, Huba et al. looked at the training times of millions of phones on a language-modeling task [2]. The times spanned more than two orders of magnitude. In synchronous rounds of 1,000 clients, the average round lasted 21 times longer than the average client's training.

**Dropped.** In Google's production system, 6% to 10% of the devices in a round drop out, because of computation errors, network failures or changes in eligibility [3]. Dropouts are more frequent during the day, when people use their phones.

**Absent.** In the same system, phones train only when they are idle, charging and on an unmetered network such as Wi-Fi [3]. Most phones meet these conditions at night. For a population centered on the United States, Bonawitz et al. saw a fourfold difference between the lowest and the highest number of participating devices over 24 hours.

Satellites are absent by design. So et al. simulated a constellation of the company Planet Labs, with 191 satellites and 12 ground stations, in steps of 15 minutes [4]. Between 4 and 68 satellites were in contact with a ground station at any step. One satellite was connected during only 5 of the 96 steps of a day, another during 19. Energy is a second cause. In a typical 90-minute orbit, a satellite spends about 30 minutes in eclipse, with no solar power and only its battery to train on [5]. There is one consolation. A phone's absences are hard to predict, but a satellite's can be computed in advance from its orbit [5, 6].

These effects are not small. Yang et al. recorded the hardware and the availability of 136,000 smartphones and replayed FL on these traces [7]. Compared with the usual simulation, where every device is always available and equally fast, accuracy dropped by up to 9.2% and training took up to 2.32 times longer.

## The slowest client sets the pace

In a synchronous round, the server waits for every selected client. The round lasts as long as the slowest of them:

$$
T_{\text{round}} = \max_{k \in S_t} \left( T_k^{\text{down}} + T_k^{\text{train}} + T_k^{\text{up}} \right)
$$

Here $S_t$ is the set of clients selected in round $t$. For client $k$, the three terms are the times needed to download the model, to train it and to upload the update. The maximum is the problem. The more clients a round has, the more likely it is that one of them is very slow. And a client that drops out never answers, so without a time limit the round never ends.

Each family of fixes in this post changes one piece of this formula, or repairs what such a change breaks. A deadline caps the maximum. Client selection changes $S_t$. A lighter job shrinks the terms of the slow clients. Asynchronous FL removes the maximum altogether. The last two families deal with the clients that were left out: one corrects the average, the other plans around absences that can be predicted.

![The federated learning round: a server at the top and four clients at the bottom (a new phone, an old phone with an hourglass, a hospital and a satellite). Six numbered green tags show where each family of fixes acts: do not wait for everyone at a clock next to the server, pick clients on purpose on the lines going down to the clients, ask slow clients for less at the old phone, stop waiting at a small buffer next to the server, correct the average at the server, and plan around absences at the satellite.](/images/blog/2026/slow-and-missing-clients-when-the-round-cannot-wait/fl-slow-fixes.jpg "Six ways to deal with slow and missing clients, placed where they act in the round.")

One remark before the fixes: rounds are the wrong unit here. A method that needs fewer rounds can still be slower if each round waits longer. What counts is the wall-clock time to reach a target accuracy, and who the final model works for.

## Do not wait for everyone

The first reflex is a time limit. Google's server selects 130% of the devices it needs. It closes the round when enough of them have reported, and it ignores the rest [3]. FedCS, by Nishio and Yonetani, decides before the round instead. Clients first report their resources, such as their channel state and their computing capacity. The server then selects as many clients as can finish before a deadline [8].

This is simple, and production systems rely on it. It has two costs.

**Wasted work.** In Google's logs, 75% of the device sessions ended with an accepted update. Another 22% trained to the end and uploaded, but the server rejected their result because the reporting window had closed. And 2% were interrupted [3]. More than one session in five computed an update that nobody used.

**Bias.** The clients that get dropped are not a random sample, and their data differ from everyone else's. This is the problem of data that are not independent and identically distributed (non-IID), the topic of an earlier post, in a new form. Li et al. point out that dropping stragglers implicitly increases statistical heterogeneity [9].

Huba et al. measured this bias at Meta, on a next-word prediction model trained on a population of almost 100 million Android phones [2]. Slow phones were often the phones with the most training examples. The table gives the test perplexity (lower is better) after one million client updates.

| Training mode | All clients | Clients with the most data (99th percentile) | Training time |
|---|---|---|---|
| Synchronous, no over-selection | 68.38 | 47.82 | 130.6 hours |
| Synchronous, 30% over-selection | 72.97 | 73.24 | 18.6 hours |
| Asynchronous | 57.32 | 38.51 | 18.3 hours |

Over-selection cut the training time from 131 hours to 19. But for the clients with the most data, perplexity rose by 53%. The model got worse for the users it had the most to learn from. The asynchronous run, explained below, was just as fast and did not show this bias.

The bias is also social. Bonawitz et al. note that training only on charging phones with an unmetered connection can leave whole populations out: in some countries, most people rarely have access to such a network. Their system also ran only on phones with at least 2 gigabytes (GB) of memory [3]. The devices that answer fastest tend to be newer ones, and so correlate with socioeconomic status [10]. Maeng et al. showed on real recommendation data that a device's tier and its data are tightly linked. When this link is ignored, the fairness impact of an optimization can be understated by up to 41 times [11].

## Choose the clients, fit the work

**Pick clients on purpose.** FedAvg samples clients at random. Guided selection does better on the clock. Oort, by Lai et al., scores each client on two things: a statistical utility, estimated from its recent training loss, and a penalty if it is too slow for the desired round duration [12]. It also keeps exploring clients it has not tried. Compared with existing selection mechanisms, Oort improved time-to-accuracy by 1.2 to 14.1 times and final accuracy by 1.3% to 9.8%. TiFL sorts clients into tiers by response time and builds each round from a single tier, so that fast clients do not wait for slow ones [13].

The risk is the bias seen above. The Oort authors saw it in their own experiments. Picking only the fastest clients shortens each round, but it can take more rounds than random selection, because the data of these clients is already overrepresented [12]. Satellites have their own version: a ground station that always picks the satellites it sees most often fits the model to their orbits [5].

**Ask slow clients for less.** Instead of dropping a slow client, give it a job it can finish.

*Fewer steps.* FedProx lets each device do the amount of local work it can afford, and it uses the partial result [9]. When 90% of the devices could not finish their local epochs, FedProx beat FedAvg, which dropped them, by 22 points of test accuracy on average. Unequal work has a catch, seen in the post on non-IID data. When clients run different numbers of local steps, plain averaging converges to the optimum of a mismatched objective. FedNova normalizes each update by its number of steps [14].

*A smaller model.* HeteroFL gives each client a narrower copy of the network, sized to what the client can run. The server averages each parameter over the clients that trained it [15]. FjORD trains with ordered dropout, so that a narrower sub-model can be cut out of the network without retraining [16]. Both always cut the same part of the model. FedRolex rolls the cut through the model from round to round, so that all parts of the global model are trained evenly [17].

*A smaller adapter.* For foundation models, the knob is the rank of low-rank adaptation (LoRA), seen in the two previous posts. With one rank for everybody, the weakest device sets the rank of all. Bai et al. call this the bucket effect [18]. HetLoRA lets each device train the rank it can afford and merges the adapters with a sparsity-weighted average [19]. FlexLoRA averages the full updates rebuilt from the adapters, then uses a singular value decomposition (SVD) to give every client an adapter of its own rank [18]. FLoRA stacks the adapters instead of averaging them [20].

A lighter job keeps slow clients in the game. But these clients now shape only a part of the model, or shape it less. Maeng et al. warn that such optimizations can still be unfair when weak devices hold different data [11].

## Stop waiting: asynchronous FL

The most radical fix removes the round. In asynchronous FL, a client reports whenever it is done, and another client can start at once. Nobody waits for anybody.

![Three timelines, each with a fast, a medium and a slow client drawn as horizontal bars. Wait for all: the server updates the model only when the slow client finishes, and the two other clients sit idle. Deadline: the server updates at a fixed time, and the slow client's work is dropped. Asynchronous: every client starts again as soon as it finishes, the server updates the model after every few arrivals, and the slow client's update arrives stale.](/images/blog/2026/slow-and-missing-clients-when-the-round-cannot-wait/fl-slow-async.jpg "Three answers to a slow client: wait for it, drop it, or stop waiting. Each has its price: idle time, lost work or stale updates.")

**FedAsync.** Xie et al. update the global model at every arrival [21]. The server mixes the arriving model into the global one, with a weight that shrinks with its staleness: the number of server updates that took place while the client was training.

**FedBuff.** Updating at every arrival has two drawbacks. A single client moves the global model. And the server handles each update on its own, so secure aggregation, which reveals only sums, cannot protect it. FedBuff, from Meta, stores the arriving updates in a buffer and applies them together once $K$ of them are there [22]. $K = 10$ worked well across its authors' benchmarks. An update with staleness $\tau$ is down-weighted by $1/\sqrt{1+\tau}$. Since the server only needs the sum of the buffer, secure aggregation and differential privacy apply again. Counted in client updates needed to reach a target accuracy, FedBuff was 3.3 times more efficient than synchronous FL, and up to 2.5 times more efficient than FedAsync.

**In production.** Meta's Papaya system runs FedBuff on millions of phones [2]. In the table above, its asynchronous run was as fast as over-selection, without the bias against slow clients. With many clients training at the same time, asynchronous FL reached the target loss 5 times faster than synchronous FL, with almost 8 times less communication.

**The catch.** Asynchrony does not make slow clients fast. It only stops waiting for them. Their updates arrive stale, computed on a model that the server has already left behind. And fast clients report more often, so the model leans toward their data. Zhang et al. saw this with FedBuff: fast devices took part in many more aggregations than the others, and accuracy dropped [23]. Their fix, TimelyFL, adapts each client's workload so that more clients report in time. Chang et al. call the effect heterogeneity amplification [24]. A study at Google found that FedAvg, FedAdam and FedBuff all struggle to learn from clients that report with long delays [25].

Theory caught up only recently. Ringleader ASGD, presented at ICLR 2026, is the first asynchronous method proven to reach optimal time complexity when workers differ in both speed and data [26]. It collects at least one gradient from every worker before each batch of updates, and no worker sits idle in the meantime.

## Make up for the missing

Deadlines, selection and asynchrony all decide who takes part. The last two families accept that some clients will be missing, and they correct for it.

**Reweight.** FedAvg assumes that every device is equally likely to take part in a round and to complete it [3]. When some clients take part more often than others, Wang and Ji show that FedAvg minimizes a different objective from the intended one [27]. Their method, FedAU, estimates how often each client participates, from the average interval between its participations, and weights its update by the inverse. A client that is rarely there counts for more when it is.

**Remember.** MIFA (memory-augmented impatient federated averaging) keeps the latest update of every device on the server [28]. When a device is missing, the server uses its stored update instead. The server never waits, and the average stays balanced. The price is memory: one stored update per device. FedAWE and its 2026 successor, FedSWE, avoid this cost. They make up for missed rounds with little extra memory, even when availability patterns change over time [29, 30].

**Day and night.** Availability follows the clock, and so do the data. Local time maps to longitude, so the phones that train at a given hour come mostly from one part of the world [10]. Eichner et al. showed that this cyclic pattern can slow stochastic gradient descent (SGD) down considerably, and that a single shared model cannot escape the slowdown [31]. Their fix is plural: one model per block of the cycle, such as a day model and a night model.

**Plan ahead.** A satellite's absences are written in its orbit, so the server can plan around them. The satellite FL literature offers three tools [5]. Select the satellites whose next contact window is long enough for a whole round. Let a satellite with no ground station in view relay its update to a neighbor over an inter-satellite link. And fit each satellite's local work to the energy it has left before the next eclipse.

FedSpace shows what planning buys [4]. In So et al.'s simulation, synchronous FL needed 45.8 days to train an image classifier, because satellites with few contacts kept the others idle. Fully asynchronous FL did not reach the target accuracy: its updates were too stale. FedSpace computes the future contacts from the orbits and times each aggregation to balance idle satellites against stale updates. It reached the same accuracy 43.1 days sooner than synchronous FL, and 1.7 days sooner than FedBuff. AsyncFLEO moves the server instead. High-altitude platforms (HAPs) act as servers, and stale models are discounted [32].

## The same problem in data centers

The previous post showed how the tools of FL now train large language models (LLMs) across data centers. The stragglers came along. At that scale, hardware failures are routine, and in classic data-parallel training a single failure or a single slow machine can stall the whole system [33].

Liu et al. studied asynchronous local SGD, the data-center name of asynchronous FedAvg, for language models [34]. Done naively, it needed more steps than the synchronous version, although it updated the global model more often. The main culprit was server momentum applied to stale updates. The fix should look familiar: a delayed momentum update, and fewer local steps for slower workers. With both, asynchronous training matched synchronous training per update and beat it on the clock.

Decoupled DiLoCo (April 2026) turns these ideas into a full system [33]. Learners train on their own. A central synchronizer merges their updates as soon as a minimum quorum has reported, waits a short grace window for latecomers when time allows, and weights each learner by the number of tokens it has processed. The authors name the FL roots themselves: the quorum is analogous to the over-selection of Bonawitz et al., the token weighting resembles FedNova, and the asynchronous design is close to Papaya. Under an aggressive rate of simulated hardware failures, 88% of the cluster kept doing useful work, against 58% for data-parallel training that carries on without its failed chips.

## The reality check

**Slow clients are often simulated badly.** Many papers count rounds and model slow clients with random delays. FedScale showed that benchmarks without real device traces give overly optimistic results [35], and the smartphone study above measured the gap [7]. Random delays also miss the link between a device's speed and its data, which is where the bias comes from [2, 11].

**Fast and fair pull apart.** With over-selection, synchronous FL resists stragglers. Without it, synchronous FL is unbiased. Huba et al. conclude that it cannot be both [2]. Deadlines, tiers and utility-based selection all push toward the users who own good devices. So report accuracy for the slow clients too, not only the average.

**Slow and missing clients strain the privacy tools.** Secure aggregation must survive dropouts, and in the classic protocols the cost of doing so grows with the number of dropped users [36]. Asynchronous FL asks for more: Papaya runs its asynchronous secure aggregation inside a trusted execution environment (TEE) [2]. Differential privacy works best when each round is a uniformly random sample of the clients, which a server cannot guarantee when clients come and go. DP-FTRL, a differentially private version of the follow-the-regularized-leader algorithm, was designed to work without this assumption [37].

**Absent is not slow.** A slow client delays its update. An unavailable client pauses altogether, and asynchronous FL alone does not bring it back. Garg et al. treat availability as a first-class signal in their orchestrator, FeLiX. On traces with low availability, they report up to 2.37 times less wall-clock time to a target accuracy than synchronous and asynchronous baselines [38].

**Every fix is a trade.** Deadlines waste work and bias the model. Selection trades diversity for speed. Lighter jobs complicate the aggregation. Asynchrony brings staleness. Reweighting and memory need estimates or storage. Planning needs absences that can be predicted. The right mix depends on who the clients are: phones that may never come back, hospitals that always do, or satellites that come back on schedule.

## What to remember

> **Key takeaways**
>
> - Clients let a round down in three ways: they are slow, they drop out, or they are absent. Phones do all three. Satellites are absent on schedule.
> - A synchronous round lasts as long as its slowest client. The right metric is the wall-clock time to a target accuracy, not the number of rounds.
> - Deadlines and over-selection are the standard answer. They waste the work of late clients, and they bias the model, because slow clients hold different data.
> - Better answers pick clients on purpose, give slow clients a lighter job (fewer steps, a narrower model, a lower LoRA rank), or stop waiting with buffered asynchronous aggregation.
> - Asynchronous FL is fast and runs in production. But its updates arrive stale, and fast clients weigh more.
> - Missing clients can be corrected for, by reweighting or by memory. Predictable absences, as in satellite constellations, can be planned around.
> - The same problem, with the same fixes, now shows up when LLMs are trained across data centers.

## Going further

For how system constraints bias FL, read Kairouz et al. [10]. For the view from production, read Bonawitz et al. [3] and Papaya [2]. For surveys, see Xu et al. on asynchronous FL [39] and Fu et al. on client selection [40]. For satellites, see the satellite intelligence survey [5].

## References

1. T. Li, A. K. Sahu, A. Talwalkar, and V. Smith, "Federated learning: challenges, methods, and future directions," *IEEE Signal Processing Magazine*, vol. 37, no. 3, 2020. [arXiv:1908.07873](https://arxiv.org/abs/1908.07873)
2. D. Huba, J. Nguyen, K. Malik, R. Zhu, M. Rabbat, A. Yousefpour, C.-J. Wu, H. Zhan, P. Ustinov, H. Srinivas, K. Wang, A. Shoumikhin, J. Min, and M. Malek, "Papaya: practical, private, and scalable federated learning," in *Proc. MLSys*, 2022. [arXiv:2111.04877](https://arxiv.org/abs/2111.04877)
3. K. Bonawitz, H. Eichner, W. Grieskamp, D. Huba, A. Ingerman, V. Ivanov, C. Kiddon, J. Konečný, S. Mazzocchi, H. B. McMahan, T. Van Overveldt, D. Petrou, D. Ramage, and J. Roselander, "Towards federated learning at scale: system design," in *Proc. MLSys*, 2019. [arXiv:1902.01046](https://arxiv.org/abs/1902.01046)
4. J. So, K. Hsieh, B. Arzani, S. Noghabi, S. Avestimehr, and R. Chandra, "FedSpace: an efficient federated learning framework at satellites and ground stations," preprint, 2022. [arXiv:2202.01267](https://arxiv.org/abs/2202.01267)
5. Z. Lin, Z. Wang, Y. Zhang, Y. Wang, O. Aouedi, Z. Fang, J. Xu, J. Yang, V. N. Ha, Y. Liu, M.-S. Alouini, and S. Chatzinotas, "Satellite intelligence: distributed training, collaborative inference, and LLM adaptation in LEO constellations," preprint, 2026. [arXiv:2610.35282](https://arxiv.org/abs/2610.35282)
6. N. Razmi, B. Matthiesen, A. Dekorsy, and P. Popovski, "Ground-assisted federated learning in LEO satellite constellations," *IEEE Wireless Communications Letters*, vol. 11, no. 4, pp. 717–721, 2022. [arXiv:2109.01348](https://arxiv.org/abs/2109.01348)
7. C. Yang, Q. Wang, M. Xu, Z. Chen, K. Bian, Y. Liu, and X. Liu, "Characterizing impacts of heterogeneity in federated learning upon large-scale smartphone data," in *Proc. The Web Conference (WWW)*, 2021. [arXiv:2006.06983](https://arxiv.org/abs/2006.06983)
8. T. Nishio and R. Yonetani, "Client selection for federated learning with heterogeneous resources in mobile edge," in *Proc. IEEE ICC*, 2019. [arXiv:1804.08333](https://arxiv.org/abs/1804.08333)
9. T. Li, A. K. Sahu, M. Zaheer, M. Sanjabi, A. Talwalkar, and V. Smith, "Federated optimization in heterogeneous networks," in *Proc. MLSys*, 2020. [arXiv:1812.06127](https://arxiv.org/abs/1812.06127)
10. P. Kairouz, H. B. McMahan, et al., "Advances and open problems in federated learning," *Foundations and Trends in Machine Learning*, vol. 14, no. 1–2, 2021. [arXiv:1912.04977](https://arxiv.org/abs/1912.04977)
11. K. Maeng, H. Lu, L. Melis, J. Nguyen, M. Rabbat, and C.-J. Wu, "Towards fair federated recommendation learning: characterizing the inter-dependence of system and data heterogeneity," in *Proc. ACM RecSys*, 2022. [arXiv:2206.02633](https://arxiv.org/abs/2206.02633)
12. F. Lai, X. Zhu, H. V. Madhyastha, and M. Chowdhury, "Oort: efficient federated learning via guided participant selection," in *Proc. USENIX OSDI*, 2021. [arXiv:2010.06081](https://arxiv.org/abs/2010.06081)
13. Z. Chai, A. Ali, S. Zawad, S. Truex, A. Anwar, N. Baracaldo, Y. Zhou, H. Ludwig, F. Yan, and Y. Cheng, "TiFL: a tier-based federated learning system," in *Proc. ACM HPDC*, 2020. [arXiv:2001.09249](https://arxiv.org/abs/2001.09249)
14. J. Wang, Q. Liu, H. Liang, G. Joshi, and H. V. Poor, "Tackling the objective inconsistency problem in heterogeneous federated optimization," in *Proc. NeurIPS*, 2020. [arXiv:2007.07481](https://arxiv.org/abs/2007.07481)
15. E. Diao, J. Ding, and V. Tarokh, "HeteroFL: computation and communication efficient federated learning for heterogeneous clients," in *Proc. ICLR*, 2021. [arXiv:2010.01264](https://arxiv.org/abs/2010.01264)
16. S. Horváth, S. Laskaridis, M. Almeida, I. Leontiadis, S. I. Venieris, and N. D. Lane, "FjORD: fair and accurate federated learning under heterogeneous targets with ordered dropout," in *Proc. NeurIPS*, 2021. [arXiv:2102.13451](https://arxiv.org/abs/2102.13451)
17. S. Alam, L. Liu, M. Yan, and M. Zhang, "FedRolex: model-heterogeneous federated learning with rolling sub-model extraction," in *Proc. NeurIPS*, 2022. [arXiv:2212.01548](https://arxiv.org/abs/2212.01548)
18. J. Bai, D. Chen, B. Qian, L. Yao, and Y. Li, "Federated fine-tuning of large language models under heterogeneous tasks and client resources," in *Proc. NeurIPS*, 2024. [arXiv:2402.11505](https://arxiv.org/abs/2402.11505)
19. Y. J. Cho, L. Liu, Z. Xu, A. Fahrezi, and G. Joshi, "Heterogeneous LoRA for federated fine-tuning of on-device foundation models," in *Proc. EMNLP*, 2024. [arXiv:2401.06432](https://arxiv.org/abs/2401.06432)
20. Z. Wang, Z. Shen, Y. He, G. Sun, H. Wang, L. Lyu, and A. Li, "FLoRA: federated fine-tuning large language models with heterogeneous low-rank adaptations," in *Proc. NeurIPS*, 2024. [arXiv:2409.05976](https://arxiv.org/abs/2409.05976)
21. C. Xie, S. Koyejo, and I. Gupta, "Asynchronous federated optimization," preprint, 2019. [arXiv:1903.03934](https://arxiv.org/abs/1903.03934)
22. J. Nguyen, K. Malik, H. Zhan, A. Yousefpour, M. Rabbat, M. Malek, and D. Huba, "Federated learning with buffered asynchronous aggregation," in *Proc. AISTATS*, 2022. [arXiv:2106.06639](https://arxiv.org/abs/2106.06639)
23. T. Zhang, L. Gao, S. Lee, M. Zhang, and S. Avestimehr, "TimelyFL: heterogeneity-aware asynchronous federated learning with adaptive partial training," in *Proc. IEEE/CVF CVPR Workshops*, 2023. [arXiv:2304.06947](https://arxiv.org/abs/2304.06947)
24. X. Chang, M. Yao, S. V. Krishnamurthy, C. R. Shelton, A. Chakraborty, A. Swami, S. Oymak, and A. Roy-Chowdhury, "Mitigating participation imbalance bias in asynchronous federated learning," preprint, 2025. [arXiv:2511.19066](https://arxiv.org/abs/2511.19066)
25. A. Hard, A. M. Girgis, E. Amid, S. Augenstein, L. McConnaughey, R. Mathews, and R. Anil, "Learning from straggler clients in federated learning," preprint, 2024. [arXiv:2403.09086](https://arxiv.org/abs/2403.09086)
26. A. Maranjyan and P. Richtárik, "Ringleader ASGD: the first asynchronous SGD with optimal time complexity under data heterogeneity," in *Proc. ICLR*, 2026. [arXiv:2509.22860](https://arxiv.org/abs/2509.22860)
27. S. Wang and M. Ji, "A lightweight method for tackling unknown participation statistics in federated averaging," in *Proc. ICLR*, 2024. [arXiv:2306.03401](https://arxiv.org/abs/2306.03401)
28. X. Gu, K. Huang, J. Zhang, and L. Huang, "Fast federated learning in the presence of arbitrary device unavailability," in *Proc. NeurIPS*, 2021. [arXiv:2106.04159](https://arxiv.org/abs/2106.04159)
29. M. Xiang, S. Ioannidis, E. Yeh, C. Joe-Wong, and L. Su, "Efficient federated learning against heterogeneous and non-stationary client unavailability," in *Proc. NeurIPS*, 2024. [arXiv:2409.17446](https://arxiv.org/abs/2409.17446)
30. M. Xiang, S. Ioannidis, E. Yeh, C. Joe-Wong, and L. Su, "Resilience beyond stationary client unavailability: unlocking efficient and unbiased federated learning," *Journal of Machine Learning Research*, vol. 27, no. 173, 2026. [arXiv:2609.04763](https://arxiv.org/abs/2609.04763)
31. H. Eichner, T. Koren, H. B. McMahan, N. Srebro, and K. Talwar, "Semi-cyclic stochastic gradient descent," in *Proc. ICML*, 2019. [arXiv:1904.10120](https://arxiv.org/abs/1904.10120)
32. M. Elmahallawy and T. Luo, "AsyncFLEO: asynchronous federated learning for LEO satellite constellations with high-altitude platforms," in *Proc. IEEE BigData*, 2022. [arXiv:2212.11522](https://arxiv.org/abs/2212.11522)
33. A. Douillard, K. Rush, Y. Donchev, Z. Charles, et al. (Decoupled DiLoCo Team, Google DeepMind and Google Research), "Decoupled DiLoCo for resilient distributed pre-training," preprint, 2026. [arXiv:2604.21428](https://arxiv.org/abs/2604.21428)
34. B. Liu, R. Chhaparia, A. Douillard, S. Kale, A. A. Rusu, J. Shen, A. Szlam, and M. Ranzato, "Asynchronous local-SGD training for language modeling," preprint, 2024. [arXiv:2401.09135](https://arxiv.org/abs/2401.09135)
35. F. Lai, Y. Dai, S. S. Singapuram, J. Liu, X. Zhu, H. V. Madhyastha, and M. Chowdhury, "FedScale: benchmarking model and system performance of federated learning at scale," in *Proc. ICML*, 2022. [arXiv:2105.11367](https://arxiv.org/abs/2105.11367)
36. J. So, C. He, C.-S. Yang, S. Li, Q. Yu, R. E. Ali, B. Guler, and S. Avestimehr, "LightSecAgg: a lightweight and versatile design for secure aggregation in federated learning," in *Proc. MLSys*, 2022. [arXiv:2109.14236](https://arxiv.org/abs/2109.14236)
37. P. Kairouz, B. McMahan, S. Song, O. Thakkar, A. Thakurta, and Z. Xu, "Practical and private (deep) learning without sampling or shuffling," in *Proc. ICML*, 2021. [arXiv:2103.00039](https://arxiv.org/abs/2103.00039)
38. D. Garg, N. Lakhani, D. Sanyal, M. Lee, A. Tumanov, and A. Gavrilovska, "Robust federated learning under real-world client churn," preprint, 2026. [arXiv:2607.06979](https://arxiv.org/abs/2607.06979)
39. C. Xu, Y. Qu, Y. Xiang, and L. Gao, "Asynchronous federated learning on heterogeneous devices: a survey," *Computer Science Review*, vol. 50, art. 100595, 2023. [arXiv:2109.04269](https://arxiv.org/abs/2109.04269)
40. L. Fu, H. Zhang, G. Gao, M. Zhang, and X. Liu, "Client selection in federated learning: principles, challenges, and opportunities," *IEEE Internet of Things Journal*, vol. 10, no. 24, pp. 21811–21819, 2023. [arXiv:2211.01549](https://arxiv.org/abs/2211.01549)
