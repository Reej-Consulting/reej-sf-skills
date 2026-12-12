# Salesforce — Field Service

Field Service : formulaires Data Capture (conception, édition, déploiement, migration), planification (scheduling policies, work rules, objectifs), configuration de base, objets et branding de l'application mobile.

11 skills, copie de [forcedotcom/sf-skills](https://github.com/forcedotcom/sf-skills) au commit `b7627a93` (2026-12-11). Ne pas éditer à la main : régénéré par `scripts/sync.py`.

Dépend de `sf-core` (socle), installé automatiquement avec ce plugin.

| Skill | Description |
|---|---|
| `field-service-data-capture-form-deployer-configure` | Assemble a Data Capture Flow from a JSON spec and deploy it to a connected Field Service org via the Tooling Flow sObject (JSON Metadata, no XML). Use when given a data-capture spe… |
| `field-service-data-capture-form-designer-configure` | Design a Field Service Mobile Data Capture Flow from either a natural-language description OR a PDF/image of an existing paper form. Extracts field labels, types, required-state, a… |
| `field-service-data-capture-form-editor-configure` | Patch an existing Data Capture Flow that's already deployed in a connected Salesforce org. Retrieves the live Flow Metadata JSON via the Tooling API, applies the user's requested c… |
| `field-service-data-capture-migrate` | Fully automated migration of Field Service Mobile flows (processType='FieldServiceMobile') to DataCaptureFlow. Retrieves flow XML from the org, runs a transformer script to restruc… |
| `field-service-data-capture-reference-configure` | Build, edit, and deploy Salesforce Data Capture Flows (processType DataCaptureFlow) — Field Service mobile / offline forms. Use when authoring flow-meta.xml with runtime_service_fi… |
| `field-service-foundation-setup-designer-get` | Creates Field Service foundation data — Work Types, Skills, Service Territories, and Operating Hours. Accepts existing data in any format or designs from scratch, and confirms the … |
| `field-service-mobile-branding-configure` | Derive a Field Service mobile app color scheme from a brand source (URL, hex codes, brand-guide paste, or color description), validate WCAG AA contrast in both light and dark mode,… |
| `field-service-objective-designer-configure` | Designs service objectives for a Salesforce Field Service scheduling policy via a structured trade-off interview. Guides the user through objective selection and derives weights by… |
| `field-service-scheduling-policy-designer-query` | Designs the four policy-level settings for a Salesforce Field Service scheduling policy — name, optimization mode (In-Day vs Global), commit mode, and description — and delegates t… |
| `field-service-sobject-create-configure` | Headless 360 REST API deployment step for creating sObject records. Handles describe-based field discovery, required-field derivation, entity-relationship ordering, and composite g… |
| `field-service-work-rule-designer-configure` | Designs the work rules for a Salesforce Field Service scheduling policy — the hard filters that determine which resources and time slots are eligible for an appointment. Step 2 of … |
