# Capstone: SoccerVision (ITAI 2277)

## About the course

The capstone is a semester-long project where I take one idea from a proposal to a deployed system. The work is split into five phases, each with its own deliverable: project definition, data, models, an integrated prototype, and final improvements with deployment.

## The project: SoccerVision

Professional soccer data from providers such as Opta or Wyscout is expensive. **SoccerVision** gets useful match statistics from a normal broadcast video.

- Detects and tracks players, referees and the ball (fine-tuned **YOLOv8** with **BoT-SORT** tracking).
- Splits players into two teams by jersey color.
- Maps every player and the ball onto a real 105 x 68 m pitch with a homography (pitch keypoints from **PnLCalib**).
- Computes ball trajectory, possession and passes.
- Draws team heatmaps, a ball path and a 2D replay of the match.
- Writes a match report with Gemini, based only on the computed numbers.
- Runs as a **Streamlit** app, packaged with **Docker** and deployed as a Hugging Face Space.

**Links:** [live demo (Hugging Face Space)](https://huggingface.co/spaces/JFpeguero/soccervision) (it runs on a paid GPU and is paused when not in use, so contact me if you want to try it) · [standalone repository](https://github.com/JorgeFPegueroSolis/SoccerVision) · [final presentation](docs/SoccerVision_Presentation_JorgePeguero_ITAI2277.pdf)

The full project description, with the pipeline, evaluation and credits, is in [SoccerVision_Project_Description.md](SoccerVision_Project_Description.md).

## What I learned

- **Defining a real problem** and scoping it so it can be finished.
- **Data work:** collecting and documenting data, and annotating evaluation clips by hand.
- **Model development:** fine-tuning a detector, comparing model sizes and input resolutions, and calibrating a camera to a field.
- **Systems integration:** chaining detection, tracking, team assignment, homography, possession and reporting into one pipeline.
- **Honest evaluation:** a model that scores well on its dataset can still fail on real video, so I test on real clips early and compare against my own hand labels.
- **Deployment:** Streamlit, Docker and Hugging Face Spaces, and keeping large model weights out of the repository.

## Assignments (the five phases)

| Phase | Deliverable | Files |
|---|---|---|
| 1. Project definition | Proposal deck | [pptx](docs/Phase%2001/Phase01_ProjectProposal_JorgePeguero_ITAI2277.pptx) |
| 2. Data | Data documentation and data notebook | [pdf](docs/Phase%2002/Phase02_DataDocumentation_JorgePeguero_ITAI2277.pdf) · [notebook](docs/Phase%2002/SoccerVision_Data.ipynb) |
| 3. Models | Model development report, tracking model and keypoints model notebooks | [docx](docs/Phase%2003/Phase3_JorgePeguero_ITAI2277.docx) · [tracking](docs/Phase%2003/Phase03_SoccerVision_TrackingModel_JorgePeguero_ITAI2277.ipynb) · [keypoints](docs/Phase%2003/Phase03_SoccerVision_KeypointsModel_JorgePeguero_ITAI2277.ipynb) |
| 4. Integrated system | Prototype report and pipeline demo | [prototype](docs/Phase%2004/Phase04_IntegratedSystemPrototype_JorgePeguero_ITAI2277.pdf) · [pipeline demo](docs/Phase%2004/Phase04_PipelineDemo_JorgePeguero_ITAI2277.pdf) |
| 5. Final improvements | Final report | [pdf](docs/Phase%2005/Phase05_FinalImprovements_JorgePeguero_ITAI2277.pdf) |

## Folder guide

| Path | Contents |
|---|---|
| `app.py` | Streamlit app |
| `src/` | Pipeline modules: tracking, teams, homography, ball, possession, heatmap, 2D rendering, report. `src/pnlcalib/` holds the third-party pitch calibration code and its license |
| `evaluation/` | My hand-annotated ground truth for 4 clips |
| `examples/` | Screenshots, heatmaps, ball path, and the output files of one example run |
| `weights/` | Tracker configuration. The model weights are not in the repository (see below) |
| `docs/` | Phase reports and presentation |
| `Dockerfile`, `requirements.txt`, `.streamlit/` | Packaging and configuration |

## How to run

```bash
cd 04_Capstone_SoccerVision
pip install -r requirements.txt
# put the model weights in weights/ (see weights/WEIGHTS_NOTES.md)
streamlit run app.py
```

With Docker: `docker build -t soccervision .` then `docker run -p 7860:7860 soccervision`. The weights must be in `weights/` before building. The match report needs a Gemini API key, which you provide as an environment variable or in `.streamlit/secrets.toml`. See the project description for the exact variable name.

## Data notes

- **Weights:** not stored because of size. [weights/WEIGHTS_NOTES.md](weights/WEIGHTS_NOTES.md) lists each file and where to download it.
- **Video:** the evaluation clips are copyrighted broadcast footage and are not included. The demo videos and the backup of full run results are not included because of their size. The Phase 4 demo is available in the PDF and in the live app.
- **Training data:** the detector was trained on [SoccerNet-Tracking](https://www.soccer-net.org/). Credits and licenses are in [THIRD_PARTY.md](THIRD_PARTY.md).
