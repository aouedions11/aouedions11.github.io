---
title: "Few labels at the clients: learning from unlabeled data"
date: 2026-12-28
type: article
topics: [federated-learning, machine-learning, deep-learning]
tags: ["Federated learning", "Semi-supervised learning", "Self-supervised learning", "Pseudo-labels", "Knowledge distillation", "Active learning", "Foundation models"]
description: "What federated learning does when clients hold data but few labels: where the labels are, why the standard recipe fails, and how pseudo-labels, self-supervised pre-training, distillation and a few well-chosen labels help, with the limits of each."
series: fl-challenges
part: 6
---

Every post in this series has taken one thing for granted: each client knows the right answer for its own examples. The first post described local training in one line. Each selected client trains the model on its own data. In every post since, "data" has meant pairs: an input and its label.

For a phone keyboard, the labels are free. The user types a word, and that word is the label for the text before it [1]. The keyboard was one of the first products trained with federated learning (FL), and this is no accident. An early paper from Google lists what makes a task fit for FL. The first item is labels that "don't require human labelers but are naturally derived from user interaction" [2].

Most clients are not so lucky. A hospital stores thousands of scans, but outlining a lesion takes a radiologist. A satellite takes images all day, and nobody on board says which one shows a flood. A network probe sees millions of flows, and nobody tells it which ones are attacks. FL also closes the usual way out. In a data center, a team sends a sample of the data to annotators. Here the data must stay on the client, so nobody else can label them.

The reference overview of the field said it plainly in 2021. FL had "primarily considered supervised learning tasks where labels are naturally available on each client", and learning from unlabeled data was an open problem [3]. This post is about that problem. It sorts the cases by where the labels are, shows why the standard recipe fails on unlabeled clients, and goes through six families of fixes. It ends with what foundation models change, and with what production systems really do.

## Where the labels are

Clients leave their data unlabeled for two reasons [4]. Some have no motive. Nobody tags every sentence typed on a phone. Others lack the expertise. A wearable device records a heart rate, but its owner cannot say what the signal means.

Real projects show both.

- **Hospitals.** For a study of COVID-19, hospitals in China, Italy and Japan gathered 1,704 chest scans made by computed tomography (CT). Expert radiologists outlined the infected regions on 945 of them [5].
- **Phones.** At Google, the model that wakes the assistant when it hears a keyword is trained on audio that stays on the phone. Nobody may listen to it, so nobody can label it by hand [6].
- **Smart devices.** Amazon met the same wall with a model that recognizes sound events on its devices. Users rarely interact with the device when a sound occurs, so their behavior gives no label either [7].
- **Satellites.** In orbit, it is the rule. Raw observations are abundant, and labels exist only on the ground. Most images are also redundant: clouds, open ocean, land that has not changed [8]. Annotating what a constellation collects costs too much expert time, so the data mostly stay unlabeled [9].

The few labels that exist can sit in four places.

| Case | Who has labels | Example |
|---|---|---|
| Labels at the server | The server holds a small labeled set. The clients have none. | Keyword spotting on phones [10], intrusion detection in industrial networks [11] |
| A few labels at every client | Each client labels a small part of its data. | Users who label about 5% of their data [12] |
| Labels at some clients | A few clients are fully labeled. The others have no labels. | Hospitals with and without a budget for annotation [13] |
| No labels yet | Nobody. Labels come later, for a short fine-tuning. | Pre-training on images held by several parties [14] |

![Four panels of a federated system with a server, a phone, a hospital and a satellite. In the first panel, only the server holds labeled data. In the second, each client holds a few labeled examples among many unlabeled ones. In the third, the hospital is fully labeled and the other clients have no labels. In the fourth, nobody has labels.](/images/blog/2026/few-labels-at-the-clients-learning-from-unlabeled-data/fl-labels-where.jpg "Four places for the labels: at the server, a few at every client, at some clients only, or nowhere yet.")


The first three cases are **federated semi-supervised learning**: a few labels, plus many unlabeled examples. The fourth is **federated self-supervised learning**: the model first learns from the data alone.

## Why the standard recipe fails

The simplest answer is to train on the labeled part only. It wastes most of the data. In a benchmark on SVHN, a dataset of house numbers, FedAvg reaches 82.05% accuracy when all ten clients have labels. It reaches 60.54% when one client has labels and the other nine stay out [15].

