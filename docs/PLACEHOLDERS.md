# Placeholder Reference

| Placeholder | Type | Used in | Replacement notes |
|---|---|---|---|
| `{{.FirstName}}` | Gophish | Email greeting and body copy | Leave unchanged for Gophish to populate from the recipient record. |
| `{{.LastName}}` | Gophish | Selected greetings | Leave unchanged for Gophish to populate from the recipient record. |
| `{{.Email}}` | Gophish | Selected body copy | Leave unchanged; use only for low-risk recipient context. |
| `{{.Position}}` | Gophish | Selected body copy | Leave unchanged if the recipient import includes position data. |
| `{{.URL}}` | Gophish | CTA buttons and PDF-themed text links | Leave unchanged; this is the tracked campaign URL. |
| `[EVENT_DATE]` | Manual | All event invitations | Replace with the campaign event date before import. |
| `[EVENT_TIME]` | Manual | All event invitations | Replace with the campaign event time before import. |
| `[EVENT_NAME]` | Manual | All templates | Replace with a fictional event or session name. |
| `[FICTIONAL_ORG]` | Manual | Signature blocks | Replace with a fictional organisation name only. |
| `[SENDER_NAME]` | Manual | Signature blocks | Replace with a fictional sender name. |
| `[SENDER_TITLE]` | Manual | Signature blocks | Replace with a fictional sender title. |
| `[SENDER_EMAIL]` | Manual | Signature blocks | Replace with the approved campaign sender or reply mailbox. |
| `IMG_LOGO` | Image token | Header/logo area | Replace with a hosted HTTPS logo image URL. |
| `IMG_HEADER` | Image token | Selected header/banner areas | Replace with a hosted HTTPS banner image URL or remove the image row. |
| `IMG_ICON` | Image token | Selected body sections | Replace with a hosted HTTPS icon image URL or remove the image. |
| `IMG_FOOTER` | Image token | Footer area | Replace with a hosted HTTPS footer image URL or remove the image. |
| `IMG_SIGNATURE` | Image token | Signature block | Replace with a hosted HTTPS signature/logo image URL. |
