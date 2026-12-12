# BriefReady — Round 2 Build

A browser-based project brief reviewer. No backend, account, API key, or build step is required.

## Run it
- Open `index.html` in a modern browser, or
- Deploy this folder as a static site (for example, drag the folder into Netlify Drop or import the repository into Vercel).

## Core workflow
1. Paste a project request (or load an example).
2. Select **Analyse request**.
3. Review Confirmed, Unclear and Missing items. Confirmed/Unclear entries include source wording.
4. Edit the draft brief, checklist and client questions.
5. Copy any section or download the full Markdown brief.

## Implementation
- HTML, CSS and vanilla JavaScript; deterministic client-side pattern analysis.
- No backend, AI service, external API, cookies or analytics.
- The app does not transmit or persist pasted project text.
- All content is inserted as text or escaped before display to reduce HTML injection risk.

## Analysis approach and limitations
- A small explicit vocabulary identifies common deliverables/features, responsibilities, dates, quantities and vague words.
- A fixed checklist checks common missing-decision categories.
- This is a drafting aid, not a natural-language understanding system. It can miss synonyms, context, implied requirements, complex dates and contradictions. Review all labels with the client.
- "Confirmed" means a phrase was explicitly detected, not that the client has contractually approved it.

## Round 1 plan changes
Round 1 proposed React + TypeScript + Vite + Tailwind. For this Round 2 MVP, the implementation uses dependency-free browser technologies to reduce setup friction and make the product directly testable from a static host. The planned rule-based, explainable analysis and no-integration/privacy approach are retained. Conflict detection is a basic warning only; click-to-trace is implemented for detected quotes. Expanded language coverage, advanced conflict detection and deeper accessibility testing remain future work.

## Testing checklist
- [ ] Try each of the three built-in examples.
- [ ] Verify all three status filters.
- [ ] Select a review item and verify its source phrase highlights.
- [ ] Edit all four brief fields and a question.
- [ ] Tick/untick checklist items.
- [ ] Test Copy buttons and Markdown download.
- [ ] Test at desktop and narrow/mobile widths.

## Submission links
- Working preview: deploy this folder to a static host and paste the resulting public URL into the submission.
- Source repository: create a public GitHub repository, upload this folder, and paste its URL into the submission.
- Updated project PDF: `BriefReady_Round2_Submission.pdf`.

No public deployment or GitHub repository has been created by this package; those require access to your hosting and GitHub accounts.
