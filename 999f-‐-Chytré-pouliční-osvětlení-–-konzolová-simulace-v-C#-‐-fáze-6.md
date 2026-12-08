## 8. Etapa 6 – plynulé rozsvěcení a stmívání lamp v čase

### 8.1 Co budeme řešit

V páté etapě jsme oddělili statickou a dynamickou část konzolového výstupu a odstranili opakované mazání celé obrazovky. Intenzita lamp se však po změně pozice chodce stále měnila skokově.

Nyní budeme simulovat postupné rozsvěcení a stmívání (anglicky *fading*). Lampy se budou měnit i tehdy, když uživatel přestane mačkat klávesy.

- Zachováme 15 lamp, ovládání šipkami, klávesu `Esc` i možnost opakování simulace.
- Zachováme cílové intenzity 100, 75, 50, 25 a 15 % podle vzdálenosti od chodce.
- Každá nová simulace začíná se všemi lampami na 15 %.
- Každých přibližně 100 ms posuneme aktuální intenzitu každé lampy nejvýše o 5 procentních bodů směrem k cílové hodnotě.
- Nadále přepisujeme dynamické řádky pomocí `Console.SetCursorPosition()`; konzoli uvnitř simulačního cyklu nemažeme.

Časový krok a rychlost změny jsou zvoleny pro názornou výukovou simulaci, nikoliv podle parametrů skutečných svítidel. Jde o diskrétní kroky, které vytvářejí dojem plynulého přechodu.

### 8.2 Vstupy, výstupy a datové struktury

| Proměnná / konstanta | Typ | Význam |
| --- | --- | --- |
| `lamps` | `int[]` | Aktuální (skutečně zobrazovaná) intenzita každé lampy |
| `targetLamps` | `int[]` | Nové pole cílových intenzit jednotlivých lamp |
| `intensityLevels` | `int[]` | Dosavadní vyhledávací tabulka intenzit podle vzdálenosti |
| `tickMs` | `const int` | Pauza mezi kroky simulace v ms (100) |
| `fadeStep` | `const int` | Maximální změna intenzity za krok (5 procentních bodů) |
| `positionChanged` | `bool` | Změnila se pozice chodce? |
| `intensityChanged` | `bool` | Změnila se alespoň jedna aktuální intenzita? |
| `oldIntensity` | `int` | Intenzita právě zpracovávané lampy před změnou |

Ostatní proměnné a souřadnice konzole přebíráme z předchozí etapy. Původní příznak `running` už nepotřebujeme: klávesa `Esc` ukončí vnitřní cyklus příkazem `break`.

### 8.3 Rozbor algoritmu – co je v kódu nové

#### Dvě pole: aktuální a cílový stav

```csharp
int[] lamps = new int[15];
int[] targetLamps = new int[lamps.Length];
```

Obě pole mají stejnou délku. Stejný index označuje stejnou lampu, ale každé pole obsahuje jinou informaci. `targetLamps[i]` říká, na kolik procent by měla lampa svítit. `lamps[i]` říká, na kolik procent právě svítí. Původní algoritmus s `Math.Abs()` a vyhledávací tabulkou nyní zapisuje do `targetLamps`, nikoliv přímo do `lamps`.

Příklad: po přesunu chodce se změní cílová intenzita určité lampy z 50 % na 75 %. Aktuální intenzita se nezmění skokem, ale postupně: 50 → 55 → 60 → 65 → 70 → 75 %.

#### Nejdůležitější změna: Console.KeyAvailable

V předchozí etapě jsme volali `Console.ReadKey(true)` v každém kroku. Tato metoda blokuje program, dokud uživatel nestiskne klávesu. Stmívání by se proto bez stisků kláves zastavilo.

```csharp
if (Console.KeyAvailable)
{
    ConsoleKey key = Console.ReadKey(true).Key;
    // Vyhodnocení klávesy
}
```

`Console.KeyAvailable` je vlastnost typu `bool`. Vrací `true`, pokud je v konzole dostupný vstup z klávesnice. Pokud není dostupný, blok se přeskočí a program pokračuje ve výpočtu. Samotné `ReadKey` zůstává blokující metodou, ale voláme ji jen tehdy, když je klávesa připravena.

V každém kroku zpracujeme nejvýše jednu klávesu. Při dlouhém podržení šipky tak může vzniknout fronta vstupů; pro tuto výukovou verzi volíme jednodušší řešení.

#### Časově řízený cyklus a Thread.Sleep()

```csharp
const int tickMs = 100;
while (true)
{
    // Vstup, výpočty a případné vykreslení
    System.Threading.Thread.Sleep(tickMs);
}
```

