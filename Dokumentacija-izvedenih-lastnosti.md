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