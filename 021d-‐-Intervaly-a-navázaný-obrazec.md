# Intervaly a navázaný obrazec (Generátor pseudonáhodných čísel)

Tento studijní materiál navazuje na základní **generátor pseudonáhodných čísel**. Ukazuje, jak rozsah vymezený dolní a horní mezí rozdělit na zvolený počet podintervalů, určit četnosti vygenerovaných čísel v jednotlivých intervalech a tyto četnosti vizuálně zobrazit pomocí **horizontálního sloupcového grafu (histogramu)** v konzoli.

---

## 1. Zadání úlohy

Navážete na stávající generátor pseudonáhodných čísel (`myRandNumbs` o délce `n`). Program doplňte o následující funkcionality:

```bash
dotnet new console -o program012a-intervaly
```

1. **Rozsah přirozených (nezáporných) čísel:**
   - Upravte načítání dolní meze tak, aby přijímala **nezáporná celá čísla** (`lowerBound >= 0`).
2. **Zadání počtu intervalů:**
   - Uživatel zadá další vstup: **počet intervalů (`intervalCount`)**, na který se základní rozsah `<lowerBound; upperBound>` rozdělí (přirozené číslo, např. `4`).
   - *Ošetření vstupu:* Počet intervalů musí být alespoň `1` a nesmí být větší než počet všech možných celých čísel v rozsahu (`upperBound - lowerBound + 1`), aby nevznikaly prázdné neplatné meze.
3. **Rozdělení do intervalů a zjištění četností:**
   - Program rozdělí základní interval na `intervalCount` navazujících podintervalů a spočítá, kolik vygenerovaných čísel do každého z nich spadá.
   - Součet četností ze všech intervalů se musí rovnat celkovému počtu generovaných čísel `n`.
4. **Vykreslení obrazce řízeného výsledky (Histogram):**
   - Na základě zjištěných četností v jednotlivých intervalech vykreslete **horizontální sloupcový graf (histogram)**, kde každý řádek představuje jeden interval a počet hvězdiček `*` odpovídá počtu čísel v daném intervalu.
   - *Ošetření šířky obrazce:* Pokud nejvyšší četnost nepřesáhne rozumný limit konzole (např. `maxCount <= 60`), vykreslí se 1 hvězdička za každé číslo. Při větším počtu prvků program na překročení šířky upozorní (případně lze hodnoty škálovat).

---

## 2. Klíčové programátorské principy a záludnosti

### A. Jak rozdělit celočíselný rozsah bez mezer a překryvů?
Při dělení celočíselného intervalu `<lowerBound; upperBound>` (např. `<0; 100>` na `4` části) je klíčové, aby na sebe hranice přesně navazovaly a žádné číslo nevypadlo ani nebylo započítáno dvakrát:

* Celkový počet možných celých čísel v intervalu je:
  $$\text{totalValues} = \text{upperBound} - \text{lowerBound} + 1$$
  *(Pro `<0; 100>` je to $100 - 0 + 1 = 101$ čísel.)*
* Základní šířka jednoho podintervalu je:
  $$\text{baseStep} = \text{totalValues} / \text{intervalCount}$$
* Zbytek po dělení (`remainder = totalValues % intervalCount`) určí, kolik prvních intervalů bude o `1` číslo širších, aby se přesně vyčerpal celý rozsah až po `upperBound` (a u dělitelných případů jako `<0; 100>` pro 4 intervaly vyjde přesně `<0; 25>`, `<26; 50>`, `<51; 75>`, `<76; 100>`).

**Postup pro $k$-tý interval ($k = 0, 1, \dots, \text{intervalCount} - 1$):**
1. Začátek intervalu: `currentStart` (pro $k = 0$ je roven `lowerBound`).
2. Konec intervalu: `currentEnd = currentStart + baseStep - 1 + (k < remainder ? 1 : 0)`.
3. Pro další interval nastavíme: `currentStart = currentEnd + 1`.

### B. Uložení četností do pole (`int[] counts`)
Místo čtyř pevných proměnných (`count1`, `count2`, `count3`, `count4`), které by nefungovaly při volitelném počtu intervalů, deklarujeme pole:

```csharp
int[] intervalCounts = new int[intervalCount];
```
Díky tomu můžeme s výsledky pracovat v cyklu – jak pro výpis tabulky intervalů, tak pro následné vykreslení obrazce.

