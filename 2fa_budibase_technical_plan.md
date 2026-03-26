# PHASE 1: Backend - 2FA Setup Flow

## 1.1 Redis Database Setup
Add two new Redis databases for 2FA setup operations (sessions and email codes).

**Changes:**
- Add `TWOFA_SETUP` and `TWOFA_EMAIL_CODES` enums to Databases enum
- Create client getters for both databases and export them

**Files:**
- `packages/backend-core/src/redis/utils.ts`
- `packages/backend-core/src/redis/init.ts`

---

## 1.2 Database Schema
Add 2FA configuration field to user model to track enabled status and method.

**Changes:**
- Add `twoFactor?: { enabled: boolean, method: string }` to User interface

**Files:**
- `packages/types/src/documents/global/user.ts`

---

## 1.3 2FA Core Module & Methods
Create the core 2FA infrastructure with centralized constants, session management, data persistence, and email method implementation.

**Changes:**
- Create constants file with `TWO_FA_TTL_SECONDS = 300` (shared across all 2FA operations)
- Create setupSessions module to manage session lifecycle (create, retrieve, delete, track attempts)
- Create persistence module to update user's twoFactor config in database
- Create email method with initiateSetup and verifySetup functions
- Create email codes module to generate, store, retrieve, and delete verification codes

**Files:**
- `packages/backend-core/src/auth/2fa/constants.ts` (NEW)
- `packages/backend-core/src/auth/2fa/index.ts` (NEW - orchestrator)
- `packages/backend-core/src/auth/2fa/setupSessions.ts` (NEW)
- `packages/backend-core/src/auth/2fa/persistence.ts` (NEW)
- `packages/backend-core/src/auth/2fa/methods/email/index.ts` (NEW)
- `packages/backend-core/src/auth/2fa/methods/email/codes.ts` (NEW)

---

## 1.4 API Endpoints
Add two endpoints to allow users to initiate and verify 2FA setup.

**Changes:**
- Add POST `/api/auth/2fa/setup/initiate` route (validate method parameter)
- Add POST `/api/auth/2fa/setup/verify` route (validate setupToken and code parameters)
- Create controllers that call the 2FA orchestrator
- Add request/response types

**Files:**
- `packages/server/src/api/routes/auth.ts`
- `packages/server/src/api/controllers/auth.ts`
- `packages/types/src/sdk/auth.ts`

---

## 1.5 Critical Notes
- **Explicit cleanup required**: Delete email codes on success, brute force, and idempotency returns. TTL is fallback only.
- **Session existence check**: Validate session exists immediately after retrieval (`if (!session) throw error`)
- **Centralized TTL**: Both sessions and codes must use `TWO_FA_TTL_SECONDS` constant

---

# PHASE 2: Frontend - 2FA Setup Flow

## 2.1 API Client Layer
Add methods to call the new backend endpoints.

**Changes:**
- Create `initiate2FASetup(method)` and `verify2FASetup(setupToken, code)` functions
- Handle API calls and error responses

**Files:**
- `packages/frontend-core/src/api/auth.ts`

---

## 2.2 State Management
Store setup flow state in memory during the process.

**Changes:**
- Add setupToken state to auth store
- Add setup metadata (masked email) to auth store
- Add error states for setup flow

**Files:**
- `packages/builder/src/stores/portal/auth.ts`

---

## 2.3 UI Components
Create components for the 2FA setup flow.

**Changes:**
- Create Enable2FAModal component (method selection)
- Create SetupFlow component (multi-step flow coordinator)
- Create EmailSetupForm component (code entry form with timer)

**Files:**
- `packages/builder/src/components/2FA/` (NEW directory)
- Individual component files within above directory

---

## 2.4 Integration
Add 2FA setup UI to user settings.

**Changes:**
- Add "Enable 2FA" button in account settings
- Show current 2FA status
- Trigger Enable2FAModal on button click

**Files:**
- `packages/builder/src/settings/pages/profile.svelte`

---

# PHASE 3: Backend - Login Flow with 2FA

## 3.1 Redis Database Setup
Add a new Redis database for 2FA verification during login (separate from setup).

**Changes:**
- Add `TWOFA_LOGIN_VERIFICATION` enum to Databases enum
- Create client getter and export it

**Files:**
- `packages/backend-core/src/redis/utils.ts`
- `packages/backend-core/src/redis/init.ts`

---

## 3.2 2FA Verification Module & Methods
Create session management and email method for login verification flow.

**Changes:**
- Create verificationSessions module (mirrors setupSessions but for login flow)
- Extend email method with initiateLogin and verifyLogin functions
- Email codes module already supports both setup and verification (by token)

**Files:**
- `packages/backend-core/src/auth/2fa/verificationSessions.ts` (NEW)
- `packages/backend-core/src/auth/2fa/methods/email/index.ts` (extend)
- `packages/backend-core/src/auth/2fa/methods/email/codes.ts` (already supports both)

---

## 3.3 API Endpoints
Update login endpoint and create new verification endpoint.

**Changes:**
- Modify POST `/api/global/auth/:tenantId/login` to check if user has 2FA enabled
  - If no 2FA: create session and return as before
  - If 2FA enabled: return verificationToken instead of session
- Create POST `/api/global/auth/:tenantId/verify-otp` endpoint for 2FA code verification
- Create response types for 2FA-enabled login

**Files:**
- `packages/worker/src/api/routes/global/auth.ts`
- `packages/worker/src/api/controllers/global/auth.ts`
- `packages/types/src/api/web/auth.ts`

---

## 3.4 Critical Notes
- **Explicit cleanup required**: Delete email codes on success, brute force, and idempotency returns. TTL is fallback only.
- **Session existence check**: Validate session exists immediately after retrieval (`if (!session) throw error`)
- **Centralized TTL**: Both sessions and codes must use `TWO_FA_TTL_SECONDS` constant

---

# PHASE 4: Frontend - Login Flow with 2FA

## 4.1 API Client Layer
Add methods to verify 2FA during login.

**Changes:**
- Extend login call to handle 2FA response (requires2FA flag)
- Create `verify2FALogin(verificationToken, code)` function for code verification
- Handle 2FA-specific errors (max attempts, expired token)

**Files:**
- `packages/frontend-core/src/api/auth.ts`

---

## 4.2 State Management
Store verification flow state during login 2FA process.

**Changes:**
- Add verificationToken to auth store (memory only, cleared on page refresh)
- Add 2FA requirement flag to login response type
- Add verification error states

**Files:**
- `packages/builder/src/stores/portal/auth.ts`
- `packages/types/src/api/web/auth.ts`

---

## 4.3 UI Components & Pages
Create verification form and page for 2FA during login.

**Changes:**
- Create EmailVerifyForm component (code entry form with timer)
- Create verify-otp page (displays form, handles submission)
- Update login.svelte to redirect to verify-otp when 2FA is required

**Files:**
- `packages/builder/src/components/2FA/EmailVerifyForm.svelte` (NEW)
- `packages/builder/src/pages/builder/auth/verify-otp.svelte` (NEW)
- `packages/builder/src/pages/builder/auth/login.svelte` (update)

---

## 4.4 Type Definitions
Add types for 2FA-enabled login responses.

**Changes:**
- Add `requires2FA` flag to login response
- Add `method` and `verificationToken` to 2FA response
- Add error types for 2FA verification

**Files:**
- `packages/types/src/api/web/auth.ts`

---
