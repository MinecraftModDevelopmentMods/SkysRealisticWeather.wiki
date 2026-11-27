# Languages

The multilingual resource update is implemented and verified locally for
Minecraft **1.10.2** and **1.11.2**. These new translations have not been pushed
to the source repositories or published in a new download yet.

Choose a language in Minecraft's **Options → Language** screen. Item names,
the weather-admin creative tab, climate HUD keybinding, thermometer HUD labels
and thermometer instructions use that client setting, including on servers.
The mod name stays Sky's Realistic Weather.

The translations follow Iron Age Furniture's locale set:

| Language | Locales |
| --- | --- |
| German | Austria (`de_AT`), Germany (`de_DE`) |
| English | United States (`en_US`), United Kingdom (`en_GB`), Canada (`en_CA`) |
| Pirate English | `en_PT` |
| Spanish | Spain (`es_ES`), Mexico (`es_MX`) |
| French | France (`fr_FR`), Canada (`fr_CA`) |
| Japanese | `ja_JP` |
| Korean | `ko_KR` |
| Portuguese | Brazil (`pt_BR`), Portugal (`pt_PT`) |
| Russian | `ru_RU` |
| Simplified Chinese | `zh_CN` |

There are 18 locale files in each branch, including the existing English
fallback and Furniture's legacy `de_AU` and `en_EN` aliases. The aliases do not
add vanilla menu entries. Austrian German uses Minecraft's correct `de_AT` code.

The files cover all nine existing translation keys. The config and admin
editors, crop suitability text, preset names and command messages still contain
English strings in code. Player-defined climate and crop names are retained.

## For resource-pack authors

Override keys under `assets/skysrealisticweather/lang`. Save `.lang` files as
UTF-8 without a byte-order mark and preserve formatting placeholders.
Minecraft 1.10.2 uses mixed-case filenames such as `fr_FR.lang` with resource
pack format 2. Minecraft 1.11.2 uses lowercase filenames such as `fr_fr.lang`
with resource pack format 3. Changing only the pack format or filename casing
can prevent translations from loading.

Both builds pass their unit tests (55 on 1.10.2 and 57 on 1.11.2), key-parity,
encoding, packaging and Eclipse-resource checks. Release gameplay classes are
byte-identical to the prior candidates. No Minecraft client or world was opened
for this resource update; visual acceptance in each language remains separate.
