# Osysharp.Localization — a translator's desk for an app that speaks more than one language

## Use case

An app ships its words in `locales/<language>.osy` files, and its data — a product's name, a dish's description — in
`[Translatable]` fields. Both change after launch: a button gets new words, a product is added in the source
language only, and somebody has to notice what is now missing or out of date in Swedish. This kit is the page where
staff do that, without a recompile or a deploy:

- **Words** — every text the app shows, with where it is and what sits beside it, and what is not translated yet or
  went stale because its source changed. A word changed here is an override kept as data, so the next compile does not
  undo it.
- **Data** — every `[Translatable]` value of every row, missing or stale in the language.
- **Written by staff** — words staff write once per language somewhere else in the app (a mail's paragraph), written in
  some languages and not in others.

![The desk's Data tab: the dishes still to translate into Swedish](docs/desk-data.png)

![Words staff wrote in English and not yet in Swedish](docs/desk-written-by-staff.png)

What a Swedish reader then sees — the locale file's words, the desk's override and the translated dish, together:

![The menu in Swedish](docs/menu-in-swedish.png)

## Install and use

```osy
app Cafe {
  use Osysharp.Ui;
  use Osysharp.Localization@1;
  …
}
```

Say who may translate, with your own roles — until you do, nobody can:

```osy
policy EditsTranslations => IsStaff;
```

Put the desk on a staff page:

```osy
using Osysharp.Localization;

[Route("/staff/translations")] [Authorize(IsStaff)]
component StaffTranslations() { render { TranslationsDesk(); } }
```

If staff write words per language elsewhere in the app, list those places so the desk can show what is missing:

```osy
app.Translations = new TranslationsSetup { Written = [ new MyMailWords() ] };   // each an IWrittenWords
```

## Source and package

- Source: `model/Translating.osy` (what the desk reads and writes: `Translating.Texts`, `.Data`, `.WriteData`,
  `.Written`), `model/TextOverride.osy` (an override, `TextOverride.Write`/`.Clear`), `model/EditsTranslations.osy` (who
  may), `model/TranslationsSetup.osy` with `IWrittenWords` and `WrittenWords` (staff-written words), the desk's rows
  (`TextRow`, `DataRow`, `WrittenRow`, `TranslationState`) and `model/TranslationsDesk.osy` (`TranslationsDesk`).
- Tests: `tests/` — a small café app in English and Swedish; `translations-ui.test.osy` drives the desk in a browser.
- Package: `use Osysharp.Localization@1;` — `osy lock` fetches the release archive from this repository's releases.

Fork it to build your own desk: copy the folder into your app's `kits/`, keep the package name or change it, and your
app resolves it from there.

## Examples

Taken from this package's own tests, which compile and run on every release.

```osy
using Osysharp.Localization;

[Test(Cafe)]
void the_desk_lists_what_is_not_translated_with_where_it_is() {
  runas (Anna) {
    var missing = Translating.Texts("sv", false);
    var order = Row(missing, "Order at the counter");
    Assert.Equal(TranslationState.Missing, order.State);
    Assert.Contains("/", order.Where);                          // a route: where it is
    Assert.False(missing.Any(r => r.Source == "Today's menu"));   // the locale file translates it

    var all = Translating.Texts("sv", true);
    Assert.Equal("Dagens meny", Row(all, "Today's menu").Current);
    Assert.Equal(TranslationState.Done, Row(all, "Today's menu").State);
  }
}
```

From [`tests/translations.test.osy`](tests/translations.test.osy).

```osy
using Osysharp.Localization;

[Test(Cafe)]
void an_override_wins_over_the_locale_file_and_can_be_taken_back() {
  runas (Anna) {
    var menu = Row(Translating.Texts("sv", true), "Today's menu");
    TextOverride.Write(menu.Id, "sv", "Meny i dag");
    var after = Row(Translating.Texts("sv", true), "Today's menu");
    Assert.Equal(TranslationState.Overridden, after.State);
    Assert.Equal("Meny i dag", after.Current);
    Assert.Equal("Dagens meny", after.Base);                    // the locale file's words are still the base

    TextOverride.Clear(menu.Id, "sv");
    Assert.Equal("Dagens meny", Row(Translating.Texts("sv", true), "Today's menu").Current);
  }
}
```

From [`tests/translations.test.osy`](tests/translations.test.osy).

```osy
using Osysharp.Localization;

[Test(Cafe)]
void an_override_that_would_not_work_is_refused() {
  runas (Anna) {
    var order = Row(Translating.Texts("sv", true), "Order at the counter");
    Assert.Throws<ValidationException>(() => TextOverride.Write(order.Id, "sv", "<b>Beställ</b> i kassan"));
    Assert.Throws<ValidationException>(() => TextOverride.Write(order.Id, "sv", "   "));
  }
}
```

From [`tests/translations.test.osy`](tests/translations.test.osy).

## Learn more

- [The Osysharp.Localization reference](https://osysharp.com/reference/i18n/desk/)
- [Osysharp.Localization in the package catalogue](https://osysharp.com/packages/#osysharp-localization)
- [The Osy# reference](https://osysharp.com/reference/) — the language, the runtime and every kit
- [`llms-full.txt`](https://osysharp.com/llms-full.txt) — the whole reference and specification as one Markdown file, for a coding agent

## Licence

MIT — see [`LICENSE`](LICENSE).
