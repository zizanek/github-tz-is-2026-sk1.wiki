# Průměr, medián a navázaný obrazec (Generátor pseudonáhodných čísel)

Tento studijní materiál navazuje na základní **generátor pseudonáhodných čísel** a algoritmus **Bubble sort**. Ukazuje, jak ze vygenerovaného pole vypočítat **aritmetický průměr** a **medián**, a jak tyto výsledky využít jako vstupní parametr pro vykreslení textového obrazce v konzoli.

---

## 1. Zadání úlohy

Navážete na stávající generátor pseudonáhodných čísel (`myRandNumbs` o délce `n`). Program doplňte o následující funkcionality:

1. **Aritmetický průměr:**
   - Vypočítejte průměr všech vygenerovaných čísel v poli.
   - Výsledek vypište přesně na dvě desetinná místa (`F2`) i jako **celočíselnou část** (nebo zaokrouhlenou hodnotu).
2. **Medián:**
   - Pole nejprve seřaďte vzestupně pomocí algoritmu **Bubble sort**.
   - Určete **medián** (prostřední hodnotu seřazeného souboru):
     - Pro **lichý počet prvků** ($n$) je mediánem prvek přesně uprostřed pole.
     - Pro **sudý počet prvků** ($n$) je mediánem aritmetický průměr dvou prostředních prvků.
3. **Vykreslení obrazce řízeného výsledkem:**
   - Celočíselná hodnota **mediánu** určí **výšku** obrazce – **rovnoramenného trojúhelníku**.
   - *Ošetření okrajových případů:* Pokud je medián menší než `2` (např. záporný nebo nula), program obrazec nevykreslí a vypíše informativní upozornění.

---

## 2. Klíčové programátorské principy a záludnosti

### A. Pozor na celočíselné dělení u průměru!
Pokud sečteme prvky pole `int[]` do proměnné typu `int` (nebo `long` kvůli prevenci přetečení) a vydělíme ji počtem prvků `n` (také `int`), C# provede **celočíselné dělení** (desetinnou část zahodí ještě před uložením do proměnné `double`).

* **Špatně:** `double average = sum / n;` *(pokud `sum = 7` a `n = 2`, uloží se `3.0`)*
* **Správně:** `double average = (double)sum / n;` *(přetypováním alespoň jednoho operandu na `double` získáme `3.5`)*

### B. Výpočet mediánu (sudý vs. lichý počet prvků)
Medián lze určit **pouze ze seřazeného pole**. Indexování v C# začíná od `0`:

* **Lichý počet prvků (`n % 2 == 1`):**
  Např. pro `n = 5` (indexy `0, 1, 2, 3, 4`) leží prostřední prvek na indexu `5 / 2 = 2`.
  $$\text{median} = \text{pole}[n / 2]$$

* **Sudý počet prvků (`n % 2 == 0`):**
  Např. pro `n = 6` (indexy `0, 1, 2, 3, 4, 5`) jsou uprostřed prvky na indexech `2` a `3`, tedy `(n / 2) - 1` a `n / 2`.
  $$\text{median} = \frac{\text{pole}[n / 2 - 1] + \text{pole}[n / 2]}{2.0}$$
  *(Dělení číslem `2.0` zajistí desetinný výsledek i v případě, že součet dvou prostředních čísel je lichý.)*

### C. Vykreslení rovnoramenného trojúhelníku o výšce `height`
Na každém řádku $i$ (pro $i = 1, 2, \dots, \text{height}$) vykreslujeme:
1. **Mezery zleva:** počet mezer je $\text{height} - i$
2. **Hvězdičky:** počet hvězdiček je $2 \cdot i - 1$

---

## 3. Vývojový diagram algoritmu

