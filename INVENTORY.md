# INVENTORY.md - Buch der Begierde Project Inventory

## Project Goal
Complete, full rebuild (0 to 100) of the "Buch der Begierde" web application. The result must be a clean, secure, database-driven, and modular web application, including all 7 user pages and their components. The rebuild must strictly adhere to the **Grünflächen-Grundsatz** (no legacy code/logic preservation) and the **Ehrlichkeitsklausel** (no simulated/faked results).

## Core Components & Requirements
*   **User Flow:** 7 defined pages (Siegel $\to$ Intro $\to$ Access Code $\to$ Mood Selection $\to$ Story Reader $\to$ Farewell $\to$ Submission).
*   **Data Persistence:** Permanent progress saving, strictly separated from user sessions.
*   **Security:** High-level security mandate (e.g., HttpOnly cookies, restricted access, strong token management).
*   **Story Mechanics:** Deterministic variant assignment (exactly 6 mood concepts required), rate limiting for access codes, 3-story unlock/reward system.
*   **Submission:** Protected editorial review, time-stamped consent logging, idempotent reward system.
*   **Literary Data:** Literary source material must be stored as raw material and remain unchanged.

## Database Models (The 19 Logical Models)
The system requires 19 core models to enforce data integrity and function logic:
1.  `readers` (Reader Identity)
2.  `sessions` (Transient Session Data)
3.  `stories` (Story Metadata)
4.  `story_variants` (Specific Narrative Versions)
5.  `story_sections` (Raw Literary Content Source)
6.  `access_codes` (Code Generation)
7.  `code_redemptions` (Successful Redemption Logging)
8.  `code_attempts` (Failed Redemption/Rate Limiting)
9.  `reader_story_access` (User's Stories/Permissions)
10. `mood_words` (Vocabulary List)
11. `selection_rules` (Mood Selection Logic: `exact_set`, `contains_all`, `priority`)
12. `mood_selections` (User's Chosen Moods for a Story)
13. `reading_progress` (Reader's current position in a Story)
14. `audio_variants` (Audio/MP3 link per Variant)
15. `submissions` (User-Submitted Stories & Consent)
16. `unlocks` (System-triggered access grants/rewards)
17. `editorial_reviews` (Administrative review queue)
18. `technical_events` (System logging for Auditing)
19. `recovery_tokens` (Secure Access Recovery)

## Key Functional Processes to Implement
*   **Access Code Redemption:** Atomic transaction, rate-limited (5 attempts/session), checks validity, limits, and logs securely.
*   **Mood Selection:** Must enforce an exact set of 6 terms based on `selection_rules`, sorted by priority.
*   **Session Management:** Sliding expiration (30 days inactivity), absolute maximum lifespan (90 days), secure, hashed tokens.
*   **Progress Tracking:** `reading_progress` must be decoupled from the active `sessions` record.

## Dependencies
*   **Next Steps:** Finalize the architectural decision on the Authentication/Session layer in `ARCHITECTURE.md`.
