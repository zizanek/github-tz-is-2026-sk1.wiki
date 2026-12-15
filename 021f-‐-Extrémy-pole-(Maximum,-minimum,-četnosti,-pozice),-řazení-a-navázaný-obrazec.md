# Extrémy pole (Maximum, minimum, četnosti, pozice), řazení a navázaný obrazec

Tento studijní materiál navazuje na základní **generátor pseudonáhodných čísel** a algoritmus **Bubble sort**. Ukazuje, jak v vygenerovaném poli určit **maximum** a **minimum**, spočítat **počet jejich výskytů**, vypsat **všechny jejich pozice** v původním poli, následně pole seřadit a využít zjištěné výsledky pro vykreslení textového obrazce v konzoli.

---

## 1. Zadání úlohy

Navážete na stávající generátor pseudonáhodných čísel (`myRandNumbs` o délce `n`). Program doplňte o následující funkcionality:

1. **Nalezení maxima a minima:**
   - V vygenerovaném poli určete **maximální hodnotu (`max`)** a **minimální hodnotu (`min`)**.
2. **Počet výskytů a všechny pozice extrémů:**
   - Zjistěte, **kolikrát** se hodnota `max` i hodnota `min` v poli vyskytuje.
   - Vypište **všechny pozice** (pořadí v poli číslované od `1`, případně i indexy od `0`), na kterých se `max` a `min` v původním vygenerovaném poli nachází.
3. **Seřazení pole:**
   - Po zjištění pozic extrémů pole seřaďte **sestupně** (od největšího po nejmenší) pomocí algoritmu **Bubble sort** a vypište jej.
4. **Vykreslení obrazce řízeného výsledky (Přesýpací hodiny):**
   - Vykreslete **přesýpací hodiny** složené ze znaků `*`, jejichž **šířka horní i dolní základny** bude dána součtem četností obou extrémů (`maxCount + minCount`, případně hodnotou `max` – zde použijeme `maxCount + minCount`, aby obrazec přímo reagoval na četnosti extrémů).
   - *Ošetření rozměrů:* Obrazec vykreslete pouze tehdy, pokud je šířka v bezpečném rozsahu konzole (`3 <= width <= 40`).

---

## 2. Klíčové programátorské principy a záludnosti

### A. Pořadí kroků: Nejprve pozice, teprve potom řazení!
Častou chybou u zápočtového testu je seřadit pole hned po vygenerování a teprve potom hledat pozice maxima a minima. Po seřazení pole jsou ale prvky přeskládané (maximum je na začátku nebo na konci) a **původní pozice jsou nenávratně ztraceny**.
* **Správný postup:**
  1. Vygenerovat pole.
  2. Najít `max` a `min`.
  3. Projít původní pole, spočítat výskyty a vypsat všechny původní pozice.
  4. Teprve nyní pole seřadit algoritmem Bubble sort.

### B. Inicializace `max` a `min` (nikdy ne nulou!)
Proměnné `max` a `min` nikdy neinicializujeme na `0` (pokud uživatel zadá rozsah `-50` až `-10`, zůstalo by `max = 0`, což vůbec není prvek pole). Vždy je nastavíme na **první prvek pole**:

```csharp
int max = myRandNumbs[0];
int min = myRandNumbs[0];
```

### C. Jak efektivně najít všechny pozice a počty výskytů?
1. **První průchod polem (od indexu `1` do `n - 1`):** Určíme definitivní hodnoty `max` a `min`.
2. **Druhý průchod polem (od indexu `0` do `n - 1`):** Porovnáváme každý prvek `myRandNumbs[i]` s již známým `max` (resp. `min`). Při shodě zvýšíme počítadlo (`maxCount++`) a vypíšeme pozici (`i + 1` pro uživatelské pořadí od 1, nebo `i` pro index v poli).

### D. Logika obrazce: Přesýpací hodiny o šířce `width`
Přesýpací hodiny se skládají ze dvou částí – horní zužující se a dolní rozšiřující se:
- Vzdálenost od okraje (počet úvodních mezer `indent`) se mění symetricky: `0, 1, 2, ..., mid, ..., 2, 1, 0`.
- Počet hvězdiček na každém řádku je: `width - 2 * indent`.
- Pokud je `width` sudé číslo (např. `6`), střed tvoří 2 hvězdičky (`**`); pokud je liché (např. `5`), střed tvoří 1 hvězdička (`*`). Vzorový algoritmus zvládá **obě varianty jednotně**.

---

## 3. Tipy pro testování programu

