## 4. Etapa 2 – rozsvícení sousedních lamp

### 4.1 Co budeme řešit

V první etapě svítila na 100 % pouze lampa přímo u chodce. Nyní chceme osvětlit také jeho nejbližší okolí: jednu lampu vlevo a jednu vpravo, pokud existují.

- Lampa u chodce a její bezprostřední sousedé svítí na 100 %.
- Všechny ostatní lampy svítí na 15 %.
- Na začátku a konci ulice svítí naplno pouze dvě lampy.
- Nadále zadáváme pozici ručně (1–15). Pohyb šipkami zatím neřešíme.

### 4.2 Vstupy, výstupy a datové struktury

Vstupy, konzolový výstup i datové struktury z první etapy zůstávají stejné. Nově využijeme pomocnou proměnnou `distance` typu `int`, která udává vzdálenost lampy od chodce v počtu pozic.

Příklad pro pozici chodce 5:

| Číslo lampy | 2 | 3 | 4 | 5 | 6 | 7 | 8 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Index pole `i` | 1 | 2 | 3 | 4 | 5 | 6 | 7 |
| Vzdálenost `distance` | 3 | 2 | 1 | 0 | 1 | 2 | 3 |
| Intenzita (%) | 15 | 15 | 100 | 100 | 100 | 15 | 15 |

### 4.3 Rozbor algoritmu

Nemusíme přepisovat celý program. Změníme pouze rozhodovací jádro, které nastavuje intenzitu jednotlivých lamp.

V první etapě jsme porovnávali index lampy s indexem pozice chodce:

```csharp
if (i == position - 1)
```

Nyní potřebujeme zjistit, jak daleko je lampa od chodce. Použijeme absolutní hodnotu rozdílu indexů:

```csharp
int distance = Math.Abs(i - (position - 1));
```

`Math.Abs()` vrátí absolutní hodnotu čísla. Například `Math.Abs(-1)` i `Math.Abs(1)` vrátí 1. Díky tomu nemusíme zvlášť řešit lampy vlevo a vpravo.

Pokud je vzdálenost 0 nebo 1, nastavíme intenzitu na 100 %. Jinak nastavíme 15 %.

```csharp
for (int i = 0; i < lamps.Length; i++)
{
    int distance = Math.Abs(i - (position - 1));

    if (distance <= 1)
        lamps[i] = 100;
    else
        lamps[i] = 15;
}
```

Stejné rozhodnutí lze zapsat i pomocí podmínek bez `Math.Abs()`:

```csharp
if (i >= position - 2 && i <= position)
```

Pro další etapy volíme variantu s výpočtem vzdálenosti, protože nám později umožní snadno nastavit různou intenzitu podle vzdálenosti od chodce.

#### Ošetření okrajů ulice

Při přímém zápisu do levého a pravého souseda bychom museli kontrolovat, zda jeho index existuje. Například při pozici 1 by levý soused měl index −1.

Naše řešení tento problém odstraňuje: cyklus prochází pouze platné indexy od 0 do `lamps.Length - 1` a intenzitu vypočítává pro každou existující lampu. K neexistujícím prvkům pole vůbec nepřistupujeme.

### 4.4 Algoritmus krok za krokem

1. Načteme a ověříme pozici chodce stejně jako v první etapě.
2. Projdeme celé pole lamp.
3. Pro každou lampu vypočítáme vzdálenost od chodce.
4. Podle vzdálenosti nastavíme intenzitu na 100 % nebo 15 %.
5. Vykreslíme stav všech lamp a polohu chodce.
6. Umožníme zadat novou pozici nebo program ukončit.

### 4.5 Zdrojový kód – Program.cs

Následující kód je úplná verze programu pro druhou etapu. Oproti první etapě je změněno pouze rozhodovací jádro; validace, ovládání a vykreslování zůstávají zachovány.

```csharp
int[] lamps = new int[15];
string again = "a";

while (again.ToLower() == "a")
{
    Console.Clear();
    Console.WriteLine("==========================================");
    Console.WriteLine("       CHYTRÉ POULIČNÍ OSVĚTLENÍ");
    Console.WriteLine("==========================================");
    Console.WriteLine();

    // 1. Vstup a kontrola pozice chodce
    int position;
    Console.Write($"Zadejte pozici chodce (1-{lamps.Length}): ");

    while (!int.TryParse(Console.ReadLine(), out position)
           || position < 1 || position > lamps.Length)
    {
        Console.ForegroundColor = ConsoleColor.Red;
        Console.Write("Chybná pozice! Zadejte znovu: ");
        Console.ResetColor();
    }

    // 2. Jádro algoritmu – nastavení intenzity všech lamp
    for (int i = 0; i < lamps.Length; i++)
    {
        // Vzdálenost lampy od chodce v počtu pozic
        int distance = Math.Abs(i - (position - 1));

        if (distance <= 1)
            lamps[i] = 100;
        else
            lamps[i] = 15;
    }

    Console.WriteLine();

    // 3. Výpis čísel lamp (šířka každého sloupce je 5 znaků)
    for (int i = 0; i < lamps.Length; i++)
    {
        Console.Write($"{i + 1,5}");
    }
    Console.WriteLine();

    // 4. Barevné vykreslení lamp
    for (int i = 0; i < lamps.Length; i++)
    {
        if (lamps[i] == 100)
            Console.ForegroundColor = ConsoleColor.Yellow;
        else
            Console.ForegroundColor = ConsoleColor.DarkGray;

        Console.Write("    O");
    }
    Console.ResetColor();
    Console.WriteLine();

    // 5. Výpis intenzity lamp v procentech
    for (int i = 0; i < lamps.Length; i++)
    {
        Console.Write($"{lamps[i],4}%");
    }
    Console.WriteLine();

    // 6. Vykreslení pozice chodce pod odpovídající lampou
    for (int i = 0; i < lamps.Length; i++)
    {
        if (i == position - 1)
            Console.Write("    X");
        else
            Console.Write("     ");
    }
    Console.WriteLine();
    Console.WriteLine();

    // 7. Opakování simulace
    Console.Write("Chcete zadat novou pozici? (a/n): ");
    again = Console.ReadLine() ?? "n";

    while (again.ToLower() != "a" && again.ToLower() != "n")
    {
        Console.Write("Zadejte a nebo n: ");
        again = Console.ReadLine() ?? "n";
    }
}
```

