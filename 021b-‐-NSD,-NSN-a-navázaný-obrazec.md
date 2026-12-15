# NSD, NSN a navázaný obrazec (Generátor pseudonáhodných čísel)

Tento studijní materiál navazuje na základní **generátor pseudonáhodných čísel**. Ukazuje, jak z vygenerovaného pole vybrat konkrétní prvky (např. maximum a minimum, nebo první a poslední prvek), vypočítat jejich **největší společný dělitel (NSD)** pomocí **Euklidova algoritmu**, následně **nejmenší společný násobek (NSN)** a oba výsledky využít jako rozměry pro vykreslení textového obrazce v konzoli.

---

## 1. Zadání úlohy

Navážete na stávající generátor pseudonáhodných čísel (`myRandNumbs` o délce `n`). Program doplňte o následující funkcionality:

1. **Výběr dvou vstupních čísel z pole:**
   - Z vygenerovaného pole určete **první prvek** (`myRandNumbs[0]`) a **poslední prvek** (`myRandNumbs[n - 1]`). *(Poznámka: V zadání testu mohou být vstupy určeny i jinak – např. maximum a minimum pole, nebo konkrétní unikátní pořadí.)*
2. **Výpočet NSD a NSN:**
   - Pomocí **Euklidova algoritmu** (bez použití hotových knihovních funkcí) vypočítejte **největší společný dělitel (NSD)** obou vybraných čísel.
   - Z vypočítaného NSD určete **nejmenší společný násobek (NSN)**.
   - *Ošetření okrajových případů:* NSD a NSN počítejte pro kladná přirozená čísla (u záporných čísel použijte absolutní hodnotu `Math.Abs()`; pokud je alespoň jedno z čísel rovno `0`, program na to upozorní a výpočet neprovede).
3. **Vykreslení obrazce řízeného výsledky:**
   - Vypočítané **NSD** určí **šířku** obrazce a vypočítané **NSN** určí **výšku** obrazce – **dutého obdélníku** tvořeného znakem `*`.
   - *Ošetření rozměrů:* Aby se obrazec rozumně vykreslil v konzoli, vykreslete jej pouze tehdy, pokud jsou oba rozměry alespoň `2` a výška nepřesáhne rozumný limit konzole (např. `NSN <= 40`).

---

## 2. Klíčové programátorské principy a záludnosti

### A. Euklidův algoritmus pro výpočet NSD
Euklidův algoritmus je jedním z nejstarších a nejefektivnějších algoritmů v informatice. Funguje ve dvou variantách – pro praxi v C# je nejrychlejší **varianta se zbytkem po dělení (`%`)**:

1. Dokud druhé číslo $b \neq 0$:
   - Uložíme si zbytek po dělení: `remainder = a % b`
   - Do proměnné `a` přesuneme hodnotu `b`
   - Do proměnné `b` přesuneme `remainder`
2. Ve chvíli, kdy je $b = 0$, je hledaným **NSD** hodnota v proměnné `a`.

> **Důležité:** Protože algoritmus během výpočtu přepisuje původní hodnoty proměnných `a` a `b`, musíme si před začátkem cyklu **uložit jejich zálohy** (nebo pracovat s pomocnými proměnnými `tempA`, `tempB`), abychom je mohli následně použít pro výpočet NSN.

### B. Výpočet NSN a prevence přetečení (`long`)
Nejmenší společný násobek dvou přirozených čísel souvisí s jejich největším společným dělitelem podle vztahu:

$$\text{NSN}(a, b) = \frac{a \cdot b}{\text{NSD}(a, b)}$$

**Programátorská záludnost:** Pokud vynásobíme dvě větší čísla typu `int` (např. $50\,000 \cdot 60\,000 = 3\,000\,000\,000$), výsledek překročí maximum typu `int` ($2\,147\,483\,647$) a dojde k **přetečení (overflow)**. Proto součin přetypujeme na `long` a navíc dělíme ještě před finálním násobením:

```csharp
long lcm = ((long)a / gcd) * b;
```
*(Protože `gcd` je společný dělitel obou čísel, podíl `a / gcd` je vždy beze zbytku a mezivýsledek se zbytečně nezvětšuje.)*

### C. Vykreslení dutého obdélníku (šířka `width`, výška `height`)
Pro každý řádek `row` (od `1` do `height`) a každý sloupec `col` (od `1` do `width`):
- Vypíšeme znak `*`, pokud jsme na **okraji** obrazce (`row == 1 || row == height || col == 1 || col == width`).
- Jinak (uvnitř obrazce) vypíšeme mezeru `" "`.

---

