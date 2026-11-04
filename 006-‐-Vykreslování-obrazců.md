# Vnořené cykly: Vykreslování 2D geometrických obrazců v konzoli

V této lekci přecházíme od jednorozměrného přemýšlení (výpis řady čísel, práce s polem) do **dvourozměrného prostoru** (řádky a sloupce).

---

## 1. Proč jsou vnořené cykly pro začátečníky matoucí?

Konzole je v podstatě textový psací stroj:
1. Umí psát znaky **pouze zleva doprava** (`Console.Write`).
2. Když dojde na konec řádku, musí provést **odřádkování na nový řádek** (`Console.WriteLine()`).
3. **Nemůže se vrátit zpět nahoru.**

Abychom vykreslili plochu (obdélník, čtverec nebo trojúhelník), nestačí nám jeden cyklus. Musíme zkombinovat **dva cykly do sebe**:
* **Vnější cyklus:** řídí pohyb **shora dolů** (počítá jednotlivé řádky).
* **Vnitřní cyklus:** řídí pohyb **zleva doprava** (sází hvězdičky v aktuálním řádku).

---

## 2. Mentální model: Jak algoritmus vnořeného cyklu vymyslet

Pokud student dostane za úkol vykreslit obrazec, nesmí se dívat na celý obrazec najednou. Musí problém rozdělit na 3 postupné otázky:

```
Vnější cyklus (i = 1 až výška):
  │
  ├── 1. Krok: Kolikátý řádek zrovna tisknu?
  │
  ├── 2. Vnitřní cyklus (j = 1 až šířka):
  │      └── Co přesně mám nasázet vedle sebe? (Console.Write("* "))
  │
  └── 3. Krok: Řádek je hotov -> skočíme dolů! (Console.WriteLine())
```

### Tabulka pro návrh vnořeného cyklu:

| Otázka k návrhu | Co to znamená v kódu | Příklad pro obdélník |
| :--- | :--- | :--- |
| **1. Kolik bude celkem řádků?** | Mez vnějšího cyklu `i` | `for (int i = 1; i <= height; i++)` |
| **2. Co udělám uvnitř jednoho řádku?** | Tělo vnitřního cyklu `j` | `Console.Write("* ");` |
| **3. Kolik prvků má být na řádku?** | Mez vnitřního cyklu `j` | `for (int j = 1; j <= width; j++)` |
| **4. Co udělám po dokončení řádku?** | Příkaz za vnitřním cyklem | `Console.WriteLine();` |

> **Zlaté pravidlo:** `Console.WriteLine()` nikdy nepatří dovnitř vnitřního cyklu! Vnitřní cyklus pouze sází znaky vedle sebe (`Console.Write`). Teprve když vnitřní cyklus skončí, vnější cyklus odřádkuje.

---

## 3. Úloha A: Obdélník (`program004a-obdelnik`)

### Zadání:
* Vstup: dvě přirozená čísla – šířka (`width`) a výška (`height`).
* Výstup: plný obdélník vykreslený ze znaků `* `.

### Rozbor logiky:
Představme si šířku 4 a výšku 3:
* Řádek 1: `* * * *`
* Řádek 2: `* * * *`
* Řádek 3: `* * * *`

Na každém řádku je **vždy stejný počet hvězdiček** (`width`). Vnitřní cyklus tedy nezávisí na tom, na jakém řádku se zrovna nacházíme.

### Zdrojový kód s ošetřením vstupů:

