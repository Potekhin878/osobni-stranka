
# Zpráva o přístupnosti

Autor: Konstantin Potekhin
Datum testování: 1. 12. 2026
Web: https://potekhin878.github.io/osobni-stranka/

## Výsledky nástrojů

| Nástroj | Před opravami | Po opravách |
| --- | --- | --- |
| Lighthouse (Accessibility, Mobile) | Neměřeno | 100/100 |
| WAVE Errors | Neměřeno | 0 |
| WAVE Contrast Errors | Neměřeno | 0 |
| WAVE Alerts | Neměřeno | 0 |
| W3C HTML Validator | Neměřeno | Bez chyb a varování |
| Test klávesnicí | Neměřeno | Neověřeno |

## Nalezené problémy a jejich opravy

| Problém nebo zlepšení | Jak jsem ho našel | Oprava (commit) | Související kritérium WCAG |
| --- | --- | --- | --- |
| Sjednocení alternativních popisů obrázků pomocí atributu alt místo inline SVG s aria-label | Kontrola HTML | `1a4b4fa` | 1.1.1 |
| Obrys fokusu hlavního obsahu mohl přesahovat okraj displeje | Kontrola CSS | `f98465e` | 2.4.7 |
| Skip link neměl omezenou maximální šířku | Kontrola CSS | `51c6a68` | 1.4.10 |

Jedná se o úpravy z kontroly zdrojového kódu.
První úprava je zlepšením implementace, nikoliv
prokázaným porušením WCAG.

## Test media rules

| Nastavení | Chování podle CSS | Výsledek |
| --- | --- | --- |
| min-width | Responzivní rozložení se třemi breakpointy | Zavedeno, úplný test neověřen |
| prefers-color-scheme: dark | Tmavé pozadí a světlý text | Funkční v prohlížeči |
| prefers-contrast: more | Výraznější okraje a kontrastní barvy | Zavedeno, emulace neověřena |
| prefers-reduced-motion: reduce | Vypnutí animací a přechodů | Zavedeno, emulace neověřena |
| prefers-reduced-transparency: reduce | Neprůhledné pozadí karet | Zavedeno, emulace neověřena |
| forced-colors: active | Systémové barvy a viditelný fokus | Zavedeno, emulace neověřena |
| dark and contrast more | Černé pozadí, bílý text a žluté odkazy | Zavedeno, emulace neověřena |

## Kritéria WCAG 2.2 úrovně A a AA

Specifikace: https://www.w3.org/TR/WCAG22/

Hodnocení vychází z kontroly zdrojového kódu
a dostupných výsledků automatických testů.
Kritéria vyžadující další ruční testování jsou
označena jako Neověřeno.

### 1 Perceivable (vnímatelnost)

| Kritérium | Název | Úroveň | Stav | Kde a jak / proč ne |
| --- | --- | --- | --- | --- |
| 1.1.1 | Non-text Content | A | Splněno | Všechny tři obrázky mají alternativní text. |
| 1.2.1 | Audio-only and Video-only (Prerecorded) | A | Nevztahuje se | Stránka neobsahuje audio ani video. |
| 1.2.2 | Captions (Prerecorded) | A | Nevztahuje se | Stránka neobsahuje video. |
| 1.2.3 | Audio Description or Media Alternative (Prerecorded) | A | Nevztahuje se | Stránka neobsahuje multimédia. |
| 1.2.4 | Captions (Live) | AA | Nevztahuje se | Stránka neobsahuje živé vysílání. |
| 1.2.5 | Audio Description (Prerecorded) | AA | Nevztahuje se | Stránka neobsahuje video. |
| 1.3.1 | Info and Relationships | A | Splněno | Sémantické HTML, nadpisy a tabulka s caption a scope. |
| 1.3.2 | Meaningful Sequence | A | Splněno | Obsah má logické pořadí v HTML. |
| 1.3.3 | Sensory Characteristics | A | Splněno | Informace nejsou závislé pouze na tvaru nebo poloze. |
| 1.3.4 | Orientation | AA | Splněno | Stránka neomezuje orientaci zařízení. |
| 1.3.5 | Identify Input Purpose | AA | Nevztahuje se | Stránka neobsahuje formuláře. |
| 1.4.1 | Use of Color | A | Splněno | Odkazy jsou podtržené a mají textové popisy. |
| 1.4.2 | Audio Control | A | Nevztahuje se | Stránka nepřehrává zvuk. |
| 1.4.3 | Contrast (Minimum) | AA | Splněno | WAVE nezjistil chyby kontrastu v testovaném zobrazení. |
| 1.4.4 | Resize Text | AA | Neověřeno | CSS používá relativní jednotky. Nutný test při 200 %. |
| 1.4.5 | Images of Text | AA | Splněno | Text je vytvořen pomocí HTML, nikoliv obrázků. |
| 1.4.10 | Reflow | AA | Neověřeno | Responzivní CSS se třemi breakpointy. Nutný test při šířce 320 CSS px. |
| 1.4.11 | Non-text Contrast | AA | Neověřeno | Prvky mají kontrastní okraje. Nutná kontrola jejich kontrastu. |
| 1.4.12 | Text Spacing | AA | Neověřeno | Obsah nemá pevnou výšku. Nutný test změny rozestupů textu. |
| 1.4.13 | Content on Hover or Focus | AA | Nevztahuje se | Při najetí nevznikají dodatečná vyskakovací okna. |

### 2 Operable (ovladatelnost)

