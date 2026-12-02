# Chytré pouliční osvětlení – konzolová simulace v C#

## 1. Popis problému a zadání

Pouliční osvětlení nemusí po celou noc svítit na maximální výkon. Pokud se po ulici nikdo nepohybuje, mohou lampy svítit s nižší intenzitou. Při průchodu chodce se jeho okolí rozsvítí výrazněji. Po jeho odchodu se intenzita opět sníží.

Cílem projektu je vytvořit **konzolovou aplikaci v C#**, která tento princip simuluje. Program bude postupně rozšiřován od jednoduchého funkčního modelu až po interaktivní simulaci s vyhodnocením spotřeby energie.

### Požadavky na výslednou aplikaci

- Ulice bude tvořena řadou 15 lamp; později bude možné počet lamp měnit.
- Každá lampa bude mít intenzitu osvětlení od 15 % do 100 %.
- Uživatel bude moci ovládat pohyb chodce po ulici.
- Lampy budou automaticky reagovat na polohu chodce a jeho vzdálenost od jednotlivých lamp.
- Po odchodu chodce budou lampy postupně snižovat intenzitu.
- Pokročilá verze umožní simulovat více chodců současně.
- Program bude zobrazovat statistiku spotřeby a porovnávat ji s osvětlením, které trvale svítí na 100 %.
- Veškeré ovládání a vizualizace budou realizovány v konzoli pomocí textu, znaků a barev.
- Program bude kontrolovat vstupy a umožní opakované spuštění simulace bez ukončení aplikace.

### Omezení simulace

Nejde o řízení skutečných lamp. Pohyb chodců nahrazuje údaje z pohybových čidel. V první verzi předpokládáme noc, stejné lampy a pravidelné rozmístění. Pozdější výpočet spotřeby bude vycházet ze zjednodušeného modelu, v němž je elektrický příkon úměrný intenzitě osvětlení.

## 2. Rozbor řešení a plán vývoje

Projekt budeme vytvářet **iterativně**. Nejprve vytvoříme nejjednodušší funkční verzi (MVP – **Minimum Viable Product**). Každé další rozšíření bude navazovat na předchozí funkční verzi.

| Etapa | Obsah | Stav |
| --- | --- | --- |
| 1 – MVP | Zadávání pozice chodce, pole lamp, rozsvícení jedné lampy, konzolový výstup a validace | Rozpracováno níže |
| 2 | Rozsvícení sousedních lamp a ošetření okrajů ulice | Plánováno |
| 3 | Pohyb chodce pomocí šipek, průběžné překreslování konzole | Plánováno |
| 4 | Odstupňování intenzity podle vzdálenosti od chodce | Plánováno |
| 5 | Plynulé stmívání lamp v čase, oddělení aktuální a cílové intenzity | Plánováno |
| 6 | Více chodců, společné vyhodnocení požadované intenzity lamp | Plánováno |
| 7 | Nastavení simulace, statistiky spotřeby energie, porovnání s běžným osvětlením | Plánováno |

Po každé etapě program otestujeme, vytvoříme samostatný commit v repozitáři a doplníme dokumentaci o popis změn, zdrojový kód a ukázku běhu. Další etapu zahájíme až poté, co předchozí funguje a rozumíme jejímu řešení.

### 2.1 Iterativní a inkrementální vývoj s prvky agilního přístupu

Při vývoji budeme kombinovat tři vzájemně se doplňující principy:

| Princip | Co znamená pro náš projekt |
| --- | --- |
| **Iterativní vývoj** | K existujícímu řešení se opakovaně vracíme, testujeme ho a zdokonalujeme. |
| **Inkrementální vývoj** | Aplikaci postupně rozšiřujeme o nové funkce. |
| **Agilní přístup** | Na základě zkušeností, výsledků testování a zpětné vazby upravujeme další plán vývoje. |

Tabulka etap uvedená výše představuje **výchozí plán, nikoli neměnný závazek**. Po dokončení každé etapy můžeme změnit pořadí dalších etap, vložit novou etapu, upravit způsob řešení nebo přehodnotit plánované funkcionality. Změny musí být zdůvodněné a nesmí být v rozporu s povinnými požadavky semestrálního projektu. Významnější změny zadání konzultujeme s vyučujícím.

### 2.2 Průběh jedné vývojové iterace