`Thread.Sleep(100)` pozastaví aktuální vlákno přibližně na 100 ms. Bez pauzy by se smyčka opakovala zbytečně rychle a spotřebovávala procesorový čas. Přibližně deset kroků za sekundu umožní pozorovat změny intenzity.

`Thread.Sleep()` už známe z vykreslování obrazců v hodinách. Nové je jeho využití pro časování celé simulace. Nejde o přesný časovač: skutečný interval zahrnuje i dobu výpočtu, vykreslení a plánování operačním systémem. `break` při stisku `Esc` ukončí pouze nejbližší cyklus `while`, poté proběhne blok `finally` a nabídka opakování.

#### Postupná změna intenzity: Math.Min() a Math.Max()

```csharp
if (lamps[i] < targetLamps[i])
    lamps[i] = Math.Min(lamps[i] + fadeStep, targetLamps[i]);
else if (lamps[i] > targetLamps[i])
    lamps[i] = Math.Max(lamps[i] - fadeStep, targetLamps[i]);
```

- `Math.Min(a, b)` vrátí menší hodnotu. Při rozsvěcení nedovolí překročit cíl.
- `Math.Max(a, b)` vrátí větší hodnotu. Při stmívání nedovolí klesnout pod cíl.
- Pokud jsou aktuální a cílová intenzita stejné, nic neměníme.

Příklad pro krok 5 procentních bodů: při aktuální hodnotě 98 % a cíli 100 % vypočteme `Math.Min(103, 100)`, tedy 100 %. Při hodnotě 17 % a cíli 15 % dostaneme `Math.Max(12, 15)`, tedy 15 %. Bez tohoto omezení by při některých hodnotách mohl program kolem cíle neustále přeskakovat.

Alternativně můžeme použít běžné podmínky:

```csharp
if (lamps[i] < targetLamps[i])
{
    lamps[i] += fadeStep;
    if (lamps[i] > targetLamps[i])
        lamps[i] = targetLamps[i];
}
```

Analogicky bychom ošetřili stmívání. Použití `Math.Min()` a `Math.Max()` je stručnější.

#### Model vývoje v čase

| Počet provedených kroků | Lampa A (cíl 75 %) | Lampa B (cíl 25 %) |
| ---: | ---: | ---: |
| 0 | 50 % | 50 % |
| 1 | 55 % | 45 % |
| 2 | 60 % | 40 % |
| 3 | 65 % | 35 % |
| 4 | 70 % | 30 % |
| 5 | 75 % | 25 % |
| 6 | 75 % | 25 % |

Obě lampy se mění současně v rámci jednoho kroku simulace. Nečekáme, až se jedna rozsvítí úplně, abychom mohli začít měnit další. Při změně pozice během přechodu pouze změníme cílové hodnoty a pokračujeme z aktuálního stavu. Přechod z 15 % na 100 % trvá 17 kroků, přibližně 1,7 s; první krok se provede hned.

#### Kdy přepočítat cíle a kdy překreslit?

```csharp
bool positionChanged = position != previousPosition;
bool intensityChanged = false;
```

Cíle se změní pouze při pohybu chodce (nebo při prvním vykreslení). Aktuální intenzity však kontrolujeme v každém kroku. Pokud se změní byť jediná lampa, nastavíme `intensityChanged = true`.

```csharp
if (positionChanged || intensityChanged)
{
    // Přepis dynamických řádků
}
```

Operátor `||` znamená logické NEBO. Překreslení tedy proběhne i bez pohybu chodce, pokud některá lampa ještě nedosáhla cíle. Po ustálení všech lamp se obrazovka zbytečně nepřepisuje. Příznak `intensityChanged` se v každém kroku znovu nastaví na `false`.

Při prvním kroku je `previousPosition = 0`, takže cíle vypočteme a konzoli vykreslíme vždy. Při nové simulaci resetujeme aktuální intenzity na 15 %; cíle se následně všechny přepočítají.

#### Co se nemění

Zachováváme pevné souřadnice, šířku pěti znaků na lampu, barevné ukazatele, validaci vstupů a `try / finally` z předchozí etapy. Ukazatele mají stále pouze čtyři grafické stupně; přesnou intenzitu proto sledujeme na řádku s procenty. Plynulé změny procent neznamenají, že konzole umí zobrazit všechny odstíny skutečného světla.

### 8.4 Algoritmus krok za krokem

1. Načteme počáteční pozici a vykreslíme statickou část konzole.
2. Nastavíme všechny aktuální intenzity na 15 % a skryjeme kurzor.
3. Pokud je dostupná klávesa, vyhodnotíme ji. Při `Esc` ukončíme cyklus.
4. Při změně pozice vypočteme nové cílové intenzity.
5. Pro každou lampu upravíme aktuální intenzitu směrem k cíli.
6. Pokud se změnila pozice nebo intenzita, přepíšeme dynamické řádky.
7. Počkáme 100 ms a zopakujeme krok 3.
8. Při ukončení obnovíme kurzor a barvu a nabídneme opakování.

