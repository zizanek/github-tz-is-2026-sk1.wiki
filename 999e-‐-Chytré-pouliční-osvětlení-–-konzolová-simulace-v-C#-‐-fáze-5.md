## 7. Etapa 5 – optimalizace vykreslování konzole

### 7.1 Co budeme řešit

Při praktickém ověřování třetí etapy jsme si všimli problikávání konzole. Ve čtvrté etapě jsme tento způsob vykreslování záměrně ponechali. Nyní se k problému vrátíme – jde o praktický příklad agilní změny původního plánu.

Dosud jsme při každém stisku klávesy volali `Console.Clear()` a znovu vykreslovali celou obrazovku. Mezi vymazáním a vykreslením může být krátce vidět prázdná konzole.

Nově:

- Konzoli vymažeme při zahájení simulace, nikoliv při každém pohybu.
- Nadpis, čísla lamp a návod k ovládání vykreslíme pouze jednou.
- Proměnlivé řádky budeme přepisovat na stejných souřadnicích.
- Pokud se pozice chodce nezmění, nebudeme nic překreslovat.
- Během simulace skryjeme kurzor a při jejím ukončení jej opět zobrazíme.

Pravidla osvětlení (100, 75, 50, 25 a 15 %), počet lamp i ovládání šipkami zůstávají beze změny. Nejde ještě o plynulé stmívání v čase.

### 7.2 Vstupy, výstupy a datové struktury

Vstupy a výstupy zůstávají stejné jako ve čtvrté etapě. Pole `lamps` a `intensityLevels` neměníme.

| Nová proměnná / konstanta | Typ | Význam |
| --- | --- | --- |
| `previousPosition` | `int` | Naposledy vykreslená pozice chodce |
| `positionRow` | `const int` | Řádek s aktuální pozicí |
| `barsRow` | `const int` | Řádek s barevnými ukazateli |
| `percentagesRow` | `const int` | Řádek s procenty |
| `pedestrianRow` | `const int` | Řádek se znakem X |
| `controlsRow` | `const int` | Řádek s návodem k ovládání |
| `exitRow` | `const int` | Řádek pro nabídku opakování |

### 7.3 Rozbor algoritmu – co je v kódu nové

#### Souřadnicový systém konzole

Konzole je tvořena mřížkou znaků. Sloupce i řádky číslujeme od nuly. Počátek je vlevo nahoře, osa X směřuje doprava a osa Y dolů.

```text
          sloupce (X)
          0 1 2 3 4 5 ...
řádek  0  . . . . . .
(Y)    1  . . . . . .
       2  . . . . . .
       3  . . X . . .
```

Znak X je na souřadnicích (2, 3).

#### Console.SetCursorPosition()

```csharp
Console.SetCursorPosition(2, 3);
Console.Write("X");
```

První parametr určuje sloupec, druhý řádek. Metoda pouze přesune kurzor; nic nemaže ani nevypisuje. Následující `Console.Write()` přepíše znaky na zvoleném místě.

Souřadnice musí ležet uvnitř konzolového prostoru. Pro naši simulaci používáme interaktivní terminál s alespoň 80 sloupci a 16 řádky; během simulace jeho velikost neměníme.

#### Rozdělení výstupu na statickou a dynamickou část

| Řádek (od 0) | Obsah | Vykreslení |
| ---: | --- | --- |
| 0–2 | Nadpis a oddělovače | Jednou |
| 3 | Aktuální pozice chodce | Při změně |
| 4 | Prázdný řádek | Jednou |
| 5 | Čísla lamp | Jednou |
| 6 | Barevné ukazatele | Při změně |
| 7 | Intenzity v procentech | Při změně |
| 8 | Pozice chodce X | Při změně |
| 9 | Prázdný řádek | Jednou |
| 10 | Návod k ovládání | Jednou |
| 12 | Nabídka opakování | Po ukončení simulace |

Čísla řádků uložíme jako konstanty, například:

```csharp
const int barsRow = 6;
Console.SetCursorPosition(0, barsRow);
```

`const` označuje hodnotu, kterou po deklaraci nelze změnit. Konstanty dávají souřadnicím srozumitelná jména a usnadňují pozdější úpravu rozložení obrazovky.

#### Přepisování a zachování šířky výstupu

Při přepisování kratším textem mohou na konci zůstat staré znaky. Například při změně pozice 10 na 9 by bez mezery mohlo zůstat zobrazeno 90.

```csharp
Console.SetCursorPosition(0, positionRow);
Console.Write($"Aktuální pozice chodce: {position,-2}");
```

