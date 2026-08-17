# Agent Note: Model image-input toggle in the Models settings page

Status: implemented

English | [中文](2026-08-17-model-image-input-toggle.zh.md)

## Problem

A multimodal model on a pi-ai provider needed an `input: [text, image]` line in `$DSH_HOME/settings.yaml`, because the model catalog on the Models page edited only `id`, `name`, `contextWindow`, and `maxTokens`. Nothing can interrogate an endpoint for the modalities it accepts, so every vision model required leaving the product to edit a file. The field's semantics also wanted a deliberate control rather than a free-form one: the useful spellings are text-only (`[text]`) and text-plus-image (`[text, image]`), while an absent `input` means "inherit the catalog" — a third state a naive clear would produce by accident.

## Decision

Each model row in the pi-ai model catalog carries a label-free image-input toggle between the display-name field and the expand action. Pressing it writes the model's `input` explicitly: on is `[text, image]`, off is `[text]`. The pressed state reads from `imageEnabled` — `input` is an array containing `image` — and the button exposes `aria-pressed`, with the visual pressed state in the brand tint. Both directions write a value rather than unsetting the field, because an absent `input` keeps whatever the installed catalog records, so turning the toggle off must narrow a catalog model down to text instead of handing its recorded images back. The DeepSeek catalog editor is unchanged: the official DeepSeek chat-completions route is text-only and cannot be configured otherwise.

## Alternatives considered

**A free-text modality field.** The two useful spellings are a toggle; typing risks an unknown modality the schema rejects, and a raw list editor adds surface for no third state the user wants to express.

**Unsetting `input` to turn images off.** An absent field falls back to the catalog, so a catalog model would keep serving images the user just switched off — the opposite of the gesture.

**A third "inherit" state, where off removes the field.** It would re-introduce the hidden catalog fallback into the row, where the toggle's two states are what the product needs; narrowing a catalog model already has the explicit `[text]` spelling.

## Consequences

Multimodal configuration for hand-declared and catalog pi-ai models is reachable on the card instead of `settings.yaml`, and the two explicit spellings make the toggle's effect independent of whether the route is catalog-backed. The providers guide's "the form has no field for it" now names the button. The model-row grid gains one column, and the browser-lane accessibility golden for the declared-route editor records the toggle.

## Testing

Component specs cover toggling an undeclared model to `[text, image]` and narrowing an image-declared model to `[text]`, each asserting the written `models` array and the `aria-pressed` state. The keyless browser-lane golden for the declared-route editor records the new button.