```mermaid
flowchart TD
    Start([Začátek průchodu]) --> Gen["Generování pole myRandNumbs[n]"]
    Gen --> SumLoop["Výpočet součtu prvků (long sum)"]
    SumLoop --> Avg["average = (double)sum / n"]
    Avg --> Sort["Seřazení pole vzestupně (Bubble sort)"]
    Sort --> OddEven{"Je n liché?<br/>(n % 2 == 1)"}
    
    OddEven -- Ano --> MedOdd["median = myRandNumbs[n / 2]"]
    OddEven -- Ne --> MedEven["median = (myRandNumbs[n / 2 - 1] + myRandNumbs[n / 2]) / 2.0"]
    
    MedOdd --> PrintStats["Výpis průměru a mediánu"]
    MedEven --> PrintStats
    
    PrintStats --> HeightCalc["height = (int)median"]
    HeightCalc --> CheckHeight{"height >= 2?"}
    CheckHeight -- Ne --> Warn["Výpis upozornění:<br/>Nelze vykreslit obrazec"]
    CheckHeight -- Ano --> DrawLoop["Vykreslení rovnoramenného trojúhelníku<br/>(vnější cyklus i = 1 až height)"]
    
    Warn --> Next([Konec průchodu / dotaz na opakování])
    DrawLoop --> Next
```

---

## 4. Kompletní vzorový kód (C#)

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
    Console.WriteLine("** Generátor - Průměr, medián a obrazec *********");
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
    // 1. VÝPOČET ARITMETICKÉHO PRŮMĚRU
    // =========================================================================
    // Používáme datový typ long pro součet, aby nedošlo k přetečení při velkém n
    long sum = 0;
    for (int i = 0; i < n; i++)
    {
        sum += myRandNumbs[i];
    }

    // Přetypování na (double) je nutné, aby neproběhlo celočíselné dělení
    double average = (double)sum / n;

    // =========================================================================
    // 2. SEŘAZENÍ POLE (BUBBLE SORT - VZESTUPNĚ) A VÝPOČET MEDIÁNU
    // =========================================================================
    for (int i = 0; i < n - 1; i++)
    {
        for (int j = 0; j < n - 1 - i; j++)
        {
            if (myRandNumbs[j] > myRandNumbs[j + 1])
            {
                int tmp = myRandNumbs[j + 1];
                myRandNumbs[j + 1] = myRandNumbs[j];
                myRandNumbs[j] = tmp;
            }
        }
    }

    // Výpis seřazeného pole pro kontrolu mediánu
    Console.WriteLine();
    Console.WriteLine();
    Console.WriteLine("Seřazená čísla (vzestupně): ");
    for (int i = 0; i < n; i++)
    {
        Console.Write($"{myRandNumbs[i]}; ");
    }

    // Určení mediánu podle parity počtu prvků (sudý vs. lichý počet)
    double median;
    if (n % 2 == 1)
    {
        // Lichý počet prvků: medián je prvek přesně uprostřed
        median = myRandNumbs[n / 2];
    }
    else
    {
        // Sudý počet prvků: průměr dvou prostředních prvků
        median = (myRandNumbs[n / 2 - 1] + myRandNumbs[n / 2]) / 2.0;
    }

    // Výpis statistických výsledků
    Console.WriteLine();
    Console.WriteLine();
    Console.WriteLine("=================================================");
    Console.WriteLine($"Součet prvků: {sum}");
    Console.WriteLine($"Aritmetický průměr: {average:F2} (celá část: {(int)average})");
    Console.WriteLine($"Medián: {median:F2} (celá část: {(int)median})");
    Console.WriteLine("=================================================");

    // =========================================================================
    // 3. VYKRESLENÍ OBRAZCE (ROVNORAMENNÝ TROJÚHELNÍK PODLE MEDIÁNU)
    // =========================================================================
    int height = (int)median; // Celočíselná část mediánu určí výšku obrazce

    Console.WriteLine();
    if (height >= 2)
    {
        Console.WriteLine($"Obrazec - rovnoramenný trojúhelník o výšce {height}:");
        Console.WriteLine();

        // Vnější cyklus řídí řádky (od 1 do height)
        for (int i = 1; i <= height; i++)
        {
            // 1. vnitřní cyklus: vykreslení úvodních mezer pro vycentrování
            for (int space = 1; space <= height - i; space++)
            {
                Console.Write(" ");
            }

            // 2. vnitřní cyklus: vykreslení hvězdiček (1, 3, 5, ..., 2*i - 1)
            for (int star = 1; star <= 2 * i - 1; star++)
            {
                Console.Write("*");
            }

            // Přechod na nový řádek
            Console.WriteLine();
        }
    }
    else
    {
        Console.WriteLine($"Obrazec nelze vykreslit, protože výška z mediánu ({height}) je menší než 2.");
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