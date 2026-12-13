# NEXUS ML STUDIO — MATH 461 Interactive Learning Environment

**Repository:** `NEXUS-ML-INTERACTIVE-STUDIO`  
**Student:** Kaifa Shareef · **Roll No:** BSM-23-26  
**Program:** BS Mathematics, Semester VII  
**Course:** MATH 461 — Machine Learning  
**Instructor:** Prof. Dr. Imran Javaid  
**Department:** CASPAM · Bahauddin Zakariya University, Multan

## Project vision
NEXUS ML Studio is an individual, mathematics-first learning website for the revised MATH 461 Fundamentals of Machine Learning course. It is designed around the competition theme: **From Mathematical Knowledge to Interactive Digital Artifacts**.

It combines topic explanations, mathematical formulations, interactive 2D and rotatable 3D views, stepwise algorithm animations, live browser-side calculations, what-if scenarios, model comparison, five digital artifacts, a semester project demonstrator, Python examples, dataset references and a 30-question assessment centre.

## Run locally
No build step or API key is required.

1. Download or clone this repository.
2. Open a terminal in the project folder.
3. Run a local static server, for example:
   ```bash
   python -m http.server 8000
   ```
4. Open `http://localhost:8000`.

Opening `index.html` directly may work for the shell, but a local server is recommended because the topic catalog is loaded from `data/topics.json`.

## Deploy to GitHub Pages
1. Create a public repository named `NEXUS-ML-INTERACTIVE-STUDIO`.
2. Upload all files and folders without changing their relative paths.
3. Open **Settings → Pages**.
4. Choose **Deploy from a branch**, select `main` and `/ (root)`, then save.
5. Wait for the public Pages URL and test it on desktop and mobile.

## Platform modules
- Command Center and course coverage map
- Foundations & Data laboratory
- Supervised and Unsupervised topic pages (all 19 revised topics)
- 2D / 3D Observatory
- Animation Lab (k-Means, decision split, gradient descent, kNN)
- Simulation Lab (regression, threshold metrics)
- What-if Playground (kNN, k-Means, outlier influence, classification threshold)
- Model Comparison Workbench
- Five working digital artifacts plus a feature-scaling bonus tool
- End-to-end FMCG stockout-risk project demonstrator
- Ten Python / Scikit-learn examples
- Dataset Repository
- 30-question Assessment Centre
- Offline topic-based course tutor

## Important academic and technical notes
- The browser simulations are educational models. They are not a production ML service.
- Synthetic examples are generated locally and must not be presented as real company, customer or student data.
- The stockout project is a demonstrator. No PND or bank confidential data is included.
- The tutor uses local topic-based responses and does not call an external generative AI API.
- The 3D visualization uses a lightweight custom canvas projection with interactive rotation; it is an educational visualization, not a scientific 3D rendering engine.
- The comparison workbench uses transparent teaching baselines and a shared held-out synthetic sample. For formal research, use stratified/time-aware splits, cross-validation and scikit-learn estimators.
- AI assistance was used in development. The student must inspect, test, modify and be able to explain the code and mathematics before submission. Update the AI-use/original-contribution statement to accurately reflect the work performed.

## Suggested live demonstration
1. Explain a mathematical foundation and derive a simple formula.
2. Change k in kNN and show how the neighborhood vote changes.
3. Rotate the 3D feature-space visualization.
4. Step through k-Means or gradient descent animation.
5. Change a simulation parameter and interpret the recomputed metrics.
6. Compare models on the same held-out sample.
7. Demonstrate one digital artifact and the stockout project pipeline.
8. Explain limitations, dataset provenance and the difference between a teaching demo and a production model.

## Source references
- Scikit-learn User Guide: https://scikit-learn.org/stable/user_guide.html
- NumPy documentation: https://numpy.org/doc/
- Pandas documentation: https://pandas.pydata.org/docs/
- UCI Machine Learning Repository: https://archive.ics.uci.edu/
- Google Machine Learning Crash Course: https://developers.google.com/machine-learning/crash-course

Check individual dataset licenses and cite the exact data source in any report or presentation.
