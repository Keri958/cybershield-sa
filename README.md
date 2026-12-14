# CyberShield SA

A mobile-friendly, independent South African digital-safety awareness project.

## Public features

- In-browser suspicious-message warning-sign checker.
- Practical personal, WhatsApp and small-business security guidance, including English and isiZulu content.
- Private scam-report submission with server-side validation and rate limiting.
- Admin-reviewed community warnings; reports are never published automatically.
- Searchable community scam-alert history with keyword search and category filtering (latest 100 published alerts loaded).
- Public domain and IP intelligence lookups using DNS, RDAP and IP-geolocation providers.
- Domain infrastructure comparison for shared DNS records.
- Browser-generated risk-evidence reports.
- Searchable CISA Known Exploited Vulnerabilities catalogue.
- Curated South African cyber threat and fraud advisories with keyword search, topic filters and links to original official notices (not a live feed).
- Public Trust Centre with project identity, tool/data-flow disclosures, correction and privacy-request instructions.
- Standalone Privacy Notice, Terms of Use and Editorial Standards & Corrections Policy (`/privacy.html`, `/terms.html`, `/editorial-standards.html`).

## Admin review

The private admin dashboard is available at `/admin.html`. Access is restricted by server-side checks against the approved administrator list. A reviewed report must be converted into a separate edited alert draft before deliberate publication. Published alerts can be retracted.

## Privacy and limitations

- Do not submit passwords, PINs, OTPs, identity numbers, banking details, or private account links.
- Scam reports are stored privately for review. Public alerts contain edited summaries and should not contain personal information.
- Domain lookups send the entered domain to the named public lookup providers. Evidence reports are generated in the browser and are not submitted to the report database.
- The message checker is educational pattern matching, not sender verification or a malware scan.
- Shared infrastructure, domain age, vulnerability records and other technical observations are clues, not proof of fraud or attribution.
- IP geolocation is approximate and generally identifies network infrastructure, not an individual.
- CISA KEV records describe known exploited software vulnerabilities; they are not scam-domain verdicts.

## Trust and accountability

The Trust Centre is linked from the public homepage. It explains the project's independent status, what each tool sends to external providers, the private report workflow, and the current limits of the public contact process. No fixed report-retention period, dedicated public support email or staffed phone line is currently published; the site states these limitations rather than implying they exist.

## Deployment

The site is a static HTML project deployed through Vercel from this GitHub repository. The report submission and administrator workflows use Supabase Edge Functions and database policies. Public browser code uses only a Supabase publishable key; privileged service-role credentials must never be placed in the repository.

## Disclaimer

CyberShield SA is an independent public-awareness project, not a government agency, emergency-response service, security certification, legal service, or substitute for a qualified cybersecurity professional. Verify important claims with the original source.
