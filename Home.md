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

# **Navodila za namestitev in prijavo v sistem**

## **Navodila za namestitev**

* ### **Prenos in namestitev:**
1. Prenesite in namestite platformo RoboFlow.
2. Namestite CVAT za začetno označevanje podatkov.
3. Prenesite Python in potrebne knjižnice (npr. TensorFlow, OpenCV).

* ### **Priprava podatkov:**
1. Snemanje z mobilno kamero na zadnjem delu vozila.
2. Prenos videoposnetkov na računalnik.
3. Uporaba RoboFlow za začetno označevanje slik.
4. Prenos označenih slik na lokalni računalnik za nadaljnjo obdelavo.

* ### **Treniranje modela:**
1. Uvoz podatkov v platformo za treniranje nevronskih mrež.
2. Konfiguracija in začetek treniranja modela.
3. Shranjevanje modela po končanem treniranju.

## **Prijava v sistem**

* ### **Dostop do sistema:**
1. Odprite platformo RoboFlow in se prijavite s svojim uporabniškim računom.
2. Uvozite potrebne podatke in konfiguracije.
3. Zaženite aplikacijo za zaznavanje ovir.

# **Ključni primeri uporabe**
## _Primer 1: Zaznavanje avtomobila_

> Kaj uporabnik želi narediti:
>> Uporabnik želi zaznati avtomobil med vzvratno vožnjo.

> Koraki izvedbe:
>> * Namestite kamero na zadnji del vozila.
>> * Vključite sistem za zaznavanje ovir.
>> * Sistem zazna avtomobil in opozori uporabnika.

> Rezultat:
>> Uporabnik je obveščen o prisotnosti avtomobila za vozilom.

## _Primer 2: Zaznavanje pešca_

> Kaj uporabnik želi narediti:
>> Uporabnik želi zaznati pešca med vzvratno vožnjo.

> Koraki izvedbe:
>> * Namestite kamero na zadnji del vozila.
>> * Vključite sistem za zaznavanje ovir.
>> * Sistem zazna pešca in opozori uporabnika.

> Rezultat:
>> Uporabnik je obveščen o prisotnosti pešca za vozilom.

## _Primer 3: Zaznavanje drevesa_

> Kaj uporabnik želi narediti:
>> Uporabnik želi zaznati drevo med vzvratno vožnjo.

> Koraki izvedbe:
>> * Namestite kamero na zadnji del vozila.
>> * Vključite sistem za zaznavanje ovir.
>> * Sistem zazna drevo in opozori uporabnika.

> Rezultat:
>> Uporabnik je obveščen o prisotnosti drevesa za vozilom.

## _Primer 4: Zaznavanje igralne žoge_

> Kaj uporabnik želi narediti:
>> Uporabnik želi zaznati igralno žogo med vzvratno vožnjo.

> Koraki izvedbe:
>> * Namestite kamero na zadnji del vozila.
>> * Vključite sistem za zaznavanje ovir.
>> * Sistem zazna igralno žogo in opozori uporabnika.

> Rezultat:
>> Uporabnik je obveščen o prisotnosti igralne žoge za vozilom.

## _Primer 5: Zaznavanje vseh ovir v realnem času_

> Kaj uporabnik želi narediti:
>> Uporabnik želi zaznati vse ovire v realnem času med vzvratno vožnjo.

> Koraki izvedbe:
>> * Namestite kamero na zadnji del vozila.
>> * Vključite sistem za zaznavanje ovir.
>> * Sistem zazna vse ovire in opozori uporabnika.

> Rezultat:
>> Uporabnik je obveščen o prisotnosti vseh ovir za vozilom v realnem času.

# **Dokumentacija izvedenih lastnosti**

## **Implementacija ključnih lastnosti**

  * ### **Lastnost 1: _Zajem podatkov_**

    1. **Namen implementacije:**
      Zajeti visokokakovostne slike različnih voznih scenarijev za treniranje modela.

    2. **Način implementacije:**
      Uporaba mobilne kamere, nameščene na zadnjem delu vozila, snemanje vožnje v različnih pogojih osvetlitve in lokacijah.

  * ### **Lastnost 2: _Anotacija podatkov_**

    1. **Namen implementacije:**
      Označiti slike za prepoznavanje ovir.

    2. **Način implementacije:**
      Uporaba orodja RoboFlow za ročno označevanje slik.

  * ### **Lastnost 3: _Augmentacija podatkov_**

    1. **Namen implementacije:**
      Povečati raznolikost podatkov za izboljšanje robustnosti modela.

    2. **Način implementacije:**
      Uporaba različnih vrst transformacij (vrtenje, zrcaljenje, spreminjanje svetlosti itd.).

  * ### **Lastnost 4: _Treniranje nevronske mreže_**

    1. **Namen implementacije:**
      Razviti model, ki natančno prepoznava ovire.

    2. **Način implementacije:**
      Uporaba platforme za treniranje nevronskih mrež, konfiguracija parametrov in začetek treniranja.

  * ### **Lastnost 5: _Realnočasovno zaznavanje ovir_**

    1. **Namen implementacije:**
      Omogočiti vozilu, da zazna in se odziva na ovire v realnem času.

    2. **Način implementacije:**
      Integracija treniranega modela v sistem za zaznavanje ovir in opozarjanje uporabnika na prisotnost ovir.