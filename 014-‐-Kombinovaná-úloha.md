# Kombinovaná úloha (Zkušební zadání před zápočtovým testem)

Tento studijní materiál spojuje dílčí algoritmy do jednoho uceleného programu, který svým rozsahem a strukturou odpovídá zadání zápočtového testu. Program navazuje na základní **generátor pseudonáhodných čísel** a kombinuje hledání extrémů a jejich pozic, řazení pole algoritmem **Shaker sort** (v kódu je v komentáři připraven i klasický **Bubble sort**), práci s unikátním pořadím (odstranění duplicit), výpočet mediánu, převod do dvojkové soustavy a vykreslení složeného obrazce (kříže).

---

## 1. Zadání úlohy

Na základě vygenerovaného pole pseudonáhodných čísel o délce $n$ z intervalu $\langle \text{dm}; \text{hm} \rangle$ realizujte následující kroky:

1. **Extrémy a jejich pozice:** Určete **maximum** a **minimum** a vypište **všechny jejich pozice** (indexy od `0`) v původním vygenerovaném poli.
2. **Seřazení pole:** Pole seřaďte **sestupně** (od největšího po nejmenší) – primárně algoritmem **Shaker sort** (případně **Bubble sort**).
3. **Unikátní pořadí:** Ze seřazeného pole určete **druhé, třetí a čtvrté největší číslo** (duplicitní hodnoty se do pořadí započítávají pouze jednou).
4. **Medián:** Určete **medián** vygenerovaných čísel.
5. **Převod do dvojkové soustavy:** **Čtvrté největší číslo** převeďte z desítkové soustavy do **binární (dvojkové) soustavy** bez použití vestavěných převodních funkcí.
6. **Obrazec (kříž):** Vykreslete symetrický obrazec složený ze znaků `* ` (hvězdička s mezerou), jehož **výška = medián** a **šířka = třetí největší číslo**.

**Ukázka požadovaného chování (pro vstup `n = 15, dm = 0, hm = 10`):**
```text
Náhodně vygenerovaná čísla jsou: 5, 1, 5, 9, 7, 6, 6, 5, 8, 9, 1, 3, 4, 9, 8
-----
Maximum: 9, všechny pozice maxima: 3; 9; 13
Minimum: 1, všechny pozice minima: 1; 10
-----
Pole po seřazení algoritmem Shaker sort:
9, 9, 9, 8, 8, 7, 6, 6, 5, 5, 5, 4, 3, 1, 1
-----
Druhé největší číslo: 8
Třetí největší číslo: 7
Čtvrté největší číslo: 6
-----
Medián generovaných čísel = 6
-----
Čtvrté největší číslo převedené do binární soustavy: 6(2) = 110
-----
Obrazec – výška = medián (6) ; šířka = třetí největší číslo (7)
    * * *
    * * *
* * * * * * *
* * * * * * *
    * * *
    * * *
```

---

## 2. Podrobný rozbor klíčových částí programu

### A. Jak funguje sestupný Shaker sort (obousměrné probublávání)?
**Shaker sort** (koktejlové řazení) je vylepšením Bubble sortu. Zatímco Bubble sort probublává prvky vždy jen jedním směrem (zleva doprava), Shaker sort střídá směr v každém průchodu a z obou stran zužuje neseřazený úsek pole vymezený indexy `left` a `right`:

1. **Průchod zleva doprava (`i` od `left` do `right - 1`):** Nejmenší prvek v neseřazené části probublá úplně **doprava**. Poté zmenšíme pravou hranici (`right--`).
2. **Průchod zprava doleva (`i` od `right` dolů k `left + 1`):** Největší prvek v neseřazené části probublá úplně **doleva**. Poté zvětšíme levou hranici (`left++`).
3. **Optimalizace pomocí `swapped`:** Pokud během průchodu neproběhla ani jedna výměna (`swapped == false`), je pole již kompletně seřazené a cyklus okamžitě končí.

*(V kódu níže je hned pod Shaker sortem připravený i zakomentovaný klasický **Bubble sort**, aby si studenti mohli oba přístupy snadno porovnat.)*

