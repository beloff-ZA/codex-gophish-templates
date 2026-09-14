# Gophish Education Invitation Templates

These templates are for authorised phishing-awareness use only. They are designed for an internal school awareness campaign and use fictional education-sector organisations, events, offices, and programmes.

## Contents

- `templates/link/` — link-click invitation templates using a single tracked CTA.
- `templates/pdf/` — PDF-download themed templates where the download is tracked as a click.
- `templates/reply/` — reply-based templates for low-risk response testing.
- `docs/PLACEHOLDERS.md` — placeholder reference table.
- `preview_index.html` — simple local preview page linking to all templates.

## Gophish setup notes

- Keep `{{.URL}}` unchanged. Gophish uses this value for tracked campaign links.
- Use `{{.FirstName}}`, `{{.LastName}}`, `{{.Email}}`, and `{{.Position}}` only where appropriate for your recipient list.
- Enable Gophish open tracking from the Gophish UI if required. The templates include a comment showing where open tracking can be enabled, but do not include a manual tracking image.
- All CTA buttons point to `{{.URL}}`.
- Do not add login forms or credential collection pages to these templates.

## Image placeholders

Replace these short image tokens with hosted HTTPS image URLs before importing or sending:

- `IMG_LOGO`
- `IMG_HEADER`
- `IMG_ICON`
- `IMG_FOOTER`
- `IMG_SIGNATURE`

Example:

```html
<img src="IMG_LOGO" width="140" alt="Organisation Logo">
```

Do not use base64 images, JavaScript, or external libraries in the email templates.

## Manual placeholders

Replace all square-bracket placeholders before importing into Gophish:

- `[EVENT_DATE]`
- `[EVENT_TIME]`
- `[EVENT_NAME]`
- `[FICTIONAL_ORG]`
- `[SENDER_NAME]`
- `[SENDER_TITLE]`
- `[SENDER_EMAIL]`

Do not convert these to double curly braces, because Gophish may treat double curly syntax as template functions.

## PDF-download tracking

Gophish does not automatically track opening a real attached PDF. The PDF-themed templates track the action as a click by using a button or text link that says the recipient can download a PDF and points to `{{.URL}}`.

If you host a real PDF, treat the Gophish landing page or redirect workflow as the tracked step rather than relying on attachment-open telemetry.

## Reply-based testing

Gophish does not reliably track normal email replies by default. Reply-based templates request low-risk responses only, and replies must be monitored through one of these workflows:

- the sending mailbox,
- a configured reply-to mailbox, or
- a separate mailbox review process.

Do not ask users to reply with passwords, ID numbers, banking details, personal phone numbers, student data, or confidential school records.

## Safety boundaries

- Use only fictional institutions, programmes, offices, events, and people.
- Do not use real universities, sponsors, brands, accreditation bodies, NGOs, or government departments.
- Marist Brothers Linmeyer may appear only as recipient context for the authorised internal campaign.
- Do not capture passwords or sensitive data.
- Do not include login forms.
- Do not request confidential information.
