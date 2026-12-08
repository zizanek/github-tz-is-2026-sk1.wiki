### 8.12 Etapa 6.1 – zlepšení vizualizace simulace (agilní rozšíření)

#### 8.12.1 Co budeme řešit

Po praktickém spuštění šesté etapy se ukázalo, že simulace funguje, ale její výstup není dostatečně názorný. Uživatel nemusí okamžitě poznat, které lampy se rozsvěcují, které se stmívají a jaké intenzity mají dosáhnout.

Na základě této zpětné vazby vkládáme do vývoje mezietapu 6.1. Jde o praktický příklad agilního přístupu: měníme plán podle zkušenosti s funkční aplikací.

- Svislý sloupcový graf pro všech 15 lamp.
- Zobrazení cílové hodnoty přímo v grafu.
- Samostatný výpis aktuálních a cílových intenzit v procentech.
- Ukazatele směru změny a souhrn počtu lamp v jednotlivých stavech.
- Stálá legenda a vyznačení pozice chodce.

Algoritmus osvětlení, ovládání, dvě pole intenzit, časový krok 100 ms i změnu o 5 procentních bodů zachováme. Neměníme funkčnost simulace, pouze její prezentaci. Zatím nepřidáváme další chodce.

#### 8.12.2 Vstupy, výstupy a datové struktury

| Proměnná / konstanta | Typ | Význam |
| --- | --- | --- |
| `labelWidth` | `const int` | 12 znaků pro levý popisek |
| `cellWidth` | `const int` | 5 znaků pro jednu lampu |
| `graphStep` | `const int` | 10 procentních bodů na jeden řádek grafu |
| `graphHeight` | `const int` | Počet řádků grafu (10) |
| `row`, `level` | `int` | Index řádku a odpovídající úroveň grafu |
| `currentLevel`, `targetLevel` | `int` | Intenzity zaokrouhlené pro graf |
| `filled`, `isTarget` | `bool` | Je buňka vyplněná? Označuje cíl? |
| `cell` | `string` | Textový symbol grafické buňky |
| `brightening`, `dimming`, `stable` | `int` | Počty lamp podle směru změny |

Pole `lamps`, `targetLamps` a `intensityLevels` zůstávají beze změny. Grafická reprezentace není ukládána do dalšího pole; vytváříme ji přímo z aktuálních hodnot.

#### 8.12.3 Rozbor algoritmu – co je v kódu nové

**Vnořené cykly a svislý graf**

Dříve jsme kreslili jeden řádek vodorovných ukazatelů. Nyní vnější cyklus prochází řádky od 100 % do 10 %, vnitřní cyklus jednotlivé lampy. Princip vnořených cyklů už známe z vykreslování obdélníku. Nově však obsah buňky závisí na dvou hodnotách: intenzitě lampy a výškové úrovni řádku.

```csharp
for (int row = 0; row < graphHeight; row++)
{
    int level = (graphHeight - row) * graphStep;
    for (int i = 0; i < lamps.Length; i++)
    {
        // Rozhodnutí, co vykreslit pro lampu i na úrovni level
    }
}
```

Pro 15 lamp a 10 řádků vyhodnotíme 150 buněk při každém překreslení.

**Zaokrouhlení pro graf**

```csharp
int currentLevel = (lamps[i] + graphStep - 1) / graphStep * graphStep;
```

Celočíselné dělení odřízne desetinnou část. Přičtení hodnoty `graphStep - 1` před dělením zajistí zaokrouhlení nahoru na násobek deseti. Například 15 % zobrazíme jako dva bloky, 25 % jako tři a 100 % jako deset. Přesná hodnota v poli se nemění. Stejný postup použijeme pro cílovou intenzitu.

**Dvě logické podmínky v jedné grafické buňce**

```csharp
bool filled = currentLevel >= level;
bool isTarget = targetLevel == level;
```

| Vyplněná | Cílová | Symbol | Význam |
| --- | --- | --- | --- |
| Ano | Ano | `===` | Vyplněná část grafu na úrovni cíle |
| Ne | Ano | `---` | Cíl nad aktuálním grafickým sloupcem |
| Ano | Ne | `###` | Vyplněná část grafu |
| Ne | Ne | mezery | Prázdná část grafu |

