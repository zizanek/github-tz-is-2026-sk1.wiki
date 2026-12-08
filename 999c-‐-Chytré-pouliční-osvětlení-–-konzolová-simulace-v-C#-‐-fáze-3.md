## 5. Etapa 3 – interaktivní pohyb chodce pomocí šipek

### 5.1 Co budeme řešit

Ve druhé etapě jsme zadávali pozici chodce ručně. Program podle ní rozsvítil lampu u chodce a její bezprostřední sousedy na 100 %, ostatní lampy svítily na 15 %.

Nyní nahradíme opakované zadávání pozice **interaktivním ovládáním pomocí klávesnice**. Po každém pohybu přepočítáme intenzitu všech lamp a překreslíme konzoli.

- Počáteční pozici chodce zadáme stejně jako v předchozí etapě.
- Šipka doleva posune chodce o jednu pozici doleva.
- Šipka doprava posune chodce o jednu pozici doprava.
- Chodec nesmí opustit ulici.
- Klávesa `Esc` ukončí aktuální simulaci.
- Po ukončení simulace lze spustit novou simulaci nebo ukončit program.

Pravidla osvětlení se oproti druhé etapě nemění. Zatím neřešíme plynulé stmívání ani automatický pohyb v reálném čase.

### 5.2 Vstupy, výstupy a datové struktury

| Proměnná | Datový typ | Význam |
| --- | --- | --- |
| `lamps` | `int[]` | Intenzity 15 lamp v procentech |
| `position` | `int` | Aktuální pozice chodce (1–15) |
| `distance` | `int` | Vzdálenost lampy od chodce |
| `running` | `bool` | Určuje, zda aktuální simulace pokračuje |
| `key` | `ConsoleKey` | Stisknutá klávesa |
| `again` | `string` | Volba opakování simulace (`a` / `n`) |

Pole lamp ani způsob číslování pozic neměníme. Pozici chodce však nově uchováváme po celou dobu jedné simulace a při stisku šipky ji měníme.

Výstupem zůstává řada očíslovaných lamp, jejich barevné zobrazení, intenzity v procentech a poloha chodce označená znakem `X`.

### 5.3 Rozbor algoritmu

#### Čtení klávesnice bez potvrzení Enterem

Dosud jsme používali `Console.ReadLine()`, která čeká na zadání celého řádku a potvrzení klávesou Enter. Pro ovládání šipkami použijeme:

```csharp
ConsoleKey key = Console.ReadKey(true).Key;
```

- `Console.ReadKey(true)` čeká na stisk klávesy. Parametr `true` zabrání jejímu vypsání do konzole.
- Vlastnost `.Key` vrací hodnotu typu `ConsoleKey`, kterou můžeme porovnat například s `ConsoleKey.LeftArrow`.
- Po stisku šipky není nutné potvrzovat vstup Enterem.

#### Změna pozice a kontrola hranic

```csharp
if (key == ConsoleKey.LeftArrow && position > 1)
    position--;
else if (key == ConsoleKey.RightArrow && position < lamps.Length)
    position++;
else if (key == ConsoleKey.Escape)
    running = false;
```

Podmínky zabraňují pohybu mimo ulici. Na pozici 1 nemůžeme pokračovat doleva, na poslední pozici nemůžeme pokračovat doprava. Ostatní klávesy ignorujeme, pozice se nezmění.

#### Zachování původního algoritmu osvětlení

Rozhodovací jádro z druhé etapy nemusíme měnit:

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

Po změně pozice stačí znovu projít pole lamp a vypočítat jejich aktuální intenzitu.

Příklad pohybu chodce z pozice 5 na pozici 6:

| Číslo lampy | 3 | 4 | 5 | 6 | 7 | 8 |
| --- | --- | --- | --- | --- | --- | --- |
| Před pohybem (%) | 15 | 100 | 100 | 100 | 15 | 15 |
| Po pohybu (%) | 15 | 15 | 100 | 100 | 100 | 15 |

#### Vnořené cykly a překreslování konzole

Vnější cyklus `while` ponecháme pro opakované spuštění celé simulace. Uvnitř vytvoříme další cyklus `while (running)`, který zajišťuje jednotlivé kroky simulace.

Na začátku každého kroku vypočítáme intenzity a pomocí `Console.Clear()` vymažeme předchozí výstup. Poté vykreslíme nový stav a počkáme na klávesu.

Tento způsob je zatím **událostní (po stisku klávesy)**, nikoliv časově řízený. `Console.ReadKey(true)` blokuje běh programu do stisku klávesy. Pro budoucí plynulé stmívání budeme potřebovat jiný způsob čtení klávesnice a časování.