| Scénář testování | Doporučené vstupy (`n`, `lowerBound`, `upperBound`) | Co tím ověříte |
| :--- | :--- | :--- |
| **1. Více výskytů extrémů + obrazec** | `n = 12`, `lowerBound = 1`, `upperBound = 4` | Malý interval zaručí, že `max` (4) i `min` (1) padnou vícekrát – vypíše se více pozic a součet četností `maxCount + minCount` spolehlivě vykreslí přesýpací hodiny. |
| **2. Všechna čísla stejná (`max == min`)** | `n = 5`, `lowerBound = 7`, `upperBound = 7` | Ověříte hraniční stav, kdy `max` i `min` mají stejnou hodnotu (`7`), stejný počet výskytů (`5`) i stejný seznam pozic (`1; 2; 3; 4; 5;`). |
| **3. Záporná čísla** | `n = 10`, `lowerBound = -20`, `upperBound = -5` | Ověříte, že `max` je skutečně největší záporné číslo (např. `-5`) a nespadne na nesprávnou výchozí nulu. |
| **4. Jednoprvkové pole (`n = 1`)** | `n = 1`, `lowerBound = 10`, `upperBound = 20` | `max == min`, oba počty jsou `1`, pozice je `1` a obrazec o šířce `2` se bezpečně nevykreslí (vypíše upozornění). |

---

## 4. Vývojový diagram algoritmu

```mermaid
flowchart TD
    Start([Začátek průchodu]) --> Gen["Generování pole myRandNumbs[n]"]
    Gen --> InitExt["max = myRandNumbs[0]<br/>min = myRandNumbs[0]<br/>i = 1"]
    
    InitExt --> FindCond{"i < n?"}
    FindCond -- Ano --> CheckMax{"myRandNumbs[i] > max?"}
    CheckMax -- Ano --> SetMax["max = myRandNumbs[i]"]
    CheckMax -- Ne --> CheckMin{"myRandNumbs[i] < min?"}
    SetMax --> CheckMin
    CheckMin -- Ano --> SetMin["min = myRandNumbs[i]"]
    CheckMin -- Ne --> IncFind["i++"]
    SetMin --> IncFind
    IncFind --> FindCond
    
    FindCond -- Ne --> PosPass["Druhý průchod polem (i = 0 až n - 1):<br/>Spočítej maxCount, minCount<br/>a vypiš všechny pozice (i + 1) pro max a min"]
    PosPass --> Sort["Seřazení pole sestupně (Bubble sort)<br/>a výpis seřazeného pole"]
    Sort --> CalcWidth["width = maxCount + minCount"]
    CalcWidth --> DrawCond{"3 <= width <= 40?"}
    
    DrawCond -- Ne --> WarnDraw["Výpis upozornění:<br/>Šířka mimo povolený rozsah (3 až 40)"]
    DrawCond -- Ano --> DrawHourglass["Vykreslení přesýpacích hodin o šířce width"]
    
    WarnDraw --> Next([Konec průchodu / dotaz na opakování])
    DrawHourglass --> Next
```

---

## 5. Kompletní vzorový kód (C#)

