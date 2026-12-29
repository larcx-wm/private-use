# What was found: Private use

From the sweep on 28 December 2026. AI agents did the searching, and nobody was interviewed. Check a source before you quote it.

**Score:** 2 out of 5. **Has anyone done it?** Nearly.

## Signs anyone wants it
Weak and indirect. NEURA's article describes manufacturers afraid of handing over know-how while lacking enough data alone (https://neura-robotics.com/data-sovereignty-in-cognitive-robotics/). Japan's Noetra robot-AI consortium has not said how data from member companies may be used (https://www.govinfosecurity.com/japan-bets-big-on-ai-powered-robots-a-32275). The RoboFL authors also cite owners' reluctance to share. I found no hospital, defence, home or factory buyer on record refusing a cloud world model or asking for this.

## Who might pay
Possibly industry consortia or robot makers whose customers will not pool footage; carmakers that must keep European recordings in Europe. All unproven.

## What the second check changed
The status holds, but the first answer missed the strongest neighbours. NVIDIA wrote in 2024 that its self-driving team had run cross-country shared training in production for over a year, because data laws restrict moving recordings. Those were detection and prediction models, not world models. The toolkit is open source and also lists confidential computing among its controls. Sherpa.ai sells a shared-training platform and names manufacturing and defence as markets. This makes the need more real than the first answer said, since cross-border law is a concrete reason, but it also makes the simple alternative stronger. A second paper is less rosy than RoboFL: it reports that matching centralised training on physical robots is difficult. Promise stays at 2.

## Closest matches
- [NVIDIA FLARE cross-border self-driving training](https://developer.nvidia.com/blog/federated-learning-in-autonomous-vehicles-using-cross-border-training/) (in house, near): Describes NVIDIA's self-driving team training more than a dozen shared models on data kept in several countries, running for over a year with about 30 data scientists; the models named are for perception and prediction, not world models.
- [NVIDIA FLARE toolkit](https://nvflare.readthedocs.io/en/main/welcome.html) (open source, near): A maintained free toolkit for training one model across sites that keep their own data, with controls for privacy and confidential computing; it is not specific to world models.
- [Sherpa.ai](https://www.sherpa.ai/) (company, near): Sells a platform for training AI models together on data that stays with each organisation, and lists manufacturing, healthcare and defence as markets; I saw no mention of robots, video or world models.
- [Federated Fine-Tuning of Vision-Language-Action Models testbed](https://arxiv.org/abs/2609.22973) (paper, near): Tests shared training of three robot-control models across two and three real sites and reports that matching centralised training on physical robots is difficult.
- [SAGE](https://arxiv.org/abs/2610.14089) (paper, near): Keeps raw images on smart glasses and sends only small protected representations to an outside vision-language model, tested on real glasses; it answers questions and does not predict what happens next.
- [IronCore Labs Cloaked AI](https://ironcorelabs.com/products/cloaked-ai/) (company, loose): Sells encryption for stored embeddings that keeps them searchable; it protects databases and does not let a model predict from the encrypted embeddings.
- [NVIDIA Confidential Computing](https://www.nvidia.com/en-us/data-center/solutions/confidential-computing) (company, near): Offers graphics cards that keep data and models hidden from the machine's operator during use, with proof of the hardware's state, and says any model can be moved in without code changes. The page does not mention world models or robot video.
- [VoltageGPU](https://docs.voltagegpu.com/inference) (company, near): Rents sealed virtual machines with graphics cards where a customer can run its own model, and serves chat models in sealed hardware; its ready-made service refuses video and embedding requests because no sealed version is available upstream.
- [NEURA Robotics (Smart Limbs and Neuraverse)](https://neura-robotics.com/data-sovereignty-in-cognitive-robotics/) (company, near): A robot maker that says its design processes data on the robot or in the plant and gives the benefit of joint training without releasing a factory's process knowledge. It is a marketing article with no technical detail and no mention of world models.
- [RoboFL](https://arxiv.org/abs/2609.34968) (paper, same): Trains a shared world-action model across separate sites by exchanging only small learned updates, never the recordings, and reports beating one centrally trained baseline by 12.23% on a real robot arm. The authors say it gives no formal privacy guarantee and that updates may still leak information.
- [FedWM-Guard](https://arxiv.org/abs/2609.29178) (paper, same): A short poster on cars training a shared driving world model without uploading raw data; it describes how a bad participant could corrupt the model's long-range predictions and proposes a defence, but gives an evaluation plan rather than results.
- [Privacy-Preserving Video Understanding with Small Vision-Language Models](https://arxiv.org/abs/2612.08468) (paper, near): Keeps home video on the device and sends only protected embeddings to a cloud model; matching clips to the same person fell from 0.840 to 0.310 on one dataset with action accuracy nearly unchanged. It answers questions about video and does not predict what happens next.

## Turned out not to match
- RoboFL counted as 'same': it does train a shared world-action model without moving recordings, but the authors make no formal privacy claim, say updates may still leak, and test only one base model with the same robot body at every site. It is a training method, not proof of private use.
- FedWM-Guard counted as 'same': it is a short poster about defending against bad participants and only outlines a planned evaluation, so it does not show that shared world-model training works.
- NEURA Robotics: its article makes a general claim about joint training without releasing process knowledge, with no technical detail and no world model, so it is weak evidence of a product.

## World model companies whose pages mention it
- [De¹](https://docs.de1.ai/de1-financial-world-model/privacy-preservation.md) (announced only): Its docs describe letting traders add to the shared model through protected labels and shared updates without revealing trades or strategies; the page shows no named users or results, and the blog menu marks the training service as coming soon.
- [Neura Robotics](https://neura-robotics.com/data-sovereignty-in-cognitive-robotics/) (announced only): A blog post claims its approach of processing data on the robot gives the benefit of joint training without raw process knowledge leaving the plant; it is about robot models, not world models, and gives no detailed method or proof.

## LLM companies it came from
Zocks, Quill, Enigmata, Sherpa.ai, Jinghua Misuan, DeepKernel, webAI, Munito AI
