# Příprava pro programování v C#

## 1. Instalace

1. **.NET SDK**  
   - stáhneme z [https://dotnet.microsoft.com/en-us/download](https://dotnet.microsoft.com/en-us/download)  
   - SDK obsahuje vše potřebné pro kompilaci a běh C# programů  

2. **Visual Studio Code**  
   - stáhneme systémový instalátor z [https://code.visualstudio.com/Download](https://code.visualstudio.com/Download)  

3. **Rozšíření ve VS Code**
   - **C# Dev Kit** – hlavní rozšíření pro C# od Microsoftu  
     - moderní, rychlé, podpora .NET 8/9  
     - integrované ladění bez nutnosti generovat `launch.json`  
   - **.NET Install Tool**  
     - pomocník pro VS Code, který kontroluje instalaci .NET SDK a umí nabídnout stažení  
     - není to SDK, jen podpora pro rozšíření  

---

## 2. Ověření instalace

V terminálu (VS Code nebo Windows) spustíme:  

```bash
dotnet --version
```

---

## 3. Příklad založení projektu/programu a následné spuštění

`dotnet new console -o <název-programu>`

`cd <název-programu>`

`dotnet run` nebo `dotnet build`

Programy v rámci cvičení budu pojmenovávat systematicky (samozřejmě vy si je můžete pojmenovat, jak uznáte za vhodné, ale je dobré si zvolit nějaký systém).

Příklad:
```
program001-vypis-rady
program002-soucet-cifer

atd.

```

---

## 4. Rozdíl mezi Run a Debug


- **Run** → jen spustí program, výstup se zobrazí v terminálu.  
- **Debug** → spustí program pod kontrolou debuggeru:
  - možnost zastavit kód na breakpointech  
  - krokovat 
  - sledovat hodnoty proměnných  