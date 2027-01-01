# Foundation Models on Microcontrollers and Micro-NPUs: A Survey, Taxonomy and the MCU-FIT Reporting Protocol

Companion repository for the survey *Foundation Models on Microcontrollers and Micro-NPUs: A Survey, Taxonomy and the MCU-FIT Reporting Protocol* by Dr Bibin Wilson (2026). It holds the paper list, every table of the survey in machine-readable form, the figures and example search queries.

## Contents

- [Paper list](#paper-list): all 148 works cited in the survey, newest first, with arXiv and DOI links.
- `references.csv`: the same references with year, type (peer-reviewed, arXiv-only, other), arXiv ID and DOI.
- `references.bib`: the same references as BibTeX (`@misc` entries; check fields before reuse).
- `tables/`: every table in the paper as CSV, with its caption in the first row. Numbers in the tables are as reported by the original authors, not re-run.
- `figures/`: the figures of the paper (PDF).
- `search/`: keyword queries written after the literature was gathered, for readers who want to run a comparable search, and `search_counts.py`, which counts matching records on arXiv and OpenAlex.

## MCU-FIT reporting card

The survey proposes MCU-FIT, a minimum reporting card for foundation-model payloads on microcontrollers and micro-NPUs (Section 10.3). The card is in [`tables/table-10.csv`](tables/table-10.csv) and the preliminary audit of selected works in [`tables/table-14.csv`](tables/table-14.csv). MCU-FIT is a proposal that has not been validated; audits of further works from their full texts are welcome as pull requests.

## Tables

| File | Caption | Rows |
| --- | --- | --- |
| [table-1](tables/table-1.csv) | Table 1. Positioning against related surveys. | 15 |
| [table-2](tables/table-2.csv) | Table 2. Device classes targeted by foundation-model-derived TinyML (approximate ranges set by us as a guide; vendor figures in Section 8). | 5 |
| [table-3](tables/table-3.csv) | Table 3. Taxonomy of representative methods (primary branch first). | 49 |
| [table-4](tables/table-4.csv) | Table 4. Payload models at or near MCU scale (as reported, not re-run). | 15 |
| [table-5](tables/table-5.csv) | Table 5. Compression families and what they save at MCU scale. | 9 |
| [table-6](tables/table-6.csv) | Table 6. Foundation models as tools: reported outcomes (as reported, not re-run). | 9 |
| [table-7](tables/table-7.csv) | Table 7. MCU and micro-NPU inference stacks. | 10 |
| [table-8](tables/table-8.csv) | Table 8. Micro-NPU and MCU platforms (vendor or paper figures; confirm against current datasheets). | 11 |
| [table-9](tables/table-9.csv) | Table 9. Representative deployments by application (as reported, not re-run). | 10 |
| [table-10](tables/table-10.csv) | Table 10. MCU-FIT minimum reporting card. | 6 |
| [table-11](tables/table-11.csv) | Table 11. ImageNet classification on MCUs (as reported, not re-run). | 8 |
| [table-12](tables/table-12.csv) | Table 12. Zero-shot classification across memory scales (as reported in each model's own paper, not re-run; datasets and parameter scopes differ between rows). | 5 |
| [table-13](tables/table-13.csv) | Table 13. Transformer and sequence foundation-model payloads on MCU-class hardware (as reported, not re-run; rows marked as simulated were not measured on a chip). | 9 |
| [table-14](tables/table-14.csv) | Table 14. MCU-FIT coverage of selected works (preliminary audit). | 6 |

## Reproducing the search counts

```
python3 search/search_counts.py search/queries.json --since 2020-01-01 --until 2026-12-18
```

The script needs only the Python standard library and network access to export.arxiv.org and api.openalex.org. It counts records published between the two dates.

## Contributing

Corrections, missing papers and new results are welcome as issues or pull requests. Please cite the original paper for every number you add.

## Citation

```
@misc{wilson2026tinyfm,
  title  = {{Foundation Models on Microcontrollers and Micro-NPUs: A Survey, Taxonomy and the MCU-FIT Reporting Protocol}},
  author = {Bibin Wilson},
  year   = {2026},
  url    = {https://github.com/bibinwils/awesome-tiny-foundation-models}
}
```

## Paper list

### 2027

- [53] T. C. Le, M. Szczepanski, M. Poreba. Enabling Fully Integer-Only Inference for Lightweight Detection Transformers. Journal of Systems Architecture 182:104092, 2027. DOI 10.1016/j.sysarc.2026.104092. arXiv 2607.24981. [arXiv](https://arxiv.org/abs/2607.24981) · [DOI](https://doi.org/10.1016/j.sysarc.2026.104092)
- [142] E. Cereda, D. Palossi. On-the-fly Knowledge Distillation of Vision Foundation Models on Ultra-low-power MCUs. Accepted at DATE 2027. arXiv 2612.28663, 2026. [arXiv](https://arxiv.org/abs/2612.28663)

### 2026

- [1] S. Somvanshi, M. M. Islam, G. Chhetri, R. Chakraborty, M. S. Mimi, S. A. Shuvo, K. S. Islam, S. A. Javed, S. A. Rafat, A. Dutta, S. Das. From Tiny Machine Learning to Tiny Deep Learning: A Survey. ACM Computing Surveys 58(7):1-33, 2026. DOI 10.1145/3776588. arXiv 2506.18927. [arXiv](https://arxiv.org/abs/2506.18927) · [DOI](https://doi.org/10.1145/3776588)
- [29] J. Yang, J. Liao, F. Lei, M. Liu, L. Long, J. Chen, H. Wan, B. Yu, W. Zhao. TinyFormer: Efficient Sparse Transformer Design and Deployment on Tiny Devices. IEEE Transactions on Circuits and Systems I: Regular Papers 73(5):3350-3362, 2026. DOI 10.1109/TCSI.2025.3638448. arXiv 2311.01759 (as TinyFormer: Efficient Transformer Design and Deployment on Tiny Devices). [arXiv](https://arxiv.org/abs/2311.01759) · [DOI](https://doi.org/10.1109/TCSI.2025.3638448)
- [35] C. Zhao et al. MobileLLM-R1: Exploring the Limits of Sub-Billion Language Model Reasoners with Open Training Recipes. ICLR 2026. arXiv 2509.24945. [arXiv](https://arxiv.org/abs/2509.24945)
- [39] V. C. Ngo. te-comp: A Complete MLIR Compiler Generating Self-Contained C Inference Engines for MCUs. arXiv 2611.03710, 2026. [arXiv](https://arxiv.org/abs/2611.03710)
- [43] B. Wilson, V. Bevin, K. R. Ragesh, M. Sanjay, S. Vineeth, P. V. Ananthakrishnan, V. Rishikesh. What Survives Extreme Compression? Vision-Language Embedding Alignment at Microcontroller Scale. arXiv 2603.00136, 2026. [arXiv](https://arxiv.org/abs/2603.00136)
- [44] Y. Zhao et al. AdaDINO: Context-Adaptive DINO-Distilled Vision Foundation Models for Efficient Open-Vocabulary Edge Inference. arXiv 2604.15622, 2026. [arXiv](https://arxiv.org/abs/2604.15622)
- [52] S. Sah, R. Kumar. STResNet & STYOLO: A New Family of Compact Classification and Object Detection Models for MCUs. Canadian Conference on Artificial Intelligence 2026, PMLR 318:38-51. arXiv 2601.05364. [arXiv](https://arxiv.org/abs/2601.05364)
- [71] P. Dai, Z. Zhou, X. Xu, J. Wang, X. Wu, L. Duan. AutoMCU: Feasibility-First MCU Neural Network Customization via LLM-based Multi-Agent Systems. arXiv 2605.21560, 2026. [arXiv](https://arxiv.org/abs/2605.21560)
- [72] H. Zhu, G. L. Zhang, S. Huang. LLM-NAS: LLM-driven Hardware-Aware Neural Architecture Search. Proceedings of the Genetic and Evolutionary Computation Conference Companion (GECCO 2026), pp. 249-252. DOI 10.1145/3795101.3805321. arXiv 2510.01472. [arXiv](https://arxiv.org/abs/2510.01472) · [DOI](https://doi.org/10.1145/3795101.3805321)
- [75] C. Banbury, E. Njor, A. M. Garavagno, M. Mazumder, P. Warden, M. Kudlur, N. Jeffries, X. Fafoutis, V. J. Reddi. Wake Vision: A Tailored Dataset and Benchmark Suite for TinyML Computer Vision Applications. Journal of Data-centric Machine Learning Research 3(16):1-48, 2026, https://data.mlr.press/volumes/03.html. arXiv 2405.00892. [arXiv](https://arxiv.org/abs/2405.00892)
- [82] B. Wilson. When Does Replay Memory Earn Its Keep in Continual Object Detection? arXiv 2603.00138, 2026. [arXiv](https://arxiv.org/abs/2603.00138)
- [83] B. Wilson. TinySSL: Distilled Self-Supervised Pretraining for Sub-Megabyte MCU Models. arXiv 2605.08241, 2026. [arXiv](https://arxiv.org/abs/2605.08241)
- [84] STMicroelectronics. STM32N6 series product page (Cortex-M55, Neural-ART accelerator). Vendor documentation, https://st.com/en/microcontrollers-microprocessors/stm32n6-series.html, accessed December 2026.
- [86] Arm. Ethos-U55 and Ethos-U65 product pages, https://www.arm.com/products/silicon-ip-cpu/ethos/ethos-u55 and https://www.arm.com/products/silicon-ip-cpu/ethos/ethos-u65, Arm Ethos-U65 Product Brief (October 2020), and Arm Ethos-U Processor Series product brief (2024), https://armkeil.blob.core.windows.net/developer/Files/pdf/datasheets/arm-ethos-u-processor-series-product-brief.pdf. Vendor documentation, accessed December 2026.
- [87] Analog Devices. MAX78000 datasheet and product information. Vendor documentation, https://www.analog.com/en/products/max78000.html, accessed December 2026.
- [88] GreenWaves Technologies. GAP9 next generation processor for hearables and smart sensors, product brief, version 1.15. Vendor documentation, https://greenwaves-technologies.com/wp-content/uploads/2024/05/Product-Brief-GAP9-Sensors-General-V1_15.pdf, accessed December 2026.
- [122] Arm. Vela: neural network model compiler for Arm Ethos-U NPUs (ethos-u-vela). Software documentation, https://pypi.org/project/ethos-u-vela, accessed December 2026.
- [123] STMicroelectronics. ST Edge AI Core documentation (ST Neural-ART NPU concepts and operator support) and STM32Cube.AI model performance tables, including STM32N6. Software documentation, https://stm32ai-cs.st.com/assets/embedded-docs/stneuralart_programming_model.html, https://stm32ai-cs.st.com/assets/embedded-docs/stneuralart_operator_support.html and https://wiki.st.com/stm32mcu/wiki/AI%3ASTM32Cube.AI_model_performances, accessed December 2026.
- [124] PyTorch. ExecuTorch documentation: Arm Ethos-U backend. Software documentation, https://docs.pytorch.org/executorch/stable/backends/arm-ethos-u/arm-ethos-u-overview.html, and Arm examples in the ExecuTorch repository, https://github.com/pytorch/executorch/tree/main/examples/arm, accessed December 2026.
- [126] L. Capogrosso, M. Magno. TinyML Enhances CubeSat Mission Capabilities. ACM/IEEE ICCPS 2026, pp. 201-207. DOI 10.1109/ICCPS68698.2026.00026. arXiv 2603.20174. [arXiv](https://arxiv.org/abs/2603.20174) · [DOI](https://doi.org/10.1109/ICCPS68698.2026.00026)
- [127] M. Fasulo, G. Spacone, T. M. Ingolfsson, Y. Li, L. Benini, A. Cossettini. TinyMyo: a Tiny Foundation Model for Flexible EMG Signal Processing at the Edge. IEEE Transactions on Biomedical Engineering, 2026. DOI 10.1109/TBME.2026.3736157. arXiv 2512.15729. [arXiv](https://arxiv.org/abs/2512.15729) · [DOI](https://doi.org/10.1109/TBME.2026.3736157)
- [128] A. Tegon, N. Lehmann, Y. Li, A. Cossettini, L. Benini, T. M. Ingolfsson. FEMBA on the Edge: Physiologically-Aware Pre-Training, Quantization, and Deployment of a Bidirectional Mamba EEG Foundation Model on an Ultra-low Power Microcontroller. IEEE Transactions on Biomedical Engineering 73(8):2746-2757, 2026. DOI 10.1109/TBME.2026.3683482. arXiv 2603.26716. [arXiv](https://arxiv.org/abs/2603.26716) · [DOI](https://doi.org/10.1109/TBME.2026.3683482)
- [129] C. Chi et al. FM-FoG: A Real-Time Foundation Model-based Wearable System for Freezing-of-Gait Mitigation. Proceedings of the ACM on Interactive, Mobile, Wearable and Ubiquitous Technologies 10(3):1-31, 2026. DOI 10.1145/3831651. arXiv 2509.24176. [arXiv](https://arxiv.org/abs/2509.24176) · [DOI](https://doi.org/10.1145/3831651)
- [130] L. Pazmiño-Ortiz, A. Cuenca-Sánchez, I. Maldonado-Soliz. Tiny Transformers for TinyML: A Systematic Review of Deployment Readiness, Trustworthiness, and Benchmarking. Future Internet 18(11):589, 2026. DOI 10.3390/fi18110589. [DOI](https://doi.org/10.3390/fi18110589)
- [131] T.-H. Vu, N. H. Tu, T. Huynh-The, M. Voznak, K. Lee, S. Kim, Q.-V. Pham. Integration of TinyML and LargeML: A Survey of 6G and Beyond. IEEE Internet of Things Journal 13(10):20558-20582, 2026. DOI 10.1109/JIOT.2026.3674358. arXiv 2505.15854. [arXiv](https://arxiv.org/abs/2505.15854) · [DOI](https://doi.org/10.1109/JIOT.2026.3674358)
- [133] R. Bravin, M. Pavan, H. H. Y. Shalby, F. Pittorino, M. Roveri. EmbBERT: Attention Under 2 MB Memory (an earlier SSRN preprint, 2025, was titled EmbBERT-Q: Breaking Memory Barriers in Embedded NLP). Neural Networks 200:108800, 2026. DOI 10.1016/j.neunet.2026.108800. arXiv 2502.10001. [arXiv](https://arxiv.org/abs/2502.10001) · [DOI](https://doi.org/10.1016/j.neunet.2026.108800)
- [134] S. Kamath, A. Mathur, J. S. George, R. J. Pandya. Closing the Semantic-Edge Gap: Tiny Language Models for 6G Wireless Intelligence. arXiv 2609.03747, 2026. [arXiv](https://arxiv.org/abs/2609.03747)
- [135] Le Duc An, Le Duc Thanh, Vo Hoai Viet. A Hardware-Aware Comprehensive Study of Edge Vision Deployment with A Unified Hardware-Model-Runtime Mapping Framework. arXiv 2611.23705, 2026. [arXiv](https://arxiv.org/abs/2611.23705)
- [136] M. Pavan, L. Pezzarossa, F. Pittorino, M. Roveri, X. Fafoutis. What Changes after Deployment? A Survey on On-device Learning in TinyML. arXiv 2605.31226, 2026. [arXiv](https://arxiv.org/abs/2605.31226)
- [137] B. Boumedine. Streaming Speech Recognition on a Microcontroller: a 65.7M-Parameter Transducer in 2 and 4 Bits on the ESP32-P4. arXiv 2610.38739, 2026. [arXiv](https://arxiv.org/abs/2610.38739)
- [138] S. Sur, D. Ghosh, P. K. Singh, S. Romanov, A. Lyanova, D. Kaplun. Small Language Models: A Systematic Review of Architectures, Scaling, Applications, and Deployment. Big Data and Cognitive Computing 10(12):400, 2026. DOI 10.3390/bdcc10120400. [DOI](https://doi.org/10.3390/bdcc10120400)
- [139] O. Ghazal, T. Rahman, R. Shafik. TinyML: Applications, Algorithms, Co-design and Implementations. Chapter in Smart and Connected Health: AI, IoT, and Trustworthy Technologies (F. Firouzi, B. Farahani, K. Chakrabarty, eds.), Springer, pp. 473-541, 2026. DOI 10.1007/978-3-032-06286-4_6. arXiv 2612.17399. [arXiv](https://arxiv.org/abs/2612.17399) · [DOI](https://doi.org/10.1007/978-3-032-06286-4_6)
- [140] C. A. Eschiabel, G. L. Nazar. Towards Representative TinyML Benchmarks Through a Systematic Mapping of the Literature. arXiv 2612.25585, 2026. [arXiv](https://arxiv.org/abs/2612.25585)
- [141] W. Kalka, K. Faber, R. Xue, D. N. Jha, A. Slominski, R. Ranjan, T. Szydlo. Towards Tiny Autonomic Computing: Challenges, Enablers, and Open Research Directions. arXiv 2612.07995, 2026. [arXiv](https://arxiv.org/abs/2612.07995)
- [143] P. Bonazzi, L. Capogrosso, A. Celik, R. Manzo, M. Giordano, S. Ruciński, J. Hungerbuehler, M. Magno. TinyML Hits the Memory Wall: A Benchmark of Ten Sub-Watt Edge Devices. arXiv 2611.03392, 2026. [arXiv](https://arxiv.org/abs/2611.03392)
- [144] P. Bonazzi, N. Farronato, S. Zihlmann, H. Qin, M. Magno. PicoSAM3: Real-Time In-Sensor Region-of-Interest Segmentation. IEEE Sensors Journal, 2026 (early access). DOI 10.1109/JSEN.2026.3702561. arXiv 2603.11917. [arXiv](https://arxiv.org/abs/2603.11917) · [DOI](https://doi.org/10.1109/JSEN.2026.3702561)
- [145] R. Wang, V. J. B. Jung, P. Wiese, F. Conti, A. Burrello, L. Benini. TrainDeeploy: Hardware-Accelerated Parameter-Efficient Fine-Tuning of Small Transformer Models at the Extreme Edge. DATE 2026, pp. 1-7. DOI 10.23919/DATE69613.2026.11539322. arXiv 2603.09511. [arXiv](https://arxiv.org/abs/2603.09511) · [DOI](https://doi.org/10.23919/DATE69613.2026.11539322)
- [147] L. Capogrosso, P. Bonazzi, M. Magno. Performance Analysis of Edge and In-Sensor AI Processors: A Comparative Review. IEEE I2MTC 2026, pp. 1-6. DOI 10.1109/I2MTC66907.2026.11694692. arXiv 2603.08725. [arXiv](https://arxiv.org/abs/2603.08725) · [DOI](https://doi.org/10.1109/I2MTC66907.2026.11694692)
- [148] B. Wilson, A. Jacob. Prototype Quantisation for On-Device Open-Vocabulary Recognition: Protocols, Pitfalls, and Catalogue Capacity. arXiv 2612.20510, 2026. [arXiv](https://arxiv.org/abs/2612.20510)

### 2025

- [3] G. Giorgetti, D. P. Pau. Transitioning from TinyML to Edge GenAI: A Review. Big Data and Cognitive Computing 9(3):61, 2025. DOI 10.3390/bdcc9030061. [DOI](https://doi.org/10.3390/bdcc9030061)
- [4] H. A. Abushahla, D. Varam, A. J. N. Panopio, M. I. AlHajri. Neural Network Quantization for Microcontrollers: A Comprehensive Survey of Methods, Platforms, and Applications. arXiv 2508.15008, 2025. [arXiv](https://arxiv.org/abs/2508.15008)
- [6] Y. Zheng et al. A Review on Edge Large Language Models: Design, Execution, and Applications. ACM Computing Surveys 57(8):1-35, 2025. DOI 10.1145/3719664. arXiv 2410.11845. [arXiv](https://arxiv.org/abs/2410.11845) · [DOI](https://doi.org/10.1145/3719664)
- [7] A. Sharshar, L. U. Khan, W. Ullah, M. Guizani. Vision-Language Models for Edge Networks: A Comprehensive Survey. IEEE Internet of Things Journal 12(16):32701-32724, 2025. DOI 10.1109/JIOT.2025.3579032. arXiv 2502.07855. [arXiv](https://arxiv.org/abs/2502.07855) · [DOI](https://doi.org/10.1109/JIOT.2025.3579032)
- [23] V. J. B. Jung, A. Burrello, M. Scherer, F. Conti, L. Benini. Optimizing the Deployment of Tiny Transformers on Low-Power MCUs. IEEE Transactions on Computers 74(2):526-541, 2025. DOI 10.1109/TC.2024.3500360. arXiv 2404.02945. [arXiv](https://arxiv.org/abs/2404.02945) · [DOI](https://doi.org/10.1109/TC.2024.3500360)
- [30] A. Dequino, L. Bompani, L. Benini, F. Conti. Optimizing BFloat16 Deployment of Tiny Transformers on Ultra-Low Power Extreme Edge SoCs. Journal of Low Power Electronics and Applications 15(1):8, 2025. DOI 10.3390/jlpea15010008. [DOI](https://doi.org/10.3390/jlpea15010008)
- [31] P. Wiese, G. Islamoglu, M. Scherer, L. Macan, V. J. B. Jung, A. Burrello, F. Conti, L. Benini. Toward Attention-based TinyML: A Heterogeneous Accelerated Architecture and Automated Deployment Flow. IEEE Design & Test 42(5):63-72, 2025. DOI 10.1109/MDAT.2025.3527371. arXiv 2408.02473. [arXiv](https://arxiv.org/abs/2408.02473) · [DOI](https://doi.org/10.1109/MDAT.2025.3527371)
- [36] L. Ben Allal et al. SmolLM2: When Smol Goes Big, Data-Centric Training of a Fully Open Small Language Model. Conference on Language Modeling (COLM) 2025, pp. 3316-3346. DOI 10.52202/087201-0130. arXiv 2502.02737 (as SmolLM2: When Smol Goes Big, Data-Centric Training of a Small Language Model). [arXiv](https://arxiv.org/abs/2502.02737) · [DOI](https://doi.org/10.52202/087201-0130)
- [38] M. A. Haque, F. Rahman, K. D. Gupta, K. Shujaee, R. George. TinyLLM: Evaluation and Optimization of Small Language Models for Agentic Tasks on Edge Devices. arXiv 2511.22138, 2025. [arXiv](https://arxiv.org/abs/2511.22138)
- [41] F. Faghri et al. MobileCLIP2: Improving Multi-Modal Reinforced Training. Transactions on Machine Learning Research, 2025 (also presented at ICLR 2026). arXiv 2508.20691. [arXiv](https://arxiv.org/abs/2508.20691)
- [46] L. Zhong et al. Clip4Retrofit: Enabling Real-Time Image Labeling on Edge Devices via Cross-Architecture CLIP Distillation. CVPR Workshops 2025, pp. 3829-3837. arXiv 2505.18039. [arXiv](https://arxiv.org/abs/2505.18039)
- [49] H. Shu et al. TinySAM: Pushing the Envelope for Efficient Segment Anything Model. AAAI 2025, 39(19):20470-20478. DOI 10.1609/aaai.v39i19.34255. arXiv 2312.13789. [arXiv](https://arxiv.org/abs/2312.13789) · [DOI](https://doi.org/10.1609/aaai.v39i19.34255)
- [50] C. Zhou, X. Li, C. C. Loy, B. Dai. EdgeSAM: Prompt-In-the-Loop Distillation for SAM. International Journal of Computer Vision 133(12):8452-8468, 2025. DOI 10.1007/s11263-025-02562-9. arXiv 2312.06660. [arXiv](https://arxiv.org/abs/2312.06660) · [DOI](https://doi.org/10.1007/s11263-025-02562-9)
- [69] G. Wu, S. Tarkoma, R. Morabito. Consolidating TinyML Lifecycle with Large Language Models: Reality, Illusion, or Opportunity? IEEE Internet of Things Magazine 8(5):88-96, 2025. DOI 10.1109/MIOT.2025.3575927. arXiv 2501.12420. [arXiv](https://arxiv.org/abs/2501.12420) · [DOI](https://doi.org/10.1109/MIOT.2025.3575927)
- [70] C. El Zeinaty, W. Hamidouche, G. Herrou, D. Menard, M. Debbah. Can LLMs Revolutionize the Design of Explainable and Efficient TinyML Models? IJCNN 2025, pp. 1-10. DOI 10.1109/IJCNN64981.2025.11229057. arXiv 2504.09685. [arXiv](https://arxiv.org/abs/2504.09685) · [DOI](https://doi.org/10.1109/IJCNN64981.2025.11229057)
- [73] P. Zhu, Q. Wang, D. Agarwal, K. Partridge. LLM-Synth4KWS: Scalable Automatic Generation and Synthesis of Confusable Data for Custom Keyword Spotting. Interspeech 2025, pp. 2675-2679. DOI 10.21437/Interspeech.2025-1005. arXiv 2505.22995. [arXiv](https://arxiv.org/abs/2505.22995) · [DOI](https://doi.org/10.21437/Interspeech.2025-1005)
- [74] L. Gan, X. Li. SynTTS-Commands: A Public Dataset for On-Device KWS via TTS-Synthesized Multilingual Speech. arXiv 2511.07821, 2025. [arXiv](https://arxiv.org/abs/2511.07821)
- [79] J. Millar, Y. Huang, S. Sethi, H. Haddadi, A. Madhavapeddy. Benchmarking Ultra-Low-Power µNPUs. ACM MobiCom 2025, pp. 1060-1074. DOI 10.1145/3680207.3765264. arXiv 2503.22567. [arXiv](https://arxiv.org/abs/2503.22567) · [DOI](https://doi.org/10.1145/3680207.3765264)
- [80] A. Fanariotis, T. Orphanoudakis, V. Fotopoulos. Evaluating the Energy Efficiency of NPU-Accelerated Machine Learning Inference on Embedded Microcontrollers. arXiv 2509.17533, 2025. [arXiv](https://arxiv.org/abs/2509.17533)
- [113] A. Tschand et al. MLPerf Power: Benchmarking the Energy Efficiency of Machine Learning Systems from µWatts to MWatts for Sustainable AI. IEEE HPCA 2025, pp. 1201-1216. DOI 10.1109/HPCA61900.2025.00092. arXiv 2410.12032 (as MLPerf Power: Benchmarking the Energy Efficiency of Machine Learning Systems from Microwatts to Megawatts for Sustainable AI). [arXiv](https://arxiv.org/abs/2410.12032) · [DOI](https://doi.org/10.1109/HPCA61900.2025.00092)
- [115] A. Marafioti et al. SmolVLM: Redefining Small and Efficient Multimodal Models. COLM 2025, pp. 295-313. DOI 10.52202/087201-0010. arXiv 2504.05299. [arXiv](https://arxiv.org/abs/2504.05299) · [DOI](https://doi.org/10.52202/087201-0010)
- [118] C. Zhou et al. EdgeTAM: On-Device Track Anything Model. CVPR 2025. arXiv 2501.07256. [arXiv](https://arxiv.org/abs/2501.07256)
- [132] I. Lamaakal, Y. Maleh, K. El Makkaoui, I. Ouahbi, P. Pławiak, O. Alfarraj, M. Almousa, A. A. Abd El-Latif. Tiny Language Models for Automation and Control: Overview, Potential Applications, and Future Research Directions. Sensors 25(5):1318, 2025. DOI 10.3390/s25051318. [DOI](https://doi.org/10.3390/s25051318)
- [146] P. Bonazzi, N. Farronato, S. Zihlmann, H. Qin, M. Magno. PicoSAM2: Low-Latency Segmentation In-Sensor for Edge Vision Applications. IEEE SENSORS 2025, pp. 1-4. DOI 10.1109/SENSORS59705.2025.11330465. arXiv 2506.18807. [arXiv](https://arxiv.org/abs/2506.18807) · [DOI](https://doi.org/10.1109/SENSORS59705.2025.11330465)

### 2024

- [5] J. Xu et al. On-Device Language Models: A Comprehensive Review. arXiv 2409.00088, 2024. [arXiv](https://arxiv.org/abs/2409.00088)
- [11] M. Oquab et al. DINOv2: Learning Robust Visual Features without Supervision. TMLR 2024. arXiv 2304.07193. [arXiv](https://arxiv.org/abs/2304.07193)
- [22] M. Scherer, L. Macan, V. J. B. Jung, P. Wiese, L. Bompani, A. Burrello, F. Conti, L. Benini. Deeploy: Enabling Energy-Efficient Deployment of Small Language Models on Heterogeneous Microcontrollers. IEEE Transactions on Computer-Aided Design of Integrated Circuits and Systems 43(11):4009-4020 (ESWEEK special issue; presented at CASES 2024), 2024. DOI 10.1109/TCAD.2024.3443718. arXiv 2408.04413. [arXiv](https://arxiv.org/abs/2408.04413) · [DOI](https://doi.org/10.1109/TCAD.2024.3443718)
- [32] Z. Yang, R. Chen, T. Wu, N. Wong, Y. Liang, R. Wang, R. Huang, M. Li. MCUBERT: Memory-Efficient BERT Inference on Commodity Microcontrollers. IEEE/ACM ICCAD 2024. DOI 10.1145/3676536.3676747. arXiv 2410.17957. [arXiv](https://arxiv.org/abs/2410.17957) · [DOI](https://doi.org/10.1145/3676536.3676747)
- [34] Z. Liu et al. MobileLLM: Optimizing Sub-billion Parameter Language Models for On-Device Use Cases. ICML 2024. arXiv 2402.14905. [arXiv](https://arxiv.org/abs/2402.14905)
- [37] S. V. Kandala, P. Medaranga, A. Varshney. TinyLLM: A Framework for Training and Deploying Language Models at the Edge Computers. arXiv 2412.15304, 2024. [arXiv](https://arxiv.org/abs/2412.15304)
- [40] P. K. A. Vasu, H. Pouransari, F. Faghri, R. Vemulapalli, O. Tuzel. MobileCLIP: Fast Image-Text Models through Multi-Modal Reinforced Training. CVPR 2024. arXiv 2311.17049. [arXiv](https://arxiv.org/abs/2311.17049)
- [45] W. Chen, Z. Li, S. Xin. OmniVLM: A Token-Compressed, Sub-Billion-Parameter Vision-Language Model for Efficient On-Device Inference. arXiv 2412.11475, 2024. [arXiv](https://arxiv.org/abs/2412.11475)
- [48] Y. Xiong et al. EfficientSAM: Leveraged Masked Image Pretraining for Efficient Segment Anything. CVPR 2024. arXiv 2312.00863. [arXiv](https://arxiv.org/abs/2312.00863)
- [60] J. Lin et al. AWQ: Activation-aware Weight Quantization for LLM Compression and Acceleration. MLSys 2024. arXiv 2306.00978. [arXiv](https://arxiv.org/abs/2306.00978)
- [62] S. Ma et al. The Era of 1-bit LLMs: All Large Language Models are in 1.58 Bits. arXiv 2402.17764, 2024. [arXiv](https://arxiv.org/abs/2402.17764)
- [78] Y. D. Kwon, R. Li, S. I. Venieris, J. Chauhan, N. D. Lane, C. Mascolo. TinyTrain: Resource-Aware Task-Adaptive Sparse Training of DNNs at the Data-Scarce Edge. ICML 2024, PMLR 235:25812-25843. arXiv 2307.09988. [arXiv](https://arxiv.org/abs/2307.09988)
- [81] H. Müller, V. Kartsch, L. Benini. GAP9Shield: A 150GOPS AI-capable Ultra-low Power Module for Vision and Ranging Applications on Nano-drones. European Robotics Forum 2024, Springer Proceedings in Advanced Robotics, pp. 292-297. DOI 10.1007/978-3-031-76424-0_52. arXiv 2407.13706. [arXiv](https://arxiv.org/abs/2407.13706) · [DOI](https://doi.org/10.1007/978-3-031-76424-0_52)
- [85] Arm. Arm Ethos-U85: Addressing the High Performance Demands of IoT in the Age of AI. Arm Newsroom blog, 9 April 2024, https://newsroom.arm.com/blog/ethos-u85; and Ethos-U85 product page, https://www.arm.com/products/silicon-ip-cpu/ethos/ethos-u85, accessed December 2026.
- [94] P. Zhang, G. Zeng, T. Wang, W. Lu. TinyLlama: An Open-Source Small Language Model. arXiv 2401.02385, 2024. [arXiv](https://arxiv.org/abs/2401.02385)
- [97] S. Liu et al. Grounding DINO: Marrying DINO with Grounded Pre-Training for Open-Set Object Detection. ECCV 2024. arXiv 2303.05499. [arXiv](https://arxiv.org/abs/2303.05499)
- [108] Z. Liu et al. LLM-QAT: Data-Free Quantization Aware Training for Large Language Models. Findings of the Association for Computational Linguistics: ACL 2024, pp. 467-484. DOI 10.18653/v1/2024.findings-acl.26. arXiv 2305.17888. [arXiv](https://arxiv.org/abs/2305.17888) · [DOI](https://doi.org/10.18653/v1/2024.findings-acl.26)
- [112] A. Gu, T. Dao. Mamba: Linear-Time Sequence Modeling with Selective State Spaces. COLM 2024, pp. 469-500. DOI 10.52202/087200-0020. arXiv 2312.00752. [arXiv](https://arxiv.org/abs/2312.00752) · [DOI](https://doi.org/10.52202/087200-0020)
- [114] Z. Englhardt, R. Li, D. Nissanka, Z. Zhang, G. Narayanswamy, J. Breda, X. Liu, S. Patel, V. Iyer. Exploring and Characterizing Large Language Models for Embedded System Development and Debugging. Extended Abstracts of the CHI Conference on Human Factors in Computing Systems (CHI EA), 2024. DOI 10.1145/3613905.3650764. arXiv 2307.03817. [arXiv](https://arxiv.org/abs/2307.03817) · [DOI](https://doi.org/10.1145/3613905.3650764)
- [117] B. Xiao et al. Florence-2: Advancing a Unified Representation for a Variety of Vision Tasks. CVPR 2024. arXiv 2311.06242. [arXiv](https://arxiv.org/abs/2311.06242)
- [119] Z. Zhang, H. Cai, S. Han. EfficientViT-SAM: Accelerated Segment Anything Model Without Performance Loss. CVPR Workshops 2024, pp. 7859-7863. arXiv 2402.05008 (as EfficientViT-SAM: Accelerated Segment Anything Model Without Accuracy Loss). [arXiv](https://arxiv.org/abs/2402.05008)
- [125] L. Bompani, L. Crupi, D. Palossi, O. Baldoni, D. Brunelli, F. Conti, M. Rusci, L. Benini. Accelerating Image-based Pest Detection on a Heterogeneous Multicore Microcontroller. IEEE Transactions on AgriFood Electronics 2(2):170-180, 2024. DOI 10.1109/TAFE.2024.3451888. arXiv 2408.15911. [arXiv](https://arxiv.org/abs/2408.15911) · [DOI](https://doi.org/10.1109/TAFE.2024.3451888)

### 2023

- [2] J. Lin, L. Zhu, W.-M. Chen, W.-C. Wang, S. Han. Tiny Machine Learning: Progress and Futures. IEEE Circuits and Systems Magazine 23(3):8-34, 2023. DOI 10.1109/MCAS.2023.3302182. arXiv 2403.19076. [arXiv](https://arxiv.org/abs/2403.19076) · [DOI](https://doi.org/10.1109/MCAS.2023.3302182)
- [10] A. Kirillov et al. Segment Anything. ICCV 2023. arXiv 2304.02643. [arXiv](https://arxiv.org/abs/2304.02643)
- [12] H. Touvron et al. LLaMA: Open and Efficient Foundation Language Models. arXiv 2302.13971, 2023. [arXiv](https://arxiv.org/abs/2302.13971)
- [16] L. Zhu, L. Hu, J. Lin, W.-C. Wang, W.-M. Chen, C. Gan, S. Han. PockEngine: Sparse and Efficient Fine-tuning in a Pocket. IEEE/ACM MICRO 2023, pp. 1381-1394. DOI 10.1145/3613424.3614307. arXiv 2310.17752. [arXiv](https://arxiv.org/abs/2310.17752) · [DOI](https://doi.org/10.1145/3613424.3614307)
- [26] S. Jaiswal, R. K. K. Goli, A. Kumar, V. Seshadri, R. Sharma. MinUn: Accurate ML Inference on Microcontrollers. ACM LCTES 2023. DOI 10.1145/3589610.3596278. arXiv 2210.16556. [arXiv](https://arxiv.org/abs/2210.16556) · [DOI](https://doi.org/10.1145/3589610.3596278)
- [28] Y. Liang, Z. Wang, X. Xu, Y. Tang, J. Zhou, J. Lu. MCUFormer: Deploying Vision Transformers on Microcontrollers with Limited Memory. NeurIPS 2023. arXiv 2310.16898. [arXiv](https://arxiv.org/abs/2310.16898)
- [33] R. Eldan, Y. Li. TinyStories: How Small Can Language Models Be and Still Speak Coherent English? arXiv 2305.07759, 2023. [arXiv](https://arxiv.org/abs/2305.07759)
- [42] K. Wu et al. TinyCLIP: CLIP Distillation via Affinity Mimicking and Weight Inheritance. ICCV 2023. arXiv 2309.12314. [arXiv](https://arxiv.org/abs/2309.12314)
- [47] C. Zhang et al. Faster Segment Anything: Towards Lightweight SAM for Mobile Applications (MobileSAM). arXiv 2306.14289, 2023. [arXiv](https://arxiv.org/abs/2306.14289)
- [51] J. Moosmann, M. Giordano, C. Vogt, M. Magno. TinyissimoYOLO: A Quantized, Low-Memory Footprint, TinyML Object Detection Network for Low Power Microcontrollers. IEEE AICAS 2023. DOI 10.1109/AICAS57966.2023.10168657. arXiv 2306.00001. [arXiv](https://arxiv.org/abs/2306.00001) · [DOI](https://doi.org/10.1109/AICAS57966.2023.10168657)
- [59] E. Frantar, S. Ashkboos, T. Hoefler, D. Alistarh. GPTQ: Accurate Post-Training Quantization for Generative Pre-trained Transformers. ICLR 2023 (as OPTQ: Accurate Quantization for Generative Pre-trained Transformers). arXiv 2210.17323. [arXiv](https://arxiv.org/abs/2210.17323)
- [61] G. Xiao et al. SmoothQuant: Accurate and Efficient Post-Training Quantization for Large Language Models. ICML 2023. arXiv 2211.10438. [arXiv](https://arxiv.org/abs/2211.10438)
- [68] Z. Yu, Y. Fu, J. Yuan, H. You, Y. Lin. NetBooster: Empowering Tiny Deep Learning By Standing on the Shoulders of Deep Giants. ACM/IEEE DAC 2023, pp. 1-6. DOI 10.1109/DAC56929.2023.10247827. arXiv 2306.13586. [arXiv](https://arxiv.org/abs/2306.13586) · [DOI](https://doi.org/10.1109/DAC56929.2023.10247827)
- [91] A. Radford et al. Robust Speech Recognition via Large-Scale Weak Supervision (Whisper). ICML 2023. arXiv 2212.04356. [arXiv](https://arxiv.org/abs/2212.04356)
- [93] H. Liu, C. Li, Q. Wu, Y. J. Lee. Visual Instruction Tuning (LLaVA). NeurIPS 2023. arXiv 2304.08485. [arXiv](https://arxiv.org/abs/2304.08485)
- [96] H. Cai, J. Li, M. Hu, C. Gan, S. Han. EfficientViT: Lightweight Multi-Scale Attention for High-Resolution Dense Prediction. ICCV 2023. arXiv 2205.14756 (as EfficientViT: Multi-Scale Linear Attention for High-Resolution Dense Prediction). [arXiv](https://arxiv.org/abs/2205.14756)
- [99] R. He et al. Is Synthetic Data from Generative Models Ready for Image Recognition? ICLR 2023. arXiv 2210.07574. [arXiv](https://arxiv.org/abs/2210.07574)
- [100] A. Chen, D. M. Dohan, D. R. So. EvoPrompting: Language Models for Code-Level Neural Architecture Search. NeurIPS 2023. arXiv 2302.14838. [arXiv](https://arxiv.org/abs/2302.14838)
- [105] S. Hymel et al. Edge Impulse: An MLOps Platform for Tiny Machine Learning. MLSys 2023, pp. 254-268. arXiv 2212.03332. [arXiv](https://arxiv.org/abs/2212.03332)
- [116] X. Chu et al. MobileVLM: A Fast, Strong and Open Vision Language Assistant for Mobile Devices. arXiv 2312.16886, 2023. [arXiv](https://arxiv.org/abs/2312.16886)
- [121] T. Dettmers, A. Pagnoni, A. Holtzman, L. Zettlemoyer. QLoRA: Efficient Finetuning of Quantized LLMs. NeurIPS 2023. arXiv 2305.14314. [arXiv](https://arxiv.org/abs/2305.14314)

### 2022

- [15] J. Lin, L. Zhu, W.-M. Chen, W.-C. Wang, C. Gan, S. Han. On-Device Training Under 256KB Memory (MCUNetV3). NeurIPS 2022. arXiv 2206.15472. [arXiv](https://arxiv.org/abs/2206.15472)
- [54] A. Kusupati et al. Matryoshka Representation Learning. NeurIPS 2022. arXiv 2205.13147. [arXiv](https://arxiv.org/abs/2205.13147)
- [67] S. Mehta, M. Rastegari. MobileViT: Light-weight, General-purpose, and Mobile-friendly Vision Transformer. ICLR 2022. arXiv 2110.02178. [arXiv](https://arxiv.org/abs/2110.02178)
- [95] K. Wu et al. TinyViT: Fast Pretraining Distillation for Small Vision Transformers. ECCV 2022. arXiv 2207.10666. [arXiv](https://arxiv.org/abs/2207.10666)
- [98] M. Minderer et al. Simple Open-Vocabulary Object Detection (OWL-ViT). ECCV 2022, pp. 728-755. DOI 10.1007/978-3-031-20080-9_42. arXiv 2205.06230 (as Simple Open-Vocabulary Object Detection with Vision Transformers). [arXiv](https://arxiv.org/abs/2205.06230) · [DOI](https://doi.org/10.1007/978-3-031-20080-9_42)
- [109] E. J. Hu et al. LoRA: Low-Rank Adaptation of Large Language Models. ICLR 2022. arXiv 2106.09685. [arXiv](https://arxiv.org/abs/2106.09685)
- [110] T. Dao, D. Y. Fu, S. Ermon, A. Rudra, C. Ré. FlashAttention: Fast and Memory-Efficient Exact Attention with IO-Awareness. NeurIPS 2022. arXiv 2205.14135. [arXiv](https://arxiv.org/abs/2205.14135)

### 2021

- [8] R. Bommasani et al. On the Opportunities and Risks of Foundation Models. arXiv 2108.07258, 2021. [arXiv](https://arxiv.org/abs/2108.07258)
- [9] A. Radford et al. Learning Transferable Visual Models From Natural Language Supervision (CLIP). ICML 2021. arXiv 2103.00020. [arXiv](https://arxiv.org/abs/2103.00020)
- [14] J. Lin, W.-M. Chen, H. Cai, C. Gan, S. Han. MCUNetV2: Memory-Efficient Patch-based Inference for Tiny Deep Learning. NeurIPS 2021. arXiv 2110.15352. [arXiv](https://arxiv.org/abs/2110.15352)
- [18] R. David et al. TensorFlow Lite Micro: Embedded Machine Learning on TinyML Systems. MLSys 2021. arXiv 2010.08678. [arXiv](https://arxiv.org/abs/2010.08678)
- [21] A. Burrello, A. Garofalo, N. Bruschi, G. Tagliavini, D. Rossi, F. Conti. DORY: Automatic End-to-End Deployment of Real-World DNNs on Low-Cost IoT MCUs. IEEE Transactions on Computers 70(8):1253-1268, 2021. DOI 10.1109/TC.2021.3066883. arXiv 2008.07127. [arXiv](https://arxiv.org/abs/2008.07127) · [DOI](https://doi.org/10.1109/TC.2021.3066883)
- [24] A. Burrello, M. Scherer, M. Zanghieri, F. Conti, L. Benini. A Microcontroller is All You Need: Enabling Transformer Execution on Low-Power IoT Endnodes. IEEE International Conference on Omni-layer Intelligent Systems (COINS), pp. 1-6, 2021. DOI 10.1109/COINS51742.2021.9524173. [DOI](https://doi.org/10.1109/COINS51742.2021.9524173)
- [25] C. Banbury et al. MicroNets: Neural Network Architectures for Deploying TinyML Applications on Commodity Microcontrollers. MLSys 2021. arXiv 2010.11267. [arXiv](https://arxiv.org/abs/2010.11267)
- [27] C. Banbury et al. MLPerf Tiny Benchmark. NeurIPS Datasets and Benchmarks 2021. arXiv 2106.07597. [arXiv](https://arxiv.org/abs/2106.07597)
- [65] E. Liberis, L. Dudziak, N. D. Lane. muNAS: Constrained Neural Architecture Search for Microcontrollers. Proceedings of the 1st Workshop on Machine Learning and Systems (EuroMLSys), pp. 70-79, 2021. DOI 10.1145/3437984.3458836. arXiv 2010.14246. [arXiv](https://arxiv.org/abs/2010.14246) · [DOI](https://doi.org/10.1145/3437984.3458836)
- [92] A. Dosovitskiy et al. An Image is Worth 16x16 Words: Transformers for Image Recognition at Scale. ICLR 2021. arXiv 2010.11929. [arXiv](https://arxiv.org/abs/2010.11929)
- [104] H. Ren, D. Anicic, T. Runkler. TinyOL: TinyML with Online-Learning on Microcontrollers. IJCNN 2021, pp. 1-8. DOI 10.1109/IJCNN52387.2021.9533927. arXiv 2103.08295. [arXiv](https://arxiv.org/abs/2103.08295) · [DOI](https://doi.org/10.1109/IJCNN52387.2021.9533927)

### 2020

- [13] J. Lin, W.-M. Chen, Y. Lin, J. Cohn, C. Gan, S. Han. MCUNet: Tiny Deep Learning on IoT Devices. NeurIPS 2020. arXiv 2007.10319. [arXiv](https://arxiv.org/abs/2007.10319)
- [17] H. Cai, C. Gan, L. Zhu, S. Han. TinyTL: Reduce Memory, Not Parameters for Efficient On-Device Learning. NeurIPS 2020, pp. 11285-11297. arXiv 2007.11622 (as TinyTL: Reduce Activations, Not Trainable Parameters for Efficient On-Device Learning). [arXiv](https://arxiv.org/abs/2007.11622)
- [20] A. Garofalo, M. Rusci, F. Conti, D. Rossi, L. Benini. PULP-NN: Accelerating Quantized Neural Networks on Parallel Ultra-Low-Power RISC-V Processors. Philosophical Transactions of the Royal Society A 378(2164):20190155, 2020. DOI 10.1098/rsta.2019.0155. arXiv 1908.11263. [arXiv](https://arxiv.org/abs/1908.11263) · [DOI](https://doi.org/10.1098/rsta.2019.0155)
- [57] S. K. Esser et al. Learned Step Size Quantization. ICLR 2020. arXiv 1902.08153. [arXiv](https://arxiv.org/abs/1902.08153)
- [63] H. Cai, C. Gan, T. Wang, Z. Zhang, S. Han. Once-for-All: Train One Network and Specialize it for Efficient Deployment. ICLR 2020. arXiv 1908.09791. [arXiv](https://arxiv.org/abs/1908.09791)
- [90] Z. Sun et al. MobileBERT: a Compact Task-Agnostic BERT for Resource-Limited Devices. ACL 2020. arXiv 2004.02984. [arXiv](https://arxiv.org/abs/2004.02984)
- [101] M. Rusci, A. Capotondi, L. Benini. Memory-Driven Mixed Low Precision Quantization for Enabling Deep Network Inference on Microcontrollers. MLSys 2020, pp. 326-335. arXiv 1905.13082. [arXiv](https://arxiv.org/abs/1905.13082)
- [111] A. Katharopoulos, A. Vyas, N. Pappas, F. Fleuret. Transformers are RNNs: Fast Autoregressive Transformers with Linear Attention. ICML 2020. arXiv 2006.16236. [arXiv](https://arxiv.org/abs/2006.16236)

### 2019

- [58] K. Wang, Z. Liu, Y. Lin, J. Lin, S. Han. HAQ: Hardware-Aware Automated Quantization with Mixed Precision. CVPR 2019. arXiv 1811.08886. [arXiv](https://arxiv.org/abs/1811.08886)
- [64] H. Cai, L. Zhu, S. Han. ProxylessNAS: Direct Neural Architecture Search on Target Task and Hardware. ICLR 2019. arXiv 1812.00332. [arXiv](https://arxiv.org/abs/1812.00332)
- [76] A. Chowdhery, P. Warden, J. Shlens, A. Howard, R. Rhodes. Visual Wake Words Dataset. arXiv 1906.05721, 2019. [arXiv](https://arxiv.org/abs/1906.05721)
- [102] E. Liberis, N. D. Lane. Neural Networks on Microcontrollers: Saving Memory at Inference via Operator Reordering. arXiv 1910.05110, 2019. [arXiv](https://arxiv.org/abs/1910.05110)
- [103] I. Fedorov, R. P. Adams, M. Mattina, P. N. Whatmough. SpArSe: Sparse Architecture Search for CNNs on Resource-Constrained Microcontrollers. NeurIPS 2019. arXiv 1905.12107. [arXiv](https://arxiv.org/abs/1905.12107)
- [120] V. Sanh, L. Debut, J. Chaumond, T. Wolf. DistilBERT, a distilled version of BERT: smaller, faster, cheaper and lighter. 5th Workshop on Energy Efficient Machine Learning and Cognitive Computing at NeurIPS 2019. arXiv 1910.01108. [arXiv](https://arxiv.org/abs/1910.01108)

### 2018

- [19] L. Lai, N. Suda, V. Chandra. CMSIS-NN: Efficient Neural Network Kernels for Arm Cortex-M CPUs. arXiv 1801.06601, 2018. [arXiv](https://arxiv.org/abs/1801.06601)
- [56] B. Jacob et al. Quantization and Training of Neural Networks for Efficient Integer-Arithmetic-Only Inference. CVPR 2018. arXiv 1712.05877. [arXiv](https://arxiv.org/abs/1712.05877)
- [66] M. Sandler et al. MobileNetV2: Inverted Residuals and Linear Bottlenecks. CVPR 2018. arXiv 1801.04381. [arXiv](https://arxiv.org/abs/1801.04381)
- [106] T. Chen et al. TVM: An Automated End-to-End Optimizing Compiler for Deep Learning. OSDI 2018. arXiv 1802.04799. [arXiv](https://arxiv.org/abs/1802.04799)

### 2017

- [77] Y. Zhang, N. Suda, L. Lai, V. Chandra. Hello Edge: Keyword Spotting on Microcontrollers. arXiv 1711.07128, 2017. [arXiv](https://arxiv.org/abs/1711.07128)

### 2016

- [89] S. Han, H. Mao, W. J. Dally. Deep Compression: Compressing Deep Neural Networks with Pruning, Trained Quantization and Huffman Coding. ICLR 2016. arXiv 1510.00149. [arXiv](https://arxiv.org/abs/1510.00149)
- [107] M. Rastegari, V. Ordonez, J. Redmon, A. Farhadi. XNOR-Net: ImageNet Classification Using Binary Convolutional Neural Networks. ECCV 2016. arXiv 1603.05279. [arXiv](https://arxiv.org/abs/1603.05279)

### 2015

- [55] G. Hinton, O. Vinyals, J. Dean. Distilling the Knowledge in a Neural Network. arXiv 1503.02531, 2015. [arXiv](https://arxiv.org/abs/1503.02531)
