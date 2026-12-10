# Stupně vítězů – Sestupné řazení a unikátní pořadí

## 1. Cíl úlohy
V této úloze navážeme na generátor pseudonáhodných čísel a bublinkové řazení (**Bubble sort**). Cílem je:
1. Seřadit vygenerované pole **sestupně** (od největšího čísla po nejmenší).
2. Získat ze seřazeného pole **unikátní hodnoty** (duplicitní čísla se nepočítají víckrát).
3. Nechat uživatele zvolit **tři libovolná umístění** (např. 1., 2. a 3. místo, nebo třeba 1., 2. a 4. místo) a vypsat jim odpovídající hodnoty.

> **Příklad logiky pořadí:**
> Máme-li seřazené pole: `14, 14, 13, 13, 13, 12, 12, 9, 9`
> * **1. místo** = `14`
> * **2. místo** = `13`
> * **3. místo** = `12`
> * **4. místo** = `9`

---

## 2. Jak změnit Bubble sort na sestupné řazení?
Při vzestupném řazení jsme chtěli, aby největší prvek „probublal“ na konec pole – proto jsme prvky prohodili, když byl levý prvek **větší** než pravý (`pole[j] > pole[j + 1]`).

U **sestupného řazení** chceme přesný opak: nejmenší prvek musí probublat na konec a největší se musí posouvat směrem k začátku pole (na index `0`). Stačí tedy otočit znaménko v podmínce porovnání:

```csharp
// Vzestupně: if (myRandNumbs[j] > myRandNumbs[j + 1])
// Sestupně:
if (myRandNumbs[j] < myRandNumbs[j + 1])
{
    int tmp = myRandNumbs[j + 1];
    myRandNumbs[j + 1] = myRandNumbs[j];
    myRandNumbs[j] = tmp;
}
```

---

## 3. Odstranění duplicit (získání unikátních hodnot)
Protože je pole již seřazené, všechny stejné hodnoty leží těsně vedle sebe. Toho můžeme elegantně využít k vytvoření pomocného pole `uniqueNumbers` (o maximální možné velikosti `n`):

1. První prvek seřazeného pole (`myRandNumbs[0]`) uložíme rovnou na začátek nového pole `uniqueNumbers[0]` a nastavíme počítadlo unikátních prvků `uniqueCount = 1`.
2. Cyklem `for` projdeme zbytek seřazeného pole od indexu `1` do `n - 1`.
3. Každý prvek porovnáme s jeho levým sousedem (`myRandNumbs[i] != myRandNumbs[i - 1]`). Pokud se **liší**, jde o novou unikátní hodnotu – uložíme ji do `uniqueNumbers[uniqueCount]` a zvýšíme `uniqueCount` o 1.

```csharp
int[] uniqueNumbers = new int[n];
uniqueNumbers[0] = myRandNumbs[0];
int uniqueCount = 1;

for (int i = 1; i < n; i++)
{
    if (myRandNumbs[i] != myRandNumbs[i - 1])
    {
        uniqueNumbers[uniqueCount] = myRandNumbs[i];
        uniqueCount++;
    }
}
```

---

## 4. Převod mezi „místem v pořadí“ a „indexem v poli“
Lidé počítají umístění od jedničky (**1. místo, 2. místo, 3. místo...**), zatímco pole v jazyce C# je indexováno od nuly (**index `0`, index `1`, index `2`...**).

* Pokud uživatel zadá **$k$-té místo**, v poli unikátních hodnot hledáme prvek na indexu `k - 1` (`uniqueNumbers[k - 1]`).
* Platný rozsah vstupu od uživatele je celé číslo z intervalu $\langle 1; \text{uniqueCount} \rangle$. Pokud existují například jen 4 unikátní hodnoty, uživatel nemůže žádat 5. místo.

---

## 5. Kompletní zdrojový kód programu (`Program.cs`)

Níže je kompletní řešení včetně sestupného Bubble sortu, filtrace unikátních hodnot, ošetření uživatelských vstupů a výpisu zvolených stupňů vítězů.