```mermaid
flowchart TD
    A[Plán etapy] --> B[Návrh řešení]
    B --> C[Implementace]
    C --> D[Testování]
    D --> E{Funguje řešení správně?}
    E -->|Ne| B
    E -->|Ano| F[Commit a dokumentace]
    F --> G[Zpětná vazba a vyhodnocení]
    G --> H[Aktualizace plánu]
    H --> A
```

AI můžeme využívat při návrhu algoritmu, implementaci, hledání chyb i přípravě testovacích scénářů. Každou navrženou změnu ale musíme pochopit, ověřit a dokázat vysvětlit. Cílem není nechat AI vytvořit celý program najednou.

### 2.3 Příklad agilního přístupu v našem projektu

Předpokládejme, že po dokončení druhé etapy zjistíme, že pevný počet 15 lamp omezuje testování různých délek ulic. Původně jsme možnost nastavení počtu lamp plánovali až v závěrečné etapě.

Na základě této zkušenosti můžeme vložit mezietapu **2a – Nastavitelný počet lamp**, ve které upravíme vytváření pole, kontrolu vstupů a vykreslování. Teprve poté budeme pokračovat ovládáním chodce pomocí šipek.

Jde pouze o příklad možné změny plánu, nikoli o již provedenou změnu.

### 2.4 Průběžná dokumentace vývoje

U každé dokončené etapy na Wiki stručně zaznamenáme:

- Co jsme plánovali a proč.
- Co jsme skutečně implementovali.
- Jak jsme řešení testovali a s jakým výsledkem.
- Jaké problémy jsme objevili a jak jsme je vyřešili.
- Jakou zpětnou vazbu jsme získali.
- Co plánujeme dále a zda upravujeme původní plán.

Pro individuální semestrální projekt nepotřebujeme zavádět celý Scrum ani jiné formální metodiky. Důležité je průběžně vytvářet funkční verze, vyhodnocovat výsledky a umět reagovat na nové poznatky.

---

## 3. Etapa 1 – základní funkční verze (MVP)

### 3.1 Co budeme řešit

V první etapě máme 15 lamp a jednoho chodce. Uživatel zadá číslo pozice chodce od 1 do 15. Lampa na této pozici se rozsvítí na 100 %, všechny ostatní budou svítit na 15 %. Stav zobrazíme barevně v konzoli.

Zatím neřešíme skutečný pohyb chodce, okolní lampy, čas ani spotřebu elektrické energie. Pozici chodce zadáváme ručně.

### 3.2 Vstupy a výstupy

| Vstup | Popis |
| --- | --- |
| `position` | Celé číslo od 1 do 15 – pozice chodce |
| `again` | Volba, zda simulaci opakovat (`a` / `n`) |

Výstupem je řada lamp, jejich intenzita v procentech a pozice chodce označená znakem `X`. Žlutá barva označuje plně rozsvícenou lampu, tmavě šedá lampu s nízkou intenzitou.

### 3.3 Datové struktury

```csharp
int[] lamps = new int[15];
int position;
```

Pole `lamps` uchovává intenzitu jednotlivých lamp. Datový typ `int` je pro tuto etapu dostačující, protože používáme celočíselné hodnoty v procentech.

Pozor: uživatel čísluje lampy od 1, ale indexy pole začínají nulou. Lampa číslo 5 je tedy uložena jako `lamps[4]`.

Příklad stavu pole při zadání pozice 5:

| Číslo lampy | 1 | 2 | 3 | 4 | 5 | 6 | … | 15 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Index pole | 0 | 1 | 2 | 3 | 4 | 5 | … | 14 |
| Intenzita (%) | 15 | 15 | 15 | 15 | 100 | 15 | … | 15 |

### 3.4 Algoritmus

1. Vytvoříme pole 15 lamp.
2. Načteme pozici chodce a pomocí `TryParse` ověříme, že jde o celé číslo v rozsahu 1–15. Při chybě vstup opakujeme.
3. Projdeme celé pole cyklem `for`. Pokud index odpovídá pozici chodce minus jedna, nastavíme intenzitu na 100 %, jinak na 15 %.
4. Druhým cyklem vypíšeme čísla lamp, následně jejich intenzitu a barevné znaky.
5. Pod příslušnou lampu vypíšeme znak `X`, který představuje chodce.
6. Zeptáme se uživatele, zda chce simulaci opakovat. Při opakování přepočítáme stav všech lamp, aby nezůstala rozsvícená lampa z předchozího kroku.