The next idea is to borrow from centralized semi-supervised learning, where the tools are mature. FixMatch reaches 94.93% accuracy on CIFAR-10 with only 250 labeled images [16]. So run FixMatch on every client, and average the models with FedAvg. The authors of FedMatch tried it with 100 clients and all the labels at the server. They used clients whose data are independent and identically distributed (IID), then non-IID clients [12].

| CIFAR-10, labels at the server only | IID clients | Non-IID clients |
|---|---|---|
| FedAvg with every example labeled | 52.45% | 51.50% |
| FedAvg + FixMatch | 11.95% | 9.45% |
| FedMatch (described below) | 44.95% | 44.17% |

CIFAR-10 has ten classes, so a random guess scores 10%. The naive combination did no better. Three things go wrong.

**The labels and the unlabeled data never meet.** In a data center, one model sees both in every batch. Here the server holds the labels and the clients hold the rest. A client that trains only on unlabeled data forgets what the labels taught the model [4].

**Wrong pseudo-labels feed themselves.** Semi-supervised methods let the model label the unlabeled examples itself. These guesses are called pseudo-labels. A model trained on few labels makes mistakes, and when it trains on its own mistakes, it grows more sure of them. This is confirmation bias. FL makes it worse, because each client trains alone for several epochs before anyone corrects it [17]. Non-IID data add to it. Liu et al. observed that the more the clients differ, the less accurate their pseudo-labels become. When they removed the wrong pseudo-labels, the federated model reached the centralized level [18].

**Unlabeled clients pull the average their way.** An update computed from pseudo-labels is less reliable than one computed from true labels, and a plain average treats them alike. With one labeled client and nine unlabeled ones, the nine can dominate the global model. In the SVHN benchmark above, one earlier method scored 55.69% with the nine unlabeled clients. That is below the 60.54% of the labeled client alone [15].

Production pays the price too. Google trained its keyword model twice in simulation: once with true labels, once with labels written by a teacher model. At the same rate of false accepts, 0.2%, the rate of false rejects on non-IID data went from 1.39% to 2.07% [10].

## One formula, two losses

On client $k$, semi-supervised training minimizes the sum of two terms:

$$
L_k(w) \;=\; L_s(w) \;+\; \lambda \, L_u(w)
$$

$L_s$ is the usual loss on the labeled examples. For a client without labels, it is zero. $L_u$ is the loss on the unlabeled examples, and $\lambda$ sets its weight. FixMatch gives the best-known form of $L_u$ [16]. The model first looks at a lightly changed copy of an image, for example a flipped one. If its top prediction is confident enough, above a threshold $\tau$ of 0.95, that prediction becomes the pseudo-label. The model then looks at a heavily distorted copy of the same image and is trained to give the same answer. Images below the threshold are left out.

![Three steps on one client. An unlabeled photo is lightly changed, and the model predicts a cat with 97% confidence, above the threshold. The prediction becomes a pseudo-label. The same photo, heavily distorted, must receive the same label. A second photo with low confidence is discarded.](/images/blog/2026/few-labels-at-the-clients-learning-from-unlabeled-data/fl-labels-pseudo.jpg "Pseudo-labeling with two views: a confident prediction on an easy view becomes the label for a hard view.")

Every fix below acts on one piece of this formula. Some change who writes the pseudo-label, and when it can be trusted. Some change how the models that saw labels are merged with those that did not. Some replace $L_u$ by a loss that needs no label at all. The last ones give $L_s$ a few more labels to work with.

## Six families of fixes

![The federated learning round with six numbered tags: who writes the pseudo-labels, an adaptive threshold on a client, careful averaging at the server, self-supervised pre-training on a client, predictions exchanged on a shared unlabeled dataset, and a few extra labels from an expert or from user behavior.](/images/blog/2026/few-labels-at-the-clients-learning-from-unlabeled-data/fl-labels-fixes.jpg "Six families of fixes, placed where they act in the round.")


### 1. Choose who writes the pseudo-labels

