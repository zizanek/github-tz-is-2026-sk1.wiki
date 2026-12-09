# Řazení dat a algoritmus Bubble sort

## 1. Obecný úvod do řazení

**Řazení (třídění, angl. *sorting*)** je jedním z nejzákladnějších a nejčastějších problémů v informatice. Jde o proces uspořádání prvků v datové struktuře (např. v poli nebo seznamu) podle určitého předem daného kritéria – nejčastěji **vzestupně** (od nejmenšího po největší, např. `1, 2, 3...` nebo `A–Z`) nebo **sestupně** (od největšího po nejmenší).

### Proč data vůbec řadíme?
* **Rychlé vyhledávání:** V seřazeném poli můžeme hledat mnohem efektivněji (např. metodou půlení intervalů – binárním vyhledáváním), než když musíme projít každý prvek jeden po druhém.
* **Přehlednost pro uživatele:** Žebříčky výsledků, výpisy transakcí podle data, seznam studentů podle abecedy nebo zboží seřazené podle ceny.
* **Snazší hledání extrémů a duplicit:** V seřazeném poli okamžitě vidíme minimum, maximum, medián i sousedící stejné prvky.

### Základní pojmy spojené s řazením
* **Vnitřní vs. vnější řazení:** Při *vnitřním řazení* se všechna data vejdou najednou do operační paměti RAM (to je náš případ s polem). *Vnější řazení* se používá u obrovských objemů dat uložených na disku.
* **Stabilita algoritmu:** Řadicí algoritmus je *stabilní*, pokud zachovává původní vzájemné pořadí prvků se stejnou hodnotou (např. dva studenti se stejným počtem bodů zůstanou ve stejném pořadí, v jakém byli před seřazením). Bubble sort je stabilní algoritmus.
* **Řazení na místě (In-place):** Algoritmus nepotřebuje zakládat druhé stejně velké pomocné pole, ale prvky přeuspořádává přímo v původním poli (vyžaduje jen minimum pomocné paměti, např. jednu proměnnou pro prohození).

---

## 2. Princip algoritmu Bubble sort (Bublinkové řazení)

**Bubble sort** (bublinkové řazení) patří mezi základní a nejjednodušší řadicí algoritmy. Svůj název získal podle toho, že prvky s vyšší (nebo nižší) hodnotou postupně „probublávají“ na konec pole jako bublinky ve vodě.

### Jak algoritmus funguje krok za krokem?

1. Algoritmus prochází polem od začátku a vždy **porovnává dva sousední prvky** (`pole[j]` a `pole[j + 1]`).
2. Pokud jsou prvky ve špatném pořadí (např. při vzestupném řazení je levý prvek větší než pravý), **prohodí je**.
3. Po prvním kompletním průchodu polem je na poslední pozici zaručeně největší prvek.
4. V dalším průchodu už proto nemusíme kontrolovat poslední prvek – oblast neseřazených prvků se s každým průchodem o 1 zkracuje.
5. Celý proces se opakuje $(n - 1)$-krát, kde $n$ je počet prvků v poli.

---

## 3. Výměna dvou proměnných v paměti

Pro prohození dvou prvků v poli nemůžeme napsat `a = b; b = a;`, protože bychom si přepsali původní hodnotu proměnné `a`. Používáme tzv. **trojúhelníkovou výměnu** s pomocnou proměnnou `tmp` (temporary):

```csharp
int tmp = myRandNumbs[j + 1];          // 1. Uložíme si pravý prvek bokem
myRandNumbs[j + 1] = myRandNumbs[j];   // 2. Pravý prvek přepíšeme levým
myRandNumbs[j] = tmp;                  // 3. Do levého vložíme uloženou hodnotu
```

---

## 4. Analýza algoritmu a časová složitost

Při analýze sledujeme dvě základní operace:

* **Počet porovnání (`numberCompare`):** Kolikrát program vyhodnotil podmínku `myRandNumbs[j] > myRandNumbs[j + 1]`.
* **Počet výměn (`numberChange`):** Kolikrát musel program prvky skutečně prohodit.

### Matematický pohled na počet porovnání

V 1. průchodu provedeme $(n - 1)$ porovnání, ve 2. průchodu $(n - 2)$ porovnání, ..., v posledním $1$ porovnání. Celkový počet porovnání je součtem aritmetické posloupnosti:

$$
\text{Počet porovnání} = \frac{n \cdot (n - 1)}{2} = \frac{n^2 - n}{2}
$$

* Pro $n = 10$ prvků provede algoritmus vždy $\frac{10 \cdot 9}{2} = 45$ porovnání.
* Pro $n = 1000$ prvků provede již $499\,500$ porovnání.

Z toho vyplývá **kvadratická časová složitost** $O(n^2)$. Pokud zvětšíme počet prvků $10\times$, doba výpočtu vzroste přibližně $100\times$.

---

## 5. Tipy pro navazující samostatnou úlohu (`program008b`)

Až budete řešit samostatný úkol se sestupným řazením a druhým největším číslem, dejte pozor na dvě věci:

1. **Sestupné řazení:** Změna ze vzestupného na sestupné řazení vyžaduje úpravu jediného relačního operátoru v podmínce porovnání sousedů (`<` místo `>`).
2. **Pozor na duplicity při hledání druhého největšího čísla!**
   Podívejte se na ukázkový vstup ze zadání:
   `14; 14; 12; 11; 9; 7; 4; 3; 2; 0;`

   * Na indexu `0` je maximum (`14`).
   * Na indexu `1` je ale znovu hodnota `14`!
   * **Druhé největší číslo** proto nemusí být nutně na indexu `[1]`. Musíte v seřazeném poli najít první prvek, který je **ostře menší** než maximum (`prvek < max`). Zároveň je vhodné ošetřit situaci, kdy jsou všechna vygenerovaná čísla stejná (např. `5; 5; 5;`) a druhé největší číslo vůbec neexistuje.