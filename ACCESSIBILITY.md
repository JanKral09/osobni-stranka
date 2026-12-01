# Zpráva o přístupnosti

## Výsledky nástrojů

| Nástroj | Před opravami | Po opravách |
| --- | --- | --- |
| Lighthouse (Accessibility) | TODO | TODO |
| WAVE (Errors a Contrast Errors) | TODO | TODO |
| Test klávesnicí | Skip link trvale viditelný, jen výchozí focus prohlížeče, odkazy v kartách skákaly zpět na stejnou sekci | Skip link se objeví na první Tab, focus má 3px obrys, hlavička nezakrývá zaměřený prvek, pořadí odpovídá vzhledu, žádná past |

## Nalezené problémy a jejich opravy

| Problém | Jak jsem ho našel | Oprava (commit) | Kritérium WCAG |
| --- | --- | --- | --- |
| V souboru byly dvě kostry za sebou, platilo `<html lang="en">` a správný `<title>` se ignoroval | Kontrola zdrojového kódu | `ee7011c` | 3.1.1, 2.4.2 |
| Odkazy „Více o mých aktivitách“ a „Můj herní profil“ vedly zpět na stejnou sekci | Kontrola kódu a test klávesnicí | `bdaae5a` | 2.4.4 |
| Přilepená hlavička mohla zakrýt zaměřený odkaz při Shift+Tab | Test klávesnicí po odscrollování stránky | `2d8d776` | 2.4.11 |
| Profilová fotka měla prázdný `alt` | Kontrola zdrojového kódu | `2b08c2e` | 1.1.1 |

## Test media rules

| Nastavení | Co jsem při emulaci viděl | V pořádku |
| --- | --- | --- |
| prefers-color-scheme: dark | Tmavé pozadí, světlý text, světle modré odkazy, záhlaví tabulky světle modré s tmavým textem | Ano |
| prefers-contrast: more | Šedý text má plnou barvu, okraje tabulky a karet jsou plné, hlavička neprůhledná, bez stínů, odkazy v menu podtržené, focus 4 px | Ano |
| prefers-reduced-motion: reduce | Karty se při najetí nezvedají, skip link se objeví bez animace, odkazy v menu skočí bez plynulého posunu | Ano |
| prefers-reduced-transparency: reduce | Hlavička je neprůhledná a obsah pod ní při scrollování neprosvítá | Ano |
| forced-colors: active | Barvy podle systémového motivu, záhlaví tabulky zvýrazněné barvou Highlight, skip link má rámeček, focus v barvě Highlight | Ano |

## Kritéria WCAG 2.2 úrovně A a AA

Specifikace: https://www.w3.org/TR/WCAG22/ (kritérium najdete podle čísla).
Úrovně A a AA mají dohromady 55 kritérií (31 úrovně A a 24 úrovně AA). Kritérium
4.1.1 Parsing bylo ve verzi 2.2 odstraněno, proto v tabulce není.

Kritéria označená „nové“ přibyla ve verzi 2.2.

### 1 Perceivable (vnímatelnost)

| Kritérium | Název | Úroveň | Stav | Kde a jak / proč ne |
| --- | --- | --- | --- | --- |
| 1.1.1 | Non-text Content | A | Splněno | Obrázky v kartách i profilová fotka mají vyplněný popisný alt |
| 1.2.1 | Audio-only and Video-only (Prerecorded) | A | Nevztahuje se | Na stránce není audio ani video |
| 1.2.2 | Captions (Prerecorded) | A | Nevztahuje se | Na stránce není video |
| 1.2.3 | Audio Description or Media Alternative (Prerecorded) | A | Nevztahuje se | Na stránce není video |
| 1.2.4 | Captions (Live) | AA | Nevztahuje se | Na stránce není živý přenos |
| 1.2.5 | Audio Description (Prerecorded) | AA | Nevztahuje se | Na stránce není video |
| 1.3.1 | Info and Relationships | A | Splněno | Prvky header, nav, main, section, footer; nadpisy h1–h3 v pořadí; tabulka má caption a th se scope; seznamy jsou ul |
| 1.3.2 | Meaningful Sequence | A | Splněno | Pořadí v kódu odpovídá vizuálnímu pořadí, grid pořadí nemění |
| 1.3.3 | Sensory Characteristics | A | Splněno | Text neodkazuje jen na tvar, barvu ani polohu; „kontakty níže“ následují hned v pořadí čtení |
| 1.3.4 | Orientation | AA | Splněno | Orientace není zamčená, stránka funguje na výšku i na šířku |
| 1.3.5 | Identify Input Purpose | AA | Nevztahuje se | Na stránce není formulář |
| 1.4.1 | Use of Color | A | Splněno | Odkazy v textu jsou podtržené, informace se nepředává jen barvou |
| 1.4.2 | Audio Control | A | Nevztahuje se | Na stránce není zvuk |
| 1.4.3 | Contrast (Minimum) | AA | Splněno | Nejnižší kontrast textu je 6,22 : 1 (odkaz na pozadí), v tmavém režimu 7,69 : 1 |
| 1.4.4 | Resize Text | AA | Splněno | Velikosti v rem, při zvětšení na 200 % se nic neztratí |
| 1.4.5 | Images of Text | AA | Splněno | Všechen text je skutečný text, logo „JK“ je text |
| 1.4.10 | Reflow | AA | Splněno | Mobile-first rozložení, při 320 px je vše pod sebou bez vodorovného posouvání; tabulka má vlastní posuvný kontejner (povolená výjimka) |
| 1.4.11 | Non-text Contrast | AA | Splněno | Obrys focusu má kontrast 6,22 : 1 vůči pozadí |
| 1.4.12 | Text Spacing | AA | Splněno | Prvky s textem nemají pevnou výšku, větší řádkování text neořízne |
| 1.4.13 | Content on Hover or Focus | AA | Nevztahuje se | Žádné tooltipy ani obsah, který se objeví při najetí nebo focusu |