**Other clients.** FedMatch adds a second opinion. Besides the global model, the server sends each client the models of two other clients whose predictions resemble its own. On an unlabeled example, the local prediction must agree with theirs. FedMatch also stores what it learns from labels and what it learns from unlabeled data in two separate sets of parameters. One cannot erase the other [12]. In the table above, this brings accuracy from chance level to about 45%.

**The global model, at the right moment.** SemiFL alternates. In each round, the server first fine-tunes the global model on its labeled data. Each selected client then labels its data once with this fresh model, before it starts local training. With 4,000 labels at the server on CIFAR-10, the server alone reaches 77% accuracy. With the unlabeled clients, it reaches 93%. With 250 labels, accuracy goes from 42% to 88% [19].

**The more confident of the two.** FedLabel lets each client compare its local model with the global one on every unlabeled example. The more confident model writes the pseudo-label. No extra model is needed, and no extra parameters travel [20].

**A teacher at the server.** Production uses the plainest version. Google trains a teacher model in the data center, on labeled audio. On the phones, a student model learns from the labels that the teacher gives to the local audio [6].

### 2. Adapt the threshold

A fixed threshold treats every client and every stage of training alike. (FL)² gives each client its own threshold. It starts low, so that more data is used early, and it rises as the model grows confident. On CIFAR-10 with only 10 labels, where SemiFL stays near 10% accuracy, (FL)² improves on earlier methods by 22.2% [17].

Imbalance is the other problem. A class that a client rarely sees rarely passes the threshold. FedDure learns a weight for every unlabeled example and checks each local update against the labeled data [21]. For satellites, LEO-Split adjusts the threshold during training to balance the pseudo-labels across the constellation [9].

### 3. Average with care

The server can also stop treating all updates alike.

RSCFed draws several random subsets of clients. It averages each subset into one model, and gives more weight to the clients that lie close to this average. Then it averages the resulting models. Clients that agree count more, and outliers count less. With one labeled and nine unlabeled clients on SVHN, it reaches 70.26%, against 60.54% for the labeled client alone [15].

Zhang et al. looked at the gradients. Updates trained without labels differ more from one client to the next than in supervised FL, and batch normalization makes it worse. They replace it with group normalization, and they average the clients in groups [22].

FedIRM transfers knowledge of another kind. Labeled hospitals compute how the disease classes relate to one another. Unlabeled hospitals are trained to show the same relations [13].

### 4. Learn without labels first

Self-supervised learning removes the labels from training altogether. The model gets a task whose answer lies in the data itself. It rebuilds its input from a compressed code, as an autoencoder does. Or it gives two distorted views of an image the same representation. Or it fills in patches that were masked. What it learns is a general representation. A small labeled set is then enough to train a classifier on top.

FLUIDS applies this to intrusion detection in the industrial Internet of Things (IoT) [11]. Each device trains an autoencoder on its own unlabeled traffic. FedAvg merges these models into a global autoencoder. The server keeps the encoder, adds fully connected layers, and trains the result on a public labeled dataset. On two industrial datasets, the scheme detects attacks with only a few labeled examples, and its communication overhead is low.

For images, FedU and FedEMA build on a two-view method [14, 23]. In FedU, clients upload only the encoder that they train. FedEMA mixes the global model into each local one. The rate depends on how far the two have drifted apart, which keeps useful local knowledge. It gains 3 to 4% over earlier methods. Orchestra targets cross-device FL, with its many small clients. The server computes cluster centers, and the clients train so that two views of an example fall in the same cluster [24].

There is good news here. Self-supervised FL suffers less from non-IID data than supervised FL. Wang et al. found it robust to differences in both inputs and labels across clients, even with plain FedAvg and long local training. In some settings, it even beat supervised training that used the labels [25]. In medical imaging, Yan et al. pre-trained on the clients' own images with masked image modeling, then fine-tuned. Under severe heterogeneity, accuracy rose by 5.06%, 1.53% and 4.58% on retinal, skin and chest X-ray images, compared with a supervised baseline pre-trained on ImageNet [26].

The idea is not limited to images. Saeed et al. train a network to tell whether a sensor signal and a time-frequency picture of a signal belong together [27]. Amazon used self-supervised FL for sound events. Precision improved by up to 20.3% in relative terms at the same recall, with no labeled or pseudo-labeled data on the devices [7].

### 5. Share predictions, not weights

