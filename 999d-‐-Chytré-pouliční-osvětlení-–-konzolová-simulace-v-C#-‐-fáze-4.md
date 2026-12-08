## 6. Etapa 4 – odstupňovaná intenzita osvětlení

### 6.1 Co budeme řešit

Ve třetí etapě jsme chodce ovládali šipkami. Lampa u chodce i její bezprostřední sousedé svítili na 100 %, ostatní na 15 %. Nyní vytvoříme světelnou zónu, jejíž intenzita klesá se vzdáleností od chodce.

| Vzdálenost od chodce (počet pozic) | Intenzita |
| --- | ---: |
| 0 | 100 % |
| 1 | 75 % |
| 2 | 50 % |
| 3 | 25 % |
| 4 a více | 15 % |

Zachováme 15 lamp, ovládání šipkami, kontrolu hranic, klávesu `Esc` a možnost opakování simulace. Změny intenzity jsou zatím okamžité. Plynulé stmívání v čase budeme řešit v etapě 6.

### 6.2 Vstupy, výstupy a datové struktury

| Proměnná | Datový typ | Význam |
| --- | --- | --- |
| `lamps` | `int[]` | Aktuální intenzity 15 lamp |
| `position` | `int` | Pozice chodce (1–15) |
| `distance` | `int` | Vzdálenost lampy od chodce |
| `intensityLevels` | `int[]` | Nová tabulka intenzit podle vzdálenosti |
| `blocks` | `int` | Počet znaků grafického ukazatele |
| `bar` | `string` | Textový ukazatel intenzity |

Ostatní proměnné (`running`, `key`, `again`) zůstávají beze změny. Vstupy jsou stejné jako ve třetí etapě; výstup nově obsahuje ukazatele intenzity různé délky.

### 6.3 Rozbor algoritmu – co je v kódu nové

#### Pole jako vyhledávací tabulka (lookup table)

```csharp
int[] intensityLevels = { 100, 75, 50, 25 };
```

Dosud jsme pole používali k ukládání aktuálního stavu lamp. Nyní používáme druhé pole jako tabulku pravidel: index není číslem lampy, ale vzdáleností od chodce. Zápis ve složených závorkách pole rovnou inicializuje hodnotami; jeho délka je 4.

| Index | 0 | 1 | 2 | 3 |
| --- | --- | --- | --- | --- |
| Hodnota | 100 | 75 | 50 | 25 |

Například `intensityLevels[2]` vrátí 50. Pole `lamps` naproti tomu uchovává výsledek výpočtu pro každou konkrétní lampu.

#### Výpočet intenzity a ochrana před přístupem mimo pole

Původní podmínku `distance <= 1` nahradíme následujícím algoritmem:

```csharp
for (int i = 0; i < lamps.Length; i++)
{
    int distance = Math.Abs(i - (position - 1));

    if (distance < intensityLevels.Length)
        lamps[i] = intensityLevels[distance];
    else
        lamps[i] = 15;
}
```

`Math.Abs()` již známe. Převod `position - 1` sjednocuje číslování chodce (od 1) a indexy pole (od 0). Vzdálenost je vždy nezáporná. Podmínka s `.Length` zajistí, že se do tabulky nikdy nepokusíme přistoupit indexem 4 nebo vyšším. Použití `<=` by zde bylo chybné.

Příklad: chodec stojí na pozici 5 a počítáme lampu 7 (index 6). Vzdálenost je `Math.Abs(6 - 4) = 2`, takže lampa svítí na 50 %. Lampa 10 je vzdálená 5 pozic, proto svítí na základních 15 %.

Výhodou tabulky je snadná změna pravidel bez přepisování rozhodovacího jádra. Přidáme-li další hodnotu, zvětší se světelná zóna. Případná změna hodnot musí respektovat rozsah 0–100 %.

#### Alternativní řešení bez tabulky

```csharp
if (distance == 0)
    lamps[i] = 100;
else if (distance == 1)
    lamps[i] = 75;
else if (distance == 2)
    lamps[i] = 50;
else if (distance == 3)
    lamps[i] = 25;
else
    lamps[i] = 15;
```

Stejného výsledku dosáhneme i vzorcem `Math.Max(15, 100 - 25 * distance)`. Pro tuto etapu volíme tabulku, protože umožňuje snadno nastavit i nepravidelné odstupňování intenzity. Obě alternativy jsou pouze ukázky, do výsledného kódu je nepřidáváme.

