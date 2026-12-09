# Hi, I'm André Silva 👋

MSc in **Artificial Intelligence** (FEUP / FCUP, University of Porto) focused on **Data Science, Machine Learning and Data Analytics**. My recent R&D work centres on **Graph Neural Networks (GNNs)** and **spatiotemporal modelling** for retail demand forecasting.

📍 Porto, Portugal · 💼 [LinkedIn](https://www.linkedin.com/in/andré-silva-88b39a282) · ✉️ andretiagosilva77@gmail.com

---

## 🎓 Academic Journey

| Period | Degree | Institution | Grade |
|---|---|---|---|
| 2021 – 2024 | BSc in Informatics and Computing Engineering | FEUP – University of Porto | 15 / 20 |
| 2024 – 2026 | MSc in Artificial Intelligence | FEUP / FCUP – University of Porto | 17 / 20 |

**Master's thesis:** *Enhancing Product-Level Demand Forecasting via Data-Driven Dynamic Graphs and Graph Neural Networks*

## 💼 Professional Journey

### Retail Consult KSR S.A. — Innovation Team Member *(Feb 2026 – Jul 2026)*
- **State of the art & dynamic graphs:** researched GNNs in retail and designed methods to build dynamic product graphs (no predefined physical topology) using sliding time windows, statistical measures (Spearman and CID) and threshold sparsification.
- **Modular architectures:** implemented hybrid spatiotemporal models, comparing decoupled pipelines (Graph2Vec) against end-to-end models combining spatial encoders (GCN, GAT) with temporal processors (LSTM, Time-Distributed MLP).
- **Leak-safe pipelines:** built multi-step recursive inference that updates the graph dynamically without future-data leakage.
- **Validation:** benchmarked on products categorised via ADI-CV², evaluating directional accuracy of demand trends (POCID).

### INESC TEC — SEM02, Tool for Responsible Innovation *(Jul 2024)*
- AI-assisted text analysis of written interviews to find textual patterns and reduce ambiguity in questionnaires.
- Developed a web app based on a protocol questionnaire that assesses both performance and whether a process qualifies as responsible innovation.

## 📚 Master's Projects by Course

| Repository | Course | Description |
|---|---|---|
| [Chess-Board-Recognition](https://github.com/Andre-Silva-03/Chess-Board-Recognition) | Computer Vision | Two-part pipeline that reads a photo of a real chess board. Classical OpenCV finds the board and occupied squares. Deep learning (PyTorch, YOLOv8) then counts and identifies pieces and rebuilds the position in FEN notation. |
| [Data-Complexity-Meta-Learning](https://github.com/Andre-Silva-03/Data-Complexity-Meta-Learning) | AI & Society | Describes the UCI Wine dataset with data complexity measures (`problexity`), meta-features (`pymfe`) and instance hardness (`pyhard`), then uses Instance Space Analysis to see which algorithms work best on which regions of the data. |
| [Dissertation25-26](https://github.com/Andre-Silva-03/Dissertation25-26) | Dissertation | MSc dissertation. Builds a new similarity graph of the product catalogue every day, encodes it with Graph2Vec, GCN or GAT, and feeds it into LSTM and MLP forecasters, tested with a product-level, seed-aware statistical protocol (Friedman/Nemenyi, Wilcoxon-Holm, hierarchical bootstrap). |
| [European-Road-Network-Analysis](https://github.com/Andre-Silva-03/European-Road-Network-Analysis) | Network Science | Models the European E-road network (1,174 cities, 1,417 links) as a graph. Measures its structure, finds critical bridges and Louvain communities, maps them with Cartopy, and stress-tests it against random failures and targeted attacks. |
| [Fraud-Detection-Imbalanced-Data](https://github.com/Andre-Silva-03/Fraud-Detection-Imbalanced-Data) | AI & Society | Benchmarks seven resampling techniques (RUS, ROS, SMOTE, ADASYN, SMOTE-ENN, SMOTE-Tomek) across three classifiers on the highly imbalanced ULB credit card fraud dataset (0.17% fraud), evaluated with macro precision/recall/F1 and ROC-AUC. |
| [GAN-Faces-vs-Deepfake-Detector](https://github.com/Andre-Silva-03/GAN-Faces-vs-Deepfake-Detector) | Deep and Reinforcement Learning | Generates synthetic faces with DCGAN, WGAN and WGAN-GP, compares them with FID, and trains a custom DenseNet-BC to tell real faces from fake ones. |
| [LLM-Controlled-Rover-ROS2](https://github.com/Andre-Silva-03/LLM-Controlled-Rover-ROS2) | Topics in Robotics | ROS 2 Humble workspace for Waveshare rovers driven by natural language. A local LLM (Gemma 2 via Ollama) turns chat into motion commands, and a safety-gated executor runs generated code only after static analysis. Tested in Gazebo with SLAM and Nav2 before real hardware. |
| [Missing-Data-Imputation-Analysis](https://github.com/Andre-Silva-03/Missing-Data-Imputation-Analysis) | AI & Society | Injects 30% missingness (MCAR, MAR, MNAR) into the Breast Cancer and Adult Income datasets, then compares Mean, k-NN and Iterative (MICE) imputation by their effect on a downstream classifier. |
| [Portugal-Temperature-Forecasting](https://github.com/Andre-Silva-03/Portugal-Temperature-Forecasting) | Time Series and Forecasting | Forecasts the monthly temperature range in mainland Portugal 24 months ahead, comparing SARIMA(X), Prophet, Random Forest, XGBoost and LSTM with rolling-window cross-validation. |
| [RL-Image-Super-Resolution](https://github.com/Andre-Silva-03/RL-Image-Super-Resolution) | Topics in Intelligent Systems | PyTorch reimplementation and extension of PixelRL-SR. A reinforcement learning agent upscales images pixel by pixel, choosing actions that include Transformer-based ones. |
| [Supermarket-Sales-Data-Profiling](https://github.com/Andre-Silva-03/Supermarket-Sales-Data-Profiling) | AI & Society | Data-quality audit of a three-branch supermarket sales dataset (1,000 invoices) using pandas and an automated `ydata-profiling` report: completeness, types, distributions and correlations. |

## 🛠️ Skills

- **Deep Learning:** ANN, CNN, GANs, Transformers, Attention, Autoencoders/VAEs, RNN/LSTM/GRU, Deep RL
- **Machine Learning & Data Science:** supervised/unsupervised learning, ensembles, feature engineering, EDA, preprocessing
- **Graphs & GNNs:** Graph2Vec, GCN, GAT, dynamic graphs, temporal networks, network science
- **Time series:** ACF/PACF, ARIMA/SARIMA/SARIMAX, stationarity, demand forecasting
- **Responsible AI & MLOps:** XAI (SHAP, LIME, ELI5), fairness, bias detection, hyperparameter tuning, deployment
- **Tools:** Python, PyTorch, TensorFlow, Scikit-learn, Pandas, NumPy, SQL, Django, Plotly, Matplotlib, Seaborn, Git, Docker, Linux

## 🌍 Languages
Portuguese (native) · English (C1)
