# Převod z desítkové do nižší číselné soustavy a navázaný obrazec

Tento studijní materiál navazuje na základní **generátor pseudonáhodných čísel**. Ukazuje, jak z vygenerovaného pole vybrat konkrétní prvek (např. **maximum**), převést jeho hodnotu z desítkové soustavy do nižší číselné soustavy (o základu $b \in \langle 2; 9 \rangle$, typicky dvojkové nebo osmičkové) pomocí postupného dělení se zbytkem a využít výsledný zápis pro vykreslení textového obrazce v konzoli.

---

## 1. Zadání úlohy

Navážete na stávající generátor pseudonáhodných čísel (`myRandNumbs` o délce `n`). Program doplňte o následující funkcionality:

1. **Výběr čísla k převodu a volba základu soustavy:**
   - V vygenerovaném poli najděte **maximální hodnotu (`max`)**.
   - Uživatel zadá **základ cílové číselné soustavy (`baseNumber`)** v rozsahu **2 až 9** (např. `2` pro dvojkovou, `8` pro osmičkovou soustavu).
   - *Ošetření vstupních hodnot:* Převod řešte pro nezáporná celá čísla (`max >= 0`; pokud je `max < 0`, program na nemožnost přímého převodu upozorní). Zvlášť ošetřete stav `max == 0`, kdy je výsledkem převodu přímo `"0"`.
2. **Převod z desítkové soustavy (matematicky bez vestavěné funkce `Convert.ToString`):**
   - Pomocí cyklu s celočíselným dělením (`/`) a zbytkem po dělení (`%`) převeďte `max` do zvolené soustavy.
   - Zbytky po dělení ukládejte do pole (nebo textového řetězce) a vypište je **ve správném (obráceném) pořadí**.
   - Zároveň určete **ciferný součet** číslic v nové soustavě (počet jedniček v dvojkovém zápisu / součet cifer).
3. **Vykreslení obrazce řízeného výsledky (Kosočtverec / Diamant):**
   - **Délka zápisu** převedeného čísla (počet cifer v nové soustavě) určí **polovinu výšky / poloměr** obrazce – vykreslete **kosočtverec (diamant)** složený ze znaků `*`.
   - *Ošetření rozměrů:* Obrazec vykreslete pouze tehdy, pokud je počet cifer alespoň `2` a nepřesáhne rozumný limit konzole (`2 <= digitCount <= 20`).

---

## 2. Klíčové programátorské principy a záludnosti

### A. Algoritmus převodu postupným dělením se zbytkem
Při převodu čísla $X$ z desítkové soustavy do soustavy o základu $b$ (např. $b = 2$):
1. Dokud je $X > 0$:
   - Zbytek po dělení `X % b` dá **nejnižší (nejpravější)** číslici v nové soustavě.
   - Celočíselné dělení `X = X / b` zkrátí číslo pro další krok.
2. Protože algoritmus generuje číslice **odzadu (zprava doleva)**, musíme si je uložit (např. do pole `int[] remainders = new int[32]`, protože 32bitový `int` má ve dvojkové soustavě maximálně 31 platných bitů) a na konci je vypsat **pozpátku** (`od indexu count - 1 dolů k 0`).

### B. Zvláštní případ pro nulu (`max == 0`)
Pokud je převáděné číslo rovno `0`, cyklus `while (temp > 0)` by se ani jednou neprovedl a program by nevypisoval nic. Proto musíme nulu ošetřit samostatnou podmínkou (`if (max == 0)`), uložit jednu číslici `0` a nastavit počet cifer na `1`.

### C. Logika obrazce: Kosočtverec (diamant) o poloměru `radius`
Kosočtverec o poloměru `radius` (např. `radius = 4` vytvoří obrazec vysoký $2 \cdot 4 - 1 = 7$ řádků) se skládá ze dvou symetrických částí:
- **Horní rozšiřující se část (`row` od `1` do `radius`):**
  - Mezery: `radius - row`
  - Hvězdičky: `2 * row - 1`
- **Dolní zužující se část (`row` od `radius - 1` dolů k `1`):**
  - Mezery: `radius - row`
  - Hvězdičky: `2 * row - 1`

---

## 3. Tipy pro testování programu

| Scénář testování | Doporučené vstupy (`n`, `lowerBound`, `upperBound`, `baseNumber`) | Co tím ověříte |
| :--- | :--- | :--- |
| **1. Dvojková soustava + kosočtverec** | `n = 5`, `lowerBound = 10`, `upperBound = 30`, `baseNumber = 2` | Maximum vyjde např. `25` (`11001` ve dvojkové soustavě – 5 cifer) a vykreslí se přehledný kosočtverec o poloměru 5 (výška 9 řádků). |
| **2. Osmičková / pětková soustava** | `n = 5`, `lowerBound = 50`, `upperBound = 200`, `baseNumber = 8` | Ověříte funkčnost obecného základu soustavy (např. `100` v desítkové = `144` v osmičkové soustavě). |
| **3. Okrajový stav `max == 0`** | `n = 5`, `lowerBound = 0`, `upperBound = 0`, `baseNumber = 2` | Program nesmí vypsat prázdný výsledek – musí vypsat `0` (délka zápisu 1) a upozornit, že obrazec o poloměru 1 nevykreslí. |
| **4. Záporné maximum (`max < 0`)** | `n = 5`, `lowerBound = -20`, `upperBound = -5`, `baseNumber = 2` | Ověříte ochranu proti záporným číslům – program upozorní, že převod je určen pro nezáporná čísla. |

