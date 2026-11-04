# Generování náhodných (přesněji pseudonáhodných) čísel v C#

V programování se často pracuje s náhodnými čísly – například při simulacích, hrách, míchání karet nebo testování.  
Je ale důležité vědět, že většina tzv. „náhodných“ čísel v počítači ve skutečnosti **není úplně náhodná**, ale **pseudonáhodná**.

---

## Co znamená pseudonáhodné číslo

Pseudonáhodná čísla vypadají, jako by byla náhodná, ale ve skutečnosti jsou **vypočítaná podle určitého matematického algoritmu**.  
Tento algoritmus začíná z určitého **počátečního stavu (seed)** a podle něj generuje posloupnost čísel.  
Pokud použijeme stejný seed, dostaneme **vždy naprosto stejnou sekvenci čísel**.

Proto se tato čísla nazývají *pseudonáhodná* – nejsou náhodná v pravém přírodním smyslu, ale chovají se statisticky tak rovnoměrně, že to pro běžné účely nepoznáme.

---

## Generátor náhodných čísel v C#

### 1. Běžné generování s využitím třídy `Random`

Pro běžné programování se v jazyce C# používá třída **`Random`**.

```csharp
// Vytvoření instance generátoru
Random randomNumber = new Random();

// Volitelně s pevným seedem pro testování:
// Random randomNumber = new Random(50);

// Generování celého čísla v zadaném rozsahu od dm do hm:
int x = randomNumber.Next(dm, hm + 1);
```

#### Důležité vlastnosti:
* **Pozor na horní mez (`hm + 1`):** Metoda `Next(min, max)` bere horní mez jako **exkluzivní** (nezahrnuje ji). Pokud chceme vygenerovat číslo včetně horní meze `hm`, musíme jako druhý parametr uvést `hm + 1`.
* **Seed (počáteční stav):**
  * Pokud seed nezadáme (`new Random()`), systém si počáteční hodnotu určí automaticky a výsledky budou při každém běhu programu jiné.
  * Pokud zadáme konkrétní seed (např. `new Random(50)`), program vygeneruje pokaždé **naprosto stejnou řadu čísel**. To je obrovská výhoda při hledání chyb a ladění programu.
* **Výkon:** Algoritmus je čistě matematický, bleskově rychlý a nenáročný na procesor.

---

### 2. Kryptograficky bezpečné generování (`RandomNumberGenerator`)

Pokud vyvíjíme bezpečnostní prvky (např. generování hesel, PIN kódů, šifrovacích klíčů nebo bezpečnostních tokenů), obyčejná třída `Random` nestačí, protože její výstup lze matematicky předpovědět. V takovém případě sáhneme po kryptografickém generátoru:

```csharp
using System.Security.Cryptography;

// Generování kryptograficky silného náhodného čísla
int x = RandomNumberGenerator.GetInt32(dm, hm + 1);
```

#### Důležité vlastnosti:
* Bere entropii (náhodnost) z **vnějších fyzikálních a systémových jevů** – hardwarového šumu, systémových časovačů, přerušení sběrnice nebo dedikovaných hardwarových čipů (TPM moduly).
* Hodnoty jsou **nepředvídatelné** – ani při znalosti předchozích vygenerovaných čísel nelze odhadnout další hodnotu.
* Výpočet je o něco pomalejší než u standardní třídy `Random`.

---

## Shrnutí pro praxi

| Třída | Typ čísel | Rychlost | Typické použití |
| :--- | :--- | :--- | :--- |
| **`Random`** | Pseudonáhodná (*vypočítaná algoritmem*) | Blesková | Pole, hry, simulace hodu kostkou, školní úlohy |
| **`RandomNumberGenerator`** | Kryptograficky silná (*těžko předvídatelná*) | Mírně pomalejší | Hesla, PINy, šifrovací klíče, bankovní tokeny |

### Typické použití ve výuce:
1. **Generování náhodných čísel do pole** (např. pole 10 čísel pro procvičení hledání minima/maxima).
2. **Simulace hodu hrací kostkou** (`randomNumber.Next(1, 7)`).
3. **Výběr náhodného prvku ze seznamu** (`randomNumber.Next(0, pole.Length)`).
4. **Testování algoritmů** s proměnlivými daty bez nutnosti ručního zadávání.

---

## Další zdroje k tématu
- [Algoritmus generování pseudonáhodných čísel (ITnetwork)](https://www.itnetwork.cz/algoritmy/matematicke/algoritmus-generovani-pseudo-nahodnych-cisel)