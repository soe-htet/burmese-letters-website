# Burmese Letters website

A responsive, static website for the Burmese Letters educational mobile app. Plain HTML and CSS with no JavaScript, frameworks, external dependencies, fonts, analytics, cookies, or tracking. No build step is needed.

## Files

- `index.html` — app introduction and features
- `privacy.html` — clearly marked draft privacy policy
- `support.html` — native expandable FAQ
- `styles.css` — shared responsive styling
- `assets/icon.png` — temporary 256 × 256 pastel placeholder
- `assets/feature-graphic.png` — temporary 1024 × 500 pastel placeholder

## Review locally

Open `index.html` directly in a browser. All internal navigation and assets use relative paths, including support for a GitHub Pages project subdirectory.

Alternatively, from this directory run `python3 -m http.server 8000` and open `http://localhost:8000`. Python is only an optional local preview tool, not a website dependency.

Check phone and desktop widths, keyboard navigation and focus, the skip link, FAQ expansion, text zoom, and all navigation links. The site uses system fonts; Myanmar glyph rendering depends on fonts installed on the visitor's device.

## Replace before publication

1. Replace the two PNG placeholders with the supplied artwork, retaining the filenames. Adjust the image width and height attributes in `index.html` if proportions differ.
2. Update the placeholder alt text in `index.html`. Remove the “App icon artwork coming soon” note and replace or remove the feature figure's placeholder caption.
3. Replace every `[EMAIL]`, `[PUBLISHER NAME]`, and `[EFFECTIVE DATE]`. The placeholder email is intentionally plain text, not a nonfunctional mail link. Add a `mailto:` link when an actual address is supplied.
4. Verify the privacy draft against the actual app and integrations: RevenueCat data fields, identifiers, recipients, retention, transfers, provider policy links, platform store practices, device backups, deletion and request processes, parental gate coverage, and children's privacy requirements. Obtain an appropriate privacy review before treating the policy as final. This draft claims no specific regulatory compliance and does not claim that no personal data is collected.
5. Verify FAQ instructions against the release: purchase and restore controls, reset control labels, audio settings, parental gate, offline entitlement checks, and cross-platform purchase availability. Remove preview notices only after verification.
Learning progress reset through Settings is confirmed by the publisher. Backup behavior remains unverified. The privacy page links to the official RevenueCat and Google privacy policies; these links do not verify this app’s integration.

6. Do not add store download buttons until the application is published.

## GitHub Pages

When ready, manually commit and push these files to the repository. In GitHub repository Settings → Pages, select deployment from the intended branch and its root folder. Keep `index.html` at that publishing root alongside the other files. No custom domain, backend, or package installation is required.

Nothing has been deployed or pushed as part of implementation.
