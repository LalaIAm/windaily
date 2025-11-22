# Pre.dev Master Plan for WinDaily

## 1. Setup & Configuration

- [ ] Initialize React project
  - [ ] Create repo: git init win-daily && git remote add origin <repo-url>
  - [ ] Setup .gitignore, CODEOWNERS
  - [ ] Create main branches: main, develop
  - [ ] Depends on: None
- [ ] Configure React Native
  - [ ] npx create-expo-app win-daily --template blank
  - [ ] Commit initial scaffold
  - [ ] Depends on: Initialize React project
- [ ] Setup Expo components
  - [ ] Install expo modules: expo install expo-notifications expo-constants expo-secure-store
  - [ ] Configure app.json and eas.json
  - [ ] Depends on: Configure React Native

## 2. Project setup (Milestone 1)

- [ ] **SETUP**
  - [ ] Create required directories (/app/src/{components,screens,services,store,assets,styles})
  - [ ] Add TypeScript: touch tsconfig.json and configure
  - [ ] Install dependencies: yarn add react react-native expo react-navigation redux-toolkit @reduxjs/toolkit react-redux firebase @react-native-async-storage/async-storage luxon lottie-react-native revenuecat-react-native sentry-expo
  - [ ] Depends on: Setup & Configuration
- [ ] **IMPLEMENTATION**
  - [ ] services/firebase.ts: initialize Firebase auth, firestore, functions, messaging (exact file path /app/src/services/firebase.ts)
  - [ ] store/store.ts: configure Redux store with slices and redux-persist using AsyncStorage (/app/src/store/store.ts)
  - [ ] App.tsx: initialize Sentry, Analytics, NavigationContainer, Providers (/app/App.tsx)
  - [ ] Configure ESLint and Prettier (.eslintrc.js, .prettierrc)
  - [ ] Depends on: Create required directories
- [ ] **QUALITY GATES**
  - [ ] ✅ Tests passing (unit)
  - [ ] ✅ Code review completed

## 3. User onboarding and authentication (Milestone 2)

- [ ] **SETUP**
  - [ ] Create /app/src/screens/{OnboardingScreen1.tsx,OnboardingScreen2.tsx,OnboardingScreen3.tsx,LoginScreen.tsx,RegisterScreen.tsx}
  - [ ] Configure Firebase Auth in /app/src/services/firebase.ts
  - [ ] Configure OAuth clients: Google and Apple (Apple keys in Apple Developer)
  - [ ] Depends on: Project setup
- [ ] **IMPLEMENTATION**
  - [ ] Implement Email/password signup using firebase.auth().createUserWithEmailAndPassword in /app/src/services/auth.ts
  - [ ] Implement Google Sign-In via expo-auth-session and Firebase credential exchange (/app/src/services/google-auth.ts)
  - [ ] Implement Apple Sign-In for iOS using expo-apple-authentication and Firebase exchange (/app/src/services/apple-auth.ts)
  - [ ] Onboarding flow: interactive "Log your first win" demo (file /app/src/screens/OnboardingDemo.tsx)
  - [ ] Push permission flow: implement expo-notifications prompt and register token in /app/src/services/notifications.ts
  - [ ] Session persistence and redirect to Home on success (/app/src/navigation/index.tsx)
  - [ ] Depends on: Configure Firebase Auth
- [ ] **QUALITY GATES**
  - [ ] ✅ Auth E2E tests passing (CI)
  - [ ] ✅ UX review completed

## 4. Core win logging and offline resilience (Milestone 3)

- [ ] **SETUP**
  - [ ] Create wins model and types (/app/src/types/win.ts)
  - [ ] Firestore collections initialization script (/functions/initFirestore.js)
  - [ ] Configure Firestore indexes in firestore.indexes.json
  - [ ] Depends on: Project setup, User onboarding and authentication
- [ ] **IMPLEMENTATION**
  - [ ] /app/src/components/AddWinModal.tsx: modal UI with textarea (280 char limit), emoji support, category selector, character counter
  - [ ] /app/src/services/sync.ts: SyncQueue class persisting queue to AsyncStorage and exposing enqueue/dequeue methods
  - [ ] /app/src/store/winsSlice.ts: Redux slice with optimistic updates and pending state handling
  - [ ] /app/src/services/firestore-wins.ts: API wrapper to create/update/delete wins in Firestore with timestamps and timezone fields
  - [ ] Offline tests: simulate airplane mode and verify queue persistence and sync within <5s after reconnect
  - [ ] Conflict resolution: last-write-wins by server timestamp and client localCreatedAt
  - [ ] Depends on: Setup wins model, Auth
- [ ] **QUALITY GATES**
  - [ ] ✅ Integration tests for offline queue and sync
  - [ ] ✅ Manual QA signoffs for UX

## 5. Streaks and reminders (Milestone 4)

- [ ] **SETUP**
  - [ ] Add luxon dependency: yarn add luxon
  - [ ] Create /app/src/utils/streak.ts with timezone-aware utilities
  - [ ] Cloud Functions folder /functions/src/streaks.ts with callable functions and scheduled jobs
  - [ ] Depends on: Core win logging
