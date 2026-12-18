# Chaewon Lee

Industrial Data Engineering at Hongik University (graduating February 2027).
I build AI systems end to end (agents, vision models, forecasting and optimisation) and spend as much effort on checking them as on building them: every project below has a README that says why it was built, what was tried, how it was evaluated and what the evaluation found, including where it falls short.

## Publication

Lee, C. et al. (2026). *Designing a Decision Support System for Drone-Based Emergency Blood Delivery: A Data-Driven Optimization Framework for Station Placement and Fleet Sizing in Seoul.* Asia Pacific Journal of Information Systems. First author. [Code and data pipeline](https://github.com/chaechae618/Drone-Optimization)

## Awards

| Year | Award | Project |
|---|---|---|
| 2026 | Creative Capstone Design Competition, 4th place overall | [SeoulFit](https://github.com/chaechae618/seoulfit) |
| 2026 | AI Value Creation Club Demo Day, Excellence Award | [M2M](https://github.com/chaechae618/M2M) |
| 2024 | CO-Data Station Competition, Council President's Award (7th overall) | [Drone blood delivery](https://github.com/chaechae618/Drone-Optimization) |

## Research experience

| When | Where | Work |
|---|---|---|
| July to August 2025 | Intelligent Bio-OptoMechatronics Lab, DGIST, research intern | [Needle puncture detection](https://github.com/chaechae618/Needle-insertion-force-prediction) (1D ResNet-18, ROC-AUC 0.9557), [needle safety on X-ray](https://github.com/chaechae618/Bio-image-classification) (YOLOv8s and MLP ensemble, accuracy 87.25 %), [robot arm segmentation](https://github.com/chaechae618/Medical-Robotic-Arm-Segmentation) |
| March to December 2024 | Artificial Intelligence Application Lab, Hongik University, research intern | [LLM judge study of medical chatbot answers](https://github.com/chaechae618/ChatbotQA-DA) (about 4,000 answers), [X2CT-GAN re-implementation](https://github.com/chaechae618/X2CT-GAN) |

## Projects

### AI agents and LLM systems

| Project | What it does | Evaluation |
|---|---|---|
| [SeoulFit](https://github.com/chaechae618/seoulfit) | Seoul itinerary planner: real walked courses, LLM planner, Critic and Repair against opening hours and travel time | 0.864 against 0.786 for a single GPT call, all 9 personas won; no closed venues against 7 |
| [M2M](https://github.com/chaechae618/M2M) | Career mentoring agent that refines a question and routes it to stored knowledge or a mentor persona | Routing accuracy 92.5 % on 80 held-out questions, up from 60.0 %, no wrong direct answers |
| [Gongsiri](https://github.com/chaechae618/gongsiri) | Disclosure risk agent for retail investors: rules decide, Solar explains | Same data, same verdict; every sentence traceable to a source |
| [SDV BOM impact agent](https://github.com/chaechae618/sdv-bom-impact-agent) | Maps an AUTOSAR change to the hardware it affects before merge | 31 changed lines reduced to 6 signal-level changes and the affected sensor |
| [Semiconductor anomaly agent](https://github.com/chaechae618/semiconductor-agent) | Isolation Forest on SECOM sensors, paper retrieval, Solar report | 13 of 79 flagged runs actually failed (ROC-AUC 0.537); what the report can and cannot claim |
| [Solar claim assistant](https://github.com/chaechae618/Solar-Insurance-Claim-Agent) | Receipt reading and hybrid retrieval for insurance review | Each answer sees at most 6 receipts, so totals need code, not retrieval |

### Vision and medical AI

| Project | What it does | Evaluation |
|---|---|---|
| [Food recognition and recommendation](https://github.com/chaechae618/2025_1_Food_recommendation_service) | YOLOv8s on 98 Korean dishes feeding a nutrition recommender | 55.3 % correct on 436 unseen photos against 97.5 % on training-pool images; half the labels missing from the nutrition DB |
| [Needle puncture detection](https://github.com/chaechae618/Needle-insertion-force-prediction) | Puncture moment from optical force signals | ROC-AUC 0.9557 against 0.9107 for an LSTM |
| [Needle safety on X-ray](https://github.com/chaechae618/Bio-image-classification) | Red-line detection, needle detection, geometric MLP ensemble | Accuracy 87.25 %, F1 0.88 |
| [Robot arm segmentation](https://github.com/chaechae618/Medical-Robotic-Arm-Segmentation) | SegFormer on 9,132 image-mask pairs | Mean IoU 98.57 % |
| [X2CT-GAN](https://github.com/chaechae618/X2CT-GAN) | 3D CT from two X-rays, re-implemented from the paper | Data checks that explain the blurry volumes |

### Data science, time series and optimisation

| Project | What it does | Evaluation |
|---|---|---|
| [Drone blood delivery](https://github.com/chaechae618/Drone-Optimization) | Station placement and fleet sizing from 937,409 blood release records | Delivery distance cut by 39.8 % (Wingcopter 198) and 34.0 % (DJI FlyCart30) |
| [TimeFlow](https://github.com/chaechae618/timeflow-v2) ([v1](https://github.com/chaechae618/timeflow-app), [v1.5](https://github.com/chaechae618/time-app_hard)) | Forecasting web app with an automatic model ensemble | Hold-out MASE 0.968 (v1) and 1.236 (v2) against 1.521 for seasonal naive |
| [SENTINEL](https://github.com/chaechae618/sentinel-anomaly) | Anomaly detection web app with detector voting and self-grading | F1 0.944 on large spikes, 0.452 on small ones; the self-grade is an upper bound |
| [Bearing remaining life](https://github.com/chaechae618/KSPHM-KIMM-challenge) | KSPHM-KIMM 2026 challenge: vibration features for bearing RUL | Leave-one-bearing-out: features alone (0.416) below an average-life prior (0.551) |
| [Loan default prediction](https://github.com/chaechae618/ML-Based-Financial-Risk) | Default prediction and credit-band risk factors | Reported 0.95 traced to imputation leakage; honest models 0.88 with default recall 0.54 |

### Hardware and other

| Project | What it does | Evaluation |
|---|---|---|
| [RPS-FPGA](https://github.com/chaechae618/rps-fpga) | Rock-paper-scissors game on a CNN accelerator written in Verilog | 1.9 ms per frame at 50 MHz, bit-exact with the golden model on the board |
| [Buckshot RL agent](https://github.com/chaechae618/BuckShotRL3) | Dueling Double DQN playing a Unity version of the turn-based game Buckshot Roulette (team project) | 98.7 % against random play, 30.0 % against a simple item-using rule |
| [Mood colour prototype](https://github.com/chaechae618/LLM-Based-System-for-Automated-Sentiment-Analysis) | Emotion keywords to a mood score and colour (hackathon) | Rule behaviour check: inflected words are missed |

## Skills

Python, PyTorch, scikit-learn, pandas, SQL, R; LangChain, Upstage Solar, FastAPI, Streamlit, Next.js; YOLO, SegFormer; statsmodels; Verilog and Vivado; Git.

Certifications: TOEIC Speaking IH (2025), TOEIC 800 (2025), SQLD (2024), ADsP (2023).

## Contact

codnjsruby1@naver.com
