# Reverze pole (Generátor pseudonáhodných čísel)

Tento studijní materiál navazuje na základní **generátor pseudonáhodných čísel**. Ukazuje, jak provést **reverzi (otočení) prvků v poli** přímo na místě (tzv. *in-place*) bez nutnosti zakládat druhé pomocné pole, a vysvětluje indexování z obou konců pole i chování algoritmu pro sudý a lichý počet prvků.

---

## 1. Zadání úlohy

Navážete na stávající generátor pseudonáhodných čísel (`myRandNumbs` o délce `n`). Program doplňte o následující funkcionalitu:

- **Reverze pole:** Změňte pořadí prvků v poli tak, aby se první prvek stal posledním, druhý předposledním atd., až po poslední prvek, který se přesune na první pozici.
- **Výpis výsledku:** Vypište původní vygenerované pole a následně pole po provedení reverze.

**Ukázka výstupu:**
```text
Vygenerovaná pseudonáhodná čísla:
3; 12; 7; 0; 11; 9; 2; 14; 4; 14;

Pole po reverzi:
14; 4; 14; 2; 9; 11; 0; 7; 12; 3;
```

---

## 2. Klíčové programátorské principy a záludnosti

### A. Proč cyklus běží jen do poloviny pole (`i < n / 2`)?
Při otáčení pole na místě (*in-place*) prohazujeme vždy **dvojici symetrických prvků** – levý prvek na indexu `i` a pravý prvek na indexu `n - 1 - i`:

* Krok `i = 0`: prohodíme `pole[0]` a `pole[n - 1]`
* Krok `i = 1`: prohodíme `pole[1]` a `pole[n - 2]`
* Krok `i = 2`: prohodíme `pole[2]` a `pole[n - 3]`

**Častá chyba začátečníků:** Pokud by cyklus běžel až do konce pole (`i < n`), v první polovině by se pole otočilo a ve druhé polovině by se všechny prvky prohodily znovu zpět – výsledkem by bylo **původní nezměněné pole**.

### B. Co se stane při sudém vs. lichém počtu prvků (`n`)?
Celočíselné dělení `n / 2` vyřeší oba případy automaticky bez nutnosti psát `if`:
* **Sudý počet prvků (např. `n = 6`):** `6 / 2 = 3`. Prohodí se indexy `(0 ↔ 5)`, `(1 ↔ 4)` a `(2 ↔ 3)`. Otočí se všechny dvojice.
* **Lichý počet prvků (např. `n = 5`):** `5 / 2 = 2`. Prohodí se indexy `(0 ↔ 4)` a `(1 ↔ 3)`. Prostřední prvek na indexu `2` zůstává na svém místě (při otočení se stejně nemění).

### C. Prohození dvou proměnných pomocí pomocné proměnné (`tmp`)
Stejně jako v algoritmu **Bubble sort** nemůžeme hodnoty přepsat přímo, jinak bychom jednu z nich ztratili:

```csharp
int tmp = myRandNumbs[i];               // 1. Záloha levého prvku
myRandNumbs[i] = myRandNumbs[n - 1 - i]; // 2. Přepis levého prvku pravým
myRandNumbs[n - 1 - i] = tmp;            // 3. Uložení zálohy na pravou pozici
```

---

## 3. Tipy pro testování programu

| Scénář testování | Doporučené vstupy (`n`, `lowerBound`, `upperBound`) | Co tím ověříte |
| :--- | :--- | :--- |
| **1. Sudý počet prvků** | `n = 10`, `lowerBound = 0`, `upperBound = 20` | Ověříte, že se prohodí všechny dvojice včetně dvou prostředních prvků (indexy `4` a `5`). |
| **2. Lichý počet prvků** | `n = 7`, `lowerBound = 1`, `upperBound = 50` | Ověříte, že prostřední 4. prvek (index `3`) zůstane přesně uprostřed a krajní prvky se otočí kolem něj. |
| **3. Jednoprvkové pole (`n = 1`)** | `n = 1`, `lowerBound = 5`, `upperBound = 10` | Podmínka `i < 1 / 2` (`0 < 0`) je hned nepravdivá – program bezpečně přeskočí cyklus a vypíše jediný prvek beze změny. |
| **4. Dvouprvkové pole (`n = 2`)** | `n = 2`, `lowerBound = 1`, `upperBound = 10` | Provede se přesně jedna iterace (`i = 0`) a obě čísla si vymění místa. |

