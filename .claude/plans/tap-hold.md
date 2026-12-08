# Plan: tap-and-hold keys and the translator

Found 2026-11-13 by reading `firmware/pizpast/ol/ol.c`, while planning the
app's keycode picker (`../pizpast-vial/.claude/plans/keycodes.md`). **Not
reproduced on hardware yet**: step 1 is to see it happen.

## Goal

A tap-and-hold key (mod-tap such as `LCTL_T(KC_2)`, layer-tap such as
`LT(4, KC_SPC)`) put on layer 0 works together with the Shift and AltGr
tables:

1. Held, it does its hold (the modifier or the layer), also while Shift or
   AltGr is down and the key's position has a table entry.
2. A tap-and-hold key whose hold is Shift or AltGr never leaves that
   modifier stuck.
3. Every other key, and a tap-and-hold key that is tapped, behaves exactly
   as today.

The app will let the user build such keys without typing a keycode, so they
will be used.

## Read first

`AGENTS.md` (`Firmware design`, `Build`, `Checks`, `Never`),
`docs/translator.md`, `firmware/pizpast/ol/translate.h`,
`firmware/pizpast/ol/ol.c` (all of it: it is 128 lines). In vial-qmk at the
pinned commit: `quantum/keycodes.h` (`IS_QK_MOD_TAP`, `IS_QK_LAYER_TAP`,
`IS_QK_ONE_SHOT_MOD`), `quantum/quantum_keycodes.h` (`QK_MOD_TAP_GET_MODS`),
`quantum/action.c` (how a mod-tap's five modifier bits become the eight of
`get_mods()`), `quantum/action_tapping.c`.

## Background

- **Tap or hold.** QMK decides whether a mod-tap or layer-tap press is a tap
  or a hold before it calls `process_record_kb`, and says which in
  `record->tap.count`: 0 for a hold, 1 or more for a tap. An ordinary key
  also has `tap.count == 0`, so the count means something only together with
  the keycode's kind.
- **What the translator does today** (`process_record_kb`, `ol.c:52-128`):
  for a press of a key on layer 0, with Shift or AltGr down and no Ctrl,
  left Alt or Gui, it looks up the table layer at the key's position; an
  entry other than `KC_TRNS` is sent instead, the real Shift/AltGr are taken
  out of the report (`suppressed`) and the function returns `false`, so QMK
  does nothing more with the press. It does not look at `tap.count`.
- **Problem 1: the hold is lost.** For a held `LCTL_T(KC_2)` with Shift
  down, on a position whose SHIFT table has an entry, the table's character
  is sent and the Ctrl never happens, because `false` stops QMK before the
  hold's action. Positions without an entry (`KC_TRNS`) are fine: the
  function returns `true`. On the `it` firmware the vowels have ALTGR
  entries, so AltGr plus a held vowel key types the accent.
- **Problem 2: a modifier can stay on.** The translator puts the suppressed
  Shift/AltGr back when the translated key is released (`restore_mods`). It
  forgets a modifier the user already let go of only when the released key
  is a plain modifier (`IS_MODIFIER_KEYCODE(keycode)`, `ol.c:60-63`). The
  release of a mod-tap that was acting as Shift has the keycode
  `LSFT_T(...)`, which that test does not match. So: hold `LSFT_T(KC_F)`,
  press a translated key, release the mod-tap first, then the translated
  key: `restore_mods` adds a Shift that no key holds any more, until a real
  Shift is pressed and released. The same may hold for a one-shot modifier
  key (`OSM(MOD_LSFT)`) that is held down like a normal modifier.