### 5.4 Algoritmus krok za krokem

1. Vytvoříme pole 15 lamp.
2. Načteme a ověříme počáteční pozici chodce pomocí `TryParse`.
3. Nastavíme `running = true` a zahájíme vnitřní cyklus simulace.
4. Přepočítáme intenzitu všech lamp podle aktuální pozice.
5. Vymažeme konzoli a vykreslíme lampy a chodce.
6. Počkáme na stisk klávesy.
7. Podle klávesy změníme pozici, případně ukončíme simulaci. Pokud simulace pokračuje, vrátíme se ke kroku 4.
8. Po ukončení simulace nabídneme její opakování.

```mermaid
flowchart TD
    A[Načtení a validace počáteční pozice] --> B[Přepočet intenzity lamp]
    B --> C[Překreslení konzole]
    C --> D[Čekání na klávesu]
    D --> E{Stisknutá klávesa}
    E -->|Šipka vlevo nebo vpravo| F[Změna pozice v povoleném rozsahu]
    F --> B
    E -->|Jiná klávesa| B
    E -->|Esc| G{Opakovat simulaci?}
    G -->|Ano| A
    G -->|Ne| H[Konec programu]
```

### 5.5 Zdrojový kód – Program.cs

Následující kód představuje úplnou třetí verzi programu. Zachováváme původní pole, validaci i rozhodovací jádro. Nově přidáváme vnitřní cyklus a čtení klávesnice. Kód je určen pro konzolový projekt C# s top-level statements (.NET 6 nebo novější) a interaktivní terminál.

```csharp
int[] lamps = new int[15];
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

            if (distance <= 1)
                lamps[i] = 100;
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

### 5.6 Uživatelská příručka a ukázky běhu

Spustíme program v interaktivním terminálu (například v integrovaném terminálu VS Code). Pro zobrazení všech 15 lamp vedle sebe doporučujeme šířku konzole alespoň 80 znaků.

1. Zadáme počáteční pozici a potvrdíme Enterem.
2. Pomocí šipek vlevo a vpravo pohybujeme chodcem.
3. Klávesou `Esc` ukončíme aktuální simulaci.
4. Zadáním `a` spustíme novou simulaci, zadáním `n` ukončíme program.

Počáteční stav pro pozici 5:

```text
==========================================
       CHYTRÉ POULIČNÍ OSVĚTLENÍ
==========================================
Aktuální pozice chodce: 5

    1    2    3    4    5    6    7    8    9   10   11   12   13   14   15
    O    O    O    O    O    O    O    O    O    O    O    O    O    O    O
  15%  15%  15% 100% 100% 100%  15%  15%  15%  15%  15%  15%  15%  15%  15%
                        X

Šipky vlevo/vpravo: pohyb | Esc: konec simulace
```

Stav po stisku šipky doprava:

```text
==========================================
       CHYTRÉ POULIČNÍ OSVĚTLENÍ
==========================================
Aktuální pozice chodce: 6

    1    2    3    4    5    6    7    8    9   10   11   12   13   14   15
    O    O    O    O    O    O    O    O    O    O    O    O    O    O    O
  15%  15%  15%  15% 100% 100% 100%  15%  15%  15%  15%  15%  15%  15%  15%
                             X

