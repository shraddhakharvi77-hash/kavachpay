# Project memory

## Product intent & audience

- KavachPay: digital safety web app focused on scam/fraud prevention and recovery for everyday users in India.
- Core capabilities: fake SMS & WhatsApp message scanning, link safety checking, live scam call decoders, emergency SOS recovery, and integrated UPI recharge.
- Delivered as a single-file `index.html` app.

## Brand personality & voice

- Safety-first, trustworthy, reassuring, and practical.
- Explanations should be simple and user-facing; avoid jargon.

## Visual design & UX direction

- Single-file HTML implementation; UI elements include scam scan tools, link checker, call decoder, SOS recovery, and UPI recharge.
- WhatsApp share button constructs `https://wa.me/${c.wa}` with a saved number and pre-filled payment message.
- Prefer minimal, targeted edits to existing UI; do not refactor unrelated markup/styles.

## Decisions, constraints & rationale

- Framework mode: DEFAULT_TO_DEV.
- Changes should be surgical and preserve existing functionality/structure unless explicitly requested.
- WhatsApp link must use template interpolation `wa.me/${c.wa}`; the prior typo `wa.me{c.wa}` broke link generation and was fixed in isolation.
- No `.bolt/prompt` authoritative instructions are present; memory is seeded from inferred context only.

## Open questions & assumptions

- `c.wa` is assumed to be a stored/configured WhatsApp number used for share/recharge flows; persistence source and config UI not yet confirmed.
- Exact scan/check algorithms, SOS recovery flow details, and UPI recharge implementation specifics are not yet documented.