### 4.6 Uživatelská příručka a ukázky běhu

Ovládání se nemění. Uživatel zadá pozici chodce, prohlédne si stav lamp a volbou `a` pokračuje nebo volbou `n` skončí.

Předpokládaný výstup pro pozici 5:

```text
==========================================
       CHYTRÉ POULIČNÍ OSVĚTLENÍ
==========================================

Zadejte pozici chodce (1-15): 5

    1    2    3    4    5    6    7    8    9   10   11   12   13   14   15
    O    O    O    O    O    O    O    O    O    O    O    O    O    O    O
  15%  15%  15% 100% 100% 100%  15%  15%  15%  15%  15%  15%  15%  15%  15%
                        X

Chcete zadat novou pozici? (a/n):
```

Předpokládaný výstup pro pozici 1 (levý okraj):

```text
==========================================
       CHYTRÉ POULIČNÍ OSVĚTLENÍ
==========================================

Zadejte pozici chodce (1-15): 1

    1    2    3    4    5    6    7    8    9   10   11   12   13   14   15
    O    O    O    O    O    O    O    O    O    O    O    O    O    O    O
 100% 100%  15%  15%  15%  15%  15%  15%  15%  15%  15%  15%  15%  15%  15%
    X

Chcete zadat novou pozici? (a/n):
```

Barvy nejsou v textových ukázkách zachyceny. Při běhu programu jsou lampy s intenzitou 100 % žluté a ostatní tmavě šedé. Skutečné screenshoty doplníme po spuštění programu.

### 4.7 Testovací scénáře

| Test | Vstup | Očekávaný výsledek |
| --- | --- | --- |
| Běžná pozice | `5` | Lampy 4, 5 a 6 svítí na 100 % |
| Blízko levého okraje | `2` | Lampy 1, 2 a 3 svítí na 100 % |
| Levý okraj | `1` | Lampy 1 a 2 svítí na 100 % |
| Pravý okraj | `15` | Lampy 14 a 15 svítí na 100 % |
| Blízko pravého okraje | `14` | Lampy 13, 14 a 15 svítí na 100 % |
| Změna pozice | `5`, `a`, `10` | Lampy 9, 10 a 11 svítí na 100 %, ostatní na 15 % |
| Mimo rozsah | `0`, `16`, `-1` | Chybová hláška a opakování vstupu |
| Nesprávný typ | `abc`, `2.5` | Chybová hláška a opakování vstupu |
| Chybná volba opakování | `x` | Nový dotaz na volbu `a` nebo `n` |
| Ukončení | `n` | Program se ukončí |

Očekávané výsledky je nutné ověřit spuštěním aplikace. Znovu testujeme také funkce z první etapy, abychom ověřili, že je změna algoritmu neporušila (regresní testování).

### 4.8 Co bychom měli umět vysvětlit

- Proč jsme použili `Math.Abs()`?
- Proč odečítáme od pozice chodce jedničku?
- Proč je v podmínce `<= 1`, nikoliv `== 1`?
- Proč nehrozí přístup mimo rozsah pole na okrajích ulice?
- Jakou jedinou změnou bychom rozsvítili dvě lampy na každé straně chodce?
- Proč při změně pozice znovu nastavujeme intenzitu všech lamp?

### 4.9 Ukončení etapy a verzování

Po úspěšném otestování uložíme druhou verzi do stejného repozitáře jako samostatný commit. Příklad zprávy:

```text
Etapa 2: Rozsvícení sousedních lamp a ošetření okrajů ulice
```

Na Wiki ponecháme popis i zdrojový kód první etapy, aby byl vidět postupný vývoj. V repozitáři nahradíme aktuální `Program.cs` novou verzí.

### 4.10 Vyhodnocení etapy a aktualizace plánu

| Oblast | Záznam |
| --- | --- |
| Plán etapy | Rozsvícení bezprostředních sousedů a ošetření okrajů. |
| Implementace | Připraven algoritmus založený na vzdálenosti lampy od chodce. |
| Výsledky testování | Doplníme po spuštění aplikace. |
| Zjištěné problémy a zpětná vazba | Doplníme po ověření programu. |
| Změna původního plánu | Zatím žádná; po testování zvážíme, zda má smysl mezietapa 2a s nastavitelným počtem lamp. |
| Následující krok | Ovládání chodce šipkami a překreslování konzole, případně schválená mezietapa. |

---

## 5. Další etapy

Podle výchozího plánu ve třetí etapě nahradíme opakované ruční zadávání pozice pohybem chodce pomocí šipek a průběžným překreslováním konzole. O pořadí dalších kroků rozhodneme po vyhodnocení druhé etapy.

Podrobný rozbor, zdrojový kód a testovací scénáře dalších etap doplníme průběžně během vývoje.