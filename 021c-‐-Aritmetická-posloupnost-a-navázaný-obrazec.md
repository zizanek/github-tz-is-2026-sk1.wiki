# Aritmetická posloupnost a navázaný obrazec (Generátor pseudonáhodných čísel)

Tento studijní materiál navazuje na základní **generátor pseudonáhodných čísel**. Ukazuje, jak z vygenerovaného pole určit parametry **aritmetické posloupnosti** (první člen $a_1$, diferenci $d$ a počet prvků), vygenerovat její členy, vypočítat jejich součet a využít parametry posloupnosti jako vstupy pro vykreslení textového obrazce v konzoli.

---

## 1. Zadání úlohy

Navážete na stávající generátor pseudonáhodných čísel (`myRandNumbs` o délce `n`). Program doplňte o následující funkcionality:

1. **Určení parametrů aritmetické posloupnosti z pole:**
   - **První člen posloupnosti ($a_1$):** vezměte **první prvek** vygenerovaného pole (`myRandNumbs[0]`).
   - **Diference ($d$):** vezměte **druhý prvek** vygenerovaného pole (`myRandNumbs[1]`). *(Poznámka: V zadání testu může být diference určena i jinak – např. jako rozdíl maxima a minima, nebo jako $n$-tý prvek pole. Pokud je $n < 2$, program na nemožnost určit diferenci z druhého prvku upozorní.)*
   - **Počet členů posloupnosti ($k$):** použijte počet generovaných čísel `n` (nebo jinou hodnotu z pole, např. první prvek). Pro přehlednost zde generujeme **$n$ členů** posloupnosti.
2. **Výpis členů a výpočet součtu posloupnosti:**
   - Pomocí cyklu vypište prvních $n$ členů aritmetické posloupnosti.
   - Vypočítejte **součet všech vypsaných členů** (jak postupným přičítáním v cyklu, tak pro kontrolu i přímým vzorcem).
3. **Vykreslení obrazce řízeného výsledky:**
   - Počet řádků obrazce (výška) bude dán počtem členů `n` a přírůstek šířky na každém řádku bude řízen absolutní hodnotou diference $|d|$ – vykreslete **schody (stupňovitý trojúhelník zarovnaný vlevo)** tvořené znakem `*`.
   - *Ošetření okrajových případů:* Aby se obrazec rozumně vykreslil v konzoli, vykreslete jej pouze tehdy, pokud platí $n \ge 2$, $|d| \ge 1$ a maximální šířka posledního schodu ($n \cdot |d|$) nepřesáhne šířku konzole (např. `maxWidth <= 60`).

---

## 2. Klíčové programátorské principy a záludnosti

### A. Definice aritmetické posloupnosti
Aritmetická posloupnost je posloupnost čísel, ve které je rozdíl dvou po sobě jdoucích členů stále stejný – nazývá se **diference ($d$)**:

* **Rekurentní vztah (vhodný pro cyklus):**
  $$a_{i+1} = a_i + d$$
  Začneme s proměnnou `currentTerm = a1` a v každém průchodu cyklem k ní přičteme `d`.
* **Vzorec pro $i$-tý člen ($i = 1, 2, \dots, n$):**
  $$a_i = a_1 + (i - 1) \cdot d$$
* **Součet prvních $n$ členů ($S_n$):**
  $$S_n = \frac{n \cdot (a_1 + a_n)}{2}$$

### B. Prevence přetečení datového typu (`long`)
Pokud má posloupnost mnoho členů (velké `n`) nebo velkou diferenci `d`, může celkový součet $S_n$ snadno překročit rozsah typu `int` ($2\,147\,483\,647$). Proto proměnné `currentTerm` i `seriesSum` ukládáme do typu `long`.

### C. Ošetření indexu `myRandNumbs[1]` při $n = 1$
Pokud uživatel zadá počet generovaných čísel `n = 1`, pole `myRandNumbs` má délku `1` (platný je pouze index `0`). Pokus o přístup na `myRandNumbs[1]` by okamžitě způsobil pád programu s chybou `IndexOutOfRangeException`. Vždy proto musíme nejprve ověřit podmínku `if (n >= 2)`.

---

## 3. Tipy pro testování programu

| Scénář testování | Doporučené vstupy (`n`, `lowerBound`, `upperBound`) | Co tím ověříte |
| :--- | :--- | :--- |
| **1. Ideální vykreslení schodů** | `n = 6`, `lowerBound = 1`, `upperBound = 4` | Vznikne 6 schodů, přičemž každý schod se rozšíří o 1 až 4 hvězdičky (maximální šířka $6 \cdot 4 = 24 \le 60$). |
| **2. Klesající posloupnost ($d < 0$)** | `n = 5`, `lowerBound = -4`, `upperBound = -1` | Členy posloupnosti klesají (např. `-2; -5; -8; -11; -14`), ale obrazec se díky `Math.Abs(d)` stále korektně vykreslí s kladnou šířkou schodů. |
| **3. Konstantní posloupnost ($d = 0$)** | `n = 5`, `lowerBound = 0`, `upperBound = 0` | Diference je `0` – posloupnost má samé nuly a program vypíše upozornění, že pro nulovou diferenci schody nevykreslí. |
| **4. Příliš široký obrazec** | `n = 15`, `lowerBound = 8`, `upperBound = 12` | Šířka posledního schodu ($n \cdot |d| \ge 120$) překročí limit `60` – ověříte horní ochranu proti zalomení řádků v konzoli. |
| **5. Jednoprvkové pole ($n = 1$)** | `n = 1`, `lowerBound = 5`, `upperBound = 10` | Program nesmí spadnout na `IndexOutOfRangeException` při čtení druhého prvku pole, ale vypíše upozornění. |