#### Nové vykreslení intenzity pomocí textových ukazatelů

Konzole nemá přímo nastavitelný jas jednotlivých znaků. Proto kombinujeme barvy s délkou ukazatele a přesnou procentní hodnotou.

```csharp
int blocks = (lamps[i] + 24) / 25;
string bar = new string('#', blocks);
Console.Write($"{bar,5}");
```

- Celočíselné dělení zahazuje zbytek. Přičtením 24 získáme zaokrouhlení počtu bloků nahoru pro nezáporné celočíselné intenzity.
- `new string('#', blocks)` vytvoří řetězec s daným počtem opakování znaku `#`.
- Formát `{bar,5}` zarovná řetězec doprava do prostoru pěti znaků, stejně jako ostatní sloupce z předchozí etapy.
- 100 % = `####`, 75 % = `###`, 50 % = `##`, 25 % a 15 % = `#`. Poslední dvě hodnoty odliší barva a přesný procentní výpis.

Pro barvy používáme známé větvení `if / else if / else`: 75–100 % žlutě, 25–50 % tmavě žlutě a 15 % tmavě šedě. Jde o symbolickou reprezentaci, nikoliv skutečnou regulaci jasu monitoru.

### 6.4 Algoritmus krok za krokem

1. Vytvoříme pole lamp a tabulku intenzit.
2. Načteme a ověříme počáteční pozici chodce.
3. Pro každou lampu vypočítáme vzdálenost od chodce.
4. Z tabulky vybereme intenzitu, případně použijeme základních 15 %.
5. Překreslíme konzoli a zobrazíme nové intenzity.
6. Počkáme na klávesu, změníme pozici v povoleném rozsahu nebo ukončíme simulaci.
7. Nabídneme opakování simulace.

```mermaid
flowchart TD
    A[Načtení počáteční pozice] --> B[Pro každou lampu vypočti vzdálenost]
    B --> C{Je vzdálenost platným indexem tabulky?}
    C -->|Ano| D[Převezmi intenzitu z tabulky]
    C -->|Ne| E[Nastav 15 procent]
    D --> F{Zbývá další lampa?}
    E --> F
    F -->|Ano| B
    F -->|Ne| G[Vykresli konzoli]
    G --> H[Čekej na klávesu]
    H --> I{Esc?}
    I -->|Ne| J[Zpracuj pohyb nebo ignoruj klávesu]
    J --> B
    I -->|Ano| K{Opakovat simulaci?}
    K -->|Ano| A
    K -->|Ne| L[Konec]
```

### 6.5 Zdrojový kód – Program.cs

Úplná čtvrtá verze programu pro interaktivní konzoli (.NET 6 nebo novější, top-level statements). Měníme pouze tabulku pravidel, rozhodovací jádro a vykreslení lamp. Prozatím ponecháváme `Console.Clear()`.