```csharp
string again = "a";

// Řídící cyklus programu
while (again.ToLower() == "a")
{
    Console.Clear();

    // Hlavička programu
    Console.WriteLine("*************************************************");
    Console.WriteLine("******* Stupně vítězů - Bubble sort (DESC) ******");
    Console.WriteLine("*************************************************");
    Console.WriteLine("***************** Tomáš Žižka *******************");
    Console.WriteLine("*************************************************");
    Console.WriteLine();
    Console.WriteLine();

    // 1. Načtení počtu generovaných čísel
    Console.Write("Zadejte počet generovaných čísel (přirozené číslo): ");
    int n;
    while (!int.TryParse(Console.ReadLine(), out n) || n <= 0)
    {
        Console.Write("Nezadali jste přirozené číslo. Zadejte počet čísel znovu: ");
    }

    // 2. Načtení dolní meze
    Console.Write("Zadejte dolní mez (celé číslo): ");
    int lowerBound;
    while (!int.TryParse(Console.ReadLine(), out lowerBound))
    {
        Console.Write("Nezadali jste celé číslo. Zadejte dolní mez znovu: ");
    }

    // 3. Načtení horní meze
    Console.Write("Zadejte horní mez (celé číslo větší nebo rovno hodnotě dolní meze): ");
    int upperBound;
    while (!int.TryParse(Console.ReadLine(), out upperBound) || upperBound < lowerBound)
    {
        Console.Write("Nezadali jste celé číslo větší nebo rovno hodnotě dolní meze. Zadejte horní mez znovu: ");
    }

    // Rekapitulace vstupních hodnot
    Console.WriteLine();
    Console.WriteLine("=================================================");
    Console.WriteLine($"Počet čísel: {n}; Dolní mez: {lowerBound}; Horní mez: {upperBound};");
    Console.WriteLine("=================================================");
    Console.WriteLine();

    // Deklarace pole a generování náhodných čísel
    int[] myRandNumbs = new int[n];
    Random myRandNumb = new Random();

    Console.WriteLine("Vygenerovaná pseudonáhodná čísla: ");
    for (int i = 0; i < myRandNumbs.Length; i++)
    {
        myRandNumbs[i] = myRandNumb.Next(lowerBound, upperBound + 1);
        Console.Write($"{myRandNumbs[i]}; ");
    }

    // =========================================================================
    // Řazení pole algoritmem Bubble sort (SESTUPNĚ)
    // =========================================================================
    for (int i = 0; i < n - 1; i++)
    {
        for (int j = 0; j < n - 1 - i; j++)
        {
            // Sestupné řazení: pokud je levý prvek MENŠÍ než pravý, prohodíme je
            if (myRandNumbs[j] < myRandNumbs[j + 1])
            {
                int tmp = myRandNumbs[j + 1];
                myRandNumbs[j + 1] = myRandNumbs[j];
                myRandNumbs[j] = tmp;
            }
        }
    }

    // Výpis sestupně seřazeného pole
    Console.WriteLine();
    Console.WriteLine();
    Console.WriteLine("=================================================");
    Console.WriteLine("Seřazená čísla (sestupně od největšího):");
    for (int i = 0; i < n; i++)
    {
        Console.Write($"{myRandNumbs[i]}; ");
    }
    Console.WriteLine();
    Console.WriteLine("=================================================");

    // =========================================================================
    // Získání unikátních hodnot ze seřazeného pole (bez duplicit)
    // =========================================================================
    int[] uniqueNumbers = new int[n];
    uniqueNumbers[0] = myRandNumbs[0];
    int uniqueCount = 1;

    for (int i = 1; i < n; i++)
    {
        if (myRandNumbs[i] != myRandNumbs[i - 1])
        {
            uniqueNumbers[uniqueCount] = myRandNumbs[i];
            uniqueCount++;
        }
    }

    Console.WriteLine();
    Console.WriteLine($"Unikátní hodnoty bez duplicit (celkem {uniqueCount}):");
    for (int i = 0; i < uniqueCount; i++)
    {
        Console.Write($"{uniqueNumbers[i]}; ");
    }
    Console.WriteLine();
    Console.WriteLine("=================================================");
    Console.WriteLine();

    // =========================================================================
    // Výběr tří libovolných unikátních míst (stupňů vítězů) uživatelem
    // =========================================================================
    int[] places = new int[3]; // Pole pro uložení 3 zvolených umístění

    for (int i = 0; i < 3; i++)
    {
        Console.Write($"Zadejte {i + 1}. požadované umístění (celé číslo od 1 do {uniqueCount}): ");
        while (!int.TryParse(Console.ReadLine(), out places[i]) || places[i] < 1 || places[i] > uniqueCount)
        {
            Console.Write($"Neplatné umístění. Zadejte číslo v rozsahu 1 až {uniqueCount}: ");
        }
    }

    // Výpis výsledných stupňů vítězů
    Console.WriteLine();
    Console.WriteLine("=================================================");
    Console.WriteLine("Stupně vítězů (unikátní pořadí):");
    for (int i = 0; i < 3; i++)
    {
        int selectedPlace = places[i];
        int valueAtPlace = uniqueNumbers[selectedPlace - 1]; // Převod místa (od 1) na index (od 0)
        Console.WriteLine($"{selectedPlace}. místo: {valueAtPlace}");
    }
    Console.WriteLine("=================================================");

    // Dotaz směrem k uživateli na opakování
    Console.WriteLine();
    Console.WriteLine("Pro opakování programu stiskněte klávesu a. Následně potvrďte klávesou Enter.");
    Console.WriteLine("Jakoukoli jinou klávesou program ukončíte.");
    Console.WriteLine();
    Console.Write("Chcete program spustit znovu? ");
    again = Console.ReadLine() ?? "";
}
```