Záporné číslo ve formátu `,-2` znamená zarovnání doleva do nejméně dvou znaků. Číslo 9 se tedy vypíše s koncovou mezerou. Ostatní řádky mají stejně jako dříve pevnou šířku pěti znaků na lampu. Při vykreslení chodce vypisujeme na ostatních pozicích pět mezer, čímž odstraníme i jeho předchozí znak X.

Používáme `Console.Write()` místo `Console.WriteLine()` při aktualizaci řádků: další souřadnice nastavujeme sami a nepotřebujeme přecházet na nový řádek.

#### Překreslování pouze při změně stavu

```csharp
int previousPosition = 0;

// Uvnitř cyklu simulace:
if (position != previousPosition)
{
    // Přepočet intenzit a vykreslení dynamických řádků
    previousPosition = position;
}
```

Nula je mimo povolený rozsah pozic 1–15, takže první vykreslení vždy proběhne. Po vykreslení uložíme aktuální pozici. Stisk nepodporované klávesy nebo šipky na hranici ulice už nezpůsobí zbytečné překreslení.

Zatím přepisujeme celé čtyři dynamické řádky, nikoli pouze jednotlivé změněné znaky. Jde o jednodušší řešení, které je vhodné pro naši současnou úroveň.

#### Skrytí kurzoru a try / finally

```csharp
try
{
    Console.CursorVisible = false;
    // Cyklus simulace
}
finally
{
    Console.CursorVisible = true;
}
```

`Console.CursorVisible` určuje viditelnost textového kurzoru. Během překreslování jej skryjeme, aby nerušil. Konstrukce `try / finally` zajistí, že se při běžném opuštění bloku i při výjimce provede úklid ve `finally`. Nejde o zachycení výjimky (k tomu slouží `catch`), ani o záruku úklidu při násilném ukončení procesu. Při ukončení simulace také obnovíme barvu textu.

#### Zachování algoritmu osvětlení

Výpočet vzdálenosti pomocí `Math.Abs()` a vyhledávací tabulka z etapy 4 zůstávají stejné. Oddělujeme tak otázku **co vypočítat** od otázky **jak výsledek zobrazit**. Toto rozlišení se nám bude hodit při dalším vývoji.

### 7.4 Algoritmus krok za krokem

1. Načteme a ověříme počáteční pozici.
2. Vymažeme konzoli a vykreslíme statickou část.
3. Skryjeme kurzor a nastavíme předchozí pozici na 0.
4. Pokud se pozice změnila, přepočítáme intenzity a přepíšeme dynamické řádky.
5. Počkáme na klávesu a vyhodnotíme pohyb nebo ukončení simulace.
6. Pokud simulace pokračuje, vrátíme se ke kroku 4.
7. Obnovíme kurzor a barvu, přesuneme se pod simulaci a nabídneme opakování.

```mermaid
flowchart TD
    A[Načtení pozice] --> B[Vymazání a statické vykreslení]
    B --> C{Změnila se pozice?}
    C -->|Ano| D[Přepočet intenzit a přepis dynamických řádků]
    D --> E[Uložení vykreslené pozice]
    E --> F[Čekání na klávesu]
    C -->|Ne| F
    F --> G{Esc?}
    G -->|Ne| H[Vyhodnocení pohybu]
    H --> C
    G -->|Ano| I[Obnovení kurzoru a barev]
    I --> J{Opakovat simulaci?}
    J -->|Ano| A
    J -->|Ne| K[Konec]
```

### 7.5 Zdrojový kód – Program.cs

Úplná pátá verze pro C# (.NET 6 nebo novější, top-level statements) v interaktivním terminálu, například ve VS Code na Windows. Zachováváme blokující čtení klávesnice; časově řízený cyklus přijde až v další etapě.

