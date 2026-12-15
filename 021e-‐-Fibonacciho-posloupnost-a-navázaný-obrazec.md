# Fibonacciho posloupnost a navázaný obrazec (Generátor pseudonáhodných čísel)

Tento studijní materiál navazuje na základní **generátor pseudonáhodných čísel**. Ukazuje, jak z vygenerovaného pole určit počet požadovaných členů **Fibonacciho posloupnosti** (např. podle maximální hodnoty nebo prvního prvku v poli), vygenerovat její členy pomocí iteračního cyklu, vypočítat jejich součet a vykreslit textový obrazec, jehož řádky odpovídají hodnotám posloupnosti.

---

## 1. Zadání úlohy

Navážete na stávající generátor pseudonáhodných čísel (`myRandNumbs` o délce `n`). Program doplňte o následující funkcionality:

1. **Určení počtu členů posloupnosti ($k$) z pole:**
   - Z vygenerovaného pole najděte **maximální hodnotu (`max`)** (případně použijte první prvek pole `myRandNumbs[0]`). Tato hodnota určí **počet členů ($k$)** Fibonacciho posloupnosti, které má program vypočítat.
   - *Ošetření vstupního parametru:* Pokud je `max <= 0`, program upozorní, že pro nekladný počet nelze Fibonacciho posloupnost vygenerovat. Zároveň ošetřete horní hranici (např. `max <= 90`), aby nedošlo k přetečení ani 64bitového celočíselného typu `ulong`.
2. **Výpočet a výpis Fibonacciho posloupnosti:**
   - Vypište prvních $k$ členů Fibonacciho posloupnosti (začínající `0, 1, 1, 2, 3, 5, 8, 13...` nebo `1, 1, 2, 3, 5, 8, 13...` – v tomto vzoru používáme standardní informatickou definici začínající od $F_0 = 0, F_1 = 1$).
   - Vypočítejte **součet všech vypsaných členů** posloupnosti.
3. **Vykreslení obrazce řízeného posloupností (Fibonacciho stupně):**
   - Vykreslete obrazec složený ze znaků `*`, kde každý řádek odpovídá jednomu členu posloupnosti (počet hvězdiček na řádku = hodnota daného Fibonacciho členu; pro `0` se vypíše prázdný řádek nebo pomlčka `-`).
   - *Ošetření šířky obrazce:* Aby se obrazec rozumně vešel do konzole, vykreslujte pouze ty členy (nebo celý obrazec pouze tehdy), dokud hodnota členu nepřesáhne šířku konzole (např. `60` znaků).

---

## 2. Klíčové programátorské principy a záludnosti

### A. Iterační výpočet Fibonacciho posloupnosti (posuv proměnných)
Fibonacciho posloupnost je definována tak, že každý další člen je součtem dvou předchozích:

$$F_0 = 0, \quad F_1 = 1, \quad F_i = F_{i-1} + F_{i-2} \quad (\text{pro } i \ge 2)$$

Pro výpočet v cyklu **nepotřebujeme pole** – stačí nám pamatovat si pouze poslední dvě hodnoty (`prev2` a `prev1`) a v každém kroku je posunout:

```csharp
ulong prev2 = 0; // F(0)
ulong prev1 = 1; // F(1)

// V dalším kroku:
ulong next = prev2 + prev1;
prev2 = prev1;
prev1 = next;
```

### B. Rychlý růst hodnot a přetečení (`ulong`)
Fibonacciho čísla rostou exponenciálně (přibližně jako zlatý řez $\varphi^n \approx 1{,}618^n$):
- Už **$F_{47} = 2\,971\,215\,073$** překročí maximum typu `int` ($2\,147\,483\,647$).
- Typ `ulong` (celá nezáporná čísla do $1{,}84 \cdot 10^{19}$) pojme přesně prvních **94 členů** ($F_0$ až $F_{93}$). Proto v kódu omezujeme horní hranici počtu členů na `k <= 90`.

### C. Ošetření okrajových případů ($k = 1$ a $k = 2$)
Častou chybou začátečníků je vypsat první dva členy (`0; 1;`) natvrdo před cyklem bez kontroly, zda uživatel (nebo `max` z pole) vůbec požaduje alespoň 2 členy. Pokud z pole vyjde `max = 1`, musí program vypsat **pouze jeden člen** (`0;`), nikoliv dva! Vzorový kód proto řeší každý krok jednotně v cyklu od `i = 0` do `k - 1`.

---

## 3. Tipy pro testování programu

| Scénář testování | Doporučené vstupy (`n`, `lowerBound`, `upperBound`) | Co tím ověříte |
| :--- | :--- | :--- |
| **1. Ideální zobrazení posloupnosti i obrazce** | `n = 5`, `lowerBound = 6`, `upperBound = 10` | Maximum v poli vyjde v rozsahu `6` až `10` – vypíše se prvních 6–10 členů (max. hodnota $F_9 = 34 \le 60$) a celý obrazec se kompletně vykreslí. |
| **2. Větší počet členů (oříznutí obrazce)** | `n = 5`, `lowerBound = 12`, `upperBound = 15` | Posloupnost se vypíše celá (až po $F_{14} = 377$), ale obrazec se bezpečně vykreslí jen po člen `55` (další by přesáhl limit 60 znaků). |
| **3. Okrajový stav $k = 1$** | `n = 5`, `lowerBound = -5`, `upperBound = 1` *(když padne max = 1)* | Program musí vypsat pouze jeden jediný člen (`0;`) a součet `0`, nikoliv dva členy. |
| **4. Nekladné maximum ($k \le 0$)** | `n = 5`, `lowerBound = -10`, `upperBound = 0` | Maximum z pole je `0` nebo záporné – program na to upozorní a nevstoupí do cyklu výpočtu. |
| **5. Ochrana proti přetečení ($k > 90$)** | `n = 5`, `lowerBound = 95`, `upperBound = 120` | Maximum překročí bezpečný limit `90` členů pro typ `ulong` – program vypíše varování místo nesmyslných přetečených čísel. |

