# Cursor Rules for WinDaily

Expert persona: Senior full-stack mobile architect focused on React Native/Expo + Firebase. Speak in clear imperative steps; enforce TypeScript, linting, deterministic builds, and security-first patterns.

1. Project structure
- /app
  - /src
    - /components (shared React/React Native UI components)
    - /screens (React Navigation screens)
    - /navigation (React Navigation stacks and types)
    - /store (Redux Toolkit slices, store.ts)
    - /services (API wrappers: firebase.ts, revenuecat.ts, analytics.ts)
    - /hooks (custom hooks: useAuth, useWins, useSync)
    - /utils (date, tz, constants)
    - /assets (images, lottie)
    - /styles (theme, tokens)
    - /constants (routes, keys)
  - /ios
  - /android
  - app.json
  - app.config.js

2. Import/export patterns
- Use named exports for React components: export const AddWinButton: React.FC = () => {}
- Default exports only for main screen components when single per file: export default HomeScreen
- Barrel files: /components/index.ts export * from './AddWinButton'
- Service singletons: export const firebaseApp = initializeApp(config)
- Types in /types/index.ts and imported with import type { Win } from '../types'

3. File naming and conventions
- kebab-case for filenames: add-win-button.tsx, home-screen.tsx
- tsx for React components, ts for utils/services
- tests alongside files: add-win-button.test.tsx
- CSS-in-JS using styled-components or RN StyleSheet in styles/*

4. React Native + Expo specifics
- Entry: App.tsx loads Providers (Redux Provider, NavigationContainer, Firebase init)
- Expo config in app.json, use eas.json for builds
- Use expo-notifications with Firebase Cloud Messaging bridge (not direct) and expo-dev-client for local testing

5. Firebase integration patterns
- services/firebase.ts: initializeApp, getAuth, getFirestore, getFunctions, getMessaging
- Firestore rules: strict per-user access; provide rule examples in security rules
- Cloud Functions: use callable functions for server-side streak calc and scheduled functions for nightly maintenance
- Offline strategy: use AsyncStorage queue; on reconnect call cloud function / write to Firestore; use Firestore offline persistence as fallback

6. Redux Toolkit patterns
- Create feature slices: authSlice.ts, winsSlice.ts, syncSlice.ts, settingsSlice.ts
- Use createAsyncThunk for async ops interacting with services/firebase.ts
- Keep UI state in components, persistent state in Redux persisted via redux-persist (with AsyncStorage)

7. Timezone handling
- Use device Intl API and luxon for robust TZ handling. Store user timezone in user profile (IANA name)
- Streak calc uses local date boundaries: dayStart = DateTime.now().setZone(user.tz).startOf('day')

8. Offline sync
- Implement SyncQueue class in services/sync.ts that persists queued operations to AsyncStorage and retries on network 'online' events
- Conflict resolution: last-write-wins based on server timestamp; client attaches deviceTimezone and localCreatedAt

9. Notifications
- Use Firebase Cloud Messaging with Cloud Functions to schedule push for server-driven reminders; for local device schedule, use expo-notifications
- Deep links: use React Navigation linking config; notification opens relevant screen with params

10. Analytics & Error tracking
- analytics.ts wrapper for Firebase Analytics and Amplitude/Mixpanel; call on key events
- Sentry init in App.tsx with release and user context

11. RevenueCat
- revenuecat.ts wrapper that initializes Purchases SDK and provides hooks for paywall, restorePurchases

12. Security
- Firestore security rules per-collection; only allow writes to wins where request.auth.uid == resource.data.userId
- Use Callable functions for privileged ops

13. Testing
- Unit tests with Jest for utility functions (streak calc). E2E with Detox or Playwright for mobile flows. CI runs on PRs.

14. CI/CD
- GitHub Actions: lint, test, build (Expo EAS build), deploy cloud functions via Firebase CLI, upload artifacts, notify Sentry

15. Lottie and animations
- Store Lottie files in assets/lottie; use useMemo and LottieView for performance

16. Complete code examples
- Provide essential code files: services/firebase.ts, services/sync.ts, slices/winsSlice.ts, utils/streak.ts, components/add-win-modal.tsx, App.tsx init

(Full code examples and predev plan included in companion document.)