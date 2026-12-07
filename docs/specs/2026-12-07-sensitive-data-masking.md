# Sensitive data masking

- **Date**: 2026-12-07
- **Status**: Accepted (implemented)
- **Decision records**: [ADR-0027](../adr/0027-sensitive-data-masking.md), [ADR-0028](../adr/0028-automatic-personal-data-detection.md)
- **Execution guide**: [`.agents/skills/sensitive-data-labelling/SKILL.md`](../../.agents/skills/sensitive-data-labelling/SKILL.md)
- **Source of truth**: `packages/widget/src/masking.ts`, `packages/widget/src/pii.ts`

> Screenshots are masked in the browser, on a clone of the page, before upload. Sites opt in with `ff-exclude`, `ff-mask` and `ff-unmask`; personal form fields and common identifiers are detected automatically.

## Goal

Ensure a Faster Fixes screenshot never contains personal or sensitive data that the site owner did not intend to share. Masking must happen client-side, before the image is created, so the original content never reaches the server.

The contract must be simple enough for a site developer or an AI agent to apply correctly, and safe enough that forgetting a class does not automatically leak a normal personal-data form.

## Non-goals

- Session replay. The widget does not record sessions.
- Masking the Diagnostics Trail (console and network text). That is a separate concern.
- Server-side redaction, OCR or image processing.
- Masking images, canvas, video or CSS background pixels. Those need `ff-exclude`.
- Retroactive masking of screenshots already captured.
- Detecting names and addresses in arbitrary free prose without a label. That remains a manual `ff-mask`.
- Masking uploaded attachments. Attachments are files, not the page screenshot; see below.

## Contract

### Opt-in rules

| Rule         | Attribute form    | Behavior                                                                                                                                                                                                                                                              | Use for                                                                                                                                                                               |
| ------------ | ----------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `ff-exclude` | `data-ff-exclude` | The element and its whole subtree become a neutral hatched block of the same measured size. Nothing inside is rendered.                                                                                                                                               | Identity documents, uploaded document previews, signatures, avatars, full certified-copy steps, mixed text and media, charts, canvas.                                                 |
| `ff-mask`    | `data-ff-mask`    | Every non-whitespace character in the element's text becomes a bullet, preserving length, spaces and line breaks. Input values, `textarea` content, placeholders and image `alt` text inside the region are cleared. Pseudo-element content is hidden during capture. | A value whose label should stay readable, a paragraph containing a name or address, a table cell with text, a radio group's option labels, a form section that should keep its shape. |
| `ff-unmask`  | `data-ff-unmask`  | Restores text inside a `ff-mask` region, or opts a field out of automatic detection. No effect inside `ff-exclude`. Password, card and one-time-code fields stay locked.                                                                                              | A safe value inside a masked card. Use sparingly.                                                                                                                                     |

Only the `ff-*` namespace is read. Marker.io's `.mk-*` classes have no effect.

### Automatic detection

Automatic detection is always on and runs on the same clone. A normally labelled personal-data field does not need a class.

**Fields.** A text-like control, `select` or `contenteditable` is treated as `ff-mask` when any of its hints says it holds personal data:

- `autocomplete` tokens: name, given/family name, nickname, username, email, telephone, street address and address lines/levels, country, postal code, birth date, sex, organization title.
- `type="email"`, `type="tel"`, `inputmode="email|tel"`.
- `name`, `id`, `placeholder`, `aria-label`, associated `<label>`, wrapping `<label>` or `aria-labelledby` text containing terms such as name, surname, ID/identity/passport, phone/mobile/cell, email, address/street/suburb/city/province/postal, date of birth/DOB, bank/account/branch/IBAN, tax/VAT, salary/income, marital, gender, sex, nationality, race, ethnicity, religion, disability, licence number.

A detected field's value is cleared from the property and the attribute. A `select` selection is cleared. A `contenteditable`'s text is bulleted. Labels stay readable.

**Identifiers in text.** Text nodes are scanned for:

- South African ID numbers: 13 digits, valid date part, valid Luhn check digit.
- Card numbers: 13 to 19 digits, spaces or hyphens allowed, valid Luhn.
- Email addresses.
- South African phone numbers: `0XX XXX XXXX`, `0XXXXXXXXX`, `+27 ...`.
- Values immediately after a personal-data label, such as `Date of birth: 4 January 1983`, `Full name: Dawid`, `ID number: ...`, `Phone: ...`, `Address: ...`.
  `File name`, `Project name`, `Company name`, `Business name`, `Product name`, `Brand name`, `Document name`, `Page name`, `Host name`, `Server name` and `Application name` are excluded from the name rule.

**Secrets.** Password fields, `autocomplete` values containing `password`, `cc-*` and `one-time-code` are always masked and cannot be overridden by `ff-unmask`.

### Precedence

From strongest to weakest:

1. `ff-exclude` removes the subtree before any other rule runs.
2. Automatic secret fields are locked.
3. `ff-mask` masks the subtree.
4. `ff-unmask` restores the subtree or opts an automatic field out.
5. Automatic personal-data detection.
6. Inherited state from an ancestor.

An `ff-unmask` inside `ff-exclude` has no effect. An `ff-unmask` inside a locked secret field has no effect. An element with both `ff-mask` and `ff-unmask` is masked.

### Capture semantics

- The widget captures `document.body` with `modern-screenshot`: clone, inline computed styles, materialise pseudo-elements, rasterise.
- Masking runs in `onCloneNode`, after the clone exists and before rasterisation. The live page is never modified.
- Excluded elements are replaced with a block of the measured size. Pseudo-element content in masked and excluded regions is hidden with a document-level stylesheet for the capture window.
- The capture is viewport-only. Classes still apply if the user scrolls, but content outside the viewport is not in that image.
- Screenshots are stored once; the mask is baked into the uploaded image. Later changes to the markup do not change an existing screenshot.

