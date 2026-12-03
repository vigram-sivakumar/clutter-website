# Homepage design exploration

Open index.html locally in a browser. The concept switcher changes the art direction without changing the underlying product story. A, B and C are preliminary design directions, not launch-ready pages or approved brand identities.

- A: Clear the desk — centred editorial hero and paper-inspired composition.
- B: A day in your thoughts — asymmetric hero and time-of-day narrative.
- C: Connected thinking — confident typography and visible note-to-task relationship.

All interface imagery is original illustrative HTML with fictional content, not real screenshots. Final release, product claims, logo, palette, fonts, download, pricing and production stack remain unapproved. No dependencies, external fonts, analytics, hooks or deployment.

## Validation

Rendered via Chromium/Playwright set_content in the execution environment. Checked all three modes at 320, 390, 768 and 1440 CSS pixels: concept switcher, aria-pressed updates, no horizontal overflow, no page exceptions. Inspected desktop/mobile viewport captures; corrected concept C grid ordering and reduced concept A's hero height. Reduced-motion preference was set for tests. File and external navigation were blocked by the browser environment, so URL fragment persistence in a real navigation, WebKit/Safari, keyboard traversal, full accessibility audit, performance and release screenshot fidelity remain unverified.

## Next

Review the three prototypes with the user; select and refine a concept, then replace illustrative interfaces with release-verified screenshots and define the actual visual identity. Do not deploy these explorations.