```mermaid
flowchart TD
    A[Načtení pozice a inicializace lamp] --> B{Dostupná klávesa?}
    B -->|Ano| C{Esc?}
    C -->|Ano| K[Obnovení konzole a nabídka opakování]
    C -->|Ne| D[Vyhodnocení pohybu]
    B -->|Ne| E{Změna pozice?}
    D --> E
    E -->|Ano| F[Výpočet cílových intenzit]
    E -->|Ne| G[Posun aktuálních intenzit k cíli]
    F --> G
    G --> H{Změna pozice nebo intenzity?}
    H -->|Ano| I[Přepis dynamických řádků]
    H -->|Ne| J[Pauza 100 ms]
    I --> J
    J --> B
    K --> L{Opakovat?}
    L -->|Ano| A
    L -->|Ne| M[Konec]
```

### 8.5 Zdrojový kód – Program.cs

Úplná šestá verze pro konzolový projekt C# (.NET 6 nebo novější, top-level statements). Spouštíme v interaktivním terminálu, například ve VS Code na Windows. Nepoužíváme grafické rozhraní ani externí knihovny.

```csharp
int[] lamps = new int[15];
int[] targetLamps = new int[lamps.Length];
int[] intensityLevels = { 100, 75, 50, 25 };
string again = "a";

// Pevné souřadnice jednotlivých řádků konzole
const int tickMs = 100;      // Délka jednoho kroku v milisekundách
const int fadeStep = 5;      // Změna intenzity za krok (procentní body)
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

                // Barevné vykreslení lamp na stejném řádku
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

                // Přepis intenzit v procentech
                Console.SetCursorPosition(0, percentagesRow);
                for (int i = 0; i < lamps.Length; i++)
                {
                    Console.Write($"{lamps[i],4}%");
                }

                // Přepis pozice chodce včetně starého znaku X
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

### 8.6 Uživatelská příručka a ukázky běhu

Použijeme terminál alespoň 80 × 16 znaků. Během simulace neměníme jeho velikost. Po zadání počáteční pozice ovládáme chodce šipkami; `Esc` ukončí simulaci a `a/n` umožní její opakování nebo ukončení programu.

Po ustálení osvětlení na pozici 8:

```text
==========================================
       CHYTRÉ POULIČNÍ OSVĚTLENÍ
==========================================
Aktuální pozice chodce: 8

    1    2    3    4    5    6    7    8    9   10   11   12   13   14   15
    #    #    #    #    #   ##  ### ####  ###   ##    #    #    #    #    #
  15%  15%  15%  15%  25%  50%  75% 100%  75%  50%  25%  15%  15%  15%  15%
                                       X

Šipky vlevo/vpravo: pohyb | Esc: konec simulace
```

Bezprostředně po posunu z pozice 8 na 9 (po prvním kroku změny intenzit):

```text
    1    2    3    4    5    6    7    8    9   10   11   12   13   14   15
    #    #    #    #    #   ##  ### #### ####  ###   ##    #    #    #    #
  15%  15%  15%  15%  20%  45%  70%  95%  80%  55%  30%  20%  15%  15%  15%
                                            X
```

Po dosažení nových cílových hodnot, bez dalších stisků kláves:

```text
    1    2    3    4    5    6    7    8    9   10   11   12   13   14   15
    #    #    #    #    #    #   ##  ### ####  ###   ##    #    #    #    #
  15%  15%  15%  15%  15%  25%  50%  75% 100%  75%  50%  25%  15%  15%  15%
                                            X
