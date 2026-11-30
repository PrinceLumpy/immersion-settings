# Yomitan Configuration Guide

## Yomitan Config — Desktop vs Mobile

Yomitan uses the same settings file on both desktop and mobile, but behaves differently:

- **Desktop**: Mouse scanning (hover) → popup at cursor
- **Mobile**: Touch scanning (tap) → popup at tap location

Key settings:
- Desktop: `scanResolution: "character"`, `popupScaleRelativeToPageZoom: true`
- Mobile: `scanOnTouchTap: true`, `preventTouchScrolling: true`

Import via **Yomitan Settings → Import settings** → select `yomitan-settings-2026-11-30-21-51-20.json`.

---

## What's in `handlebar.txt`

Each block is a Handlebars inline template that formats part of a dictionary entry:

| Template | Language | What it does |
|----------|----------|--------------|
| `targeted-sentence` | Both | Renders a cloze sentence with the target word bolded (`<b>`). |
| `frequency-min` | Both | Outputs the lowest frequency number across all frequency dictionaries for a word. |
| `glossary-plain-no-cl` | Chinese | Formats Chinese glosses, strips classifier tags (`CL:`), joins multiple glosses with `<br>`. |
| `targeted-sentence-furigana` | Japanese | Renders a cloze sentence with furigana readings via media lookup. |

---

## Applying `{frequency-min}` in Anki (via Yomitan)

You don't need to copy `handlebar.txt` into Yomitan's templates. The `{frequency-min}` helper is built in.

1. In your **Anki card format** (under `anki.cardFormats`), add `{frequency-min}` to the field where you want the minimum frequency.
2. Example:
   ```
   {{{field}}}
   {{frequency-min}}
   ```
   Or in a cloze:
   ```
   {{c1::{{{field}}} {frequency-min}}}
   ```

Yomitan replaces `{frequency-min}` with the lowest frequency number for the word.

---

## AJT Addons (Optional)

AJT addons in Anki can bulk add pitch accent data and audio to your cards.

---

## Original Yomitan Templates

The original Handlebars templates are at:
- [yomidevs/yomitan — default-anki-field-templates.handlebars](https://github.com/yomidevs/yomitan/blob/master/ext/data/templates/default-anki-field-templates.handlebars)

Your `handlebar.txt` overrides or extends these.
