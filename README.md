# Jorge Peguero · AI & Robotics Portfolio

## About me

Hi, I'm **Jorge Peguero**, a student in the **BAT in Artificial Intelligence and Robotics** at Houston Community College (HCC), with an expected graduation in spring 2028. I'm from A Coruña, Galicia, Spain, and I speak Spanish (native) and English (fluent).

When I first tried ChatGPT I was amazed, and I wanted to understand what happens underneath. So I started building: a system that tracks a soccer match, a fire-alert detector, machine learning models, and a research agent that cites its sources. I'm strongest in machine learning, data science and computer vision. I keep going until a project works, and I check honestly how well it works.

I'm looking for a job where I can develop myself, learn, and apply what I know.

### Contact

| | |
|---|---|
| Email | [jorgepeguero04@gmail.com](mailto:jorgepeguero04@gmail.com) |
| LinkedIn | [linkedin.com/in/jorge-felix-peguero-solis](https://www.linkedin.com/in/jorge-felix-peguero-solis) |
| GitHub | [github.com/JorgeFPegueroSolis](https://github.com/JorgeFPegueroSolis) |

### Skills and tools

Python · pandas · NumPy · scikit-learn · TensorFlow / Keras · YOLOv8 · OpenCV · spaCy · NLTK · LangGraph · Streamlit · Gradio · SQL (Oracle) · Docker · Git and GitHub · Google Colab · Raspberry Pi

---

## What is this repository?

This is my portfolio for the Applied AI and Robotics program. It collects the **assignments, labs and projects** I completed in eight courses. Each course has its own folder, and each folder has **one README** that explains what the course is about, what I learned, and what the assignments are.

My class notes are not included. Only the work I produced is.

Portfolio presentation: [docs/Portfolio_Presentation_JorgePeguero_ITAI2277.pdf](docs/Portfolio_Presentation_JorgePeguero_ITAI2277.pdf)

## How to navigate

Start with the course README, then open the files it links to.

| Folder | Course | What you'll find |
|---|---|---|
| [01_Natural_Language_Processing](01_Natural_Language_Processing/) | NLP (ITAI 2373) | Labs, the NewsBot midterm and the NewsBot final project |
| [02_Machine_Learning](02_Machine_Learning/) | Machine Learning (ITAI 1371) | Labs, midterm EDA, final project on regression and ensembles |
| [03_Database_Theory_and_Design](03_Database_Theory_and_Design/) | Database Theory and Design (ITSE 1346) | Module assignments, ERD and SQL projects |
| [04_Capstone_SoccerVision](04_Capstone_SoccerVision/) | Capstone (ITAI 2277) | SoccerVision, a match-analysis system, with code and all five phase reports |
| [05_Deep_Learning](05_Deep_Learning/) | Deep Learning (ITAI 2376) | Assignments and the ReAct research agent capstone |
| [06_Data_Science](06_Data_Science/) | Data Science (ITAI 2377) | Assignment briefs, datasets and starter notebooks |
| [07_Robotics_and_Electronics](07_Robotics_and_Electronics/) | Robotics and Electronics (ITAI 2374) | Assignments, labs and a Raspberry Pi 5 presentation |
| [08_Computer_Vision](08_Computer_Vision/) | Computer Vision (ITAI 1378) | Labs and the fire-detection final project |
| [docs](docs/) | | The portfolio presentation |

### Featured projects

- **SoccerVision** ([04_Capstone_SoccerVision](04_Capstone_SoccerVision/)): tracks players and the ball in broadcast video, maps them onto a real pitch, and computes possession, passes and heatmaps. Also available as its own repository: [JorgeFPegueroSolis/SoccerVision](https://github.com/JorgeFPegueroSolis/SoccerVision).
- **ReAct Research Agent** ([05_Deep_Learning](05_Deep_Learning/Capstone_ReAct_Research_Agent/)): a LangGraph agent that searches the web, judges its sources, and cites only what it actually read.
- **Fire Detection Agent** ([08_Computer_Vision](08_Computer_Vision/Final_Project_Fire_Detection/)): a YOLOv8 classifier that sends Telegram alerts when it sees fire or smoke.
- **NewsBot Intelligence System** ([01_Natural_Language_Processing](01_Natural_Language_Processing/Final_Project_NewsBot/)): classifies and analyzes news articles with classic NLP techniques.
- **Medical cost prediction** ([02_Machine_Learning](02_Machine_Learning/Final_Project/)): regression with cross-validation, tuning and a stacking ensemble.

## How to run the code

Most notebooks were written for **Google Colab**. To run one:

1. Open the `.ipynb` file in Colab (or in Jupyter locally).
2. Where a project has a `requirements.txt`, install it with `pip install -r requirements.txt`.
3. Follow the course README for data notes. Small datasets are included in the repository. Large files (videos, model weights) are not, and the README of the course says where to get them.

Projects that use an API key (Gemini, Telegram) read it from a Colab secret or an environment variable. **No keys are stored in this repository.**
