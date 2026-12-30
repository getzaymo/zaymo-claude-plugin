---
name: email-qa-preflight
description: Pre-send QA for a marketing email, campaign or flow message. Use when an email is about to go out, when someone shares email HTML or a screenshot to check, or when images, buttons, coupons or dark mode look wrong in Gmail, Apple Mail or Outlook.
---

# Email QA before sending

Identify the version supplied. For a full review, check every section of each supplied version. Label the review partial if any section is missing or inaccessible and name each unchecked section. For a targeted request, state the scope. Report each problem with its location and a suggested fix, most damaging first.

## 1. Rendering traps by client

- **Apple Mail and CSS background images:** when Mail Privacy Protection's proxy is unavailable, Apple Mail loads `<img src>` images but not CSS `background-image` URLs it has not already cached. Images delivered only as backgrounds render as empty boxes. Any important image (product, hero, offer) should be an `<img>`, or have an `<img>` fallback.
- **Gmail clipping:** Gmail clips messages whose HTML exceeds about 102 KB and hides the rest behind "View entire message". Content after the clip, often the footer and unsubscribe link, is lost. Check the size of the final HTML.
- **Gmail and `<style>`:** Gmail supports embedded styles, but can discard a whole style block over one unsupported rule. Keep critical layout inline.
- **Classic Outlook for Windows:** renders with Word (the newer Outlook does not). No background images without VML, no `max-width`, limited padding on `<div>`. Use tables for layout and check buttons are "bulletproof" (padded table cells, not images).
- **Dark mode:** some clients invert colors. Transparent PNG logos with dark artwork vanish on dark backgrounds. Text baked into images does not adapt. Check both modes.

## 2. Content

- Every image has descriptive `alt` text, and the email still makes sense with images off.
- The subject line and preheader work together and are not truncated on mobile (keep the key words in the first 30 to 40 characters).
- Personalisation has fallbacks (`{{ first_name|default:"there" }}`), so nobody reads "Hi ,".

## 3. Links and offers

- Check destinations against their labels. Do not follow personalized action links or trigger subscriptions, orders, tracking or unsubscribes. Mark unverified links clearly.
- Tracking parameters are present and consistent.
- **Coupon codes:** the code applies at checkout, works for this audience (some discounts reject subscription carts), and outlasts what the copy promises. If the email says "valid for 7 days", the code must be valid for at least 7 days after the last email in the flow that mentions it.
- The unsubscribe link and physical address are present (legal requirement).

## 4. Sending settings

- Marketing vs transactional is set correctly. Marking a promotional email transactional to skip consent breaks the rules and risks the sending account.
- Smart sending is on for marketing flow messages unless there is a reason.
- The audience and exclusions are right, and the send time is in the audience's time zone.

## 5. Testing images honestly

For an authorized inbox test, use a safe, uncached image URL when available. If you cannot rule out a cached copy, label loading from the original source unverified. Preserve signed URLs and leave the original template unchanged during review.

## With the Zaymo connector

If available, start with `reviewEmail` on the requested version and part. Check any flagged issues against the source. Use `templates_previewHtml` for the requested source. Distinguish the builder, a specific export and the live Klaviyo copy. Identify the template, revision or export, selected part (HTML or AMP), and whether tags were resolved for a demo recipient. A search snippet or a truncated body supports only a partial review. Separate markup findings from actual inbox and checkout results.

`templates_sendTest` sends a real email. Use it only when asked and only with an authorized destination. A request to check an email never authorizes sending it. For interactive behavior, see the `interactive-email` skill.