---

## 4. Vývojový diagram algoritmu

```mermaid
flowchart TD
    Start([Začátek průchodu]) --> Gen["Generování pole myRandNumbs[n]"]
    Gen --> CheckN{"n >= 2?"}
    
    CheckN -- Ne --> WarnN["Výpis upozornění:<br/>Pro určení diference jsou potřeba alespoň 2 prvky"]
    CheckN -- Ano --> InitSeq["a1 = myRandNumbs[0]<br/>d = myRandNumbs[1]<br/>currentTerm = a1; sum = 0; i = 1"]
    
    InitSeq --> SeqCond{"i <= n?"}
    SeqCond -- Ano --> SeqStep["Vypiš currentTerm<br/>sum += currentTerm<br/>currentTerm += d; i++"]
    SeqStep --> SeqCond
    
    SeqCond -- Ne --> PrintSum["Výpis součtu posloupnosti (sum)"]
    PrintSum --> CalcStep["stepWidth = Math.Abs(d)<br/>maxWidth = n * stepWidth"]
    CalcStep --> CheckDraw{"stepWidth >= 1 && maxWidth <= 60?"}
    
    CheckDraw -- Ne --> WarnDraw["Výpis upozornění:<br/>Rozměry schodů mimo povolený rozsah"]
    CheckDraw -- Ano --> DrawStairs["Vykreslení schodů<br/>(řádek row = 1 až n, počet '*' = row * stepWidth)"]
    
    WarnN --> Next([Konec průchodu / dotaz na opakování])
    WarnDraw --> Next
    DrawStairs --> Next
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
    Console.WriteLine("** Generátor - Aritmetická posloupnost a schody *");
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
    // 1. VÝPOČET A VÝPIS ARITMETICKÉ POSLOUPNOSTI
    // =========================================================================
    Console.WriteLine();
    Console.WriteLine();
    Console.WriteLine("=================================================");

    // Ošetření: pro načtení a1 i diference d potřebujeme v poli alespoň 2 prvky
    if (n >= 2)
    {
        int a1 = myRandNumbs[0]; // První člen posloupnosti (1. prvek pole)
        int d = myRandNumbs[1];  // Diference posloupnosti (2. prvek pole)

        Console.WriteLine($"Parametry posloupnosti: a1 = {a1}; diference d = {d}; počet členů = {n}");
        Console.WriteLine("Členy aritmetické posloupnosti:");

        long currentTerm = a1; // Aktuální člen posloupnosti (long proti přetečení)
        long seriesSum = 0;    // Součet všech vypsaných členů

        for (int i = 1; i <= n; i++)
        {
            Console.Write($"{currentTerm}; ");
            seriesSum += currentTerm;
            currentTerm += d; // Přechod na další člen přičtením diference
        }

        Console.WriteLine();
        Console.WriteLine();
        Console.WriteLine($"Součet prvních {n} členů posloupnosti: {seriesSum}");
        Console.WriteLine("=================================================");

        // =====================================================================
        // 2. VYKRESLENÍ OBRAZCE (SCHODY PODLE POČTU ČLENŮ n A DIFERENCE |d|)
        // =====================================================================
        int stepWidth = Math.Abs(d);     // Přírůstek šířky každého schodu
        int maxWidth = n * stepWidth;    // Šířka posledního (nejdelšího) řádku

        Console.WriteLine();
        if (stepWidth >= 1 && maxWidth <= 60)
        {
            Console.WriteLine($"Obrazec - schody (výška = {n} řádků, šířka schodu = {stepWidth}, max. šířka = {maxWidth}):");
            Console.WriteLine();

            for (int row = 1; row <= n; row++)
            {
                int starsInRow = row * stepWidth;
                for (int col = 1; col <= starsInRow; col++)
                {
                    Console.Write("*");
                }
                Console.WriteLine();
            }
        }
        else
        {
            Console.WriteLine($"Obrazec nelze přehledně vykreslit (šířka schodu = {stepWidth}, maximální šířka = {maxWidth} – povolený rozsah je 1 až 60).");
        }
    }
    else
    {
        Console.WriteLine("Pro určení diference aritmetické posloupnosti je potřeba vygenerovat alespoň 2 čísla (n >= 2).");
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