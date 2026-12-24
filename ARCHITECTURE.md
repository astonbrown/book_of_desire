# ARCHITECTURE.md - Buch der Begierde Project Architecture

## 0. Binding Principles (Master Prompt V5.7)
This document establishes the **binding and final** architecture decisions for the application. All subsequent development, data modeling, and security implementations must adhere to the decisions documented here.

**Core Philosophy:** Static Frontend + Centralized, Secured Backend API Layer.
**Key Constraint:** Security must be paramount. Privileged keys (`service_role`) are strictly forbidden in the Frontend.

## 1. Authentication and Session Management (Section 2.1)
The application requires a binding decision on its identity and session management strategy. Only one option is permitted.

### ➡️ Option A: Supabase Auth (Recommended for faster initial security setup)
*   **Mechanism:** Utilize Supabase's built-in authentication flow.
*   **Identity Check:** Server-side identity verification relying on Supabase JWTs.
*   **Authorization:** Controlled entirely by Row-Level Security (RLS) policies within PostgreSQL.
*   **Token Lifecycle:** Token validation, revocation, and lifetime management must be strictly controlled and reflected in the data models (`sessions`, `readers`). Token rotation and limiting must align with security requirements.
*   **Pros:** Faster secure setup; leverages robust cloud infrastructure.
*   **Cons:** Dependency on Supabase ecosystem; requires deep RLS expertise.

### ➡️ Option B: Custom Server-Side Session Management
*   **Mechanism:** Implement a dedicated, secured HTTP/API layer (potentially Edge Functions/RPCs) with custom cookie handling.
*   **Identity Check:** Server reads and validates a secure session ID stored in a `HttpOnly` cookie.
*   **Session Flow:** Custom logic for session creation, renewal, and revocation, managed via the `sessions` model.
*   **Cookie Security:** Cookies must enforce `HttpOnly`, `SameSite=Lax`, and `Secure` (under HTTPS). Server must validate Origin for all write endpoints.
*   **Pros:** Full control over implementation details and dependency stack.
*   **Cons:** Significantly more complex to build and test securely from scratch; requires robust custom anti-CSRF and rate-limiting logic.

## 2. Data Flow and Integrity
*   **Frontend Responsibility:** Purely presentation, input, navigation, user feedback.
*   **Backend Responsibility:** All security-critical functions (Session, Authorization, Code verification, Redaction, Counters, Progress save).
*   **Database:** PostgreSQL. All critical business logic must be enforced via Constraints, Indexes, and secure `SECURITY DEFINER` RPC functions.

## 3. Deployment Modes (Section 0.2)
*   **Full Mode:** Use real Supabase/GitHub credentials. Migrations run, Edge Functions/RPCs deployed, E2E tests run, pushes made.
*   **Local Mode:** Use a local Supabase Dev environment. Identical migrations/constraints/RLS applied. Local commits and `BLOCKED_ITEMS.md` documentation for missing remote credentials. The core business logic must remain identical between the two modes.

## 🔒 **REQUIRED DECISION:**
Before proceeding to Phase 2 (Git Setup), a **binding decision** must be made for Section 1. Please confirm which architecture (**Option A** or **Option B**) the project will adopt.