### 3.5 Zdrojový kód – Program.cs

Používáme pouze základní konstrukce: proměnné, pole, podmínky, cykly, `TryParse` a práci s konzolí. Kód je určen pro konzolový projekt C# s top-level statements (.NET 6 nebo novější).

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
        if (i == position - 1)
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

### 3.6 Uživatelská příručka a ukázka běhu

1. Spusťte konzolový program.
2. Zadejte číslo lampy, u které se má nacházet chodec.
3. Prohlédněte si stav osvětlení.
4. Zadáním `a` můžete zvolit další pozici. Zadáním `n` program ukončíte.

Předpokládaný výstup při zadání pozice 5 (barvy nejsou v Markdownu zachyceny):

```text
==========================================
       CHYTRÉ POULIČNÍ OSVĚTLENÍ
==========================================

Zadejte pozici chodce (1-15): 5

    1    2    3    4    5    6    7    8    9   10   11   12   13   14   15
    O    O    O    O    O    O    O    O    O    O    O    O    O    O    O
  15%  15%  15%  15% 100%  15%  15%  15%  15%  15%  15%  15%  15%  15%  15%
                        X

Chcete zadat novou pozici? (a/n):
```

Předpokládaný výstup při chybném vstupu:

```text
Zadejte pozici chodce (1-15): 20
Chybná pozice! Zadejte znovu: abc
Chybná pozice! Zadejte znovu: 1
```

Skutečné screenshoty z běhu programu doplníme po jeho spuštění do Wiki. Výše uvedené textové výstupy jsou pouze ilustrační.

### 3.7 Testovací scénáře

| Test | Vstup | Očekávaný výsledek |
| --- | --- | --- |
| Běžná pozice | `5` | Pouze pátá lampa svítí na 100 % |
| Levý okraj | `1` | Pouze první lampa svítí na 100 % |
| Pravý okraj | `15` | Pouze poslední lampa svítí na 100 % |
| Mimo rozsah | `0`, `16`, `-1` | Chybová hláška a opakování vstupu |
| Nesprávný typ | `abc`, `2.5` | Chybová hláška a opakování vstupu |
| Opakování | `5`, `a`, `8` | Osmá lampa svítí na 100 %, pátá opět na 15 % |
| Chybná volba opakování | `x` | Nový dotaz na volbu `a` nebo `n` |
| Ukončení | `n` | Program se ukončí |

Tabulka uvádí očekávané výsledky, nikoli výsledky provedených testů. Při vývoji je nutné všechny scénáře skutečně vyzkoušet.

### 3.8 Co bychom měli umět vysvětlit

- Proč jsme zvolili pole a proč má právě 15 prvků?
- Proč při porovnávání indexu používáme `position - 1`?
- Co zajišťuje podmínka s `TryParse` a logickým operátorem `||`?
- Proč přepočítáváme intenzitu všech lamp při každé změně pozice?
- Jak bychom upravili algoritmus, aby se rozsvítily také sousední lampy?

### 3.9 Ukončení etapy a verzování

Po ověření funkčnosti uložíme tuto verzi do GitHub repozitáře. Příklad zprávy commitu:

```text
Etapa 1: MVP – rozsvícení lampy podle pozice chodce
```

### 3.10 Vyhodnocení etapy a aktualizace plánu

Tuto část doplníme po skutečném spuštění a otestování první verze. Jde o vzor krátké reflexe, nikoli o záznam již provedeného testování.

| Oblast | Záznam |
| --- | --- |
| Plán etapy | Rozsvícení jedné lampy podle zadané pozice chodce. |
| Implementace | Připraven zdrojový kód s polem lamp, validací a barevným výstupem. |
| Výsledky testování | Doplníme po provedení testovacích scénářů. |
| Zjištěné problémy a zpětná vazba | Doplníme po ověření programu. |
| Změna původního plánu | Zatím žádná; rozhodneme po vyhodnocení etapy. |
| Následující krok | Rozsvícení sousedních lamp, pokud výsledky testování nevyžadují jinou prioritu. |

---

## 4. Další etapy

V následující etapě rozšíříme rozhodovací algoritmus tak, aby se vedle lampy u chodce rozsvítily také její sousední lampy. Budeme muset ošetřit situaci, kdy se chodec nachází na prvním nebo posledním místě ulice.

Podrobný rozbor, zdrojový kód a testovací scénáře dalších etap doplníme průběžně během vývoje.
