# eff_attrs

Every editable setting of an `nn::vfx` emitter, as one table. Each entry has a stable id, a
label, a group, a description, a value kind, and a getter and setter over
[`effect_library`](https://crates.io/crates/effect_library)'s `EmitterData`. Smash Ultimate's
`.eff` files and other Switch games' `.ptcl` files use this emitter format.

```toml
[dependencies]
eff_attrs = { git = "https://github.com/Common-Leap/eff_attrs", tag = "v0.1.0" }
```

```rust
use effect_library::EmitterData;

fn print_settings(data: &EmitterData) {
    for attr in eff_attrs::table() {
        if let Some(value) = (attr.get)(data) {
            println!("{} / {}: {:?}", attr.group, attr.label, value);
        }
    }
}
```

## The table

`table()` holds NAMED_COUNT named settings in GROUP_COUNT groups, ordered the way an inspector
would stack them: emission, shape, velocity, colour and scale keys, blending, samplers, texture
animation and so on. Labels and groups use plain words ("Particles per frame"); the field path
stays in `id`.

The id is the field's Rust path, such as `emission.rate` or `sampler0.wrap_u`. Save it in project
files: it does not change between releases.

`get` returns `None` when the emitter has no block for the setting, for example a sampler or
texture animation the part does not use. An inspector should hide that row, because `set` has
nowhere to write the value. Values are `AttrValue::Int`, `UInt` or `Float`. `AttrKind` gives the
widget to draw: a float with a drag speed, an integer, a flag, or an enum with its choice names.
Integer setters clamp to the field's range.

## Unnamed fields

`raw` covers the fields the table leaves unnamed, at each format version, with ids that start
with `raw:`. `raw::fields(version)` lists them, `raw::read` returns their values and `raw::write`
sets one. Neither the table nor `raw` includes the format's padding and reserved words, which the
game never reads.

## Format versions

The table works with every vfx version that `effect_library` 1.1.5 reads: Breath of the Wild (20),
Smash Ultimate, Odyssey, 3D World and Link's Awakening (22), Tears of the Kingdom (51) and Wonder
(52), plus the layouts between them.

## Sources

Field layout, types and descriptions come from LilyLavender's
[EffectResearch](https://github.com/LilyLavender/EffectResearch) (`documentation/EmitterData.md`).

## Tests

```sh
EFF_CORPUS_ROOT=/path/to/export cargo test
```

`EFF_CORPUS_ROOT` is a folder holding Smash Ultimate's extracted `effect/` folder. The tests that
read the game's files skip without it.

`cargo run --example list_attrs` prints the table, and `cargo run --example raw_fields -- 52`
prints the unnamed fields of a version.

## License

MIT
