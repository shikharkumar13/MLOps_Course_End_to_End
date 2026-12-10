# MLOps for ML Practitioners

A 14-part series (Articles 0 to 12, plus the 7.5 checkpoint), with six optional prerequisite articles for beginners, on taking a machine learning model from a notebook to a real, monitored, automatically-deployed system. Built around one rule: **every command, every piece of code, and every tool version in these articles was actually run before it was written down.**

Where a claim could go stale, it's noted honestly instead of glossed over: MLflow's storage backend recently switched defaults in a way most existing tutorials haven't caught up to, the Model Registry's classic "stages" API is deprecated in favor of aliases, and at least four real bugs (a wrong accuracy figure, a broken AIC/BIC calculation, a narrative sequencing error, a `list`-vs-`tuple` crash) were caught by actually re-running the code before publishing, not assumed correct on the first pass.

---

## What is MLOps?

A trained model that works on your laptop and a system real users can depend on are two different achievements. MLOps, machine learning operations, is the engineering discipline that closes that gap: the practices, tools, and habits that make a model reliable, reproducible, and observable once it leaves your notebook.

It rests on four pillars, and this series is organized around building each one, in order:

- **Versioning.** Code, data, and models tracked together, so you can always answer what exactly produced a given prediction.
- **Reproducibility.** The same code, data, and parameters produce the same model, on any machine, not just yours.
- **Automation.** Building, testing, training, and deploying happen through repeatable pipelines instead of manual, error-prone steps.
- **Monitoring.** Something is always watching how a deployed model performs against fresh, real-world data, so decay gets caught in days, not in a quarterly report.

Why it's worth taking seriously: independent estimates from VentureBeat, Gartner, and McKinsey, taken across different years and methodologies, consistently find that most ML projects never reach production, and Article 0 walks through two real, opposite outcomes: Zillow's algorithmic home-buying business, which lost over $500 million partly because nothing was watching the model for drift, and Uber's internal Michelangelo platform, which turned "get a model to production reliably" into a solved, reusable capability across hundreds of projects.

---

## Prerequisite articles (optional)

The main series assumes you can already use a terminal, install Python packages, and organise code into scripts. If that's new to you, start here.

**These six articles are optional, but important if you're coming from a non-technical background** (or from notebooks only) and want a solid technical foundation before the MLOps articles. They assume no prior knowledge, explain every new term, and build on each other in order, so read them P1 to P6, then continue with Article 0. Like the main series, every command and output in them was actually run.

