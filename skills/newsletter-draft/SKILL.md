---
name: newsletter-draft
description: Use when the user wants to write or prepare an email newsletter or email campaign for one of their brands in Brevo, with Abency.
---

# Newsletter draft with Abency

Abency creates Brevo newsletters as drafts. The real send is done by a person from the Abency dashboard.

1. Call `list_brands` and confirm the brand. Its Brevo account must be connected.
2. Call `get_brand` for the brand's tone and identity.
3. Call `brevo_list_senders` and `brevo_list_lists` and ask the user which sender and which lists to use.
4. Agree on the subject line and the content. Write the email as full HTML that works in email clients: one column, inline styles, images with absolute links.
5. If the email needs new images, upload each one with `brevo_upload_image` and use the image link it returns.
6. Call `brevo_create_campaign` with the name, subject, HTML, sender and lists. Use `brevo_update_campaign` for later changes.
7. If the user wants a test, call `brevo_send_test` with the test recipients they give you.
8. Tell the user the draft is ready and that they send it from the Abency dashboard.

## Rules

- Call the Abency tools one at a time.
- Never promise the email was sent. The tools cannot send it.
