# Timekeeper

Version 1.2.0 · A Lucid Methods product

![Timekeeper logo](timekeeper-logo.png)

**Keep every speaker on time. Keep every presentation on track.**

[Launch Timekeeper](https://timekeeper.donovanlo.sg/)

## Business problem

Multi-speaker presentations often overrun because individual speaking allocations and overall time limits are managed separately. Timekeeper brings both into one configurable dashboard, helping facilitators monitor progress and coordinate speaker transitions.

## Key features

- Configurable lineup of speakers or topics, with automatic equal time allocation and manual adjustments.
- Validation of allocated time against the overall presentation duration, with an option to proceed despite a mismatch.
- Individual and overall countdown timers, elapsed time and overtime indicators.
- Schedule deviation tracking and speaker-by-speaker timing records.
- One-click speaker transitions, undo and reset controls.
- Custom presentation title, subtitle and optional dashboard cards and lineup.
- 13 visual themes, including light, dark and high contrast.
- Browser-local persistence of settings and timing state.
- Responsive browser-based interface.

## Getting started

1. Open the [live application](https://timekeeper.donovanlo.sg/).
2. Enter the number of speakers or topics and overall duration in `mm:ss` format.
3. Generate the lineup and adjust names and time allocations as required.
4. Choose a theme and dashboard display options.
5. Continue to the timer and start the presentation.
6. Use the transition button to finish each speaker's turn and start the next.

## Legal and support

- [Terms of Use](terms.html)
- [Privacy Statement](privacy.html)
- Contact: support@lucid-methods.com
- The setup page includes a collapsible guide with browser-local preference storage.

© 2026 Lucid Methods.

## Optional usage analytics

GA4 loads only after explicit opt-in on the approved HTTPS production domains. The footer provides privacy preferences. Events: `page_view`, `setup_completed`, `presentation_started`, `presentation_completed`, `presentation_reset`. No user-entered content is included in event payloads. Local testing does not send analytics. Planned production domain: https://timekeeper.lucid-methods.com/ (DNS migration pending).

## Technology

| Component | Implementation |
| --- | --- |
| Interface | HTML5 and CSS |
| Application logic | Vanilla JavaScript |
| Persistence | Browser localStorage |
| Hosting | GitHub Pages |
| Development approach | AI-assisted development |

The application runs client-side without a dedicated backend or account sign-in. Settings and timing records are local to the browser, not synchronised across devices.

## Repository structure

```text
index.html            Application, styles and logic
timekeeper-logo.png   Application branding
timekeeper-icon.png   Browser favicon
terms.html            Terms of Use
privacy.html          Privacy Statement
CNAME                 Custom domain configuration
README.md             Project documentation
```

## Project purpose

Timekeeper demonstrates the translation of a practical coordination problem into a usable digital product, combining requirements definition, interface design, iterative development and web deployment.

## Author

Donovan Lo — Digital Transformation, Business Analysis and Applied AI & Data Analytics.

[GitHub profile](https://github.com/DonovanLoSg)
