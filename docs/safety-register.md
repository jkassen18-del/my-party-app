# WTN Safety Register — Initial foundation

| Area | Current state | Required before public launch |
|---|---|---|
| Location privacy | City selector only; no browser geolocation or user location collection. | Never disclose live user coordinates. Add consent, retention and access controls before any location feature. |
| Personal information | This prototype does not collect account details. Anonymous RSVP uses a browser-session UUID. | Implement POPIA notices, consent, export/delete, retention and breach procedures before signup or ticketing. |
| Authentication | Not implemented. RSVP is a temporary planning action, not an authenticated account. | Add verified email/password, secure sessions, abuse controls and age gate. |
| Age restrictions | An age label is displayed; no identity or DOB enforcement exists. | Enforce DOB and event-age rules server-side before attendance/ticket flows. |
| Event supply | Staging sample events are marked is_demo=1. | Verify organizers and events before production publication. |
| Ticketing/payments | No ticket purchase, wallet issuance or payment collection. | Implement rotating ticket verification and Yoco/Ozow controls in the planned phase. |
| Database residency | Both empty D1 test databases were provisioned in APAC. | Confirm cross-border transfer basis, data minimization and POPIA controls before real PII or location data. |
| RSVP abuse | RSVP is idempotent per session/event and stores no email, phone or coordinates. | Add platform rate limiting and account-bound RSVP before launch. |

This register records the current test slice, not a launch compliance certification.
