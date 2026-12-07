# Deep Learning (ITAI 2376)

## About the course

This course follows deep learning from a single neuron to AI agents. It covers the main network families (feed-forward, convolutional, recurrent, transformers, autoencoders, GANs and diffusion models), and then moves to reinforcement learning, reasoning models and agents that plan, remember and use tools. It ends with a capstone project.

## What I learned

- **Foundations:** neurons, layers, weights and bias, activation functions (ReLU, sigmoid, tanh, softmax), loss functions, backpropagation and optimizers. I built a small neural network from scratch.
- **The deep learning toolkit and AutoML:** TensorFlow and Keras, and AutoML tools (AutoGluon and H2O) with their trade-offs.
- **Convolutional neural networks (CNNs)** for images.
- **Sequence models:** RNNs and how they are used for language.
- **Transformers** and attention.
- **Generative models:** variational autoencoders (VAEs), generative adversarial networks (GANs) and diffusion models.
- **Reinforcement learning and agents.**
- **Advanced agents and reasoning models:** retrieval-augmented generation (RAG) and vector databases.
- **Agent planning, orchestration and memory** (short and long term), and building agents.

## Assignments

### Module assignments

Folder: [Assignments/](Assignments/)

| Module | Assignment | Files |
|---|---|---|
| 1 | Neural network from scratch | [notebook](Assignments/Module01_NeuralNetworkFromScratch.ipynb) · [commented version](Assignments/Module01_NeuralNetworkFromScratch_commented.ipynb) |
| 2 | **A02:** AutoML tools, AutoGluon vs. H2O | [slides](Assignments/A02a_AutoML_Slides_JorgePeguero_ITAI2376.pdf) · [report](Assignments/A02b_AutoML_Report_JorgePeguero_ITAI2376.pdf) · [notebook](Assignments/A02_AutoGluon_vs_H2O_AutoML_Regression.ipynb) |
| 3 | **A03:** The Neural Network Zoo, each architecture explained as an animal (FNN as a rhino, CNN as a mantis shrimp, RNN as an elephant, Transformer as an octopus, GAN as a stick insect) | [pdf](Assignments/A03_NeuralNetworkZoo_JorgePeguero_ITAI2376.pdf) |
| 4 | **A04:** Weights, bias and activation functions, explained to an eleven-year-old | [pdf](Assignments/A04_Neurons_Explained_JorgePeguero_ITAI2376.pdf) |
| 5 | **A05:** Sequence modeling and NLP, analyzed through the film *Arrival* (2016) | [pdf](Assignments/A05_Arrival_NLP_JorgePeguero_ITAI2376.pdf) |
| 9 | Diffusion models | [notebook](Assignments/Module09_DiffusionModels_Notebook_JorgePeguero_ITAI2376.ipynb) · [report](Assignments/Module09_DiffusionModels_Report_JorgePeguero_ITAI2376.pdf) |

### Capstone: ReAct Research Agent

Folder: [Capstone_ReAct_Research_Agent/](Capstone_ReAct_Research_Agent/)

**Problem:** language models write fluent answers but can invent facts and cannot show where they come from.

**Approach:** a research assistant built with LangGraph that follows a ReAct loop (Thought, Action, Observation). It searches the web, reads the pages, judges each source (author, domain, date, whether it cites its own sources), and writes a short answer in which every claim cites a source it actually read. The references are built by code, not by the model, and a citation to a source that was never read is marked `[unverified]`. It also blocks harmful requests, asks a clarifying question when a request is vague, and learns which source types the user trusts from 1 to 5 star ratings. The interface is a Gradio chat.

**Results:** I evaluated it on a set of normal, ambiguous, blocked and rated questions, checked the answers by hand, and re-ran some questions after feedback. I wrote the limits down next to the wins: it did not answer every research question.

| File | What it is |
|---|---|
| [PROJECT_DESCRIPTION.md](Capstone_ReAct_Research_Agent/PROJECT_DESCRIPTION.md) | Full description, features, setup and evaluation summary |
| [FN_Notebook_JorgePeguero_ITAI2376.ipynb](Capstone_ReAct_Research_Agent/FN_Notebook_JorgePeguero_ITAI2376.ipynb) | The agent code |
| [FN_Code_JorgePeguero_ITAI2376.pdf](Capstone_ReAct_Research_Agent/FN_Code_JorgePeguero_ITAI2376.pdf) | Code listing |
| [FN_Proposal_JorgePeguero_ITAI2376.pdf](Capstone_ReAct_Research_Agent/FN_Proposal_JorgePeguero_ITAI2376.pdf) | Proposal |
| [FN_Report_JorgePeguero_ITAI2376.pdf](Capstone_ReAct_Research_Agent/FN_Report_JorgePeguero_ITAI2376.pdf) | Report |
| [FN_Evaluation_JorgePeguero.pdf](Capstone_ReAct_Research_Agent/FN_Evaluation_JorgePeguero.pdf) | Evaluation write-up |
| [evaluation/](Capstone_ReAct_Research_Agent/evaluation/) | Scored results and full reports, before and after feedback |
| [FN_Video_JorgePeguero_Group_ITAI2376.mp4](Capstone_ReAct_Research_Agent/FN_Video_JorgePeguero_Group_ITAI2376.mp4) | Group presentation video |

### Course portfolio

[Deep_Learning_Course_Portfolio_ITAI2376.pdf](Deep_Learning_Course_Portfolio_ITAI2376.pdf): a short presentation of what I learned across the course.

## How to run

Open the notebooks in Google Colab. The research agent needs a **Gemini API key** from [Google AI Studio](https://aistudio.google.com/), stored as a Colab secret named `GEMINI_API_KEY`. No key is stored in the notebook. Run all cells, and the last cell starts the Gradio app. The agent's packages are listed in its [project description](Capstone_ReAct_Research_Agent/PROJECT_DESCRIPTION.md).

## Data notes

The assignments use data loaded inside the notebooks. The agent needs no dataset, only web access and an API key. The diffusion-model notebook is large (about 5.6 MB) because it contains generated images.

Labs that I only have as blank instructor templates (modules 2, 4 and 13 starters, and the VAE tutorial) are not included.
