# Upotreba modela mašinskog učenja u proceni kreditnog rizika klijenata bez kreditne istorije

**Bachelor's thesis** · Fakultet tehničkih nauka, Univerzitet u Novom Sadu · 2026
Autor: Marko Joknić · Mentor: doc. dr Miroslav Ferenčak

## O radu

Rad se bavi procenom kreditnog rizika klijenata za koje prethodna kreditna istorija nije dostupna. Procena se zasniva isključivo na podacima koji postoje u trenutku podnošenja kreditne prijave: prihodi, zaposlenje, karakteristike kredita, domaćinstvo i stanovanje.

Rad ima dva dela:
- **Predikcija:** poređenje pristupa različite složenosti pod istim uslovima i na istim podacima
- **Analiza faktora rizika:** koje karakteristike klijenta su povezane sa kreditnim rizikom i kako ih modeli koriste

## Podaci

[Home Credit Default Risk](https://www.kaggle.com/c/home-credit-default-risk) (Kaggle), tabela `application_train.csv`: 307.511 kreditnih prijava, 122 kolone.
Kolone vezane za kreditnu istoriju i eksterne skorove (`EXT_SOURCE_*`, `AMT_REQ_CREDIT_BUREAU_*`) su isključene.

## Šta je urađeno

**Priprema podataka**
- Čišćenje anomalija i nevalidnih vrednosti
- Konstrukcija novih obeležja: odnosi kredita, anuiteta i prihoda, pokazatelji domaćinstva, indikatori nedostajućih podataka
- Odvojena priprema za logističku regresiju (selekcija obeležja, VIF, standardizacija) i za modele zasnovane na stablima
- WOE kodiranje tipa organizacije

**Modeli**
- Scorecard zasnovan na unapred definisanim pravilima (bazna linija)
- Logistička regresija sa Elastic Net regularizacijom
- Random Forest
- XGBoost

**Treniranje i evaluacija**
- Stratifikovana podela na trening i test skup, 5-fold unakrsna validacija
- Optimizacija hiperparametara po ROC-AUC
- Izbor praga odlučivanja maksimizacijom F2 mere, uz veći značaj Recall-a
- Ispitivanje balansiranja klasa (SMOTEENN) i kalibracije verovatnoća

**Analiza faktora rizika**
- Stopa defaulta po starosti, obrazovanju, stanovanju i tipu organizacije
- Feature Importance i SHAP interpretacija XGBoost modela

## Sadržaj repozitorijuma

- `diplomski.ipynb`: kompletan pipeline, od pripreme podataka preko modela i evaluacije do analize faktora rizika
