# WinDaily

## Executive Summary

Daily Wins is a mobile-first micro-achievement app (iOS/Android, React Native) that helps users log small victories, build streaks, and maintain motivation through timezone-aware streak mechanics, offline-first win logging with automatic sync, and social accountability features. Phase 1 priorities: reliable win logging with offline support and optimistic UI, accurate timezone-aware streak calculations with reminders and a premium streak-freeze, and streamlined authentication with a 3-screen onboarding that prompts the first win and push opt-in. Expected outcomes: high engagement measured by Weekly Active Streaks and DAU/MAU growth, 15% freemium-to-premium conversion target, rapid beta with 50 users and staged rollout. Success metrics include 7-day and 30-day streak completion rates, MRR targets, and notification delivery >85%. Deliverables: SOW milestones for Win Logging+Offline Sync, Streaks+Reminders, and Auth+Onboarding, with estimated 276h and $19,320 for initial build, test, and deployment; hiring request to go to Request Developer Proposals upon confirmation of visibility and start date.

## Core Functionalities

- **Win Logging and Offline Sync:** Low‑friction win entry modal with emoji support, category tags, character counter, immediate optimistic UI updates, and robust offline queue that syncs reliably when connection is restored. (Priority: **High**)

- **Timezone‑Aware Streak Tracking & Notifications:** Accurate streak calculations using device local time with grace period, milestone celebrations, 'streak at risk' reminders, user-configurable notification preferences, and support for a monthly streak freeze premium feature. (Priority: **High**)

- **Authentication and Onboarding:** Fast signup/login via Email/Google/Apple, secure session management, 3‑screen onboarding with guided 'log first win' flow, and push permission opt‑in. (Priority: **High**)

- **Home Feed & Calendar Views:** Responsive home feed displaying today's wins and prominent streak counter, reverse-chronological list with infinite scroll, and calendar view with visual indicators for days with wins and tap-to-view details. (Priority: **Medium**)

- **Payments & Subscription Management:** RevenueCat integration, paywall UI for premium features, sandbox testing for payment flows, and in-app subscription management screens. (Priority: **Medium**)

## Personas

- **Burnout Blake - Mid‑Career Professional** – Uses app to log small wins during busy workdays; engages with streaks and reminders.

    **Goals:** Acknowledge progress amid heavy workload, Maintain short daily habits

    **Pain Points:** Feels unproductive, low time for reflection

    **Key Tasks:** Log quick wins, view streak, enable reminders

- **Growth‑Minded Gabriela - Young Professional** – Logs wins to track personal growth and side projects; shares milestones with friends.

    **Goals:** Build consistent habits, Document progress for motivation

    **Pain Points:** Difficulty maintaining consistency, Comparing to others

    **Key Tasks:** Log wins with categories, use onboarding, enable social sharing

- **Mindful Marcus - Wellness Enthusiast** – Uses app for gratitude and mental health tracking; values simple UI and dark mode.

    **Goals:** Increase mindfulness, Track mood and small achievements

    **Pain Points:** Overly complex apps, privacy concerns

    **Key Tasks:** Log wins, view calendar, enable privacy settings

- **Accountability Alex - Social User** – Seeks partners and social features to stay motivated; uses challenges and leaderboards.

    **Goals:** Stay accountable through partners, Engage in challenges

    **Pain Points:** Lack of meaningful social features in other apps

    **Key Tasks:** Invite partners, view partner feed, join challenges

- **Casual Casey - Low‑Intensity User** – Occasional user logging sporadic wins; sensitive to notifications and prompts.

    **Goals:** Record occasional achievements, Avoid notification fatigue

    **Pain Points:** Too many reminders, complex paid features

    **Key Tasks:** Quickly log wins, set minimal reminders, view basic stats

- **Admin/Support — Product Team** – Manages app health, handles user issues, monitors analytics and revenue.

    **Goals:** Maintain uptime and performance, Improve conversion and retention

    **Pain Points:** Managing errors and scaling analytics

    **Key Tasks:** Monitor dashboards, review crash reports, manage feature flags

## Stakeholders

- **Project Management Team:** Oversees project timeline, deliverables, roadmap, resourcing, and stakeholder communication.

- **Development Team:** Frontend and Backend engineers, mobile (React Native) developers, and DevOps responsible for implementing features, APIs, sync, and deployment.

- **Quality Assurance (QA) Team:** Writes and runs manual and automated tests, verifies offline/sync, streak logic, notifications, and performance.

- **Design Team (UX/UI):** Creates wireframes, visual design, animations, onboarding flows, and ensures accessible, intuitive user experiences including dark mode.

- **Product Team / Owner:** Defines product requirements, prioritizes roadmap, acceptance criteria, and validates features against business goals.

- **Analytics & Data Team:** Implements tracking (Firebase/Mixpanel), defines success metrics, dashboards, and monitors KPI delivery.

- **Growth & Marketing:** Handles user acquisition, onboarding, referral programs, app store assets, and messaging for launches.

- **Customer Support & Community:** Supports beta users, handles feedback, bug reports, and community moderation for social features.

- **Security & Privacy Officer:** Ensures data protection, privacy compliance, auth best practices, and account deletion workflows.

- **Legal & Compliance:** Reviews terms, privacy policy, app store requirements, and payment/subscription compliance.

- **Finance & Monetization:** Manages RevenueCat/subscription setup, pricing strategy, revenue tracking, and financial reporting.

- **Beta Testers / Early Adopters:** Provides product feedback, usability insights, and helps validate features and retention metrics.

- **Executive Leadership / Investors:** Sets business objectives, approves budgets, and reviews high-level progress and metrics.

## Tech Stack

- **Frontend:** React, Lottie

- **Mobile Development:** React Native, Expo

- **User Authentication:** Firebase Authentication

- **Database:** Cloud Firestore

- **Backend Logic:** Firebase Cloud Functions

- **Push Notifications:** Firebase Cloud Messaging

- **Analytics:** Firebase Analytics

- **Subscription Management:** RevenueCat

- **Error Monitoring:** Sentry

- **Navigation:** React Navigation

- **State Management:** Redux Toolkit

- **Storage:** AsyncStorage

- **Backend:** Firebase Remote Config

- **Security:** Firebase Security Rules

## Project Timeline

Tasks are categorized by complexity to guide time estimations: XS, S, M, L, XL, XXL.

**Roles:**

- **Frontend Developer** (FE)

- **QA Engineer** (QA)

- **Backend Developer** (BE)

- **DevOps Engineer** (DevOps)

### **Milestone 1: Project setup: Design system, CI/CD, environment configuration, and repository initialization to enable development.**

_Estimated 55 hours_