- [ ] **IMPLEMENTATION**
  - [ ] Implement streak calculation util using luxon: compute currentDay in user.tz and check wins by date
  - [ ] Cloud Function onWinCreate trigger to recalc streak and send milestone/reminder via FCM
  - [ ] Implement local 'streak at risk' scheduling using expo-notifications at 20:00 local time
  - [ ] UI components: /app/src/components/StreakCounter.tsx and StreakBanner.tsx
  - [ ] Implement 'streak freeze' plumbing in user profile schema (streakFreezesRemaining) and UI /app/src/screens/ProfileScreen.tsx
  - [ ] Depends on: Core win logging, User onboarding
- [ ] **QUALITY GATES**
  - [ ] ✅ Unit tests for streak logic including DST and timezone edge cases
  - [ ] ✅ Notification delivery rate monitored in staging

## 6. Monetization foundation (Milestone 5)

- [ ] **SETUP**
  - [ ] Integrate RevenueCat SDK in /app/src/services/revenuecat.ts
  - [ ] Set up products in App Store Connect and Google Play Console
  - [ ] Configure Remote Config toggles for paywall experiments
  - [ ] Depends on: Project setup
- [ ] **IMPLEMENTATION**
  - [ ] Create Paywall screen /app/src/screens/PaywallScreen.tsx and upgrade CTA components
  - [ ] Implement purchase flow and restore purchases via revenuecat.ts
  - [ ] Enforce free-tier 3 wins/day limit in winsSlice.ts and prompt paywall on 4th attempt
  - [ ] Depends on: Core win logging
- [ ] **QUALITY GATES**
  - [ ] ✅ Purchase flow tests (sandbox)
  - [ ] ✅ Billing reconciliation monitoring

## 7. Social & accountability features (Milestone 6)

- [ ] **SETUP**
  - [ ] Database collections for partnerships (/app/src/services/partnerships.ts)
  - [ ] Cloud Functions for invite links and partner feed updates
  - [ ] Depends on: Project setup, Monetization foundation
- [ ] **IMPLEMENTATION**
  - [ ] Partner hub screen /app/src/screens/PartnersScreen.tsx with invite flow
  - [ ] Partner feed API and UI (/app/src/components/PartnerFeed.tsx)
  - [ ] Nudge notifications via FCM Cloud Functions
  - [ ] Depends on: Core win logging, Streaks
- [ ] **QUALITY GATES**
  - [ ] ✅ Privacy audit for partner visibility levels
  - [ ] ✅ Load tests for partner feed

## 8. Roadmap and hiring (Milestone 7)

- [ ] **SETUP**
  - [ ] Convert user stories into SOW milestones in repo /docs/sow.md
  - [ ] Configure Request Developer Proposals job (private invites) on hiring platform
  - [ ] Depends on: Project setup
- [ ] **IMPLEMENTATION**
  - [ ] Publish SOW with hours and cost estimates (276h, $19,320) for Phase 1
  - [ ] Invite vetted devs with requirements: Senior React Native, Firebase, TypeScript, offline-first experience, availability to start in 2 weeks
  - [ ] Schedule interview slots and onboarding checklist (/docs/onboarding.md)
  - [ ] Depends on: Convert user stories
- [ ] **QUALITY GATES**
  - [ ] ✅ Candidate shortlist and interview evaluations
  - [ ] ✅ Onboarding readiness checklist

## 9. QA, deployment & monitoring (Milestone 8)

- [ ] **SETUP**
  - [ ] Configure GitHub Actions CI workflow .github/workflows/ci.yml (lint, test, build)
  - [ ] Configure Firebase project staging and prod environments
  - [ ] Setup Sentry and performance dashboards
  - [ ] Depends on: Project setup
- [ ] **IMPLEMENTATION**
  - [ ] Implement E2E tests with Detox or Playwright in /e2e
  - [ ] Create release pipeline to EAS and TestFlight/PlayStore internal testing
  - [ ] Monitoring: uptime checks, Sentry alerts, analytics dashboards
  - [ ] Depends on: All feature milestones
- [ ] **QUALITY GATES**
  - [ ] ✅ All tests passing in CI
  - [ ] ✅ Staging signoff for beta

## 10. Launch & post-launch (Milestone 9)

- [ ] **SETUP**
  - [ ] Prepare App Store and Play Store assets in /marketing
  - [ ] Configure release notes and rollout plan
  - [ ] Depends on: QA, deployment & monitoring
- [ ] **IMPLEMENTATION**
  - [ ] Staged rollout to beta cohort, monitor metrics (DAU, MRR, conversion)
  - [ ] Post-launch bug fixes and churn analysis
  - [ ] Depends on: QA signoff
- [ ] **QUALITY GATES**
  - [ ] ✅ KPI targets reviewed weekly for first 8 weeks
  - [ ] ✅ Customer support channel active

## Critical Success Factors

- Use ALL tech stack technologies explicitly: React, React Native, Expo, Firebase Auth/Firestore/Cloud Functions/Cloud Messaging/Analytics/Remote Config/Security Rules, RevenueCat, Sentry, Lottie, React Navigation, Redux Toolkit, AsyncStorage, luxon for TZ handling.
- Actionable todos with exact file paths: multiple tasks reference files in /app/src and /functions/src.
- Dependency chains included (Depends on: ...)
- Quality gates with checkboxes for each milestone
- Step-by-step commands: yarn install, npx create-expo-app, firebase deploy --only functions

## Developer notes

- Use TypeScript strict mode. Enforce commit hooks with husky: pre-commit lint and test. CI runs EAS build on release branch. Use feature flags via Remote Config for staged rollouts.
