# Morse Practice — a design document, not a working skill yet

**Status: idea and architecture stage.** Part of the `*-practice`
family alongside `ovos-skill-math-practice`. Reuses
[ovos-skill-morse-code](https://github.com/andlo/ovos-skill-morse-code)
as a genuine Python dependency rather than duplicating its encoding
logic - the concrete pattern the whole `*-practice` family is meant to
follow, agreed on before building any of them.

## The idea

`ovos-skill-morse-code` already encodes text to beeps. This skill adds
the missing quiz layer on top, without touching the original skill at
all:

- **"quiz me on morse code"** - plays a generated beep pattern (a
  letter or short word), listens for the spoken answer, checks it,
  scores a round of 5 - same `get_response()`-based loop as
  `ovos-skill-math-practice`.
- Optionally the reverse direction too: speaks a letter, the user
  taps/says the pattern back (harder to grade reliably from speech -
  "dot dot dot" parsing has the exact same problem flagged in
  `ovos-skill-morse-code`'s own open issue #1 about decode - so v1
  should stick to the direction that's actually gradable: beep in,
  letter out).

## The dependency architecture

```python
# requirements.txt
ovos-skill-morse-code>=0.0.1

# __init__.py
from morse_code import text_to_morse, MORSE_CODE, _tone_path_for_text
```

`ovos-skill-morse-code` is already published on PyPI - this skill just
depends on it like any other library, reusing `text_to_morse()` and
the cached tone-generation machinery directly. No duplicated Morse
table, no duplicated audio generation. If `ovos-skill-morse-code` ever
fixes something (better tone quality, a new timing constant), this
skill gets it for free on the next dependency update.

**One real design question**: `morse_code`'s internal helpers
(`_tone_path_for_text`, prefixed with `_`) are meant as private to
that module. Importing them anyway works today but isn't a stable
public API - worth a quick look at whether `ovos-skill-morse-code`
should formally expose `text_to_morse()` and the tone generator as
public API (drop the underscore, document it as intended for reuse)
now that a second skill genuinely depends on it, rather than treating
this dependency as an accident.

## Example exercises

```
"quiz me on morse code"
"quiz mig i morsekode"
```

## Category
**Education**

## Tags
#morse-code #education #quiz #idea #design-doc

## Shared pattern: teach-then-practice

Once proven, this skill should adopt the "teach, then quiz on what was
taught" pattern being designed on `ovos-skill-math-practice`
(see [issue #1](https://github.com/andlo/ovos-skill-math-practice/issues/1))
rather than only quizzing on arbitrary generated facts the user was
never actually taught. Not re-designed here to avoid the same
architecture being derived slightly differently in every `*-practice`
README - the shared design lives in one place and every sibling skill
points back to it.
