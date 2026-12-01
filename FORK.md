# Fork provenance

- Upstream: [alacritty/vte](https://github.com/alacritty/vte).
- Base: `3b3da71c34cc1256c7e20981cf03f8eb95e08ffc` (vte 0.15.0).
- Original crate archive SHA-256:
  `a5924018406ce0063cd67f8e008104968b74b563ee1b85dde3ed1f7cb87d3dbd`.
- Merged upstream `master` through `80d98771184e0c159f47cd899e4ba15896d3bbd0`
  (partial UTF-8 fix and `Parser::is_idle`, unreleased after 0.15.0).
- Branch: `enzim`.
- License: MIT OR Apache-2.0, including local modifications.

Upstream ancestry and attribution are unchanged. Functional changes are separate
commits; repository metadata and this documentation are maintained separately.

## Local changes

1. Parse eligible OSC and ignored SOS/PM/APC payload bytes in runs, respecting
   separators, cancellation and escape boundaries in both parser entry points.
2. Add default `Perform::print_ascii` and `Handler::input_ascii` hooks. Dispatch
   printable ASCII and REP sequences through them, retaining character fallback
   and the preceding-character state. Existing handlers need no new methods.
3. Format unhandled OSC diagnostics only when debug logging is enabled.

Regression tests compare whole-buffer and bytewise string parsing, check
that text split at any byte boundary parses as it does whole, and verify
ASCII/non-ASCII repetition counts across run boundaries. Existing upstream tests
remain available. The repetition test uses APIs compatible with the upstream
Rust floor rather than introducing `repeat_n`.

## Maintenance

Keep package identity `vte` and upstream license files. When updating, compare
each local patch with upstream and remove it when equivalent behavior is
available and consumers have migrated. This source fork does not change the
upstream project's ownership or release numbering.
