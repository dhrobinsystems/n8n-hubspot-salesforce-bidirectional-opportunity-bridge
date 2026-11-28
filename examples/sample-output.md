# Sample Execution & Sanitized Output Reference

This document shows a sanitized dry-run execution of `n8n-hubspot-salesforce-bidirectional-opportunity-bridge` using synthetic test values (`zzz_TEST_` prefix and `.invalid` domain).

---

## 1. Sample Inbound Event (`POST /webhook/hs-sf-opp-bridge`)

```json
{
  "source_system": "hubspot",
  "opportunity_key": "zzz_TEST_OPP_1001",
  "record": {
    "email": "zzz_TEST_buyer@example.invalid",
    "dealstage": "presentationscheduled",
    "amount": 45000,
    "close_date": "2026-12-20",
    "updated_at": "2026-11-28T16:00:00.000Z",
    "sdr_qualified": true,
    "mql_score": 88,
    "qualification_notes": "Synthetic test discovery call completed with technical lead."
  },
  "target_snapshot": {
    "StageName": "Qualification",
    "Amount": 50000,
    "CloseDate": "2026-12-31",
    "updated_at": "2026-11-28T15:00:00.000Z"
  }
}