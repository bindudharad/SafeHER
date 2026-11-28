# External Emergency SMS Integration Report (Blocker 3)

## 1. Architecture & Components
- **Provider Layer:** [sms_service.py](file:///C:/Projects/SafeHER/VSB/SafeHER/backend/safety/sms_service.py)
  - `BaseSmsProvider`, `TwilioSmsProvider` (`twilio==9.13.0`), `UnconfiguredSmsProvider`.
  - E.164 normalization (`normalize_e164`), phone masking (`mask_phone`) for logs, and `TwilioRestException` / HTTP 429 rate-limit / timeout handling.
  - `map_twilio_status()` strictly preserves `queued`, `processing`, `sent`, `delivered`, `failed` — never marks a queued or submitted message as `delivered`.
- **Durable Queue & Worker:** [sms_worker.py](file:///C:/Projects/SafeHER/VSB/SafeHER/backend/safety/sms_worker.py) & [db.py](file:///C:/Projects/SafeHER/VSB/SafeHER/backend/db.py)
  - SQLite `sms_notifications` table with `UNIQUE(idempotency_key)` and indexes on `(status, next_retry_at)`.
  - `SmsQueueWorker` daemon thread started in FastAPI `lifespan`: monitors expired `journey_checkins` and processes queued SMS with bounded retries (`max_attempts=3`), exponential backoff (`5s * 2^(attempt-1)`), and `dead_letter` transition.
- **Safety & Privacy Controls:**
  - Alerts are sent **only** to contacts with `is_verified = 1` and `notify_on_escalation = 1`.
  - Minimal SMS text (`build_minimal_emergency_sms`) contains only a non-guessable reference token (`SH-XXXXXX`) — zero survivor name, case details, or evidence contents.
  - Contact verification via 6-digit SHA-256-hashed OTP (`POST /api/v1/safety/contacts/{id}/request-verification` and `/verify`).
  - Manual SOS (`POST /api/v1/safety/emergency/notify`) requires `confirm_send: true`.
  - Webhook (`POST /api/v1/safety/sms/webhook`) validates `X-Twilio-Signature`.
- **Frontend:** [EmergencyDrawer.tsx](file:///C:/Projects/SafeHER/VSB/SafeHER/frontend/src/components/layout/EmergencyDrawer.tsx) displays provider configuration state, contact verification status + OTP input, and recent alert statuses.

## 2. Verification Evidence
- **Test File:** [test_sms_delivery.py](file:///C:/Projects/SafeHER/VSB/SafeHER/backend/test_sms_delivery.py)
- **Sandbox Result:** 5/5 SMS tests + 3/3 Stage 6 safety tests = **8/8 passed**.
- **Live Delivery Status:** Pending owner-supplied Twilio credentials and an explicitly approved test phone number.
