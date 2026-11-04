# Úvod do polí v jazyce C# (Arrays)

Jednorozměrná pole představují první krok od práce s jednotlivými samostatnými proměnnými k práci s **kolekcemi dat**. Tento materiál slouží jako základní výkladový přehled.

---

## 1. Motivace: Proč potřebujeme pole?

Představme si, že máme načíst a spočítat průměrnou teplotu za 7 dní v týdnu.

### Špatné řešení (samostatné proměnné):
```csharp
int temp1 = 12;
int temp2 = 15;
int temp3 = 14;
int temp4 = 18;
int temp5 = 20;
int temp6 = 17;
int temp7 = 13;

int sum = temp1 + temp2 + temp3 + temp4 + temp5 + temp6 + temp7;
```
> **Problém:** Pokud bychom chtěli měřit teplotu za 365 dní, museli bychom napsat 365 proměnných. Nemůžeme použít cyklus, protože proměnné nemají společný index.

### Správné řešení (pole):
Pole sdruží hodnoty stejného typu pod **jeden název**, ke kterým přistupujeme pomocí **pořadového čísla (indexu)**:
```csharp
int[] temperatures = [12, 15, 14, 18, 20, 17, 13];
```

---

## 2. Anatomie pole a indexování od nuly

Pole v C# má **pevnou délku**, kterou musíme znát při jeho vytvoření (alokaci v paměti).

Pokud vezmeme naše naměřené teploty ze 7 dní v týdnu (`temperatures`), v paměti počítače budou uspořádány takto:

```
Index:         [0]      [1]      [2]      [3]      [4]      [5]      [6]
            ┌────────┬────────┬────────┬────────┬────────┬────────┬────────┐
Hodnota:    │   12   │   15   │   14   │   18   │   20   │   17   │   13   │
            └────────┴────────┴────────┴────────┴────────┴────────┴────────┘
Délka (Length): 7 prvků
První prvek (pondělí):   temperatures[0] == 12
Poslední prvek (neděle): temperatures[temperatures.Length - 1] (zde temperatures[6] == 13)
```

### Zlatá pravidla polí:
1. **Indexujeme vždy od 0:** První prvek je na pozici `0`, druhý na `1`.
2. **Poslední prvek má index `Length - 1`:** Pokud má pole délku 7, indexy jsou `0, 1, 2, 3, 4, 5, 6`.
3. **Pevná velikost:** Jakmile je pole jednou v paměti vytvořeno, jeho délku nelze za běhu zvětšit ani zmenšit.

---

## 3. Způsoby vytvoření a inicializace pole v C#

### A. Vytvoření prázdného pole zadané velikosti (naplní se nulami)
```csharp
// Vyhradí místo pro 5 celých čísel. Výchozí hodnoty jsou 0.
int[] numbers = new int[5];

// Zápis na konkrétní indexy:
numbers[0] = 42;
numbers[4] = 99;
```

### B. Vytvoření pole s okamžitým naplněním hodnot
```csharp
// Klasický zápis (C# 1.0+)
int[] grades = new int[] { 1, 2, 1, 3, 2 };

// Zkrácený zápis
int[] grades = { 1, 2, 1, 3, 2 };

// Moderní C# zápis (kolekční výrazy / collection expressions)
int[] grades = [1, 2, 1, 3, 2];
```

---

## 4. Práce s polem pomocí cyklů

### A. Standardní cyklus `for` (máme k dispozici index)
Ideální, pokud chceme pole měnit, nebo potřebujeme vědět, na jaké pozici se zrovna nacházíme:

```csharp
int[] numbers = [10, 20, 30, 40, 50];

for (int i = 0; i < numbers.Length; i++)
{
    Console.WriteLine($"Prvek na indexu {i} má hodnotu: {numbers[i]}");
}
```

### B. Cyklus `foreach` (pouze pro čtení hodnot)
Nejčistší a nejbezpečnější způsob, pokud chceme hodnoty pouze projít a vypsat:

```csharp
foreach (int value in numbers)
{
    Console.WriteLine(value);
}
```

---

## 5. Častá chyba: `IndexOutOfRangeException`

Pokud se pokusíte sáhnout na index, který v poli neexistuje, program okamžitě spadne:

```csharp
int[] items = new int[3]; // Indexy jsou pouze 0, 1, 2

// CHYBA! Program spadne na IndexOutOfRangeException:
items[3] = 100; 
```

---

## 6. Základní algoritmické vzory s polem (Praktické ukázky)

### Vzor 1: Součet a průměr prvků v poli
```csharp
int[] scores = [85, 92, 78, 64, 95];

int sum = 0;
for (int i = 0; i < scores.Length; i++)
{
    sum += scores[i];
}

double average = (double)sum / scores.Length;

Console.WriteLine($"Součet: {sum}");
Console.WriteLine($"Průměr: {average:F2}");
```

### Vzor 2: Hledání minima a maxima v poli
```csharp
int[] numbers = [34, 12, 89, 5, 67];

// Předpokládáme, že první prvek je zatím nejmenší i největší
int min = numbers[0];
int max = numbers[0];

for (int i = 1; i < numbers.Length; i++)
{
    if (numbers[i] < min)
    {
        min = numbers[i];
    }

    if (numbers[i] > max)
    {
        max = numbers[i];
    }
}

Console.WriteLine($"Nejmenší hodnota: {min}");
Console.WriteLine($"Největší hodnota: {max}");
```

---

## 7. Cvičení a kontrolní otázky pro studenty

### Kontrolní otázky:
1. Máme pole deklarované jako `int[] data = new int[10];`. Jaký je index prvního a jaký posledního prvku?
2. Co se stane, když se pokusíme přistoupit k prvku `data[10]`?
3. Jaký je rozdíl mezi cyklem `for` a `foreach` při práci s polem? Můžeme v cyklu `foreach` upravit hodnotu v poli?

### Mini-úlohy na hodinu:
1. **Obrácený výpis:** Vytvořte pole 6 čísel a pomocí cyklu `for` ho vypište od posledního prvku k prvnímu.
2. **Počítadlo splněných podmínek:** Vytvořte pole známek a spočítejte, kolikrát se v poli nachází jednička.