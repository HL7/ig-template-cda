# Change log

Changes that may affect implementation guide authors. Template-internal clean-up is not listed.

## Unreleased - changes since 1.0.0 (2025-10-01)

Also see the changes in the parent template, `hl7.base.template` (ig-template-hl7).

### Changes that may need action

- **Escaping of content:** Profile titles, base profile names and links, logos and footer links are now HTML-escaped. HTML markup placed in these values now displays as text.
- **Version history link:** The footer "Version History" link is only shown when the canonical URL is `http:`, `https:`, `mailto:` or relative.

### New features

- **Languages:** The profile page layout now supports multi-language guides.