## Using the mask info

### Decision table

| Content                                                                                 | Rule                                                                                                 |
| --------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------- |
| Normally labelled name, ID, phone, email, address, DOB, bank, tax or similar form field | Automatic. Do not add a class.                                                                       |
| Field with an unusual or translated label                                               | `ff-mask` on the control or its row.                                                                 |
| Whole identity, document or certified-copy step                                         | `ff-exclude` on the step container.                                                                  |
| Address, name or ID in a paragraph                                                      | `ff-mask` on the paragraph or on a span around the value.                                            |
| Radio or checkbox group about a personal attribute                                      | `ff-mask` on the fieldset/options wrapper, or `ff-exclude` on the fieldset for the strongest result. |
| Image, avatar, signature, PDF preview, canvas or chart                                  | `ff-exclude`.                                                                                        |
| Table cell with text                                                                    | `ff-mask` on the cell.                                                                               |
| Table cell with media                                                                   | `ff-exclude` on the cell.                                                                            |
| Safe value inside a masked region                                                       | `ff-unmask` on that value.                                                                           |
| Third-party component                                                                   | Rule on a stable wrapper; `data-ff-*` if the component does not forward classes.                     |
| Shadow root or cross-origin iframe                                                      | Rule on the host/wrapper; rules do not reach inside.                                                 |

Prefer the smallest rule that hides the data without destroying useful context. A value whose label should stay visible gets `ff-mask`; a whole block that should disappear gets `ff-exclude`.

### Examples

```html
<!-- The label stays readable; the value is cleared. -->
<label for="fullName">Full name, as on your ID</label>
<input id="fullName" />

<!-- A whole certified-copy step disappears behind a hatch. -->
<section class="ff-exclude" aria-label="Certified copy details">...</section>

<!-- A name in prose. -->
<p>Application for <span class="ff-mask">Dawid Pieter Harmse</span></p>

<!-- A radio group: the question stays, the option labels are bullets. -->
<fieldset>
  <legend>Marital status</legend>
  <div class="ff-mask">
    <label><input type="radio" name="marital" /> Single</label>
    <label><input type="radio" name="marital" /> Married</label>
  </div>
</fieldset>

<!-- A signature or uploaded document preview. -->
<img class="ff-exclude" src="/signature.png" alt="" />
```

In React use `className`; in Vue, Angular and Svelte use `class`. For a CMS or a component that only forwards attributes, use `data-ff-*`.

### Known gaps

- Radio and checkbox groups are not detected automatically. Their checked label is personal data; use the group rule.
- Names and addresses in prose without a label have no dependable pattern. Use `ff-mask`.
- The field vocabulary is English. Other languages may need `ff-mask` or a correct `autocomplete`.
- Rules do not reach inside shadow roots or cross-origin iframes. Exclude the host if the area should be a hatched block.
- Text masking does not change images, canvas, video or CSS background images.
- Attachments are not masked. See the next section.

## Screenshots, attachments and the API

The masking contract applies to the **page screenshot**. The `attachments` returned by the agent API and MCP are the files the reviewer or a teammate uploaded. They are stored and returned as-is; the widget does not inspect or redact their contents.

- A screenshot is safe to share after masking: it is the image the widget created from the masked clone.
- An attachment may contain anything, including the same PII the screenshot masked. Treat attachment URLs as sensitive.
- The agent API returns report and reply attachments with `id`, `filename`, `mimeType`, `size`, `url`, `source` (`feedback` or `comment`) and `commentId`. URLs are signed and expire after about an hour.
- The board or agent must fetch the attachment while the URL is fresh. Do not assume an attachment is masked because the screenshot is.

If a workflow needs PII removed from an attached image or document, that is a separate feature: image/document redaction, not the screenshot masking contract.

## Acceptance criteria

- A `ff-exclude` element and its subtree do not appear in the screenshot; a measured hatched block appears in its place.
- A `ff-mask` element's text, input values, textarea content, placeholders and image `alt` text do not appear; text becomes same-length bullets.
- A `ff-unmask` value inside a masked region is readable. An `ff-unmask` value inside `ff-exclude` or a secret field is not.
- A normally labelled name, ID, phone, email, address, DOB, bank, tax or similar field is cleared without a class.
- An unlabelled text value matching a valid SA ID, Luhn card, email or SA phone is bulleted.
- Pseudo-element text in a masked or excluded region is not visible.
- Labels and layout remain readable for masked fields.
- Images, canvas, signatures and document previews are hatched when excluded, not shown.
- The live page is unchanged after the capture.
- The API/MCP `attachments` array includes report and reply files with signed URLs and never claims they are masked.

Tests: `packages/widget/src/masking.test.ts`, `packages/widget/src/pii.test.ts`, `apps/web/src/app/_domains/feedback/_helpers/format-feedback-markdown.test.ts`, and the agent API tests. A live capture check should confirm the clone integration.

## Rules

- Use `ff-exclude`, `ff-mask`, `ff-unmask` or the `data-ff-*` forms. Do not use `.mk-*`.
- Prefer automatic detection for normal fields. Add a class only for a gap.
- Use `ff-exclude` for pixels and mixed media; `ff-mask` for text and form values.
- Use `ff-unmask` only for a safe value inside a masked region, and never inside a secret field.
- Do not use blur, pixelation, `display: none` or `visibility: hidden` as a masking strategy.
- Do not change the widget for a site-specific rule; put the rule in the site.
- Test with synthetic data, submit a real report, and inspect the screenshot.
- Treat every attachment as potentially sensitive, even when the screenshot is masked.