---

## 3. Tipy pro testování programu

| Scénář testování | Doporučené vstupy (`n`, `lowerBound`, `upperBound`, `intervalCount`) | Co tím ověříte |
| :--- | :--- | :--- |
| **1. Výchozí zadání (4 intervaly)** | `n = 10`, `lowerBound = 0`, `upperBound = 100`, `intervalCount = 4` | Rozsah se rozdělí přesně na `<0-25>`, `<26-50>`, `<51-75>`, `<76-100>` a součet četností dá `10`. |
| **2. Nedělitelný rozsah (např. 3 intervaly)** | `n = 15`, `lowerBound = 1`, `upperBound = 10`, `intervalCount = 3` | 10 čísel se rozdělí bez mezer na `<1-4>`, `<5-7>`, `<8-10>` – žádné číslo nepropadne. |
| **3. Vykreslení histogramu** | `n = 25`, `lowerBound = 1`, `upperBound = 50`, `intervalCount = 5` | Vznikne přehledný 5řádkový sloupcový graf s dostatečným počtem hvězdiček v jednotlivých řádcích. |
| **4. Příliš mnoho intervalů (hraniční stav)** | `n = 10`, `lowerBound = 1`, `upperBound = 5`, `intervalCount = 8` | Nelze rozdělit 5 čísel do 8 celočíselných intervalů – program vstup odmítne a vyžádá si menší počet intervalů. |
| **5. Záporná dolní mez** | `n = 10`, `lowerBound = -5`, `upperBound = 10` | Ověříte validaci pro přirozená / nezáporná čísla (`lowerBound >= 0`). |

---

## 4. Vývojový diagram algoritmu

