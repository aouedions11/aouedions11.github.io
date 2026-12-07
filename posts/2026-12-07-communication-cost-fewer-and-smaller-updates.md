---
title: "Communication cost: fewer and smaller updates"
date: 2026-12-07
type: article
topics: [federated-learning, machine-learning, networks]
tags: ["Federated learning", "Communication efficiency", "Quantization", "Sparsification", "Error feedback", "DiLoCo"]
description: "Why communication is the bottleneck of federated learning, how to send fewer and smaller updates, and how the same tricks now train large language models across data centers."
series: fl-challenges
part: 3
---

Federated learning (FL) moves the model instead of the data. The move is not free. In every round, the server sends the current model to the selected clients, and every client sends an update back. A training run repeats this hundreds or thousands of times.

Take a model the size of ResNet-50. One update in 32-bit floating point weighs about 100 megabytes (MB) [1]. With 100 clients per round and 1,000 rounds, the clients upload about 10 terabytes in total. On a phone, that means a data plan and a battery. On a satellite, it competes with the images the satellite was launched to send. Communication decides what can be trained at all.

The previous post was about what the clients' data look like. This one is about the pipe between the clients and the server. It covers why the pipe is narrow, how to send fewer and smaller updates, and why the same tricks now train some of the largest language models (LLMs) across continents.

## Why the link is the bottleneck

Inside a data center, machines talk over fast, dedicated links. Federated clients do not.

- **Phones.** Internet connections are asymmetric. The uplink is usually much slower than the downlink [2], and updates travel up. Phones also train only when the user will not notice. In Google's Gboard keyboard, phones joined training only when they were charging, on an unmetered network and idle [3]. The next-word model they trained had 1.4 million parameters [3]. That is tiny by today's standards.
- **Satellites.** A satellite in low Earth orbit (LEO) sees a given ground station for only a few minutes per pass [4]. These windows are too short to download everything the satellite captures, which is why learning on board is attractive in the first place [5]. But every round still has to fit its updates into them.
- **Organizations.** Hospitals and network operators have better links, but they train larger models. The labs that train the largest language models hit the same wall when they spread one training run over several poorly connected clusters of accelerators [6].

## The communication bill

The upload traffic of a training run is roughly the product of three numbers:

$$
\text{upload traffic} \approx R \times S \times b
$$

Here $R$ is the number of rounds, $S$ the number of clients per round, and $b$ the size of one update. The download has the same form, with the size of the model that each client receives.

Each fix in this post lowers one of the three factors, or changes the path the traffic takes. The size $b$ is where modern models hurt most. The table gives the size of one update for a few well-known models, in megabytes or gigabytes (GB), and the time needed to send it at an example rate of 10 megabits per second (Mbit/s).

| Model | One update | Upload at 10 Mbit/s |
|---|---|---|
| Gboard next-word model, 1.4 million parameters [3] | 5.6 MB (32-bit) | 4.5 seconds |
| ResNet-50 image classifier [1] | 97 MB (32-bit) | 1.3 minutes |
| BERT-base, 110 million parameters [7] | 440 MB (32-bit) | 5.9 minutes |
| Llama 3 8B, full model [8] | 16 GB (16-bit) | 3.6 hours |
| Llama 3 8B, low-rank adaptation (LoRA) of rank 16 [8, 9] | 84 MB (16-bit) | 1.1 minutes |

The last row counts LoRA matrices of rank 16 on every linear layer of the 32 Transformer blocks of Llama 3 8B: about 42 million parameters, or 0.5% of the model. A full update of the 8-billion-parameter model would keep a 10 Mbit/s uplink busy for more than three hours, in every round. At the other extreme, a method shown below sends less than 18 kilobytes per round for a language model with 3.4 billion parameters.

