---
title: "One model does not fit everyone: one federation, many models"
date: 2026-12-21
type: article
topics: [federated-learning, machine-learning, foundation-models]
tags: ["Federated learning", "Personalized federated learning", "Personalization", "Clustered federated learning", "Fine-tuning", "LoRA"]
description: "Why a single global model fails some clients, and how fine-tuning, shared representations, client clusters and personal adapters give each client a model of its own without losing what the federation learned."
series: fl-challenges
part: 5
---

So far, this series has chased one goal: a single global model that works for everyone. Clients with different data, costly communication and slow devices were obstacles on the way. This post questions the goal itself.

Take a phone keyboard that suggests the next word. A user types "I live in the state of". The right suggestion depends on who is typing. A single model gives every user the same one, so it is wrong for most of them [1].

The same happens far from phones. An Earth observation satellite that flies over deserts and one that flies over rice fields do not need the same classifier. In intrusion detection, traffic that is routine on one network is a sign of attack on another.

Personalized federated learning (FL) keeps the collaboration and drops the single model. Each client gets a model fitted to its own data, built on what all the clients learned together. This post shows who a global model fails, sorts the main ways to personalize it, and checks them against benchmarks and production systems.

## Who the global model fails

Federated averaging (FedAvg) minimizes a loss averaged over all clients. A good average can hide clients for whom the model is poor.

Yu et al. took the client's point of view [2]. They trained a next-word prediction model with FL on the posts of 80,000 Reddit users. Then they compared it, user by user, with the model that each user could train alone on their own posts.

| Federated model | Users better off alone | Still better off alone after local adaptation |
|---|---|---|
| Plain FedAvg | 9.22% | 0.04% |
| With differential privacy | 21.16% | 1.85% |
| With median aggregation, a defense against attackers | 52.15% | 18.72% |

With plain FedAvg, about one user in eleven got a worse model from the federation than from training alone. With differential privacy, which clips each update and adds noise, it was one in five. With a median in place of the average, it was more than half. Both protections limit the influence of unusual clients, and unusual clients are the ones a global model already serves badly.

The last column is the good news, and the subject of this post. Once users adapted the federated model to their own data, almost all of them were better off than alone.

Why can a single model fail? The post on data that are not independent and identically distributed (non-IID) listed five ways clients can differ. For some of them, such as different cameras, one model with enough capacity can still serve everyone. One case is different in kind. When the same input calls for different outputs on different clients, no single model can be right for all of them. The keyboard is such a case. Kairouz et al. note that when clients disagree in this way, local models do much better than a shared one [3].

The previous post had a milder example. Phones that train at night and phones that train during the day hold different data. Eichner et al. proposed a plural answer: one model per block of the day, such as a daytime model and a nighttime model [4].

## Three starting points

A client has three options.

| | Learns from | Works when | Fails when |
|---|---|---|---|
| **Local model** | Its own data | The client holds a lot of data | Data are scarce: the model overfits |
| **Global model** | Everyone's data | Clients are alike | Clients differ: the model fits the average |
| **Personalized model** | Everyone's data, then its own | Clients differ but have much in common | The client has too little data to adapt on |

![Three panels, each with the same three clients, which hold different data: a phone, a hospital and a satellite. Local: each client trains a small model of its own, with no link to the others. Global: a server sends the same model to the three clients. Personalized: the server still links the three clients, and each client holds a model with a shared part and a part of its own.](/images/blog/2026/one-model-does-not-fit-everyone-one-federation-many-models/fl-pers-three.jpg "Three options for a client: learn alone, share one model with everyone, or keep a personal model built on the shared one.")

Motley, a benchmark from Google and Carnegie Mellon University, measured all three [5]. On handwritten characters (the EMNIST dataset), each client holds about 200 examples, and the test clients had not taken part in training. A model trained on such a client alone reached 59.4% accuracy on average, the FedAvg model 84.4%, and the FedAvg model fine-tuned on the client 90.3%. Clients this small cannot learn alone. Between organizations, the picture can flip. On a vehicle classification task with 23 sensors as clients and about 1,900 examples each, local training reached 93.7%, level with the best federated methods, without sharing anything.