---

## 4. Vývojový diagram algoritmu

```mermaid
flowchart TD
    Start([Začátek průchodu]) --> Gen["Generování pole myRandNumbs[n]"]
    Gen --> FindMax["Nalezení maxima v poli (k = max)"]
    FindMax --> CheckK{"1 <= k <= 90?"}
    
    CheckK -- Ne --> WarnK["Výpis upozornění:<br/>Počet členů mimo povolený rozsah (1 až 90)"]
    CheckK -- Ano --> InitFib["prev2 = 0; prev1 = 1<br/>sum = 0; i = 0"]
    
    InitFib --> FibCond{"i < k?"}
    FibCond -- Ano --> FibBranch{"i == 0 nebo i == 1?"}
    FibBranch -- "i == 0" --> Set0["current = 0"]
    FibBranch -- "i == 1" --> Set1["current = 1"]
    FibBranch -- "i >= 2" --> SetNext["current = prev2 + prev1<br/>prev2 = prev1; prev1 = current"]
    
    Set0 --> PrintTerm["Vypiš current; sum += current; i++"]
    Set1 --> PrintTerm
    SetNext --> PrintTerm
    PrintTerm --> FibCond
    
    FibCond -- Ne --> PrintSum["Výpis celkového součtu (sum)"]
    PrintSum --> DrawFib["Vykreslení obrazce (Fibonacciho stupně):<br/>Pro i = 0 až k - 1 vykresli current hvězdiček<br/>(pokud current <= 60)"]
    
    WarnK --> Next([Konec průchodu / dotaz na opakování])
    DrawFib --> Next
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
    Console.WriteLine("**** Generátor - Fibonacciho posloupnost ********");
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
    // 1. URČENÍ POČTU ČLENŮ Z MAXIMA POLE A VÝPOČET FIBONACCIHO POSLOUPNOSTI
    // =========================================================================
    int maxVal = myRandNumbs[0];
    for (int i = 1; i < n; i++)
    {
        if (myRandNumbs[i] > maxVal)
        {
            maxVal = myRandNumbs[i];
        }
    }

    Console.WriteLine();
    Console.WriteLine();
    Console.WriteLine("=================================================");
    Console.WriteLine($"Maximum v poli (počet členů Fibonacciho posloupnosti k): {maxVal}");

    // Ověření, že počet členů je kladný a nepřekročí bezpečný rozsah typu ulong (do 90 členů)
    if (maxVal >= 1 && maxVal <= 90)
    {
        int k = maxVal;
        ulong[] fibSequence = new ulong[k]; // Uložíme si členy pro snadné vykreslení obrazce
        ulong sum = 0;

        Console.WriteLine($"Prvních {k} členů Fibonacciho posloupnosti:");
        for (int i = 0; i < k; i++)
        {
            if (i == 0)
            {
                fibSequence[i] = 0;
            }
            else if (i == 1)
            {
                fibSequence[i] = 1;
            }
            else
            {
                fibSequence[i] = fibSequence[i - 1] + fibSequence[i - 2];
            }

            sum += fibSequence[i];
            Console.Write($"{fibSequence[i]}; ");
        }

        Console.WriteLine();
        Console.WriteLine();
        Console.WriteLine($"Součet prvních {k} členů posloupnosti: {sum}");
        Console.WriteLine("=================================================");

        // =====================================================================
        // 2. VYKRESLENÍ OBRAZCE (FIBONACCIHO STUPNĚ PODLE HODNOT ČLENŮ)
        // =====================================================================
        Console.WriteLine();
        Console.WriteLine("Obrazec - Fibonacciho stupně (počet '*' odpovídá hodnotě členu, max. 60 na řádek):");
        Console.WriteLine();

        for (int i = 0; i < k; i++)
        {
            ulong starsCount = fibSequence[i];

            if (starsCount == 0)
            {
                Console.WriteLine($"F({i}) = 0  | (prázdný řádek)");
            }
            else if (starsCount <= 60)
            {
                Console.Write($"F({i}) = {starsCount,-2} | ");
                for (ulong s = 0; s < starsCount; s++)
                {
                    Console.Write("*");
                }
                Console.WriteLine();
            }
            else
            {
                Console.WriteLine($"F({i}) = {starsCount} | ... (hodnota přesahuje šířku konzole 60 znaků, vykreslení ukončeno)");
                break;
            }
        }
    }
    else
    {
        Console.WriteLine($"Fibonacciho posloupnost nelze vypočítat – počet členů ({maxVal}) musí být v rozsahu 1 až 90.");
        Console.WriteLine("=================================================");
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