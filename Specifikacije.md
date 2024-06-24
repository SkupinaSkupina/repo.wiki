# **Projektne Specifikacije**

* ## **Opredelitev namena projekta**

Namen projekta "Umetna inteligenca v avtonomni vožnji" je razviti zmogljiv sistem, ki omogoča avtomobilom zaznavanje in odzivanje na ovire med vzvratno vožnjo. Ciljna skupina uporabnikov so proizvajalci avtomobilov in razvijalci avtonomnih sistemov, ki potrebujejo rešitev za izboljšanje varnosti in učinkovitosti vozil pri vzvratni vožnji.

* ## **Opis rešitve**

Naša rešitev vključuje razvoj in treniranje modela nevronske mreže, ki zaznava in se odziva na ovire, kot so avtomobili, pešci, drevesa in igralne žoge. Sistem uporablja zajem podatkov z mobilno kamero, nameščeno na zadnji del vozila, ter obdelavo teh podatkov z uporabo platform za označevanje in augmentacijo podatkov. Model analizira slike iz različnih scenarijev, kar omogoča natančno prepoznavanje ovir.

* ## **Funkcionalne zahteve**

> ### Ključne funkcionalnosti:
1. Zajemanje podatkov z mobilno kamero.
2. Analiza in označevanje slik.
3. Treniranje nevronske mreže za prepoznavanje ovir.
4. Implementacija sistema v vozilo za realnočasovno zaznavanje ovir.
> ### Sistemske zahteve:
1. Strojna oprema: Mobilna kamera, računalnik za obdelavo podatkov.
2. Programska oprema: CVAT, RoboFlow, platforma za treniranje nevronskih mrež.
3. Shramba podatkov: Prostorska zahtevnost približno 1 GB za surove slike.