## 6. Vývojový diagram celého programu

Diagram znázorňuje přesný tok řízení od načtení a ověření vstupů přes generování pole, sestupný Bubble sort a filtraci duplicit až po výběr tří libovolných pozic a cyklus opakování.

```mermaid
flowchart TD
    Start([Začátek programu]) --> InitAgain["again = 'a'"]
    InitAgain --> MainLoop{"again.ToLower() == 'a'?"}
    MainLoop -- Ne --> End([Konec programu])

    MainLoop -- Ano --> Clear["Console.Clear() a výpis hlavičky"]
    Clear --> InN[/"Načti n (while: int.TryParse && n > 0)"/]
    InN --> InLow[/"Načti lowerBound (while: int.TryParse)"/]
    InLow --> InHigh[/"Načti upperBound (while: int.TryParse && upperBound >= lowerBound)"/]

    subgraph Gen ["1. Generování dat"]
        InHigh --> Alloc["int[] myRandNumbs = new int[n]<br/>i = 0"]
        Alloc --> GenCond{"i < myRandNumbs.Length?"}
        GenCond -- Ano --> GenStep["myRandNumbs[i] = Next(lowerBound, upperBound + 1)<br/>Vypiš myRandNumbs[i]; i++"]
        GenStep --> GenCond
    end

    subgraph Sort ["2. Řazení Bubble sort (sestupně)"]
        GenCond -- Ne --> OutInit["i = 0"]
        OutInit --> OutCond{"i < n - 1?"}
        OutCond -- Ano --> InInit["j = 0"]
        InInit --> InCond{"j < n - 1 - i?"}
        InCond -- Ne --> OutInc["i++"]
        OutInc --> OutCond
        InCond -- Ano --> SwapCond{"myRandNumbs[j] < myRandNumbs[j + 1]?"}
        SwapCond -- Ano --> Swap["tmp = myRandNumbs[j + 1]<br/>myRandNumbs[j + 1] = myRandNumbs[j]<br/>myRandNumbs[j] = tmp"]
        SwapCond -- Ne --> InInc["j++"]
        Swap --> InInc
        InInc --> InCond
        OutCond -- Ne --> PrintSorted["Výpis sestupně seřazeného pole"]
    end

    subgraph Filter ["3. Filtrace unikátních hodnot"]
        PrintSorted --> UniqInit["uniqueNumbers = new int[n]<br/>uniqueNumbers[0] = myRandNumbs[0]<br/>uniqueCount = 1; i = 1"]
        UniqInit --> UniqCond{"i < n?"}
        UniqCond -- Ano --> DiffCond{"myRandNumbs[i] != myRandNumbs[i - 1]?"}
        DiffCond -- Ano --> AddUniq["uniqueNumbers[uniqueCount] = myRandNumbs[i]<br/>uniqueCount++"]
        DiffCond -- Ne --> UniqInc["i++"]
        AddUniq --> UniqInc
        UniqInc --> UniqCond
        UniqCond -- Ne --> PrintUniq["Výpis uniqueNumbers (0 až uniqueCount - 1)"]
    end

    subgraph Podium ["4. Stupně vítězů (výběr 3 pozic)"]
        PrintUniq --> PodInInit["places = new int[3]; i = 0"]
        PodInInit --> PodInCond{"i < 3?"}
        PodInCond -- Ano --> ReadPlace[/"Načti places[i]<br/>(while: TryParse && 1 <= places[i] <= uniqueCount)"/]
        ReadPlace --> PodInInc["i++"]
        PodInInc --> PodInCond
        PodInCond -- Ne --> PodOutInit["i = 0"]
        PodOutInit --> PodOutCond{"i < 3?"}
        PodOutCond -- Ano --> PrintPlace["selectedPlace = places[i]<br/>valueAtPlace = uniqueNumbers[selectedPlace - 1]<br/>Vypiš: selectedPlace. místo: valueAtPlace<br/>i++"]
        PrintPlace --> PodOutCond
    end

    PodOutCond -- Ne --> AskAgain[/"Dotaz: Chcete program spustit znovu? (again)"/]
    AskAgain --> MainLoop
```

### Detail: Získání unikátních hodnot ze seřazeného pole

```mermaid
flowchart TD
    S([Vstup: seřazené pole myRandNumbs o délce n]) --> A["uniqueNumbers = new int[n]<br/>uniqueNumbers[0] = myRandNumbs[0]<br/>uniqueCount = 1<br/>i = 1"]
    A --> B{"i < n ?"}
    B -- Ne --> E(["Výstup: pole uniqueNumbers<br/>s platným počtem uniqueCount prvků"])
    B -- Ano --> C{"myRandNumbs[i] != myRandNumbs[i - 1] ?"}
    C -- Ne --> D["i++"]
    C -- Ano --> F["uniqueNumbers[uniqueCount] = myRandNumbs[i]<br/>uniqueCount++"]
    F --> D
    D --> B
```