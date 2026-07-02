# Fruit Quality Prediction System

![Fruit Quality Prediction System](../works/fq4.png)

![Python](https://img.shields.io/badge/Python-3776AB?style=flat&logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat&logo=fastapi&logoColor=white)
![React](https://img.shields.io/badge/React-61DAFB?style=flat&logo=react&logoColor=black)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-06B6D4?style=flat&logo=tailwindcss&logoColor=white)
![TensorFlow](https://img.shields.io/badge/TensorFlow-FF6F00?style=flat&logo=tensorflow&logoColor=white)
![ONNX](https://img.shields.io/badge/ONNX-005CED?style=flat&logo=onnx&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?style=flat&logo=scikitlearn&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat&logo=postgresql&logoColor=white)

## Summary

Full-stack ML system that combines image-based fruit ripeness classification (90.10% accuracy) with multi-output post-harvest quality forecasting (R² > 0.99). The platform exposes both models through a web application with prediction history, interactive charts, and deployment-ready infrastructure.

## Situation

A confidential AgricTech/research client needed to turn research-oriented fruit quality models into an accessible web workflow supporting image classification, environmental/storage parameter prediction, and repeatable deployment. The project involved two complementary ML tasks: classifying fruit images into ripeness states (`unripe`, `ripe`, `overripe`) and predicting six post-harvest quality indicators from storage, packaging, and color inputs.

## Task

My responsibility was to design and develop the whole system, including:

- Data and model workflow integration.
- Backend API design.
- Frontend user experience.
- Model artifact loading strategy.
- Prediction history persistence.
- Deployment configuration.
- Documentation and handoff material.

## Action

- **Image classifier** — A MobileNetV2 model trained with transfer learning, then exported to ONNX for lightweight serverless inference.
- **Quality regressor** — A scikit-learn Random Forest regressor for multi-output prediction of six quality parameters.

I implemented a FastAPI backend with typed request/response schemas, dedicated prediction routes, health checks, diagnostics, and database-backed prediction history. The backend loads model artifacts from external model storage rather than committing large binaries into the deployable codebase.

I developed a React-style frontend that supports image upload, structured quality prediction inputs, charted degradation curves, and history viewing. The frontend calls the backend through a configurable API base URL so local and deployed environments share the same application flow.

For deployment, I used a split frontend/backend architecture suitable for Vercel, with model artifacts hosted separately and PostgreSQL used for prediction history.

## Result

The delivered system turned research models into a usable web application with end-to-end workflows for classification, quality prediction, visualization, and history tracking.

> | 📊 Metric | Value |
> |-----------|-------|
> | Image classifier accuracy | **90.10%** |
> | Image classifier F1 (macro) | **0.9013** |
> | Regressor R² (all 6 targets) | **> 0.99** |
> | Simultaneous prediction targets | **6** (weight loss, WVTR, O₂, CO₂, RH, firmness) |

The architecture also reduced deployment risk by exporting the classifier to ONNX and keeping heavyweight model artifacts outside the application source tree.

![Demo](screenshots/feijoa-quality-video%20(1).gif)
*Full application demo — classification, quality prediction, and charted forecasting*

| ![Classification](screenshots/fq1.png) | ![Quality Prediction](screenshots/fq2.png) | ![Prediction Curve](screenshots/fq3.png) |
|:---:|:---:|:---:|
| *Image classification* | *Quality prediction results* | *35-day quality curve* |

## Tech Stack

| ⚙️ Layer | 🛠 Technology |
| --- | --- |
| Frontend | React-style static frontend, Tailwind CSS, Axios, Recharts |
| Backend | Python, FastAPI, Pydantic, SQLAlchemy |
| Image ML | TensorFlow/Keras MobileNetV2, ONNX Runtime |
| Regression ML | scikit-learn Random Forest, StandardScaler |
| Database | PostgreSQL-compatible managed database |
| Model storage | External model artifact registry |
| Deployment | Separate serverless backend and static frontend deployments |

## Architecture Overview

The system uses a clear separation between the user interface, API layer, model artifacts, and persistence layer.

- Frontend handles image upload, parameter input, charts, navigation, and history display.
- Backend validates requests, runs model inference, and persists prediction summaries.
- Model artifacts are stored outside the application repository and loaded by the backend.
- Database stores prediction history without exposing customer or client data in this case study.

See [architecture.md](architecture.md) for the sanitized architecture diagram.

## Key Engineering Decisions

| Decision | Reason |
| --- | --- |
| Export classifier to ONNX | Avoided serverless bundle-size and cold-start issues from full TensorFlow runtime. |
| Keep model artifacts outside app source | Prevented large binaries and proprietary training artifacts from becoming part of the deployable codebase. |
| Use FastAPI with Pydantic schemas | Made prediction contracts explicit and easier to test/document. |
| Use separate classifier and regressor routes | Preserved clear boundaries between image inference and tabular quality forecasting. |
| Store prediction history in PostgreSQL | Supported auditability and repeat usage without relying on frontend-only state. |
| Make API URL environment-driven | Allowed the same frontend build pattern to work across local and deployed environments. |

<details>
<summary>📋 Evidence & Redaction Notes</summary>

### Evidence

Approved public evidence included in this case-study folder:

- Screenshots and demo media in [screenshots/](screenshots/).
- Sanitized deployment and configuration patterns in [scrubbed-config.example.yaml](scrubbed-config.example.yaml).
- Public-safe model metrics summarized above.

The case study intentionally does not include raw source files, datasets, trained model binaries, notebooks, secrets, logs, or private deployment URLs.

### Redaction Notes

The following items were excluded for safety:

- Raw proprietary application source code.
- `.env` files and any real environment values.
- Private client name and attribution.
- Raw datasets, image corpora, notebooks, and dissertation/internal documents.
- Model binaries such as `.pkl`, `.h5`, `.onnx`, and zip packages.
- Browser cache/profile files under temporary directories.
- Private deployment URLs, account names, and tokens.

Unknown or sensitive details are represented with neutral placeholders such as `Confidential Client`, `CLIENT_SERVICE`, `YOUR_API_URL`, `REDACTED_SECRET`, and `EXAMPLE_BUCKET_NAME`.

</details>