Cílový řádek je zaokrouhlený stejně jako sloupec, takže `===` samo o sobě neznamená přesnou shodu intenzit. Tu ukazuje až řádek Stav a přesná procenta.

**Pevná šířka popisků a buněk – `PadRight()`**

```csharp
Console.Write("Aktualni".PadRight(labelWidth));
Console.Write((" " + cell).PadRight(cellWidth));
```

Metoda `PadRight()` doplní zprava mezery, aby řetězec měl alespoň požadovanou délku. Například `"X".PadRight(5)` vytvoří znak X a čtyři mezery. Díky tomu mají popisky i grafické buňky stejnou šířku, a přepis kratšího symbolu nezanechá zbytky předchozího zobrazení. Celá tabulka má 12 + 15 × 5 = 87 znaků. U čísel využíváme také dosavadní formátování interpolovaných řetězců (`{hodnota,3}`).

**Směr změny a počítání stavů**

Porovnáme přesné aktuální a cílové hodnoty, nikoliv zaokrouhlené výšky grafu. Zelená `^` označuje další rozsvěcení, modrozelená `v` další stmívání a šedá `=` ustálení. Počítadla vynulujeme při každém překreslení a v cyklu zvýšíme právě jedno z nich pro každou lampu. Jejich součet musí vždy být 15.

**Oddělení výpočtu od prezentace**

Zachováme rozhodovací jádro i podmínku `positionChanged || intensityChanged`. Statické popisky a legendu vypíšeme pouze na začátku. Dynamické řádky aktualizujeme pomocí `Console.SetCursorPosition()` bez mazání celé obrazovky. Svislý graf ovšem vyžaduje více zápisů než původní výstup; skutečnou plynulost ověříme v terminálu.

#### 8.12.4 Algoritmus krok za krokem

```mermaid
flowchart TD
    A[Stávající výpočet cílových a aktuálních intenzit] --> B{Změna pozice nebo intenzity?}
    B -->|Ano| C[Vykresli 10 řádků grafu pro 15 lamp]
    C --> D[Vypiš přesná procenta]
    D --> E[Porovnej intenzity a spočítej stavy]
    E --> F[Vykresli chodce a souhrn]
    F --> G[Pauza 100 ms]
    B -->|Ne| G
    G --> A
```

Diagram znázorňuje část simulační smyčky týkající se nové vizualizace. Zpracování klávesnice a ukončení simulace zůstávají jako v etapě 6.

#### 8.12.5 Zdrojový kód – Program.cs

Úplná verze 6.1 pro interaktivní konzoli C# (.NET 6 nebo novější, top-level statements). Doporučujeme terminál o velikosti alespoň **100 × 35 znaků**, bez změny velikosti během simulace. Pro graf používáme běžné ASCII znaky, aby nezávisel na podpoře speciálních grafických znaků.