If every client can read the same unlabeled dataset, the clients can teach one another through it. In DS-FL, each client labels this shared dataset with its own model and uploads the predictions. The server averages them, sharpens the result and sends it back as a training target. The upload is a few numbers per example, whatever the size of the model. Communication drops by up to 99%, at similar or higher accuracy [28].

FedDF, met in the post on non-IID data, uses unlabeled data on the server side. The server distills the client models into the global one, and the clients may even use different architectures [29].

The catch is the shared dataset. It must exist, and it must resemble the clients' data.

### 6. Get a few more labels

**Ask for the right ones.** In active learning, the model picks the examples that deserve a label, and only those get one. METALS brings this to intrusion detection. The model on each device chooses which part of the traffic to label, so that nobody has to inspect every sample. Its accuracy is comparable to classical FL, with a small amount of labeled data [30]. Which model should choose is a question of its own. Kim et al. showed that the global model and a purely local one each win in some settings. It depends on how much the clients differ and on how imbalanced the classes are overall. Their method, LoGo, uses both models in two steps [31]. In orbit, the same idea decides what to downlink. The images that the model is least sure about go down first, and the ground labels them [8].

**Read the user's behavior.** Sometimes the user gives a hint without knowing it. Google checks each teacher label against other signals, such as whether the user tries the keyword again a few seconds later. Examples with a doubtful label are dropped. This filter removed 60% of the training data, and the removed examples were more likely than the others to carry a wrong label. To measure the quality of the labels, 117 participants listened to their own cached audio and annotated 11,908 examples [6]. Amazon did the same for speech recognition. A request that the user repeats or cancels signals a mistake. Amazon combined such weak signals with a model that labels its own audio. On new use cases, the word error rate improved by 10% in relative terms, without any transcript [32].

## Foundation models: pre-trained features, borrowed labels

Self-supervised pre-training is how foundation models are built. Language was the easy case from the start: the next word is the label. Starting FL from a pre-trained model solves part of the label problem before the first round.

**A pre-trained start.** Nguyen et al. compared FL from random weights with FL from a pre-trained model. The pre-trained start gave models up to 40% more accurate. It also shrank the gap between IID and non-IID clients [33].

**A model that writes the first labels.** A vision-language model such as CLIP (contrastive language-image pre-training) can classify an image from the names of the classes alone. Its guesses can serve as pseudo-labels. Yan and Guo freeze the image encoder and train only a linear classifier on each client, starting from these guesses [34]. The guesses are biased, though, and nobody knows the class mix of each client. FedUR, from November 2026, estimates the global distribution of the pseudo-labels and selects data class by class. It also adds negative pseudo-labels, which say what an image is not [35].

**Adaptation on small devices.** Sun et al. study a setting close to practice. The server holds a few labeled high-resolution images, and the devices hold unlabeled low-resolution ones. With a frozen backbone and the lower resolution, the memory needed on a client falls from 8.89 gigabytes (GB) to 1.25 GB. That fits a Raspberry Pi with 2 GB [36].

**Federated pre-training.** The foundation model itself can be built with FL, since pre-training needs no labels. FedSense pre-trains a remote sensing model across ten participants with million-scale private imagery [37]. Devkota et al. do the same for endoscopy images, which hospitals cannot share, with a masked autoencoder as the pre-training task [38]. Non-IID data still matter. A preprint from December 2026 argues that masks drawn at random by each client can add to the mismatch between clients. Its fix coordinates the masks through prototypes that the clients share [39].

**In orbit.** Satellites have a signal that the ground rarely has. Several satellites revisit the same region from different orbits and angles, so the agreement between their views can supervise the model. The hard part is to tell a real change on the ground from clouds, light or seasons [8].

## The reality check

**Benchmarks are kinder than the field.** Most papers take a clean dataset and hide its labels. Every unlabeled image still belongs to a known class. Real unlabeled data contain classes that no label covers. FedoSSL showed that a new class seen by a single client is learned worse than one seen by several [40]. FedBARE, a preprint from November 2026, still works on rejecting such examples when the labels sit at the server [41]. Labeled and unlabeled data can also follow different distributions inside one client. In that setting, the authors of FedDure found some existing methods below supervised FL trained on 10% of the data [21].

**The gap to full labels remains.** The RSCFed paper reports three numbers per dataset [15]:

