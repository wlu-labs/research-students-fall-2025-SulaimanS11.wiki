# paper 1

* Title and citation: Yeon, H., Eom, T., Jang, K. et al. DTUMOS, digital twin for large-scale urban mobility operating system. Sci Rep 13, 5154 (2023).
* Objectives   | develop an open-source, scalable digital twin for simulating large-scale urban mobility systems; address limitations in scalability, speed, and visualization of existing models
* Data/Methods | real-world data: taxi trip records, smart card, logistics; open road networks (OpenStreetMap); AI-based ETA model (CatBoost chosen); vehicle routing with OSRM; dispatch algorithm using combinatorial optimization and greedy methods; cloud deployment on Microsoft Azure
* Results & performance | - DTUMOS significantly outperforms state-of-the-art Amodeus in scalability and speed (handles >20,000 vehicles & 400,000 requests/day). - Learning-based ETA model 100× faster than APIs with similar accuracy. - Flexible, extensible: implemented in Seoul, New York, Chicago, Jeju, Yeouido across taxi, delivery, and on-demand services. - Case study: solved Seoul taxi shortage (≥50% supply increase required).
* Future scope | integrate multimodal transport (bus, subway); real-time operation; advanced algorithms for rebalancing, ride-sharing, and dynamic pricing; optimizing model for use in large cities; link to MaaS (Mobility-as-a-Service) and DTaaS (Digital-twin-as-a-service).
* Notes/keywords | keywords: digital twin, urban mobility, ETA, dispatch, scalability, MaaS; limitations: scalability; optimization of performance; excludes multimodal integration; privacy-sensitive data not open; some algorithms simplified (dispatch, ETA not fully optimized).


<img width="685" height="233" alt="image" src="https://github.com/user-attachments/assets/1507af0c-0608-47a7-9532-c0440cc0f7aa" />

<img width="685" height="729" alt="image" src="https://github.com/user-attachments/assets/fec764ff-51d8-4904-9d9f-4589cd85f30e" />




# paper 2

* Title and citation:
Microsoft AI (2025). The path to medical superintelligence. Microsoft AI News. https://microsoft.ai/news/the-path-to-medical-superintelligence/
* Objectives | advance beyond exam-style multiple-choice testing to real-world diagnostic reasoning; evaluate generative AI’s ability to sequentially diagnose complex medical cases; compare AI to expert physicians
* Data/Methods | – Dataset: 304 New England Journal of Medicine (NEJM) Case Records (Massachusetts General Hospital) – Benchmark: Sequential Diagnosis Benchmark (SD Bench) with iterative questioning/testing and cost accounting – AI system: Microsoft AI Diagnostic Orchestrator (MAI-DxO) – Evaluation: diagnostic accuracy vs. expert physicians; cost-effectiveness of diagnostic paths
* Results & performance | – MAI-DxO achieved up to 85% correct diagnoses on NEJM cases (4× higher than experienced physicians) – More cost-efficient than physicians in diagnostic resource usage – Showcased stronger reasoning than traditional USMLE-style benchmarks, which mostly test memorization
* Future scope | extend AI systems into real clinical workflows; ensure trust and safety; integrate with Microsoft’s broader health ecosystem (e.g., RAD-DINO for radiology, Dragon Copilot for clinicians); refine benchmarks for reasoning, not memorization; move toward “medical superintelligence”
* Notes/keywords | keywords: generative AI, medical superintelligence, diagnosis, benchmark, NEJM, clinical reasoning limitations: evaluation limited to retrospective NEJM cases; not yet validated in real-time patient care; issues of trust, safety, and regulatory acceptance remain

<img width="1024" height="720" alt="image" src="https://github.com/user-attachments/assets/5d12d6cb-0b61-4b47-9c39-a7b34bd5adcf" />

# paper 3

* Title and citation:
Lin, S., Xu, Y., Zhao, S., Wang, Y., & Xu, J. (2023). TransETA: transformer networks for estimated time of arrival with local congestion representation. Applied Intelligence, 53, 30384–30399. https://doi.org/10.1007/s10489-023-05139-6
* Objectives | improve vehicle ETA prediction accuracy by addressing limitations of LSTM-based models and underuse of local traffic information; design a hybrid deep learning model integrating congestion-aware GCN, transformer, and deep forest
* Data/Methods | – Datasets: Chengdu taxi dataset (9.7M trajectories), Porto taxi dataset (442 taxis, 1 year) – Modules: Graph Convolutional Network (local congestion features), Transformer (dynamic trajectory data), Deep Forest (static features) – Techniques: map-matching, equidistant resampling, Time2Vec for time encoding, ablation studies – Evaluation: compared with TEMP, XGBoost, LSTM, DeepTTE, DeepGTT using MAE & MAPE
* Results & performance | – Outperformed all baselines: – Chengdu: MAE ↓6.19s, MAPE ↓2.34% vs. DeepTTE – Porto: MAE ↓8.73s, MAPE ↓3.64% vs. DeepGTT – Ablation: each component (GCN, transformer, deep forest) contributed to performance gains; GCN most critical – More stable across long trips and congestion periods; better generalization across datasets
* Future scope | integrate multi-source and multimodal data (images, videos, resident behavior); develop automated hyperparameter search and neural architecture search to reduce manual tuning; adapt models to new cities with diverse road networks
* Notes/keywords |keywords: ETA prediction, transformer, graph convolutional network, deep forest, traffic congestion limitations: high dependence on large datasets; computationally intensive; domain adaptation required for new cities

<img width="855" height="449" alt="image" src="https://github.com/user-attachments/assets/16fe008e-0cb4-4352-9b97-701ea7e71b12" />
