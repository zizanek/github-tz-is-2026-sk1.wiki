# Práce s barvami v konzoli v jazyce C#

Konzolová aplikace nemusí být pouze černobílá. Jazyk C# poskytuje přímé nástroje pro změnu **barvy písma** (popředí) i **barvy podkladu** (pozadí textu). Správné použití barev výrazně zvyšuje přehlednost uživatelského rozhraní – např. pro zvýraznění chyb, úspěšných akcí nebo při tvorbě grafiky z textových znaků.

---

## 1. Dvě základní vlastnosti: Foreground vs. Background

Pro změnu barev v C# pracujeme se statickými vlastnostmi třídy `Console`:

* **`Console.ForegroundColor`** – nastavuje barvu samotného textu (písma).
* **`Console.BackgroundColor`** – nastavuje barvu pozadí (podkladu pod textem).

Hodnotu vybíráme z výčtového typu (**enum**) `ConsoleColor`.

```csharp
// Nastavení purpurového písma na zeleném pozadí
Console.ForegroundColor = ConsoleColor.Magenta;
Console.BackgroundColor = ConsoleColor.Green;

Console.WriteLine("Tento text je purpurový na zeleném pozadí!");
```

---

## 2. Zlaté pravidlo: Vždy vracet původní barvy (`ResetColor`)

Nejčastější začátečnická chyba je, že student změní barvu, vypíše zprávu a zapomene ji vrátit zpět. Od toho okamžiku zůstane celá konzole obarvená (včetně systémových výpisů nebo dalších hlášení).

K tomu slouží metoda:

```csharp
Console.ResetColor();
```

### Správný návrhový vzor (Změnit $\rightarrow$ Vypsat $\rightarrow$ Vrátit zpět):

```csharp
// 1. Změna barvy pro důležité upozornění
Console.ForegroundColor = ConsoleColor.Red;

// 2. Samotný výpis
Console.WriteLine("CHYBA: Zadaná hodnota musí být větší než 0!");

// 3. Okamžitý návrat do výchozího stavu konzole
Console.ResetColor();
```

---

## 3. Přehled dostupných barev (`ConsoleColor`)

Konzole ve standardním prostředí Windows/Linux podporuje **16 základních barev**:

| Tmavší odstíny | Světlejší / jasné odstíny |
| :--- | :--- |
| `ConsoleColor.Black` | `ConsoleColor.DarkGray` |
| `ConsoleColor.DarkBlue` | `ConsoleColor.Blue` |
| `ConsoleColor.DarkGreen` | `ConsoleColor.Green` |
| `ConsoleColor.DarkCyan` | `ConsoleColor.Cyan` |
| `ConsoleColor.DarkRed` | `ConsoleColor.Red` |
| `ConsoleColor.DarkMagenta` | `ConsoleColor.Magenta` |
| `ConsoleColor.DarkYellow` | `ConsoleColor.Yellow` |
| `ConsoleColor.Gray` (výchozí text) | `ConsoleColor.White` |

> **Tip:** Vyvarujte se kombinací se špatným kontrastem, např. žlutý text na bílém pozadí nebo tmavě modrý na černém pozadí – text je pak nečitelný.

---

## 4. Obarvení celé obrazovky konzole

Pokud nastavíte `Console.BackgroundColor`, barví se pouze podklad právě zapisovaných znaků. Pokud chcete změnit pozadí **úplně celé konzole**, musíte po nastavení barvy zavolat `Console.Clear()`:

```csharp
// Nastaví modré plátno pro celou konzoli
Console.BackgroundColor = ConsoleColor.Blue;
Console.ForegroundColor = ConsoleColor.White;

// Clear aplikuje barvu pozadí na celou plochu okna
Console.Clear();

Console.WriteLine("Celá obrazovka má modré pozadí s bílým textem.");

// Na konci nezapomeneme uvést konzoli do pořádku
Console.ResetColor();
```

---

## 5. Praktické využití v našich úlohách

### A. Zpětná vazba při validaci vstupu (Defenzivní programování)
Při chybovém zadání od uživatele obarvíme pouze chybovou hlášku:

```csharp
Console.Write("Zadejte šířku: ");
int width;
while (!int.TryParse(Console.ReadLine(), out width) || width <= 0)
{
    Console.ForegroundColor = ConsoleColor.Red;
    Console.Write("Chyba! Zadejte kladné celé číslo: ");
    Console.ResetColor();
}
```

### B. Obarvení vykreslovaného obrazce (Trojúhelník / Obdélník)
Rám nebo tělo obrazce můžeme zvýraznit libovolnou barvou:

```csharp
Console.ForegroundColor = ConsoleColor.Yellow;

for (int i = 1; i <= height; i++)
{
    for (int j = 1; j <= width; j++)
    {
        Console.Write("* ");
    }
    Console.WriteLine();
}

Console.ResetColor();
```

### C. Šachovnice (Střídání barev podle pozice)
Využití zbytku po dělení (`% 2`) na součtu řádku a sloupce `(i + j)`:

```csharp
for (int i = 0; i < 8; i++)
{
    for (int j = 0; j < 8; j++)
    {
        if ((i + j) % 2 == 0)
        {
            Console.BackgroundColor = ConsoleColor.White;
        }
        else
        {
            Console.BackgroundColor = ConsoleColor.DarkGray;
        }

        Console.Write("  "); // Dvě mezery vytvoří čtvercové pole
    }
    Console.ResetColor();
    Console.WriteLine();
}
Console.ResetColor();
```

---

## 6. Otázky a úkoly k procvičení pro studenty

1. Co se stane, když před `Console.Clear()` nastavíte `Console.BackgroundColor = ConsoleColor.DarkRed;`?
2. Proč je kriticky důležité volat metodu `Console.ResetColor()`?
3. **Mini-úkol:** Upravte program pro vykreslení obdélníku tak, aby se sudé řádky vykreslovaly zeleně (`ConsoleColor.Green`) a liché řádky azurově (`ConsoleColor.Cyan`).