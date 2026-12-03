# Osysharp.Localization — changes

## 1.0.0
- Grouped into classes (`osy restructure`). Calls move:
  - `ClearOverride(…)` → `TextOverride.Clear(…)`
  - `OverrideText(…)` → `TextOverride.Write(…)`
  - `TranslateData(…)` → `Translating.WriteData(…)`
  - `TranslationData(…)` → `Translating.Data(…)`
  - `TranslationDataPages(…)` → `Translating.DataPages(…)`
  - `TranslationTexts(…)` → `Translating.Texts(…)`
  - `TranslationWritten(…)` → `Translating.Written(…)`
  - `TranslationsWrittenAnywhere()` → `Translating.AnyWritten()`
- Published tools, actions and actors keep their names: what calls them by name is unchanged.
- A project moves when it bumps the kit: `use Osysharp.Localization@1;`, then the calls above.