| Dataset | One labeled client alone | With nine unlabeled clients (RSCFed) | All ten clients labeled |
|---|---|---|---|
| SVHN | 60.54% | 70.26% | 82.05% |
| CIFAR-100 | 12.02% | 15.82% | 25.87% |
| ISIC 2018 (skin lesions) | 68.14% | 70.26% | 84.07% |

On skin lesions, nine unlabeled hospitals added about two points. Labels at these hospitals would have added sixteen.

**Nobody can check.** Without labels, a client has no validation set. The threshold, the weight $\lambda$ and the stopping point must be chosen without it. Evaluation in FL is already noisy when labels exist. Kuo et al. showed that even a little noise brings elaborate tuning methods down to the level of naive baselines [42]. Apple's engineers write that collecting ground truth on a device "can be challenging and is sometimes even impossible" [43]. In Google's live test of the keyword model, no true labels existed, so the team compared proxy metrics built from user interactions [6].

**Self-supervised training is heavy.** wav2vec 2.0, a self-supervised speech model, takes over 7,000 hours of graphics processing unit (GPU) time to pre-train. In 2022, Gao et al. tried to federate it on edge hardware and found such systems "nearly impossible to build today". They estimated that they would not be viable before 2027 [44]. Small batches are no way out, since they hurt the learned representation. Layer-wise training is one answer. LW-FedSSL trains one layer at a time. It cuts memory by up to 3.34×, computation by up to 4.20× and communication by up to 5.07×, at comparable accuracy [45].

**Production mixes the families.** Google's keyword model uses a teacher at the server (family 1) and a filter based on user feedback (family 6). It adds joint training with centralized data, to cover what the phones' caches lack. Only phones with at least 2 GB of memory take part, and training takes about a week. In live tests, the result beat a centrally trained model on the proxy for false accepts [6]. No single method from a paper does the job alone.

## What to remember

> **Key takeaways**
>
> - FL grew up on tasks where usage gives the labels. Most clients hold data without labels, and the data cannot be sent to annotators.
> - Labels can sit at the server, in small numbers at every client, at some clients only, or nowhere yet. Each case calls for different methods.
> - FedAvg combined with a centralized semi-supervised method can fall to chance level. Labels and unlabeled data never meet, wrong pseudo-labels reinforce themselves, and unlabeled clients dominate the average.
> - The fixes choose a better teacher, adapt the threshold, average with care, pre-train without labels, exchange predictions on shared data, or find a few more labels.
> - Self-supervised FL suffers less from non-IID data than supervised FL, but it is heavy for small devices.
> - A pre-trained model changes the economics. Fewer labels are needed, and a vision-language model can write the first ones.
> - The gap to full labels remains, and without labels on the clients it is hard even to measure.

## Going further

For a survey, read Jin et al. on FL without full labels [4]. The 2025 review of Uludağ et al. sorts the methods by whether the unlabeled data receive pseudo-labels [46]. For a production story from start to finish, read the two keyword spotting papers from Google [6, 10]. The papers on FedMatch [12], SemiFL [19] and RSCFed [15] link their code.

## References