![The federated learning round: a server at the top, a base station in the middle, and four clients at the bottom (a phone, a hospital, a satellite and a car). Purple dotted lines carry the model down, orange dotted lines carry updates up. Six numbered green tags show where traffic can be cut: more local steps at the clients' training, fewer clients per round at the server, fewer bits and fewer numbers on the upload lines, lighter downloads on the download lines, and a shorter path at the base station.](/images/blog/2026/communication-cost-fewer-and-smaller-updates/fl-comm-fixes.jpg "Six places to cut the traffic of a federated learning round.")


## Send fewer updates

**Fewer rounds: more local work.** The first fix is the one federated averaging (FedAvg) is built on. Instead of sending one gradient per round, each client runs several epochs of stochastic gradient descent (SGD) on its own data and sends the result. McMahan et al. reported 10 to 100 times fewer communication rounds than synchronized SGD [10]. There is theory behind it. On convex problems, Stich proved that local SGD, which averages models only once in a while, converges as fast as mini-batch SGD for the same number of gradient computations. Yet it needs up to $\sqrt{T}$ times fewer communication rounds, where $T$ is the total number of steps [11].

The catch is the topic of the previous post. When the clients' data are not independent and identically distributed (non-IID), more local steps mean more client drift. Local work buys communication with accuracy, and the exchange rate depends on how different the clients are.

**Fewer clients per round.** FedAvg already samples only a fraction of the clients in each round [10]. Fewer clients per round means less traffic per round, but a noisier average. Which clients to pick, and what to do with those that never answer, is the subject of the next post.

## Send smaller updates

Most of the research targets $b$. An update is a long vector of 32-bit numbers. There are two ways to shrink it: use fewer bits per number, or send fewer numbers.

![One model update drawn as a small grid of colored cells, then shrunk four ways. Quantize keeps every cell but with only a few color levels. Keep signs keeps only a plus or a minus in each cell. Top-k keeps the four strongest cells and leaves the others empty. Low-rank writes the grid as a tall thin column multiplied by a short wide row. A small error-memory box sends a curved arrow back to the client, labeled error feedback.](/images/blog/2026/communication-cost-fewer-and-smaller-updates/fl-comm-compression.jpg "Four ways to shrink one update. Error feedback keeps what was not sent and adds it to the next update.")



**Fewer bits: quantization.** Quantization rounds each entry to one of a few levels. Plain rounding is biased: entries smaller than half a step always become zero, and their information is lost for good. Stochastic rounding removes the bias. An entry that lies 30% of the way from one level to the next is sent as the upper level with probability 0.3, and as the lower level otherwise. On average, the server receives the true value. Quantized SGD (QSGD) builds on this idea and lets the user trade bits against convergence time: fewer bits per round, at the price of more variance [12]. For FL, Konečný et al. combined this kind of probabilistic quantization with random rotations, which reduce the quantization error, and with random subsampling [2]. In their CIFAR-10 experiments, their methods cut the total communication by two orders of magnitude. FedPAQ brings three ideas of this post together in one algorithm with convergence guarantees: periodic averaging, partial participation and quantized uploads [13].

**One bit: signs.** The extreme is one bit per entry: send only its sign. Sign compression is biased, and the bias matters. Karimireddy et al. give simple convex problems on which signSGD does not converge, and cases where it converges but generalizes worse than SGD [14].

**Fewer numbers: sparsification.** Most entries of an update are small. Top-k sparsification sends only the k largest entries and their positions. Lin et al. found that 99.9% of the gradient exchange in distributed SGD is redundant. Their deep gradient compression (DGC) shrank gradients 270 to 600 times without losing accuracy. A ResNet-50 gradient went from 97 MB to 0.35 MB [1]. It took four extra tricks to get there: momentum correction, local gradient clipping, momentum factor masking and warm-up training.

For FL, sparse ternary compression (STC) adds what DGC lacked [15]. It compresses the download as well as the upload. It sends each kept entry as a sign with one shared magnitude, and it compresses the result further with Golomb coding. In its authors' experiments, STC beat FedAvg when clients held non-IID data, trained with small batches, or took part rarely.

**Error feedback: keep what you did not send.** Signs and top-k throw information away in every round. The fix is older than FL. In 2014, Seide et al. quantized gradients to a single bit when training speech recognition models, at little or no loss of accuracy [16]. It worked only because each worker carried its quantization error forward and added it to its next gradient. This is error feedback. Nothing is lost for good; it is only delayed. Karimireddy et al. proved that SGD with error feedback converges at the same rate as plain SGD, whatever the compressor [14].

Error feedback has a weak spot in cross-device FL: it needs memory on the client, and a phone may take part only once in the whole training [17]. This is the same reason why SCAFFOLD suits phones poorly, as seen in the previous post. FetchSGD moves the memory to the server [17]. Clients compress their updates into a Count Sketch, a small random summary that can be added up. Because the sketch is linear, the server can sum the clients' sketches and keep both the momentum and the error accumulation inside the sketch.

**Smaller by design: structured and low-rank updates.** Instead of compressing a full update after training, a client can learn an update that is small from the start. Konečný et al. call these structured updates [2]. The update is forced to be low-rank, the product of two thin matrices, or sparse with a random mask that a shared seed can regenerate, so that only the nonzero values travel. Federated Dropout goes further: each client trains a smaller sub-model. Combined with lossy compression, it gave up to 14 times less server-to-client traffic, 28 times less upload and 1.7 times less local computation, without hurting the final model [18].

For foundation models, most federated fine-tuning methods already train small updates, through parameter-efficient fine-tuning [19]. LoRA, the best known, freezes the pre-trained weights and trains two small matrices in each layer. For GPT-3 175B, it cut the number of trainable parameters by 10,000 times [9]. In federated fine-tuning, clients send only these adapters: about 84 MB instead of 16 GB for Llama 3 8B in the table above. LoRA brings its own snag: averaging the two matrices separately is not the same as averaging their product.

**Seeds instead of weights.** FedKSeed pushes the idea to its limit [19]. It uses zeroth-order optimization, which estimates gradients from changes in the loss under random perturbations. The server and the clients share a fixed pool of random seeds that generate these perturbations. A client then only needs to exchange seeds and scalar gradients. A round costs each client less than 18 kilobytes (KB), download and upload together, for full-parameter tuning of language models with up to 3.4 billion parameters. With the largest of them, FedAvg moves 12.76 GB per round. The price is computation: to catch up with the global model, a client replays the accumulated scalar gradients, and the fixed pool of seeds limits this cost.

**And the download.** Most methods compress only the upload [15], since uplinks are the slower side [2]. But the server also sends the full model to every selected client, in every round. STC compresses both directions [15], and Caldas et al. send clients a compressed sub-model [18].

## Shorten the path

Some fixes do not shrink the update. They shorten its trip, or let the network do the averaging.

**Aggregate at the edge.** In client-edge-cloud FL, edge servers such as base stations average the models of nearby clients several times before the cloud averages the edge models. Liu et al. showed that this hierarchy reduces both the training time and the energy that end devices spend, compared with FL through the cloud alone [20]. Satellite constellations have their own version. Elmahallawy and Luo merge the models of the satellites in each orbit into one "orbital model" before it goes to the ground station, which cuts the number of rounds needed [4]. A satellite with no ground station in view can also relay its update to a neighbor over an inter-satellite link [5].

**Let the channel add.** Radio signals sent at the same time on the same frequencies add up in the air. Normally, that is interference. Over-the-air computation (AirComp) turns it into a feature [21]. All selected clients transmit their updates at once as analog signals, and the base station receives their sum, which is exactly what FedAvg needs. Zhu et al. proved that the latency saved over orthogonal frequency-division multiple access (OFDMA), where each client gets its own part of the spectrum, grows almost linearly with the number of devices. The price is physical. The signals must arrive with aligned power, so clients with poor channels, such as those far from the base station, have to be left out. Zhu et al. show a trade-off between how reliable each aggregated update is and how many updates get truncated.

## The same tricks now train LLMs across continents

FL started on phones. Its central idea, many local steps between rare synchronizations, now trains some of the largest models.

DiLoCo (distributed low-communication training), from Google DeepMind, is a variant of FedAvg [6]. Each worker is a cluster of accelerators. It runs many inner steps with the AdamW optimizer. Then the workers average their changes, and an outer optimizer, Nesterov momentum, applies the average. The outer step works like FedAvgM (FedAvg with momentum on the server), seen in the previous post. On the C4 dataset, DiLoCo with 8 workers matched fully synchronous training while communicating 500 times less.

![Four clusters of accelerators on different continents of a curved Earth. Each cluster runs many inner training steps on its own. After many local steps, each cluster sends a compressed change of its model up to an outer step with momentum, which sends the new model back down. The layout mirrors a federated learning round.](/images/blog/2026/communication-cost-fewer-and-smaller-updates/fl-comm-diloco.jpg "DiLoCo: federated averaging between data centers. Inner steps run locally, and an outer step with momentum merges them.")


The follow-ups pile more compression on top:

- **INTELLECT-1** (2024), a 10-billion-parameter model, was trained on 1 trillion tokens by up to 14 concurrent nodes on three continents, with 30 compute providers joining and leaving along the way. DiLoCo plus 8-bit quantization of the exchanged updates cut communication by 400 times compared with data-parallel training [22].
- **Streaming DiLoCo** (2025) synchronizes one fragment of the model at a time, overlaps communication with computation and quantizes the exchanged updates to 4 bits. At similar quality, it needs two orders of magnitude less bandwidth [23].
- **Scaling laws** (2025) show that, when well tuned, DiLoCo scales better with model size than data-parallel training [24].
- **Covenant-72B** (March 2026) is a 72-billion-parameter model pre-trained on about 1.1 trillion tokens over ordinary internet connections, by peers that could join or leave freely [25]. Its optimizer, SparseLoCo, sends only the largest 1.6% of entries in each block of 4,096, quantized to 2 bits, with error feedback [25, 26]. Each exchange was more than 146 times smaller than a dense one, and communication took about 70 seconds per 20-minute round [25].
- **Decoupled DiLoCo** (April 2026) drops the lock-step [27]. Learners train independently, and a central syncer merges their updates as soon as a minimum quorum has reported, so a slow or failed learner no longer stalls everyone. Its authors compare the quorum to over-provisioning in the client sampling of FL.

Two lessons carry back to FL. First, the toolbox is the same: local steps, server momentum, quantization, sparsification and error feedback. Second, it works best where FL is easiest. Data centers come back every round, so they can keep error-feedback memory and optimizer state. A phone may never come back. Cross-silo FL looks a lot like DiLoCo. Cross-device FL still needs stateless methods, such as FetchSGD.

## The reality check

**Fewer bytes is not the goal.** What matters is the time, and the energy, needed to reach a target accuracy. Compression saves bytes but costs computation. The INTELLECT-1 team had to write custom kernels so that 8-bit quantization would not become the bottleneck [22]. And a synchronous round lasts as long as its slowest client. No compressor fixes that.

**Compression adds noise.** Unbiased quantizers add variance, so training may need more rounds [12]. Biased compressors need error feedback, and error feedback needs memory. The saving per round must beat the cost of the extra rounds.

**Compression can clash with privacy.** Secure aggregation lets the server see only the sum of the updates. Each client adds random masks that cancel out in the sum. With top-k sparsification, each client keeps different positions, so the masks no longer cancel [28]. Worse, the kept positions can themselves reveal information about a client's data [29]. Quantization fits better: secure aggregation already works on integers, such as 16-bit values [30].

**Compression can clash with robustness.** Robust aggregation spots attackers by how far their updates lie from the others. Sparse updates weaken this. When clients' kept positions barely overlap, these distances lose their meaning, and attackers can hide behind that [31].

**Every fix is a trade.** Local steps cost accuracy under non-IID data. Compression costs computation, rounds or privacy. Hierarchies need edge servers, and AirComp needs tight control of the radio. The right choice depends on where the bottleneck really is: the uplink of a phone, the contact window of a satellite, or the link between two data centers.

## What to remember

> **Key takeaways**
>
> - Communication is often the bottleneck of FL. Uplinks are slow, phones train only when charging and on unmetered networks, and satellites see the ground for minutes.
> - Total traffic is roughly rounds × clients per round × update size. Every fix lowers one factor or shortens the path.
> - Local steps cut the number of rounds by 10 to 100 times, at the price of client drift when data are non-IID.
> - Quantization sends fewer bits per number. Sparsification sends fewer numbers. Biased compressors need error feedback, and error feedback needs memory that cross-device clients cannot keep.
> - For foundation models, train small updates instead of compressing big ones: LoRA adapters, or even random seeds.
> - The same toolbox now trains LLMs across data centers and over the internet. It works best where clients come back every round, as in cross-silo FL.
> - Fewer bytes is not the goal. Faster training at the same accuracy, privacy and robustness is.

## Going further

For the open problems, read Kairouz et al. [32]. For the classic FL toolbox, start with Konečný et al. [2] and STC [15]. For the data-center side, read DiLoCo [6] and Decoupled DiLoCo [27].

## References

1. Y. Lin, S. Han, H. Mao, Y. Wang, and W. J. Dally, "Deep gradient compression: reducing the communication bandwidth for distributed training," in *Proc. ICLR*, 2018. [arXiv:1712.01887](https://arxiv.org/abs/1712.01887)
2. J. Konečný, H. B. McMahan, F. X. Yu, P. Richtárik, A. T. Suresh, and D. Bacon, "Federated learning: strategies for improving communication efficiency," 2016. [arXiv:1610.05492](https://arxiv.org/abs/1610.05492)
3. A. Hard, K. Rao, R. Mathews, S. Ramaswamy, F. Beaufays, S. Augenstein, H. Eichner, C. Kiddon, and D. Ramage, "Federated learning for mobile keyboard prediction," 2018. [arXiv:1811.03604](https://arxiv.org/abs/1811.03604)
4. M. Elmahallawy and T. Luo, "Stitching satellites to the edge: pervasive and efficient federated LEO satellite learning," in *Proc. IEEE PerCom*, 2024. [arXiv:2401.15541](https://arxiv.org/abs/2401.15541)
5. Z. Lin, Z. Wang, Y. Zhang, Y. Wang, O. Aouedi, Z. Fang, J. Xu, J. Yang, V. N. Ha, Y. Liu, M.-S. Alouini, and S. Chatzinotas, "Satellite intelligence: distributed training, collaborative inference, and LLM adaptation in LEO constellations," preprint, 2026.
6. A. Douillard, Q. Feng, A. A. Rusu, R. Chhaparia, Y. Donchev, A. Kuncoro, M. Ranzato, A. Szlam, and J. Shen, "DiLoCo: distributed low-communication training of language models," preprint, 2023. [arXiv:2311.08105](https://arxiv.org/abs/2311.08105)
7. J. Devlin, M.-W. Chang, K. Lee, and K. Toutanova, "BERT: pre-training of deep bidirectional transformers for language understanding," in *Proc. NAACL-HLT*, 2019. [arXiv:1810.04805](https://arxiv.org/abs/1810.04805)
8. A. Grattafiori et al. (Llama Team, AI @ Meta), "The Llama 3 herd of models," 2024. [arXiv:2407.21783](https://arxiv.org/abs/2407.21783)
9. E. J. Hu, Y. Shen, P. Wallis, Z. Allen-Zhu, Y. Li, S. Wang, L. Wang, and W. Chen, "LoRA: low-rank adaptation of large language models," in *Proc. ICLR*, 2022. [arXiv:2106.09685](https://arxiv.org/abs/2106.09685)
10. H. B. McMahan, E. Moore, D. Ramage, S. Hampson, and B. Agüera y Arcas, "Communication-efficient learning of deep networks from decentralized data," in *Proc. AISTATS*, 2017. [arXiv:1602.05629](https://arxiv.org/abs/1602.05629)
11. S. U. Stich, "Local SGD converges fast and communicates little," in *Proc. ICLR*, 2019. [arXiv:1805.09767](https://arxiv.org/abs/1805.09767)
12. D. Alistarh, D. Grubic, J. Li, R. Tomioka, and M. Vojnovic, "QSGD: communication-efficient SGD via gradient quantization and encoding," in *Proc. NeurIPS*, 2017. [arXiv:1610.02132](https://arxiv.org/abs/1610.02132)
13. A. Reisizadeh, A. Mokhtari, H. Hassani, A. Jadbabaie, and R. Pedarsani, "FedPAQ: a communication-efficient federated learning method with periodic averaging and quantization," in *Proc. AISTATS*, 2020. [arXiv:1909.13014](https://arxiv.org/abs/1909.13014)
14. S. P. Karimireddy, Q. Rebjock, S. U. Stich, and M. Jaggi, "Error feedback fixes SignSGD and other gradient compression schemes," in *Proc. ICML*, 2019. [arXiv:1901.09847](https://arxiv.org/abs/1901.09847)
15. F. Sattler, S. Wiedemann, K.-R. Müller, and W. Samek, "Robust and communication-efficient federated learning from non-i.i.d. data," *IEEE Transactions on Neural Networks and Learning Systems*, vol. 31, no. 9, pp. 3400–3413, 2020. [arXiv:1903.02891](https://arxiv.org/abs/1903.02891)
16. F. Seide, H. Fu, J. Droppo, G. Li, and D. Yu, "1-bit stochastic gradient descent and its application to data-parallel distributed training of speech DNNs," in *Proc. Interspeech*, 2014. [doi:10.21437/Interspeech.2014-274](https://doi.org/10.21437/Interspeech.2014-274)
17. D. Rothchild, A. Panda, E. Ullah, N. Ivkin, I. Stoica, V. Braverman, J. Gonzalez, and R. Arora, "FetchSGD: communication-efficient federated learning with sketching," in *Proc. ICML*, 2020. [arXiv:2007.07682](https://arxiv.org/abs/2007.07682)
18. S. Caldas, J. Konečný, H. B. McMahan, and A. Talwalkar, "Expanding the reach of federated learning by reducing client resource requirements," 2018. [arXiv:1812.07210](https://arxiv.org/abs/1812.07210)
19. Z. Qin, D. Chen, B. Qian, B. Ding, Y. Li, and S. Deng, "Federated full-parameter tuning of billion-sized language models with communication cost under 18 kilobytes," in *Proc. ICML*, 2024. [arXiv:2312.06353](https://arxiv.org/abs/2312.06353)
20. L. Liu, J. Zhang, S. H. Song, and K. B. Letaief, "Client-edge-cloud hierarchical federated learning," in *Proc. IEEE ICC*, 2020. [arXiv:1905.06641](https://arxiv.org/abs/1905.06641)
21. G. Zhu, Y. Wang, and K. Huang, "Broadband analog aggregation for low-latency federated edge learning," *IEEE Transactions on Wireless Communications*, vol. 19, no. 1, pp. 491–506, 2020. [arXiv:1812.11494](https://arxiv.org/abs/1812.11494)
22. S. Jaghouar, J. M. Ong, M. Basra, F. Obeid, J. Straube, M. Keiblinger, et al., "INTELLECT-1 technical report," 2024. [arXiv:2412.01152](https://arxiv.org/abs/2412.01152)
23. A. Douillard, Y. Donchev, K. Rush, S. Kale, Z. Charles, Z. Garrett, G. Teston, et al., "Streaming DiLoCo with overlapping communication: towards a distributed free lunch," preprint, 2025. [arXiv:2501.18512](https://arxiv.org/abs/2501.18512)
24. Z. Charles, G. Teston, L. Dery, K. Rush, N. Fallen, Z. Garrett, A. Szlam, and A. Douillard, "Communication-efficient language model training scales reliably and robustly: scaling laws for DiLoCo," in *Proc. NeurIPS*, 2025. [arXiv:2503.09799](https://arxiv.org/abs/2503.09799)
25. J. Lidin, A. Sarfi, E. Miahi, Q. Anthony, S. Chauhan, E. Pappas, S. Dare, B. Thérien, and E. Belilovsky, "Covenant-72B: pre-training a 72B LLM with trustless peers over-the-internet," preprint, 2026. [arXiv:2603.08163](https://arxiv.org/abs/2603.08163)
26. A. Sarfi, B. Thérien, J. Lidin, and E. Belilovsky, "Overcoming the communication-performance tradeoff in LLM pretraining" (first released as "Communication efficient LLM pre-training with SparseLoCo"), preprint, 2025. [arXiv:2508.15706](https://arxiv.org/abs/2508.15706)
27. A. Douillard, K. Rush, Y. Donchev, Z. Charles, et al. (Decoupled DiLoCo Team, Google DeepMind and Google Research), "Decoupled DiLoCo for resilient distributed pre-training," preprint, 2026. [arXiv:2604.21428](https://arxiv.org/abs/2604.21428)
28. I. Ergün, H. U. Sami, and B. Güler, "Sparsified secure aggregation for privacy-preserving federated learning," preprint, 2021. [arXiv:2112.12872](https://arxiv.org/abs/2112.12872)
29. H. U. Sami and B. Güler, "Secure gradient aggregation with sparsification for resource-limited federated learning," *IEEE Transactions on Communications*, vol. 72, no. 11, 2024. [NSF PAR](https://par.nsf.gov/servlets/purl/10581707)
30. K. Bonawitz, V. Ivanov, B. Kreuter, A. Marcedone, H. B. McMahan, S. Patel, D. Ramage, A. Segal, and K. Seth, "Practical secure aggregation for privacy-preserving machine learning," in *Proc. ACM CCS*, 2017. [Google Research](https://research.google/pubs/pub47246/)
31. Z. Jin, R. Xu, C. Li, Y. Liu, J. Li, and J. Joshi, "Sparsification under siege: dual-level defense against poisoning in communication-efficient federated learning," in *Proc. IJCAI*, 2026. [arXiv:2505.01454](https://arxiv.org/abs/2505.01454)
32. P. Kairouz, H. B. McMahan, et al., "Advances and open problems in federated learning," *Foundations and Trends in Machine Learning*, vol. 14, no. 1–2, 2021. [arXiv:1912.04977](https://arxiv.org/abs/1912.04977)