Theory draws the same map. For smooth, strongly convex losses, Chen et al. proved that the choice is close to an either-or [6]. When the clients' data differ little, FedAvg reaches the best achievable (minimax) rate. When they differ a lot, purely local training does. Personalization has to earn its place in the middle. Their analysis adds that FedAvg followed by local fine-tuning is also optimal, under further conditions.

Most methods for the middle can be read from one formula. Ditto, by Li et al., gives its simplest form [7]. Each client $k$ looks for a personal model $v_k$:

$$
\min_{v_k} \; F_k(v_k) + \frac{\lambda}{2}\,\lVert v_k - w^{*} \rVert^2
$$

Here $F_k$ is the client's loss on its own data, and $w^{*}$ is the global model. The parameter $\lambda$ is a dial. With $\lambda = 0$, each client trains alone. As $\lambda$ grows, the personal models are pulled toward the global one, and in the limit they all equal it. The formula looks like FedProx, seen in the post on non-IID data. The difference is in what is kept. FedProx uses the pull to build one global model. Ditto keeps the pulled local model as its result.

The families below set this dial in different ways. Some choose how far a client may move from the global model. Others choose which part of the model is shared, or with whom.

![The federated learning round: a server at the top and four clients at the bottom (two phones, a hospital and a satellite). Six numbered green tags show where each family of methods acts: fine-tune the global model at the first phone, stay close to the global model on a spring that links the hospital's model to the server, share a part and keep a part at a model drawn in two colors, group similar clients at a dashed outline around the two phones, learn whom to learn from on a dotted link between the hospital and the satellite, and personal adapters at a small block attached to a large model next to the satellite.](/images/blog/2026/one-model-does-not-fit-everyone-one-federation-many-models/fl-pers-fixes.jpg "Six ways to personalize, placed where they act in the round.")

## Adapt the global model

**Fine-tune it.** The simplest method changes nothing in the training. Each client takes the final global model and runs a few more steps of stochastic gradient descent (SGD) on its own data. Google evaluated this on the next-word model of its phone keyboard, with reports from hundreds of thousands of devices [8]. With the best settings, the mean prediction accuracy rose from 16.6% to 19%, and 47% of the users gained at least two points. The users whom the global model served worst gained the most. Apple built its federated system for the same purpose at first: to evaluate and tune on-device personalization, for news and for speech recognition [9].

There is a reason why fine-tuning works so well. FedAvg can be read as a meta-learning algorithm, a method that looks for a model that adapts fast [10]. Jiang et al. found that a model trained with FedAvg is much easier to personalize than the same model trained in a data center. Per-FedAvg makes this goal explicit. It searches for a starting point from which one or a few gradient steps give each user a good model [11]. Collins et al. add a second reason [12]. In a linear setting, they proved that FedAvg's local steps recover the representation that the clients have in common, and that one local step per round is not enough for it.

**Stay close to it.** Fine-tuning on little data overfits, and only early stopping holds the model back. The second family adds the pull of the formula above. Ditto trains each personal model next to the global one, with the pull switched on [7]. pFedMe decouples the two with Moreau envelopes [13]. Hanzely and Richtárik put the trade-off between local and global models into one objective, and proved a link with an earlier post: with their method, the more personal the models, the fewer communication rounds are needed [14]. Adaptive personalized FL (APFL) mixes instead of pulling. Each client blends a local and a global model, and learns its own mixing weight [15]. The price is memory. A device that keeps a full personal model next to the global one needs twice the space [16].

## Share a part, keep a part

A model does not have to be personal as a whole. The third family cuts it in two. One part is averaged by the server. The other never leaves the client.

![Four small neural networks drawn as stacks of layers, with shared layers in amber and personal layers in lavender. Personal head: only the last layer is lavender. Personal entry: only the first layers are lavender. Personal normalization: thin lavender layers alternate with amber ones. Personal adapter: all layers are amber, with a small lavender block attached on the side.](/images/blog/2026/one-model-does-not-fit-everyone-one-federation-many-models/fl-pers-split.jpg "Which part of the model stays on the client: the head, the first layers, the normalization layers, or an adapter.")

**A personal head.** FedPer shares the first layers and keeps the last ones, classifier included, on each device [17]. FedRep spells out the assumption: clients share a representation, and their differences sit mostly in the labels [18]. So each client fits a small personal head with many local steps for every update of the shared body. FedBABU goes further. During federated training, the head stays at its random initialization, and each client fine-tunes it at the end [19].

**A personal entry.** LG-FedAvg does the reverse. Each device keeps its own first layers, which learn a local representation, and shares the layers above them [20]. FedBN, seen in the post on non-IID data, keeps only the batch-normalization layers local [21].

**Two heads.** A head fitted to a client's own mix of classes is good for that client today, and poor as a general model. FedRoD trains two predictors on one shared body: a generic one, with a loss that corrects for class imbalance, and a personal one on top of it [22].

How much has to be personal? Not much. Pillutla et al., from the University of Washington and Meta, compared partial and full personalization [16]. On next-word prediction with StackOverflow posts, the global model reached 23.82% accuracy and a fully personalized one 25.21%. Personalizing the output layer alone recovered nearly 90% of that gap. Small adapter modules, 1.2% of the parameters, recovered 72%. On landmark recognition, personal adapters even beat full personalization by 3.5 points.

The split also fits production. On phones, a client is rarely selected twice, so a personal part stored on the device goes stale, and most devices never train one. Federated Reconstruction, from Google, rebuilds the personal part from scratch whenever it is needed, from the shared part and the local data [23]. It ran in a keyboard application with hundreds of millions of devices. Each user's embedding stayed on the phone, and the click-through rate of sticker and GIF suggestions rose by 29.3%.

**A personal memory.** kNN-Per shares the whole model and adds a memory. Each client stores the features that the global model computes for its own examples, and blends the global prediction with a vote of the k nearest neighbors (kNN) among them [24].

## Group the clients, or let them choose

A model per client is one extreme. Often a model per group of similar clients is enough, and a group has more data than any of its members.

**Clusters.** Clustered FL, by Sattler et al., starts from a converged global model [25]. It compares the clients' updates by cosine similarity, splits the clients in two groups where the updates disagree, and repeats inside each group. The iterative federated clustering algorithm (IFCA) keeps $k$ models from the start [26]. The server sends all of them, and each client updates the one with the lowest loss on its own data. HypCluster works the same way [1]. The daytime and nighttime models of the previous post are clusters set by the clock.

A 2026 survey sorts clustering methods by who decides [27]. The server can decide, from the updates it receives. The clients can decide, from their own losses. Or the clients can share extra metadata, and the server groups them from it. The survey notes that theory papers favor the first two, which reveal less, while applied papers mostly use metadata.

Clusters have a cost. IFCA sends $k$ models where FedAvg sends one. Clusters can also collapse. In Motley, the larger of two clusters held between 53% and 92% of the clients, and the clustered models did about as well as a plain ensemble of FedAvg models [5].

In a satellite constellation, the groups come from geometry. Each orbit follows its own ground track, so its satellites see the same regions. FedOrbit, a 2026 preprint, keeps a personal feature extractor per orbit and pulls it toward the global one, at a rate set by how much the orbits' classes overlap [28]. Its authors state the trade-off of this whole post in one sentence: a global model performs poorly when orbits see disjoint classes, and strong personalization is too much when they overlap. ALANINE removes the server. Satellites exchange models with their neighbors, and each keeps a personalized, pruned model [29].

**Learned collaboration.** Groups do not have to be disjoint. Federated multi-task learning treats each client as a task of its own and learns how the tasks relate. MOCHA was the first such method built to survive stragglers and dropped devices [30]. FedAMP keeps one model per client on the server, and lets clients with similar models influence each other more [31]. FedEM assumes that each client's data is a mixture of a few underlying distributions. It learns one shared model per distribution and, for each client, its own mixing weights [32]. pFedHN trains a hypernetwork on the server. It takes a small vector that describes a client and outputs the weights of that client's model [33]. A new client only has to learn its vector.

**Different architectures.** Sometimes clients cannot even share an architecture, because their hardware differs or because each one designed its own model. Averaging weights is then impossible. FedMD exchanges predictions on a public dataset instead [34], and FedProto exchanges one prototype vector per class [35].

## Personal adapters for foundation models

Fine-tuning a foundation model changes the scale of the question. Nobody wants one copy of a model with billions of weights per client. But the earlier posts showed that clients train only the small matrices of low-rank adaptation (LoRA), and a personal adapter is cheap. The split returns, inside the adapter.

LoRA writes a weight update as the product of two small matrices, $B$ and $A$. FedSA-LoRA shares $A$ and keeps $B$ on each client [36]. Its authors observed that, after local training, the $A$ matrices of different clients resemble each other more than the $B$ matrices do. They concluded that $A$ carries general knowledge and $B$ client-specific knowledge. A 2026 preprint disputes this reading: the resemblance comes largely from the common initialization, and it falls to near-random levels when clients start from different ones [37]. What federated LoRA should share is still an open question.

Other designs give each client two adapters. FedDPA trains a global and a local adapter and weights them input by input [38]. FedALT keeps the client's own LoRA apart from a second one, the average of all the other clients, and learns how to mix them [39]. HiLoRA adds a level in between: one adapter for everyone, one per cluster of clients, one per client [40]. Co-LoRA lets clients with different model families learn from each other [41]. FedP²EFT personalizes the structure itself. It learns, for each client, which layers get an adapter and at which rank [42]. The previous post chose ranks to fit a device's capacity. Here they fit its data. On a satellite they must fit both: the choice of adapter has to weigh data heterogeneity against onboard resources [43].

The newest route leaves the weights alone. A December 2026 survey by Qiao et al. follows personalization from fine-tuning to what it calls non-parametric adaptation [44]. Clients of the same frozen model keep their own prompts, memory and skills, and exchange what can be shared.

Foundation models also bring a warning. A personalized model that the server cannot inspect is hard to audit. Oh and Bui describe silent failures, such as amplified bias or eroded alignment, that stay hidden because FL limits what anyone can see of the model's behavior [45].

## The reality check

**Fine-tuning is hard to beat.** Two benchmarks compared many personalized methods under equal conditions. Neither found a method that wins everywhere [46, 47]. Matsuda et al. found that plain FedAvg followed by fine-tuning often beats the methods designed for personalization [46]. In Motley, it had the best average accuracy on three of four cross-device datasets [5]. Chen and Chao found something simpler still. The local models that FedAvg clients hold just before averaging already beat nearly all the personalized algorithms they tested [22]. In a stylized linear model, FedAvg with fine-tuning even reaches the same asymptotic risk as meta-learning and proximal methods [48].

**Personalization hurts some clients.** An average hides losers here too. The table gives Motley's mean accuracy per client, on clients never seen in training [5].

| | EMNIST (characters) | StackOverflow (next word) | Landmarks (images) | TedMulti (next word) |
|---|---|---|---|---|
| Local training | 59.4% | 6.2% | 17.3% | 5.6% |
| FedAvg | 84.4% | 26.9% | 56.4% | 16.0% |
| FedAvg, then fine-tuning | 90.3% | 28.2% | 77.3% | 16.2% |
| Clients worse off after fine-tuning | 5.2% | 14% | 5.6% | 40% |

Fine-tuning raises the mean clearly on three datasets and barely on the fourth. It still lowers the accuracy of 5% to 40% of the clients. Motley gives two reasons. Small clients are noisy: they have few examples to fine-tune on and few to measure the result with. And the fine-tuning hyperparameters are chosen once for all clients, because a phone holds too little data to tune its own. Pillutla et al. saw the same on their tasks, and found devices for which the sign of the effect changed with the random seed [16]. Production systems therefore add a gate. Google's evaluation runs on the device: it compares the personalized and the global model on held-out local data, so that a personalized model can be accepted or rejected [8].

**Benchmarks can flatter.** When each simulated client holds only a few classes, a model that fits those classes is easy to build. Matsuda et al. found that the stronger the heterogeneity, the more accurate the personalized methods, while FedAvg gets worse [46]. A large gain on an extreme split says little about real clients. The split is still part of the experiment.

**Today's data are not tomorrow's.** A personal model is fitted to the data the client had. Motley found, for every method it tested, a trade-off between adapting to the current data and generalizing to future data [5]. Jiang and Lin showed how existing methods break when the test data shift [49]. A 2025 study by Chen et al. names a mechanism: local fine-tuning distorts the features that the federation learned. Training the head first and the rest afterward limits the damage [50].

**New clients, and clients without memory.** Papers mostly evaluate clients that took part in training. Deployments mostly serve clients that did not. With hundreds of millions of devices, a method that stores a personal part on each trained device leaves more than 99% of them without one [23]. pFL-Bench found that the advantage of personalized methods shrinks on clients that did not participate [47]. Methods that personalize on the device from scratch cover these clients: fine-tuning, reconstruction, a vector for a hypernetwork. Methods that need a state kept for each client do not.

**It costs more.** pFL-Bench measured that personalized methods usually need much more computation and communication than plain FL [47]. A full personal model doubles the memory on the device [16]. Clusters multiply the models to send [26].

**Privacy and security pull both ways.** A part that never leaves the device reveals nothing to the server. Bietti et al. proved that combining it with a privately trained global part gives a better trade-off between privacy and accuracy [51]. Personalization also repairs part of what differential privacy and robust aggregation take from unusual clients, as the first table showed [2]. And Ditto's authors argue that it lets a system be fair and robust to poisoned updates at once [7]. But it is no shield. Classic backdoors do fade in personalized models. Bad-PFL, presented at ICLR 2025, builds a backdoor on natural features of the data that survives in them [52].

**Sometimes an input is enough.** Kairouz et al. point out that a shared model can make personal predictions with no personal weights, if it receives the right context as input: the words a user types often, the application in use [3]. It is the cheapest personalization there is, and the non-parametric route above is its newest form.

## What to remember

> **Key takeaways**
>
> - A global model fits the average client. In a study of 80,000 users, plain FedAvg left one user in eleven better off alone, and privacy or robustness protections left many more.
> - A client can train alone, use the global model, or do something in between. The best choice depends on how much data it holds and how far it is from the others.
> - The families differ in what they share: fine-tune the global model, stay close to it, share a body and keep a head, share within a group, or learn whom to learn from.
> - For foundation models, the personal part is a small adapter. What exactly the adapter should share is still debated.
> - FedAvg followed by fine-tuning is the baseline to beat. Benchmarks find no method that wins everywhere.
> - Personalization raises the average and still hurts some clients, mostly those with little data. Report how many, and gate the personal model on the device.
> - Check a method against deployment: new clients, clients without memory, data that shift, and cost.

## Going further

For the classic view, read Kairouz et al. [3]. For surveys, see Tan et al. on personalized FL [53], Ben Ali et al. on clustered FL [27] and Qiao et al. on large language models [44]. For benchmarks with code, see Motley [5], pFL-Bench [47] and the PFLlib library, which implements 29 personalized methods [54].

## References

1. Y. Mansour, M. Mohri, J. Ro, and A. T. Suresh, "Three approaches for personalization with applications to federated learning," preprint, 2020. [arXiv:2002.10619](https://arxiv.org/abs/2002.10619)
2. T. Yu, E. Bagdasaryan, and V. Shmatikov, "Salvaging federated learning by local adaptation," preprint, 2020. [arXiv:2002.04758](https://arxiv.org/abs/2002.04758)
3. P. Kairouz, H. B. McMahan, et al., "Advances and open problems in federated learning," *Foundations and Trends in Machine Learning*, vol. 14, no. 1–2, 2021. [arXiv:1912.04977](https://arxiv.org/abs/1912.04977)
4. H. Eichner, T. Koren, H. B. McMahan, N. Srebro, and K. Talwar, "Semi-cyclic stochastic gradient descent," in *Proc. ICML*, 2019. [arXiv:1904.10120](https://arxiv.org/abs/1904.10120)
5. S. Wu, T. Li, Z. Charles, Y. Xiao, Z. Liu, Z. Xu, and V. Smith, "Motley: benchmarking heterogeneity and personalization in federated learning," preprint, 2022. [arXiv:2206.09262](https://arxiv.org/abs/2206.09262)
6. S. Chen, Q. Zheng, Q. Long, and W. J. Su, "Minimax estimation for personalized federated learning: an alternative between FedAvg and local training?" *Journal of Machine Learning Research*, vol. 24, 2023. [arXiv:2103.01901](https://arxiv.org/abs/2103.01901)
7. T. Li, S. Hu, A. Beirami, and V. Smith, "Ditto: fair and robust federated learning through personalization," in *Proc. ICML*, 2021. [arXiv:2012.04221](https://arxiv.org/abs/2012.04221)
8. K. Wang, R. Mathews, C. Kiddon, H. Eichner, F. Beaufays, and D. Ramage, "Federated evaluation of on-device personalization," preprint, 2019. [arXiv:1910.10252](https://arxiv.org/abs/1910.10252)
9. M. Paulik, M. Seigel, H. Mason, D. Telaar, et al., "Federated evaluation and tuning for on-device personalization: system design & applications," preprint, 2021. [arXiv:2102.08503](https://arxiv.org/abs/2102.08503)
10. Y. Jiang, J. Konečný, K. Rush, and S. Kannan, "Improving federated learning personalization via model agnostic meta learning," preprint, 2019. [arXiv:1909.12488](https://arxiv.org/abs/1909.12488)
11. A. Fallah, A. Mokhtari, and A. Ozdaglar, "Personalized federated learning with theoretical guarantees: a model-agnostic meta-learning approach," in *Proc. NeurIPS*, 2020. [arXiv:2002.07948](https://arxiv.org/abs/2002.07948)
12. L. Collins, H. Hassani, A. Mokhtari, and S. Shakkottai, "FedAvg with fine tuning: local updates lead to representation learning," in *Proc. NeurIPS*, 2022. [arXiv:2205.13692](https://arxiv.org/abs/2205.13692)
13. C. T. Dinh, N. H. Tran, and T. D. Nguyen, "Personalized federated learning with Moreau envelopes," in *Proc. NeurIPS*, 2020. [arXiv:2006.08848](https://arxiv.org/abs/2006.08848)
14. F. Hanzely and P. Richtárik, "Federated learning of a mixture of global and local models," preprint, 2020. [arXiv:2002.05516](https://arxiv.org/abs/2002.05516)
15. Y. Deng, M. M. Kamani, and M. Mahdavi, "Adaptive personalized federated learning," preprint, 2020. [arXiv:2003.13461](https://arxiv.org/abs/2003.13461)
16. K. Pillutla, K. Malik, A. Mohamed, M. Rabbat, M. Sanjabi, and L. Xiao, "Federated learning with partial model personalization," in *Proc. ICML*, 2022. [arXiv:2204.03809](https://arxiv.org/abs/2204.03809)
17. M. G. Arivazhagan, V. Aggarwal, A. K. Singh, and S. Choudhary, "Federated learning with personalization layers," preprint, 2019. [arXiv:1912.00818](https://arxiv.org/abs/1912.00818)
18. L. Collins, H. Hassani, A. Mokhtari, and S. Shakkottai, "Exploiting shared representations for personalized federated learning," in *Proc. ICML*, 2021. [arXiv:2102.07078](https://arxiv.org/abs/2102.07078)
19. J. Oh, S. Kim, and S.-Y. Yun, "FedBABU: toward enhanced representation for federated image classification," in *Proc. ICLR*, 2022. [arXiv:2106.06042](https://arxiv.org/abs/2106.06042)
20. P. P. Liang, T. Liu, L. Ziyin, N. B. Allen, R. P. Auerbach, D. Brent, R. Salakhutdinov, and L.-P. Morency, "Think locally, act globally: federated learning with local and global representations," preprint, 2020. [arXiv:2001.01523](https://arxiv.org/abs/2001.01523)
21. X. Li, M. Jiang, X. Zhang, M. Kamp, and Q. Dou, "FedBN: federated learning on non-IID features via local batch normalization," in *Proc. ICLR*, 2021. [arXiv:2102.07623](https://arxiv.org/abs/2102.07623)
22. H.-Y. Chen and W.-L. Chao, "On bridging generic and personalized federated learning for image classification," in *Proc. ICLR*, 2022. [arXiv:2107.00778](https://arxiv.org/abs/2107.00778)
23. K. Singhal, H. Sidahmed, Z. Garrett, S. Wu, K. Rush, and S. Prakash, "Federated reconstruction: partially local federated learning," in *Proc. NeurIPS*, 2021. [arXiv:2102.03448](https://arxiv.org/abs/2102.03448)
24. O. Marfoq, G. Neglia, L. Kameni, and R. Vidal, "Personalized federated learning through local memorization," in *Proc. ICML*, 2022. [arXiv:2111.09360](https://arxiv.org/abs/2111.09360)
25. F. Sattler, K.-R. Müller, and W. Samek, "Clustered federated learning: model-agnostic distributed multitask optimization under privacy constraints," *IEEE Transactions on Neural Networks and Learning Systems*, vol. 32, no. 8, 2021. [arXiv:1910.01991](https://arxiv.org/abs/1910.01991)
26. A. Ghosh, J. Chung, D. Yin, and K. Ramchandran, "An efficient framework for clustered federated learning," in *Proc. NeurIPS*, 2020. [arXiv:2006.04088](https://arxiv.org/abs/2006.04088)
27. M. Ben Ali, O. El-Rifai, I. Megdiche, A. Peninou, and O. Teste, "A survey on clustered federated learning: taxonomy, analysis and applications," *ACM Computing Surveys*, vol. 58, no. 16, 2026. [arXiv:2501.17512](https://arxiv.org/abs/2501.17512)
28. S. Bashir, T. Dagiuklas, and M. Iqbal, "FedOrbit: adaptive personalized federated learning for non-IID LEO satellite constellations," preprint, 2026. [arXiv:2608.09687](https://arxiv.org/abs/2608.09687)
29. L. Zhao, S. Geng, X. Tang, A. Hawbani, Y. Sun, L. Xu, and D. Tarchi, "ALANINE: a novel decentralized personalized federated learning for heterogeneous LEO satellite constellation," *IEEE Transactions on Mobile Computing*, vol. 24, no. 8, pp. 6945–6960, 2025. [arXiv:2411.07752](https://arxiv.org/abs/2411.07752)
30. V. Smith, C.-K. Chiang, M. Sanjabi, and A. Talwalkar, "Federated multi-task learning," in *Proc. NeurIPS*, 2017. [arXiv:1705.10467](https://arxiv.org/abs/1705.10467)
31. Y. Huang, L. Chu, Z. Zhou, L. Wang, J. Liu, J. Pei, and Y. Zhang, "Personalized cross-silo federated learning on non-IID data," in *Proc. AAAI*, 2021. [arXiv:2007.03797](https://arxiv.org/abs/2007.03797)
32. O. Marfoq, G. Neglia, A. Bellet, L. Kameni, and R. Vidal, "Federated multi-task learning under a mixture of distributions," in *Proc. NeurIPS*, 2021. [arXiv:2108.10252](https://arxiv.org/abs/2108.10252)
33. A. Shamsian, A. Navon, E. Fetaya, and G. Chechik, "Personalized federated learning using hypernetworks," in *Proc. ICML*, 2021. [arXiv:2103.04628](https://arxiv.org/abs/2103.04628)
34. D. Li and J. Wang, "FedMD: heterogenous federated learning via model distillation," NeurIPS Workshop on Federated Learning for Data Privacy and Confidentiality, 2019. [arXiv:1910.03581](https://arxiv.org/abs/1910.03581)
35. Y. Tan, G. Long, L. Liu, T. Zhou, Q. Lu, J. Jiang, and C. Zhang, "FedProto: federated prototype learning across heterogeneous clients," in *Proc. AAAI*, 2022. [arXiv:2105.00243](https://arxiv.org/abs/2105.00243)
36. P. Guo, S. Zeng, Y. Wang, H. Fan, F. Wang, and L. Qu, "Selective aggregation for low-rank adaptation in federated learning," in *Proc. ICLR*, 2025. [arXiv:2410.01463](https://arxiv.org/abs/2410.01463)
37. J. Du, S. He, and L. Feng, "What should federated LoRA share? FedSAIL via input-aware subspace alignment," preprint, 2026. [arXiv:2609.32485](https://arxiv.org/abs/2609.32485)
38. Y. Yang, G. Long, T. Shen, J. Jiang, and M. Blumenstein, "Dual-personalizing adapter for federated foundation models," in *Proc. NeurIPS*, 2024. [arXiv:2403.19211](https://arxiv.org/abs/2403.19211)
39. J. Bian, L. Wang, L. Zhang, and J. Xu, "FedALT: federated fine-tuning through adaptive local training with rest-of-world LoRA," in *Proc. AAAI*, 2026. [arXiv:2503.11880](https://arxiv.org/abs/2503.11880)
40. Z. Peng, N. Zou, J. Zeng, G. Li, K. Chen, B. Li, and T. Wang, "HiLoRA: hierarchical low-rank adaptation for personalized federated learning," in *Proc. IEEE/CVF CVPR*, 2026. [arXiv:2603.02785](https://arxiv.org/abs/2603.02785)
41. M. Seo, T. Kim, H. Lee, J. Choi, and T. Tuytelaars, "Co-LoRA: collaborative model personalization on heterogeneous multi-modal clients," in *Proc. ICLR*, 2026. [arXiv:2506.11024](https://arxiv.org/abs/2506.11024)
42. R. Lee, M. Kim, F. Rezk, R. Li, S. I. Venieris, and T. Hospedales, "FedP²EFT: federated learning to personalize PEFT for multilingual LLMs," in *Proc. AAAI*, 2026. [arXiv:2502.04387](https://arxiv.org/abs/2502.04387)
43. Z. Lin, Z. Wang, Y. Zhang, Y. Wang, O. Aouedi, Z. Fang, J. Xu, J. Yang, V. N. Ha, Y. Liu, M.-S. Alouini, and S. Chatzinotas, "Satellite intelligence: distributed training, collaborative inference, and LLM adaptation in LEO constellations," preprint, 2026. [arXiv:2610.35282](https://arxiv.org/abs/2610.35282)
44. P. Qiao, H. Du, B. Yan, and Y. Cao, "Federated LLM personalization: from fine-tuning to non-parametric agent adaptation," preprint, 2026. [arXiv:2612.03187](https://arxiv.org/abs/2612.03187)
45. Y. Oh and A. Bui, "Silent failures in federated personalization of foundation models," in *Proc. ACM SIGKDD*, 2026. [arXiv:2606.00947](https://arxiv.org/abs/2606.00947)
46. K. Matsuda, Y. Sasaki, C. Xiao, and M. Onizuka, "An empirical study of personalized federated learning," preprint, 2022. [arXiv:2206.13190](https://arxiv.org/abs/2206.13190)
47. D. Chen, D. Gao, W. Kuang, Y. Li, and B. Ding, "pFL-Bench: a comprehensive benchmark for personalized federated learning," in *Proc. NeurIPS Datasets and Benchmarks Track*, 2022. [arXiv:2206.03655](https://arxiv.org/abs/2206.03655)
48. G. Cheng, K. Chadha, and J. Duchi, "Federated asymptotics: a model to compare federated learning algorithms," in *Proc. AISTATS*, 2023. [arXiv:2108.07313](https://arxiv.org/abs/2108.07313)
49. L. Jiang and T. Lin, "Test-time robust personalization for federated learning," in *Proc. ICLR*, 2023. [arXiv:2205.10920](https://arxiv.org/abs/2205.10920)
50. M. Chen, H. Ghoukasian, R. Jin, Z. Wang, S. P. Karimireddy, and X. Li, "A closer look at personalized fine-tuning in heterogeneous federated learning," preprint, 2025. [arXiv:2511.12695](https://arxiv.org/abs/2511.12695)
51. A. Bietti, C.-Y. Wei, M. Dudík, J. Langford, and Z. S. Wu, "Personalization improves privacy-accuracy tradeoffs in federated learning," in *Proc. ICML*, 2022. [arXiv:2202.05318](https://arxiv.org/abs/2202.05318)
52. M. Fan, Z. Hu, F. Wang, and C. Chen, "Bad-PFL: exploring backdoor attacks against personalized federated learning," in *Proc. ICLR*, 2025. [arXiv:2501.12736](https://arxiv.org/abs/2501.12736)
53. A. Z. Tan, H. Yu, L. Cui, and Q. Yang, "Towards personalized federated learning," *IEEE Transactions on Neural Networks and Learning Systems*, vol. 34, no. 12, pp. 9587–9603, 2023. [arXiv:2103.00710](https://arxiv.org/abs/2103.00710)
54. J. Zhang, Y. Liu, Y. Hua, H. Wang, T. Song, Z. Xue, R. Ma, and J. Cao, "PFLlib: a beginner-friendly and comprehensive personalized federated learning library and benchmark," *Journal of Machine Learning Research*, vol. 26, 2025. [arXiv:2312.04992](https://arxiv.org/abs/2312.04992)