```csharp
int[] lamps = new int[15];
// Tabulka intenzit: index odpovídá vzdálenosti od chodce
int[] intensityLevels = { 100, 75, 50, 25 };
string again = "a";

// Vnější cyklus – opakování celé simulace
while (again.ToLower() == "a")
{
    Console.Clear();
    Console.WriteLine("==========================================");
    Console.WriteLine("       CHYTRÉ POULIČNÍ OSVĚTLENÍ");
    Console.WriteLine("==========================================");
    Console.WriteLine();

    // 1. Vstup a kontrola počáteční pozice chodce
    int position;
    Console.Write($"Zadejte počáteční pozici chodce (1-{lamps.Length}): ");

    while (!int.TryParse(Console.ReadLine(), out position)
           || position < 1 || position > lamps.Length)
    {
        Console.ForegroundColor = ConsoleColor.Red;
        Console.Write("Chybná pozice! Zadejte znovu: ");
        Console.ResetColor();
    }

    bool running = true;

    // Vnitřní cyklus – jednotlivé kroky simulace
    while (running)
    {
        // 2. Jádro algoritmu – přepočet intenzity všech lamp
        for (int i = 0; i < lamps.Length; i++)
        {
            int distance = Math.Abs(i - (position - 1));

            if (distance < intensityLevels.Length)
                lamps[i] = intensityLevels[distance];
            else
                lamps[i] = 15;
        }

        // 3. Překreslení konzole
        Console.Clear();
        Console.WriteLine("==========================================");
        Console.WriteLine("       CHYTRÉ POULIČNÍ OSVĚTLENÍ");
        Console.WriteLine("==========================================");
        Console.WriteLine($"Aktuální pozice chodce: {position}");
        Console.WriteLine();

        // Výpis čísel lamp
        for (int i = 0; i < lamps.Length; i++)
        {
            Console.Write($"{i + 1,5}");
        }
        Console.WriteLine();

        // 4. Barevné vykreslení lamp
        for (int i = 0; i < lamps.Length; i++)
        {
            // Barvy a délka sloupce odlišují jednotlivé intenzity
            if (lamps[i] >= 75)
                Console.ForegroundColor = ConsoleColor.Yellow;
            else if (lamps[i] >= 25)
                Console.ForegroundColor = ConsoleColor.DarkYellow;
            else
                Console.ForegroundColor = ConsoleColor.DarkGray;

            // Jeden znak za každých započatých 25 %
            int blocks = (lamps[i] + 24) / 25;
            string bar = new string('#', blocks);
            Console.Write($"{bar,5}");
        }
        Console.ResetColor();
        Console.WriteLine();

        // 5. Výpis intenzity lamp v procentech
        for (int i = 0; i < lamps.Length; i++)
        {
            Console.Write($"{lamps[i],4}%");
        }
        Console.WriteLine();

        // 6. Vykreslení pozice chodce
        for (int i = 0; i < lamps.Length; i++)
        {
            if (i == position - 1)
                Console.Write("    X");
            else
                Console.Write("     ");
        }
        Console.WriteLine();
        Console.WriteLine();

        // 7. Čtení klávesnice a změna pozice chodce
        Console.WriteLine("Šipky vlevo/vpravo: pohyb | Esc: konec simulace");
        ConsoleKey key = Console.ReadKey(true).Key;

        if (key == ConsoleKey.LeftArrow && position > 1)
            position--;
        else if (key == ConsoleKey.RightArrow && position < lamps.Length)
            position++;
        else if (key == ConsoleKey.Escape)
            running = false;
    }

    // 8. Opakování celé simulace
    Console.WriteLine();
    Console.Write("Chcete spustit novou simulaci? (a/n): ");
    again = Console.ReadLine() ?? "n";

    while (again.ToLower() != "a" && again.ToLower() != "n")
    {
        Console.Write("Zadejte a nebo n: ");
        again = Console.ReadLine() ?? "n";
    }
}
```

### 6.6 Uživatelská příručka a ukázky běhu

Spustíme program v terminálu širokém alespoň 80 znaků. Zadáme pozici 1–15, pohybujeme se šipkami, klávesou `Esc` ukončíme simulaci a volbou `a` nebo `n` rozhodneme o opakování.

Ukázka pro pozici 5:

```text
==========================================
       CHYTRÉ POULIČNÍ OSVĚTLENÍ
==========================================
Aktuální pozice chodce: 5

    1    2    3    4    5    6    7    8    9   10   11   12   13   14   15
    #    #   ##  ### ####  ###   ##    #    #    #    #    #    #    #    #
  15%  25%  50%  75% 100%  75%  50%  25%  15%  15%  15%  15%  15%  15%  15%
                        X                                                  

Šipky vlevo/vpravo: pohyb | Esc: konec simulace
```

Ukázka pro pozici 6:

```text
==========================================
       CHYTRÉ POULIČNÍ OSVĚTLENÍ
==========================================
Aktuální pozice chodce: 6

    1    2    3    4    5    6    7    8    9   10   11   12   13   14   15
    #    #    #   ##  ### ####  ###   ##    #    #    #    #    #    #    #
  15%  15%  25%  50%  75% 100%  75%  50%  25%  15%  15%  15%  15%  15%  15%
                             X                                             

Šipky vlevo/vpravo: pohyb | Esc: konec simulace
```

Ukázka pro pozici 1:

```text
==========================================
       CHYTRÉ POULIČNÍ OSVĚTLENÍ
==========================================
Aktuální pozice chodce: 1

    1    2    3    4    5    6    7    8    9   10   11   12   13   14   15
 ####  ###   ##    #    #    #    #    #    #    #    #    #    #    #    #
 100%  75%  50%  25%  15%  15%  15%  15%  15%  15%  15%  15%  15%  15%  15%
    X                                                                      

Šipky vlevo/vpravo: pohyb | Esc: konec simulace
```

Ukázky jsou vypočtené podle algoritmu, nikoli screenshoty spuštěné aplikace. Barvy v nich nejsou zachyceny.

### 6.7 Testovací scénáře