```csharp
string again = "a";

while (again.ToLower() == "a")
{
    Console.Clear();
    Console.WriteLine("********************************");
    Console.WriteLine("***** Vykreslení obdélníku *****");
    Console.WriteLine("********************************");
    Console.WriteLine("********* Tomáš Žižka **********");
    Console.WriteLine("********************************");
    Console.WriteLine();

    // 1. Bezpečné načtení šířky s kontrolou na kladnou hodnotu
    Console.Write("Zadejte šířku obrazce (přirozené číslo): ");
    int width;
    while (!int.TryParse(Console.ReadLine(), out width) || width <= 0)
    {
        Console.Write("Šířka musí být celé kladné číslo větší než 0. Zadejte znovu: ");
    }

    // 2. Bezpečné načtení výšky s kontrolou na kladnou hodnotu
    Console.Write("Zadejte výšku obrazce (přirozené číslo): ");
    int height;
    while (!int.TryParse(Console.ReadLine(), out height) || height <= 0)
    {
        Console.Write("Výška musí být celé kladné číslo větší než 0. Zadejte znovu: ");
    }

    Console.WriteLine();
    Console.WriteLine($"Vykresluji obrazec o rozměrech {width} × {height}:");
    Console.WriteLine();

    // 3. Jádro algoritmu: Vnořený cyklus pro 2D rastr
    // Vnější cyklus počítá řádky (shora dolů)
    for (int i = 1; i <= height; i++)
    {
        // Vnitřní cyklus sází sloupce v aktuálním řádku (zleva doprava)
        for (int j = 1; j <= width; j++)
        {
            Console.Write("* ");
            System.Threading.Thread.Sleep(System.TimeSpan.FromMilliseconds(100)); // Efekt animace vykreslování
        }

        // Konec řádku -> přesun kurzoru na nový řádek
        Console.WriteLine();
    }

    // 4. Dotaz na opakování
    Console.WriteLine();
    Console.Write("Pro opakování programu stiskněte 'a' a potvrďte Enterem: ");
    again = Console.ReadLine() ?? "";
}
```

---

## 4. Úloha B: Pravoúhlý trojúhelník (`program004b-pravouhly-trojuhelnik`)

Tento úkol představuje zásadní skok v myšlení. Zatímco u obdélníku byla šířka na každém řádku stejná, u trojúhelníku **počet hvězdiček na řádku roste**.

### Rozbor vzoru na čtverečkovaném papíře:

Podívejme se na trojúhelník o výšce 4:

```
Řádek 1 (i = 1): *          --> 1 hvězdička
Řádek 2 (i = 2): * *        --> 2 hvězdičky
Řádek 3 (i = 3): * * *      --> 3 hvězdičky
Řádek 4 (i = 4): * * * *    --> 4 hvězdičky
```

### Klíčové algoritmické prozření:
> **Kolik hvězdiček je na $i$-tém řádku? Přesně $i$ hvězdiček!**
> 
> * Na 1. řádku chceme 1 hvězdičku.
> * Na 2. řádku chceme 2 hvězdičky.
> * Na 10. řádku chceme 10 hvězdiček.

### Jak se změní cyklus:
U obdélníku byl vnitřní cyklus fixní: `for (int j = 1; j <= width; j++)`.  
U trojúhelníku **horní mez vnitřního cyklu závisí na vnějším indexu `i`**:

```csharp
// Vnější cyklus: i jde od 1 do zadané velikosti
for (int i = 1; i <= size; i++)
{
    // Vnitřní cyklus: j se zastaví na hodnotě aktuálního řádku i!
    for (int j = 1; j <= i; j++)
    {
        Console.Write("* ");
    }
    Console.WriteLine(); // Odřádkování
}
```

---

## 5. Průvodce pro studenty: Jak odhalit chybu v cyklu

| Co program dělá špatně | Kde je příčina v kódu |
| :--- | :--- |
| Všechny hvězdičky jsou v **jednom svislém sloupci pod sebou**. | Uvnitř vnitřního cyklu jste použili `Console.WriteLine` místo `Console.Write`. |
| Všechny hvězdičky jsou na **jediném nekonečném řádku**. | Zapomněli jste dát `Console.WriteLine()` na konec vnějšího cyklu. |
| Vykreslil se obdélník místo trojúhelníku. | Ve vnitřním cyklu máte pevnou mez (např. `j <= size`) místo proměnné meze `j <= i`. |
| Trojúhelník je „vzhůru nohama“ (od největšího k nejmenšímu). | Vnější cyklus počítá sestupně (`for (int i = size; i >= 1; i--)`). |

---

## 6. Otázky k obhajobě kódu pro studenty

1. Proč za hvězdičkou píšeme mezeru (`"* "` místo jen `"*"`)? *(Nápověda: Znak v konzoli je vyšší než širší; mezera vyrovnává poměr stran, aby obrazec vypadal geometricky správně).*
2. Co přesně řídí proměnná `i` a co proměnná `j`?
3. Jak byste upravili kód trojúhelníku, aby se vykreslil opačně (na 1. řádku plný počet hvězdiček a postupně ubývaly)?
4. Co by se stalo, kdybychom řádek `Console.WriteLine();` přesunuli dovnitř vnitřního cyklu?