### 2 Operable (ovladatelnost)

| Kritérium | Název | Úroveň | Stav | Kde a jak / proč ne |
| --- | --- | --- | --- | --- |
| 2.1.1 | Keyboard | A | Splněno | Všechny odkazy jsou dosažitelné Tabem a aktivovatelné Enterem |
| 2.1.2 | No Keyboard Trap | A | Splněno | Tab projde celou stránku, fokus se nikde nezasekne |
| 2.1.4 | Character Key Shortcuts | A | Nevztahuje se | Stránka nemá klávesové zkratky |
| 2.2.1 | Timing Adjustable | A | Nevztahuje se | Žádné časové limity |
| 2.2.2 | Pause, Stop, Hide | A | Nevztahuje se | Nic se samo nepohybuje ani neaktualizuje |
| 2.3.1 | Three Flashes or Below Threshold | A | Splněno | Nic nebliká |
| 2.4.1 | Bypass Blocks | A | Splněno | Skip link „Přeskočit na hlavní obsah“ vede na main |
| 2.4.2 | Page Titled | A | Splněno | Title „Jan Král – Osobní stránka \| Student IT“ |
| 2.4.3 | Focus Order | A | Splněno | Skip link → navigace → kontakty, odpovídá vizuálnímu pořadí |
| 2.4.4 | Link Purpose (In Context) | A | Splněno | Každý odkaz má jasný text (název sekce, e-mail, telefon), matoucí odkazy v kartách odstraněny |
| 2.4.5 | Multiple Ways | AA | Nevztahuje se | Web má jen jednu stránku |
| 2.4.6 | Headings and Labels | AA | Splněno | Nadpisy popisují obsah sekcí, navigace má aria-label „Hlavní navigace“ |
| 2.4.7 | Focus Visible | AA | Splněno | :focus-visible má 3px obrys, při vyšším kontrastu 4 px |
| 2.4.11 | Focus Not Obscured (Minimum) (nové) | AA | Splněno | scroll-padding-top zajistí, že přilepená hlavička nezakryje zaměřený prvek |
| 2.5.1 | Pointer Gestures | A | Nevztahuje se | Žádná gesta |
| 2.5.2 | Pointer Cancellation | A | Splněno | Jen nativní odkazy, aktivují se až po uvolnění tlačítka |
| 2.5.3 | Label in Name | A | Splněno | Přístupné jméno odkazů je stejné jako viditelný text |
| 2.5.4 | Motion Actuation | A | Nevztahuje se | Nic se neovládá pohybem zařízení |
| 2.5.7 | Dragging Movements (nové) | AA | Nevztahuje se | Žádné přetahování |
| 2.5.8 | Target Size (Minimum) (nové) | AA | Splněno | Odkazy v navigaci jsou vysoké přes 24 px, ostatní odkazy jsou v textu (výjimka) |

### 3 Understandable (srozumitelnost)

| Kritérium | Název | Úroveň | Stav | Kde a jak / proč ne |
| --- | --- | --- | --- | --- |
| 3.1.1 | Language of Page | A | Splněno | `<html lang="cs">` |
| 3.1.2 | Language of Parts | AA | Splněno | Stránka je celá česky, cizí slova jsou jen vlastní jména a technické termíny (Fortnite, Blender, JavaScript) |
| 3.2.1 | On Focus | A | Splněno | Fokus nespouští žádnou změnu |
| 3.2.2 | On Input | A | Nevztahuje se | Na stránce nejsou vstupní pole |
| 3.2.3 | Consistent Navigation | AA | Nevztahuje se | Web má jen jednu stránku |
| 3.2.4 | Consistent Identification | AA | Nevztahuje se | Web má jen jednu stránku |
| 3.2.6 | Consistent Help (nové) | A | Nevztahuje se | Web má jen jednu stránku a žádnou nápovědu |
| 3.3.1 | Error Identification | A | Nevztahuje se | Na stránce není formulář |
| 3.3.2 | Labels or Instructions | A | Nevztahuje se | Na stránce není formulář |
| 3.3.3 | Error Suggestion | AA | Nevztahuje se | Na stránce není formulář |
| 3.3.4 | Error Prevention (Legal, Financial, Data) | AA | Nevztahuje se | Stránka nezpracovává žádná data |
| 3.3.7 | Redundant Entry (nové) | A | Nevztahuje se | Na stránce není formulář |
| 3.3.8 | Accessible Authentication (Minimum) (nové) | AA | Nevztahuje se | Stránka nemá přihlášení |

### 4 Robust (robustnost)

| Kritérium | Název | Úroveň | Stav | Kde a jak / proč ne |
| --- | --- | --- | --- | --- |
| 4.1.2 | Name, Role, Value | A | Splněno | Jen nativní HTML prvky (odkazy, tabulka), žádné vlastní ovládací prvky |
| 4.1.3 | Status Messages | AA | Nevztahuje se | Stránka nezobrazuje stavové zprávy |