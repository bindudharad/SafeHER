# Forms and Interactions Report

- **`/login`:** Invalid password (`wrongPassword999`) returned HTTP 401 with inline error; valid demo credentials redirected to `/dashboard`.
- **`/incidents/new`:** Empty Step 2 submission triggered inline validation (`"Please provide a brief title for this incident."`); default `Online Harassment & Stalking` submission initially failed with HTTP 422 (`online_harassment`), fixed to `'harassment'` and re-verified HTTP 201 -> `/incidents/inc-cf45ac96`.
- **`/evidence`:** Synthetic PNG (`qa_synthetic_evidence.png`, 70 B) uploaded cleanly (HTTP 201) with client-side SHA-256 and magic-byte verification.
- **`/analysis/threat`:** Empty submission blocked by HTML5 `required`; `kn-en` threat message analyzed (`HIGH URGENCY`, `HARASSMENT 96%`).
- **`/knowledge-hub`:** Search input (`65B`) and category filter (`Voice Cloning`, `Cyber Blackmail` empty state) verified.
- **`/complaints`:** Draft generation form produced editable Section 65B complaint text.