Šipky vlevo/vpravo: pohyb | Esc: konec simulace
```

Barvy nejsou v textových ukázkách zachyceny. Lampy na 100 % jsou žluté, ostatní tmavě šedé. Skutečné screenshoty doplníme po spuštění programu.

### 5.7 Testovací scénáře

| Test | Vstup / akce | Očekávaný výsledek |
| --- | --- | --- |
| Počáteční stav | `5` | Lampy 4, 5 a 6 svítí na 100 % |
| Pohyb doprava | Pozice 5, šipka doprava | Pozice 6, lampy 5, 6 a 7 svítí na 100 % |
| Pohyb doleva | Pozice 6, šipka doleva | Pozice 5, lampy 4, 5 a 6 svítí na 100 % |
| Levý okraj | Pozice 1, šipka doleva | Pozice zůstane 1, lampy 1 a 2 svítí na 100 % |
| Pravý okraj | Pozice 15, šipka doprava | Pozice zůstane 15, lampy 14 a 15 svítí na 100 % |
| Opakovaný pohyb | Pozice 14, třikrát šipka doprava | Pozice 15, bez přístupu mimo pole |
| Nepodporovaná klávesa | Pozice 5, klávesa `K` | Pozice i osvětlení se nezmění |
| Chybná počáteční pozice | `abc`, `0`, `16` | Chybová hláška a opakování vstupu |
| Ukončení simulace | `Esc` | Nabídka opakování simulace |
| Chybná volba opakování | `x` | Nový dotaz na volbu `a` nebo `n` |
| Nová simulace | `Esc`, `a`, `10` | Nová pozice 10, lampy 9, 10 a 11 svítí na 100 % |
| Ukončení programu | `Esc`, `n` | Program se ukončí |

U všech testů pohybu mají ostatní lampy svítit na 15 %. Ověříme také, že v nové simulaci nezůstávají rozsvícené lampy z předchozí simulace. Jde o regresní testování funkcí z předchozích etap.

Tabulka uvádí očekávané výsledky, nikoliv výsledky skutečně provedeného testování.

### 5.8 Co bychom měli umět vysvětlit

- Jaký je rozdíl mezi `Console.ReadLine()` a `Console.ReadKey(true)`?
- Proč jsme zavedli vnitřní cyklus `while (running)`?
- Jak zabráníme pohybu chodce mimo ulici?
- Proč se intenzita všech lamp přepočítává po každém stisku klávesy?
- Proč nebylo nutné měnit algoritmus osvětlení z druhé etapy?
- Co se stane při stisku `Esc` a jak se liší ukončení simulace od ukončení programu?
- Proč se lampy v této verzi nemohou plynule stmívat bez stisku klávesy?

### 5.9 Ukončení etapy a verzování

Po úspěšném otestování nahradíme `Program.cs` v repozitáři třetí verzí a vytvoříme samostatný commit, například:

```text
Etapa 3: Interaktivní pohyb chodce pomocí šipek
```

Na Wiki ponecháme dokumentaci a zdrojové kódy předchozích etap.

### 5.10 Vyhodnocení etapy a aktualizace plánu

| Oblast | Záznam |
| --- | --- |
| Plán etapy | Pohyb chodce šipkami a překreslování konzole. |
| Implementace | Připraven vnitřní cyklus simulace, čtení klávesnice a kontrola hranic ulice. Algoritmus osvětlení zůstal zachován. |
| Výsledky testování | Program byl prakticky spuštěn a podle zpětné vazby funguje. Výsledky jednotlivých testovacích scénářů zatím nebyly samostatně zaznamenány. |
| Zjištěné problémy a zpětná vazba | Při pohybu chodce obrazovka problikává kvůli opakovanému volání `Console.Clear()`. |
| Změna původního plánu | Vkládáme novou etapu 5 zaměřenou na optimalizaci vykreslování konzole. |
| Následující krok | Odstupňování intenzity osvětlení podle vzdálenosti od chodce. |

#### Agilní reakce na výsledky testování

Při praktickém spuštění třetí etapy jsme zjistili, že program funguje, ale při překreslování konzole dochází k problikávání obrazovky. Příčinou je opakované volání `Console.Clear()`.

Na základě této zpětné vazby upravujeme původní plán vývoje. Čtvrtou etapu ponecháme beze změny a následně vložíme novou pátou etapu zaměřenou na optimalizaci vykreslování pomocí `Console.SetCursorPosition()`, případně skrytí kurzoru a přepisování pouze změněných částí výstupu.

Jde o praktický příklad **agilního přístupu**: na základě zkušeností s funkční verzí programu měníme plán dalších iterací. Funkční třetí etapu ani její zdrojový kód nyní nepřepisujeme.

### 5.11 Aktualizovaný plán vývoje

| Etapa | Obsah | Stav |
| --- | --- | --- |
| 1 | Rozsvícení jedné lampy | Dokončeno |
| 2 | Rozsvícení sousedních lamp | Dokončeno |
| 3 | Interaktivní pohyb chodce pomocí šipek | Dokončeno |
| 4 | Odstupňovaná intenzita osvětlení podle vzdálenosti od chodce | Následující etapa |
| 5 | Optimalizace vykreslování konzole – odstranění nebo omezení problikávání | Nově vložená etapa |
| 6 | Plynulé rozsvěcení a stmívání lamp v čase | Plánováno |
| 7 | Více nezávislých chodců | Plánováno |
| 8 | Statistiky spotřeby a úspory elektrické energie | Plánováno |

V etapě 4 budeme řešit intenzitu světla v závislosti na vzdálenosti (100 %, 75 %, 50 %, 25 % a základních 15 %). V etapě 6 se naopak zaměříme na postupnou změnu intenzity v čase. Jde o dva odlišné algoritmické problémy.

Aktualizovaný plán není neměnný. Po každé další etapě jej můžeme znovu upravit na základě testování, zpětné vazby a nových požadavků.