### B. Jak funguje hledání 2., 3. a 4. největšího čísla (práce s duplicitami)?
Pokud je seřazené pole například `9, 9, 9, 8, 8, 7, 6...`, nemůžeme vzít jednoduše prvky na indexech `1`, `2` a `3`, protože na nich leží stále stejné číslo `9` a `8`. Potřebujeme najít **unikátní pořadí**.

V kódu k tomu využíváme **jediný průchod seřazeným polem** pomocí dvou pomocných proměnných:
* `uniqueCount` – počítá, kolikáté **různé** číslo od začátku pole jsme právě potkali (`1` = největší, `2` = druhé největší, `3` = třetí největší, `4` = čtvrté největší).
* `lastValue` – pamatuje si hodnotu posledního unikátního čísla, abychom poznali, kdy se hodnota v poli skutečně změnila (`numbs[i] != lastValue`).

**Trasování průchodu pro pole `9, 9, 9, 8, 8, 7, 6`:**

| Index `i` | Prvek `numbs[i]` | Platí `numbs[i] != lastValue`? | Nové `uniqueCount` | Nové `lastValue` | Akce |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `0` | `9` | **Ano** (`9 != int.MinValue`) | `1` | `9` | Největší číslo (ignorujeme, hledáme od 2.) |
| `1` | `9` | Ne (`9 == 9`) | `1` | `9` | Duplicita – přeskočíme |
| `2` | `9` | Ne (`9 == 9`) | `1` | `9` | Duplicita – přeskočíme |
| `3` | `8` | **Ano** (`8 != 9`) | `2` | `8` | Uložíme **`second = 8`** |
| `4` | `8` | Ne (`8 == 8`) | `2` | `8` | Duplicita – přeskočíme |
| `5` | `7` | **Ano** (`7 != 8`) | `3` | `7` | Uložíme **`third = 7`** |
| `6` | `6` | **Ano** (`6 != 7`) | `4` | `6` | Uložíme **`fourth = 6`** |

> **Tip pro zápočtový test – libovolné $k$-té největší nebo nejmenší číslo:**  
> Tento algoritmus je zcela obecný. Pokud se v zadání objeví požadavek najít třeba **7. nebo 8. největší** unikátní číslo, stačí změnit jediné číslo v podmínce:
> ```csharp
> if (uniqueCount == 8)
> {
>     eighth = numbs[i];
>     break; // Jakmile najdeme hledané pořadí, cyklus rovnou ukončíme
> }
> ```
> A u výpisu ověřit `if (uniqueCount >= 8)` (aby v poli vůbec existovalo alespoň 8 různých hodnot).  
> Pokud zadání naopak požaduje **$k$-té nejmenší** číslo, stačí pole seřadit **vzestupně** (od nejmenšího po největší) a použít úplně stejný kód.

> **Pozor na okrajový případ:** Pokud uživatel vygeneruje příliš málo unikátních hodnot (např. při vstupu `dm = 5, hm = 6` existují v poli maximálně dvě různá čísla), hodnota `uniqueCount` nikdy nedosáhne `3`, `4` nebo `8`. Vzorový kód proto kontroluje `uniqueCount >= 4` (resp. `>= 3`), aby program nepracoval s neplatnou nulou.

### C. Převod do dvojkové soustavy skládáním řetězce zleva
Zde je využit zápis pomocí textového řetězce `string bin = ""`:
```csharp
bin = (x % 2) + bin;
```
Tím, že nový zbytek `(x % 2)` přičítáme **před** dosavadní řetězec `bin` (nikoliv za něj), se číslice rovnou řadí ve správném pořadí od nejvyššího řádu k nejnižšímu.

### D. Geometrie obrazce (kříž o výšce `height` a šířce `width`)
Obrazec se dělí svisle na tři pásma podle proměnné `part = height / 3`:
1. **Horní rameno (`i < part`):** vykreslí zúžený střední sloupec odsazený zleva o `indent` dvojic mezer.
2. **Prostřední příčka (`i < height - part`):** vykreslí plnou šířku `width` hvězdiček.
   - *Pro sudou výšku (např. `height = 6`, `part = 2`):* horní část má 2 řádky (`0, 1`), prostřední část 2 řádky (`2, 3`), dolní část 2 řádky (`4, 5`).
   - *Pro lichou výšku (např. `height = 7`, `part = 2`):* horní část má 2 řádky (`0, 1`), prostřední část 3 řádky (`2, 3, 4`), dolní část 2 řádky (`5, 6`).