---

## 4. Vývojový diagram algoritmu

```mermaid
flowchart TD
    Start([Začátek programu]) --> InitAgain["again = 'a'"]
    InitAgain --> MainLoop{"again.ToLower() == 'a'?"}
    MainLoop -- Ne --> End([Konec programu])

    MainLoop -- Ano --> Inputs["Načtení a validace vstupů:<br/>n > 0, lowerBound, upperBound >= lowerBound"]
    Inputs --> Gen["Alokace myRandNumbs[n]<br/>Generování a výpis původních čísel"]
    
    Gen --> RevInit["i = 0"]
    RevInit --> RevCond{"i < n / 2?"}
    RevCond -- Ano --> Swap["tmp = myRandNumbs[i]<br/>myRandNumbs[i] = myRandNumbs[n - 1 - i]<br/>myRandNumbs[n - 1 - i] = tmp<br/>i++"]
    Swap --> RevCond
    
    RevCond -- Ne --> PrintRev["Výpis pole po reverzi (i = 0 až n - 1)"]
    PrintRev --> AskAgain[/"Dotaz: Chcete program spustit znovu? (again)"/]
    AskAgain --> MainLoop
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
    Console.WriteLine("***** Generátor pseudonáhodných čísel ***********");
    Console.WriteLine("************** Reverze pole *********************");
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
    Console.WriteLine("=================================================");
    Console.WriteLine($"Počet čísel: {n}; Dolní mez: {lowerBound}; Horní mez: {upperBound};");
    Console.WriteLine("=================================================");
    Console.WriteLine();
    Console.WriteLine();

    // Deklarace a alokace pole v paměti
    int[] myRandNumbs = new int[n];

    // Inicializace generátoru náhodných čísel
    // Random myRandNumb = new Random(50); // pevný seed - hodí se pro opakovatelné testování
    Random myRandNumb = new Random();

    // Generování náhodných čísel a jejich uložení do pole
    Console.WriteLine("Vygenerovaná pseudonáhodná čísla: ");
    for (int i = 0; i < myRandNumbs.Length; i++)
    {
        myRandNumbs[i] = myRandNumb.Next(lowerBound, upperBound + 1);
        Console.Write($"{myRandNumbs[i]}; ");
    }

    // =========================================================================
    // REVERZE POLE NA MÍSTĚ (IN-PLACE)
    // =========================================================================
    // Cyklus běží pouze do poloviny délky pole (n / 2), protože v každém kroku
    // prohazujeme dvojici symetrických prvků z levé a pravé strany pole.
    // Pro lichý počet prvků zůstane prostřední prvek na své pozici beze změny.
    for (int i = 0; i < n / 2; i++)
    {
        int tmp = myRandNumbs[i];                // Záloha prvku z levé poloviny
        myRandNumbs[i] = myRandNumbs[n - 1 - i]; // Přesun prvku z pravé poloviny doleva
        myRandNumbs[n - 1 - i] = tmp;            // Uložení zálohy na odpovídající pozici vpravo
    }

    // Výpis pole po provedení reverze
    Console.WriteLine();
    Console.WriteLine();
    Console.WriteLine("=================================================");
    Console.WriteLine("Pole po reverzi:");
    for (int i = 0; i < n; i++)
    {
        Console.Write($"{myRandNumbs[i]}; ");
    }
    Console.WriteLine();
    Console.WriteLine("=================================================");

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