- **Setup CI Pipeline:** As a: DevOps engineer, I want to: set up a continuous integration pipeline, So that: code changes are automatically built, tested, and validated before merging**(3.5 hours)** - Pipeline triggers on push and PR Build and test stages execute successfully for at least one sample project Artifacts are stored and accessible from CI system Pipeline shows green status for main branch

  - CI: Create workflow \`.github/workflows/ci.yml\` with triggers on push and pull\_request - (S) (0.5 hours)\[FE\]

  - Infra: Add upload artifacts step in \`.github/workflows/ci.yml\` saving \`build/\` and \`test-reports/\` - (S) (0.5 hours)\[FE\]\[QA\]

  - Build: Add Expo React Native build job in \`.github/workflows/ci.yml\` targeting \`samples/sample-app\` - (M) (1 hours)\[FE\]

  - Test: Add test job running \`npm test\` for \`apps/api\` using \`apps/api/package.json\` scripts and store reports in \`test-reports/\` - (M) (1 hours)\[FE\]\[BE\]\[QA\]

  - Docs: Add CI status badge to \`README.md\` and add branch protection requiring workflow success - (XS) (0.5 hours)\[FE\]

- **Configure Environment:** As a: Platform engineer, I want to: configure deployment environments (dev/stage/prod) with variables and secrets, So that: deployments run with correct configurations and safe secret management**(4.5 hours)** - Dev/Stage/Prod environments created Secrets stored securely via vault/secret manager Variables injected into deployment pipelines Environment promotion rules defined and tested

  - Infra: Create Dev/Stage/Prod IaC in infra/environments/main.tf preserving architecture labels for environments and referencing Terraform modules and the secret manager integration. - (M) (1 hours)\[FE\]\[DevOps\]

  - Secrets: Add Vault policies in infra/vault/policies.hcl and provision secrets for each environment using Vault integration; ensure policies align with least-privilege and secret paths used by apps. - (M) (1 hours)\[FE\]\[DevOps\]

  - API: Implement Env loader in apps/api/services/config/EnvConfig.ts to read from secret manager and expose env vars to API services; ensure fallback/defaults for missing secrets and refresh behavior. - (S) (0.5 hours)\[FE\]\[BE\]\[DevOps\]

  - CI: Add variable injection and deploy template in ci/deploy.yml and .github/workflows/deploy.yml to wire environment-specific variables into deployment pipelines. - (S) (0.5 hours)\[FE\]\[DevOps\]

  - Promotion: Define promotion rules in ci/deploy.yml and docs/environment.md to control promotion from Dev to Stage to Prod, including guards and rollback triggers. - (M) (1 hours)\[FE\]\[DevOps\]

  - Test: Create tests for environment promotion in tests/environment\_promotion.test.ts to verify promotion flows and rollback behavior across environments. - (S) (0.5 hours)\[FE\]\[DevOps\]\[QA\]

- **Initialize Database:** As a: Backend engineer, I want to: initialize and seed the database schema and sample data, So that: development and testing environments have ready-to-use data**(4 hours)** - Database schema applied Seed data loaded for dev environment Migration rollback script available Connection strings verified in config

  - DB: Create users migration in prisma/migrations/202511\_create\_users.sql using Prisma migrations conventions and SQL for PostgreSQL/MySQL as applicable; ensure it creates table users with id, email, hashed\_password, created\_at, updated\_at with constraints and indices - (S) (0.5 hours)\[FE\]

  - DEV: Implement MigrationService.applyMigrations() in apps/api/services/db/MigrationService.ts to orchestrate Prisma migrations, handle errors, and expose status; integrate with existing logger and environment config - (M) (1 hours)\[FE\]\[BE\]\[DevOps\]

  - DEV: Add seed script for dev in scripts/seedDev.ts to load users into table\_users, ensuring idempotency and proper hashing of passwords - (S) (0.5 hours)\[FE\]

  - INFRA: Add DB config and connection strings in apps/api/config/database.ts and update .env.example to reflect new DB host, port, user, password, and database name; ensure type-safe config and proper env loading - (XS) (0.5 hours)\[FE\]\[BE\]\[DevOps\]

  - DEV: Create rollback script prisma/migrations/rollback\_202511.sql with DROP/REVERT for users table - (S) (0.5 hours)\[FE\]

  - QUALITY: Add migration tests in tests/db/migration.test.ts to verify schema and connection strings - (M) (1 hours)\[FE\]\[QA\]

- **Setup Repo & Hooks:** As a: Repo administrator, I want to: initialize repository with standard hooks and branch protections, So that: code quality is enforced and merge process is streamlined**(3 hours)** - Pre-commit hooks installed Branch protection rules enabled CI status checks required for merges Documentation updated for contributors

  - INFRA: Add CI workflow in \`.github/workflows/ci.yml\` to run lint and tests - (S) (0.5 hours)\[FE\]\[QA\]

  - DEV: Add Husky pre-commit hook in \`.husky/pre-commit\` and scripts in \`package.json\` - (S) (0.5 hours)\[FE\]

  - DEV: Create script to enable branch protection \`scripts/enable-branch-protection.ts\` - (M) (1 hours)\[FE\]

  - QUALITY: Update \`CONTRIBUTING.md\` and \`README.md\` with hooks and CI instructions - (XS) (0.5 hours)\[FE\]

  - QUALITY: Add verification tests \`tests/hooks/verify-hooks.test.ts\` to check pre-commit installation - (S) (0.5 hours)\[FE\]\[QA\]

- **Install Dependencies:** As a: Developer, I want to: install project dependencies, So that: the codebase is ready for development and testing**(8 hours)** - Dependencies installed without errors Lockfile updated and committed Verified by running a sample build/test Vendor cache management configured if applicable

  - Update root workspace configuration to include all packages in root package.json workspaces and define install scripts for quick bootstrap across the monorepo using Yarn or npm workspaces. - (S) (0.5 hours)\[FE\]\[DevOps\]

  - Align dependencies in apps/mobile/package.json for Expo, React Native, and Redux Toolkit to ensure compatibility with current project tech stack and React Native version. - (M) (1 hours)\[FE\]

  - Align dependencies in apps/web/package.json for React, Sentry, Lottie to support web build and error reporting assets. - (M) (1 hours)\[FE\]

  - Align dependencies in apps/api/package.json for Firebase functions and Firebase Admin to enable serverless functions with proper SDK versions. - (L) (2 hours)\[FE\]\[BE\]

  - Create root .npmrc and yarnrc.yml to configure registry, cache, and offline mirror to optimize installs across monorepo. - (S) (0.5 hours)\[FE\]\[DevOps\]

  - Add CI install workflow at .github/workflows/install.yml to run install and cache vendor between runs. - (M) (1 hours)\[FE\]

  - Run install in repo root (./) using yarn install or npm ci to generate the lockfile and ensure repository-wide integrity. - (S) (0.5 hours)\[FE\]

  - Run sample build and tests: navigate to apps/api, run npm run build and npm test to validate API build/test pipeline. - (M) (1 hours)\[FE\]\[BE\]\[QA\]

  - Commit updated lockfile and README install section to reflect new install process and ensure docs match reality. - (XS) (0.5 hours)\[FE\]

- **Configure Dev Tools:** As a: Developer, I want to: configure developer tooling (linters, formatters, IDE settings) across the team, So that: code quality and consistency are maintained**(7 hours)** - Lint/formatter configs committed IDE and editorconfig standards defined Pre-commit hooks run locally Onboarding guide updated with tool usage

  - Configure ESLint: add .eslintrc.js with project rules and extend hooks, and update package.json scripts to run eslint --fix and lint in pre-commit and CI flows. - (M) (1 hours)\[FE\]\[DevOps\]

  - Add Prettier: create .prettierrc with project formatting rules and integrate via package.json scripts so code is auto-formatted on commit and in CI. - (M) (1 hours)\[FE\]

  - Create .editorconfig and VSCode settings.json under .vscode to enforce consistent editor behavior and formatting across environments. - (S) (0.5 hours)\[FE\]\[DevOps\]

  - Add Husky pre-commit hook at .husky/pre-commit to run lint-staged (modify package.json) ensuring staged files are linted and formatted before commit. - (M) (1 hours)\[FE\]

  - Add lint-staged config in package.json to run ESLint/Prettier on staged files as part of pre-commit workflow. - (M) (1 hours)\[FE\]\[DevOps\]

  - Add README onboarding section in docs/ONBOARDING.md with usage instructions for tools and IDE setup to expedite developer onboarding. - (S) (0.5 hours)\[FE\]\[DevOps\]

  - Create CI lint job in .github/workflows/lint.yml to run ESLint and Prettier in CI, ensuring code quality on PRs and main builds. - (L) (2 hours)\[FE\]

- **Configure Expo Build:** As a: Mobile developer, I want to: configure Expo build for mobile apps, So that: iOS/Android builds are reproducible and fast**(6.5 hours)** - Expo config valid Builds can be triggered from CI App bundle sizes tracked Environment-specific app configs handled

  - Implement infrastructure setup to install Expo CLI and EAS CLI and add npm scripts in apps/mobile/package.json for Expo build flow. - (S) (0.5 hours)\[FE\]\[DevOps\]

  - Create Expo configuration app.config.js in apps/mobile/app.config.js with environment-aware configuration (env vars handled via react-native-dotenv or similar) to support different build profiles. - (S) (0.5 hours)\[FE\]\[DevOps\]

  - Add environment files for CI and production in apps/mobile/config and wire a loader in apps/mobile/app.config.js to load env vars during build. - (S) (0.5 hours)\[FE\]\[DevOps\]

  - Configure EAS build profiles in apps/mobile/eas.json and credentials in infra/eas/credentials.json to enable cloud builds. - (M) (1 hours)\[FE\]\[DevOps\]

  - Add CI workflow at /.github/workflows/eas-build.yml to trigger EAS build and populate secrets from repo settings. - (M) (1 hours)\[FE\]

  - Develop buildEnv endpoint at apps/api/functions/buildEnv.ts to fetch runtime environment data during build. - (M) (1 hours)\[FE\]\[BE\]\[DevOps\]

  - Add bundle size script scripts/bundleSize.sh and wire into the GitHub workflow (eas-build.yml) to report bundle sizes. - (S) (0.5 hours)\[FE\]

  - Add CI validation job to install dependencies and run eas build --platform all in /.github/workflows/eas-build.yml. - (M) (1 hours)\[FE\]\[QA\]

  - Update README.md with Expo build and CI instructions at README.md - (XS) (0.5 hours)\[FE\]

- **Deploy Infrastructure:** As a: DevOps engineer, I want to: Deploy the necessary cloud infrastructure and deployment scripts, So that: The application has a scalable, repeatable deployment environment.**(5 hours)** - Infrastructure as code is version-controlled and reproducible in CI/CD All resources are created with defined tags and security groups Deployment succeeds in a clean environment with minimal manual steps Validation scripts verify resource availability and correct configuration

  - Infra: Initialize Terraform backend in infrastructure/terraform/backend.tf with remote backend configuration (e.g., S3 + DynamoDB for state locking) and backend initialization steps in CI. - (M) (1 hours)\[FE\]\[BE\]\[DevOps\]

  - Infra: Create network security groups in infrastructure/terraform/modules/network/sg.tf with ingress/egress rules and VPC integration. - (S) (0.5 hours)\[FE\]\[DevOps\]

  - Infra: Implement tagging module in infrastructure/terraform/modules/tags/variables.tf to apply consistent resource tags. - (S) (0.5 hours)\[FE\]\[DevOps\]

  - Infra: Create database module for users in infrastructure/terraform/modules/database/main.tf with user provisioning and parameterization. - (M) (1 hours)\[FE\]\[BE\]\[DevOps\]

  - CI: Add GitHub Actions workflow in .github/workflows/deploy.yml to run Terraform plan/apply\` - (M) (1 hours)\[FE\]\[DevOps\]

  - QA: Add validation script scripts/validate\_infra.sh to verify resources and tags\` - (S) (0.5 hours)\[FE\]\[QA\]

  - Docs: Create deployment runbook in docs/deployment.md and PR template .github/PULL\_REQUEST\_TEMPLATE.md - (XS) (0.5 hours)\[FE\]\[DevOps\]

- **Setup Monitoring:** As a: SRE, I want to: Set up monitoring and alerting for the deployment, So that: We can detect issues early and maintain service reliability.**(8 hours)** - Monitoring dashboards display key metrics (uptime, latency, error rate) Alerts trigger on defined thresholds and route to on-call Monitoring integrates with CI/CD for traceability

  - Infra: Create Prometheus config in infra/monitoring/prometheus.yml with scrape\_configs for target services, alerts section wiring, and alertmanager integration hooks if present. - (XS) (0.5 hours)\[FE\]\[BE\]\[DevOps\]

  - Infra: Add Stackdriver exporter deployment in infra/deploy/stackdriver\_exporter.yaml to export selected metrics to Google Cloud Monitoring, including resource type and metric filters. - (S) (0.5 hours)\[FE\]\[DevOps\]

  - API: Emit uptime/latency/error metrics in apps/api/functions/healthCheck.ts using a metrics library (e.g., Prometheus client) and expose via /metrics or integrate into existing endpoint. - (M) (1 hours)\[FE\]\[BE\]

  - API: Integrate Sentry in apps/api/config/sentry.ts and send error events using Sentry SDK, ensuring breadcrumbs/context are captured. - (M) (1 hours)\[FE\]\[BE\]\[DevOps\]

  - Frontend: Build MonitoringDashboard component in components/monitoring/MonitoringDashboard.tsx to display uptime, latency, error rate using data from API metrics endpoint. - (M) (1 hours)\[FE\]\[BE\]

  - Alerts: Define alert rules in infra/alerts/alerts.yaml with thresholds and on-call routing for critical metrics (uptime latency error rate). - (L) (2 hours)\[FE\]

  - CI: Add monitoring traceability to CI/CD in ci/pipelines/monitoring.yml (annotate deploys) to record deployment events and metrics. - (S) (0.5 hours)\[FE\]\[DevOps\]

  - Tests: Add integration tests in tests/monitoring/monitoring.test.ts to validate metrics and alerting - (M) (1 hours)\[FE\]\[QA\]

  - Docs: Update monitoring guide in docs/monitoring.md and runbook in docs/runbooks/oncall.md - (S) (0.5 hours)\[FE\]

- **SSL Configuration:** As a: Security Engineer, I want to: Configure SSL certificates and HTTPS redirection for the deployment, So that: Data in transit is encrypted and the site is secure by default.**(7.5 hours)** - TLS certificates are provisioned and renewed automatically HTTPS is enforced across all endpoints Certificate pinning or CA validation is correctly implemented where applicable No mixed-content issues on deployed pages

  - Infra: Deploy and configure cert-manager via Helm in infra/helm/cert-manager/values.yaml to enable automatic TLS certificate provisioning for Kubernetes workloads. - (M) (1 hours)\[FE\]\[DevOps\]

  - DNS: Configure DNS ACME challenge in infra/dns/route53/records.tf to enable DNS-01 challenge for TLS validation using AWS Route53 IAM permissions and Route53 record management. - (S) (0.5 hours)\[FE\]\[DevOps\]\[QA\]

  - K8s: Create TLS ingress in k8s/ingress.yaml with secret reference to certificates managed by cert-manager, ensuring TLS termination and proper host rules. - (S) (0.5 hours)\[FE\]

  - API: Add nginx TLS config in apps/api/nginx/nginx.conf to enforce HTTPS redirects and secure ciphers, aligning with TLS best practices in the API tier. - (S) (0.5 hours)\[FE\]\[BE\]\[DevOps\]

  - API: Implement HTTPS redirect middleware in apps/api/middleware/httpsRedirect.ts to redirect HTTP requests to HTTPS at the application layer. - (XS) (0.5 hours)\[FE\]\[BE\]

  - API: Implement CA validation in apps/api/services/auth/AuthService.ts to validate client certificates or CA-signed tokens at the API boundary. - (M) (1 hours)\[FE\]\[BE\]\[QA\]

  - Web: Fix mixed-content assets in apps/web/src/utils/assetPaths.ts by ensuring all assets load over HTTPS and updating URLs accordingly. - (S) (0.5 hours)\[FE\]

  - Mobile: Implement certificate pinning in apps/mobile/src/services/Pinning.ts or NetworkSecurityConfig.xml to ensure TLS certificate integrity for mobile clients. - (M) (1 hours)\[FE\]\[BE\]\[DevOps\]

  - Ops: Create renewal monitor in apps/ops/renewalMonitor/renewalMonitor.ts with alerts to track certificate expirations and trigger renewal workflows. - (M) (1 hours)\[FE\]

  - Tests: Add integration tests in tests/integration/ssl/ssl.test.ts for HTTPS enforcement and mixed content handling across API, Web, and Ingress layers. - (M) (1 hours)\[FE\]\[BE\]\[QA\]

### **Milestone 2: User onboarding and authentication: Fast signup, social auth, onboarding tutorial with 'log first win' demo, and push permission flow.**

_Estimated 113.5 hours_

- **Login:** As a: registered user, I want to: log in to my account using email and password, So that: I can access personalized features and my saved data**(8.5 hours)** - User can successfully login with valid credentials System rejects invalid credentials with clear error message User session is established and persists for the configured duration

  - DB: Create users table migration in apps/api/prisma/migrations/ (preserve generated Prisma migration naming) with fields for user\_id, email, hashed\_password, created\_at, updated\_at, unique constraints on email, appropriate indices for lookup by email. - (S) (0.5 hours)\[FE\]\[BE\]

  - DB: Create sessions table migration in apps/api/prisma/migrations/ to store session tokens, user reference, expiration, and last access timestamps for login persistence. - (S) (0.5 hours)\[FE\]\[BE\]

  - API: Create User model in apps/api/models/User.ts reflecting Prisma schema and include properties for id, email, hashed\_password, created\_at, updated\_at, with necessary type definitions and relationships. - (S) (0.5 hours)\[FE\]\[BE\]

  - API: Implement login() in apps/api/services/auth/AuthService.ts to verify user credentials against the users table, create a session token, and return JWT or session info for client consumption. - (M) (1 hours)\[FE\]\[BE\]

  - API: Add login mutation in apps/api/routers/loginRouter.ts (router\_route\_login) wiring the login flow to AuthService.login and returning token/session to client. - (M) (1 hours)\[FE\]\[BE\]

  - Frontend: Build LoginForm component in apps/web/components/auth/LoginForm.tsx (comp\_login\_form, route\_login) to collect email and password and trigger login mutation via API client. - (M) (1 hours)\[FE\]\[BE\]

  - Frontend: Add LoginPage at apps/web/pages/LoginPage.tsx (route\_login) wired to LoginForm and protected routes post-login. - (S) (0.5 hours)\[FE\]

  - Frontend: Implement session persistence in apps/web/services/session/SessionService.ts (table\_sessions) to store and persist session tokens and manage expiry across page reloads. - (M) (1 hours)\[FE\]\[BE\]

  - QA: Add API unit tests in apps/api/tests/login.test.ts to validate AuthService.login behavior for success and failure paths. - (M) (1 hours)\[FE\]\[BE\]\[QA\]

  - QA: Add frontend tests in apps/web/tests/LoginForm.test.tsx to verify UI validation, submission flow, and error handling. - (M) (1 hours)\[FE\]\[QA\]

  - DOC: Write login documentation in docs/auth/login.md detailing API endpoints, data models, authentication flow, and frontend usage. - (S) (0.5 hours)\[FE\]\[BE\]

- **Sign Up:** As a: new visitor, I want to: create an account with email and password, So that: I can access personalized features and save preferences**(9 hours)** - New user can register with valid email and password System validates email format and password strength Duplicate email is rejected with helpful feedback Confirmation of account creation is sent to user

  - DB: Create users table migration in \`apps/api/db/migrations/202511\_create\_users.sql\` - (M) (1 hours)\[FE\]\[BE\]

  - DB: Create email\_verifications table migration in \`apps/api/db/migrations/202511\_create\_email\_verifications.sql\` - (S) (0.5 hours)\[FE\]\[BE\]

  - API: Implement registerUser(email,password) in \`apps/api/services/auth/AuthService.ts\` - (M) (1 hours)\[FE\]\[BE\]

  - API: Add registerUser and checkEmailAvailability routes in \`apps/api/routers/register.ts\` (router\_route\_register) - (M) (1 hours)\[FE\]\[BE\]

  - Frontend: Build RegisterForm component in \`components/register/RegisterForm.tsx\` (comp\_register\_form) - (S) (0.5 hours)\[FE\]

  - Frontend: Create RegisterPage in \`pages/register/RegisterPage.tsx\` (route\_register) - (S) (0.5 hours)\[FE\]

  - Validation: Implement client validation in \`components/register/validation.ts\` and server validation in \`apps/api/services/auth/AuthService.ts\` - (M) (1 hours)\[FE\]\[BE\]\[QA\]

  - API: Implement checkEmailAvailability() in \`apps/api/routers/register.ts\` referencing table\_users (router\_route\_register) - (M) (1 hours)\[FE\]\[BE\]

  - Service: Implement EmailService.sendConfirmation in \`apps/api/services/auth/EmailService.ts\` and Cloud Function \`apps/api/functions/sendConfirmation.ts\` - (L) (2 hours)\[FE\]\[BE\]

  - Testing: Add integration tests in \`tests/register.test.ts\` and unit tests for \`apps/api/services/auth/AuthService.ts\` - (S) (0.5 hours)\[FE\]\[BE\]\[QA\]

- **Reset Password:** As a: registered user, I want to: reset my password through a secure workflow, So that: I can regain access if I forget credentials**(8 hours)** - User can request password reset email Reset link is secure and time-bound Password can be reset with strong validation System notifies user upon success or failure

  - DB: Add password\_resets migration in \`prisma/migrations/20251122\_add\_password\_resets/\` - (M) (1 hours)\[FE\]

  - API: Implement requestPasswordReset mutation in \`apps/api/services/auth/AuthService.ts\` (send secure token) - (M) (1 hours)\[FE\]\[BE\]

  - API: Store reset token and expiry in \`apps/api/services/auth/PasswordResetRepository.ts\` - (M) (1 hours)\[FE\]\[BE\]

  - API: Implement verifyResetToken and resetPassword in \`apps/api/services/auth/AuthService.ts\` - (M) (1 hours)\[FE\]\[BE\]

  - API: Add routes in router\_route\_register for requestPasswordReset and resetPassword handlers in \`apps/api/routes/authRoutes.ts\` - (M) (1 hours)\[FE\]\[BE\]

  - System: Configure email templates and Cloud Function in \`apps/functions/sendResetEmail/index.ts\` to send time-bound links - (M) (1 hours)\[FE\]\[DevOps\]

  - Testing: Add integration tests for reset flow in \`apps/api/tests/resetPassword.test.ts\` - (M) (1 hours)\[FE\]\[BE\]\[QA\]

  - Quality: Add docs for reset flow in \`docs/auth/reset-password.md\` and update \`README.md\` - (M) (1 hours)\[FE\]

- **Social Sign In:** As a: new or existing user, I want to: sign in using social provider (e.g., Google, Facebook), So that: I can access platform quickly without creating a new password**(8 hours)** - User can authenticate via social provider and be redirected back Link accounts if existing Handle provider errors gracefully

  - DB: Create auth\_providers migration in prisma/migrations/ and update apps/api/models/AuthProvider.ts to model social providers (e.g., Google, Facebook, GitHub) with fields for provider\_id, client\_id, client\_secret, redirect\_uri, and user linkage. Ensure migration aligns with existing Prisma schema and enables downstream startSocialSignIn integration. - (M) (1 hours)\[FE\]\[BE\]

  - API: Implement startSocialSignIn mutation in apps/api/services/auth/AuthService.ts and expose via router via router\_route\_login to initiate OAuth flow with selected provider, returning a redirect URL or authorization state for client-side navigation. - (M) (1 hours)\[FE\]\[BE\]

  - API: Implement createOrLinkSocialAccount mutation in apps/api/services/auth/AuthService.ts to handle linking existing accounts with social providers or creating a new linked account, including necessary DB operations and error handling, and expose via router router\_route\_register. - (M) (1 hours)\[FE\]\[BE\]

  - Frontend: Build SocialProviders component in components/auth/SocialProviders.tsx used by route route\_login (pages/login/LoginPage.tsx) and comp\_register\_social (pages/register/RegisterPage.tsx) to render provider options and initiate startSocialSignIn when selected. - (S) (0.5 hours)\[FE\]

  - Frontend: Implement AccountLinking component in components/auth/AccountLinking.tsx and integrate into pages/register/RegisterPage.tsx to allow user to link a social account post-registration or during onboarding. - (S) (0.5 hours)\[FE\]

  - API: Add Cloud Function apps/api/functions/socialExchange.ts to handle provider token exchange and error mapping, enabling serverless handling of provider responses and ensuring consistent error messaging. - (L) (2 hours)\[FE\]\[BE\]

  - Frontend: Add redirect handling in pages/login/redirectHandler.tsx to finalize social auth and call startSocialSignIn mutation (router\_route\_login). - (S) (0.5 hours)\[FE\]

  - Testing: Add integration tests in tests/auth/socialSignIn.test.ts covering redirect, linking, and provider errors - (M) (1 hours)\[FE\]\[QA\]

  - Docs: Create docs/auth/social-sign-in.md with flows and error cases - (XS) (0.5 hours)\[FE\]

- **Email Verification:** As a: new user, I want to: verify my email address, So that: I can activate my account and reduce spam accounts**(11.5 hours)** - Verification email is sent on signup User can verify via link or code Account status updates to verified after successful verification Unverified accounts have limited access

  - DB: Create email\_verifications table migration in apps/api/migrations/202511\_create\_email\_verifications.sql preserving original architecture references like email\_verifications table and migration file path. - (S) (0.5 hours)\[FE\]\[BE\]

  - API: Add email verification model to apps/api/models/EmailVerification.ts. - (S) (0.5 hours)\[FE\]\[BE\]

  - API: Implement sendVerificationEmail() in apps/api/services/auth/AuthService.ts - (M) (1 hours)\[FE\]\[BE\]

  - API: Add registerUser and signup logic to apps/api/routers/registerRouter.ts to trigger verification email - (M) (1 hours)\[FE\]\[BE\]

  - API: Implement verifyEmail and resendVerificationEmail mutations in apps/api/routers/registerRouter.ts - (M) (1 hours)\[FE\]\[BE\]

  - Function: Create Cloud Function sender in apps/api/functions/sendVerificationEmail.ts - (L) (2 hours)\[FE\]\[BE\]

  - Frontend: Update RegisterForm to send signup and display verification notice in components/register/RegisterForm.tsx - (S) (0.5 hours)\[FE\]

  - Frontend: Build VerifyEmailPage route in routes/VerifyEmailPage.tsx and connect to route\_register/route\_auth\_layout - (S) (0.5 hours)\[FE\]

  - Security: Add unverified access guard in routes/PrivateRoute.tsx to limit unverified accounts - (M) (1 hours)\[FE\]

  - Tests: Add unit tests for AuthService in tests/services/auth/AuthService.test.ts - (M) (1 hours)\[FE\]\[BE\]\[QA\]

  - Tests: Add e2e tests for email verification flow in tests/e2e/verifyEmail.spec.ts - (L) (2 hours)\[FE\]\[QA\]

  - Docs: Document flow in docs/email\_verification.md - (S) (0.5 hours)\[FE\]

- **Session Persistence:** As a: user, I want to: have my session persist across browser restarts, So that: I can stay signed in and access features without re-authenticating**(7 hours)** - Session token stored securely User remains logged in across sessions or has configurable remember-me Logout clears persistent sessions

  - DB: Create sessions table migration in apps/api/db/migrations/create\_sessions\_table.sql preserving migration scope for sessions persistence (schema, indices, constraints) using Postgres migrations tooling - (S) (0.5 hours)\[FE\]\[BE\]

  - API: Implement createSession(), refreshSession(), invalidateSession in apps/api/services/auth/AuthService.ts ensuring token lifecycle compliance and integration with DB layer - (M) (1 hours)\[FE\]\[BE\]

  - API: Add router handlers for refreshSession, setSessionPersistence, logout in apps/api/routes/auth.ts wiring to AuthService, with proper validation and error handling - (M) (1 hours)\[FE\]\[BE\]\[QA\]

  - Frontend: Build SessionManager component in components/session/SessionManager.tsx to persist tokens using AsyncStorage - (M) (1 hours)\[FE\]

  - Frontend: Update LoginForm with remember-me checkbox in components/auth/LoginForm.tsx and call setSessionPersistence mutation - (S) (0.5 hours)\[FE\]

  - Frontend: Implement AsyncStorage helpers in utils/storage/sessionStorage.ts to encrypt and store session token - (M) (1 hours)\[FE\]

  - Frontend: Implement Logout flow in components/auth/LogoutButton.tsx to call logout mutation and clear utils/storage/sessionStorage.ts - (S) (0.5 hours)\[FE\]

  - Testing: Add unit tests for AuthService in tests/session/SessionPersistence.test.ts and e2e tests in tests/e2e/auth/session\_spec.ts - (M) (1 hours)\[FE\]\[BE\]\[QA\]

  - Docs: Write session persistence docs in docs/auth/session\_persistence.md and code review checklist in docs/reviews/auth\_session.md - (XS) (0.5 hours)\[FE\]

- **Logout:** As a: authenticated user, I want to: securely log out, So that: I can end my session and protect my data**(9 hours)** - User session is terminated on logout Tokens invalidated and cannot be reused UI reflects logged-out state and redirects if needed

  - DB: Create sessions migration to add revoked flag in \`prisma/migrations/202511\_add\_sessions\_revoked.sql\` - (M) (1 hours)\[FE\]

  - API: Add logout mutation in \`apps/api/routes/authRouter.ts\` using router\_route\_login logout operation - (M) (1 hours)\[FE\]\[BE\]

  - Service: Implement logout() in \`apps/api/services/auth/AuthService.ts\` to revoke tokens and mark session in table\_sessions - (M) (1 hours)\[FE\]\[BE\]

  - CloudFunction: Create \`functions/revokeToken/index.ts\` to revoke Firebase tokens and subscribe to onSessionRevoked - (M) (1 hours)\[FE\]

  - Frontend: Add signOut() in \`components/session/SessionManager.tsx\` to call logout mutation and clear AsyncStorage in \`apps/web/services/storage/StorageService.ts\` - (M) (1 hours)\[FE\]\[BE\]

  - Frontend Route: Update \`route\_auth\_layout\` in \`apps/web/routes/AuthLayout.tsx\` to redirect to \`route\_login\` on logged-out state - (M) (1 hours)\[FE\]

  - API Tests: Add logout tests in \`apps/api/tests/logout.test.ts\` covering logout mutation and session revoked (router\_route\_login) - (M) (1 hours)\[FE\]\[BE\]\[QA\]

  - Frontend Tests: Add integration test in \`apps/web/tests/logout.integration.test.ts\` verifying UI redirect and AsyncStorage cleared - (M) (1 hours)\[FE\]\[QA\]

  - Docs: Create \`docs/auth/LOGOUT.md\` documenting logout flow and file paths - (M) (1 hours)\[FE\]

- **Permission Prompt:** As a: new user, I want to: grant or deny location access via a permission prompt during onboarding, So that: the app can tailor content and improve onboarding efficiency**(6 hours)** - Permission prompt displayed at appropriate onboarding step User can grant or deny permission without errors App behavior adapts to granted/denied state (e.g., no location access prompts further) Permissions state persisted and retrievable after restart Accessibility labels present for screen readers

- **Onboarding Welcome:** As a: new visitor, I want to: view a friendly welcome screen with a brief overview of features, So that: I understand the value proposition and feel guided into the onboarding flow**(3 hours)** - User sees a welcome screen with logo and description Welcome screen loads within 500ms on typical network Takes the user to the next step after tapping Continue No crashes or errors when rendering on main devices Screen text complies with accessibility standards (contrast, font size)

- **Profile Header:** As a: user, I want to: view my profile header with name, avatar, and status, So that: I can quickly identify my profile summary and access actions.**(5.5 hours)** - User can see profile header with name and avatar Header loads within 1 second under normal conditions Header reflects latest profile name and avatar from server

  - Frontend: Implement ProfileHeader component in components/profile/ProfileHeader.tsx to render user name and avatar, consuming data from store/profileSlice selectors or props passed from route\_profile. Ensure accessible markup and responsive styling. - (XS) (0.5 hours)\[FE\]\[BE\]

  - API: Implement getProfile() in services/api/profile.ts to fetch name and avatar from backend; return shape {name: string, avatarUrl: string}. Include error handling and 200/404 cases; unit-testable mockable fetch. - (S) (0.5 hours)\[FE\]\[BE\]\[QA\]

  - State: Add profile slice in store/profileSlice.ts and selectors for name/avatar to expose to components; basic reducer and initial state. - (S) (0.5 hours)\[FE\]

  - Integration: Wire ProfileHeader into route\_profile by updating /profile page component to import components/profile/ProfileHeader.tsx and render it; ensure data flows from API/store to component. - (S) (0.5 hours)\[FE\]\[BE\]

  - Performance: Add caching with AsyncStorage in utils/cache/profileCache.ts to ensure <1s load; write getProfileCache()/setProfileCache() and integrate with getProfile() calls. - (M) (1 hours)\[FE\]

  - Realtime: Subscribe to onProfileUpdate in router\_route\_profile via services/api/profile.ts to reflect latest name/avatar; update ProfileHeader on events. - (L) (2 hours)\[FE\]\[BE\]\[QA\]

  - Testing: Add unit & perf test in tests/ProfileHeader.test.tsx asserting render time and data freshness - (S) (0.5 hours)\[FE\]\[BE\]\[QA\]

  - Docs: Document component usage and props in docs/profile\_header.md - (XS) (0.5 hours)\[FE\]

- **Edit Display Name:** As a: user, I want to: edit my display name, So that: I can personalize my profile and how I am shown to others**(7 hours)** - User can open display name edit mode Input validates non-empty and max length 50 Updated name persists and refreshes on profile screen Does not allow duplicate names if system enforces uniqueness Error states shown for invalid input

  - Frontend: Add Edit button and open edit mode in components/comp\_profile\_editor.tsx (route\_profile, comp\_profile\_editor) with React state toggling and modal/panel for editing display name, wired to route\_profile page context. - (S) (0.5 hours)\[FE\]

  - Frontend: Implement input field with validation (non-empty, max 50) in components/comp\_profile\_editor.tsx (route\_profile, comp\_profile\_editor) with real-time validation feedback. - (S) (0.5 hours)\[FE\]\[QA\]

  - API: Add updateDisplayName mutation handler in apps/api/routes/profile.ts implementing uniqueness check (router\_route\_profile) - (M) (1 hours)\[FE\]\[BE\]

  - DB: Add/verify display\_name column and migration for table\_profiles in apps/api/migrations/2025\_add\_display\_name.sql (table\_profiles) - (M) (1 hours)\[FE\]\[BE\]

  - Frontend: Wire API call to updateDisplayName in components/comp\_profile\_editor.tsx and route\_profile refresh logic (route\_profile, comp\_profile\_editor, router\_route\_profile) - (M) (1 hours)\[FE\]\[BE\]

  - Testing: Add unit tests for validation in tests/profile/editDisplayName.validation.test.ts (route\_profile, comp\_profile\_editor) - (S) (0.5 hours)\[FE\]\[QA\]

  - Testing: Add integration test for API mutation and DB persistence in tests/profile/editDisplayName.integration.test.ts (router\_route\_profile, table\_profiles) - (L) (2 hours)\[FE\]\[BE\]\[QA\]

  - UX: Show error states for invalid input and duplicate name in components/comp\_profile\_editor.tsx and apps/api/routes/profile.ts (comp\_profile\_editor, router\_route\_profile) - (S) (0.5 hours)\[FE\]\[BE\]

- **Upload Avatar:** As a: user, I want to: upload an avatar image, So that: I can customize my profile identity**(7 hours)** - User can select image from device or capture Image is uploaded and stored securely Profile header updates to show new avatar within 2 seconds Unsupported file types are rejected with clear message

  - Frontend: Implement Avatar picker in profile UI by wiring comp\_profile\_avatar\_upload.tsx with the existing comp\_profile\_avatar\_upload component, exposing selection of avatar variants and initiating upload flow through the API layer. - (S) (0.5 hours)\[FE\]\[BE\]

  - Frontend: Update ProfileHeader rendering to display the user's avatar within 2s using route\_profile context; ensure responsive update after avatar selection and potential rerender on profile route load. - (XS) (0.5 hours)\[FE\]

  - API: Implement uploadAvatar mutation handler at apps/api/routes/profile/uploadAvatar.ts to receive uploaded avatar data, validate inputs, and persist a reference in the database via the avatars model, returning status and stored location. - (M) (1 hours)\[FE\]\[BE\]

  - Backend: Implement Cloud Function upload processing in functions/uploadAvatar/index.ts to receive uploads from the API, validate file types and size, store in Firebase Storage, and publish a result back to the API, including mime type and storage URL. - (L) (2 hours)\[FE\]\[BE\]

  - DB: Create avatars model and migration in apps/api/models/avatars.ts mapping to table\_avatars to store references (user\_id, avatar\_url, created\_at). - (M) (1 hours)\[FE\]\[BE\]

  - Security: Add Firestore/Firebase Storage rules in apps/api/firebase/firestore.rules to secure avatar access for table\_avatars, ensuring only authorized reads/writes by profile users. - (S) (0.5 hours)\[FE\]\[BE\]

  - Frontend: Implement upload client in services/api/profileService.ts calling router\_route\_profile#uploadAvatar and handling progress - (S) (0.5 hours)\[FE\]\[BE\]

  - Testing: Add e2e test for avatar upload in tests/e2e/profile/avatarUpload.test.ts covering selection, upload, rejection of unsupported types - (M) (1 hours)\[FE\]\[QA\]

  - Docs: Update README and API docs in docs/profile/avatar.md with accepted types and size limits - (XS) (0.5 hours)\[FE\]\[BE\]

- **Delete Account:** As a: user, I want to: delete my account, So that: I can remove my data and exit the service**(8 hours)** - User can initiate delete from profile Confirmation prompt shown Account deletion completes and user is logged out Data is purged and user is redirected to signup or onboarding

  - Frontend: Implement Delete Account action button in the profile actions panel, wiring UI to trigger DeleteConfirmModal via React components and state in apps/mobile/components/profile/comp\_profile\_actions/AccountActions.tsx - (S) (0.5 hours)\[FE\]

  - Frontend: Implement DeleteConfirmModal in apps/mobile/components/profile/comp\_profile\_actions/DeleteConfirmModal.tsx to confirm destructive action with OK/Cancel, integrating with localization and accessibility, and emitting a confirmation to trigger API call - (S) (0.5 hours)\[FE\]\[BE\]

  - API: Implement deleteAccount mutation handler in apps/api/routes/profile/mutations/deleteAccount.ts to process account deletion request, validate auth, trigger backend purge, and return operation result - (M) (1 hours)\[FE\]\[BE\]

  - Backend: Create Cloud Function functions/deleteAccount/index.ts to purge Firestore docs related to user profile and revoke tokens; coordinate with deletion service - (L) (2 hours)\[FE\]\[BE\]

  - Backend: Implement DB purge script in apps/api/services/user/UserDeletionService.ts to remove table\_users, table\_profiles, table\_user\_stats, table\_avatars entries for the user - (L) (2 hours)\[FE\]\[BE\]

  - Frontend: Call deleteAccount mutation and sign out in apps/mobile/screens/profile/ProfilePage.tsx after confirmation; navigate to signup route or route\_appLayout/route\_profile - (M) (1 hours)\[FE\]

  - Testing: Add e2e test for delete flow in apps/mobile/e2e/deleteAccount.test.ts verifying logout and redirect to /signup (route\_appLayout/route\_profile) - (S) (0.5 hours)\[FE\]\[QA\]

  - Documentation: Update README in docs/features/delete-account.md with flow and rollback steps - (XS) (0.5 hours)\[FE\]

- **View Stats Summary:** As a: user, I want to: view a summary of my profile-related stats, So that: I can track engagement and activity at a glance**(8 hours)** - Stats displayed in a concise, accurate card Data refreshed on screen load Handles empty data gracefully with placeholders

  - Frontend: Build Stats Summary component in \`components/profile/StatsSummary.tsx\` (comp\_profile\_stats) - (M) (1 hours)\[FE\]

  - Frontend: Integrate StatsSummary into \`/profile\` page in \`pages/profile/ProfilePage.tsx\` (route\_profile) - (M) (1 hours)\[FE\]

  - API: Add query\_profile\_stats resolver in \`apps/api/routers/profileRouter.ts\` (router\_route\_profile) - (M) (1 hours)\[FE\]\[BE\]

  - Backend: Implement Firestore fetch in \`apps/api/services/stats/StatsService.ts\` querying \`table\_user\_stats\` (table\_user\_stats) - (M) (1 hours)\[FE\]\[BE\]

  - Frontend: Create Redux slice for stats in \`store/slices/profileStatsSlice.ts\` (api\_development) - (M) (1 hours)\[FE\]\[BE\]

  - Frontend: Implement data refresh on load in \`components/profile/StatsSummary.tsx\` using \`store/slices/profileStatsSlice.ts\` (comp\_profile\_stats) - (M) (1 hours)\[FE\]\[BE\]

  - Testing: Add unit tests for \`components/profile/StatsSummary.test.tsx\` and \`store/slices/profileStatsSlice.test.ts\` (testing) - (M) (1 hours)\[FE\]\[QA\]

  - Docs: Update README section for Profile Stats in \`docs/features/profile/StatsSummary.md\` (documentation) - (M) (1 hours)\[FE\]

- **Upgrade CTA:** As a: user, I want to: see an upgrade call-to-action on profile screen, So that: I can consider premium features**(8.5 hours)** - CTA is visible based on eligibility Clicking CTA navigates to upgrade flow Upgrade flow preserves user context and returns to profile

  - Infra: Add upgrade CTA flag in apps/config/remoteConfig.json preserving existing config structure and ensuring feature-flag gate switches upgrade flow on frontend and API guardrails. - (S) (0.5 hours)\[FE\]\[BE\]\[DevOps\]

  - Frontend: Implement eligibility check in screens/profile/ProfilePage.tsx using existing eligibility service and ensure UI reflects eligibility state for upgrade eligibility gating. - (M) (1 hours)\[FE\]\[BE\]

  - Frontend: Add Upgrade CTA button in screens/profile/ProfileActions.tsx (comp\_profile\_actions) and wire to trigger upgrade flow via navigation state. - (S) (0.5 hours)\[FE\]

  - Frontend: Implement navigation handler in navigation/UpgradeNavigator.tsx to start upgrade flow (route\_profile -> route\_appLayout) and initialize pre-upgrade state. - (M) (1 hours)\[FE\]

  - API: Implement initiateUpgrade mutation in apps/api/routes/profile/InitiateUpgrade.ts (router\_route\_profile) to kick off upgrade process server-side and return upgrade context. - (L) (2 hours)\[FE\]\[BE\]

  - Frontend: Persist pre-upgrade context in services/navigation/NavigationState.ts before navigation to upgrade flow. - (M) (1 hours)\[FE\]\[BE\]

  - Frontend: Restore context and return to screens/profile/ProfilePage.tsx after upgrade completion - (M) (1 hours)\[FE\]

  - Testing: Add unit test tests/unit/profile/eligibility.test.ts for eligibility logic - (S) (0.5 hours)\[FE\]\[QA\]

  - Testing: Add e2e test tests/e2e/upgradeCTA.spec.ts covering visibility, navigation, and return - (M) (1 hours)\[FE\]\[QA\]

### **Milestone 3: Core win logging and offline resilience: Win creation/edit/delete UI, offline staging/queue, sync engine, and optimistic UI for immediate feedback.**

_Estimated 125.5 hours_

- **Offline Add & Sync:** As a: user, I want to: Add a win while offline and have it sync when online, So that: I can capture wins without connectivity**(16 hours)** - Win is saved locally when offline When back online, queued win is sent to server Conflict handling when same win exists on server Offline data is synced without data loss User gets notification after successful sync

  - Backend: Add wins model in apps/api/models/Wins.ts (table\_wins) preserving existing ORM mappings and migrations, expose necessary fields for offline sync (id, user\_id, win\_data, timestamp, is\_pending). - (S) (0.5 hours)\[FE\]\[BE\]

  - API: Implement syncWins mutation in apps/api/routers/addWinRouter.ts (router\_route\_addWin) to accept batched wins from offline queue and apply conflict resolution policy on server side. - (M) (1 hours)\[FE\]\[BE\]

  - Frontend: Add Win model models/Win.ts and pending flag in models/Win.ts (comp\_addWin\_form) to represent offline wins with is\_pending flag for unsynced records. - (XS) (0.5 hours)\[FE\]\[BE\]

  - Frontend: Implement local storage queue in utils/storage/pendingWins.ts using AsyncStorage (comp\_addWin\_form) to persist offline wins as queue. - (S) (0.5 hours)\[FE\]

  - Frontend: Update AddWin form to save offline in components/addWin/AddWinForm.tsx (route\_addWin comp\_addWin\_form) - (M) (1 hours)\[FE\]

  - Service: Implement SyncService in services/sync/SyncService.ts with sync trigger and network listener (comp\_addWin\_sync) - (L) (2 hours)\[FE\]\[BE\]

  - Service: Implement ConflictResolver in services/sync/ConflictResolver.ts (uses latest change wins rule) - (XL) (4 hours)\[FE\]\[BE\]\[QA\]

  - Backend: Add Cloud Function endpoint in functions/syncWins/index.ts to accept batched wins (router\_route\_addWin table\_wins) - (L) (2 hours)\[FE\]\[BE\]

  - Frontend: Add SyncStatus component updates in components/addWin/SyncStatus.tsx (comp\_addWin\_sync route\_addWin) - (S) (0.5 hours)\[FE\]

  - Testing: Create unit tests for SyncService and ConflictResolver in tests/sync/SyncService.test.ts and tests/sync/ConflictResolver.test.ts (testing) - (XL) (4 hours)\[FE\]\[BE\]\[QA\]

  - Docs: Document offline flow in docs/addwin\_offline.md and update README (documentation) - (XS) (0.5 hours)\[FE\]

- **Edit Within 24h Rule:** As a: user, I want to: Edit a win within 24 hours of creation, So that: I can correct mistakes without breaking history**(11 hours)** - Edit is allowed within 24h of creation Edit attempts after 24h are rejected with a clear message Audit trail shows edit timestamp Impact on reporting minimized UI hints indicating edit window

- **Edit Recent Win:** As a: user, I want to: Edit the most recently added win, So that: I can correct mistakes quickly**(5.5 hours)** - User can edit the most recent win Edit history is stored or change is visible Only non-finalized wins are editable UI enables edit mode for recent win Validation ensures updated content meets requirements

  - Frontend: Implement UI action to edit the most recent win by adding an Edit Recent action on the RecentWins route, wiring UI trigger to modal sequence (EditRecentWinModal) and ensuring it updates local state via Redux after successful API call. - (S) (0.5 hours)\[FE\]\[BE\]

  - Frontend: Create EditRecentWinModal.tsx to edit a single recent win with form fields aligned to Win model, including validation and controlled components, integrated within the app's modal system and styled per mobile UI conventions. - (S) (0.5 hours)\[FE\]\[BE\]\[QA\]

  - State: Add Redux slice and action updateRecentWin in apps/mobile/src/store/slices/recentWinsSlice.ts to update a win in local state and sync with API, aligned with existing api\_development patterns. - (M) (1 hours)\[FE\]\[BE\]

  - API: Implement updateWin resolver in apps/api/routers/addWin/updateWin.ts to handle recent win edits, including input validation, authorization, and updating win record in database via service layer. - (M) (1 hours)\[FE\]\[BE\]\[QA\]

  - DB: Add server-side persistence to append history in apps/api/services/wins/WinService.ts updating table\_wins and table\_win\_history to record edit history. - (M) (1 hours)\[FE\]\[BE\]

  - Integration: Wire realtime subscription onWinUpdated in apps/mobile/src/services/subscriptions/winSubscriptions.ts to refresh recent wins when a win is edited. - (S) (0.5 hours)\[FE\]\[BE\]

  - Testing: Write unit tests for EditRecentWinModal in apps/mobile/\_\_tests\_\_/components/EditRecentWinModal.test.tsx (testing) - (S) (0.5 hours)\[FE\]\[QA\]

  - Testing: Add API integration test for updateWin in apps/api/\_\_tests\_\_/routers/addWin/updateWin.test.ts (testing) - (S) (0.5 hours)\[FE\]\[BE\]\[QA\]

- **Offline Queue Indicator:** As a: user, I want to: See an indicator when actions are queued offline, So that: I know which actions will sync later**(6 hours)** - Indicator appears when there are queued offline actions Indicator shows count and status Indicator clears after successful sync Accessible label for screen readers No false positives when online

- **Add Win with Category:** As a: user, I want to: Add a new win and assign a category, So that: I can organize wins by category for better reporting**(5 hours)** - User can create a win with a selected category System validates category against allowed list Win is stored with category metadata in database UI shows the chosen category in win details Duplicate win with same content is allowed but category is preserved

  - DB: Create categories migration in \`apps/api/migrations/create\_categories.sql\` preserving schema migrations strategy. Implement SQL to create categories table with id (PK, serial), name (varchar), and timestamps; ensure up/down migration compatibility. - (XS) (0.5 hours)\[FE\]\[BE\]

  - DB: Create wins migration in \`apps/api/migrations/create\_wins.sql\` preserving schema migrations strategy. Implement SQL to create wins table with id (PK, serial), category\_id (FK to categories.id), amount (numeric), date (date), and timestamps; include foreign key constraint and indexes. - (S) (0.5 hours)\[FE\]\[BE\]

  - API: Implement fetchCategories() in \`apps/api/routes/addWin/handler.ts\` for GET categories, returning list from DB with proper shape. Integrate with existing DB access layer, add input validation if needed, and ensure error handling. - (M) (1 hours)\[FE\]\[BE\]\[QA\]

  - API: Implement createWin() with duplicate check in \`apps/api/routes/addWin/handler.ts\` to insert a win record after validating input and ensuring no duplicate (based on date + category\_id + amount). - (M) (1 hours)\[FE\]\[BE\]

  - Frontend: Build AddWinForm component in \`apps/mobile/components/AddWinForm.tsx\` with category picker using route\_addWin & comp\_addWin\_form. Integrate with API to fetch categories and submit new win. - (S) (0.5 hours)\[FE\]\[BE\]

  - Frontend: Add route /addWin in \`apps/mobile/navigation/Routes.tsx\` linking to \`route\_addWin\` - (XS) (0.5 hours)\[FE\]

  - Tests: Add integration tests in \`apps/api/tests/addWin.test.ts\` for createWin and duplicate handling - (M) (1 hours)\[FE\]\[BE\]\[QA\]

  - Docs: Update \`docs/features/addWin.md\` with usage and acceptance criteria - (S) (0.5 hours)\[FE\]

- **Delete Win Confirmation:** As a: user, I want to: Confirm before deleting a win, So that: I don’t remove the wrong item**(15 hours)** - Delete action prompts confirmation modal User can cancel deletion Deletion is irreversible after confirmation System logs deletion action UI updates list after deletion

  - Frontend: Add confirmation dialog component in src/components/addWin/ConfirmationDialog.tsx (uses comp\_addWin\_confirmation) - (S) (0.5 hours)\[FE\]

  - Frontend: Wire confirmation to /addWin page in src/routes/addWin/AddWinPage.tsx (route\_fix\_addWin) to open ConfirmationDialog - (XS) (0.5 hours)\[FE\]

  - API: Implement deleteWin mutation handler in apps/api/routers/addWin/deleteWin.ts (router\_route\_addWin) to perform server-side delete - (M) (1 hours)\[FE\]\[BE\]

  - Backend: Add Cloud Function in apps/functions/wins/onDeleteUpdateAggregates.ts to update reports and table\_win\_history (table\_wins table\_win\_history) - (L) (2 hours)\[FE\]\[BE\]

  - Frontend: Update Redux slice to remove win in src/store/winsSlice.ts and reflect deletion in RecentWins (comp\_addWin\_recent) - (M) (1 hours)\[FE\]

  - API: Add safety check and transaction in apps/api/services/wins/WinsService.ts to delete win and cascade updates (router\_route\_addWin table\_wins) - (L) (2 hours)\[FE\]\[BE\]

  - Testing: Add E2E test in e2e/addWin/deleteWin.spec.ts to confirm dialog, deletion, and reports update - (XL) (4 hours)\[FE\]\[QA\]

  - Docs: Update README in \`docs/features/addWin.md\` describing delete confirmation behavior and API (route\_addWin router\_route\_addWin) (4 hours)\[FE\]\[BE\]

- **Character Counter & Emoji:** As a: user, I want to: See a character counter and emoji picker when adding a win, So that: I can express wins succinctly**(6 hours)** - Character counter updates in real-time Emoji picker integrated and inserts emoji into content Counter enforces any max length constraints Wins saved with final content including emojis Emoji usage retention on edit

- **Show pending sync indicator:** As a: system user, I want to: show a clear indicator when items are pending synchronization to the backend, So that: users understand sync status and take action if needed**(3 hours)** - Indicator is visible on the offline staging queue UI Indicator shows correct status: pending vs synced for all items Tactic handles empty queue gracefully with no errors Visual cue updated in real-time or on refresh to reflect changes

- **Conflict resolution: last-write wins:** As a: user, I want to: resolve conflicts by applying last-write-wins policy during sync, So that: data consistency is maintained when concurrent edits occur offline**(11 hours)** - Conflict detected and flagged during sync attempt System applies last-write-wins logic consistently across items Users can review conflicting changes with a clear indication of last writer Resolution applied successfully commits to backend and updates local store

- **Soft-delete and undo within 24h:** As a: user, I want to: soft-delete items and undo deletion within 24 hours, So that: users can recover accidentally deleted staged items**(6 hours)** - Soft-delete marks item as deleted without permanent removal Undo option available within 24h with restore to original state Deleted items hidden from main view but retrievable Audit trail records deletion and restoration actions

- **Expose manual retry option:** As a: user, I want to: manually retry failed sync attempts, So that: I can ensure data eventually reaches the backend without waiting for automatic retries**(6 hours)** - Retry button is available for failed items Retry action attempts sync and updates status Retries fail gracefully with error messaging and backoff timing Audit log records retry attempts with timestamps

- **Add Win Quick Entry: (7.5 hours)** - User can add a new win entry with minimal fields (title, value) Entry saves to today’s wins list and persists on reload System shows success toast and updates progress/streaks accordingly

  - DB: Add wins fields migration in apps/api/db/migrations/202511\_add\_wins\_fields.sql preserving existing schema and ensuring backward-compatible changes, applied in deployment pipeline. - (S) (0.5 hours)\[FE\]\[BE\]\[DevOps\]

  - API: Implement createWin mutation in apps/api/routers/todayRouter.ts (router\_route\_today) to persist a win via todayRouter GraphQL/REST entry point, returning created win id and status. - (M) (1 hours)\[FE\]\[BE\]

  - CloudFunc: Implement onWinCreated to update streaks in apps/api/functions/onWinCreated.ts, triggering after win creation to adjust user streak data. - (M) (1 hours)\[FE\]\[BE\]

  - Frontend: Build QuickAdd component in apps/mobile/components/quickadd/QuickAdd.tsx (comp\_today\_quickadd, route\_today) to allow quick win entry from today view. - (M) (1 hours)\[FE\]

  - Frontend: Hook QuickAdd into /today page in apps/mobile/screens/TodayFeedPage.tsx (route\_today) to display quick add on today feed. - (S) (0.5 hours)\[FE\]

  - Local: Persist wins to AsyncStorage in apps/mobile/storage/TodayWinsStorage.ts - (S) (0.5 hours)\[FE\]

  - UX: Show success toast and progress update in apps/mobile/components/quickadd/QuickAdd.tsx - (XS) (0.5 hours)\[FE\]

  - Testing: Add API unit tests in apps/api/tests/createWin.test.ts - (S) (0.5 hours)\[FE\]\[BE\]\[QA\]

  - Testing: Add E2E test for quick add and reload in apps/mobile/e2e/quickadd.spec.ts - (L) (2 hours)\[FE\]\[QA\]

- **View Today's Wins: (8.5 hours)** - User can view a list of today's wins List shows timestamp and value for each win User can filter/sort by value or time Data loads from backend or local cache and updates in real-time

  - API endpoint in apps/api/routes/today.ts to implement getTodaysWins that returns today's wins data by querying Firestore or cache, with proper status codes and error handling. - (S) (0.5 hours)\[FE\]\[BE\]

  - Service: Add Firestore query getTodaysWins in apps/api/services/winsService.ts to fetch today's wins from Firestore, leveraging existing Firestore setup and utility queries, with error handling and pagination hooks if necessary. - (M) (1 hours)\[FE\]\[BE\]\[DevOps\]

  - Function: Create onNewWin subscription in apps/api/functions/onNewWin.ts to trigger when a new win is created and push updates to subscribers (e.g., via pubsub or realtime listener). - (L) (2 hours)\[FE\]\[BE\]

  - Frontend: Build TodayWinsList component in apps/mobile/src/components/today/TodayWinsList.tsx to render list of today's wins with filters and basic UX improvements per MVP. - (M) (1 hours)\[FE\]

  - Store: Implement todaySlice in apps/mobile/src/store/todaySlice.ts to hold today wins state and provide selectors/actions for filtering/sorting. - (M) (1 hours)\[FE\]

  - Cache: Implement TodayCache using AsyncStorage in apps/mobile/src/services/cache/TodayCache.ts to cache today's wins for quick rehydrate. - (S) (0.5 hours)\[FE\]\[BE\]

  - Route: Integrate TodayWinsList into TodayFeedPage in apps/mobile/src/screens/TodayFeedPage.tsx to display today's wins within the feed. - (M) (1 hours)\[FE\]

  - UI: Add filter/sort controls in apps/mobile/src/components/today/TodayWinsControls.tsx to enable user-driven filtering and sorting of today's wins. - (M) (1 hours)\[FE\]

  - Test: Add unit/integration tests in apps/mobile/\_\_tests\_\_/TodayWins.test.tsx to validate TodayWinsList, TodayFeedPage integration, and store behavior. - (S) (0.5 hours)\[FE\]\[QA\]

- **Floating Add Button: (4 hours)** - Floating button is visible on Today Feed Tapping opens Create Win flow Button respects accessibility contrast and hit area

  - Frontend: Implement FloatingAddButton React component at components/today/FloatingAddButton.tsx with styling hooks and test-friendly API surface (onPress, visibility controlled by props, accessibility labels). - (S) (0.5 hours)\[FE\]\[BE\]\[QA\]

  - Frontend: Integrate FloatingAddButton into Today feed: render within pages/today/TodayFeedPage.tsx (route\_today) and ensure comp\_today\_quickadd is wired to open CreateWin flow. - (M) (1 hours)\[FE\]

  - API: Ensure createWin mutation is exposed in api/routers/todayRouter.ts (router: router\_route\_today) for CreateWin creation via GraphQL/REST as defined in project. - (M) (1 hours)\[FE\]\[BE\]

  - Frontend: Implement open CreateWin navigation in components/today/FloatingAddButton.tsx using React Navigation to navigate through route\_appLayout -> route\_today. - (S) (0.5 hours)\[FE\]

  - Accessibility: Add contrast and hit area fixes in components/today/FloatingAddButton.tsx and styles/today/FloatingAddButton.styles.ts to meet accessibility guidelines. - (XS) (0.5 hours)\[FE\]

  - Testing: Add unit and integration tests in \_\_tests\_\_/components/FloatingAddButton.test.tsx to validate visibility, tap opens Create Win, accessibility - (S) (0.5 hours)\[FE\]\[QA\]

- **Streak Summary: (10 hours)** - User sees current streak count Streak updates when new win is added Streak visualization reflects last 7/30 days Handles empty state gracefully

  - DB: Create streaks table migration in \`apps/api/migrations/create\_streaks.sql\` - (M) (1 hours)\[FE\]\[BE\]

  - DB: Add wins table index/migration in \`apps/api/migrations/update\_wins\_for\_streaks.sql\` - (M) (1 hours)\[FE\]\[BE\]

  - API: Implement StreakService.computeSummary in \`apps/api/services/streaks/StreakService.ts\` - (M) (1 hours)\[FE\]\[BE\]

  - API: Add getStreakSummary query and onStreakUpdated subscription in \`apps/api/routers/todayRouter.ts\` (router\_route\_today) - (M) (1 hours)\[FE\]\[BE\]

  - API: Implement Cloud Function updateStreak in \`apps/api/functions/streaks/updateStreak.ts\` - (M) (1 hours)\[FE\]\[BE\]\[QA\]

  - Frontend: Build StreakSummary component in \`components/today/StreakSummary.tsx\` (comp\_today\_streak) to display current streak and 7/30 day visualization - (M) (1 hours)\[FE\]

  - Frontend: Create hook useStreakSummary in \`hooks/useStreakSummary.ts\` to call router\_route\_today getStreakSummary and subscribe to onStreakUpdated - (M) (1 hours)\[FE\]

  - Frontend: Wire StreakSummary into /today route in \`pages/today/TodayFeedPage.tsx\` (route\_today) - (M) (1 hours)\[FE\]

  - Testing: Add tests in \`tests/streakSummary.test.ts\` covering current streak, update on new win, 7/30 visualization, and empty state - (M) (1 hours)\[FE\]\[QA\]

  - Docs: Write docs in \`docs/streak-summary.md\` and checklist in \`docs/reviews/streak-summary-checklist.md\` - (M) (1 hours)\[FE\]

- **Empty State Tip: (5.5 hours)** - Shows tip when no wins exist Tip content is dismissible or dismisses on add Tip respects localization and accessible text

  - Frontend: Implement EmptyStateTip React component at components/today/EmptyStateTip.tsx that renders an empty-state tip when there are no wins for the day; integrate with today route data flow to show when API returns empty 'table\_wins' result - (S) (0.5 hours)\[FE\]\[BE\]

  - API: Extend apps/api/routes/todayRouter.ts with fetchTip and markTipSeen operations to supply tip content and allow dismissal state to be tracked per user - (M) (1 hours)\[FE\]\[BE\]

  - State: Extend todaySlice.ts to include tipSeen flag and selectors, wire through route\_today data flow, and update rehydration to reflect dismissal state - (S) (0.5 hours)\[FE\]\[BE\]

  - Persistence: Implement AsyncStorage-based dismissal persistence in utils/storage/tipStorage.ts to auto-dismiss tip on add and maintain across app restarts - (S) (0.5 hours)\[FE\]

  - Localization: Add localized strings for tip in i18n/en.json and i18n/es.json and wire into components/today/EmptyStateTip.tsx - (S) (0.5 hours)\[FE\]

  - Accessibility: Add aria-labels/roles to EmptyStateTip and ensure VoiceOver/TalkBack compatibility - (S) (0.5 hours)\[FE\]

  - UI Integration: Render EmptyStateTip within pages/today/TodayFeedPage.tsx (route\_today) and conditionally show when the 'table\_wins' query returns empty - (S) (0.5 hours)\[FE\]\[BE\]

  - Backend: Add dismissTip mutation in apps/api/routes/todayRouter.ts to mark tip as dismissed for the user - (M) (1 hours)\[FE\]\[BE\]

  - Testing: Add unit tests for EmptyStateTip.tsx and API tests for todayRouter to cover tip fetch/dismissal pathways - (S) (0.5 hours)\[FE\]\[BE\]\[QA\]

### **Milestone 4: Streaks and reminders: Timezone-aware streak calculation, 'streak at risk' reminders, streak freeze plumbing, and streak UI elements.**

_Estimated 21.5 hours_

- **Filter by Category:** As a: user, I want to: filter calendar events by category, So that: I can focus on specific types of events.**(5.5 hours)** - Filter options populate from categories defined in the system. Selecting a category updates the calendar view to show only matching events. Clearing filters restores full calendar view. Filter performance remains responsive for large datasets (less than 2s). System handles no results gracefully with an informative message.

  - API: Implement fetchCategories() in apps/api/routes/calendar/queries/fetchCategories.ts. Create a read operation that queries the categories table and returns a list of category objects with id, name, and slug. Ensure proper error handling and pagination hooks if present. Integrate with existing DB layer and types. - (S) (0.5 hours)\[FE\]\[BE\]

  - API: Add saveFilterSelection mutation in apps/api/routes/calendar/mutations/saveFilterSelection.ts. Implement GraphQL or REST mutation to persist user filter selections for calendars, storing category filter state per user in the database. Update schema if needed and ensure idempotent behavior. - (M) (1 hours)\[FE\]\[BE\]

  - Frontend: Build CategoryFilter component in apps/web/src/components/calendar/CalendarFilterPanel.tsx. Create a reusable UI to select categories, emit changes to parent, and fetch category list from API. Integrate with existing CalendarPanel layout and styling tokens. - (M) (1 hours)\[FE\]\[BE\]

  - Frontend: Update CalendarGrid to accept category filter in apps/web/src/components/calendar/CalendarGrid.tsx. Extend props and ensure grid queries events with category filter from new CategoryFilterPanel. - (M) (1 hours)\[FE\]

  - DB: Ensure categories table access and indexes in apps/api/db/migrations/2025\_add\_categories\_indexes.sql. Create/verify indexes on categories (id, name, slug) and access permissions as needed. - (S) (0.5 hours)\[FE\]\[BE\]

  - Performance: Implement server-side filtered query in apps/api/routes/calendar/queries/fetchEventsByCategory.ts. Add a SQL query that returns events filtered by category ids with proper pagination and sorting. - (M) (1 hours)\[FE\]\[BE\]

  - Quality: Add tests and no-results UI case in apps/web/src/\_\_tests\_\_/calendar/filterByCategory.test.tsx. Write unit/integration tests for CategoryFilter and verify no-results UI when no events match. - (S) (0.5 hours)\[FE\]\[QA\]

- **View Day Wins:** As a: user, I want to: view the wins for a selected day in the calendar, So that: I can quickly review daily successes.**(9 hours)** - The day view displays a summary of wins when a day is selected. Tapping a win opens a details panel with at least 2 fields (title, time, and tag). Calendar persists the selected day across sessions within the same device. System handles no-wins days by showing an empty state with helpful guidance. Data is loaded from the calendar data source securely and with caching to improve performance.

  - API: Implement getDayWins and getDayWinsSummary in \`services/calendar/CalendarService.ts\` - (M) (1 hours)\[FE\]\[BE\]

  - Frontend: Wire CalendarPage route in \`pages/calendar/CalendarPage.tsx\` to Redux store \`store/calendarSlice.ts\` - (M) (1 hours)\[FE\]

  - Frontend: Build Calendar Grid component in \`components/comp\_calendar\_grid/CalendarGrid.tsx\` (uses comp\_calendar\_grid) - (M) (1 hours)\[FE\]

  - Frontend: Build DayDetail panel in \`components/comp\_day\_detail/DayDetail.tsx\` (uses comp\_day\_detail) with title, time, tag - (M) (1 hours)\[FE\]

  - UX: Create EmptyState component in \`components/comp\_calendar\_grid/EmptyState.tsx\` for no-wins days - (M) (1 hours)\[FE\]

  - Persistence: Implement selected day persistence in \`utils/storage/selectedDay.ts\` using AsyncStorage - (M) (1 hours)\[FE\]

  - Caching: Add cache layer in \`services/cache/Cache.ts\` and integrate in \`services/calendar/CalendarService.ts\` - (M) (1 hours)\[FE\]\[BE\]

  - Security: Add Firestore rules reference and ensure CalendarService uses authenticated calls (\`router\_route\_calendar\`) and update \`firestore.rules\` - (M) (1 hours)\[FE\]\[BE\]

  - Testing: Add unit and integration tests in \`\_\_tests\_\_/calendar/DayView.test.tsx\` covering empty state, selection persistence, and details panel - (M) (1 hours)\[FE\]\[QA\]

- **Scroll History:** As a: user, I want to: scroll through historical calendar entries, So that: I can review past events and trends.**(7 hours)** - Scrolling loads subsequent history chunks as the user reaches the end of the current view. Past entries render accurately with correct timestamps. No duplicate entries appear during rapid scrolls. Scroll state preserves position across navigation and reloads. Performance degrades gracefully if history payload is large (e.g., fetch limit and lazy loading).

  - API: Add fetchHistoryRange(page, limit) in \`apps/api/routes/calendar.ts\` - (S) (0.5 hours)\[FE\]\[BE\]

  - API: Add fetchHistory(query cursor) pagination in \`apps/api/services/historyService.ts\` - (M) (1 hours)\[FE\]\[BE\]

  - DB: Add index on \`table\_calendar\` timestamps for efficient range queries (migration in \`apps/api/db/migrations/\`) - (XS) (0.5 hours)\[FE\]\[BE\]

  - Frontend: Implement HistoryScrollContainer component in \`components/calendar/HistoryScrollContainer.tsx\` with infinite scroll listener - (M) (1 hours)\[FE\]

  - Frontend: Render history items with accurate timestamps in \`components/calendar/HistoryItem.tsx\` - (S) (0.5 hours)\[FE\]

  - Frontend: Debounce/lock requests in \`components/calendar/HistoryScrollContainer.tsx\` to prevent duplicate fetches - (S) (0.5 hours)\[FE\]

  - Frontend: Preserve scroll state in \`components/calendar/HistoryScrollContainer.tsx\` using \`redux\` slice in \`store/slices/historySlice.ts\` and AsyncStorage in \`utils/storage.ts\` - (M) (1 hours)\[FE\]

  - Frontend: Add lazy loading + fetch limit UI controls in \`components/calendar/HistoryScrollContainer.tsx\` and \`route\_calendar\` props handling in \`pages/calendar/CalendarPage.tsx\` - (M) (1 hours)\[FE\]

  - Testing: Add integration tests for scroll behavior in \`tests/integration/HistoryScroll.test.tsx\` - (M) (1 hours)\[FE\]\[QA\]

  - Docs: Add implementation notes and API usage to \`docs/feature/scroll-history.md\` - (XS) (0.5 hours)\[FE\]\[BE\]

### **Milestone 5: Monetization foundation: Paywall UI, RevenueCat integration, subscription product setup, and purchase flows.**

_Estimated 60.5 hours_

- **Start Free Trial:** As a: potential subscriber, I want to: initiate a free trial from the paywall, So that: I can evaluate the product before committing**(8 hours)** - Free trial start button initiates flow Trial duration is displayed and stored Trial status updates in user dashboard within 1 minute

  - API: Implement startTrial mutation in apps/api/routes/paywall/paywallRouter.ts (router\_route\_paywall). Implement GraphQL or REST mutation to start a trial, update subscription status locally and trigger server-side workflows via existing router\_route\_paywall integration points. - (S) (0.5 hours)\[FE\]\[BE\]

  - DB: Add trial fields to apps/api/models/subscriptions/SubscriptionModel.ts and perform migration for table\_subscriptions (table\_subscriptions). Extend schema with fields like trialStart, trialEnd, isOnTrial, trialPlanId; ensure migrations are backward compatible. - (M) (1 hours)\[FE\]\[BE\]

  - CloudFunction: Create apps/api/functions/syncTrialStatus/index.ts to update subscription status and notify via router\_route\_paywall (router\_route\_paywall). Implement a function that syncs status changes from events to the subscriptions and triggers notifications. - (L) (2 hours)\[FE\]\[BE\]

  - Frontend: Add Start Trial button in apps/mobile/components/paywall/PurchaseActions.tsx (comp\_paywall\_payment\_actions, route\_paywall). Implement UI trigger that calls startTrial mutation/endpoint and reflects loading state. - (M) (1 hours)\[FE\]\[BE\]

  - Frontend: Display trial duration and status in apps/mobile/components/paywall/PricingTiersPanel.tsx (comp\_paywall\_pricing, route\_paywall). Show trial active status and remaining days in pricing tiers. - (S) (0.5 hours)\[FE\]

  - Realtime: Implement subscription listener in apps/mobile/services/subscription/subscriptionListener.ts to refresh dashboard within 1 minute (route\_paywall, table\_subscriptions). Listen to subscription events and trigger dashboard refresh with debounce. - (M) (1 hours)\[FE\]\[BE\]

  - Analytics: Log trial start in apps/api/services/analytics/AnalyticsService.ts and apps/mobile/services/analytics/MobileAnalytics.ts (router\_route\_paywall). Ensure end-to-end traceable events. - (S) (0.5 hours)\[FE\]\[BE\]

  - Test: Add integration tests in apps/api/tests/paywall/startTrial.test.ts and apps/mobile/tests/paywall/startTrial.e2e.ts (router\_route\_paywall, route\_paywall). Coverage for API and mobile flow from start to finish. - (M) (1 hours)\[FE\]\[BE\]\[QA\]

  - Docs: Update paywall docs in docs/paywall/start-trial.md and API spec apps/api/routes/paywall/README.md (router\_route\_paywall). - (XS) (0.5 hours)\[FE\]\[BE\]

- **Complete Purchase:** As a: registered user, I want to: complete a purchase securely from the paywall, So that: I can subscribe and access premium features**(11 hours)** - Payment method saved or entered securely Transaction completes with success status and receipt Subscription becomes active within 2 minutes

  - Frontend: Build PurchaseButton component in \`components/paywall/PurchaseButton.tsx\` (uses comp\_paywall\_payment\_actions) - (M) (1 hours)\[FE\]

  - Frontend: Add PaywallPage handler in \`pages/paywall/PaywallPage.tsx\` to call createPurchase (route\_paywall, comp\_paywall\_pricing) - (M) (1 hours)\[FE\]

  - API: Implement createPurchase mutation in \`apps/api/routes/paywall/PaywallRouter.ts\` (router\_route\_paywall) - (M) (1 hours)\[FE\]\[BE\]

  - API: Implement payment saving in \`apps/api/services/payments/PaymentsService.ts\` to write to payments table (table\_payments) - (M) (1 hours)\[FE\]\[BE\]

  - API: Update subscriptions in \`apps/api/services/subscriptions/SubscriptionsService.ts\` to set active and startDate (table\_subscriptions) - (M) (1 hours)\[FE\]\[BE\]

  - CloudFunction: Create background activateSubscription in \`apps/api/functions/activateSubscription.ts\` to ensure activation within 2 minutes (router\_route\_paywall, table\_subscriptions) - (M) (1 hours)\[FE\]\[BE\]

  - Security: Add payment token storage/encryption in \`apps/api/services/payments/PaymentsService.ts\` and vault integration (table\_payments) - (M) (1 hours)\[FE\]\[BE\]

  - Frontend: Integrate RevenueCat call in \`services/revenuecat/RevenueCatService.ts\` to finalize purchase (comp\_paywall\_payment\_actions, route\_paywall) - (M) (1 hours)\[FE\]\[BE\]

  - API: Emit purchaseReceipt to user in \`apps/api/services/notifications/NotificationService.ts\` and store receipt in \`apps/api/models/Receipt.ts\` (table\_payments, table\_users) - (M) (1 hours)\[FE\]\[BE\]

  - Testing: Add end-to-end test for purchase flow in \`tests/e2e/paywall/completePurchase.test.ts\` (route\_paywall, comp\_paywall\_payment\_actions) - (M) (1 hours)\[FE\]\[QA\]

  - Monitoring: Add Sentry breadcrumbs in \`apps/mobile/src/utils/sentry.ts\` for purchase errors (route\_paywall) - (M) (1 hours)\[FE\]

- **Handle Payment Failure:** As a: user, I want to: gracefully handle payment failures from the paywall, So that: I can retry or choose alternate payment methods without losing progress**(9.5 hours)** - Error messaging clearly informs reason for failure Offer retry options and alternative payment methods User session remains active and state preserved after failure

  - Frontend: Update Error UI in apps/mobile/components/paywall/ErrorRecoveryPanel.tsx to show failure reason and retry options - (S) (0.5 hours)\[FE\]

  - Frontend: Add alternative payment methods list in apps/mobile/components/paywall/PaymentMethodsList.tsx and integrate with PaywallPage - (M) (1 hours)\[FE\]

  - API: Implement getPaymentFailureDetails and retryPayment in apps/api/routes/paywall/PaywallRouter.ts - (M) (1 hours)\[FE\]\[BE\]

  - Backend: Create payment failure logging and update in apps/api/services/payments/PaymentsService.ts to write to table\_payments - (L) (2 hours)\[FE\]\[BE\]

  - Session: Preserve user state on failure by updating apps/mobile/state/sessionSlice.ts and AsyncStorage usage in apps/mobile/utils/sessionPersist.ts - (M) (1 hours)\[FE\]

  - Quality: Add end-to-end tests in apps/mobile/e2e/paywall/paymentFailure.spec.ts and API tests in apps/api/tests/paywall.test.ts - (XL) (4 hours)\[FE\]\[BE\]\[QA\]

- **View Pricing Tiers:** As a: potential subscriber, I want to: compare pricing tiers within the paywall, So that: I can choose an appropriate plan**(9 hours)** - Pricing tiers are clearly listed with features per tier Selected tier highlights and persists on navigation Prices reflect current discounts and taxes Edge case: missing tier data shows a graceful fallback

  - DB: Add pricing tiers fields to apps/api/models/products.ts and migration in prisma/migrations/ - (M) (1 hours)\[FE\]\[BE\]

  - API: Implement getPricingTiers() in apps/api/routers/paywall/paywallRouter.ts - (M) (1 hours)\[FE\]\[BE\]

  - API: Implement pricing calculation (discounts & taxes) in apps/api/services/pricing/PricingService.ts - (L) (2 hours)\[FE\]\[BE\]

  - Frontend: Build Pricing Tiers Panel component in apps/web/components/paywall/PricingTiersPanel.tsx - (M) (1 hours)\[FE\]

  - Frontend: Build Pricing Tiers List in apps/web/components/paywall/PricingTiersList.tsx with feature matrix - (M) (1 hours)\[FE\]

  - Frontend: Persist selected tier in apps/web/state/selectedTierSlice.ts using AsyncStorage wrapper apps/web/utils/storage.ts - (S) (0.5 hours)\[FE\]

  - Frontend: Highlight selected tier and restore on navigation in apps/web/screens/PaywallPage.tsx (route\_paywall, comp\_paywall\_pricing) - (S) (0.5 hours)\[FE\]

  - Frontend: Show fallback UI for missing tier data in apps/web/components/paywall/PricingFallback.tsx - (S) (0.5 hours)\[FE\]\[BE\]

  - Testing: Add unit tests for PricingService in apps/api/services/pricing/\_\_tests\_\_/PricingService.test.ts and for components in apps/web/components/paywall/\_\_tests\_\_/ - (M) (1 hours)\[FE\]\[BE\]\[QA\]

  - Docs: Document pricing fields and API in docs/paywall/pricing.md and update route route\_paywall docs - (S) (0.5 hours)\[FE\]\[BE\]

- **Restore Purchases:** As a: returning user, I want to: restore previously purchased subscriptions from the paywall, So that: I can regain access without repurchasing**(8 hours)** - Restore button retrieves past purchases via API User receives confirmation of restored status Accessible on multiple devices with consistent entitlement

  - Frontend: Add Restore button UI in \`components/paywall/RestoreButton.tsx\` - (S) (0.5 hours)\[FE\]

  - Frontend: Wire Restore action in \`pages/paywall/PaywallPage.tsx\` to call restorePurchases API - (S) (0.5 hours)\[FE\]\[BE\]

  - API: Implement restorePurchases mutation in \`apps/api/routes/paywall/restorePurchases.ts\` - (M) (1 hours)\[FE\]\[BE\]

  - Backend: Create Cloud Function \`functions/restorePurchases/index.ts\` to call RevenueCat and reconcile entitlements - (L) (2 hours)\[FE\]\[BE\]

  - DB: Update subscriptions record mapping in \`apps/api/models/subscriptions.ts\` after restore - (M) (1 hours)\[FE\]\[BE\]

  - Frontend: Show restored confirmation modal in \`components/paywall/RestoreConfirmation.tsx\` - (S) (0.5 hours)\[FE\]

  - API: Add getPurchaseStatus query in \`apps/api/routes/paywall/getPurchaseStatus.ts\` for cross-device consistency - (S) (0.5 hours)\[FE\]\[BE\]

  - Integration: Add onRestoreProgress subscription in \`apps/api/routes/paywall/onRestoreProgress.ts\` to notify clients - (M) (1 hours)\[FE\]\[BE\]

  - Testing: Add unit tests for \`components/paywall/RestoreButton.test.tsx\` and \`apps/api/routes/paywall/restorePurchases.test.ts\` - (S) (0.5 hours)\[FE\]\[BE\]\[QA\]

  - Docs: Document restore flow in \`docs/paywall/restore\_purchases.md\` and API spec in \`apps/api/routes/paywall/README.md\` - (XS) (0.5 hours)\[FE\]\[BE\]

- **Link RevenueCat:** As a: product manager, I want to: link RevenueCat account to paywall, So that: I can manage subscriptions and analytics centrally**(8 hours)** - RevenueCat SDK initializes correctly Entitlements and offerings sync with backend Events emitted for subscription changes are captured

  - Setup: Add RevenueCat SDK init in \`apps/mobile/src/services/revenuecat/RevenueCatClient.ts\` - (M) (1 hours)\[FE\]\[BE\]\[DevOps\]

  - Frontend: Integrate SDK init in \`apps/mobile/src/screens/paywall/PaywallPage.tsx\` and \`apps/mobile/src/components/paywall/PricingTiersPanel.tsx\` (route\_paywall, comp\_paywall\_pricing) - (M) (1 hours)\[FE\]

  - Frontend: Implement restore/link UI and handler in \`apps/mobile/src/components/paywall/RestoreAccountLink.tsx\` (comp\_paywall\_restore) - (M) (1 hours)\[FE\]

  - API: Add linkRevenueCat mutation handler in \`apps/api/routes/paywall/paywallRouter.ts\` and \`apps/api/controllers/paywallController.ts\` (router\_route\_paywall) - (M) (1 hours)\[FE\]\[BE\]

  - Service: Create \`apps/api/services/revenuecat/RevenueCatService.ts\` to verify entitlements and offerings with RevenueCat SDK (router\_route\_paywall) - (M) (1 hours)\[FE\]\[BE\]

  - Sync: Implement Cloud Function \`apps/api/functions/syncEntitlements.ts\` to sync entitlements to \`table\_subscriptions\` and \`table\_payments\` - (M) (1 hours)\[FE\]\[BE\]

  - Events: Emit subscription change events in \`apps/mobile/src/services/revenuecat/RevenueCatClient.ts\` and capture in \`apps/mobile/src/store/subscriptionSlice.ts\` (analytics + Redux) - (M) (1 hours)\[FE\]\[BE\]

  - Testing: Add integration tests in \`apps/mobile/\_\_tests\_\_/paywall.revenuecat.test.ts\` and \`apps/api/\_\_tests\_\_/paywall.controller.test.ts\` - (M) (1 hours)\[FE\]\[BE\]\[QA\]

- **Open Paywall:** As a: new visitor, I want to: access the paywall gating, So that: I can view pricing options when deciding to subscribe**(7.5 hours)** - User sees paywall screen when launching app Pricing options are displayed clearly Paywall respects regional currency and language settings

  - Frontend: Implement route at /paywall by wiring PaywallRoute.tsx in apps/mobile/src/routes/PaywallRoute.tsx with route\_paywall as navigation key, ensuring it renders PaywallPage and participates in app routing ecosystem. - (S) (0.5 hours)\[FE\]

  - Frontend: Build PaywallPage.tsx in apps/mobile/src/pages/PaywallPage.tsx hosting comp\_paywall\_display (PaywallDisplay) and comp\_paywall\_hero (PaywallHero) with proper layout and props wiring to display pricing content. - (S) (0.5 hours)\[FE\]

  - Frontend: Implement PaywallDisplay.tsx showing plans and prices (comp\_paywall\_display) within apps/mobile/src/components/paywall/PaywallDisplay.tsx, supporting dynamic plans from API and RevenueCat mapping. - (M) (1 hours)\[FE\]\[BE\]

  - Frontend: Implement PaywallHero.tsx in apps/mobile/src/components/paywall/PaywallHero.tsx (comp\_paywall\_hero) for hero messaging and CTA integration. - (XS) (0.5 hours)\[FE\]

  - API: Add getPaywallContent and getAvailablePlans in apps/api/routes/paywall/PaywallRouter.ts (router\_route\_paywall) to serve content for frontend. - (M) (1 hours)\[FE\]\[BE\]

  - API: Add trackPaywallOpen mutation in apps/api/routes/paywall/PaywallRouter.ts (router\_route\_paywall) to log paywall opens. - (S) (0.5 hours)\[FE\]\[BE\]

  - Data: Ensure products table has paywall entries in apps/api/db/migrations/202511\_paywall\_products.sql (table\_products) - (S) (0.5 hours)\[FE\]\[BE\]

  - Integration: Fetch pricing via RevenueCat in apps/mobile/src/services/billing/RevenueService.ts and map to apps/mobile/src/components/paywall/PaywallDisplay.tsx (table\_products) - (M) (1 hours)\[FE\]\[BE\]

  - Localization: Add regional currency and language mappings in apps/mobile/src/i18n/locales/\* and use in PaywallDisplay.tsx (route\_paywall) - (S) (0.5 hours)\[FE\]

  - Config: Add Remote Config defaults for paywall content in apps/mobile/src/config/remoteConfig.ts and backend apps/api/config/remoteConfigDefaults.json (router\_route\_paywall) - (S) (0.5 hours)\[FE\]\[BE\]\[DevOps\]

  - Analytics: Track paywall open event in apps/mobile/src/services/analytics/AnalyticsService.ts calling API PaywallRouter.ts trackPaywallOpen (router\_route\_paywall) - (S) (0.5 hours)\[FE\]\[BE\]

  - Testing: Add UI tests for paywall visibility on launch in apps/mobile/e2e/paywall.spec.ts (route\_paywall, comp\_paywall\_display) - (S) (0.5 hours)\[FE\]\[QA\]

### **Milestone 6: Social & accountability features: Partner hub, invitations, partner feed, and partner management UI to enable accountability partners.**

_Estimated 54.5 hours_

- **Invite Partner:** As a: product user, I want to: Invite a partner, So that: I can add collaboration partners to my hub**(7.5 hours)** - User can send an invitation to a partner via email or username System creates an invite record with status 'pending' Invited partner receives notification or email with actionable link Invitation can be canceled by the inviter before acceptance Duplicate invitations to the same partner are rejected

  - Backend: Create partner\_invitations SQL migration at apps/api/prisma/migrations/partner\_invitations.sql to establish partner\_invitations table with fields for id, partner\_id, inviter\_id, status, created\_at, emoji, and unique constraint on (partner\_id, inviter\_id). - (S) (0.5 hours)\[FE\]\[BE\]

  - API: Implement sendInvite in apps/api/routes/partners/partnersRouter.ts (router\_route\_partners sendInvite) to create an invitation row via InviteService, trigger Cloud Function for notification, and return 200 with invitation data; ensure idempotent behavior when existing invitationente exists. - (M) (1 hours)\[FE\]\[BE\]

  - API: Implement cancelInvite in apps/api/routes/partners/partnersRouter.ts (router\_route\_partners cancelInvite) to set invitation status to 'CANCELLED' if pending or allow cancel by inviter; ensure idempotency and return updated status. - (S) (0.5 hours)\[FE\]\[BE\]

  - Backend: Add deduplication check in apps/api/services/invites/InviteService.ts referencing table\_partner\_invitations to reject duplicate invitations for the same pair within a time window. - (M) (1 hours)\[FE\]\[BE\]

  - Backend: Create Cloud Function to send notification/email in apps/api/functions/sendInviteNotification.ts (uses table\_partner\_invitations, table\_nudges) to dispatch notification when a new invitation is created. - (L) (2 hours)\[FE\]\[BE\]

  - Frontend: Build InviteForm component in apps/web/components/partners/InviteForm.tsx (comp\_partners\_invite, comp\_invite\_flow) to collect invitee details and message, with validations and disabled state while processing. - (S) (0.5 hours)\[FE\]\[QA\]

  - Frontend: Hook up invite actions in apps/web/routes/partners/PartnersHubPage.tsx (route\_partners) to call router\_route\_partners sendInvite/cancelInvite and reflect status in UI. - (S) (0.5 hours)\[FE\]

  - Testing: Add integration tests in apps/api/tests/invites.test.ts for sendInvite/cancelInvite and duplicate rejection - (M) (1 hours)\[FE\]\[BE\]\[QA\]

  - Docs: Update partner invite docs in docs/partners/invite.md and API contract in apps/api/openapi/partners.yaml - (XS) (0.5 hours)\[FE\]\[BE\]

- **Accept Invitation:** As a: partner, I want to: Accept the invitation, So that: I can join the hub and share access**(8 hours)** - Partner can accept via invitation link or in-app notification System updates invite status to 'accepted' and creates partner relationship inviter is notified of acceptance Acceptance handles invalid or expired invitations gracefully Accepted partner appears in partner list with correct role

  - DB: Add partner\_invitations status and expiry migration in \`apps/api/migrations/202511\_add\_partner\_invitations\_fields.sql\` preserving integration with existing partner\_invite schema; migrates new fields and default values for status and expiry, enabling expiry-based validation for invitations. - (M) (1 hours)\[FE\]\[BE\]\[QA\]

  - DB: Create accountability\_partners relation migration in \`apps/api/migrations/202511\_create\_accountability\_partners.sql\` establishing relation between partners and accountability\_partners with appropriate FK constraints and indices. - (M) (1 hours)\[FE\]\[BE\]

  - API: Implement acceptInvite endpoint in \`apps/api/routes/partners.ts\` (router\_route\_partners) to validate invitation token, check expiry, and invoke service to accept; respond with acceptance status and updated partner record. - (S) (0.5 hours)\[FE\]\[BE\]

  - Function: Build Cloud Function handler in \`apps/api/functions/acceptInvitation.ts\` to validate link and call accept logic - (S) (0.5 hours)\[FE\]\[BE\]

  - Service: Implement partner creation logic in \`apps/api/services/partners/PartnerService.ts\` updating \`table\_accountability\_partners\` - (M) (1 hours)\[FE\]\[BE\]

  - DB: Update security rules and indexes for \`apps/api/firestore.rules\` referencing table\_partner\_invitations and table\_accountability\_partners - (S) (0.5 hours)\[FE\]\[BE\]

  - Frontend: Add deep link/notification handler in \`apps/mobile/src/screens/Partners/InviteHandler.tsx\` (route\_partners, comp\_partner\_detail) - (S) (0.5 hours)\[FE\]

  - Frontend: Update PartnerList to show accepted partner and role in \`apps/mobile/src/components/partner/PartnerList.tsx\` (route\_partners) - (S) (0.5 hours)\[FE\]

  - Notification: Send acceptance notification via FCM in \`apps/api/functions/acceptInvitation.ts\` using nudges (table\_nudges) - (S) (0.5 hours)\[FE\]\[BE\]

  - Validation: Implement invite expiry/invalid handling in \`apps/api/services/invitations/InvitationService.ts\` referencing table\_partner\_invitations - (M) (1 hours)\[FE\]\[BE\]\[QA\]

  - Tests: Add API unit tests in \`apps/api/tests/acceptInvitation.test.ts\` covering success, expired, invalid - (S) (0.5 hours)\[FE\]\[BE\]\[QA\]

  - Tests: Add mobile integration test in \`apps/mobile/\_\_tests\_\_/InviteHandler.test.tsx\` for deep link and in-app notification acceptance - (S) (0.5 hours)\[FE\]\[QA\]

- **View Partner List:** As a: admin, I want to: View Partner List, So that: I can manage and monitor current partners**(10 hours)** - List shows all current partners with status (invited/accepted) Search and filter by status and name Pagination or virtualization for large lists Ensure data reflects real-time changes after invite/accept actions Sensitive data restricted per role and privacy rules

  - DB: Add indexes and migration for accountability\_partners in apps/api/db/migrations/202511\_add\_partners\_indexes.sql preserving existing schema and ensuring query performance for listing/getPartners with filters. - (S) (0.5 hours)\[FE\]\[BE\]

  - API: Implement getPartners and getPartnersCount in apps/api/routes/partners.ts to support listing with search/filter/pagination. - (M) (1 hours)\[FE\]\[BE\]

  - API: Implement partners service methods in apps/api/services/partnersService.ts for search, filter, pagination and real-time queries - (L) (2 hours)\[FE\]\[BE\]

  - API: Add subscriptions onPartnerCreated/onPartnerUpdated in apps/api/routes/partners.ts to push real-time updates to clients - (M) (1 hours)\[FE\]\[BE\]

  - Frontend: Build PartnersList component in apps/web/components/partners/PartnersList.tsx with search, filter, and virtualization - (L) (2 hours)\[FE\]

  - Frontend: Add PartnersHeader and search inputs in apps/web/components/partners/PartnersHeader.tsx - (S) (0.5 hours)\[FE\]

  - Auth: Enforce role-based visibility in apps/api/middleware/visibilityMiddleware.ts to mask sensitive fields - (M) (1 hours)\[FE\]\[BE\]

  - Realtime: Wire client subscription listener in apps/web/hooks/usePartnersSubscription.ts to update UI after invite/accept - (M) (1 hours)\[FE\]

  - Testing: Add integration tests in apps/api/tests/partners.test.ts and UI tests in apps/web/tests/PartnersList.test.tsx - (M) (1 hours)\[FE\]\[BE\]\[QA\]

- **Nudge Partner:** As a: admin, I want to: Nudge a partner, So that: I can remind them to complete acceptance or action**(10 hours)** - Nudge can be sent to a partner with pending acceptance Notification reaches partner via in-app or email Nudge includes actionable link and context Nudge action is logged for auditing Nudges do not exceed a defined rate limit

  - DB: Add nudge schema and indexes in \`apps/api/migrations/202511\_nudges.sql\` - (M) (1 hours)\[FE\]\[BE\]

  - API: Add sendNudge endpoint in \`apps/api/routes/partners.ts\` (router\_route\_partners) - (M) (1 hours)\[FE\]\[BE\]

  - API: Implement NudgeService.sendNudge in \`apps/api/services/nudges/NudgeService.ts\` - (M) (1 hours)\[FE\]\[BE\]

  - Function: Create Cloud Function \`functions/sendNudge.ts\` to enqueue notification and enforce rate limit - (M) (1 hours)\[FE\]

  - Messaging: Integrate FCM/email send in \`apps/api/services/notifications/NotificationService.ts\` - (M) (1 hours)\[FE\]\[BE\]

  - Frontend: Add Nudge button and panel in \`apps/web/components/partners/InviteNudgePanel.tsx\` (comp\_partners\_invite) - (M) (1 hours)\[FE\]

  - Frontend: Add handler to call sendNudge API in \`apps/web/pages/partners/\[id - (M) (1 hours)\[FE\]\[BE\]

  - Audit: Log nudge actions to \`apps/api/services/audit/AuditService.ts\` and \`table\_nudges\` - (M) (1 hours)\[FE\]\[BE\]

  - Testing: Add integration tests for sendNudge in \`apps/api/tests/nudge.test.ts\` (api\_development, testing) - (M) (1 hours)\[FE\]\[BE\]\[QA\]

  - Docs: Update README and API docs \`docs/partners/nudge.md\` (documentation) - (M) (1 hours)\[FE\]\[BE\]

- **Set Visibility:** As a: admin, I want to: Set partner visibility, So that: I can control who can see or access the partner within the hub**(7 hours)** - Admin can toggle visibility for a partner Visibility change persists in backend Visible state reflects in partner list and access controls Audit log records visibility changes Invalid partner references are rejected

  - DB: Create partner\_visibility migration in apps/api/migrations/ to add partner\_visibility table/columns with proper up/down migrations, index on partner\_id, visibility flag, and audit timestamps. - (S) (0.5 hours)\[FE\]\[BE\]

  - DB Model: Create PartnerVisibility model in apps/api/models/PartnerVisibility.ts to map partner\_visibility table, include fields (partnerId, visible, createdAt, updatedAt) and relations. - (S) (0.5 hours)\[FE\]\[BE\]

  - API: Implement updatePartnerVisibility mutation in apps/api/routes/partners/partnersRouter.ts to update visibility for a partner, with validation and admin authorization. - (M) (1 hours)\[FE\]\[BE\]\[QA\]

  - API: Add validation middleware in apps/api/middleware/validation/partnerValidation.ts to validate input shapes for partner visibility updates. - (S) (0.5 hours)\[FE\]\[BE\]\[QA\]

  - API: Add authz middleware in apps/api/middleware/authz.ts to restrict routes to admins. - (S) (0.5 hours)\[FE\]\[BE\]

  - Service: Implement audit logging in apps/api/services/audit/AuditService.ts for visibility changes. - (M) (1 hours)\[FE\]\[BE\]

  - Frontend: Build toggle in PartnersSettingsPanel in apps/web/components/partners/PartnersSettingsPanel.tsx - (S) (0.5 hours)\[FE\]

  - Frontend: Reflect visible state in PartnersList in apps/web/components/partners/PartnersList.tsx - (S) (0.5 hours)\[FE\]

  - Tests: Add API tests in apps/api/tests/partnerVisibility.test.ts - (M) (1 hours)\[FE\]\[BE\]\[QA\]

  - Tests: Add frontend tests in apps/web/tests/PartnersVisibility.test.tsx - (M) (1 hours)\[FE\]\[QA\]

- **Remove Partner:** As a: admin, I want to: Remove a partner, So that: I can revoke access and clean up relationships**(12 hours)** - Admin can remove a partner from hub Removal propagates to related records (permissions, access) System confirms removal and updates partner list Handles removal of non-existent partner gracefully Audit trail records removal action

  - Frontend: Add Remove button to \`apps/web/src/components/partners/PartnerItem.tsx\` (uses comp\_partners\_list, comp\_partner\_detail) - (M) (1 hours)\[FE\]

  - Frontend: Implement removePartner action in \`apps/web/src/store/partnersSlice.ts\` (dispatch from route\_partners) - (M) (1 hours)\[FE\]

  - API: Add DELETE /partners/:id in \`apps/api/src/routes/partners.ts\` (router\_route\_partners) - (M) (1 hours)\[FE\]\[BE\]

  - API: Implement removePartner logic in \`apps/api/src/db/partners.ts\` updating \`table\_accountability\_partners\`,\`table\_partner\_visibility\`,\`table\_partner\_invitations\`,\`table\_nudges\` and \`table\_users\` - (M) (1 hours)\[FE\]\[BE\]

  - API: Add graceful not-found handling in \`apps/api/src/routes/partners.ts\` and return proper 404/200 - (M) (1 hours)\[FE\]\[BE\]

  - Backend: Record audit trail in \`apps/api/src/functions/audit.ts\` when partner removed (link to router\_route\_partners) - (M) (1 hours)\[FE\]\[BE\]

  - Frontend: Show confirmation modal in \`apps/web/src/pages/partners/PartnersHubPage.tsx\` before calling remove (route\_partners, comp\_partner\_detail) - (M) (1 hours)\[FE\]

  - Frontend: Update partner list UI in \`apps/web/src/components/partners/PartnersList.tsx\` after successful remove (comp\_partners\_list) - (M) (1 hours)\[FE\]

  - Infrastructure: Update Firestore security rules in \`apps/firebase/firestore.rules\` to ensure only admins can delete (table\_accountability\_partners) - (M) (1 hours)\[FE\]\[DevOps\]

  - Tests: Add API tests in \`apps/api/tests/partners.test.ts\` for delete, not-found, and permission cases (router\_route\_partners) - (M) (1 hours)\[FE\]\[BE\]\[QA\]

  - Tests: Add frontend tests in \`apps/web/tests/partners.spec.ts\` for modal, action dispatch, and UI update (route\_partners, comp\_partners\_list) - (M) (1 hours)\[FE\]\[QA\]

  - Monitoring: Add Sentry breadcrumb in \`apps/api/src/routes/partners.ts\` on removal (router\_route\_partners) - (M) (1 hours)\[FE\]\[BE\]

### **Milestone 7: Roadmap and hiring: Create SOW milestones in roadmap and push Request Developer Proposals for hiring developers.**

_Estimated 51 hours_

- **Win Logging:** As a: sales team member, I want to: log wins and outcomes from engagements, So that: the team can track progress toward SOW milestones and forecast revenue.**(6 hours)** - User can log a win with client name, deal value, and milestone reference Win entry validates required fields (client, value, milestone) System stores win data securely and is retrievable in dashboard Duplicate win prevention for same client and milestone Audit trail records who logged the win and when

- **Auth & Onboarding:** As a: new user, I want to: register and onboard with secure authentication, So that: I can access the roadmap features and create SOW milestones securely.**(11 hours)** - User can create account with email and password Password meets strength requirements New user is redirected to onboarding flow after signup Email verification or optional multi-factor authentication supported User data stored securely with encryption at rest and in transit

- **Streaks & Reminders:** As a: user, I want to: receive streak-based reminders and notifications for milestone activities, So that: I stay engaged and meet roadmap deadlines.**(11 hours)** - Reminders trigger after defined streak threshold Notifications delivered via in-app and email channels Users can customize reminder frequency Reminder history is logged System gracefully handles missed reminders without spam

- **Shortlist Candidates:** As a: recruitment coordinator, I want to: shortlist candidates from developer proposals, So that: I can move the best-fit developers to the interview stage and move the process forward efficiently**(6 hours)** - User can filter proposals by skill, experience, and availability System marks up to 5 top candidates as shortlisted Shortlisted candidates are visible in a dedicated list with status Duplicate proposals are ignored and not shortlisted System logs timestamped action for audit

- **Schedule Interviews:** As a: coordinator, I want to: schedule interviews with shortlisted candidates, So that: I can coordinate with developers and client stakeholders to advance the proposal process**(11 hours)** - User can pick interview slots from integrated calendar Invites and reminders are sent to candidates and interviewers Interview status updates (scheduled/completed/cancelled) are reflected in dashboard System handles timezone differences and conflicts Event data persists for reporting

- **Share SOW Milestones:** As a: project manager, I want to: share SOW milestones with developers and stakeholders, So that: everyone aligns on delivery expectations and deadlines**(6 hours)** - SOW milestones can be created with due dates and dependencies Milestones are accessible from proposal and project workspace Notifications are sent on milestone changes System validates milestone dates against project timeline Milestone completion can be marked and tracked

### **Milestone 8: Documentation and deployment: Deploy infrastructure, monitoring, release management, and production readiness.**

_Estimated 0 hours_

### **Milestone 9: Maintenance & Support: Ongoing monitoring, alerts, error tracking, backups, security patches, and user support workflows.**

_Estimated 53 hours_

- **Monitor System Health: (6.5 hours)** - System dashboards display current system health at least every minute Alerts trigger when any critical metric breaches threshold within 2 minutes Logs capture health events and persist for 30 days

  - API: Implement health collection Cloud Function in apps/api/functions/health/collectHealth.ts - (M) (1 hours)\[FE\]\[BE\]

  - DB: Create health\_events collection rules in apps/api/firestore/rules/health.rules - (S) (0.5 hours)\[FE\]\[BE\]

  - API: Implement HealthService.storeEvent() in apps/api/services/health/HealthService.ts - (M) (1 hours)\[FE\]\[BE\]

  - Infra: Schedule Cloud Scheduler job config in infra/cloud\_scheduler/health-schedule.yaml - (S) (0.5 hours)\[FE\]\[DevOps\]

  - Frontend: Build Dashboard component in apps/web/src/components/monitor/Dashboard.tsx to poll every 60s - (M) (1 hours)\[FE\]

  - API: Implement alert evaluator in apps/api/functions/health/evaluateAlerts.ts to trigger FCM via apps/api/services/notifications/NotificationService.ts - (M) (1 hours)\[FE\]\[BE\]

  - Testing: Add integration tests in apps/api/tests/health.test.ts for collection, storage, alerting - (M) (1 hours)\[FE\]\[BE\]\[QA\]

  - Docs: Add monitoring runbook in docs/monitoring/README.md and retention policy in infra/firestore/retention.yaml - (S) (0.5 hours)\[FE\]

- **Configure Uptime Alerts: (4.5 hours)** - Uptime thresholds configurable for each service Alerts runbook provides escalation path Notifications reach on-call team within 5 minutes of failure

  - DB: Create uptime\_config schema in \`apps/api/functions/monitoring/config\_schema.ts\` - (S) (0.5 hours)\[FE\]\[BE\]\[DevOps\]

  - API: Implement UptimeChecker in \`apps/api/functions/uptime/UptimeChecker.ts\` - (M) (1 hours)\[FE\]\[BE\]

  - API: Implement NotifyService in \`apps/api/functions/notifications/NotifyService.ts\` to send FCM notifications - (M) (1 hours)\[FE\]\[BE\]

  - Frontend: Build ThresholdEditor in \`apps/web/src/components/Monitoring/ThresholdEditor.tsx\` - (S) (0.5 hours)\[FE\]

  - Docs: Create runbook in \`docs/runbooks/uptime.md\` with escalation path - (XS) (0.5 hours)\[FE\]

  - Tests: Add integration tests in \`tests/uptime/UptimeIntegration.test.ts\` to verify 5-minute notification requirement - (M) (1 hours)\[FE\]\[QA\]

- **Setup Error Tracking: (6.5 hours)** - Error tracking tool integrated with apps Errors categorized by severity and frequency Dashboards show top error types with counts

  - Infra: Add SENTRY\_DSN to apps/web/.env and apps/mobile/.env, wiring secret from Sentry project to both web and mobile environments. - (XS) (0.5 hours)\[FE\]\[DevOps\]

  - Dev: Install & configure Sentry SDK in apps/web/src/sentry.ts, including initialization with DSN and trace sampling settings for the web app stack (React/Next.js). - (S) (0.5 hours)\[FE\]\[DevOps\]

  - Dev: Install & configure Sentry SDK in apps/mobile/src/sentry.ts, including initialization with DSN and native crash reporting hooks for the mobile app stack (React Native). - (S) (0.5 hours)\[FE\]\[DevOps\]

  - Dev: Add Sentry init in backend apps/functions/src/sentry.ts, integrating server-side error capture and request tracing in the Functions backend. - (S) (0.5 hours)\[FE\]\[BE\]

  - Frontend: Implement ErrorBoundary component in components/ErrorBoundary.tsx to capture errors and provide fallback UI, with integration points to Sentry capture calls. - (M) (1 hours)\[FE\]

  - API: Instrument ApiClient to report errors in services/api/ApiClient.ts, ensuring centralized error logging and propagation to Sentry. - (M) (1 hours)\[FE\]\[BE\]

  - Dev: Tag releases and environment in apps/web/src/sentry.ts and apps/mobile/src/sentry.ts, ensuring version/env metadata is attached to Sentry events. - (S) (0.5 hours)\[FE\]\[BE\]\[DevOps\]

  - Quality: Create integration tests in tests/sentry.integration.test.ts to validate end-to-end error reporting across web/mobile/backend. - (L) (2 hours)\[FE\]\[BE\]\[QA\]

  - Docs: Add setup and runbook in docs/error-tracking.md detailing setup steps, configs, and run instructions for the error tracking integration. - (XS) (0.5 hours)\[FE\]\[DevOps\]

- **Security Patches: (15 hours)** - Patches identified and tested in staging Patches deployed to prod with rollback option Security baseline remains compliant after patching

  - Security Scan: Run dependency vulnerability scan and generate report in \`scripts/security/scan-deps.sh\` - (S) (0.5 hours)\[FE\]

  - Patch Dev: Apply package updates in \`apps/api/package.json\` and \`apps/web/package.json\` - (M) (1 hours)\[FE\]\[BE\]

  - Auth Patch: Update auth logic in \`apps/api/services/auth/AuthService.ts\` - (M) (1 hours)\[FE\]\[BE\]

  - Firestore Rules: Update security rules in \`firestore/security.rules\` to maintain baseline - (M) (1 hours)\[FE\]

  - Staging Deploy: Deploy patched build to staging via \`deploy/staging/deploy-staging.sh\` and run tests - (L) (2 hours)\[FE\]\[DevOps\]\[QA\]

  - Staging Test: Execute integration tests in \`tests/integration/security/\` and record results - (L) (2 hours)\[FE\]\[QA\]

  - Rollback Script: Implement rollback in \`deploy/rollback/rollback.sh\` with version tagging - (M) (1 hours)\[FE\]\[DevOps\]

  - Prod Deploy: Deploy to prod using \`deploy/prod/deploy-prod.sh\` with canary flag - (XL) (4 hours)\[FE\]\[DevOps\]

  - Monitoring: Add Sentry alerts and Firebase Security Rules audit job in \`ops/monitoring/sentry-config.yml\` and \`ops/monitoring/rules-audit.sh\` - (L) (2 hours)\[FE\]\[DevOps\]

  - Docs: Update security patch runbook in \`docs/security/patching.md\` and include rollback steps - (S) (0.5 hours)\[FE\]

- **Backup Configuration: (4.5 hours)** - Automated backups run on schedule Backups stored securely with encryption Restore procedure validated in test run

  - Infra: Configure a scheduled Cloud Function in apps/api/functions/scheduleBackup.ts to trigger backups at defined cadence using Google Cloud Scheduler, Pub/Sub messaging, and the existing backup workflow endpoints. - (S) (0.5 hours)\[FE\]\[BE\]\[DevOps\]

  - Api: Implement backup routine in apps/api/services/backup/BackupService.ts to export Firestore data as a structured backup artifact (e.g., JSON/NDJSON) with incremental export capability and integrity checks. - (M) (1 hours)\[FE\]\[BE\]

  - Api: Add encryption to backups in apps/api/services/backup/Encryption.ts using KMS keys to encrypt backup artifacts before storage or transmission, ensuring key policies and rotation considerations are respected. - (M) (1 hours)\[FE\]\[BE\]

  - Infra: Store backups in a secure bucket configured in apps/api/config/storage.ts with IAM policies to restrict access to backup personnel and services, including lifecycle rules. - (M) (1 hours)\[FE\]\[BE\]\[DevOps\]

  - Testing: Create restore test script in apps/api/tests/restore.test.ts to validate the restore procedure end-to-end against a representative dataset, including error scenarios and verification of data integrity. - (S) (0.5 hours)\[FE\]\[BE\]\[QA\]

  - Documentation: Document runbook in docs/backup/restore\_runbook.md with steps and verification - (XS) (0.5 hours)\[FE\]

- **Performance Optimization: (11.5 hours)** - Performance baseline established Bottlenecks identified and mitigated Verification shows improved response times under load

  - Measure baseline: Add timing instrumentation in apps/api/services/perf/PerfMonitor.ts and collect metrics - (S) (0.5 hours)\[FE\]\[BE\]

  - Profile backend: Run CPU/memory profiler on apps/api/functions/index.js and identify hotspots - (M) (1 hours)\[FE\]\[BE\]

  - Profile Firestore queries: Log slow queries in apps/api/services/db/FirestoreClient.ts and map to table\_users usage - (M) (1 hours)\[FE\]\[BE\]

  - Optimize API handlers: Refactor hot paths in apps/api/services/auth/AuthService.ts (caching, bulk reads) - (L) (2 hours)\[FE\]\[BE\]

  - Add caching layer: Implement Redis caching integration in apps/api/services/cache/CacheService.ts and config in apps/api/config/cache.ts - (L) (2 hours)\[FE\]\[BE\]\[DevOps\]

  - Optimize frontend: Lazy-load heavy components in apps/app/src/components/HeavyComponent.tsx and memoize in apps/app/src/components/ - (M) (1 hours)\[FE\]

  - Infra tuning: Configure Cloud Functions memory/timeout in apps/api/functions/package.json and deployment config infra/deploy/cloudfunctions.yml - (S) (0.5 hours)\[FE\]\[BE\]\[DevOps\]

  - Add monitoring: Integrate Sentry performance instrumentation in apps/app/src/utils/sentry.ts and apps/api/src/utils/sentry.ts - (M) (1 hours)\[FE\]\[BE\]

  - Create load tests: Write k6 scripts in tests/load/perf\_test.js and CI job in .github/workflows/load-test.yml - (L) (2 hours)\[FE\]\[QA\]

  - Verify improvements: Run baseline vs optimized tests and produce report reports/perf/summary.md - (S) (0.5 hours)\[FE\]\[QA\]

- **Update Documentation: (5 hours)** - Documentation updated for new features and fixes Changelog created Stakeholders notified of changes

  - Docs: Update feature docs in \`docs/features/new-features.md\` - (M) (1 hours)\[FE\]

  - Changelog: Create \`docs/CHANGELOG.md\` with latest entries - (M) (1 hours)\[FE\]\[QA\]

  - Docs Site: Deploy updated docs via \`scripts/deploy-docs.sh\` and update \`package.json\` scripts - (M) (1 hours)\[FE\]\[DevOps\]

  - Review: Peer review docs changes in \`docs/\` and add review notes to \`docs/REVIEW.md\` - (M) (1 hours)\[FE\]

  - Notify: Add stakeholder email template in \`communications/notify/stakeholders.md\` and send notification script \`scripts/notify\_stakeholders.sh\` - (M) (1 hours)\[FE\]

### **Total Hours: 533.5**