3. **Dolní rameno (`else`):** stejné jako horní rameno.

Vodorovně se šířka středního sloupce (`smallWidth`) přizpůsobuje paritě celkové šířky `width`, aby byl kříž vždy symetrický:
- Pro **sudou šířku** (např. `width = 6`) má střední sloupec **2 hvězdičky** (`smallWidth = 2`, odsazení `(6 - 2) / 2 = 2`).
- Pro **lichou šířku** (např. `width = 7`) má střední sloupec **3 hvězdičky** (`smallWidth = 3`, odsazení `(7 - 3) / 2 = 2`).

### E. Zkrácený zápis podmínky – ternární operátor (`? :`)
V kódu při výpisu 2., 3. a 4. největšího čísla narazíte na jednořádkový zápis se znaky `?` a `:`:

```csharp
Console.WriteLine(uniqueCount >= 2 ? $"Druhé největší číslo: {second}" : "Druhé největší číslo v poli neexistuje.");
```

Tomuto zápisu se říká **ternární operátor** (protože pracuje se třemi částmi) a jde pouze o **zkrácený zápis klasického `if – else`**, který vrací jednu ze dvou hodnot přímo dovnitř příkazu:

```text
podmínka ? hodnota_když_platí_(true) : hodnota_když_neplatí_(false)
```

* Před otazníkem (`?`) je **logická podmínka** (`uniqueCount >= 2`).
* Mezi otazníkem (`?`) a dvojtečkou (`:`) je výsledek pro případ, že podmínka **platí** (`true`).
* Za dvojtečkou (`:`) je výsledek pro případ, že podmínka **neplatí** (`false`).

**Úplně stejný kód zapsaný klasicky pomocí `if – else`:**
```csharp
if (uniqueCount >= 2)
{
    Console.WriteLine($"Druhé největší číslo: {second}");
}
else
{
    Console.WriteLine("Druhé největší číslo v poli neexistuje (málo unikátních hodnot).");
}
```
*(Oba zápisy dělají naprosto totéž – v testu můžete bez obav použít klasický `if – else`.)*

---

## 3. Tipy pro testování programu

| Scénář testování | Doporučené vstupy (`n`, `lowerBound`, `upperBound`) | Co tím ověříte |
| :--- | :--- | :--- |
| **1. Zkušební zadání z PDF** | `n = 15`, `lowerBound = 0`, `upperBound = 10` | Dostatečný počet prvků v malém intervalu zaručí duplicity (ověříte více pozic max/min i filtrování duplicit u 2.–4. místa) a vykreslí kříž. |
| **2. Lichá výška a sudá šířka** | `n = 15`, `lowerBound = 4`, `upperBound = 9` | Ověříte druhou variantu ze zadání (např. medián = 7, 3. největší = 6 – prostřední rameno kříže bude mít 3 řádky a šířku 2 hvězdičky). |
| **3. Málo unikátních čísel** | `n = 10`, `lowerBound = 5`, `upperBound = 6` | V poli jsou jen dvě různá čísla – ověříte, že program korektně oznámí, že 3. a 4. největší číslo neexistuje. |
| **4. Záporná čísla** | `n = 10`, `lowerBound = -10`, `upperBound = -1` | Ověříte, že `lastValue = int.MinValue` funguje i pro záporná čísla a program bezpečně ošetří převod záporného čísla do binární soustavy. |

---

## 4. Vývojový diagram algoritmu