1. A. Hard, K. Rao, R. Mathews, S. Ramaswamy, F. Beaufays, S. Augenstein, H. Eichner, C. Kiddon, and D. Ramage, "Federated learning for mobile keyboard prediction," preprint, 2018. [arXiv:1811.03604](https://arxiv.org/abs/1811.03604)
2. T. Yang, G. Andrew, H. Eichner, H. Sun, W. Li, N. Kong, D. Ramage, and F. Beaufays, "Applied federated learning: improving Google keyboard query suggestions," preprint, 2018. [arXiv:1812.02903](https://arxiv.org/abs/1812.02903)
3. P. Kairouz, H. B. McMahan, et al., "Advances and open problems in federated learning," *Foundations and Trends in Machine Learning*, vol. 14, no. 1–2, 2021. [arXiv:1912.04977](https://arxiv.org/abs/1912.04977)
4. Y. Jin, Y. Liu, K. Chen, and Q. Yang, "Federated learning without full labels: a survey," *IEEE Data Engineering Bulletin*, 2023. [arXiv:2303.14453](https://arxiv.org/abs/2303.14453)
5. D. Yang, Z. Xu, et al., "Federated semi-supervised learning for COVID region segmentation in chest CT using multi-national data from China, Italy, Japan," *Medical Image Analysis*, vol. 70, 2021. [arXiv:2011.11750](https://arxiv.org/abs/2011.11750)
6. A. Hard, K. Partridge, N. Chen, S. Augenstein, A. Shah, H. J. Park, A. Park, S. Ng, J. Nguyen, I. Lopez Moreno, R. Mathews, and F. Beaufays, "Production federated keyword spotting via distillation, filtering, and joint federated-centralized training," in *Proc. Interspeech*, 2022. [arXiv:2204.06322](https://arxiv.org/abs/2204.06322)
7. M. Feng, C.-C. Kao, Q. Tang, M. Sun, V. Rozgic, S. Matsoukas, and C. Wang, "Federated self-supervised learning for acoustic event classification," in *Proc. IEEE ICASSP*, 2022. [arXiv:2203.11997](https://arxiv.org/abs/2203.11997)
8. Z. Lin, Z. Wang, Y. Zhang, Y. Wang, O. Aouedi, Z. Fang, J. Xu, J. Yang, V. N. Ha, Y. Liu, M.-S. Alouini, and S. Chatzinotas, "Satellite intelligence: distributed training, collaborative inference, and LLM adaptation in LEO constellations," preprint, 2026. [arXiv:2610.35282](https://arxiv.org/abs/2610.35282)
9. Z. Lin, Y. Zhang, Z. Chen, Z. Fang, C. Wu, X. Chen, Y. Gao, and J. Luo, "LEO-Split: a semi-supervised split learning framework over LEO satellite networks," *IEEE Transactions on Mobile Computing*, vol. 25, no. 2, 2026. [arXiv:2501.01293](https://arxiv.org/abs/2501.01293)
10. A. Hard, K. Partridge, C. Nguyen, N. Subrahmanya, A. Shah, P. Zhu, I. Lopez Moreno, and R. Mathews, "Training keyword spotting models on non-IID data with federated learning," in *Proc. Interspeech*, 2020. [arXiv:2005.10406](https://arxiv.org/abs/2005.10406)
11. O. Aouedi, K. Piamrat, G. Muller, and K. Singh, "Federated semisupervised learning for attack detection in industrial Internet of Things," *IEEE Transactions on Industrial Informatics*, vol. 19, no. 1, 2023. [doi:10.1109/TII.2022.3156642](https://doi.org/10.1109/TII.2022.3156642)
12. W. Jeong, J. Yoon, E. Yang, and S. J. Hwang, "Federated semi-supervised learning with inter-client consistency & disjoint learning," in *Proc. ICLR*, 2021. [arXiv:2006.12097](https://arxiv.org/abs/2006.12097)
13. Q. Liu, H. Yang, Q. Dou, and P.-A. Heng, "Federated semi-supervised medical image classification via inter-client relation matching," in *Proc. MICCAI*, 2021. [arXiv:2106.08600](https://arxiv.org/abs/2106.08600)
14. W. Zhuang, X. Gan, Y. Wen, S. Zhang, and S. Yi, "Collaborative unsupervised visual representation learning from decentralized data," in *Proc. IEEE/CVF ICCV*, 2021. [arXiv:2108.06492](https://arxiv.org/abs/2108.06492)
15. X. Liang, Y. Lin, H. Fu, L. Zhu, and X. Li, "RSCFed: random sampling consensus federated semi-supervised learning," in *Proc. IEEE/CVF CVPR*, 2022. [arXiv:2203.13993](https://arxiv.org/abs/2203.13993)
16. K. Sohn, D. Berthelot, C.-L. Li, Z. Zhang, N. Carlini, E. D. Cubuk, A. Kurakin, H. Zhang, and C. Raffel, "FixMatch: simplifying semi-supervised learning with consistency and confidence," in *Proc. NeurIPS*, 2020. [arXiv:2001.07685](https://arxiv.org/abs/2001.07685)
17. S. Lee, T.-L. V. Le, J. Shin, and S.-J. Lee, "(FL)²: overcoming few labels in federated semi-supervised learning," in *Proc. NeurIPS*, 2024. [arXiv:2410.23227](https://arxiv.org/abs/2410.23227)
18. Y. Liu, X. Shang, Y. Zhang, Y. Lu, C. Gong, J.-H. Xue, and H. Wang, "Mind the gap: confidence discrepancy can guide federated semi-supervised learning across pseudo-mismatch," in *Proc. IEEE/CVF CVPR*, 2025. [arXiv:2503.13227](https://arxiv.org/abs/2503.13227)
19. E. Diao, J. Ding, and V. Tarokh, "SemiFL: semi-supervised federated learning for unlabeled clients with alternate training," in *Proc. NeurIPS*, 2022. [arXiv:2106.01432](https://arxiv.org/abs/2106.01432)
20. Y. J. Cho, G. Joshi, and D. Dimitriadis, "Local or global: selective knowledge assimilation for federated learning with limited labels," in *Proc. IEEE/CVF ICCV*, 2023. [arXiv:2307.08809](https://arxiv.org/abs/2307.08809)
21. S. Bai, S. Li, W. Zhuang, J. Zhang, K. Yang, J. Hou, S. Zhang, S. Yi, and J. Gao, "Combating data imbalances in federated semi-supervised learning with dual regulators," in *Proc. AAAI*, 2024. [arXiv:2307.05358](https://arxiv.org/abs/2307.05358)
22. Z. Zhang, Y. Yang, Z. Yao, Y. Yan, J. E. Gonzalez, K. Ramchandran, and M. W. Mahoney, "Improving semi-supervised federated learning by reducing the gradient diversity of models," in *Proc. IEEE BigData*, 2021. [arXiv:2008.11364](https://arxiv.org/abs/2008.11364)
23. W. Zhuang, Y. Wen, and S. Zhang, "Divergence-aware federated self-supervised learning," in *Proc. ICLR*, 2022. [arXiv:2204.04385](https://arxiv.org/abs/2204.04385)
24. E. S. Lubana, C. I. Tang, F. Kawsar, R. P. Dick, and A. Mathur, "Orchestra: unsupervised federated learning via globally consistent clustering," in *Proc. ICML*, 2022. [arXiv:2205.11506](https://arxiv.org/abs/2205.11506)
25. L. Wang, K. Zhang, Y. Li, Y. Tian, and R. Tedrake, "Does learning from decentralized non-IID unlabeled data benefit from self supervision?" in *Proc. ICLR*, 2023. [arXiv:2210.10947](https://arxiv.org/abs/2210.10947)
26. R. Yan, L. Qu, Q. Wei, S.-C. Huang, L. Shen, D. L. Rubin, L. Xing, and Y. Zhou, "Label-efficient self-supervised federated learning for tackling data heterogeneity in medical imaging," *IEEE Transactions on Medical Imaging*, vol. 42, no. 7, 2023. [arXiv:2205.08576](https://arxiv.org/abs/2205.08576)
27. A. Saeed, F. D. Salim, T. Ozcelebi, and J. Lukkien, "Federated self-supervised learning of multisensor representations for embedded intelligence," *IEEE Internet of Things Journal*, vol. 8, no. 2, 2021. [arXiv:2007.13018](https://arxiv.org/abs/2007.13018)
28. S. Itahara, T. Nishio, Y. Koda, M. Morikura, and K. Yamamoto, "Distillation-based semi-supervised federated learning for communication-efficient collaborative training with non-IID private data," *IEEE Transactions on Mobile Computing*, vol. 22, no. 1, 2023. [arXiv:2008.06180](https://arxiv.org/abs/2008.06180)
29. T. Lin, L. Kong, S. U. Stich, and M. Jaggi, "Ensemble distillation for robust model fusion in federated learning," in *Proc. NeurIPS*, 2020. [arXiv:2006.07242](https://arxiv.org/abs/2006.07242)
30. O. Aouedi, G. Jajoo, and K. Piamrat, "METALS: semi-supervised federated active learning for intrusion detection systems," in *Proc. IEEE ISCC*, 2024. [doi:10.1109/ISCC61673.2024.10733565](https://doi.org/10.1109/ISCC61673.2024.10733565)
31. S. Kim, S. Bae, H. Song, and S.-Y. Yun, "Re-thinking federated active learning based on inter-class diversity," in *Proc. IEEE/CVF CVPR*, 2023. [arXiv:2303.12317](https://arxiv.org/abs/2303.12317)
32. M. Rao, G. Chennupati, G. Tiwari, A. K. Sahu, A. Raju, A. Rastrow, and J. Droppo, "Federated self-learning with weak supervision for speech recognition," in *Proc. IEEE ICASSP*, 2023. [arXiv:2306.12015](https://arxiv.org/abs/2306.12015)
33. J. Nguyen, J. Wang, K. Malik, M. Sanjabi, and M. Rabbat, "Where to begin? On the impact of pre-training and initialization in federated learning," in *Proc. ICLR*, 2023. [arXiv:2206.15387](https://arxiv.org/abs/2206.15387)
34. H. Yan and Y. Guo, "Lightweight unsupervised federated learning with pretrained vision language model," in *Federated Learning in the Age of Foundation Models (FL 2024 International Workshops)*, Springer, 2025. [arXiv:2404.11046](https://arxiv.org/abs/2404.11046)
35. J. Liang, K. Guo, R. He, and T. Tan, "Harnessing vision-language models for federated unsupervised visual recognition," preprint, 2026. [arXiv:2611.12187](https://arxiv.org/abs/2611.12187)
36. G. Sun, J. Li, W. Zhuang, C. Chen, C. Chen, and L. Lyu, "Closer to reality: practical semi-supervised federated learning for foundation model adaptation," preprint, 2025. [arXiv:2508.16568](https://arxiv.org/abs/2508.16568)
37. J. Tan, C. Zhang, B. Dang, and Y. Li, "Towards privacy-preserved pre-training of remote sensing foundation models with federated mutual-guidance learning," in *Proc. IEEE/CVF ICCV*, 2025. [arXiv:2503.11051](https://arxiv.org/abs/2503.11051)
38. A. Devkota, A. Amireskandari, J. Palko, S. Thakkar, D. Adjeroh, X. Jiang, B. Bhattarai, and P. K. Gyawali, "Federated foundation model for GI endoscopy images," preprint, 2025. [arXiv:2505.24108](https://arxiv.org/abs/2505.24108)
39. X. Chen, S. Wang, N. Yang, and D. Yuan, "Rethinking masking policies for federated masked image modeling under data heterogeneity," preprint, 2026. [arXiv:2612.12804](https://arxiv.org/abs/2612.12804)
40. J. Zhang, X. Ma, S. Guo, and W. Xu, "Towards unbiased training in federated open-world semi-supervised learning," in *Proc. ICML*, 2023. [arXiv:2305.00771](https://arxiv.org/abs/2305.00771)
41. Y. R. Choi, S. Heo, S. Park, and H.-S. Kim, "FedBARE: server-side recalibration for federated open-set semi-supervised learning," preprint, 2026. [arXiv:2611.40276](https://arxiv.org/abs/2611.40276)
42. K. Kuo, P. Thaker, M. Khodak, J. Nguyen, D. Jiang, A. Talwalkar, and V. Smith, "On noisy evaluation in federated hyperparameter tuning," in *Proc. MLSys*, 2023. [arXiv:2212.08930](https://arxiv.org/abs/2212.08930)
43. M. Paulik, M. Seigel, H. Mason, et al., "Federated evaluation and tuning for on-device personalization: system design & applications," preprint, 2021. [arXiv:2102.08503](https://arxiv.org/abs/2102.08503)
44. Y. Gao, J. Fernandez-Marques, T. Parcollet, A. Mehrotra, and N. D. Lane, "Federated self-supervised speech representations: are we there yet?" in *Proc. Interspeech*, 2022. [arXiv:2204.02804](https://arxiv.org/abs/2204.02804)
45. Y. L. Tun, C. M. Thwal, H. Q. Le, M. N. H. Nguyen, E.-N. Huh, and C. S. Hong, "Resource-efficient layer-wise federated self-supervised learning," preprint, 2024. [arXiv:2401.11647](https://arxiv.org/abs/2401.11647)
46. K. Uludağ, Ç. Eroğlu Erdem, and Ö. Korçak, "Leveraging unlabeled data in federated learning: a review," *IEEE Access*, vol. 13, 2025. [doi:10.1109/ACCESS.2025.3623444](https://doi.org/10.1109/ACCESS.2025.3623444)
