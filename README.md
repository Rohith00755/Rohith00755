# Hi, I'm Rohith 👋

**ECE Undergraduate | Embedded Systems & Firmware | Machine Learning | Computer Vision | Edge AI**

I'm pursuing a B.E. in Electronics and Communication Engineering at **KPR Institute of Engineering and Technology (KPRIET)**, graduating in **2028**. My interests span **core embedded engineering and firmware development** as well as **machine learning and edge AI**. I enjoy building systems that connect software, hardware, data, and real-world applications.

## About Me

- Interested in **Embedded C/C++, microcontroller firmware, hardware interfacing, communication protocols, and embedded Linux**.
- Also work on **machine learning, computer vision, data analysis, and edge-AI prototypes**.
- Focus on practical implementation, testing, clear documentation, and being transparent about what is implemented versus simulated or planned.

## Embedded Systems & Firmware Focus

- **Programming:** C, Embedded C, C++, Python
- **Microcontrollers & platforms:** STM32 (Nucleo-F446RE), ESP32 / ESP32-S3
- **Embedded Linux & edge platforms:** Linux, Raspberry Pi 5, NVIDIA Jetson Nano; QNX development/learning
- **Interfaces & communication:** UART, I2C, SPI, GPIO, TCP/IP, CAN-related project work
- **Tools:** STM32CubeIDE, Arduino IDE, Git, CMake, Linux command line
- **Engineering practices:** peripheral interfacing, debugging, protocol testing, build automation, technical documentation

## Machine Learning, Computer Vision & Edge AI Focus

- **Programming & data:** Python, Pandas, NumPy, SciPy
- **Machine learning:** scikit-learn (HistGradientBoosting, Random Forest, MLP, Logistic Regression, IsolationForest, TF-IDF), Keras, YOLOv8, Edge Impulse; model evaluation, calibration, and dataset preparation
- **Statistical learning & decision systems:** Wilson confidence intervals, Beta-Binomial Bayesian shrinkage, active-learning human overrides, explainable decision rules
- **Data intelligence:** search-term normalization, intent clustering, anomaly detection, uncertainty estimation, human-review workflows
- **Computer vision & edge inference:** OpenCV, ONNX Runtime, STM32 X-CUBE-AI
- **Application development:** Streamlit, Altair, Flask, FastAPI, React
- **Engineering tools:** automated testing, Git, Linux

> I distinguish implemented functionality from prototypes, simulations, and planned work. I only report model metrics or hardware validation when supported by recorded tests.

## Featured Embedded & Firmware Projects

### [O-SAFE — Embedded Safety Supervisor](https://github.com/Rohith00755/osafe-embedded-safety-supervisor)
C++17/POSIX TCP supervisor prototype with heartbeat monitoring, diagnostic state transitions, protocol parser tests, CMake, and a GitHub Actions build/test workflow. QNX target validation and physical vehicle integration remain future work.

### [GestureX — Smart Assistive Glove](https://github.com/Rohith00755/GestureX-Smart-Glove)
ESP32 wearable assistive-communication project using flex sensors and an MPU6050 IMU, streaming gesture states over Bluetooth Classic (`BluetoothSerial`) with relay-based appliance control.

### [Smart Water Purifier Monitoring](https://github.com/Rohith00755/Smart-Water-Purifier-Monitoring)
ESP32-S3 monitoring prototype integrating TDS and temperature sensing with an OLED interface. The repository documents simulated sensor values and limitations where applicable.

## Featured ML & Data Projects

### [Bank Term-Deposit Propensity ML](https://github.com/Rohith00755/bank-marketing-propensity-ml)
Reproducible tabular ML pipeline and interactive FastAPI demo on the public UCI Bank Marketing dataset (`45,211` raw records, `45,195` deduplicated modeling rows, pre-call `duration` leakage excluded). Compares `DummyClassifier`, `LogisticRegression`, `RandomForest`, and `HistGradientBoosting` with 5-fold stratified CV and 1,000-resample bootstrap 95% CIs (`0.8037` test ROC-AUC, `0.4398` PR-AUC, `0.4836` F1, `0.0825` Brier score, `4.27x` top-decile lift), exporting diagnostic plots, held-out sample predictions, and 11 automated tests.

### [TriageIQ — Search-Term Triage Engine](https://github.com/Rohith00755/search-term-triage-engine)
End-to-end 4-stage machine learning and statistical decision-support engine for paid-search query triage, structured across modular `frontend/` (Streamlit + Altair), `backend/`, `triage_engine/`, and `models/` stacks. Combines Word+Char TF-IDF + Logistic Regression semantic intent classification (`92.36%` 5-fold CV accuracy), a latent binomial CVR predictor (`0.7001` validation ROC-AUC), `IsolationForest` anomaly detection, Wilson score bounds, and Beta-Binomial empirical Bayes shrinkage with a 4-family supervised triage classifier (`HistGradientBoosting` champion: `98.80%` test accuracy, `0.9858` Macro F1, `0.9991` OvR ROC-AUC on `3,750` held-out queries; benchmarked against `RandomForest`, `MLPNeuralNet`, and `LogisticRegression`). Includes an interactive `ML Model Studio`, online active learning with 8x-weighted human review overrides, intent clustering (`16,775` clusters across `8,521` apps), an AI Search Copilot (`40+` intents), Google Ads exports, a `25,000`-query benchmark (`1,179` Promote / `5,267` Block / `18,554` Ignore; `$372,126.02` waste blocked), GitHub Actions CI, and `76` automated unit tests.

### [CropShield AI — Agricultural Advisory Prototype](https://github.com/Rohith00755/cropshield-ai)
React/Vite and Python API prototype for crop-related dashboards and advisory workflows. Some responses are demo/mock data. The prediction path is currently a prototype with rule-based output; it should not be treated as a validated trained-ML model. Model accuracy and field performance have not been established.

## Experience

**Machine Learning Intern — Krish Tech**  
Worked with YOLOv8 and Keras model training, dataset preparation/labeling using Edge Impulse, and Python GUI integration for prediction and confidence-score display.

## Achievements

- 1st Place — **AVANZARE V19.0 Hardware Hackathon**, IEEE Student Branch
- 3rd Place — IEEE Project Expo, KPR
- Winner — STEM Innovators Expo
- Finalist — SRM TRP Hackathon (IoT)

## Education

**B.E. Electronics and Communication Engineering**  
KPR Institute of Engineering and Technology (KPRIET)  
Expected graduation: 2028

## Connect

- **GitHub:** [@Rohith00755](https://github.com/Rohith00755)
- **LinkedIn:** [Rohith S](https://www.linkedin.com/in/rohith-sathish-971052327)
- **Email:** s.rohith.gt@gmail.com

---

*Portfolio focus: embedded systems, firmware development, microcontroller interfacing, machine learning, data-driven applications, computer vision, edge AI, model evaluation, testing, and transparent engineering documentation.*
