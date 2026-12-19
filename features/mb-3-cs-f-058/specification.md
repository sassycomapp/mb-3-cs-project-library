---
title: "mb-3-cs-f-058-specification"
updated: "2026-12-19"
doc-id: "mb-53c527d1"
---
# mb-3-cs-f-058 — Specification

Rule numbers are those of `scope.md`.

## 1. Behaviour

### 1.1 Homepage layouts (f-058.1)

1. The values of `business_profile.homepage_template` (f-004) in Mybizz-CS are `classic` (default), `services`, `booking` and `minimalist`. Each layout's section order, with the sections always shown marked *:

| Layout | Sections, in order |
|---|---|
| `classic` | hero*, text, features, showcase, testimonials, video, gallery, cta, map, contact* |
| `services` | hero*, showcase, features, testimonials, cta, video, contact* |
| `booking` | hero*, showcase, cta, testimonials, features, map, contact* |
| `minimalist` | hero*, text, testimonials, contact* |

2. Pages → Homepage (f-027 1.2 step 3) shows the four layouts with a preview and the on/off switch of each optional section. `set_homepage_layout(layout)` rebuilds the order and keeps the content of every section by its type (f-027 1.2 step 2).
3. The `showcase` section lists up to 6 active services chosen in edit mode, else the first 6 by name (f-054), each with image, name, price as the visitor's currency displays it and a link to its page. The `testimonials` section uses f-024 `get_homepage_testimonials`.
4. The header call to action (f-027 1.4 step 1) is Book, leading to `/services`; the hero's button in the `booking` layout leads there too.
5. Each layout's default texts (hero heading, call to action) are phrase keys in the five languages (f-006), shown until the client edits them; sample content follows f-015.

## 2. Server functions

| Function | Roles | Inputs | Result | Errors |
|---|---|---|---|---|
| `set_homepage_layout` | Owner, Manager | Layout | Page sections | `invalid_layout` |

Server-only: none of its own; the showcase data is read through f-054 `list_public_services`.

## 3. Data flow

| Data | Read | Written |
|---|---|---|
| `business_profile.homepage_template` (f-004) | Home page | `set_homepage_layout` |
| `pages.components` (f-027) | Home page | Edit mode, `set_homepage_layout` |
| `services` (f-031, through f-054) | Showcase | Service form |

## 4. Integrations

None of its own.

## 5. Security

- Layout changes are the Owner's and Managers', audited (f-001). The showcase returns only public service fields (f-054 section 5).

## 6. Text and languages

Default section texts in the visitor's language (f-006); service names and the client's texts in the business language.