## 3. Vývojový diagram algoritmu

```mermaid
flowchart TD
    Start([Začátek průchodu]) --> Gen["Generování pole myRandNumbs[n]"]
    Gen --> Pick["a = Math.Abs(myRandNumbs[0])<br/>b = Math.Abs(myRandNumbs[n - 1])"]
    Pick --> CheckZero{"a > 0 && b > 0?"}
    
    CheckZero -- Ne --> ZeroWarn["Výpis upozornění:<br/>Nelze určit NSD a NSN pro nulu"]
    CheckZero -- Ano --> InitEuclid["tempA = a; tempB = b"]
    
    InitEuclid --> EuclidCond{"tempB != 0?"}
    EuclidCond -- Ano --> EuclidStep["remainder = tempA % tempB<br/>tempA = tempB<br/>tempB = remainder"]
    EuclidStep --> EuclidCond
    
    EuclidCond -- Ne --> CalcResults["gcd = tempA<br/>lcm = ((long)a / gcd) * b"]
    CalcResults --> PrintRes["Výpis NSD a NSN"]
    
    PrintRes --> CheckRect{"gcd >= 2 && lcm >= 2 && lcm <= 40?"}
    CheckRect -- Ne --> RectWarn["Výpis upozornění:<br/>Rozměry mimo rozsah pro vykreslení"]
    CheckRect -- Ano --> DrawRect["Vykreslení dutého obdélníku<br/>(šířka = gcd, výška = lcm)"]
    
    ZeroWarn --> Next([Konec průchodu / dotaz na opakování])
    RectWarn --> Next
    DrawRect --> Next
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
    Console.WriteLine("** Generátor - NSD, NSN a dutý obdélník *********");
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
    // 1. VÝBĚR VSTUPNÍCH HODNOT A VÝPOČET NSD + NSN (EUKLIDŮV ALGORITMUS)
    // =========================================================================
    // Pro výpočet použijeme první a poslední prvek pole (převedené na kladnou hodnotu)
    int firstNumber = Math.Abs(myRandNumbs[0]);
    int lastNumber = Math.Abs(myRandNumbs[n - 1]);

    Console.WriteLine();
    Console.WriteLine();
    Console.WriteLine("=================================================");
    Console.WriteLine($"Vstupní čísla z pole: 1. prvek = {myRandNumbs[0]}, poslední prvek = {myRandNumbs[n - 1]}");

    // NSD a NSN počítáme pouze pro kladná přirozená čísla (> 0)
    if (firstNumber > 0 && lastNumber > 0)
    {
        // Záloha původních hodnot pro následný výpočet NSN
        int tempA = firstNumber;
        int tempB = lastNumber;

        // Euklidův algoritmus pomocí zbytku po celočíselném dělení (%)
        while (tempB != 0)
        {
            int remainder = tempA % tempB;
            tempA = tempB;
            tempB = remainder;
        }

        int gcd = tempA; // Největší společný dělitel (NSD)

        // Nejmenší společný násobek (NSN) - dělíme před násobením a používáme long proti přetečení
        long lcm = ((long)firstNumber / gcd) * lastNumber;

        Console.WriteLine($"NSD({firstNumber}, {lastNumber}) = {gcd}");
        Console.WriteLine($"NSN({firstNumber}, {lastNumber}) = {lcm}");
        Console.WriteLine("=================================================");

        // =====================================================================
        // 2. VYKRESLENÍ OBRAZCE (DUTÝ OBDÉLNÍK: ŠÍŘKA = NSD, VÝŠKA = NSN)
        // =====================================================================
        Console.WriteLine();
        if (gcd >= 2 && lcm >= 2 && lcm <= 40)
        {
            int width = gcd;
            int height = (int)lcm;

            Console.WriteLine($"Obrazec - dutý obdélník (šířka = {width}, výška = {height}):");
            Console.WriteLine();

            for (int row = 1; row <= height; row++)
            {
                for (int col = 1; col <= width; col++)
                {
                    // Hvězdičku vykreslíme pouze na okrajích obdélníku
                    if (row == 1 || row == height || col == 1 || col == width)
                    {
                        Console.Write("*");
                    }
                    else
                    {
                        Console.Write(" ");
                    }
                }
                Console.WriteLine();
            }
        }
        else
        {
            Console.WriteLine($"Obrazec nelze přehledně vykreslit (šířka = {gcd}, výška = {lcm} – povolený rozsah je 2 až 40).");
        }
    }
    else
    {
        Console.WriteLine("NSD a NSN nelze určit, protože alespoň jedno ze vstupních čísel je nula.");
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