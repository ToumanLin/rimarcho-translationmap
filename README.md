# RimWorld translation map

Which Steam Workshop items are translation packs for which RimWorld Mods, per language. [RimArcho](https://github.com/ToumanLin/RimArcho) uses it to offer the missing translation pack of a Mod; any other tool may use it too.

`translationmap.json` is rebuilt every week from [RimSort's Steam Workshop Database](https://github.com/RimSort/Steam-Workshop-Database) (CC0) by `scripts/translationmap` in the RimArcho repository: the same rules RimArcho applies on a player's machine. Nothing is asked of Steam to build it.

The Steam Workshop Mod Archo Monitor carries a copy as `Corpus/translationmap.json.gz` (gzip, same format), for players who cannot reach GitHub.

## Format (version 1)

```json
{
  "version": 1,
  "generated": "2026-12-06T12:16:48Z",
  "steamdb": 1790337009,
  "source": "https://raw.githubusercontent.com/RimSort/Steam-Workshop-Database/main/steamDB.json",
  "counts": { "chinesesimplified": 4117, "...": 0 },
  "langs": { "<language>": { "<Mod Workshop ID>": ["<pack Workshop ID>", "..."] } },
  "titles": { "<pack Workshop ID>": "<pack title>" }
}
```

- **Language keys** are RimWorld's language folder names in lower case (`chinesesimplified`, `japanese`, `russian`, `english` …).
- **Packs** are listed oldest Workshop ID first. They are not ranked: rank them by subscribers if you want one.
- **`steamdb`** is the `version` (a Unix time) of the steamDB the map was built from: of two copies, the one with the higher number is newer.
- **`counts`** is the number of Mods with at least one pack, per language.

## How an item counts as a pack

An item is a pack for language L when:

1. its title carries a word for L: the language's name or code as a whole word, a native word (`汉化`, `日本語`, `перевод` …), or the Workshop `Translation` tag with a translation word;
2. one of its Workshop **required items** is the Mod it is named after (the title, less the language words, matches that Mod's name);
3. the language word does not come from that Mod's own name (`[KR] Star Wars` is a Mod family, not a Korean pack).

A required item that is itself a pack for L is not a target: a pack for an add-on often requires the original's pack.

## Accuracy

Checked by hand on random samples (December 2026): Simplified Chinese 38/40, Japanese 40/40, Russian 40/40, English 35/35, Korean 13/16. Other languages have not been measured.

**Known limits**

- A Chinese title rarely says which script it uses, so the Simplified and Traditional lists hold the same packs; check the pack's `Languages/` folder after installing it. Spanish and Latin American Spanish overlap in the same way.
- A pack that does not list its Mod as a required item is not found.

## Corrections

Open an issue with the pack's and the Mod's Workshop links. Corrections are not applied by hand yet: the map is rebuilt from scratch every week.

## License

CC0 1.0, like its source.