```mermaid
flowchart TD
    Start([Začátek průchodu]) --> Gen["Generování pole numbs[n]"]
    Gen --> Ext["Hledání max a min + výpis všech jejich indexů (0 až n - 1)"]
    Ext --> Sort["Seřazení pole sestupně (Shaker sort)<br/>Obousměrné probublávání mezi left a right"]
    
    Sort --> UniqInit["uniqueCount = 0; lastValue = int.MinValue<br/>Průchod polem (i = 0 až n - 1)"]
    UniqInit --> UniqCheck{"numbs[i] != lastValue?"}
    UniqCheck -- Ano --> UniqSave["uniqueCount++; lastValue = numbs[i]<br/>Ulož hledané unikátní pořadí (2., 3., 4. / k-té)"]
    UniqCheck -- Ne --> NextI["Další prvek i"]
    UniqSave --> NextI
    
    NextI --> Med["Výpočet mediánu ze seřazeného pole"]
    Med --> BinCheck{"uniqueCount >= 4 && fourth >= 0?"}
    BinCheck -- Ano --> ConvBin["Převod fourth do binární soustavy (bin = (x % 2) + bin)"]
    BinCheck -- Ne --> SkipBin["Upozornění: 4. unikátní číslo nelze převést"]
    
    ConvBin --> DrawCheck{"uniqueCount >= 3 && median >= 3 && third >= 2?"}
    SkipBin --> DrawCheck
    
    DrawCheck -- Ano --> DrawCross["Vykreslení kříže (výška = median, šířka = third)<br/>Rozdělení na 3 pásma (part = height / 3)<br/>Symetrie podle parity šířky (smallWidth 2 nebo 3)"]
    DrawCheck -- Ne --> WarnDraw["Upozornění: Rozměry mimo rozsah pro obrazec"]
    
    DrawCross --> EndPass([Konec průchodu / dotaz na opakování])
    WarnDraw --> EndPass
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

    // Hlavička programu (azurová barva)
    Console.ForegroundColor = ConsoleColor.Cyan;
    Console.WriteLine("*************************************************");
    Console.WriteLine("***** Kombinovaná úloha (Zkušební zadání) *******");
    Console.WriteLine("*************************************************");
    Console.WriteLine("***************** Tomáš Žižka *******************");
    Console.WriteLine("*************************************************");
    Console.ResetColor();
    Console.WriteLine();
    Console.WriteLine();

    // Počet generovaných čísel (přirozené číslo > 0)
    Console.ForegroundColor = ConsoleColor.Yellow;
    Console.Write("Zadejte počet generovaných čísel (přirozené číslo): ");
    Console.ResetColor();
    int n;
    while (!int.TryParse(Console.ReadLine(), out n) || n <= 0)
    {
        Console.ForegroundColor = ConsoleColor.Red;
        Console.Write("Nezadali jste přirozené číslo. Zadejte znovu počet čísel: ");
        Console.ResetColor();
    }

    // Načtení dolní meze
    Console.ForegroundColor = ConsoleColor.Yellow;
    Console.Write("Zadejte dolní mez (celé číslo): ");
    Console.ResetColor();
    int lowerBound;
    while (!int.TryParse(Console.ReadLine(), out lowerBound))
    {
        Console.ForegroundColor = ConsoleColor.Red;
        Console.Write("Nezadali jste celé číslo. Zadejte znovu dolní mez: ");
        Console.ResetColor();
    }

    // Načtení horní meze (musí být >= dolní mezi)
    Console.ForegroundColor = ConsoleColor.Yellow;
    Console.Write("Zadejte horní mez (celé číslo větší nebo rovno dolní mezi): ");
    Console.ResetColor();
    int upperBound;
    while (!int.TryParse(Console.ReadLine(), out upperBound) || upperBound < lowerBound)
    {
        Console.ForegroundColor = ConsoleColor.Red;
        Console.Write("Nezadali jste celé číslo větší nebo rovno dolní mezi. Zadejte znovu horní mez: ");
        Console.ResetColor();
    }

    // Rekapitulace vstupních hodnot
    Console.WriteLine();
    Console.ForegroundColor = ConsoleColor.DarkGray;
    Console.WriteLine("=================================================");
    Console.ForegroundColor = ConsoleColor.Yellow;
    Console.WriteLine($"Počet čísel: {n}; Dolní mez: {lowerBound}; Horní mez: {upperBound};");
    Console.ForegroundColor = ConsoleColor.DarkGray;
    Console.WriteLine("=================================================");
    Console.ResetColor();

    // Deklarace pole
    int[] numbs = new int[n];

    // Inicializace generátoru náhodných čísel
    // Random myRandNumb = new Random(50); // pevný seed - hodí se pro opakovatelné testování
    Random myRandNumb = new Random();

    Console.WriteLine();
    Console.ForegroundColor = ConsoleColor.Cyan;
    Console.WriteLine("Vygenerovaná pseudonáhodná čísla:");
    Console.ResetColor();
    for (int i = 0; i < n; i++)
    {
        numbs[i] = myRandNumb.Next(lowerBound, upperBound + 1);
        Console.Write($"{numbs[i]}; ");
    }

    // =========================================================================
    // 1. HLEDÁNÍ MAX A MIN + VŠECHNY JEJICH POZICE V PŮVODNÍM POLI
    // =========================================================================
    // DŮLEŽITÉ: Pozice musíme najít PŘED seřazením pole, jinak se původní pořadí ztratí!
    int max = numbs[0];
    int min = numbs[0];
    for (int i = 1; i < n; i++)
    {
        if (numbs[i] > max)
            max = numbs[i];

        if (numbs[i] < min)
            min = numbs[i];
    }

    Console.WriteLine();
    Console.WriteLine();
    Console.ForegroundColor = ConsoleColor.DarkGray;
    Console.WriteLine("-------------------------------------------------");
    Console.ForegroundColor = ConsoleColor.Green;
    Console.Write($"Maximum je {max}; všechny pozice maxima (indexy od 0): ");
    for (int i = 0; i < n; i++)
    {
        if (numbs[i] == max)
            Console.Write($"{i}; ");
    }
    Console.ResetColor();

    Console.WriteLine();
    Console.ForegroundColor = ConsoleColor.DarkGray;
    Console.WriteLine("-------------------------------------------------");
    Console.ForegroundColor = ConsoleColor.Blue;
    Console.Write($"Minimum je {min}; všechny pozice minima (indexy od 0): ");
    for (int i = 0; i < n; i++)
    {
        if (numbs[i] == min)
            Console.Write($"{i}; ");
    }
    Console.ResetColor();

    // =========================================================================
    // 2. SEŘAZENÍ POLE SESTUPNĚ – PRIMÁRNĚ SHAKER SORT
    // =========================================================================
    // Shaker sort (obousměrné probublávání) zužuje neseřazený úsek zleva (left) i zprava (right)
    int left = 0;
    int right = n - 1;
    bool swapped = true;

    while (left < right && swapped)
    {
        swapped = false;

        // 1. Průchod zleva doprava: nejmenší prvek probublá na pravý okraj
        for (int i = left; i < right; i++)
        {
            if (numbs[i] < numbs[i + 1])
            {
                int tmp = numbs[i];
                numbs[i] = numbs[i + 1];
                numbs[i + 1] = tmp;
                swapped = true;
            }
        }
        right--; // Pravý okraj už je na správném místě

        // Pokud při průchodu doprava nedošlo k žádné výměně, pole je již seřazené
        if (!swapped)
            break;

        swapped = false;

        // 2. Průchod zprava doleva: největší prvek probublá na levý okraj
        for (int i = right; i > left; i--)
        {
            if (numbs[i - 1] < numbs[i])
            {
                int tmp = numbs[i];
                numbs[i] = numbs[i - 1];
                numbs[i - 1] = tmp;
                swapped = true;
            }
        }
        left++; // Levý okraj už je na správném místě
    }

    // -------------------------------------------------------------------------
    // ALTERNATIVA: Sestupný Bubble sort (pro případ, že byste Shaker sort nechtěli)
    // -------------------------------------------------------------------------
    /*
    for (int i = 0; i < n - 1; i++)
    {
        for (int j = 0; j < n - i - 1; j++)
        {
            if (numbs[j] < numbs[j + 1])
            {
                int tmp = numbs[j + 1];
                numbs[j + 1] = numbs[j];
                numbs[j] = tmp;
            }
        }
    }
    */

    Console.WriteLine();
    Console.WriteLine();
    Console.ForegroundColor = ConsoleColor.DarkGray;
    Console.WriteLine("=================================================");
    Console.ForegroundColor = ConsoleColor.Cyan;
    Console.WriteLine("Pole po seřazení algoritmem Shaker sort (sestupně): ");
    Console.ForegroundColor = ConsoleColor.Green;
    for (int i = 0; i < n; i++)
    {
        Console.Write($"{numbs[i]}; ");
    }
    Console.ResetColor();

    // =========================================================================
    // 3. DRUHÉ, TŘETÍ A ČTVRTÉ NEJVĚTŠÍ ČÍSLO (SPRÁVNÉ OŠETŘENÍ DUPLICIT)
    // =========================================================================
    // Protože je pole seřazené sestupně, stejné hodnoty leží vždy vedle sebe.
    // Proměnná 'lastValue' uchovává poslední započítanou unikátní hodnotu.
    // Počáteční hodnota 'int.MinValue' zaručí, že hned první prvek numbs[0]
    // bude rozpoznán jako nová unikátní hodnota (s pořadím uniqueCount = 1).
    // POZNÁMKA PRO TEST: Stejně snadno lze najít libovolné k-té největší číslo
    // (např. pro 7. nebo 8. největší stačí změnit číslo v podmínce: uniqueCount == 8).
    int uniqueCount = 0;
    int lastValue = int.MinValue;
    int second = 0, third = 0, fourth = 0;

    for (int i = 0; i < n; i++)
    {
        // Zareagujeme pouze tehdy, když narazíme na číslo odlišné od předchozího
        if (numbs[i] != lastValue)
        {
            uniqueCount++;          // Zvýšíme pořadí unikátní hodnoty (1. = max, 2., 3., 4. ...)
            lastValue = numbs[i];   // Aktualizujeme poslední viděnou unikátní hodnotu

            // Podle aktuálního unikátního pořadí uložíme hledané výsledky
            if (uniqueCount == 2)
                second = numbs[i];
            else if (uniqueCount == 3)
                third = numbs[i];
            else if (uniqueCount == 4)
            {
                fourth = numbs[i];
                break; // Poslední hledané unikátní číslo už máme, zbytek pole nemusíme procházet
            }
        }
    }

    Console.WriteLine();
    Console.WriteLine();
    Console.ForegroundColor = ConsoleColor.DarkGray;
    Console.WriteLine("=================================================");

    // Výpis 2., 3. a 4. největšího čísla barevně podle toho, zda v poli existují
    if (uniqueCount >= 2)
    {
        Console.ForegroundColor = ConsoleColor.Green;
        Console.WriteLine($"Druhé největší číslo: {second}");
    }
    else
    {
        Console.ForegroundColor = ConsoleColor.Red;
        Console.WriteLine("Druhé největší číslo v poli neexistuje (málo unikátních hodnot).");
    }

    if (uniqueCount >= 3)
    {
        Console.ForegroundColor = ConsoleColor.Green;
        Console.WriteLine($"Třetí největší číslo: {third}");
    }
    else
    {
        Console.ForegroundColor = ConsoleColor.Red;
        Console.WriteLine("Třetí největší číslo v poli neexistuje (málo unikátních hodnot).");
    }

    if (uniqueCount >= 4)
    {
        Console.ForegroundColor = ConsoleColor.Green;
        Console.WriteLine($"Čtvrté největší číslo: {fourth}");
    }
    else
    {
        Console.ForegroundColor = ConsoleColor.Red;
        Console.WriteLine("Čtvrté největší číslo v poli neexistuje (málo unikátních hodnot).");
    }
    Console.ResetColor();

    // =========================================================================
    // 4. VÝPOČET MEDIÁNU ZE SEŘAZENÉHO POLE
    // =========================================================================
    int median;
    if (n % 2 == 1)
    {
        // Lichý počet prvků: prostřední prvek
        median = numbs[n / 2];
    }
    else
    {
        // Sudý počet prvků: celočíselný průměr dvou prostředních prvků
        median = (numbs[n / 2 - 1] + numbs[n / 2]) / 2;
    }

    Console.ForegroundColor = ConsoleColor.DarkGray;
    Console.WriteLine("=================================================");
    Console.ForegroundColor = ConsoleColor.Green;
    Console.WriteLine($"Medián generovaných čísel: {median}");
    Console.ResetColor();

    // =========================================================================
    // 5. ČTVRTÉ NEJVĚTŠÍ ČÍSLO PŘEVEDENÉ DO BINÁRNÍ (DVOJKOVÉ) SOUSTAVY
    // =========================================================================
    Console.ForegroundColor = ConsoleColor.DarkGray;
    Console.WriteLine("=================================================");
    if (uniqueCount >= 4 && fourth >= 0)
    {
        string bin = "";
        int x = fourth;

        if (x == 0)
        {
            bin = "0";
        }
        else
        {
            // Postupné dělení dvěma; zbytek vždy připojujeme ZLEVA před dosavadní řetězec
            while (x > 0)
            {
                bin = (x % 2) + bin;
                x /= 2;
            }
        }

        Console.ForegroundColor = ConsoleColor.Green;
        Console.WriteLine($"Čtvrté největší číslo v binární soustavě: {fourth}(2) = {bin}");
    }
    else if (uniqueCount < 4)
    {
        Console.ForegroundColor = ConsoleColor.Red;
        Console.WriteLine("Převod do binární soustavy nelze provést – 4. největší číslo neexistuje.");
    }
    else
    {
        Console.ForegroundColor = ConsoleColor.Red;
        Console.WriteLine($"Převod do binární soustavy nelze provést – 4. největší číslo ({fourth}) je záporné.");
    }
    Console.ResetColor();

    // =========================================================================
    // 6. OBRAZEC (KŘÍŽ): VÝŠKA PODLE MEDIÁNU, ŠÍŘKA PODLE TŘETÍHO NEJVĚTŠÍHO ČÍSLA
    // =========================================================================
    Console.ForegroundColor = ConsoleColor.DarkGray;
    Console.WriteLine("=================================================");
    int height = median;
    int width = third;

    if (uniqueCount >= 3 && height >= 3 && width >= 2 && height <= 45 && width <= 40)
    {
        Console.ForegroundColor = ConsoleColor.Cyan;
        Console.WriteLine($"Obrazec - kříž (výška = medián = {height}; šířka = 3. největší = {width}):");
        Console.WriteLine();

        // Samotný obrazec vykreslíme purpurovou (Magenta) barvou
        Console.ForegroundColor = ConsoleColor.Magenta;

        // Výška horního a dolního ramene kříže (celočíselná třetina celkové výšky)
        int part = height / 3;

        // Určení šířky svislého ramene ('smallWidth') a levého odsazení ('indent')
        // podle toho, zda je celková šířka sudá nebo lichá (kvůli zachování symetrie)
        int smallWidth;
        int indent;

        if (width % 2 == 0)
        {
            smallWidth = 2;              // Sudá šířka -> středový sloupec má 2 hvězdičky
            indent = (width - 2) / 2;
        }
        else
        {
            smallWidth = 3;              // Lichá šířka -> středový sloupec má 3 hvězdičky
            indent = (width - 3) / 2;
        }

        for (int i = 0; i < height; i++)
        {
            // 1. Horní rameno kříže
            if (i < part)
            {
                for (int s = 0; s < indent; s++)
                    Console.Write("  ");

                for (int j = 0; j < smallWidth; j++)
                    Console.Write("* ");

                Console.WriteLine();
            }
            // 2. Prostřední vodorovná příčka kříže (plná šířka)
            else if (i < height - part)
            {
                for (int j = 0; j < width; j++)
                    Console.Write("* ");

                Console.WriteLine();
            }
            // 3. Dolní rameno kříže
            else
            {
                for (int s = 0; s < indent; s++)
                    Console.Write("  ");

                for (int j = 0; j < smallWidth; j++)
                    Console.Write("* ");

                Console.WriteLine();
            }
        }
    }
    else
    {
        Console.ForegroundColor = ConsoleColor.Red;
        Console.WriteLine($"Obrazec nelze vykreslit (výška = {height}, šířka = {width} – rozměry musí být kladné a v limitu konzole).");
    }
    Console.ResetColor();

    // Dotaz směrem k uživateli na opakování
    Console.WriteLine();
    Console.WriteLine();
    Console.ForegroundColor = ConsoleColor.Yellow;
    Console.WriteLine("Pro opakování programu stiskněte klávesu a. Následně potvrďte klávesou Enter.");
    Console.WriteLine("Jakoukoli jinou klávesou program ukončíte.");
    Console.WriteLine();
    Console.Write("Chcete program spustit znovu? ");
    Console.ResetColor();
    again = Console.ReadLine() ?? "";
}
```