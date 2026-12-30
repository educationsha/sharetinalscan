# Shah Retinal Care — AI-Assisted Microaneurysm Detection

**AI-assisted fundus-image analysis prototype for microaneurysm detection using Microsoft Azure Custom Vision.**

This repository contains a lightweight web interface developed as part of the **Shah Retinal Care / SITER project**. The prototype allows a user to upload or capture a fundus image and submit it to an AI prediction service for experimental retinal-image analysis.

> **Medical safety:** This is a research/prototype system and **not a medical device or diagnostic system**. AI output must not be used as a substitute for examination or diagnosis by a qualified ophthalmologist/medical professional.

## Project Overview

```text
Fundus Image
     │
     ▼
Web Upload / Camera Capture
     │
     ▼
Azure Custom Vision Prediction Service
     │
     ▼
AI Classification Results
     │
     ├── Predicted class
     └── Confidence probability
     │
     ▼
Research / Demonstration Interface
```

## Technology

- HTML5 / CSS3 / JavaScript
- Browser image upload and camera capture
- Microsoft Azure Custom Vision
- REST API inference
- Client-side result visualization

## Current Functionality

The web prototype provides:

1. Fundus-image upload/capture.
2. Image preview.
3. Submission to an Azure Custom Vision prediction endpoint.
4. Display of the highest-ranked prediction results.
5. Confidence-probability visualization.
6. A medical-use disclaimer directing users to professional assessment.

## Research Context

The project explores the feasibility of combining **retinal image analysis, cloud AI, and lightweight web interfaces** for computer-aided screening research.

Potential research directions include:

- retinal microaneurysm detection;
- diabetic-retinopathy screening;
- lesion localization;
- explainable retinal AI;
- edge/cloud inference comparison; and
- privacy-preserving medical imaging pipelines.

## Responsible AI and Clinical Limitations

A prediction confidence score is not equivalent to clinical certainty. A clinically useful retinal-AI system would require:

- clinically validated datasets;
- expert ophthalmologist annotations;
- patient-level train/validation/test separation;
- external validation across institutions and devices;
- sensitivity/specificity analysis;
- ROC-AUC and PR-AUC;
- lesion-level localization metrics where appropriate;
- calibration analysis;
- demographic and dataset-shift analysis; and
- prospective clinical validation.

The present repository should therefore be treated as a **research and demonstration prototype**.

## 🔐 Security Note

The original prototype contains a Microsoft Azure Custom Vision prediction credential in client-side JavaScript. **A cloud API key must never be committed to a public repository or exposed in browser code.**

Before further public use:

1. Rotate/revoke the exposed Azure prediction credential.
2. Remove the credential from the repository history where appropriate.
3. Move inference behind a secured backend/API proxy.
4. Store secrets using environment variables or a managed secret store such as Azure Key Vault.
5. Apply authentication, rate limiting, input validation, and logging controls.

This security issue should be addressed before presenting the live application as a production deployment.

## Recommended Architecture for the Next Version

```text
Browser
   │
   │ HTTPS
   ▼
Secure Backend / API
   │
   ├── Authentication
   ├── Input validation
   ├── Rate limiting
   └── Secret management
   │
   ▼
Azure Custom Vision
   │
   ▼
Prediction Response
   │
   ▼
Sanitized Result
   │
   ▼
Browser
```

## Reproducibility Checklist

- [ ] Dataset source and licensing documented
- [ ] Annotation protocol documented
- [ ] Number of images reported
- [ ] Class distribution reported
- [ ] Train/validation/test split documented
- [ ] Azure Custom Vision project/model version recorded
- [ ] Evaluation metrics published
- [ ] Independent test set used
- [ ] API credentials removed from source code
- [ ] Secure backend implemented

## Authors

**Dr. Shahul Hameed C**  
AI & Autonomous System Software Lead, **EducationSha Tech Solutions**, Chennai, India  
Ph.D. in Computer Science & Engineering

Co-author: **S. Steffi**

GitHub: https://github.com/educationsha

## License and Data Rights

No explicit open-source license is currently declared. Verify the licensing, privacy, consent, and redistribution requirements for all retinal images, annotations, models, and third-party services before external use.
