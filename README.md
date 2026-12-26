<img width="1920" height="929" alt="MatekAppok-—-A-Szupertitkos-Matek-Főhadiszállás-12-26-2026_02_39_PM" src="https://github.com/user-attachments/assets/f168f006-78eb-40b2-9c92-43ab54c8f402" />

# 🚀 Szupertitkos Matek Főhadiszállás!

Interaktív, játékos magyar nyelvű matematika-gyakorló webalkalmazás gyerekeknek, amely 11 minijátékon keresztül fejleszti a számérzéket, a logikát és az alapműveleteket[cite: 1].

> **Figyelem:** mellékhatásként kacagás és véletlen matekzseniség léphet fel![cite: 1]

## ✨ Főbb jellemzők

* **Főhadiszállás-nézet:** átlátható, kártyás menürendszer szintjelzéssel és gyors indítógombokkal[cite: 1].
* **11 tematikus minijáték:** külön karakterekkel, rövid mottókkal és célzott készségfókusszal[cite: 1].
* **Állapotsor és visszajelzés:** fejlécbeli státuszjelzők (pl. talált/megoldott elemek, pontok/csillagok, hang/beállítások), valamint lábléci poénok és gyors műveletek („Még egy kör”, „Válassz feladatot”)[cite: 1].
* **Gyerekbarát vizuális világ:** pasztell ég- és rét-háttér, színes CTA-gombok, nagy kontrasztú kártyák[cite: 1].

## 🎮 Játékok

| # | Játék neve | Fókusz / leírás | Gomb |
| :- | :--- | :--- | :--- |
| 1 | **Számbontó Lombház** | Számok bontása és összetétele baglyos környezetben | Húzz be & Játssz! |
| 2 | **Szörnyes Matek! (1-10)** | Alapozó számolás és műveletek 1–10-es tartományban | Szabadítsd el a Szörnyeket! |
| 3 | **Számeső** | Gyors felismerés és számolás leeső elemekkel | Elkapom őket! |
| 4 | **Számkígyó** | Sorozatok és számok gyűjtése a kígyó növeléséhez | Növesszük a Kígyót! |
| 5 | **Űrlépcső** | Számsorok, léptetés és kilövés előtti feladványok | Kilövésre Fel! |
| 6 | **Krokodil Kóstoló** | Számok összehasonlítása (`<`, `>`, `=`) | Etessük Krokót! |
| 7 | **Mérleg Műhely** | Egyenletek és egyensúlyozó számítások | Irány a Műhely! |
| 8 | **Béka Ugrás** | Ugrásokkal történő számolás és műveletgyakorlás | Ugorjunk a Tavon! |
| 9 | **Óra Manó** | Időleolvasás és órás feladványok | Tik Tak Indulás! |
| 10 | **Tükör Varázs** | Szimmetria és tükrözés / mintafelismerés | Varázsoljunk Tükröt! |
| 11 | **Duplázó & Felező** | Duplázás és felezés gépies gyakorlása | Induljon a Gép! |

*(A képernyőmentés alacsony felbontása miatt a kártyák apróbb címkéi és pontos pontszám-szabályai a forráskódból pontosítandók[cite: 1].)*

## 📁 Ajánlott projektstruktúra

```text
.
├── index.html            # Főhadiszállás (kártyarács, fejléc, lábléc)
├── styles/               # Reszponzív és tematikus CSS
├── js/
│   ├── app.js            # Navigáció, állapotkezelés, mentés
│   └── games/            # Külön modulok a 11 minijátékhoz
└── assets/               # Karakterillusztrációk, ikonok, hangeffektek
