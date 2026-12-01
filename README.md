# Osobní stránka – Jan Král

Osobní webová stránka studenta třetího ročníku oboru Informační technologie na SPŠE Ječná v Praze.
Stránka obsahuje sekce O mně, Přehled dovedností, Moje zájmy a aktivity a Kontakt.

Je napsaná v čistém HTML a CSS, rozložení je mobile-first a stránka je přístupná podle WCAG 2.2 na úrovni AA.

## Nasazená verze

https://jankral09.github.io/osobni-stranka/

## Struktura projektu

| Soubor / složka | Obsah |
| --- | --- |
| `index.html` | Obsah stránky |
| `css/style.css` | Styly včetně všech media rules |
| `img/` | Fotky použité na stránce |
| `ACCESSIBILITY.md` | Zpráva o přístupnosti a tabulka kritérií WCAG 2.2 |

## Media rules

| Media rule | Co dělá | Jak otestovat v DevTools |
| --- | --- | --- |
| `(min-width: 40em)` | Větší odsazení, text O mně vedle fotky, karty ve dvou sloupcích | Device toolbar (Ctrl+Shift+M), šířka nad 640 px |
| `(min-width: 60em)` | Větší úvodní sekce, karty ve třech sloupcích | Device toolbar, šířka nad 960 px |
| `(min-width: 80em)` | Širší obsah (72rem) a větší písmo | Device toolbar, šířka nad 1280 px |
| `(prefers-color-scheme: dark)` | Tmavé barvy přes CSS proměnné, `<meta name="color-scheme" content="light dark">` | Ctrl+Shift+P → *Emulate CSS prefers-color-scheme: dark* |
| `(prefers-contrast: more)` | Šedý text plnou barvou, plné okraje, neprůhledná hlavička, bez stínů, podtržené odkazy v menu, silnější focus | Ctrl+Shift+P → *Emulate CSS prefers-contrast: more* |
| `(prefers-reduced-motion: reduce)` | Vypnuté přechody, plynulé posouvání i zvedání karet | Ctrl+Shift+P → *Emulate CSS prefers-reduced-motion: reduce* |
| `(prefers-reduced-transparency: reduce)` | Neprůhledná hlavička bez rozmazání pozadí | Ctrl+Shift+P → *Emulate CSS prefers-reduced-transparency: reduce* |
| `(forced-colors: active)` | Systémové barvy, záhlaví tabulky v barvě Highlight, rámeček skip linku, focus v barvě Highlight | Ctrl+Shift+P → *Emulate CSS forced-colors: active* |

## Přístupnost

Podrobná zpráva je v souboru [ACCESSIBILITY.md](ACCESSIBILITY.md).

## Autor

Jan Král, SPŠE Ječná, 2026