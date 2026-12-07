# Computer Vision (ITAI 1378)

## About the course

This course teaches how machines see. It starts with classic image processing and machine learning, moves through neural networks, CNNs and transformers, and ends with vision-language models, AI agents that act on what they see, real-time object tracking, and deploying a model as a service. The final project puts the pieces together in a working system.

## What I learned

- **Image processing fundamentals:** pixels, color spaces, filtering, edges and thresholds with OpenCV.
- **Computer vision with classic machine learning:** features plus classifiers such as SVM.
- **Neural networks and convolutional neural networks (CNNs)** for images.
- **Advanced CNN architectures and transfer learning:** reusing pretrained models, and fine-tuning or freezing layers.
- **Vision transformers and image segmentation.**
- **Vision-language models (VLMs):** asking questions about images.
- **Computer vision agents and agent frameworks:** connecting a vision model to tools and actions.
- **Real-time object detection and tracking with YOLO**, and zone-based analytics.
- **Video analysis and summarization.**
- **Model optimization and deployment as an API.**

## Assignments

### Labs

Folder: [Labs/](Labs/)

| Module | Lab | File |
|---|---|---|
| 1 | Introduction to computer vision | [docx](Labs/Lab01_JorgePeguero_ITAI1378.docx) |
| 2 | Image processing fundamentals | [notebook](Labs/Module02_Image_Processing_Fundamentals.ipynb) |
| 3 | Machine learning for computer vision | [notebook](Labs/Module03_ML_for_CV_B.ipynb) · [image classification with SVM (pdf)](Labs/Lab03b_Image_Classification_with_SVM.pdf) |
| 4 | Neural networks | [notebook](Labs/Module04_Neural_Networks.ipynb) |
| 5 | Convolutional neural networks | [notebook](Labs/Module05_Convolutional_Neural_Networks.ipynb) |
| 8 | Vision-language models | [notebook](Labs/Module08_Vision_Language_Models.ipynb) |
| 9 | Computer vision agents | [notebook](Labs/Module09_CV_Agents.ipynb) |
| 10 | Agent frameworks | [notebook](Labs/Module10_Agent_Frameworks.ipynb) |
| 11 | Real-time object tracking | [notebook](Labs/Module11_Real_Time_Object_Tracking.ipynb) |

### Final project: Fire Detection Agent

Folder: [Final_Project_Fire_Detection/](Final_Project_Fire_Detection/)

**Problem:** detect fire and smoke in video and alert someone, where a missed fire is far worse than a false alarm.

**Approach:** I trained a **YOLOv8 classification model** with transfer learning on The Wildfire Dataset (fire / no fire), then built an **alert agent** that watches a video, classifies frames and sends a **Telegram** message when it sees fire or smoke. Because a missed fire is the costly mistake, I chose the metric by the cost of errors, and focused on recall.

**Results:** recall of about 0.89 on the unseen test split. The confusion matrices, training curves and sample predictions are in the results folders.

| Path | Contents |
|---|---|
| [Notebooks/](Final_Project_Fire_Detection/Notebooks/) | `Yolo_TrainingAndEvaluation` (training and testing) and `FireDetection_Agent` (the alert agent) |
| [Documentation/](Final_Project_Fire_Detection/Documentation/) | Reports on training and evaluation, the agent, results discussion, key knowledge and improvements, AI usage and citations |
| [Data/](Final_Project_Fire_Detection/Data/) | Data documentation (PDF) |
| `Training Results/` | Training curves, confusion matrices, training and validation batches, and the final weights (`weights/last.pt`) |
| `Test Results/` | Confusion matrices and predictions on the test split |
| `requirements.txt`, `Acknowledgments.txt`, `LICENSE` | Dependencies, credits and license |

## How to run

The project was designed for Google Colab.

```bash
cd Final_Project_Fire_Detection
pip install -r requirements.txt
```

1. Open `Notebooks/Yolo_TrainingAndEvaluation_Jorge_Peguero_ITAI1378.ipynb` to retrain and evaluate the model.
2. Open `Notebooks/FireDetection_Agent_Jorge_Peguero_ITAI1378.ipynb` to run the alert agent. It needs a **Telegram bot token and chat ID**, which you create with [@BotFather](https://t.me/BotFather) and enter in the notebook. No token is stored in this repository.

## Data notes

The training data is **The Wildfire Dataset** by Ismail El Madafri, available on Kaggle, and is not included because of its size. [Data/Data_Jorge_Peguero_ITAI1378.pdf](Final_Project_Fire_Detection/Data/Data_Jorge_Peguero_ITAI1378.pdf) links the dataset and lists the demo videos used. Only the final weights (`last.pt`) are included. The per-epoch checkpoints and the demo video are not, because of their size.

Some lab notebooks are not included: the blank instructor templates, and the module 6 notebook, which is larger than 40 MB because of its embedded outputs.
