# Artimo – Vánoční losování dárků

Jednoduchá webová aplikace pro náhodné losování očíslovaných fyzických dárků na vánoční akci Artimo. Čistý HTML/CSS/JavaScript (`index.html`) a lokálně přibalené písmo Outfit (`fonts/`, licence SIL OFL). Bez backendu a externích služeb. Optimalizováno pro iPad na šířku (Safari), vizuální styl podle Artimo Boardu.

Nahoře je karusel liniových dárků s jedním velkým uprostřed. Po vylosování se pás posune na vybraný dárek, ten se otevře se světlem a jiskrami. Pod karuselem je přehled všech čísel, dole tlačítka.

## Ovládání

- **Losovat** – rovnoměrně náhodně vybere jeden dostupný dárek, otevře ho a zvýrazní.
- **Další** – potvrdí aktuální dárek jako definitivně vylosovaný.
- **Losovat jiný** – dítě si vylosovalo vlastní dárek: ten se zavře a vrátí pro další děti, aktuálnímu dítěti se vylosuje jiný. Odmítnuté dárky se v rámci jednoho tahu sčítají.
- Pokud už jiný dárek není, aplikace los nemění a nabídne tlačítko **Dítě dostalo rezervní dárek** (zruší tah, dárky se vrátí mezi dostupné).
- **F** (pravý horní roh) – přepne na celou obrazovku. Pokud ji prohlížeč nepovolí, spouštějte aplikaci z plochy (Sdílet → Přidat na plochu).
- **A** (pravý horní roh) – administrace: počet dárků 1–60 (výchozí 40), zrušení rozpracovaného tahu, vrácení posledního potvrzeného losu, nové losování. Rizikové akce vyžadují potvrzení.

## Ukládání

Stav se ukládá do `localStorage` po každé změně (klíč `artimo-gift-draw-v1`) a po obnovení stránky se přesně obnoví. Stav je vázaný na konkrétní prohlížeč a adresu – přechod z lokálního souboru na GitHub Pages ho nepřenese. Poškozená data se zahodí a začne nové losování; pokud ukládání nefunguje (např. soukromý režim), aplikace na to upozorní.

## Spuštění lokálně

```bash
python3 -m http.server 8000
# otevřít http://localhost:8000
```

Přímé otevření `index.html` (file://) obvykle funguje také, ale ukládání tam nemusí být spolehlivé.

## Nasazení na GitHub Pages

Settings → Pages → Source: *Deploy from a branch*, branch `main`, složka `/ (root)`. Po načtení stránky aplikace nepotřebuje internet; pro jistotu stránku před akcí nenechávejte znovu načítat bez připojení.
