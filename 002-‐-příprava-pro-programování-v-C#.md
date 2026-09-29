# Příprava pro programování v C#

## 1. Instalace nástrojů

1. **.NET SDK**  
   - Stáhněte z oficiálního webu: [https://dotnet.microsoft.com/en-us/download](https://dotnet.microsoft.com/en-us/download)  
   - Doporučeno: verze **.NET 8 (LTS)** nebo novější.  
   - *Poznámka:* Vždy stahujte instalační balíček označený jako **SDK** (obsahuje kompilátor, nástroje i běhové prostředí), nikoli pouze Runtime.

2. **Visual Studio Code**  
   - Stáhněte instalátor pro svůj operační systém: [https://code.visualstudio.com/Download](https://code.visualstudio.com/Download)  

3. **Rozšíření ve VS Code** (instaluje se v záložce Extensions – zkratka `Ctrl + Shift + X`):
   - **`C#` (Base language support for C#)** od Microsoftu:
     - Zajišťuje barevné zvýraznění syntaxe, inteligentní našeptávání kódu (IntelliSense) a možnost ladění (debugging).
     - **Nevyžaduje žádné přihlašování ani zakládání účtů.**
   - *Poznámka:* Neinstalujte rozšíření *C# Dev Kit* – to vyžaduje přihlášení k Microsoft účtu a pro naše účely není potřeba.

---

## 2. Ověření instalace

Otevřete terminál (ve Windows PowerShell / Příkazový řádek, případně integrovaný terminál ve VS Code pomocí zkratky `Ctrl + ~`):

```bash
dotnet --version
```

Pokud se vypíše číslo nainstalované verze (např. `8.0.xxx` nebo novější), prostředí je připraveno k použití.

---

## 3. Založení a spuštění projektu

Při zakládání a pojmenovávání složek **nikdy nepoužívejte mezery ani diakritiku**.

### Postup krok za krokem:

1. **Vytvoření nového konzolového projektu v terminálu:**
   ```bash
   dotnet new console -o program001-vypis-rady
   ```

2. **Přechod do vytvořené složky:**
   ```bash
   cd program001-vypis-rady
   ```

3. **Otevření projektu ve VS Code:**
   ```bash
   code .
   ```
   *(Příkaz `code .` otevře aktuální složku jako pracovní prostor. Je to zásadní krok pro to, aby editor viděl celý projekt a správně nabízel nápovědu.)*

4. **Sestavení a spuštění programu:**
   ```bash
   dotnet run
   ```
   *(Příkaz `dotnet build` slouží k pouhé kontrole kompilace a syntaktických chyb bez spuštění.)*

### Doporučený systém pojmenování:
Pro pořádek v souborech během cvičení budeme projekty systematicky číslovat:
- `program001-vypis-rady`
- `program002-soucet-cifer`
- `program003-pocet-bodu`

---

## 4. Rozdíl mezi Run a Debug

- **Run (`dotnet run`)**  
  - Standardní spuštění programu přímo v okně terminálu.  
  - Vhodné pro běžný běh i pro programy, které čtou vstup od uživatele z klávesnice (`Console.ReadLine`).

- **Debug (Ladění pod kontrolou debuggeru – klávesa `F5`)**  
  - Spustí program v režimu podrobného sledování běhu:
    - **Breakpoint (`F9`):** Kliknutím vlevo od čísla řádku (nebo stiskem `F9`) vložíte červený bod, na kterém se vykonávání programu zastaví.
    - **Krokování (`F10` – krok přes / `F11` – krok dovnitř):** Procházení programu řádek po řádku.
    - **Sledování proměnných (Variables / Watch):** Možnost v reálném čase sledovat, jak se proměnné v paměti plní a mění hodnoty.