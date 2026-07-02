# Sanitized Architecture Overview

This project is a full-stack ML application for a confidential AgricTech/research client. The architecture separates user workflows, API orchestration, model inference, model artifact storage, and prediction persistence.

```mermaid
flowchart LR
    user["User"] --> frontend["Static Web Frontend<br/>React-style UI"]

    frontend --> upload["Image Upload Workflow"]
    frontend --> qualityForm["Quality Prediction Form"]
    frontend --> historyView["Prediction History View"]

    upload --> api["FastAPI Backend"]
    qualityForm --> api
    historyView --> api

    api --> classifier["Image Classifier<br/>MobileNetV2 exported to ONNX"]
    api --> regressor["Quality Regressor<br/>Random Forest multi-output model"]
    api --> db["Managed PostgreSQL<br/>Prediction History"]

    artifactStore["External Model Artifact Registry"] --> classifier
    artifactStore --> regressor

    api --> health["Health and Diagnostics Endpoints"]
```

## Boundaries

| Boundary | Responsibility |
| --- | --- |
| Frontend | Upload images, collect numeric inputs, render predictions, show charts and history. |
| Backend API | Validate inputs, call inference services, normalize responses, persist prediction history. |
| Classifier | Predict fruit state from image input. |
| Regressor | Predict six post-harvest quality indicators from structured inputs. |
| Database | Store prediction summaries and outputs for history retrieval. |
| Artifact storage | Host trained model files outside the application repository. |
| Deployment | Run frontend and backend as separate deployable units. |

## Main Workflows

1. Image classification:
   - User uploads an approved image file.
   - API validates the file.
   - ONNX classifier returns predicted state and class confidence scores.
   - API persists a summarized prediction record.

2. Quality prediction:
   - User submits storage, packaging, and color parameters.
   - API validates ranges using typed schemas.
   - Regressor predicts six quality targets.
   - API returns a structured response and persists the prediction.

3. Quality curve:
   - User selects environmental/color inputs.
   - API evaluates the regressor across a day range.
   - Frontend renders the returned time series as an interactive chart.

4. History:
   - Frontend requests paginated prediction history.
   - Backend reads sanitized prediction records from the database.
   - Results are displayed without exposing raw secrets or deployment details.

## Sanitized Deployment Shape

```mermaid
flowchart TB
    repo["Private Project Repository"] --> frontendDeploy["Static Frontend Deployment"]
    repo --> backendDeploy["Serverless Backend Deployment"]

    backendDeploy --> env["Environment Variables<br/>DATABASE_URL, MODEL_REGISTRY_USER, MODEL_REGISTRY_TOKEN"]
    backendDeploy --> modelRegistry["Model Artifact Registry"]
    backendDeploy --> postgres["Managed PostgreSQL"]

    frontendDeploy --> publicUrl["Public Web App URL"]
    publicUrl --> backendDeploy
```

## Safety Notes

- Real service names, private URLs, account IDs, tokens, and client identifiers are omitted.
- Model artifact paths are described generically rather than copied.
- The architecture diagram shows responsibilities and data flow, not proprietary implementation details.
