# 668xin/num2words-moonbit

Convert numbers into words in pure MoonBit — a port of the Python `num2words`
library. Supports 36 language codes: English, French, Spanish, German, Italian,
Portuguese (Brazilian `pt` and European `pt_PT`), Russian, Dutch, Turkish,
Vietnamese, Simplified/Traditional Chinese, Japanese, Korean, Swedish,
Norwegian, Danish, Indonesian, Polish, Arabic, Thai, Finnish, Ukrainian,
Romanian, Hungarian, Hebrew, Persian, Esperanto, Czech, Slovak, Serbian,
Lithuanian, Azerbaijani, Belarusian and Icelandic
across cardinal, ordinal, ordinal_num, year and currency modes where upstream
implements them, with `BigInt` for large integers. Currency is native for 33 of
them, each with its upstream ISO code set (EUR by default, BRL for `pt`, TRY
for `tr`, AZN for `az`, 元/`XXX` for `zh`, JPY for `ja`, KRW for `ko`, NOK for
`no`, DKK for
`da`, IDR for `id`, RON for `ro`, HUF for `hu`, ILS for `he`, THB for `th`,
SR for `ar`, 24 codes for
`fi`, CZK/EUR for `cs`, EUR for `sk`, RUB/EUR/RSD for `sr`, 6 codes for `lt`,
8 codes for `be`, 3 codes for `pl`, 150 for `uk`;
Persian writes tomans and takes no code).

## Quick start

```bash
moon add 668xin/num2words-moonbit
```

> Requires `moonc` >= `1.0.0-rc1` (`moon` >= `0.1.20261126`).
>
> The latest published release is `0.1.3` (bugfix: inputs with characters
> outside the BMP are now rejected instead of passing validation and aborting).
> `0.1.2` has the same feature set (36 language codes, 520 currency entries)
> without that fix; `0.1.0` predates this rework and only covers seven language
> codes.

```mbt nocheck
import "668xin/num2words-moonbit" @n2w

@n2w.num2words_int(1234, "en", "cardinal")   // "one thousand, two hundred and thirty-four"
@n2w.num2words_int(2024, "en", "year")       // "twenty twenty-four"
@n2w.num2words_str("1234.56", "en", "cardinal") // "one thousand, two hundred and thirty-four point five six"
@n2w.num2words_int(1000, "ru", "cardinal")   // "одна тысяча"
@n2w.num2words_int(21, "nl", "ordinal")      // "eenentwintigste"
@n2w.num2words_int(1234, "tr", "cardinal")   // "binikiyüzotuzdört"
@n2w.num2words_int(1001, "vi", "cardinal")   // "một nghìn lẻ một"
@n2w.num2words_currency("1234.56", "en", "EUR")
// Ok("one thousand, two hundred and thirty-four euro, fifty-six cents")
```

## API

- `num2words(value : BigInt, lang : String, to : String) -> String`
- `num2words_int(value : Int, lang : String, to : String) -> String`
- `num2words_float(value : Double, lang : String, to : String) -> String`
- `num2words_str(value : String, lang : String, to : String) -> String`
- `num2words_currency(amount : String, lang : String, code : String) -> Result[String, String]`

`lang` ∈ `{"en","fr","es","de","it","pt","pt_PT","ru","nl","tr","vi","zh","zh_TW","ja","ko","sv","no","da","id","pl","ar","th","fi","uk","ro","hu","he","fa","eo","cs","sk","sr","lt","az","be","is"}`
(default `en`); `to` ∈ `{"cardinal","ordinal","ordinal_num","year","currency"}`
(default `cardinal`). Currency codes are language-dependent: `en` has 20,
`fr`/`de` 5 each, `it`/`nl` 4 each, `es` 171, `ru` 8, `pt` only `BRL`,
`pt_PT` 5, `tr` only `TRY`, `az` only `AZN`, `ja` only `JPY`, `ko` 3
(KRW/USD/JPY), `no` only
`NOK`, `da` only `DKK`, `id` only `IDR`, `fi` 24, `ro`/`hu` 20 each,
`he` 3 (ILS/EUR/USD), `eo` 5, `cs` 2 (CZK/EUR), `sk` only `EUR`, `sr` 3
(RUB/EUR/RSD), `lt` 6, `be` 8, `pl` 3 (PLN/EUR/USD), `uk` 150,
`th` 3 (THB/USD/EUR), `ar` 5 (`SR`/`SAR`/`EGP`/`KWD`/`TND`),
and `zh`/`zh_TW` 17 (including `XXX` for plain
元); Persian writes tomans and accepts no code. The empty code `""` selects the
language default. Vietnamese and Swedish implement cardinal/ordinal only;
Icelandic implements cardinal only; Finnish has no `ordinal_num`, and Czech,
Slovak, Serbian and Lithuanian have no `ordinal`, matching upstream.

## License

LGPL-2.1. Derived from Python `num2words` (Savoirfairelinux, LGPL-2.1).