```csharp
int[] lamps = new int[15];
int[] intensityLevels = { 100, 75, 50, 25 };
string again = "a";

// Pevné souřadnice jednotlivých řádků konzole
const int positionRow = 3;
const int barsRow = 6;
const int percentagesRow = 7;
const int pedestrianRow = 8;
const int controlsRow = 10;
const int exitRow = 12;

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

    // 2. Statická část – vykreslíme ji pouze jednou
    Console.Clear();
    Console.WriteLine("==========================================");
    Console.WriteLine("       CHYTRÉ POULIČNÍ OSVĚTLENÍ");
    Console.WriteLine("==========================================");
    Console.WriteLine(); // Řádek 3: místo pro pozici
    Console.WriteLine(); // Řádek 4: mezera

    for (int i = 0; i < lamps.Length; i++)
    {
        Console.Write($"{i + 1,5}");
    }

    Console.SetCursorPosition(0, controlsRow);
    Console.Write("Šipky vlevo/vpravo: pohyb | Esc: konec simulace");

    bool running = true;
    int previousPosition = 0; // První vykreslení musí vždy proběhnout

    try
    {
        Console.CursorVisible = false;

        // Vnitřní cyklus – jednotlivé kroky simulace
        while (running)
        {
            // 3. Přepočet a vykreslení pouze při změně pozice
            if (position != previousPosition)
            {
                // Jádro algoritmu z etapy 4 – beze změny
                for (int i = 0; i < lamps.Length; i++)
                {
                    int distance = Math.Abs(i - (position - 1));

                    if (distance < intensityLevels.Length)
                        lamps[i] = intensityLevels[distance];
                    else
                        lamps[i] = 15;
                }

                // 4. Aktualizace textu s pozicí
                Console.SetCursorPosition(0, positionRow);
                Console.Write($"Aktuální pozice chodce: {position,-2}");

                // 5. Barevné vykreslení lamp na stejném řádku
                Console.SetCursorPosition(0, barsRow);
                for (int i = 0; i < lamps.Length; i++)
                {
                    if (lamps[i] >= 75)
                        Console.ForegroundColor = ConsoleColor.Yellow;
                    else if (lamps[i] >= 25)
                        Console.ForegroundColor = ConsoleColor.DarkYellow;
                    else
                        Console.ForegroundColor = ConsoleColor.DarkGray;

                    int blocks = (lamps[i] + 24) / 25;
                    string bar = new string('#', blocks);
                    Console.Write($"{bar,5}");
                }
                Console.ResetColor();

                // 6. Přepis intenzit v procentech
                Console.SetCursorPosition(0, percentagesRow);
                for (int i = 0; i < lamps.Length; i++)
                {
                    Console.Write($"{lamps[i],4}%");
                }

                // 7. Přepis pozice chodce včetně starého znaku X
                Console.SetCursorPosition(0, pedestrianRow);
                for (int i = 0; i < lamps.Length; i++)
                {
                    if (i == position - 1)
                        Console.Write("    X");
                    else
                        Console.Write("     ");
                }

                previousPosition = position;
            }

            // 8. Ovládání klávesnicí – beze změny
            ConsoleKey key = Console.ReadKey(true).Key;

            if (key == ConsoleKey.LeftArrow && position > 1)
                position--;
            else if (key == ConsoleKey.RightArrow && position < lamps.Length)
                position++;
            else if (key == ConsoleKey.Escape)
                running = false;
        }
    }
    finally
    {
        // Obnovení běžného vzhledu konzole
        Console.ResetColor();
        Console.CursorVisible = true;
    }

    // 9. Nabídka opakování pod vykreslenou simulací
    Console.SetCursorPosition(0, exitRow);
    Console.Write("Chcete spustit novou simulaci? (a/n): ");
    again = Console.ReadLine() ?? "n";

    while (again.ToLower() != "a" && again.ToLower() != "n")
    {
        Console.Write("Zadejte a nebo n: ");
        again = Console.ReadLine() ?? "n";
    }
}
```

### 7.6 Uživatelská příručka a ukázky běhu

Spustíme program v interaktivním terminálu o velikosti alespoň 80 × 16 znaků. Zadáme pozici 1–15, chodce ovládáme šipkami a simulaci ukončíme klávesou `Esc`. Volbou `a` nebo `n` rozhodneme o opakování.

Vzhled výstupu se proti etapě 4 zásadně nemění. Rozdíl je vidět při pohybu: nadpis, čísla lamp a návod zůstávají na místě, přepisuje se pouze dynamická část.

Ukázka pro pozici 10:

```text
==========================================
       CHYTRÉ POULIČNÍ OSVĚTLENÍ
==========================================
Aktuální pozice chodce: 10

    1    2    3    4    5    6    7    8    9   10   11   12   13   14   15
    #    #    #    #    #    #    #   ##  ### ####  ###   ##    #    #    #
  15%  15%  15%  15%  15%  15%  25%  50%  75% 100%  75%  50%  25%  15%  15%
                                                 X

Šipky vlevo/vpravo: pohyb | Esc: konec simulace
```

Ukázka pro pozici 9:

```text
==========================================
       CHYTRÉ POULIČNÍ OSVĚTLENÍ
==========================================
Aktuální pozice chodce: 9

    1    2    3    4    5    6    7    8    9   10   11   12   13   14   15
    #    #    #    #    #    #   ##  ### ####  ###   ##    #    #    #    #
  15%  15%  15%  15%  15%  25%  50%  75% 100%  75%  50%  25%  15%  15%  15%
                                            X

Šipky vlevo/vpravo: pohyb | Esc: konec simulace
```

Ukázky jsou vypočtené, nikoliv screenshoty. Barvy v nich nejsou zachyceny. Plynulost vykreslování je nutné posoudit při skutečném běhu – přepisování řádků nemusí na každém terminálu zcela odstranit všechny vizuální artefakty.