```mermaid
flowchart TD
    Start([Začátek průchodu]) --> Inputs["Načtení vstupů:<br/>n > 0, lowerBound >= 0, upperBound >= lowerBound<br/>intervalCount (1 až totalValues)"]
    Inputs --> Gen["Generování pole myRandNumbs[n]"]
    Gen --> InitIntervals["totalValues = upperBound - lowerBound + 1<br/>baseStep = totalValues / intervalCount<br/>remainder = totalValues % intervalCount<br/>currentStart = lowerBound; k = 0"]
    
    InitIntervals --> IntCond{"k < intervalCount?"}
    IntCond -- Ano --> CalcBounds["currentEnd = currentStart + baseStep - 1 + (k < remainder ? 1 : 0)<br/>Spočítej prvky v poli v rozsahu <currentStart; currentEnd><br/>Ulož do intervalCounts[k] a vypiš řádek<br/>currentStart = currentEnd + 1; k++"]
    CalcBounds --> IntCond
    
    IntCond -- Ne --> FindMax["Najdi maximum v poli intervalCounts (maxCount)"]
    FindMax --> CheckMax{"maxCount <= 60?"}
    CheckMax -- Ne --> WarnMax["Výpis upozornění:<br/>Příliš mnoho prvků pro vykreslení v konzoli"]
    CheckMax -- Ano --> DrawHist["Vykreslení histogramu:<br/>Pro každý interval k vypiš intervalCounts[k] hvězdiček '*'"]
    
    WarnMax --> Next([Konec průchodu / dotaz na opakování])
    DrawHist --> Next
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
    Console.WriteLine("******* Generátor - Intervaly a histogram *******");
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

    // Načtení dolní meze (řešíme pro přirozená / nezáporná čísla >= 0)
    Console.Write("Zadejte dolní mez (nezáporné celé číslo >= 0): ");
    int lowerBound;
    while (!int.TryParse(Console.ReadLine(), out lowerBound) || lowerBound < 0)
    {
        Console.Write("Nezadali jste nezáporné celé číslo. Zadejte dolní mez znovu: ");
    }

    // Načtení horní meze
    Console.Write("Zadejte horní mez (celé číslo větší nebo rovno hodnotě dolní meze): ");
    int upperBound;
    while (!int.TryParse(Console.ReadLine(), out upperBound) || upperBound < lowerBound)
    {
        Console.Write("Nezadali jste celé číslo větší nebo rovno hodnotě dolní meze. Zadejte horní mez znovu: ");
    }

    // Celkový počet možných celých čísel v zadaném rozsahu
    int totalValues = upperBound - lowerBound + 1;

    // Načtení počtu intervalů (rozšíření úlohy: 1 až totalValues)
    Console.Write($"Zadejte počet intervalů (přirozené číslo od 1 do {totalValues}): ");
    int intervalCount;
    while (!int.TryParse(Console.ReadLine(), out intervalCount) || intervalCount < 1 || intervalCount > totalValues)
    {
        Console.Write($"Neplatný počet intervalů. Zadejte číslo od 1 do {totalValues}: ");
    }

    // Rekapitulace zadaných vstupních hodnot
    Console.WriteLine();
    Console.WriteLine("=================================================");
    Console.WriteLine($"Počet čísel: {n}; Dolní mez: {lowerBound}; Horní mez: {upperBound}; Počet intervalů: {intervalCount}");
    Console.WriteLine("=================================================");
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
    // 1. ROZDĚLENÍ DO INTERVALŮ A ZJIŠTĚNÍ ČETNOSTÍ
    // =========================================================================
    int[] intervalCounts = new int[intervalCount]; // Pole pro uložení počtů čísel v jednotlivých intervalech
    int[] intervalStarts = new int[intervalCount]; // Dolní hranice jednotlivých podintervalů (pro výpis grafu)
    int[] intervalEnds = new int[intervalCount];   // Horní hranice jednotlivých podintervalů (pro výpis grafu)

    int baseStep = totalValues / intervalCount;  // Základní šířka jednoho podintervalu
    int remainder = totalValues % intervalCount; // Zbytek pro rovnoměrné rozdělení nedělitelného rozsahu

    int currentStart = lowerBound;

    Console.WriteLine();
    Console.WriteLine();
    Console.WriteLine("=================================================");
    Console.WriteLine("Rozdělení do intervalů a četnosti:");
    Console.WriteLine("=================================================");

    for (int k = 0; k < intervalCount; k++)
    {
        // Pokud je zbytek po dělení > 0, prvních 'remainder' intervalů bude o 1 číslo širších
        int extra = (k < remainder) ? 1 : 0;
        int currentEnd = currentStart + baseStep - 1 + extra;

        intervalStarts[k] = currentStart;
        intervalEnds[k] = currentEnd;

        // Spočítáme, kolik vygenerovaných čísel spadá do aktuálního podintervalu <currentStart; currentEnd>
        int count = 0;
        for (int i = 0; i < n; i++)
        {
            if (myRandNumbs[i] >= currentStart && myRandNumbs[i] <= currentEnd)
            {
                count++;
            }
        }

        intervalCounts[k] = count;
        Console.WriteLine($"Počet čísel v intervalu <{currentStart}-{currentEnd}>: {count}");

        // Další interval navazuje bezprostředně za koncem aktuálního
        currentStart = currentEnd + 1;
    }

    Console.WriteLine("=================================================");

    // =========================================================================
    // 2. VYKRESLENÍ OBRAZCE (HORIZONTÁLNÍ SLOUPCOVÝ GRAF / HISTOGRAM)
    // =========================================================================
    // Zjistíme nejvyšší četnost, abychom ověřili, že se řádky vejdou do konzole
    int maxCount = 0;
    for (int k = 0; k < intervalCount; k++)
    {
        if (intervalCounts[k] > maxCount)
        {
            maxCount = intervalCounts[k];
        }
    }

    Console.WriteLine();
    if (maxCount <= 60)
    {
        Console.WriteLine("Obrazec - horizontální histogram četností:");
        Console.WriteLine();

        for (int k = 0; k < intervalCount; k++)
        {
            // Zarovnaný popisek intervalu na pevnou šířku 14 znaků
            string label = $"<{intervalStarts[k]}-{intervalEnds[k]}>";
            Console.Write($"{label,-14} | ");

            // Vykreslení tolika hvězdiček, kolik je čísel v daném intervalu
            for (int star = 0; star < intervalCounts[k]; star++)
            {
                Console.Write("*");
            }

            Console.WriteLine($" ({intervalCounts[k]})");
        }
    }
    else
    {
        Console.WriteLine($"Histogram nelze přehledně vykreslit, protože nejvyšší četnost ({maxCount}) přesahuje limit 60 znaků na řádek.");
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