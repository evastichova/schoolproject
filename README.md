# Predikce a optimalizace cen produktů (Machine Learning projekt)
Tento projekt se zabývá analýzou retailových dat a vývojem pokročilých predictive models pro optimalizaci cenotvorby produktů. Cílem je předpovídat optimální cenu na základě historického vývoje, hodnocení produktů, chování konkurence a logistických parametrů.  Hlavní důraz byl kladen na robustní validaci modelů v čase a srovnání různých algoritmů od klasické lineární regrese až po pokročilé gradient boosting metody.
## Hlavní přínosy projektu
Zvýšení přesnosti cenotvorby: Nejlepší model dokáže předpovědět cenu s průměrnou chybou pouhých 2,56 Kč.
Identifikace klíčových faktorů: Analýza odhalila, jak velký vliv má na cenu hodnocení zákazníků v kombinaci s konkurenčními nabídkami.
Zjednodušení datové sady: Pomocí regularizačních technik bylo identifikováno 8 klíčových příznaků, což klientovi zjednoduší sběr dat do budoucna.
## Použité modely a výsledky
Pro zajištění maximální objektivity byly modely validovány pomocí TimeSeriesSplit (5 foldů). Jako srovnávací laťka (Baseline) posloužila predikce průměrnou hodnotou.
### Přehled výkonnosti modelů (podle MAE)
| Model | Průměrné MAE (Kč) | Zlepšení oproti Baseline | Status |
| :--- | :---: | :---: | :--- |
| **XGBoost** | **2,56** | **95,4 %** | **Vítězný model (Nasazen)** |
| Lasso | 4,54 | 91,9 % | Nejlepší interpretovatelný model |
| Elastic Net | 5,07 | 90,9 % | Stabilní lineární model |
| Ridge | 5,11 | 90,8 % | Lineární model s L2 regularizací |
| LightGBM | 5,31 | 90,5 % | Velmi rychlý trénink (0,08 s) |
| Lineární regrese | 7,00 | 87,4 % | Základní lineární přístup |
| Random Forest | 7,54 | 86,5 % | Robustní ensemble model |
| Baseline | 55,70 | 0,0 % | Průměrná hodnota |
Poznámka k ARIMA/SARIMA: Statistické modely typu ARIMA vykazovaly v této úloze vysokou nestabilitu a extrémní výkyvy v predikcích do záporných hodnot, proto nebyly pro finální nasazení doporučeny.
## Klíčové faktory ovlivňující cenu (Feature Importance)
Díky pokročilým modelům (XGBoost, LightGBM) a regularizaci (Lasso) byly identifikovány nejdůležitější parametry pro byznys:  
1. lag_price (Zpožděná cena): Nejsilnější faktor (~58,7 % důležitosti), který ukazuje na silnou setrvačnost trhu
2. price_x_score: Interakce mezi cenou a hodnocením produktu – zákazníci reflektují poměr ceny a kvality
3. freight_ratio a price_vs_avg_comp: Logistické náklady a pozice vůči průměrné ceně konkurence
Lasso regrese navíc úspěšně vynulovala 35 ze 43 příznaků (včetně časových indikátorů jako holiday nebo weekend). To potvrzuje, že pro měsíční predikce nejsou tyto krátkodobé výkyvy podstatné a model lze výrazně zjednodušit.
## Struktura projektu
ML_ukol_pro_klienta.ipynb – Hlavní Jupyter notebook s kompletním workflow (EDA, preprocessing, trénování, validace a vyhodnocení)
data/ – Složka obsahující zdrojová a transformovaná data v CSV formátu
models/ – Uložené natrénované modely připravené pro produkci (např. xgboost_final.json) 
