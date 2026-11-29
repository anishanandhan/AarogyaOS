# Product Requirements Document (PRD): AarogyaOS

## 1. Executive Summary
AarogyaOS is a centralized rural healthcare command system and telemetry network designed to modernize the management of Primary Health Centres (PHCs) and Community Health Centres (CHCs). By integrating real-time inventory tracking, AI-driven clinical triage, and verified field telemetry, AarogyaOS provides district health administrators with a "single pane of glass" to manage resources, while empowering frontline workers and citizens with intelligent mobile tools.

## 2. Problem Statement
Rural healthcare infrastructure often suffers from:
*   **Medicine Stock-outs:** Lack of real-time visibility leads to surplus in some clinics and life-threatening shortages in others.
*   **Workforce Gaps:** Difficulty in tracking doctor attendance and ASHA worker field activities in remote areas.
*   **Delayed Care:** Limited access to immediate medical triage leads to late-stage presentations of manageable conditions.
*   **Data Silos:** Transactional data and clinical reporting are often disconnected, preventing proactive outbreak surveillance.

## 3. Goals & Objectives
*   **Zero Stock-outs:** Achieve 100% availability of essential medicines through automated redistribution recommendations.
*   **Verified Accountability:** Ensure 100% GPS and photo-verified attendance and field audits.
*   **Resilient Operations:** Provide "offline-first" capabilities for users in areas with intermittent connectivity.
*   **AI-Enhanced Efficiency:** Use multimodal AI to reduce administrative burden and provide instant patient risk assessments.

## 4. Target Users / Stakeholders
*   **District Health Administrators:** Use the Web Dashboard to monitor stock, approve transfers, and view analytics.
*   **ASHA Workers (Field Staff):** Use the Mobile App for door-to-door audits and telemetry logging.
*   **Medical Officers:** Use the system for roster management and inventory updates.
*   **Citizens (Patients):** Use the Mobile App for AI-powered symptom triage and health alerts.

## 5. Functional Requirements

### 5.1 Admin Command Center (Web)
*   **Real-time Dashboard:** Visualize district-wide stock levels, bed occupancy, and doctor rosters.
*   **Inventory Management:** Automated redistribution engine that suggests moving surplus stock to deficit areas.
*   **Workforce Telemetry:** Monitor GPS-verified check-ins and field audit progress.
*   **Offline Support:** PWA capabilities for accessing cached data during connectivity drops.

### 5.2 Citizen & ASHA Field App (Mobile)
*   **Verified Field Audits:** Capture door-to-door health data with mandatory GPS and photo verification.
*   **Offline Queue:** Store telemetry and audit data locally in SQLite when offline, with automatic background syncing.
*   **Push Notifications:** Receive health alerts and outbreak warnings via Firebase Cloud Messaging.

### 5.3 AI Agents (VaaniBot & Triage)
*   **VaaniBot (Voice Assistant):** 
    *   Multilingual voice-to-action processing.
    *   Support for administrative tasks (e.g., "Approve transfer of 500 units of Paracetamol").
    *   Attendance logging via voice.
*   **Visual Triage Agent:**
    *   Multimodal analysis of patient-submitted photos and descriptions.
    *   Generation of lay-language risk assessments and summaries.
    *   Appointment prioritization based on AI risk scores.

### 5.4 Analytics & Forecasting
*   **Footfall Forecasting:** Predict patient volume at specific PHCs using historical data.
*   **Outbreak Surveillance:** Detect environmental patterns and anomalies indicating potential disease outbreaks.

## 6. Non-Functional Requirements
*   **Performance:** High-performance data fetching using TanStack Query; sub-second AI inference for voice commands.
*   **Scalability:** Microservices architecture capable of handling district-wide telemetry streams.
*   **Reliability:** High-availability transactional backbone via AlloyDB.
*   **Resilience:** Offline-first architecture for both Web (Service Workers) and Mobile (Local SQLite).
*   **Security:** Rate limiting and secure service routing at the Gateway level.