| Kritérium | Název | Úroveň | Stav | Kde a jak / proč ne |
| --- | --- | --- | --- | --- |
| 2.1.1 | Keyboard | A | Neověřeno | Stránka používá nativní odkazy. Nutný ruční test. |
| 2.1.2 | No Keyboard Trap | A | Neověřeno | Stránka neobsahuje vlastní zachytávání kláves. Nutný ruční test. |
| 2.1.4 | Character Key Shortcuts | A | Nevztahuje se | Stránka nepoužívá vlastní klávesové zkratky. |
| 2.2.1 | Timing Adjustable | A | Nevztahuje se | Stránka neobsahuje časové limity. |
| 2.2.2 | Pause, Stop, Hide | A | Nevztahuje se | Stránka neobsahuje dlouhodobé automatické animace. |
| 2.3.1 | Three Flashes or Below Threshold | A | Splněno | Stránka neobsahuje blikající obsah. |
| 2.4.1 | Bypass Blocks | A | Neověřeno | Skip link odkazuje na hlavní obsah. Nutný test klávesnicí. |
| 2.4.2 | Page Titled | A | Splněno | Dokument obsahuje výstižný title. |
| 2.4.3 | Focus Order | A | Neověřeno | Pořadí odkazů v HTML je logické. Nutný test klávesnicí. |
| 2.4.4 | Link Purpose (In Context) | A | Splněno | Odkazy mají srozumitelné názvy. |
| 2.4.5 | Multiple Ways | AA | Nevztahuje se | Web obsahuje pouze jednu stránku. |
| 2.4.6 | Headings and Labels | AA | Splněno | Nadpisy vystihují obsah jednotlivých sekcí. |
| 2.4.7 | Focus Visible | AA | Neověřeno | CSS obsahuje focus-visible s výrazným obrysem. Nutný ruční test. |
| 2.4.11 | Focus Not Obscured (Minimum) | AA | Neověřeno | Stránka nemá pevnou překrývající hlavičku. Nutný ruční test. |
| 2.5.1 | Pointer Gestures | A | Nevztahuje se | Nejsou potřeba složitá gesta. |
| 2.5.2 | Pointer Cancellation | A | Splněno | Používají se standardní HTML odkazy. |
| 2.5.3 | Label in Name | A | Splněno | Přístupné názvy odkazů odpovídají jejich textu. |
| 2.5.4 | Motion Actuation | A | Nevztahuje se | Stránka nevyžaduje pohyb zařízení. |
| 2.5.7 | Dragging Movements | AA | Nevztahuje se | Stránka nevyžaduje přetahování prvků. |
| 2.5.8 | Target Size (Minimum) | AA | Splněno | Navigační odkazy mají minimální výšku 2.75rem. Textové odkazy jsou oddělené dostatečnými mezerami. |

### 3 Understandable (srozumitelnost)

| Kritérium | Název | Úroveň | Stav | Kde a jak / proč ne |
| --- | --- | --- | --- | --- |
| 3.1.1 | Language of Page | A | Splněno | Dokument má atribut lang="cs". |
| 3.1.2 | Language of Parts | AA | Nevztahuje se | Obsah je v češtině, kromě vlastních názvů a odborných termínů. |
| 3.2.1 | On Focus | A | Splněno | Zaostření prvků automaticky nemění kontext. |
| 3.2.2 | On Input | A | Nevztahuje se | Stránka neobsahuje vstupní formuláře. |
| 3.2.3 | Consistent Navigation | AA | Nevztahuje se | Web obsahuje pouze jednu stránku. |
| 3.2.4 | Consistent Identification | AA | Nevztahuje se | Web nemá opakované funkce na více stránkách. |
| 3.2.6 | Consistent Help | A | Nevztahuje se | Web nemá opakované mechanismy nápovědy na více stránkách. |
| 3.3.1 | Error Identification | A | Nevztahuje se | Stránka neobsahuje formuláře. |
| 3.3.2 | Labels or Instructions | A | Nevztahuje se | Stránka nevyžaduje zadávání údajů. |
| 3.3.3 | Error Suggestion | AA | Nevztahuje se | Stránka neobsahuje formuláře. |
| 3.3.4 | Error Prevention (Legal, Financial, Data) | AA | Nevztahuje se | Stránka neprovádí platby ani právní operace. |
| 3.3.7 | Redundant Entry | A | Nevztahuje se | Stránka nevyžaduje opakované zadávání údajů. |
| 3.3.8 | Accessible Authentication (Minimum) | AA | Nevztahuje se | Stránka nevyžaduje přihlášení. |

### 4 Robust (robustnost)

| Kritérium | Název | Úroveň | Stav | Kde a jak / proč ne |
| --- | --- | --- | --- | --- |
| 4.1.2 | Name, Role, Value | A | Splněno | Používají se sémantické HTML prvky a přístupné názvy. HTML prošlo validací. |
| 4.1.3 | Status Messages | AA | Nevztahuje se | Stránka neobsahuje dynamické stavové zprávy. |

## Závěr

Automatické testy dopadly úspěšně.
Lighthouse dosáhl 100 bodů za přístupnost.
WAVE nezjistil žádné chyby ani varování.
HTML prošlo validací W3C bez chyb.

Stránka obsahuje všech šest požadovaných typů
CSS media rules a kombinaci dvou nastavení.
Úplná shoda s WCAG 2.2 AA zatím není potvrzena,
protože některé ruční testy zbývá provést.