```csharp
int[] lamps = new int[15];
int[] targetLamps = new int[lamps.Length];
int[] intensityLevels = { 100, 75, 50, 25 };
string again = "a";

// Časování a pevné rozložení obrazovky
const int tickMs = 100;
const int fadeStep = 5;
const int labelWidth = 12;   // Šířka popisků vlevo
const int cellWidth = 5;     // Šířka sloupce jedné lampy
const int graphStep = 10;    // Jeden řádek grafu = 10 procentních bodů
const int graphHeight = 100 / graphStep;
const int positionRow = 3;
const int numbersRow = 5;
const int graphTop = 6;
const int currentRow = graphTop + graphHeight;
const int targetRow = currentRow + 1;
const int trendRow = targetRow + 1;
const int pedestrianRow = trendRow + 1;
const int summaryRow = pedestrianRow + 2;
const int legendRow = summaryRow + 2;
const int controlsRow = legendRow + 3;
const int exitRow = controlsRow + 2;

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
    Console.WriteLine("       CHYTRÉ POULIČNÍ OSVĚTLENÍ – 6.1");
    Console.WriteLine("==========================================");

    Console.SetCursorPosition(0, numbersRow);
    Console.Write("Lampa".PadRight(labelWidth));
    for (int i = 0; i < lamps.Length; i++)
        Console.Write($"{i + 1,3}  ");

    // Legenda je stále viditelná a není součástí animace
    Console.SetCursorPosition(0, legendRow);
    Console.Write("Graf: ### sviti | === cil (vyplneno) | --- cil (nevyplneno)");
    Console.SetCursorPosition(0, legendRow + 1);
    Console.Write("Stav: ^ rozsviceni | v stmivani | = stabilni");
    Console.SetCursorPosition(0, legendRow + 2);
    Console.Write("Graf je orientacni (po 10 %), presne hodnoty jsou pod nim.");
    Console.SetCursorPosition(0, controlsRow);
    Console.Write("Sipky vlevo/vpravo: pohyb | Esc: konec simulace");

    // Každá nová simulace začíná s lampami na 15 %
    for (int i = 0; i < lamps.Length; i++)
        lamps[i] = 15;

    int previousPosition = 0; // První vykreslení musí vždy proběhnout

    try
    {
        Console.CursorVisible = false;

        // Vnitřní cyklus – jednotlivé kroky simulace
        while (true)
        {
            // 3. Nečekáme na klávesu – pouze zjišťujeme, zda je k dispozici
            if (Console.KeyAvailable)
            {
                ConsoleKey key = Console.ReadKey(true).Key;

                if (key == ConsoleKey.Escape)
                    break;
                else if (key == ConsoleKey.LeftArrow && position > 1)
                    position--;
                else if (key == ConsoleKey.RightArrow && position < lamps.Length)
                    position++;
            }

            bool positionChanged = position != previousPosition;
            bool intensityChanged = false;

            // 4. Cílové intenzity přepočítáme pouze při změně pozice
            if (positionChanged)
            {
                for (int i = 0; i < lamps.Length; i++)
                {
                    int distance = Math.Abs(i - (position - 1));

                    if (distance < intensityLevels.Length)
                        targetLamps[i] = intensityLevels[distance];
                    else
                        targetLamps[i] = 15;
                }
            }

            // 5. Aktuální intenzity se mění v KAŽDÉM kroku simulace
            for (int i = 0; i < lamps.Length; i++)
            {
                int oldIntensity = lamps[i];

                if (lamps[i] < targetLamps[i])
                    lamps[i] = Math.Min(lamps[i] + fadeStep, targetLamps[i]);
                else if (lamps[i] > targetLamps[i])
                    lamps[i] = Math.Max(lamps[i] - fadeStep, targetLamps[i]);

                if (lamps[i] != oldIntensity)
                    intensityChanged = true;
            }

            // 6. Překreslíme pouze při změně pozice nebo intenzity
            if (positionChanged || intensityChanged)
            {
                // Aktualizace textu s pozicí
                Console.SetCursorPosition(0, positionRow);
                Console.Write($"Aktuální pozice chodce: {position,-2}");

                // 6a. Svislý graf: nejdříve řádky, potom lampy
                for (int row = 0; row < graphHeight; row++)
                {
                    int level = (graphHeight - row) * graphStep;
                    Console.SetCursorPosition(0, graphTop + row);
                    Console.Write($"{level,3}%".PadRight(labelWidth));

                    for (int i = 0; i < lamps.Length; i++)
                    {
                        // Zaokrouhlení NAHORU pouze pro grafické zobrazení
                        int currentLevel = (lamps[i] + graphStep - 1) / graphStep * graphStep;
                        int targetLevel = (targetLamps[i] + graphStep - 1) / graphStep * graphStep;
                        bool filled = currentLevel >= level;
                        bool isTarget = targetLevel == level;

                        string cell;
                        if (isTarget && filled)
                        {
                            cell = "===";
                            Console.ForegroundColor = ConsoleColor.Yellow;
                        }
                        else if (isTarget)
                        {
                            cell = "---";
                            Console.ForegroundColor = ConsoleColor.White;
                        }
                        else if (filled)
                        {
                            cell = "###";
                            Console.ForegroundColor = ConsoleColor.Yellow;
                        }
                        else
                        {
                            cell = "   ";
                        }

                        // Vždy přepíšeme celou buňku, včetně mezer
                        Console.Write((" " + cell).PadRight(cellWidth));
                        Console.ResetColor();
                    }
                }

                // 6b. Přesná aktuální a cílová intenzita
                Console.SetCursorPosition(0, currentRow);
                Console.Write("Aktualni".PadRight(labelWidth));
                for (int i = 0; i < lamps.Length; i++)
                {
                    Console.ForegroundColor = ConsoleColor.Yellow;
                    Console.Write($"{lamps[i],3}% ");
                    Console.ResetColor();
                }

                Console.SetCursorPosition(0, targetRow);
                Console.Write("Cilova".PadRight(labelWidth));
                for (int i = 0; i < lamps.Length; i++)
                    Console.Write($"{targetLamps[i],3}% ");

                // 6c. Směr změny a souhrn stavů
                int brightening = 0;
                int dimming = 0;
                int stable = 0;

                Console.SetCursorPosition(0, trendRow);
                Console.Write("Stav".PadRight(labelWidth));
                for (int i = 0; i < lamps.Length; i++)
                {
                    if (lamps[i] < targetLamps[i])
                    {
                        Console.ForegroundColor = ConsoleColor.Green;
                        Console.Write("  ^  ");
                        brightening++;
                    }
                    else if (lamps[i] > targetLamps[i])
                    {
                        Console.ForegroundColor = ConsoleColor.Cyan;
                        Console.Write("  v  ");
                        dimming++;
                    }
                    else
                    {
                        Console.ForegroundColor = ConsoleColor.Gray;
                        Console.Write("  =  ");
                        stable++;
                    }
                    Console.ResetColor();
                }

                // 6d. Poloha chodce a souhrn (pevná šířka)
                Console.SetCursorPosition(0, pedestrianRow);
                Console.Write("Chodec".PadRight(labelWidth));
                for (int i = 0; i < lamps.Length; i++)
                {
                    if (i == position - 1)
                        Console.Write("  X  ");
                    else
                        Console.Write("     ");
                }

                Console.SetCursorPosition(0, summaryRow);
                Console.Write($"Rozsviceni: {brightening,2} | Stmivani: {dimming,2} | Stabilni: {stable,2}");

                previousPosition = position;
            }

            // 7. Krátká pauza – simulace běží i bez vstupu uživatele
            System.Threading.Thread.Sleep(tickMs);
        }
    }
    finally
    {
        // Obnovení běžného vzhledu konzole
        Console.ResetColor();
        Console.CursorVisible = true;
    }

    // 8. Nabídka opakování pod vykreslenou simulací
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

#### 8.12.6 Uživatelská příručka a ukázka běhu

Ovládání se nemění: zadejte počáteční pozici, pohybujte se šipkami, klávesou `Esc` ukončete simulaci. Po přesunu chvíli vyčkejte, aby bylo vidět ustálení. Nad grafem je aktuální pozice, pod grafem jsou přesná procenta a legenda.

Ukázka po přesunu z ustálené pozice 8 na pozici 9, po prvním kroku změny (bez barev):

```text
Lampa         1    2    3    4    5    6    7    8    9   10   11   12   13   14   15
100%                                            ###  ---
 90%                                            ###
 80%                                            ===  ###  ---
 70%                                       ###  ###  ###
 60%                                       ###  ###  ###  ###
 50%                                  ###  ===  ###  ###  ###  ---
 40%                                  ###  ###  ###  ###  ###
 30%                                  ===  ###  ###  ###  ###  ###  ---
 20%         ===  ===  ===  ===  ===  ###  ###  ###  ###  ###  ###  ###  ===  ===  ===
 10%         ###  ###  ###  ###  ###  ###  ###  ###  ###  ###  ###  ###  ###  ###  ###
