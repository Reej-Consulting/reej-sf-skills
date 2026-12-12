# Salesforce — DevOps & Orgs

DevOps Center, pipelines, gestion des orgs (scratch, sandbox, Dev Hub, trials), packaging, post-copy sandbox.

28 skills, copie de [forcedotcom/sf-skills](https://github.com/forcedotcom/sf-skills) au commit `b7627a93` (2026-12-11). Ne pas éditer à la main : régénéré par `scripts/sync.py`.

Dépend de `sf-core` (socle), installé automatiquement avec ce plugin.

| Skill | Description |
|---|---|
| `automation-sandbox-post-copy-config-generate` | Generates the JSON config file that the Salesforce sandbox post-copy automation tool consumes, from a customer SOP in any format (PDF, xlsx, csv, JSON, docx, Markdown, plain text, … |
| `automation-sandbox-post-copy-configure` | Apply a Salesforce sandbox post-copy automation JSON config against a target org. Use when the user asks to apply, run, execute, dry-run, or preview a post-copy or post-refresh con… |
| `dx-app-analytics-query` | ISV App Analytics metadata types — AppAnalyticsQueryRequest and AppAnalyticsSettings. Use this skill when the user asks about retrieving managed package usage data, configuring App… |
| `dx-devops-conflict-resolve` | Use this skill to diagnose and resolve what blocks a DevOps Center promotion of a work item's feature branch: Git merge conflicts and deployment failures. DevOps Center is Git-back… |
| `dx-devops-pipeline-manage` | Use this skill to manage the full lifecycle of a DevOps Center pipeline — list all pipelines, get a single pipeline's details, create a new pipeline linked to a Git repository, add… |
| `dx-devops-project-manage` | Use to list, view, or manage DevOps Center projects in a Salesforce org — show all projects, create a project, or update an existing project's name, description, or active status. … |
| `dx-devops-promote` | Use this skill to drive the full DevOps Center promotion workflow for work items and pipeline stages — validate preconditions, prepare work items, optionally combine work items tha… |
| `dx-devops-request-status` | Use this skill to poll the status of an asynchronous DevOps Center request — a promotion or deploy operation. Provide the request token returned by dx-devops-promote (the promote r… |
| `dx-devops-test-failures-analyze` | Analyzes DevOps Center test failures and Code Analyzer violations in plain language — failure category, offending file/class/method/line, rule violated, fix direction, and prioriti… |
| `dx-devops-test-pipeline-configure` | Configures DevOps Center pipeline testing infrastructure: enables a test provider so its suites become available, re-syncs a configured provider to pull in new suites, or creates a… |
| `dx-devops-test-suite-assignments-configure` | Recommends and manages DevOps Center test suite assignments for pipeline stages. Mode A analyzes a commit diff against assigned suite metadata to recommend relevant existing suites… |
| `dx-devops-test-suite-run` | Runs DevOps Center test suites on a pipeline stage (Pre-Promote, Post-Promote, or Review event) end to end: triggers async execution via the Connect API after an explicit confirmat… |
| `dx-devops-work-item-manage` | Use this skill to manage the full lifecycle of DevOps Center work items — list, create, update, commit changes, perform status transitions, and create pull requests. Update fields … |
| `dx-lifecycle-center` | Org connections and deploys for Builder Central. USE THIS SKILL FIRST for: connect a new org, add an org, connect a sandbox, production, or OrgFarm org, log in to another org, list… |
| `dx-org-analyze` | Compare two Salesforce orgs side-by-side and produce a comparison report with drift score, or analyze a single org to produce an inventory covering metadata components, org permiss… |
| `dx-org-devhub-configure` | Enable Dev Hub on a Salesforce org, view its status and scratch org allocation, or read its current DevHubSettings preferences, using the Salesforce CLI (sf). Use when someone want… |
| `dx-org-manage` | Use to EXECUTE Salesforce org operations immediately via the sf CLI (this skill runs them, it does NOT generate scripts): create scratch orgs (from edition, definition file, snapsh… |
| `dx-org-permission-set-assign` | ALWAYS USE THIS SKILL to assign permission sets to org users. Assign one or more permission sets to org users using the sf org assign permset command. TRIGGER when the user asks to… |
| `dx-org-shape-manage` | ALWAYS USE THIS SKILL to create, list, or delete org shapes. An org shape is a captured baseline configuration (features, limits, edition, and Metadata API settings) of a source or… |
| `dx-org-snapshot-manage` | ALWAYS USE THIS SKILL to create, check the status of, list, or delete scratch org snapshots. A snapshot is a point-in-time copy of a scratch org's metadata AND data, referenced by … |
| `dx-org-switch` | Switches the active Salesforce org (default target-org) using the Salesforce CLI. Use whenever someone wants to change which org CLI commands run against — whether they say \"switc… |
| `dx-org-trial-expiration-check` | Check when Salesforce orgs expire (or already expired) and what to do about it, for one org, the default org, or across all authenticated orgs, using the Salesforce CLI (sf). Use w… |
| `dx-packaging-convert-1gp-to-2gp-create` | Use this skill when users want to convert a managed-released 1GP package to a 2GP package with `sf package convert`, verify the converted package version and its code coverage, and… |
| `dx-packaging-move-to-2gp-migrate` | Use this skill when users want to finalize the irreversible, one-way Move-to-2GP cutover for a converted 1GP managed package — afterward, new major/minor 1GP versions can NEVER be … |
| `dx-packaging-move-to-2gp-subscriber-migration-plan-generate` | Use this skill when an ISV partner has converted a 1GP managed package to 2GP with sf package convert and wants to migrate their subscriber orgs to the converted 2GP version. It fe… |
| `dx-packaging-push-upgrade-configure` | Use this skill to plan, schedule, and monitor Salesforce package push upgrades from a Dev Hub. Finds subscriber orgs via the PackageSubscriber object, resolves and validates the ta… |
| `dx-pkg-post-install-configure` | Use this skill to automate managed package post-install configuration. Package-agnostic — works with any managed package (LMA, FMA, work.com, Certinia, etc.). TRIGGER when: user in… |
| `dx-scratch-def-configure` | Drafts or refines a schema-valid Salesforce DX scratch-def from natural language. Preview first (confirm card or refine diff); apply via this skill's helper only after consent that… |
