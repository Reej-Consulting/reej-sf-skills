# Salesforce — Industries

Field Service, Consumer Goods, Education Cloud, Life Sciences, Health Cloud, Insurance, Nonprofit Cloud.

34 skills, copie de [forcedotcom/sf-skills](https://github.com/forcedotcom/sf-skills) au commit `17cd7cfd` (2026-12-09). Ne pas éditer à la main : régénéré par `scripts/sync.py`.

Dépend de `sf-core` (socle), installé automatiquement avec ce plugin.

| Skill | Description |
|---|---|
| `consumer-goods-accruals-datakit-deploy` | Use this skill to deploy the TPM Liability Accruals data kit end to end to a Salesforce org. Invoke when a customer or teammate wants to install the accrual engine, verify the Data… |
| `consumer-goods-promotion-bo-api-deploy` | Use to enable the Consumer Goods Cloud TPM Promotion Business Object (BO) API framework in a Salesforce org, interview the user for the custom Workflow Step they want to add, gener… |
| `consumer-goods-rtr-datacloud-export-configure` | Configure a Trade Promotion Management (TPM) org's RTR (Real Time Reporting) export pipeline to push promotion measures into Data Cloud (Data 360) for Trade Promotion Effectiveness… |
| `consumer-goods-sync-management-configure` | Use this skill to set up Salesforce Consumer Goods (CG) Cloud Mobile Sync end-to-end for the Sync Management App managed package — it runs all three acts in order (Act 1 Setup Sync… |
| `consumer-goods-tpe-dashboard-configure` | End-to-end headless setup of Trade Promotion Effectiveness (TPE) dashboards for a Trade Promotion Management (TPM) Cloud org, covering tenant pairing checks, permission sets, SSOT … |
| `consumer-goods-tpe-dashboard-custom-kpi-configure` | Customize the Trade Promotion Effectiveness (TPE) Analytics dashboards' generic KPI slots (Promotion Measure 1-3, Tactic Measure 1-2) with customer-chosen KPI measure codes and dis… |
| `consumer-goods-tpe-datakit-deploy` | Deploy the TPM Accruals Data Kit components specifically required for Trade Promotion Effectiveness (TPE) dashboards. Use when a customer or admin wants to install or deploy the TP… |
| `education-cloud-academic-calendar-generate` | Use this skill to set up, create, or generate an academic calendar for Education Cloud orgs. Creates Academic Year, Academic Terms (semester/quarter/trimester), Academic Sessions, … |
| `education-cloud-course-catalog-migrate` | Use this skill to migrate course catalog data from external sources (CSV, PDF, website) and bulk-create Learning and LearningCourse records in Education Cloud. Triggers when a user… |
| `education-cloud-domain-configure` | Use this skill to configure Education Cloud domains (Student Success, Recruitment & Admissions, Academic Operations, Alumni Relations, Student Management, or Mentoring) through con… |
| `education-cloud-multi-campus-configure` | Use this skill when a Salesforce Administrator needs to create OR maintain an institutional hierarchy for Education Cloud by parsing organizational structure from a PDF, URL, text,… |
| `education-cloud-student-recruitment-agent-configure` | Use this skill to set up and configure the Education Cloud Student Recruitment Agent (SRA) — the packaged Agentforce agent (namespace sturecruitment) that answers admissions FAQs, … |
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
| `industries-patient-card-generate` | Build specification for the Health Cloud Patient Card Lightning Web Component: a single-card patient summary with a Provider (clinical) and a Payer (coverage) persona, header, memb… |
| `insurance-brokerage-agency-billing-configure` | Configure end-to-end Agency Billing on a Salesforce FSC Insurance Brokerage org via dispatch MCP calls. Use this skill when users want to set up brokerage billing, configure agency… |
| `life-sciences-fieldsalesrep-coordinate` | Use this skill to run the full end-to-end Life Sciences Cloud setup workflow for field sales rep in sequence. Trigger when the user says 'set up Life Sciences Cloud end to end', 'r… |
| `life-sciences-kam-coordinate` | Use this skill to run the full end-to-end Life Sciences Cloud setup workflow for a key account management (KAM) user in sequence. Trigger when the user says 'set up Life Sciences C… |
| `life-sciences-ordermanagement-configure` | Set up Life Sciences Cloud Order Management and Store Check end to end in a customer org — from discovery to a field rep's Store Check, priced quote, signature, Submit and quote PD… |
| `life-sciences-prerequisites-validate` | Validate Life Sciences Cloud for Customer Engagement org prerequisites. Use when an admin needs to verify that all required settings, permissions, OWD sharing rules, and feature to… |
| `life-sciences-territory-configure` | Use this skill to create and activate a Territory Type, Territory Model, and Territories for Life Sciences Cloud. Trigger when the user says 'set up territories', 'create territory… |
| `nonprofit-fundraising-configure` | Configure Nonprofit Cloud Fundraising on an org headlessly — assign permission sets/groups org-wide, enable Fundraising, create a default Gift Designation, configure gift/recurring… |
| `nonprofit-volunteer-management-model-get` | Use this skill to explain how the Salesforce Nonprofit Cloud Volunteer Management (VM) data model works and why, answering from reference material without connecting to an org. Ans… |
| `nonprofit-volunteer-management-records-create` | Use this skill to write Salesforce Nonprofit Cloud Volunteer Management (VM) records to an org once the user knows what to create, from a confirmed plan or a list of records: it re… |
| `nonprofit-volunteer-management-structure-generate` | Use this skill to plan a Salesforce Nonprofit Cloud Volunteer Management (VM) program before anything is created: it interviews the user about their programs, sites, volunteer role… |