- **The same cause reaches tap dance and key overrides** (found 2026-11-13
  while planning `../pizpast-vial/.claude/plans/entries.md`). QMK runs the
  keyboard's own code, which is the translator, before key overrides and
  before tap dance (`quantum/quantum.c` of the pinned vial-qmk:
  `process_record_kb`, then `process_key_override`, then
  `process_tap_dance`). So a `TD(n)` key on a layer-0 position that has a
  table entry loses its dance while Shift or AltGr is down, and a key
  override never applies to a press the tables translated. The second is by
  design (the tables are the PizPast's way to do that) and only needs saying
  in `docs/translator.md`; the first is one more kind to let through.

## The fix, sketched

In `process_record_kb`, right after the plain-modifier test:

```c
// A mod-tap or layer-tap that resolved as a hold is not a character key:
// QMK does the hold. Its modifiers count as released like a real modifier's.
if ((IS_QK_MOD_TAP(keycode) || IS_QK_LAYER_TAP(keycode)) && record->tap.count == 0) {
    if (!pressed && IS_QK_MOD_TAP(keycode)) suppressed &= ~mods_of_mod_tap(keycode);
    return true;
}
```

- Both parts of the condition are needed: without the kind test every
  ordinary key would be skipped, and nothing would be translated.
- `mods_of_mod_tap` turns the keycode's five bits (four modifiers plus "the
  right-hand ones") into the eight-bit mask `get_mods()` uses; write it from
  what `action.c` does, do not guess.
- A tapped tap-and-hold key goes on as today (its release is in `swallow`
  when its press was translated), so Shift plus a tap still gives the
  table's character.
- Decide in step 1 whether a held one-shot modifier needs the same release
  tracking; if it does, the same line with `IS_QK_ONE_SHOT_MOD`.
- A tap dance key is let through whole (`IS_QK_TAP_DANCE(keycode)`, before
  the table lookup): its outputs are sent by the firmware without a matrix
  position, so the tables never see them anyway.

## Constraints

- vial-qmk stays unmodified and pinned; the change is in `ol.c` only.
- The three firmwares (`us_intl`, `it`, `uk`) share `ol.c`: one change, all
  three built.
- The contract with the app does not change (`"pizpast"` in `vial.json`, the
  table layers).
- Flashing is the user's (`AGENTS.md` `Never`).

## Steps

### [ ] 1. Reproduce (the user, with the app or Vial)

On a spare position of layer 0 that has a SHIFT table entry, put
`LCTL_T(<its key>)`; with Shift held, hold it and press another key: note
what comes out (expected: the table's character, no Ctrl). Put
`LSFT_T(KC_F)` on a key; hold it, press a key with a SHIFT entry, release
the mod-tap, then the other key, then type a letter: note whether it comes
out capital (expected: yes, Shift is stuck). The same with `OSM(MOD_LSFT)`
held down. Write the three results here.

### [ ] 2. `fix(firmware): tap-and-hold keys with the tables`

Files: `firmware/pizpast/ol/ol.c`, `docs/translator.md`, `AGENTS.md`
(`Firmware design`).

The change of `The fix, sketched`, for what step 1 confirmed. Say in
`docs/translator.md` what a tap-and-hold key on layer 0 does, tapped and
held.

Verify: the build of all three firmwares (`AGENTS.md` `Build`, CI).

**Written 2026-12-08, before step 1** (step 1 can still be done on the
firmware flashed today, before flashing this one). What was decided from the
sources instead of from step 1: a held one-shot modifier needs the same
release tracking, because `action.c` (`MODS_ONESHOT`, `tap_count == 0`)
calls `register_mods` on its press and `unregister_mods` on its release,
exactly like a held mod-tap; and a one-shot key is let through whole, also
when tapped, since a tapped one arms a modifier and types nothing. So
`process_record_kb` now lets through, before the table lookup, a held
mod-tap or layer-tap (`tap.count == 0`), any one-shot modifier and any tap
dance key, and on the release of a mod-tap or one-shot clears its modifiers
from `suppressed` (`mods_of` turns the five bits into eight).

Checked on the host only: `ol.c` compiles with `gcc -Wall -Wextra -Werror`
against vial-qmk's own `keycodes.h`, `quantum_keycodes.h` and `modifiers.h`
(the rest stubbed), and a harness that replays key sequences through
`process_record_kb`, with QMK's handling of the keys it lets through
modelled after `action.c`, gives: the old `ol.c` loses the hold of a held
`LCTL_T` and of a held `LT` with Shift down, translates a `TD(0)`, and
leaves Shift on after releasing a held `LSFT_T` or `OSM(MOD_LSFT)` before
the translated key; the new one does none of these, and a tapped `LCTL_T`
with Shift, Shift plus a plain translated key, and Shift held after the key
behave as before. **Not built for the RP2040 yet**: the CI build runs after
a push (no local vial-qmk toolchain), and only then is this step ticked.
Known edge left as it is: two keys holding the same modifier on the same
side (a real left Shift and an `LSFT_T`) share one bit, so releasing either
forgets the suppressed Shift, as two real left Shifts did already.

### [ ] 3. Test on hardware (the user)

Flash; repeat step 1 (now: Ctrl+Shift, and no stuck Shift); then the
regression list of `AGENTS.md` `Next steps` 1 for the flashed firmware
(Shift symbols, AltGr vowels, shortcuts, key repeat), since every key press
passes the changed function.

## Done means

Steps ticked, the results of steps 1 and 3 written down, the docs say what
the firmware does, and `../pizpast-vial/docs/BACKLOG.md` no longer lists the
limit.