### 7.7 Testovací scénáře

| Test | Vstup / akce | Očekávaný výsledek |
| --- | --- | --- |
| První vykreslení | Pozice 8 | Lampy 5–11 mají 25, 50, 75, 100, 75, 50, 25 % |
| Rychlý pohyb | Podržení šipky | Obrazovka se celá nemaže; nadpis zůstává na místě |
| Zkrácení textu | Pozice 10 → 9 | Zobrazuje se 9, nikoliv 90 |
| Změna ukazatele | Lampa přejde ze 100 na 75 % | Čtyři znaky # nahradí tři, nezůstane starý znak |
| Pohyb chodce | Pozice 5 → 6 | Zobrazen jediný X na pozici 6 |
| Nepodporovaná klávesa | K | Žádné překreslení ani změna pozice |
| Levý a pravý okraj | 1 + vlevo, 15 + vpravo | Beze změny, bez překreslení |
| Chybný vstup | abc, 0, 16 | Opakovaná výzva k zadání pozice |
| Ukončení simulace | Esc | Viditelný kurzor a nabídka pod simulací |
| Opakování | Esc, a, 10 | Čistý nový výstup s pozicí 10 |
| Chybná volba opakování | Esc, x | Nová výzva k zadání a/n |
| Ukončení programu | Esc, n | Program skončí s viditelným kurzorem |

Provedeme také regresní testy čtvrté etapy. Při stejné pozici musí být intenzity stejné jako dříve. Tabulka uvádí očekávané výsledky, nikoli výsledky skutečně provedených testů.

### 7.8 Co bychom měli umět vysvětlit

- Proč opakované volání `Console.Clear()` způsobuje problikávání?
- Jak funguje souřadnicový systém konzole a metoda `Console.SetCursorPosition()`?
- Proč oddělujeme statickou a dynamickou část výstupu?
- Proč musí mít přepisované řádky stálou šířku?
- Jaký je rozdíl mezi formáty `{position,2}` a `{position,-2}`?
- Proč je `previousPosition` na začátku rovna nule?
- K čemu slouží konstanty a konstrukce `try / finally`?
- Proč jsme nemuseli změnit algoritmus osvětlení?

**Samostatný úkol:** Přesuňte řádek s návodem k ovládání o dva řádky níže. Upravte i pozici nabídky opakování tak, aby se texty nepřekrývaly. Vysvětlete výhodu pojmenovaných konstant. Poté porovnejte chování etap 4 a 5 při podržení šipky.

### 7.9 Ukončení etapy a verzování

Po praktickém otestování uložíme novou verzi `Program.cs` do repozitáře a vytvoříme samostatný commit:

```text
Etapa 5: Optimalizace vykreslování konzole bez opakovaného mazání
```

Na Wiki ponecháme předchozí etapy a doplníme pozorování z praktického porovnání obou verzí.

### 7.10 Vyhodnocení etapy a aktualizace plánu

| Oblast | Záznam |
| --- | --- |
| Plán etapy | Omezit problikávání konzole |
| Implementace | Statický výstup, přepis dynamických řádků, kontrola změny pozice, skrytí kurzoru |
| Výsledky testování | Praktický běh C# a plynulost zatím neověřeny |
| Zjištěné problémy | Doplníme po testování v terminálu |
| Změna plánu | Etapa vznikla na základě zpětné vazby při testování etapy 3 |
| Následující krok | Plynulé rozsvěcení a stmívání v čase |

### 7.11 Aktualizovaný plán vývoje

| Etapa | Obsah | Stav |
| --- | --- | --- |
| 1 | Rozsvícení jedné lampy | Dokončeno |
| 2 | Rozsvícení sousedních lamp | Dokončeno |
| 3 | Interaktivní pohyb chodce pomocí šipek | Dokončeno |
| 4 | Odstupňovaná intenzita osvětlení | Implementace připravena |
| 5 | Optimalizace vykreslování – omezení problikávání | Implementace připravena k praktickému testování |
| 6 | Plynulé rozsvěcení a stmívání v čase | Následující etapa |
| 7 | Více nezávislých chodců | Plánováno |
| 8 | Statistiky spotřeby a úspory energie | Plánováno |

V šesté etapě už nebude stačit blokující `Console.ReadKey(true)`. Zavedeme neblokující kontrolu klávesnice pomocí `Console.KeyAvailable` a časově řízený cyklus. Oddělíme cílovou intenzitu lampy od její aktuální intenzity a budeme ji postupně měnit i v okamžiku, kdy uživatel žádnou klávesu nestiskne. Zachováme princip přepisování konzole z páté etapy, ale podmínku překreslení rozšíříme také na změnu intenzit.