| # | Article | What it covers | Link |
|---|---------|-----------------|------|
| P1 | **How Software Development Actually Works** | Code, programs and files; how a program runs; packages and versions; local computer vs. server; clients, servers and APIs; configuration; Git and deploying, explained as ideas before any tool | [HTML](https://YOUR-USERNAME.github.io/YOUR-REPO-NAME/Prereq_P1_How_Software_Development_Works_Vibrant.html) |
| P2 | **The Terminal and Command Line** | The prompt, folders and files, pipes, running programs, background processes and `jobs`/`kill`, environment variables and `PATH`, reading unfamiliar commands, and working safely | [HTML](https://YOUR-USERNAME.github.io/YOUR-REPO-NAME/Prereq_P2_Terminal_and_Command_Line_Vibrant.html) |
| P3 | **Setting Up Your Computer: VS Code, Python and Git** | Installing all three on Windows, macOS or Linux; a tour of VS Code and its terminal; Python 3.13, pip and a first virtual environment; a script that checks the whole setup | [HTML](https://YOUR-USERNAME.github.io/YOUR-REPO-NAME/Prereq_P3_Setting_Up_VSCode_Python_Git_Vibrant.html) |
| P4 | **Python Environments and Packages** | What's inside `.venv`, what activating changes, version numbers and rules, reading a dependency conflict, writing `requirements.txt` and rebuilding an identical environment anywhere | [HTML](https://YOUR-USERNAME.github.io/YOUR-REPO-NAME/Prereq_P4_Python_Environments_and_Packages_Vibrant.html) |
| P5 | **How the Web Works: localhost, Ports and HTTP** | IP addresses and DNS, ports, a full HTTP request and response, status codes, sending JSON to a real API with `curl`, `127.0.0.1` vs. `0.0.0.0`, and how Docker's `-p` connects ports | [HTML](https://YOUR-USERNAME.github.io/YOUR-REPO-NAME/Prereq_P5_How_the_Web_Works_Vibrant.html) |
| P6 | **From Notebook to Python Project** | Converting a notebook to scripts, cells into functions, modules and imports, `if __name__ == "__main__"`, file paths, saving and loading models with joblib, and settings via options and environment variables | [HTML](https://YOUR-USERNAME.github.io/YOUR-REPO-NAME/Prereq_P6_From_Notebook_to_Python_Project_Vibrant.html) |

Each prerequisite comes in two designs with the same content: the links above open the colourful "route map" version (`..._Vibrant.html`), and a version matching the main series' look has the same filename without `_Vibrant`. As with the articles below, replace `YOUR-USERNAME` and `YOUR-REPO-NAME` once GitHub Pages is set up.

If you're already comfortable with Git, a terminal, virtual environments and Python scripts, skip straight to Article 0.

---

## The articles

Articles 7.5 to 12 build on one real, continuous project starting at Article 7.5: predicting customer churn on the real IBM Telco Customer Churn dataset (7,043 customers). Nothing before Article 7.5 uses invented placeholder projects either, Articles 1–7 use real datasets (Iris, UCI Heart Disease) throughout.

HTML files in this repo won't render in GitHub's own file viewer, GitHub only shows raw HTML as text. Enable **GitHub Pages** for this repository (Settings → Pages → deploy from branch, root) and the links below will open properly in a browser.

| # | Article | What it covers | Link |
|---|---------|-----------------|------|
| 0 | **Introduction to MLOps** | Why ML needs its own engineering discipline: real failure-rate statistics, the Zillow and Uber case studies, the four pillars, and the roadmap this series follows | [HTML](https://YOUR-USERNAME.github.io/YOUR-REPO-NAME/Article_0_Introduction_to_MLOps.html) |
| 1 | **Git & GitHub, Complete Guide** | Every core Git and GitHub concept and command, from a first commit to resolving a merge conflict | [HTML](https://YOUR-USERNAME.github.io/YOUR-REPO-NAME/Article_1_Git_GitHub_Complete_Guide.html) |
| 2 | **Git Hands-On: Iris Project** | The full Git workflow practiced end to end on a real classifier project | [HTML](https://YOUR-USERNAME.github.io/YOUR-REPO-NAME/Article_2_Git_ML_Project_Practice.html) |
| 3 | **Git + DVC: Heart Disease Project** | Versioning data and trained models alongside code, including a full pipeline and byte-for-byte time travel | [HTML](https://YOUR-USERNAME.github.io/YOUR-REPO-NAME/Article_3_Git_DVC_Heart_Disease_Project.html) |
| 4 | **Docker Fundamentals & Dockerfile** | Images, containers, layers, and writing a real Dockerfile line by line | [HTML](https://YOUR-USERNAME.github.io/YOUR-REPO-NAME/Article_4_Docker_Fundamentals_and_Dockerfile.html) |
| 5 | **Docker Hands-On: ML Project** | Containerizing a trained model and its Flask API into one portable image | [HTML](https://YOUR-USERNAME.github.io/YOUR-REPO-NAME/Article_5_Docker_ML_Project_Practice.html) |
| 6 | **Flask for ML Deployment** | Wrapping a trained model in a REST API, and the exact gotchas that break it in production | [HTML](https://YOUR-USERNAME.github.io/YOUR-REPO-NAME/Article_6_Flask_for_ML_Deployment.html) |
| 7 | **FastAPI & Pydantic for ML Deployment** | Modern, self-documenting API serving with automatic request validation | [HTML](https://YOUR-USERNAME.github.io/YOUR-REPO-NAME/Article_7_FastAPI_Pydantic_for_ML_Deployment.html) |
| 7.5 | **End-to-End Churn Pipeline** | The checkpoint: Git, DVC, Docker, and FastAPI wired into one real, continuous project on the Telco Customer Churn dataset | [HTML](https://YOUR-USERNAME.github.io/YOUR-REPO-NAME/Article_7_5_End_to_End_Churn_Pipeline.html) |
| 8 | **MLflow Experiment Tracking** | Logging every training run's parameters, metrics, and models so nothing gets lost or forgotten | [HTML](https://YOUR-USERNAME.github.io/YOUR-REPO-NAME/Article_8_MLflow_Experiment_Tracking.html) |
| 9 | **MLflow Model Registry** | Managing which model version is actually live, using aliases rather than the deprecated stages API | [HTML](https://YOUR-USERNAME.github.io/YOUR-REPO-NAME/Article_9_MLflow_Model_Registry.html) |
| 10 | **Pipeline Orchestration with Prefect** | Turning the training steps into a Prefect flow that runs every Monday, with retries and a record of every run; it registers a better model as `@challenger`, and a person decides whether to promote it | [HTML](https://YOUR-USERNAME.github.io/YOUR-REPO-NAME/Article_10_Pipeline_Orchestration_with_Prefect.html) |
| 11 | **CI/CD with GitHub Actions** | Running the API's tests and building the Docker image automatically on every push and pull request (CI), and what continuous delivery and secrets would add | [HTML](https://YOUR-USERNAME.github.io/YOUR-REPO-NAME/Article_11_CI_CD_with_GitHub_Actions.html) |
| 12 | **Unified Implementation** | Running MLflow as a server with Docker Compose, so the scripts, the Prefect pipeline and the API share one registry; promoting a model becomes a label change and a restart | [HTML](https://YOUR-USERNAME.github.io/YOUR-REPO-NAME/Article_12_Unified_Implementation.html) |

Replace `YOUR-USERNAME` and `YOUR-REPO-NAME` in each link once this repository and GitHub Pages are set up. The filenames themselves are exact and don't need to change.

---

## What makes this series different

Most MLOps material either stays entirely theoretical or demonstrates one tool in isolation. This series does neither:

- **One project, the whole way through.** Starting at Article 7.5, the same churn model is trained, tracked, registered, orchestrated, tested, and deployed, with every article's numbers matching exactly, because it's the same code and data every time.
- **Nothing is asserted without running it.** Server startup times, exact error messages, deprecation warnings, and API responses quoted in these articles come from actually executing the code, not from memory or documentation alone.
- **Version drift is called out, not hidden.** MLflow's default tracking backend changed to SQLite in a recent release, something most existing tutorials still don't reflect, and the Model Registry's stage-based API is explicitly flagged as deprecated with the current alias-based replacement taught instead.
- **Mistakes found during verification are shown, not silently fixed.** Several articles include a real bug that was caught by re-running the published code, what it was, and how it was corrected, rather than presenting a first draft as if it were always correct.

---

## Repository layout

```
.
├── Prereq_P1_How_Software_Development_Works.html          
│   ... P2 to P5 ...
├── Prereq_P6_From_Notebook_to_Python_Project.html         
├── Article_0_Introduction_to_MLOps.html         ... through ...
├── Article_12_Unified_Implementation.html
└── README.md
```

The `.html` files are the ones meant to be read. Most articles also have an older `.md` version; where the two differ, the `.html` file is the current one.

## License

MIT.