---

## 4. Vývojový diagram algoritmu

```mermaid
flowchart TD
    Start([Začátek průchodu]) --> Gen["Generování pole myRandNumbs[n]"]
    Gen --> FindMax["Nalezení maxima v poli (max)"]
    FindMax --> CheckSign{"max >= 0?"}
    
    CheckSign -- Ne --> WarnNeg["Výpis upozornění:<br/>Převod je definován pro nezáporná čísla"]
    CheckSign -- Ano --> InBase[/"Načtení základu soustavy baseNumber (2 až 9)"/]
    
    InBase --> CheckZero{"max == 0?"}
    CheckZero -- Ano --> ZeroCase["remainders[0] = 0<br/>digitCount = 1"]
    CheckZero -- Ne --> ConvInit["temp = max; digitCount = 0"]
    
    ConvInit --> ConvCond{"temp > 0?"}
    ConvCond -- Ano --> ConvStep["remainders[digitCount] = temp % baseNumber<br/>temp = temp / baseNumber<br/>digitCount++"]
    ConvStep --> ConvCond
    
    ZeroCase --> PrintConv["Výpis pole remainders pozpátku<br/>(od digitCount - 1 po 0) + součet cifer"]
    ConvCond -- Ne --> PrintConv
    
    PrintConv --> CheckDraw{"2 <= digitCount <= 20?"}
    CheckDraw -- Ne --> WarnDraw["Výpis upozornění:<br/>Délka zápisu mimo rozsah pro obrazec"]
    CheckDraw -- Ano --> DrawDiamond["Vykreslení kosočtverce o poloměru digitCount"]
    
    WarnNeg --> Next([Konec průchodu / dotaz na opakování])
    WarnDraw --> Next
    DrawDiamond --> Next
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
    Console.WriteLine("** Generátor - Převod soustav a kosočtverec *****");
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
    // 1. NALEZENÍ MAXIMA A PŘEVOD DO NIŽŠÍ ČÍSELNÉ SOUSTAVY
    // =========================================================================
    int max = myRandNumbs[0];
    for (int i = 1; i < n; i++)
    {
        if (myRandNumbs[i] > max)
        {
            max = myRandNumbs[i];
        }
    }

    Console.WriteLine();
    Console.WriteLine();
    Console.WriteLine("=================================================");
    Console.WriteLine($"Maximum v poli (číslo k převodu): {max}");

    if (max >= 0)
    {
        // Načtení základu cílové číselné soustavy (2 až 9)
        Console.Write("Zadejte základ nižší číselné soustavy (celé číslo 2 až 9): ");
        int baseNumber;
        while (!int.TryParse(Console.ReadLine(), out baseNumber) || baseNumber < 2 || baseNumber > 9)
        {
            Console.Write("Neplatný základ. Zadejte číslo v rozsahu 2 až 9: ");
        }

        // Pole pro uložení zbytků po dělení (max. 32 cifer pro 32bitový int ve dvojkové soustavě)
        int[] remainders = new int[32];
        int digitCount = 0;
        int temp = max;

        if (temp == 0)
        {
            remainders[0] = 0;
            digitCount = 1;
        }
        else
        {
            while (temp > 0)
            {
                remainders[digitCount] = temp % baseNumber;
                temp = temp / baseNumber;
                digitCount++;
            }
        }

        // Výpis výsledku pozpátku (od nejvyššího řádu k nejnižšímu) a výpočet součtu cifer
        int convertedDigitSum = 0;
        Console.WriteLine();
        Console.Write($"Číslo {max} v soustavě o základu {baseNumber}: ");
        for (int i = digitCount - 1; i >= 0; i--)
        {
            Console.Write(remainders[i]);
            convertedDigitSum += remainders[i];
        }

        Console.WriteLine();
        Console.WriteLine($"Počet cifer v nové soustavě: {digitCount}");
        Console.WriteLine($"Součet cifer v nové soustavě: {convertedDigitSum}");
        Console.WriteLine("=================================================");

        // =====================================================================
        // 2. VYKRESLENÍ OBRAZCE (KOSOČTVEREC PODLE POČTU CIFER V NOVÉ SOUSTAVĚ)
        // =====================================================================
        Console.WriteLine();
        if (digitCount >= 2 && digitCount <= 20)
        {
            int radius = digitCount;
            Console.WriteLine($"Obrazec - kosočtverec (poloměr = počet cifer = {radius}, celková výška = {2 * radius - 1}):");
            Console.WriteLine();

            // Horní polovina kosočtverce (včetně nejširšího prostředního řádku)
            for (int row = 1; row <= radius; row++)
            {
                for (int space = 1; space <= radius - row; space++)
                {
                    Console.Write(" ");
                }
                for (int star = 1; star <= 2 * row - 1; star++)
                {
                    Console.Write("*");
                }
                Console.WriteLine();
            }

            // Dolní polovina kosočtverce
            for (int row = radius - 1; row >= 1; row--)
            {
                for (int space = 1; space <= radius - row; space++)
                {
                    Console.Write(" ");
                }
                for (int star = 1; star <= 2 * row - 1; star++)
                {
                    Console.Write("*");
                }
                Console.WriteLine();
            }
        }
        else
        {
            Console.WriteLine($"Obrazec nelze přehledně vykreslit (počet cifer {digitCount} musí být v rozsahu 2 až 20).");
        }
    }
    else
    {
        Console.WriteLine("Maximum v poli je záporné číslo – převod do nižší soustavy nebyl proveden.");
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