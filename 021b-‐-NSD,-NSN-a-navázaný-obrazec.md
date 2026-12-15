# NSD, NSN a navázaný obrazec (Generátor pseudonáhodných čísel)

Tento studijní materiál navazuje na základní **generátor pseudonáhodných čísel**. Ukazuje, jak z vygenerovaného pole vybrat konkrétní prvky (např. první a poslední prvek), vypočítat jejich **největší společný dělitel (NSD)** pomocí **Euklidova algoritmu**, následně **nejmenší společný násobek (NSN)** a oba výsledky využít jako rozměry pro vykreslení textového obrazce v konzoli.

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
   - *Ošetření rozměrů:* Aby se obrazec rozumně vykreslil v konzoli, vykreslete jej pouze tehdy, pokud jsou oba rozměry alespoň `2` ($\text{NSD} \ge 2$ a $\text{NSN} \ge 2$) a výška nepřesáhne rozumný limit konzole (např. $\text{NSN} \le 40$).

---

## 2. Klíčové programátorské principy a záludnosti

### A. Euklidův algoritmus pro výpočet NSD
Euklidův algoritmus funguje ve dvou variantách – pro praxi v C# je nejrychlejší **varianta se zbytkem po dělení (`%`)**:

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

## 3. Tipy pro testování programu

Protože se vstupní čísla generují náhodně, velmi snadno nastane situace, kdy jsou dvě náhodná čísla **nesoudělná** ($\text{NSD} = 1$, což nevykreslí dutý obdélník se šířkou $\ge 2$) nebo mají naopak příliš velký společný násobek ($\text{NSN} > 40$). Při testování svého řešení vyzkoušejte tyto konkrétní scénáře:

| Scénář testování | Doporučené vstupy (`n`, `lowerBound`, `upperBound`) | Co tím ověříte |
| :--- | :--- | :--- |
| **1. Ideální vykreslení obrazce** | `n = 5`, `lowerBound = 4`, `upperBound = 12` *(případně `2` až `10`)* | Malý rozsah s větším podílem sudých čísel zvýší pravděpodobnost, že $\text{NSD} \ge 2$ (např. `2`, `4`, `6`) a zároveň $\text{NSN} \le 40$ (např. $\text{NSD}(6, 12) = 6$, $\text{NSN}(6, 12) = 12$). |
| **2. Nesoudělná čísla ($\text{NSD} = 1$)** | `n = 5`, `lowerBound = 7`, `upperBound = 13` | Ověříte, že pro čísla s $\text{NSD} = 1$ (např. `7` a `11`) program správně vypíše `NSD = 1`, `NSN = 77` a obrazec **nevykreslí** (vypíše upozornění). |
| **3. Příliš velký obrazec ($\text{NSN} > 40$)** | `n = 5`, `lowerBound = 20`, `upperBound = 40` | I když vyjdou soudělná čísla (např. `24` a `36` mají $\text{NSD} = 12$), jejich $\text{NSN} = 72$ překročí limit `40` – ověříte horní ochranu konzole. |
| **4. Hraniční stav s nulou** | `n = 5`, `lowerBound = 0`, `upperBound = 2` | Jakmile padne na první nebo poslední pozici `0`, program nesmí spadnout na dělení nulou (`DivideByZeroException`), ale vypíše chybovou hlášku. |
| **5. Záporná čísla** | `n = 5`, `lowerBound = -12`, `upperBound = -4` | Ověříte správnou funkci `Math.Abs()` – NSD i NSN musí vyjít kladné a obrazec se korektně vykreslí. |

> **Tip pro rychlé ladění:** Pokud se vám nedaří náhodně trefit kombinaci pro vykreslení obrazce, dočasně si v kódu přepněte generátor na pevný *seed* (např. `Random myRandNumb = new Random(50);`) nebo si zadejte `lowerBound = 6` a `upperBound = 6` (pak vyjde $\text{NSD}(6, 6) = 6$ a $\text{NSN}(6, 6) = 6$ na první pokus). Před odevzdáním nezapomeňte vrátit standardní `new Random()`.

---

## 4. Vývojový diagram algoritmu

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