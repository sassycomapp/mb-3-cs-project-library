---
title: "custom-component-requirements-matrix"
doc-id: "mb-680c4ac6"
updated: "2026-12-24"
---
# Mybizz-CS — Custom Component Requirements Matrix

Every custom component Mybizz-CS needs, where each one is used, and why no native Anvil Material 3 component serves. This document is the single home of the component list; `DESIGN.md` defines the tokens, typography and roles every component uses. Feature numbers are those of the suite feature register, as `mb-3-cs-concept.md` uses them.

---

## Definition

A custom component is a reusable interactive UI element that:

1. Is not provided, or not adequately provided, by `m3-custom-theme` ([[[default:specifications-global/spec-ui-standards|UI Standards]]](C:/dev/project-library-global/specifications-global/spec-ui-standards.md)); and
2. Is used in more than one place.

An element that meets rule 1 but is used in only one place is a **local component**: it lives in the folder of the one form that uses it.

Page layouts (the blog and landing page templates, which are forms, and the homepage layouts, which are section orders of one HomePage form) are not custom components; they are listed in `DESIGN.md` under Template and Layout Architecture. The booking calendar is a feature module, specified in `spec-calendar-feature.md`.

All custom components:
- live in the `client_code/components/` package;
- use only the colour tokens, typography, spacing and roles in `DESIGN.md` — no hardcoded colours;
- use only components listed in the M3 Component Mapping, plus `anvil.js` where a browser capability is required (never `eval`);
- follow [[[default:specifications-global/spec-nomenclature|Nomenclature]]](C:/dev/project-library-global/specifications-global/spec-nomenclature.md) for their inner component names.

---

## Custom Component Matrix

### Shared custom components (11)

| Component | Feature | Used in | Uses | Why no native component serves |
|---|---|---|---|---|
| VideoDisplayComponent | f-029 | HomePage, services page, ServiceViewerForm, blog posts | 4 | The M3 theme has no video embed; the native YouTube component handles one source only |
| AudioDisplayComponent | f-029 | Pages and blog posts with an audio section | 2 | The M3 theme has no audio embed for podcast hosts |
| FooterComponent | f-027 | Every public page (HomePage, About, Contact, Services, Blog listing, Blog post, Privacy Policy, Terms and Conditions, Cookie Policy) | 9 | No footer component; the footer combines logo, credentials, social links, policy links, map and contact |
| ParallaxComponent | f-029 | HomePage hero, About, Services, landing pages | 4 | No parallax effect |
| ClauseBuilder | f-026 | PolicyEditorForm, for each of the client's policies | 1 | No clause-level document editor |
| AIHelperComponent | f-022, f-023 | Business Profile, ServiceEditorForm, FAQ editor, product editor, QuoteEditorForm, BlogEditorForm, Team Inbox compose, InvoiceEditorForm, Clause Builder explainer, ContactViewerForm, BookingCalendar insights, EditModeComponent, SharePanelComponent | 13 | No floating AI assistant with assist selection, voice input and spoken output |
| StarRatingComponent | f-024 | Customer review form, ReviewViewerForm, homepage testimonials, customer portal My Reviews | 4 | No star rating input or display |
| HelpTooltipComponent | f-006 | Every feature on every admin screen, every onboarding step | many | `m3.RichTooltip` shows the text and one action, but not the lookup of each feature's help entry in the user's language or the user's tooltips switch |
| EditModeComponent | f-027, f-028, f-030 | Every public page, every landing page template, every blog post template | 15 | No in-place editing of a published page |
| SharePanelComponent | f-030 | BlogEditorForm, BlogAdminListForm | 2 | No share panel with captions and platform share links |
| ReaderShareComponent | f-030 | BlogPostClassicTemplate, BlogPostTwoColumnTemplate, BlogPostFullWidthTemplate | 3 | No social share buttons |

### Local components (1)

| Component | Feature | Used in | Reason it is local |
|---|---|---|---|
| PaletteSettingsForm | f-010 | Settings → Brand Palette | Used in one place only; onboarding links to the Settings tab instead of embedding it |

### Not built

| Component | Reason |
|---|---|
| AnimatedButtonComponent, AnimatedCardComponent, AnimatedLinkComponent, AnimatedImageComponent | Native M3 components provide the required hover and focus feedback through roles |
| OnboardingPaletteForm | Onboarding links to Settings → Brand Palette |
| Chip components | `m3.Chip` serves every filter, choice, input and suggestion chip; status is shown with outlined status badges (`DESIGN.md`, Status Badges) |
| TimeLapseCarouselComponent | `m3.Carousel` serves, in the hero layout; the host form advances it with a Timer and a pause/play `m3.IconButton` (`DESIGN.md`, Homepage Template Variants) |

---

## Implementation Notes

### VideoDisplayComponent

