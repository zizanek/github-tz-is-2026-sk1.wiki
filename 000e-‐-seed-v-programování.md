# Co je to Seed (semínko) v programování?

Při práci s pseudonáhodnými čísly v jazyce C# (např. pomocí třídy `Random`) často narážíme na pojem **seed** (česky doslova *semínko* nebo *počáteční stav*). Tento přehled vysvětluje, co seed přesně představuje, jak funguje pod kapotou a k čemu je v praxi nepostradatelný.

---

## 1. Základní princip: Počítač neumí vymyslet náhodu

Běžný procesor počítače je deterministický stroj. To znamená, že na stejný vstup vždy vrátí stejný výstup – neumí si číslo „jen tak vymyslet“. 

Místo skutečné náhody používá **deterministický matematický vzorec** (např. *Lineární kongruentní generátor*), který v každém kroku počítá další číslo podle předchozího:

$$X_{n+1} = (a \cdot X_n + c) \pmod m$$

Aby tento vzorec mohl vůbec vygenerovat **první číslo** ($X_1$), potřebuje výchozí hodnotu $X_0$, od které se odrazí. A touto výchozí hodnotou je právě **seed**.

---

## 2. Názorná analogie: Kniha náhodných čísel

Představte si tlustou tištěnou knihu, kde jsou na každé stránce vypsány dlouhé sloupce zdánlivě náhodných čísel:

* **Algoritmus generátoru:** Pravidlo, které říká: *„Přečti aktuální číslo a otoč na další řádek / stránku.“*
* **Seed:** **Číslo stránky, na které knihu poprvé otevřete.**

### Důsledky této analogie:
1. **Stejný seed $\rightarrow$ stejná čísla:**  
   Pokud dvěma studentům řeknete: *„Otevřete knihu na straně 42 a čtěte čísla za sebou,“* oba přečtou **naprosto stejnou posloupnost čísel ve stejném pořadí**.
2. **Různý seed $\rightarrow$ jiná čísla:**  
   Pokud jeden student otevře knihu na straně 10 a druhý na straně 88, každý dostane úplně jinou sekvenci hodnot.

---

## 3. Ukázka v C#: Pevný vs. automatický seed

### A. Pevný seed (opakovatelné chování)
Pokud konstruktoru `Random` předáme celé číslo, nastavíme pevný počáteční bod:

```csharp
// Dva samostatné generátory se stejným seedem (42)
Random rng1 = new Random(42);
Random rng2 = new Random(42);

// Obě instance vygenerují totožnou hodnotu:
Console.WriteLine(rng1.Next(1, 100)); // např. 67
Console.WriteLine(rng2.Next(1, 100)); // přesně těch samých 67

Console.WriteLine(rng1.Next(1, 100)); // např. 23
Console.WriteLine(rng2.Next(1, 100)); // přesně těch samých 23
```
> Program poběží pokaždé stejně – zítra, za týden i na jiném počítači.

### B. Výchozí konstruktor bez parametru (`new Random()`)
Pokud seed nezadáme, systém si počáteční stav určí sám:

```csharp
Random rng = new Random();
```
* **Historicky (starší .NET Framework):** Seed se odvozoval od systémového času (`Environment.TickCount`). Pokud programátor vytvořil dvě instance `new Random()` rychle za sebou v cyklu, měly shodný čas a chrlily duplicitní čísla.
* **Moderní .NET (.NET Core, .NET 6/8/9):** Runtime inicializuje generátor pomocí systémového zdroje entropie (globální bezpečný generátor OS), takže každá nová instance je odlišná a nezávislá.

---

## 4. K čemu je pevný seed v praxi?

Studenti se často logicky ptají: *„Proč bychom vůbec chtěli, aby náhoda byla předvídatelná a pokaždé stejná?“*

### 1. Procedurální generování světů (Minecraft, hry)
V hrách s obrovským otevřeným světem (např. *Minecraft*) by ukládání každého stromu, jeskyně a hory na disk zabíralo desítky gigabajtů. Místo toho hra uloží pouze **jedno číslo – seed světa**.
* Matematický algoritmus z tohoto čísla vygeneruje celý svět v reálném čase.
* Pokud pošlete kamarádovi svůj seed, vygeneruje se mu **do posledního detailu identická mapa**.

### 2. Ladění chyb (Debugging)
Představte si hru nebo simulaci, ve které program spadne na skrytou chybu jen při určitém nepříznivém hodu kostkou (např. po 50 tazích):
* Pokud je náhoda pokaždé jiná, chybu se vám nemusí podařit znovu nasimulovat.
* Pokud v testovacím režimu použijete **pevný seed**, situace nastane pokaždé ve stejný moment. Můžete zapnout debugger, krok po kroku chybu najít a opravit.

### 3. Automatické jednotkové testy (Unit Testing)
Při testování algoritmů (např. řazení pole) potřebujeme otestovat chování na velkých sadách náhodných dat. Test však musí být **opakovatelný** a stabilní, aby v případě selhání bylo jasné, že se rozbil kód, a ne že „jen padla divná čísla“.

---

## Shrnutí pro výuku

| Vlastnost | `new Random(seed)` | `new Random()` |
| :--- | :--- | :--- |
| **Určení seedu** | Ručně zadané číslo programátorem | Automaticky ze systému |
| **Předvídatelnost** | 100% reprodukovatelná sekvence | Pokaždé jiná sekvence |
| **Vhodné pro** | Testování, ladění, generátory světů | Běžné hry, náhodné losování |