```csharp
string again = "a";

// Řídící cyklus programu
// ToLower() převede vstup na malá písmena, takže program pokračuje při zadání "a" i "A"  
// Jakýkoli jiný vstup program ukončí
while (again.ToLower() == "a")
{
    // Vymazání konzole
    Console.Clear();

    // Hlavička programu
    Console.WriteLine("*************************************************");
    Console.WriteLine("** Generátor - Extrémy, řazení a obrazec ********");
    Console.WriteLine("*************************************************");
    Console.WriteLine("***************** Tomáš Žižka *******************");
    Console.WriteLine("*************************************************");
    Console.WriteLine();
    Console.WriteLine();

    // Počet generovaných čísel (větší než nula)
    Console.Write("Zadejte počet generovaných čísel (přirozené číslo): ");
    int n;
    while (!int.TryParse(Console.ReadLine(), out n) || n <= 0)
    {
        Console.Write("Nezadali jste přirozené číslo. Zadejte počet čísel znovu: ");
    }

    // Načtení dolní meze
    Console.Write("Zadejte dolní mez (celé číslo): ");
    int lowerBound;
    while (!int.TryParse(Console.ReadLine(), out lowerBound))
    {
        Console.Write("Nezadali jste celé číslo. Zadejte dolní mez znovu: ");
    }

    // Načtení horní meze
    Console.Write("Zadejte horní mez (celé číslo větší nebo rovno hodnotě dolní meze): ");
    int upperBound;
    while (!int.TryParse(Console.ReadLine(), out upperBound) || upperBound < lowerBound)
    {
        Console.Write("Nezadali jste celé číslo větší nebo rovno hodnotě dolní meze. Zadejte horní mez znovu: ");
    }

    // Rekapitulace zadaných vstupních hodnot
    Console.WriteLine();
    Console.WriteLine("=============================");
    Console.WriteLine($"Počet čísel: {n}; Dolní mez: {lowerBound}; Horní mez: {upperBound};");
    Console.WriteLine("=============================");
    Console.WriteLine();
    Console.WriteLine();

    // Deklarace a alokace pole v paměti
    int[] myRandNumbs = new int[n];

    // Inicializace generátoru náhodných čísel
    Random myRandNumb = new Random();

    // Generování náhodných čísel a jejich uložení do pole
    Console.WriteLine("Vygenerovaná pseudonáhodná čísla: ");
    for (int i = 0; i < myRandNumbs.Length; i++)
    {
        myRandNumbs[i] = myRandNumb.Next(lowerBound, upperBound + 1);
        Console.Write($"{myRandNumbs[i]}; ");
    }

    // =========================================================================
    // 1. NALEZENÍ EXTRÉMŮ (MAXIMUM A MINIMUM) V PŮVODNÍM POLI
    // =========================================================================
    // DŮLEŽITÉ: Extrémy i jejich pozice musíme zjistit PŘED seřazením pole!
    int max = myRandNumbs[0];
    int min = myRandNumbs[0];

    for (int i = 1; i < n; i++)
    {
        if (myRandNumbs[i] > max)
        {
            max = myRandNumbs[i];
        }
        if (myRandNumbs[i] < min)
        {
            min = myRandNumbs[i];
        }
    }

    // =========================================================================
    // 2. ZJIŠTĚNÍ POČTU VÝSKYTŮ A VŠECH POZIC EXTRÉMŮ
    // =========================================================================
    int maxCount = 0;
    int minCount = 0;

    Console.WriteLine();
    Console.WriteLine();
    Console.WriteLine("=================================================");
    Console.WriteLine($"Maximum: {max}");
    Console.Write("Pozice maxima v poli (počítáno od 1): ");
    for (int i = 0; i < n; i++)
    {
        if (myRandNumbs[i] == max)
        {
            maxCount++;
            Console.Write($"{i + 1}; ");
        }
    }
    Console.WriteLine($"\nPočet výskytů maxima: {maxCount}");

    Console.WriteLine("-------------------------------------------------");
    Console.WriteLine($"Minimum: {min}");
    Console.Write("Pozice minima v poli (počítáno od 1): ");
    for (int i = 0; i < n; i++)
    {
        if (myRandNumbs[i] == min)
        {
            minCount++;
            Console.Write($"{i + 1}; ");
        }
    }
    Console.WriteLine($"\nPočet výskytů minima: {minCount}");
    Console.WriteLine("=================================================");

    // =========================================================================
    // 3. SEŘAZENÍ POLE ALGORITMEM BUBBLE SORT (SESTUPNĚ)
    // =========================================================================
    for (int i = 0; i < n - 1; i++)
    {
        for (int j = 0; j < n - 1 - i; j++)
        {
            if (myRandNumbs[j] < myRandNumbs[j + 1])
            {
                int tmp = myRandNumbs[j + 1];
                myRandNumbs[j + 1] = myRandNumbs[j];
                myRandNumbs[j] = tmp;
            }
        }
    }

    Console.WriteLine();
    Console.WriteLine("Seřazená čísla (sestupně od největšího): ");
    for (int i = 0; i < n; i++)
    {
        Console.Write($"{myRandNumbs[i]}; ");
    }
    Console.WriteLine();
    Console.WriteLine("=================================================");

    // =========================================================================
    // 4. VYKRESLENÍ OBRAZCE (PŘESÝPACÍ HODINY PODLE ČETNOSTÍ EXTRÉMŮ)
    // =========================================================================
    int width = maxCount + minCount; // Šířka základny přesýpacích hodin

    Console.WriteLine();
    if (width >= 3 && width <= 40)
    {
        Console.WriteLine($"Obrazec - přesýpací hodiny (šířka základny = maxCount + minCount = {width}):");
        Console.WriteLine();

        // Počet kroků zúžení od kraje ke středu (funguje pro sudou i lichou šířku)
        int halfSteps = (width - 1) / 2;

        // Horní polovina přesýpacích hodin (včetně středu)
        for (int indent = 0; indent <= halfSteps; indent++)
        {
            for (int space = 0; space < indent; space++)
            {
                Console.Write(" ");
            }
            for (int star = 0; star < width - 2 * indent; star++)
            {
                Console.Write("*");
            }
            Console.WriteLine();
        }

        // Dolní polovina přesýpacích hodin (od řádku pod středem zpět k plné šířce)
        for (int indent = halfSteps - 1; indent >= 0; indent--)
        {
            for (int space = 0; space < indent; space++)
            {
                Console.Write(" ");
            }
            for (int star = 0; star < width - 2 * indent; star++)
            {
                Console.Write("*");
            }
            Console.WriteLine();
        }
    }
    else
    {
        Console.WriteLine($"Obrazec nelze přehledně vykreslit (šířka {width} musí být v rozsahu 3 až 40).");
    }

    // Dotaz směrem k uživateli na opakování
    Console.WriteLine();
    Console.WriteLine();
    Console.WriteLine("Pro opakování programu stiskněte klávesu a. Následně potvrďte klávesou Enter. ");
    Console.WriteLine("Jakoukoli jinou klávesou program ukončíte.");
    Console.WriteLine();
    Console.Write("Chcete program spustit znovu? ");
    again = Console.ReadLine() ?? "";
}
```