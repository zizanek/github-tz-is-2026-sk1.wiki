# Generování náhodných (přesněji pseudonáhodných) čísel v C#

V programování se často pracuje s náhodnými čísly – například při simulacích, hrách nebo testování.  
Je ale důležité vědět, že většina tzv. „náhodných“ čísel ve skutečnosti **není úplně náhodná**, ale **pseudonáhodná**.

---

## Co znamená pseudonáhodné číslo
Pseudonáhodná čísla vypadají, jako by byla náhodná, ale ve skutečnosti jsou **vypočítaná podle určitého algoritmu**.  
Tento algoritmus začíná z určitého **počátečního stavu (seed)** a podle něj generuje sekvenci čísel.  
Pokud použijeme stejný seed, dostaneme **vždy stejnou sekvenci čísel**.

Proto se tato čísla nazývají *pseudonáhodná* – nejsou náhodná v pravém slova smyslu, ale chovají se tak, že pro většinu běžných účelů to nepoznáme.

---

## Generátor náhodných čísel v C#

V jazyce **C#** se používá třída **Random**, která umožňuje vytvářet náhodné hodnoty v zadaném rozsahu.  
Programátor může určit dolní a horní mez intervalu, případně generovat desetinná čísla.  
Pokud není zadán tzv. seed, generátor si ho vytvoří podle aktuálního času, takže výsledky budou při každém spuštění jiné.

### Generování s využitím třídy `Random`
```csharp

Random randomNumber = new Random();
//Random randomNumber = new Random(50);

int x = randomNumber.Next(dm, hm+1);

```

- Používá **matematický algoritmus** (tzv. pseudonáhodný generátor).  
- Čísla **vypadají náhodně**, ale jsou **plně určena seedem**.  
- Pokud se seed zopakuje, dostaneme **stejnou sekvenci čísel**.  


### Generování s využitím třídy `RandomNumberGenerator`
```csharp
using System.Security.Cryptography;

// Generování kryptograficky silného náhodného čísla
int x = RandomNumberGenerator.GetInt32(dm, hm + 1);
```
- Bere náhodnost z **vnějších fyzikálních jevů** – například z hardwarového šumu, pohybu myši, systémových časů nebo speciálních čipů (TPM, RNG moduly).  
- Tyto zdroje jsou **velmi blízko skutečné náhodě**, ale stále jde o **statisticky řízený proces**, nikoli „čistou“ náhodu v matematickém smyslu.  

## Shrnutí
- **Skutečně náhodná čísla** se v počítači generují obtížně – vyžadují měření fyzikálních jevů (např. šum, radioaktivitu).  
- **Pseudonáhodná čísla** jsou výpočetně snadno dostupná a pro většinu aplikací naprosto dostačující.  
- V C# k tomu slouží třída `Random`, která umožňuje rychlé a jednoduché generování náhodných hodnot.

- „Skutečná“ náhoda (v absolutním smyslu) **prakticky neexistuje** - v softwaru.  
- **`Random`** → pseudonáhodná čísla (*vypočítaná, opakovatelná*).  
- **`RandomNumberGenerator`** → kryptograficky silná pseudonáhodnost (*velmi těžko předvídatelná*).  

Z praktického hlediska je rozdíl hlavně v účelu – pro běžné programování postačí `Random`,  
zatímco `RandomNumberGenerator` se používá tam, kde je potřeba **vyšší bezpečnost a nepředvídatelnost**.

Typické použití (pseudo)náhodných čísel:
- generování náhodných čísel do pole,  
- simulace hodu kostkou,  
- výběr náhodného studenta ze seznamu,  
- testování algoritmů s proměnlivými daty.

---
## Další zdroj k tématu pseudonáhodných čísel
https://www.itnetwork.cz/algoritmy/matematicke/algoritmus-generovani-pseudo-nahodnych-cisel