- **Display only:** no source selector or address input inside the component. Address inputs belong to the host forms (BlogEditorForm, ServiceEditorForm, Settings → Business Profile).
- **Properties:** `video_url`, set in code by the host form.
- **Sources:** YouTube (embedded from `youtube-nocookie.com`), Vimeo, Dailymotion and direct `https` video files; the host is worked out from the address when shown ([[[default:shared-features/shared-f-029/specification]]](C:/dev/project-library-global/shared-features/shared-f-029/specification.md) 1.3). Audio addresses use AudioDisplayComponent, built the same way for Spotify, Apple Podcasts and direct audio files.
- **Visibility:** set in code — an empty or invalid address hides the component. No user-facing show/hide switch.
- **Consent:** a YouTube, Vimeo or Dailymotion video loads only after the visitor accepts cookies; before that the component shows a placeholder naming the service with a Load button. A direct video address loads at once.
- **Host contexts and address sources:**

| Host context | Video address source | Governed by |
|---|---|---|
| Services page | `business_profile.services_video_url` | Settings → Business Profile |
| HomePage | The Home page's video section (`pages.components`, f-027) | Edit mode on the Home page |
| Blog post (public view) | `blog_posts.video_url` | BlogEditorForm → Video Embed card |
| ServiceViewerForm | `services.video_url` | ServiceEditorForm → video address field |
| Help videos | Not this component: f-006's own player (f-006 rule 9) | Mybizz |

### FooterComponent

- Contains: business logo, accreditations, social links, contact email and phone, policy links (Privacy Policy, Terms and Conditions, Cookie Policy), the Cookie settings link, optional Google Maps embed.
- The map loads only after the visitor accepts cookies; before that it shows a placeholder naming Google Maps with a Load button.
- Reads its content from `business_profile`; the map shows only when `google_maps_embed_url` is set.
- Identical on every public page.

### ParallaxComponent

- Background image moving at a different speed from the foreground on scroll.
- Implemented with CSS and minimal `anvil.js`; disabled when the device requests reduced motion.
- Text over the image keeps WCAG AA contrast through a token-derived overlay.

### ClauseBuilder

- Edits one policy's clauses (`policy_clauses`), with Mybizz's suggested clauses (`clause_library`) beside them; every clause can be edited, switched off, reordered or deleted.
- Saving never changes the public page; PolicyEditorForm's Publish does ([[[default:shared-features/shared-f-026/specification]]](C:/dev/project-library-global/shared-features/shared-f-026/specification.md) 1.1, 1.2).
- Hosted by PolicyEditorForm in Settings → Legal Pages.

### AIHelperComponent

- Designed in [[[default:shared-features/shared-f-022/specification]]](C:/dev/project-library-global/shared-features/shared-f-022/specification.md), section 1.2.
- Trigger button placed on the host form; floating window over the current page with assist selector, working area and result area.
- The host form passes its context; the component preselects the matching assist.
- Result actions: copy, insert, replace, append, cancel.
- Microphone input (speech-to-text through the server) and spoken output (Amazon Polly in the user's language; browser speech synthesis in the same language if Polly does not answer).
- Every request goes through the shared AI request layer in `server_ai/`, routed through Mgmt.
- On failure, shows a clear message and leaves the host form working.

### HelpTooltipComponent

- A small help `m3.IconButton` placed beside a feature's heading or field; its accessible label is the feature's plain-language tooltip text.
- Pressing it opens a persistent `m3.RichTooltip` holding the tooltip text and the action "Watch the video"; the action opens an `m3` Dialog with the feature's help video in f-006's own player (f-006 rule 9), in the user's language; closing returns focus to the icon.
- Properties: `help_key` (the feature's help entry), set in code. Hidden when the user has switched tooltips off (`users.tooltips_on`).
- Help entries (text and video address per language) are held in `master_template`, so every client receives new and corrected videos.

### EditModeComponent

- Placed once on each public page form, landing page template and blog post template; visible only to a signed-in Owner or Manager.
- Shows the Edit button; in edit mode marks every element whose name is registered as editable, edits it in place (text, image upload, video address), offers the AI helper for text, and saves every change in one server call (`DESIGN.md`, Edit Mode).
- The host form registers its editable elements and the content record they belong to (`pages.components`, `landing_pages.config`, `blog_posts.content`).

### SharePanelComponent

- Specified in [[[default:shared-features/shared-f-030/specification]]](C:/dev/project-library-global/shared-features/shared-f-030/specification.md) 1.4; design in `DESIGN.md`, Share Panel.
- Property: the blog post row; reads and saves `blog_posts.share_captions`; copies with `navigator.clipboard.writeText` and opens platform share links or `navigator.share` through `anvil.js`.

### ReaderShareComponent

- Icon buttons for Facebook, LinkedIn, WhatsApp and Copy link; each shared link carries `utm_source`, `utm_medium` `social` and `utm_campaign` `blog` ([[[default:shared-features/shared-f-030/specification]]](C:/dev/project-library-global/shared-features/shared-f-030/specification.md) 1.5).

### StarRatingComponent

- Input mode: one to five stars, selectable by pointer and keyboard, with an accessible label for each value.
- Display mode: read-only stars with the rating also given as text ("4 out of 5").
- Colours from tokens only: filled stars Primary, empty stars Outline.

### PaletteSettingsForm (local)

- Shows and previews the palettes as [[[default:shared-features/shared-f-010/scope]]](C:/dev/project-library-global/shared-features/shared-f-010/scope.md) rule 8 and [[[default:shared-features/shared-f-010/specification]]](C:/dev/project-library-global/shared-features/shared-f-010/specification.md) section 1.3 set out.
- Lives in the folder of SettingsForm.
