# Email and Consent

Checked against sources on 2026-11-01 unless marked. CASL details come from the integration brief, except what must be written in a request for consent (E1) and in each email (E3). Those were read on 2027-01-01 in the [regulation as published in the Canada Gazette, March 2012](https://gazette.gc.ca/rp-pr/p2/2012/2012-03-28/html/sor-dors36-eng.html), sections 2 and 4. Today's consolidated text was seen only in search excerpts, so check it for later changes. Where we put each FAIL is our choice (Opinion).

**E1. Express consent for Canada.** FAIL on a pre-checked consent box, or consent bundled into terms. The box starts unchecked, and the form says who is asking and what they will send. The request also gives the business name, its mailing address, a phone that somebody or a voicemail answers, or an email or website, and says that the person can withdraw consent. Missing any of them: FAIL. Basis: CASL and section 4 of its CRTC regulation. A checkbox shown only in a description rather than markup: check what was described.

**E2. Consent record.** Keep the date, source, wording and IP or form ID for each consent. No record: NEEDS EVIDENCE. Under CASL the sender carries the burden of proof.

**E3. Identification and postal address.** FAIL on a commercial email with no valid physical postal address or no sender identification. For Canada, also a phone that somebody or a voicemail answers, or an email or website. Basis: CAN-SPAM and CASL.

**E4. Working unsubscribe.** FAIL on a commercial email with no clear unsubscribe. Honor it at once. CAN-SPAM allows 10 business days and CASL 10 business days, and bulk mailbox rules expect about two days, so apply the shortest.

**E5. No deceptive headers or subjects.** FAIL on a false "Re:" or "Fwd:", or a subject line that misstates the content.

**E6. Bulk sender setup.** SPF, DKIM and DMARC in place, and RFC 8058 one-click unsubscribe headers on marketing mail. Gmail treats 0.3% spam complaints as the limit and recommends staying under 0.1%. Use 0.1% as the budget. Microsoft thresholds were not confirmed from its own documentation. Not visible in copy: NEEDS EVIDENCE.