```

Ukázky jsou vypočtené, nikoliv screenshoty. Barvy v nich nejsou zachyceny. Při skutečném běhu se prostřední stav objeví jen krátce.

### 8.7 Testovací scénáře

| Test | Vstup / akce | Očekávaný výsledek |
| --- | --- | --- |
| Počáteční rozsvěcení | Pozice 8, bez dalšího vstupu | Lampa 8 postupně dosáhne 100 %, sousední 75 %, další podle tabulky |
| Stmívání | Po ustálení pozice 8 přejít na 9 | Lampa 8 postupně klesne ze 100 na 75 % |
| Rozsvěcení | Stejný přesun 8 → 9 | Lampa 9 postupně stoupne ze 75 na 100 % |
| Bez klávesnice | Po přesunu pustit šipku | Všechny lampy dosáhnou cíle bez dalších stisků |
| Změna směru během přechodu | Rychle přejít 8 → 9 → 8 | Lampy plynule změní směr přechodu z aktuálních hodnot |
| Nepřekročení cíle | Dočasně nastavit `fadeStep = 7` | Intenzity přesně dosáhnou cíle, nepřeskakují jej |
| Ustálení | Nepohybovat chodcem | Po dosažení cílů se obrazovka nepřepisuje |
| Hranice ulice | Pozice 1 + vlevo, 15 + vpravo | Chodec zůstane uvnitř ulice, lampy dokončí přechod |
| Nepodporovaná klávesa | K během stmívání | Pozice se nezmění, stmívání pokračuje |
| Ukončení během přechodu | Esc | Simulace skončí, kurzor se obnoví |
| Nová simulace | Esc, a, nová pozice | Aktuální intenzity začnou znovu na 15 % |
| Chybný vstup | abc, 0, 16 | Opakovaná výzva k zadání pozice |
| Regresní test vykreslování | Pohyb a ustálení | Nadpis a čísla zůstávají na místě, uvnitř smyčky se nevolá `Console.Clear()` |

Tabulka uvádí očekávané výsledky. Výpočet přechodů byl ověřen samostatným modelem algoritmu; praktické testy C# programu a terminálu zatím nebyly provedeny.

### 8.8 Co bychom měli umět vysvětlit

- Proč potřebujeme dvě samostatná pole pro aktuální a cílové intenzity?
- Proč už nestačí samotné blokující `Console.ReadKey(true)`?
- Jak funguje `Console.KeyAvailable` a proč jej kombinujeme s `if`?
- Co dělá `Thread.Sleep()` a proč jej umisťujeme až za zpracování všech lamp?
- Jaký je rozdíl mezi procenty a procentními body při změně intenzity?
- Proč používáme `Math.Min()` při rozsvěcení a `Math.Max()` při stmívání?
- Proč musí být příznak `intensityChanged` na začátku kroku znovu `false`?
- Co se stane, když se chodec pohne dříve, než lampy dosáhnou cílových hodnot?
- Jak poznáme, že není nutné překreslovat konzoli?
- Jak se liší tento časově řízený cyklus od cyklu v páté etapě?

**Samostatný úkol:** Změňte rychlost rozsvěcení na 10 procentních bodů za krok a rychlost stmívání na 2 procentní body. Zaveďte dvě pojmenované konstanty a upravte pouze příslušné výpočty. Předem odhadněte počet kroků přechodu mezi 15 a 100 % v obou směrech (9 a 43 kroků). Ověřte, že intenzita nepřekročí cíl. Porovnejte chování s původní verzí.

### 8.9 Ukončení etapy a verzování

Po praktickém otestování uložíme novou verzi `Program.cs` do repozitáře a vytvoříme samostatný commit:

```text
Etapa 6: Casove rizena simulace a plynule zmeny intenzity lamp
```

Na Wiki ponecháme předchozí etapy a doplníme screenshoty, případně krátký záznam průběhu přechodu. Samotný screenshot totiž nezachytí změnu v čase.

### 8.10 Vyhodnocení etapy a aktualizace plánu

| Oblast | Záznam |
| --- | --- |
| Plán etapy | Plynulé rozsvěcení a stmívání nezávislé na stiscích kláves |
| Implementace | Dvě pole intenzit, kontrola klávesnice, časově řízený cyklus, omezení změn na cílovou hodnotu |
| Výsledky testování | Algoritmus ověřen samostatně; C# a chování konzole čekají na praktické ověření |
| Zjištěné problémy | Přesné časování ani jemnější grafické stupně zatím neřešíme |
| Změna plánu | Zatím žádná; zachována optimalizace z etapy 5 |
| Následující krok | Více nezávislých chodců |

### 8.11 Aktualizovaný plán vývoje

| Etapa | Obsah | Stav |
| --- | --- | --- |
| 1 | Rozsvícení jedné lampy | Dokončeno |
| 2 | Rozsvícení sousedních lamp | Dokončeno |
| 3 | Interaktivní pohyb chodce pomocí šipek | Dokončeno |
| 4 | Odstupňovaná intenzita osvětlení | Implementace připravena |
| 5 | Optimalizace vykreslování – omezení problikávání | Implementace připravena |
| 6 | Plynulé rozsvěcení a stmívání v čase | Implementace připravena k praktickému testování |
| 7 | Více nezávislých chodců | Následující etapa |
| 8 | Statistiky spotřeby a úspory energie | Plánováno |

V sedmé etapě rozšíříme model o více chodců. Předběžně navrhujeme pole jejich pozic a výpočet cílové intenzity každé lampy podle nejvyššího požadavku všech chodců. Již vytvořený algoritmus plynulé změny aktuální intenzity budeme moci zachovat. Konkrétní ovládání více chodců a případné změny plánu rozhodneme po praktickém ověření šesté etapy.