## 7. System Architecture Overview
The system follows a layered microservices architecture:
1.  **Access Layer:** React 19 Web Dashboard and Flutter Mobile App.
2.  **Gateway Layer:** Node.js/Express API Gateway for routing and security.
3.  **Core Logic Layer:** Command & Control Service (Node.js) and Analytics Service (Python).
4.  **AI Intelligence Layer:** VaaniBot and Visual Triage agents powered by Gemini 1.5 Flash and LangGraph.
5.  **Data & Persistence Layer:** AlloyDB (Transactional), BigQuery (Analytical), and Vertex AI Vector Search (RAG).
6.  **Event Layer:** Google Cloud Pub/Sub for asynchronous telemetry processing.

## 8. Tech Stack
*   **Frontend:** React 19, Vite, TailwindCSS, TanStack Query, Flutter, Dart.
*   **Backend:** Node.js, Express.js, Python, Prisma ORM.
*   **AI/ML:** Gemini 1.5 Flash, LangGraph, Google Cloud Speech-to-Text, BigQuery ML, Prophet, OpenCV.
*   **Databases:** AlloyDB (PostgreSQL), BigQuery, Vertex AI Vector Search, Redis (Rate Limiting), SQLite (Mobile Local Storage).
*   **Infrastructure:** Google Cloud Platform (GCP), Firebase Hosting, Google Cloud Pub/Sub.

## 9. Data Requirements
*   **Operational Data (AlloyDB):** Real-time stock levels, doctor rosters, bed occupancy, and active telemetry logs.
*   **Analytical Data (BigQuery):** Historical clinical reports, long-term trends, and forecasting models.
*   **Knowledge Base (Vector Search):** Medical protocols and local guidelines for RAG-enhanced AI responses.
*   **Data Flow:** Telemetry flows from Mobile -> API Gateway -> Command Service -> Pub/Sub -> Analytics Service -> BigQuery.

## 10. API Specifications
*   **REST API Gateway:** Centralized endpoints for `/auth`, `/inventory`, `/telemetry`, and `/triage`.
*   **Internal Service APIs:** gRPC or REST communication between the Gateway and microservices.
*   **AI Inference:** Integration with Gemini 1.5 Flash API for multimodal and natural language processing.

## 11. Security Requirements
*   **Authentication:** Managed via Passport.js at the API Gateway.
*   **Authorization:** Role-Based Access Control (RBAC) for Admins vs. Field Workers.
*   **Data Integrity:** Atomic inventory updates to prevent race conditions during stock transfers.
*   **Verification:** Cryptographic signing of GPS and photo metadata for field audits.

## 12. Deployment & Infrastructure
*   **Hosting:** Firebase Hosting for the Web Dashboard and PWA assets.
*   **Containerization:** Microservices deployed via Google Cloud Run or GKE.
*   **CI/CD:** Automated pipelines for testing and deploying frontend and backend services.
*   **Messaging:** Pub/Sub for decoupling the Command Service from the Analytics engine.

## 13. Success Metrics
*   **Stock Availability:** % reduction in "out-of-stock" incidents per district.
*   **Audit Compliance:** % of field audits submitted with valid GPS/Photo verification.
*   **Triage Accuracy:** Correlation between AI risk assessment and subsequent clinical diagnosis.
*   **System Latency:** Average response time for VaaniBot voice commands.

## 14. Timeline & Milestones
*   **Phase 1 (Foundation):** Deployment of AlloyDB, API Gateway, and basic Web/Mobile CRUD for inventory.
*   **Phase 2 (Telemetry & Offline):** Implementation of ASHA field audit modules and offline sync logic.
*   **Phase 3 (AI Integration):** Launch of VaaniBot (Voice) and Visual Triage (Multimodal) services.
*   **Phase 4 (Analytics):** Deployment of BigQuery ML forecasting and outbreak surveillance dashboards.

## 15. Open Questions & Risks
*   **Connectivity Extremes:** How will the system handle areas with zero connectivity for more than 48 hours? (Current mitigation: SQLite local queue).
*   **AI Hallucination:** Risk of incorrect triage summaries. (Mitigation: Lay-language summaries must include a "Consult a Doctor" disclaimer).
*   **Language Support:** Ensuring VaaniBot supports local dialects beyond standard regional languages.