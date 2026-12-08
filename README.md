# Sleva 75 % na jízdné: dopad na státní rozpočet

Interaktivní analýza toho, kolik bude stát návrat 75% slevy na jízdné pro studenty a seniory a na co bude mít dopady. Stav k prosinci 2026.

**Živá stránka: https://gjumle.github.io/sleva-jizdne-75/**

Celá analýza je jedna statická stránka [`index.html`](index.html) bez závislostí (kromě Google Fonts). Stačí ji otevřít v prohlížeči.

## Co stránka obsahuje

- **Model nákladů 2027–2030** s nastavitelnými parametry: výše slevy, datum zavedení, reakce cestujících na cenu (elasticita), růst jízdného a skupiny (studenti, senioři, děti a žáci).
- **Dvě varianty:** plošná sleva, nebo karta podle rakouského vzoru (vyšší sleva jen s osobní kartou za roční poplatek, pro nízkopříjmové zdarma).
- **Rozpočet v souvislostech:** srovnání se státním rozpočtem 2027 (výdaje 2 585 mld. Kč, schodek 386 mld. Kč).
- **Historie 2018–2022:** náklady, počty cestujících, zneužívání slev a strop kompenzací z roku 2020.
- **Srovnání s Evropou:** Slovensko, Polsko, Maďarsko, Rakousko, Německo, Lucembursko, Malta a Estonsko.
- **Dopady** na cestující, dopravce, kraje, dopravu a klima, veřejné finance a sociální oblast.
- **Metodika a zdroje.**

## Hlavní výsledky (výchozí nastavení, studenti a senioři)

| | Navýšení nákladů za rok 2028 |
|---|---:|
| Plošná sleva 75 % | 2,41 mld. Kč |
| Karta podle rakouského vzoru | 1,57 mld. Kč |

Druhé pololetí 2027 (zavedení od 1. 7. 2027) vychází při plošné slevě na zhruba 1,2 mld. Kč, takže vládou vyčleněných 1,6 mld. Kč stačí.

## Metodika ve zkratce

- Výchozí náklad roku 2026 (odhad 5,35 mld. Kč z plateb za leden až říjen) se rozdělí na skupiny podle podílů ministerstva dopravy: studenti 39,3 %, děti a žáci 37,3 %, senioři 19 %.
- Každá skupina roste o růst jízdného a změnu počtu lidí v ní.
- Při slevě *d* místo 50 % stát platí za každou cestu *d*/0,5násobek a počet cest se změní podle ((1 − *d*)/0,5)^(−ε).
- Výchozí elasticita 0,2 vychází z porovnání let 2019 (75 %) a 2023 (50 %).

Projekce jsou vlastní výpočet, ne oficiální odhad. Počty studentů a dětí, podíly držitelů karty a soustředění cest u nich jsou předpoklady.

## Hlavní zdroje

- Ministerstvo dopravy: údaje o kompenzacích slev (přes ČTK, Zdopravy.cz)
- Ministerstvo financí: státní rozpočet 2026 a návrh na 2027
- ČSÚ: počet seniorů a projekce obyvatelstva
- Úplný seznam odkazů je v oddílu *Metodika a zdroje* na stránce.
