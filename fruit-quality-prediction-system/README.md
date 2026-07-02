# Fruit Quality Prediction System

NDA-safe case study for a confidential client project in AgricTech and research.

## Summary

I designed and developed a full-stack machine learning system for fruit quality assessment and post-harvest prediction. The platform combines image-based ripeness classification with tabular quality forecasting, then exposes both models through a web application with prediction history, interactive charts, and deployment-ready infrastructure.

The public version of this case study excludes proprietary source code, private service URLs, credentials, datasets, and client identifiers. It focuses on the engineering decisions, architecture, measurable outcomes, and approved visual evidence.

## Situation

The client needed a usable software system that could turn research-oriented fruit quality models into an accessible web workflow. The system had to support image classification, environmental/storage parameter prediction, and repeatable deployment without bundling heavy training assets directly into the web application.

The project involved two complementary ML tasks:

- Classifying fruit images into ripeness states: `unripe`, `ripe`, and `overripe`.
- Predicting six post-harvest quality indicators from storage, packaging, and color inputs.

## Task

My responsibility was to design and develop the whole system, including:

- Data and model workflow integration.
- Backend API design.
- Frontend user experience.
- Model artifact loading strategy.
- Prediction history persistence.
- Deployment configuration.
- Documentation and handoff material.

The engagement is summarized publicly as a full-system design and development project for a confidential AgricTech/research client.

## Action

I built a two-model architecture with separate responsibilities:

- A MobileNetV2 image classifier trained with transfer learning, then exported to ONNX for lightweight serverless inference.
- A scikit-learn Random Forest regressor for multi-output prediction of six quality parameters.

I implemented a FastAPI backend with typed request/response schemas, dedicated prediction routes, health checks, diagnostics, and database-backed prediction history. The backend was designed to load model artifacts from external model storage rather than committing large model binaries or training assets into the deployable application.

I developed a React-style frontend that supports image upload, structured quality prediction inputs, charted degradation curves, and history viewing. The frontend calls the backend through a configurable API base URL so local and deployed environments can use the same application flow.

For deployment, I used a split frontend/backend architecture suitable for Vercel, with model artifacts hosted separately and PostgreSQL used for prediction history.

## Result

The delivered system turned research models into a usable web application with end-to-end workflows for classification, quality prediction, visualization, and history tracking.

Approved model outcomes:

| Model | Public-Safe Result |
| --- | --- |
| Image classifier | 90.10% held-out test accuracy |
| Image classifier | 0.9013 macro F1 |
| Regressor | R2 above 0.99 for all six targets on the held-out test set |
| Regressor | Six simultaneous targets: weight loss, WVTR, O2, CO2, RH, and firmness |

The architecture also reduced deployment risk by exporting the classifier to ONNX and keeping heavyweight model artifacts outside the application source tree.

## Tech Stack

| Layer | Technology |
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

## Evidence

Approved public evidence included in this case-study folder:

- Screenshots and demo media in [screenshots/](screenshots/).
- Sanitized deployment and configuration patterns in [scrubbed-config.example.yaml](scrubbed-config.example.yaml).
- Public-safe model metrics summarized above.

The case study intentionally does not include raw source files, datasets, trained model binaries, notebooks, secrets, logs, or private deployment URLs.

## Redaction Notes

The following items were excluded for safety:

- Raw proprietary application source code.
- `.env` files and any real environment values.
- Private client name and attribution.
- Raw datasets, image corpora, notebooks, and dissertation/internal documents.
- Model binaries such as `.pkl`, `.h5`, `.onnx`, and zip packages.
- Browser cache/profile files under temporary directories.
- Private deployment URLs, account names, and tokens.

Unknown or sensitive details are represented with neutral placeholders such as `Confidential Client`, `CLIENT_SERVICE`, `YOUR_API_URL`, `REDACTED_SECRET`, and `EXAMPLE_BUCKET_NAME`.
