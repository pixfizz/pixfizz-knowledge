# Tumbler Studio

**Authority Scope:** the settings (the mount) of Tumbler Studio. How the mount works, the Yes / With care / No rating and how to change a setting safely: `28_TOOL_SETTINGS_REFERENCE.md` sections 1 to 5. Template-level (Shopper).

_Last updated: 2026-12-11_

## Current version

0.6.0 reserved 10 Dec 2026. Prefix: `ts_`.

Personalized stainless tumblers and a handled mug: the shopper adds photos and words and sees them wrapped on the vessel.

**This page is a stub.** It was created on 11 Dec 2026 to record one setting that came out of a release
reservation. The mount has **not** been read setting by setting, and no example mount is given here
because an invented one would be worse than none. Read the snippet on a live install before changing
anything.

## Settings

| Setting | What it does | Accepted values | Default | Change it yourself? |
|---|---|---|---|---|
| `photo-side` (option) | Which side of a handled vessel the print sits on, so a right-handed customer sees their photo. A regular template option, not a mount argument. | `right-hand`, `centered`, `left-hand` | `right-hand` | **With care**: the option's values must exist on the template, and production has to receive the choice on the order line |

*From the 0.6.0 release reservation, 10 Dec 2026; not verified live.* The equivalent on Mug Studio is
carried in `ms_spec` rather than as an option (`tool-settings/mug-studio.md`); the two tools solve the
same problem differently, so do not copy one install's setup onto the other.

## Changelog

- 2026-12-11: Page created as a stub to record the `photo-side` option (right-hand default / centered / left-hand) from the 0.6.0 reservation.
