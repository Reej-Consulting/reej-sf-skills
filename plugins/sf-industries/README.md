# Salesforce — Industries

Consumer Goods, Education Cloud, Life Sciences, Health Cloud, Insurance, Nonprofit Cloud. Field Service a son propre plugin (sf-field-service).

23 skills, copie de [forcedotcom/sf-skills](https://github.com/forcedotcom/sf-skills) au commit `17cd7cfd` (2026-12-09). Ne pas éditer à la main : régénéré par `scripts/sync.py`.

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
