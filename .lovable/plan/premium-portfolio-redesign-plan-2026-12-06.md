# Premium Portfolio Redesign Plan

## Audit findings
- Audited the portfolio homepage, electromagnetic-braking case study, and KGM TRAVELS page; the homepage contains 12 sections and 25 certificate records with authentic issuer marks.
- Existing title, description, canonical URL, social metadata, structured data, section destinations, and supplied content are already present.
- Current design uses a moving blue/gold radial hero, similar rounded cards across many sections, dense navigation that wraps on wide desktop, and reveal styling that can leave dynamically inserted content faint.
- Baseline checks: all three pages returned successfully; no horizontal overflow or broken in-page anchors; mobile menu/theme toggle work; resume PDF is available; no browser page errors observed.

## Design direction
A restrained executive-editorial system: deep navy structure, off-white reading surfaces, white space, muted-gold details, serif display accents paired with a clean system sans, crisp rules, and purposeful asymmetry. Remove decorative gradients and repeated floating-card treatment. Keep supplied profile imagery and genuine issuer logos.

## Implementation
- Redesign presentation in `public/styles.css` only; do not edit page copy, HTML structure, links, certificate records, metadata, scripts, or backend behavior.
- Refine the shared header and mobile menu; create a photo-led, editorial homepage opening; vary section compositions for biography, education and experience timelines, skills, projects, credentials, career vision, resume, gallery, FAQ, contact, and footer.
- Carry the same visual language to the braking case study and KGM TRAVELS page without changing their text or destinations.
- Keep existing theme switching, menu behavior, scrolling, resume viewing/downloading, certificate verification, project links, and issuer-logo fallback intact. Ensure content stays visible without relying on scroll-reveal timing.

## Verification
Compare homepage and subpage text nodes, headings, link destinations, image sources, and certificate records to the captured pre-change baseline. Check desktop, tablet, and phone widths; test navigation, theme, resume, certificate and project links; check image loads, overflow, and console errors.

## Technical details
Presentation-only CSS changes in the existing static-site stylesheet; no new dependencies, routes, data, or backend changes.
