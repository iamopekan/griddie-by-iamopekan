# Release checklist

## Product
- [ ] Verify Illustrator 2026 Windows installation and launch.
- [ ] Verify Figma desktop import with a valid plugin ID.
- [ ] Test every offered grid mode and every applicable setting.
- [ ] Verify panel and canvas previews, auto-update and manual generation.
- [ ] Test all targets, multiple frames/artboards, empty and invalid states.
- [ ] Verify Clear only removes Griddie-owned elements.
- [ ] Test Undo, redo, repeated generation and rollback to previous build.
- [ ] Test narrow panel sizes, display scaling and dark/light themes.
- [ ] Test accessibility: contrast, labels, keyboard focus, reduced motion.
- [ ] Confirm documentation matches current code and UI.
- [ ] Verify marketing images disclose conceptual mockups appropriately.

## Engineering
- [ ] Run JS syntax, geometry unit and regression checks.
- [ ] Run application-level smoke tests in actual Adobe/Figma environments.
- [ ] Audit dependencies and third-party licences.
- [ ] Validate error handling and log redaction.
- [ ] Verify offline behaviour and network permissions.
- [ ] Configure CI and confirm workflow green.
- [ ] Produce reproducible release bundles with checksums.
- [ ] Maintain a stable rollback package.
- [ ] Check for leaked secrets and rotate any discovered keys.

## Privacy, compliance and sales
- [ ] Review privacy, terms, cookie and refund policies with appropriate expertise.
- [ ] Record publisher/business details and support contact.
- [ ] Audit forms, consent and optional analytics if later added.
- [ ] Verify personal-data minimisation and deletion processes if data is collected.
- [ ] Audit product images, fonts, icon licences and marketing claims.
- [ ] Review Nigerian and customer-jurisdiction requirements.
- [ ] Confirm Gumroad listing and licences match actual binaries.
- [ ] Apply SEO/AEO, SSL, uptime, caching, billing and email-auth controls **only if a hosted marketing website or server is added**.
- [ ] Apply authentication, rate limiting, databases, backups, model API fallback and prompt-injection tests **only if corresponding server/AI features are added**.
