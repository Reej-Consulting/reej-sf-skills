# Salesforce — Experience, LWC & Mobile

Experience Cloud, LWC avancé (migration, accessibilité, sécurité), LDS/GraphQL, UI bundles React, CMS, Commerce B2B, Mobile SDK.

49 skills, copie de [forcedotcom/sf-skills](https://github.com/forcedotcom/sf-skills) au commit `fab973be` (2026-12-15). Ne pas éditer à la main : régénéré par `scripts/sync.py`.

Dépend de `sf-core` (socle), installé automatiquement avec ce plugin.

| Skill | Description |
|---|---|
| `agentic-mobile-apps-create` | Create an Agentic Mobile Apps (AMA) companion app: a mobile app whose only screen is a web view of a web app (usually a React site or UI bundle), either one the user already has or… |
| `commerce-b2b-open-code-components-integrate` | Integrate Salesforce B2B Commerce open source components from GitHub into B2B Commerce stores. Use when users mention \"integrate open code components\", \"open source B2B commerce… |
| `commerce-b2b-open-code-components-replace` | Replace OOTB (out-of-the-box) B2B Commerce components with open source equivalents in site metadata content.json files, or look up the equivalent open code `site:` component for OO… |
| `commerce-b2b-store-create` | Interactive workflow to create Commerce B2B Stores and retrieve storefront metadata. Use when users want to: create B2B Commerce stores, build Commerce storefronts, set up B2B stor… |
| `commerce-react-storefront-create` | Stand up the commerce-b2b-headless reference React storefront in a Salesforce B2B Commerce org, end to end — discover the org's WebStores, pick one, fill the four org-specific valu… |
| `experience-accessibility-validate` | Use this skill to determine whether a Lightning Web Component (LWC) is accessible and meets WCAG accessibility guidelines. TRIGGER when the user asks \"is my component accessible?\… |
| `experience-afv-analytics-query` | System-of-record for the public Lightning Instrumentation Headless Connect REST API route that retrieves Agentforce Vibes (AFV) metrics, analytics, data, and adoption/usage insight… |
| `experience-app-mcp-delivery-generate` | Package and deliver an existing Salesforce hosted MCP server/App MCP for an Experience Site as an MCP configuration file or a Claude plugin repository. Discover the serving URL, lo… |
| `experience-app-mcp-generate` | Plan, create, extend, deploy, review readiness for, or activate an App MCP, a Salesforce custom hosted MCP server for an Aura or MFW (Multi-Framework UI bundle) Experience Site. Tr… |
| `experience-aura-lwc-migrate` | Use this skill to analyze a Salesforce Aura component bundle (.cmp, .app, .evt, .intf, Controller.js, Helper.js, Renderer.js) and produce a framework-agnostic migration blueprint (… |
| `experience-cms-brand-apply` | Extracts, retrieves, and applies CMS brand guidelines (voice, tone, style, colors, typography) to generated content. Use this skill ANY TIME a user request involves branding, brand… |
| `experience-cms-brand-create` | Author a Salesforce Digital Experience brand (a \"brand.json\") so the VS Code Brand Toolkit can load, edit, and preview it. Use this skill whenever someone wants to: create a bran… |
| `experience-cms-content-generate` | Creates, edits, and publishes Salesforce CMS content of any kind — any domain, any topic. Single and bulk: create many in parallel, edit one or many, publish all or a subset. Use t… |
| `experience-cms-content-render` | Renders, embeds, or displays existing Salesforce CMS content in a React or Angular uiBundle app: installs the CMS toolkit, registers a typed reference, generates a framework-matche… |
| `experience-cms-content-type-generate` | Salesforce CMS ContentTypeBundle creation skill. Use this skill ANY TIME a user request involves creating a ContentTypeBundle, and activate FIRST when CMS ContentTypeBundle creatio… |
| `experience-design-validate` | Use this skill to run a visual-craft audit of a rendered UI and produce an evidence-grounded Craft Report across Useful, Usable, Reliable, Coherent, and Well-Crafted. Invoke it for… |
| `experience-lds-best-practices-apply` | Use when reviewing or implementing Lightning Data Service best practices in an LWC (.js, .html, .js-meta.xml) — UIAPI vs Apex, refreshApex / notifyRecordUpdateAvailable, @salesforc… |
| `experience-lds-data-requirements-generate` | Use when a Lightning Web Component data need is described in ambiguous natural language — turn \"get contact info\" or \"show account data\" into a clear, PRD-ready data-requiremen… |
| `experience-lds-graphql-generate` | Use ALWAYS when a prompt mentions GraphQL, lightning/uiGraphQLApi, @wire(graphql, ...), or gql template tags in an LWC context — even if the surface ask is \"build an LWC\". Owns t… |
| `experience-lwc-accessibility-jest-run` | Use ALWAYS when running Sa11y accessibility Jest tests for an LWC — locally before pushing, producing the command(s), running one file vs a suite, selecting tests by naming convent… |
| `experience-lwc-base-components-integrate` | Pick the right Lightning Base Component (`lightning-*`) for a given UI task, retrieve its full API (props, methods, events, slots) from the bundled per-component reference, and wir… |
| `experience-lwc-design-generate` | Use when you need to create a brand new Lightning Web Component from a Figma design, a Product Requirements Document, or another design artifact — orchestrating the five-phase work… |
| `experience-lwc-legacy-migrate` | Migrate legacy Salesforce UI stacks onto modern LWC — Aura → LWC conversion completeness verification and Lightning Out Beta → Lightning Out 2.0 host-page migration. TRIGGER on \"v… |
| `experience-lwc-rtl-validate` | Use this skill to review a Lightning Web Component (.html, .js, .css files) for right-to-left (RTL) internationalization correctness, producing a finding list with code-level fixes… |
| `experience-lwc-runtime-observe` | Use when running Salesforce Lightning Preview for an app or a single LWC component to extract the runtime DOM for inspection. TRIGGER when the user says \"preview an LWC locally\",… |
| `experience-lwc-security-validate` | Use this skill as THE specialized Lightning Web Security (LWS) validator for a Lightning Web Component bundle (`.js`, `.ts`, `.html`, `.css`, `.js-meta.xml`) — the canonical LWS/Pr… |
| `experience-lwc-typescript-migrate` | Use when converting an existing JavaScript Lightning Web Component (.js, .html, .css) to TypeScript with full type annotations and a matching `.d.ts` file that exposes only the com… |
| `experience-lwc-widget-assess` | Assess whether a specific Lightning web component can serve its user's purpose as an HXL declarative widget. Use for LWC-to-widget feasibility, portability audits, and candidate sc… |
| `experience-lwc-widget-migrate` | Convert a specific existing Lightning web component (LWC) into a declarative HXL / Agentforce widget, end to end. Gates on experience-lwc-widget-assess and stops when a widget cann… |
| `experience-lwr-site-generate` | Creates, modifies, or manages Salesforce Experience Cloud LWR sites via DigitalExperience metadata. Always trigger when the tasks involve LWR sites configurations, e.g. creating/mo… |
| `experience-portal-create` | Create / provision / set up a NEW Digital Experience (Communities) / Experience Cloud site — employee service, IT support, help desk, HR, customer, and partner portals — via the he… |
| `experience-search-coordinate` | Searches for and retrieves existing content and media (articles, blogs, news, FAQs, events, products, images, logos, icons, photos, graphics, banners, hero images, audio clips, vid… |
| `experience-ui-bundle-2gp-deploy` | MUST activate when the user wants to package, distribute, or install/upgrade/uninstall/promote a UI Bundle as a Salesforce second-generation (2GP) package (project may contain uiBu… |
| `experience-ui-bundle-agentforce-client-generate` | Use this skill when the user asks to add, embed, integrate, configure, style, or remove an agent, chatbot, chat widget, conversation client, or AI assistant in a UI Bundle project … |
| `experience-ui-bundle-app-coordinate` | MUST activate when the user wants to build, create, or generate a React application, React app, web application, single-page application (SPA), or frontend application — even if no… |
| `experience-ui-bundle-custom-app-generate` | MUST activate when the project contains a uiBundles/*/src/ directory and the task involves creating or configuring a Custom Application for hosting a UI bundle in Lightning Experie… |
| `experience-ui-bundle-deploy` | MUST activate when the project has a uiBundles/*/src/ directory and the task involves deploying to an org or post-deploy org setup. Deploys a UI bundle app and runs ordered setup: … |
| `experience-ui-bundle-features-generate` | MUST activate when the project contains a uiBundles/*/src/ directory (React or Angular) and the user wants to add a pre-built feature — such as authentication (login, logout, prote… |
| `experience-ui-bundle-file-upload-generate` | MUST activate when the project contains a uiBundles/*/src/ directory and the task involves uploading, attaching, or dropping files. Use this skill when adding file upload functiona… |
| `experience-ui-bundle-frontend-generate` | MUST activate before editing ANY file under uiBundles/*/src/ (or the bundle's index.html) for visual or UI changes to an EXISTING app — pages, components, sections, layout, styling… |
| `experience-ui-bundle-localize` | MUST activate to localize / internationalize a uiBundles/*/src/ project (React or Angular): extract hardcoded user-facing strings into Custom Labels, wire a runtime i18n library ov… |
| `experience-ui-bundle-metadata-generate` | Use this skill when adding a front-end React or Angular UI bundle to an EXISTING SFDX project, or configuring UI bundle metadata and config files. TRIGGER when: adding or scaffoldi… |
| `experience-ui-bundle-mfa-configure` | Configure Multi-Factor Authentication (MFA) for Salesforce Experience Site users. TRIGGER when: user wants to enable MFA on a community, enforce two-factor authentication for porta… |
| `experience-ui-bundle-project-generate` | Generates a minimal, ready-to-develop SFDX starter project from template instead of hand-scaffolding files. Use this skill when starting a brand-new Salesforce UI bundle app (React… |
| `experience-ui-bundle-salesforce-data-access` | MUST activate whenever a uiBundles/*/src/ project reads, writes, or displays Salesforce data — INCLUDING building a page, list, table, card grid, dashboard, or form that shows, fil… |
| `experience-ui-bundle-site-generate` | MUST activate when the project contains a uiBundles/*/src/ directory and the task involves creating or configuring site infrastructure. Use this skill when creating or configuring … |
| `mobile-apps-create` | The entry point for building any Salesforce native mobile app on iOS or Android. TRIGGER when the user says: \"build a Salesforce iOS app\", \"add Salesforce login to my Android ap… |
| `mobile-platform-native-capabilities-integrate` | Build a Salesforce LWC or a React web app / mobile companion app that uses native mobile device capabilities. LWC (Nimbus) path: barcode scanner, biometrics, location, NFC, calenda… |
| `mobile-platform-offline-validate` | Review a Lightning Web Component for **mobile offline** compatibility — the Komaci offline static analyzer that pre-primes the data graph for Salesforce Mobile App Plus and Field S… |
