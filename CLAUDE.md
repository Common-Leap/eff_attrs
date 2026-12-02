# eff_attrs: working notes

- Tests: `EFF_CORPUS_ROOT=<folder holding effect/> cargo test`. The corpus is Smash Ultimate's extracted effect files; tests that need it
  skip without it, so a green run without it proves less. Run full test runs through `heavy`.
- Game dumps and Switch backups are read-only. Work on copies in `~/.cache/builds/`.
- Used by `effect-editor` and Visionary through git tags on this repo. A release is a new tag
  (`vX.Y.Z`, matching `version` in Cargo.toml). Then move the tag in every crate that depends on
  this one, in dependency order (`eff_attrs`, `eff_textures`, `eff_shadergen`, `eff_edit`,
  `eff_preview`, then `effect-editor`, then Visionary), so each build has one copy of each crate.
- `eff_wgpu` and `effect_library` versions must match the ones effect-editor and Visionary use.
- Commits carry code only; the user is the sole author (no AI trailers).
