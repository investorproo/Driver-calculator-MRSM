# Trucker English Pro — Project Blueprint

This document translates the provided high-level specification into an actionable product and engineering plan.

## 1. Product Overview
- **Platforms**: iOS 14+, Android 7+ (React Native 0.72+).
- **Audience**: U.S.-based truck drivers whose native language is not English.
- **Goal**: Help drivers master professional English terminology, scenarios, and compliance language.
- **Business KPIs**: 40% 30-day retention, 60% DAU/MAU, 70% topic completion, ≥10 min session duration, ≥4.5★ app rating.

## 2. Core Learning Pillars
| Module | Content | Key Requirements |
| --- | --- | --- |
| Road Signs | 150+ U.S. DOT signs w/ SVG, names, descriptions, audio | Categorize (warning, regulatory, info, temporary); offline availability |
| Truck Parts | 200+ terms, optional 3D model | Category tagging, image support, audio, interactive hotspots |
| Professional Phrases | 300+ scenario-based phrases | Cover police stops, weigh stations, dispatch, emergencies, fueling, loading, paperwork |

### Learning Modes
1. **Study**: Swipeable cards, flip animations, audio autoplay, favorites, spaced repetition queue.
2. **Test**: Mixed question types (MCQ, image-to-text, audio recognition, drag & drop, fill in the blank, speech eval).
3. **Practice**: Branching dialogues, pronunciation scoring, mini-games.

## 3. Progression & Motivation System
- Mastery stars (0-5) per item, streak tracking, time-on-task, per-topic completion.
- Achievements, daily goals, optional leaderboards, certificates.
- Adaptive learning via spaced repetition and difficulty adjustments.

## 4. Technical Architecture
### 4.1 Frontend
- **React Native (TypeScript)** with React Navigation 6, Redux Toolkit + RTK Query.
- UI: Custom components + React Native Elements, Reanimated 3 + Lottie, SVG support, FastImage, i18n-js.
- Storage: SQLite (curriculum/progress), AsyncStorage (settings), react-native-fs (media cache).
- Audio: `react-native-sound` + `react-native-audio-recorder`, TTS via `react-native-tts`.
- Observability: Firebase Analytics, Sentry.
- Dark/light theme, Material Design 3 adaptation, accessibility (48dp hit targets, dynamic font sizes).

### 4.2 Backend (Phase 1 scope)
- Primary: Firebase (Auth, Firestore, Storage). Alternative: Supabase/AWS Amplify.
- Authentication: Anonymous + email/password, optional phone; secure token storage.
- Firestore structure aligning with SQL schema (topics, items, translations, user_progress, test_results).
- Cloud Functions for spaced repetition scheduling, content updates, analytics aggregation.
- Offline-first strategy: ship seed data bundle, sync differentials when online.

### 4.3 Data & Content Pipeline
- Curriculum stored as structured JSON → seeded into SQLite at install.
- Media (SVG, audio MP3 128kbps) delivered via CDN; prefetch bundles for offline use.
- Localization: 7 UI languages (EN, RU, ES, HI, UZ, UK, KK); future RTL readiness.
- Authoring tools: internal CMS or Google Sheets + ETL script to Firestore/Storage.

### 4.4 Security & Compliance
- HTTPS + certificate pinning, local data encryption (SQLite/AsyncStorage).
- Input validation, secure auth flows, obfuscation, crash monitoring.
- GDPR/CCPA consideration for analytics and personal data.

## 5. UX Flow Summary
1. **Splash** → animation, update check.
2. **Onboarding** → language, level, daily goal selection.
3. **Dashboard** → greeting, topic cards w/ progress, quick resume, stats, quote.
4. **Topic Detail** → overview, stats, Study/Test/Practice actions, achievements.
5. **Study** → card carousel w/ audio controls, favorites toggle, progress bar.
6. **Test** → question prompts, timer, answer feedback, skip, accessibility hints.
7. **Results** → score, time, mistake review, recommendations, share.
8. **Profile** → avatar, mastery graphs, streaks, achievements, history.
9. **Settings** → language, theme, font size, audio autoplay, notifications, media quality, cache management, about.

## 6. Roadmap & Milestones
1. **MVP (12 weeks)**
   - Core curriculum ingestion (Road Signs, Truck Parts, Phrases).
   - Study & Test modes (MCQ, image/name, audio → text).
   - Progress tracking (mastery, streaks, topic completion).
   - Offline-first data model + sync.
   - Localization (EN + 2 priority languages).

2. **V1.0 Enhancements (8 weeks)**
   - Practice mode with branching dialogues & pronunciation scoring.
   - Achievements, daily goals, certificates, analytics dashboards.
   - Full 7-language UI rollout.

3. **Phase 2 (future)**
   - AR sign recognition, voice assistant, mini-games, social features, ELD integration, offline maps overlay, AI tutor.

## 7. Testing Strategy
- **Unit/Integration**: ≥70% coverage across Redux slices, hooks, services.
- **E2E**: Detox/Appium flows (onboarding, study, test, sync).
- **Performance**: React Native profiler, offline cache stress tests.
- **Localization QA**: snapshot tests per language, dynamic text length validation.

## 8. Open Questions & Risks
- Final decision on 3D truck model vendor/tooling.
- Speech recognition accuracy for non-native accents; evaluate Google vs Azure vs Deepgram.
- Content production pipeline timeline (audio recording, translations).
- Licensing requirements for DOT sign imagery.
- Monetization model (freemium, subscriptions) and its impact on premium flag in topics table.

## 9. Next Steps
1. Confirm backend provider (Firebase vs Supabase).
2. Define content authoring workflow and responsibilities.
3. Draft component library and design system specs.
4. Set up CI/CD (GitHub Actions) with automated testing & linting.
5. Produce technical spikes for audio playback/recording and offline synchronization.

---
Document owner: Product & Engineering Team
Last updated: 2024-XX-XX
