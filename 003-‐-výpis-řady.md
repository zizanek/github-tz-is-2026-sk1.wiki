# Program: Výpis aritmetické řady čísel

Tento program slouží k procvičení základních stavebních kamenů jazyka C#:
- cyklus s podmínkou na začátku (`while`),
- bezpečné načítání číselného vstupu od uživatele (`int.TryParse`),
- samostatná deklarace proměnných v paměti (`int`),
- formátovaný výstup do konzole pomocí interpolace řetězců (`$""`).

---

## 1. Kompletní zdrojový kód programu

```csharp
string again = "a";

while (again.ToLower() == "a")
{
    Console.Clear();
    Console.WriteLine("****************************");
    Console.WriteLine("***** Výpis řady čísel *****");
    Console.WriteLine("****************************");
    Console.WriteLine("******* Tomáš Žižka ********");
    Console.WriteLine("****************************");
    Console.WriteLine();

    // 1. Vstup počáteční hodnoty
    Console.Write("Zadejte první číslo řady (celé číslo): ");
    int first;
    while (!int.TryParse(Console.ReadLine(), out first))
    {
        Console.Write("Nezadali jste celé číslo. Zadejte první číslo znovu: ");
    }

    // 2. Vstup koncové hodnoty
    Console.Write("Zadejte poslední číslo řady (celé číslo): ");
    int last;
    while (!int.TryParse(Console.ReadLine(), out last))
    {
        Console.Write("Nezadali jste celé číslo. Zadejte poslední číslo znovu: ");
    }

    // 3. Vstup diference s kontrolou na kladnou hodnotu
    Console.Write("Zadejte diferenci (kladné celé číslo): ");
    int step;
    while (!int.TryParse(Console.ReadLine(), out step) || step <= 0)
    {
        Console.Write("Diference musí být kladné celé číslo větší než 0. Zadejte znovu: ");
    }

    // 4. Rekapitulace zadaných hodnot
    Console.WriteLine();
    Console.WriteLine("====================================");
    Console.WriteLine($"První číslo: {first}; Poslední číslo: {last}; Diference: {step}");
    Console.WriteLine("====================================");
    Console.WriteLine();

    // 5. Výpis řady
    Console.WriteLine("Výpis číselné řady:");
    if (first <= last)
    {
        int current = first;
        while (current <= last)
        {
            Console.WriteLine(current);
            current += step;
        }
    }
    else
    {
        Console.WriteLine("První číslo je větší než poslední — pro vzestupnou řadu nelze vypsat žádné prvky.");
    }

    // 6. Dotaz na opakování
    Console.WriteLine();
    Console.Write("Pro opakování programu stiskněte 'a' a potvrďte klávesou Enter: ");
    again = Console.ReadLine() ?? "";
}
```

---

## 2. Řídicí cyklus programu (Event / Repeat Loop)

```csharp
string again = "a";
while (again.ToLower() == "a")
{
    // ... tělo programu ...

    Console.Write("Pro opakování programu stiskněte 'a' a potvrďte Enterem: ");
    again = Console.ReadLine() ?? "";
}
```

### Princip:
- Proměnná `again` uchovává text zadaný uživatelem.
- Cyklus `while` testuje podmínku **před každým průchodem**. Protože je na začátku hodnota nastavena na `"a"`, tělo proběhne minimálně jednou.
- Metoda `.ToLower()` převádí text na malá písmena, takže program pokračuje i při zadání velkého písmene `A`.

---

## 3. Bezpečné načítání celočíselného vstupu

### Proč nepoužívat `int.Parse` u uživatelských vstupů?
```csharp
// NEVHODNÉ ŘEŠENÍ:
int first = int.Parse(Console.ReadLine());
```
Pokud uživatel zadá text (např. `"ahoj"`) nebo stiskne pouze Enter, metoda `int.Parse` vyvolá neošetřenou výjimku (`FormatException`) a celá aplikace okamžitě spadne.

### Správné řešení s oddělenou deklarací proměnné:
```csharp
Console.Write("Zadejte první číslo řady (celé číslo): ");
int first;
while (!int.TryParse(Console.ReadLine(), out first))
{
    Console.Write("Nezadali jste celé číslo. Zadejte první číslo znovu: ");
}
```

### Jak to funguje:
1. `int first;` nejprve vyhradí místo v paměti pro celé číslo.
2. `Console.ReadLine()` přečte řádek textu od uživatele.
3. `int.TryParse(...)` se pokusí text převést:
   - Pokud se převod **podaří**: uloží hodnotu přes parametr `out first` a vrátí `true`.
   - Pokud se převod **nezdaří**: vrátí `false` a program nespadne.
4. Operátor negace `!` otočí logickou hodnotu: pokud převod selhal (`!false` je `true`), cyklus `while` se zopakuje a požádá o vstup znovu.

---

## 4. Ošetření logických mezí (Diference nesmí být nulová)

```csharp
Console.Write("Zadejte diferenci (kladné celé číslo): ");
int step;
while (!int.TryParse(Console.ReadLine(), out step) || step <= 0)
{
    Console.Write("Diference musí být kladné celé číslo větší než 0. Zadejte znovu: ");
}
```

### Algoritmické riziko:
Pokud by diference (`step`) byla rovna `0`, hodnota proměnné `current` by se nikdy nezvýšila a cyklus výpisu by skončil **nekonečnou smyčkou**. Podmínka `step <= 0` brání zacyklení a vynucuje smysluplnou hodnotu.

---

## 5. Generování a výpis číselné řady

```csharp
int current = first;
while (current <= last)
{
    Console.WriteLine(current);
    current += step; // ekvivalent zápisu: current = current + step;
}
```

### Kroky algoritmu:
1. Řídicí proměnná `current` se nastaví na počáteční hodnotu `first`.
2. Podmínka `current <= last` hlídá, zda jsme nepřekročili horní mez.
3. Po vypsání se hodnota `current` zvětší o diferenci `step`.
4. Jakmile hodnota přesáhne `last`, cyklus se přirozeně zastaví.

---

## 6. Otázky k zamyšlení a obhajobě kódu

1. Co se stane, pokud uživatel zadá `first = 20` a `last = 5`? Proč je před výpisem zařazena podmínka `if (first <= last)`?
2. Jaké klíčové slovo v metodě `int.TryParse` umožňuje předat proměnnou tak, aby do ní metoda mohla zapsat výsledek?
3. Jak by bylo potřeba upravit podmínku a přičítání v cyklu, kdybychom chtěli vytvořit **sestupnou řadu** (např. od 100 do 0)?