Aktualni     15%  15%  15%  15%  20%  45%  70%  95%  80%  55%  30%  20%  15%  15%  15%
Cilova       15%  15%  15%  15%  15%  25%  50%  75% 100%  75%  50%  25%  15%  15%  15%
Stav          =    =    =    =    v    v    v    v    ^    ^    ^    ^    =    =    =
Chodec                                                X

Rozsviceni:  4 | Stmivani:  4 | Stabilni:  7
```

Ukázka je vypočtená, nikoliv screenshot z běžícího C# programu. V reálném čase se stav rychle mění; při posunu o jednu pozici trvají některé přechody jen přibližně půl sekundy. Pro demonstraci lze dočasně zvýšit `tickMs` např. na 300, ale výchozí časování ponecháváme.

#### 8.12.7 Testovací scénáře

| Test | Akce | Očekávaný výsledek |
| --- | --- | --- |
| První vykreslení | Pozice 8 | Graf a přesné hodnoty se objeví, lampy postupně dosáhnou cíle |
| Rozsvěcení | Z ustálené pozice 8 doprava | Lampa 9 má nejprve 80 % a cíl 100 %, stav `^` |
| Stmívání | Stejný pohyb | Lampa 8 má nejprve 95 % a cíl 75 %, stav `v` |
| Souhrn | Stejný pohyb, první krok | 4 rozsvěcované, 4 stmívané, 7 stabilních lamp |
| Ustálení | Počkat bez stisku klávesy | Všech 15 lamp má stav `=`, souhrn 0/0/15 |
| Přesnost | Lampa 15 % | Graf má 2 vyplněné řádky, přesný údaj je 15 % |
| Změna směru | Rychle vlevo a vpravo | Graf i stav odpovídají aktuálním hodnotám |
| Okraje | Pozice 1 nebo 15 | Chodec neopustí ulici, graf zachová 15 sloupců |
| Čistota výstupu | Několik přesunů | Staré sloupce a znak X nezůstávají na obrazovce |
| Ukončení | Esc, potom a/n | Kurzor je obnoven, opakování i ukončení fungují |

Výsledky jsou očekávané. Praktické testy doplníme po spuštění v terminálu.

#### 8.12.8 Co bychom měli umět vysvětlit

- Proč potřebujeme dva vnořené cykly pro graf?
- Proč vykreslujeme úrovně od nejvyšší k nejnižší?
- Jak funguje zaokrouhlování pomocí celočíselného dělení?
- Proč grafické zaokrouhlení nesmí měnit hodnoty v poli `lamps`?
- Jak rozlišujeme cílovou čáru a vyplněný sloupec?
- K čemu slouží `PadRight()` a proč přepisujeme i mezery?
- Proč se počítadla stavů vynulují při každém překreslení?
- Co jsme změnili v prezentaci a co zůstalo v algoritmu beze změny?

**Samostatný úkol:** Změňte dočasně `graphStep` z 10 na 5. Vysvětlete, proč se zdvojnásobí počet řádků a proč musíte zvětšit výšku terminálu alespoň na 45 znaků. Porovnejte přesnost grafu a rychlost překreslování. Vraťte nastavení, které se vám při demonstraci osvědčí.

#### 8.12.9 Ukončení etapy a verzování

Po praktickém ověření nahraďte `Program.cs` novou verzí a vytvořte samostatný commit:

```text
Etapa 6.1: Nazornejsi vizualizace aktualni a cilove intenzity lamp
```

Na Wiki ponecháme šestou etapu beze změny a tuto mezietapu připojíme za ni. Doplníme screenshot nebo krátký záznam přechodu.

#### 8.12.10 Vyhodnocení etapy a aktualizovaný plán

| Oblast | Záznam |
| --- | --- |
| Zpětná vazba | Šestá etapa byla spuštěna; výstup nebyl dostatečně názorný |
| Agilní změna | Vložení mezietapy 6.1 před více chodců |
| Implementace | Svislý graf, cílové hodnoty, směr změny, souhrn a legenda |
| Výsledky | Ukázkový stav vypočten; C# program a plynulost v terminálu zatím neověřeny |
| Další krok | Ověřit čitelnost, poté pokračovat etapou 7 |

| Etapa | Obsah | Stav |
| --- | --- | --- |
| 1–3 | Základní osvětlení a ovládání | Dokončeno |
| 4 | Odstupňovaná intenzita | Implementace připravena |
| 5 | Optimalizace vykreslování | Implementace připravena |
| 6 | Plynulé rozsvěcení a stmívání | Prakticky vyzkoušeno, vizualizace k vylepšení |
| 6.1 | Zlepšení vizualizace | Připraveno k ověření |
| 7 | Více nezávislých chodců | Následuje |
| 8 | Statistiky spotřeby a úspory energie | Plánováno |

Mezietapa nemění číslování zbývajících etap. V další etapě využijeme stejný algoritmus plynulé změny intenzit a upravíme výpočet cílových hodnot pro více chodců.