| Test | Vstup / akce | Očekávaný výsledek |
| --- | --- | --- |
| Střed ulice | Pozice 8 | Lampy 5–11: 25, 50, 75, 100, 75, 50, 25 % |
| Levý okraj | Pozice 1 | Lampy 1–4: 100, 75, 50, 25 % |
| Pravý okraj | Pozice 15 | Lampy 12–15: 25, 50, 75, 100 % |
| Hranice světelné zóny | Pozice 5 | Lampa 8 má 25 %, lampa 9 má 15 % |
| Pohyb doprava | Pozice 5, šipka doprava | Nové maximum na pozici 6, lampa 2 klesne na 15 % |
| Pohyb doleva | Pozice 6, šipka doleva | Návrat k rozložení pro pozici 5 |
| Kontrola hranic | Pozice 1 doleva; pozice 15 doprava | Pozice zůstane beze změny |
| Nepodporovaná klávesa | `K` | Pozice i intenzity zůstávají stejné |
| Neplatný vstup | `abc`, `0`, `16` | Chybová hláška a nový dotaz |
| Opakování | `Esc`, `a`, `10` | Nová simulace, maximum na pozici 10 |
| Neplatná volba opakování | `Esc`, `x` | Nový dotaz na `a` nebo `n` |
| Ukončení | `Esc`, `n` | Program skončí |

V každém scénáři mají všechny lampy mimo světelnou zónu intenzitu 15 %. Ověříme i zarovnání sloupců a čitelnost barev. Předchozí funkcionalitu ověřujeme regresními testy.

### 6.8 Co bychom měli umět vysvětlit

- Jak se liší účel polí `lamps` a `intensityLevels`?
- Proč vzdálenost používáme jako index tabulky?
- Proč je v podmínce `<` a nikoliv `<=`?
- Co se stane, když tabulku rozšíříme o hodnotu 20?
- Jak funguje `new string('#', blocks)`?
- Proč při výpočtu počtu bloků přičítáme 24?
- Proč mají 15 % a 25 % stejně dlouhý ukazatel?
- Jaký je rozdíl mezi odstupňováním podle vzdálenosti a plynulým stmíváním v čase?

**Samostatný úkol:** Změňte tabulku na hodnoty 100, 80, 60, 40 a 20 %. Před spuštěním předpovězte výsledek pro chodce na pozici 5. Vysvětlete, proč není třeba měnit jádro výpočtu, a ověřte, zda stávající vizualizace zůstává čitelná.

### 6.9 Ukončení etapy a verzování

Po praktickém otestování uložíme novou verzi `Program.cs` do repozitáře a vytvoříme samostatný commit:

```text
Etapa 4: Odstupňovaná intenzita osvětlení podle vzdálenosti
```

Na Wiki ponecháme předchozí etapy a doplníme screenshoty nové verze.

### 6.10 Vyhodnocení etapy a aktualizace plánu

| Oblast | Záznam |
| --- | --- |
| Plán etapy | Odstupňování intenzity podle vzdálenosti |
| Implementace | Tabulka intenzit, kontrola indexu a textové ukazatele |
| Výsledky testování | Algoritmus ověřen pro všech 15 pozic; praktický běh C# zatím neověřen |
| Zjištěné problémy | Známé problikávání z etapy 3 zatím záměrně ponecháno |
| Změna plánu | Zachováváme nově vloženou etapu 5 |
| Následující krok | Optimalizace vykreslování konzole |

### 6.11 Aktualizovaný plán vývoje

| Etapa | Obsah | Stav |
| --- | --- | --- |
| 1 | Rozsvícení jedné lampy | Dokončeno |
| 2 | Rozsvícení sousedních lamp | Dokončeno |
| 3 | Interaktivní pohyb chodce pomocí šipek | Dokončeno |
| 4 | Odstupňovaná intenzita osvětlení | Implementace připravena k praktickému testování |
| 5 | Optimalizace vykreslování – omezení problikávání | Následující etapa |
| 6 | Plynulé rozsvěcení a stmívání v čase | Plánováno |
| 7 | Více nezávislých chodců | Plánováno |
| 8 | Statistiky spotřeby a úspory energie | Plánováno |

V páté etapě se zaměříme na `Console.SetCursorPosition()` a překreslování bez opakovaného mazání celé obrazovky. Půjde o změnu způsobu vykreslování, nikoli pravidel osvětlení. Na základě praktického testování můžeme plán opět upravit.
