# Backtest walk-forward i kalibracja (ETAP 5)

Wygenerowano automatycznie: 2027-01-01T05:23:15Z (`python -m app.backtest run`, workflow „Backtest i kalibracja”). Nie edytować ręcznie.

## Werdykt

| Rozgrywki | Status | Uzasadnienie |
|---|---|---|
| Premier League | ⏳ w walidacji — typy wyłączone | h2h: optymalna waga modelu 0.00 — rynek bez marży prognozuje lepiej; totals: optymalna waga modelu 0.00 — rynek bez marży prognozuje lepiej |
| La Liga | ⏳ w walidacji — typy wyłączone | h2h: optymalna waga modelu 0.00 — rynek bez marży prognozuje lepiej; totals: optymalna waga modelu 0.00 — rynek bez marży prognozuje lepiej |
| Bundesliga | ⏳ w walidacji — typy wyłączone | h2h: optymalna waga modelu 0.00 — rynek bez marży prognozuje lepiej; totals: optymalna waga modelu 0.00 — rynek bez marży prognozuje lepiej |
| Ekstraklasa | ⏳ w walidacji — typy wyłączone | h2h: optymalna waga modelu 0.00 — rynek bez marży prognozuje lepiej |
| NBA | ⏳ w walidacji — typy wyłączone | h2h: optymalna waga modelu 0.00 — rynek bez marży prognozuje lepiej; spreads: optymalna waga modelu 0.00 — rynek bez marży prognozuje lepiej; totals: optymalna waga modelu 0.00 — rynek bez marży prognozuje lepiej |
| Liga Mistrzów | ⏳ w walidacji — typy wyłączone | ratingi międzyligowe; brak darmowej historii kursów pucharowych — waga jak w ligach krajowych, walidacja na kursach zbieranych na bieżąco |
| Liga Europy | ⏳ w walidacji — typy wyłączone | ratingi międzyligowe; brak darmowej historii kursów pucharowych — waga jak w ligach krajowych, walidacja na kursach zbieranych na bieżąco |
| Euroliga | — tylko kursy rynku | brak darmowego źródła wyników Euroligi do modelu |

## Metoda

- **Walk-forward, bez wycieku danych.** Model piłkarski (Dixon–Coles) jest dopasowywany co tydzień (poniedziałek rano), tylko na meczach rozegranych wcześniej (okno 2 lata), i prognozuje mecze kolejnych 7 dni. NBA: codziennie przed meczami, okno ~1,5 sezonu.
- **Rynek jako punkt odniesienia.** Prawdopodobieństwo rynku = kursy referencyjne bez marży: Pinnacle przed meczem; gdy Pinnacle znika z plików (od 2025) — Betfair Exchange; w ostateczności średnia rynku. Ekstraklasa ma w pliku tylko kursy zamknięcia (najmocniejszy rynek → test ostrożny). NBA: konsensus zamknięcia (sportsbookreviewsonline), handicap i suma przy kursie 1,909.
- **Okres strojenia i okres testowy.** Piłka: strojenie do 30.06.2025, test od 1.07.2025 (sezon 2025/26 i bieżący). NBA: strojenie 2019/20–2021/22, test 2022/23. Na okresie testowym niczego się nie dobiera.
- **Dobór na okresie strojenia:** zanik czasowy modelu (XI) — minimalny log-loss surowego modelu; waga model/rynek — minimalny log-loss mieszanki (siatka co 0,05); skala niepewności — średnia rozbieżność model–rynek ≈ 1 półszerokość przedziału; progi min. EV 2%, 3%, 4%, 5%, 6%, 8% i maks. rozbieżności 5%, 8%, 12% — maksimum (ROI − 1 błąd standardowy), min. 60 typów.
- **Symulacja zakładów = ten sam kod co na żywo** (`engine.evaluate.price_market`): ta sama ocena jakości, progi, limit kursu 5,0, maks. 2 typy na mecz. Kurs wzięty = najlepszy kurs rynku (maksimum z plików, wartości odstające >25% ponad średnią zastąpione średnią). Wyniki pokazane też przy kursach średnich i po podatku 12%.
- **Reguła walidacji (ustalona przed obejrzeniem wyników):** rynek ligi dostaje typy tylko, jeśli waga modelu ≥ 0.10, na okresie testowym mieszanka ma niższy log-loss niż sam rynek z prawdopodobieństwem bootstrap ≥ 0.80, było ≥ 30 typów i ROI ≥ 0. W przeciwnym razie model jest pokazywany, ale typy są wyłączone (status „w walidacji”).

## Piłka nożna

Zanik czasowy (log-loss 1X2 na okresie strojenia): XI=0.001: 1,01023, XI=0.0019: 1,01018, XI=0.0035: 1,01175 → wybrano **XI=0.0019**.

### Premier League

Sezony: 2019, 2020, 2021, 2022, 2023, 2024, 2025, 2026. Wiersze (rynek × mecz): strojenie 3984, test 1120. Źródła kursu referencyjnego: Avg, BFE, P, PS. Progi: min. EV 2%, maks. rozbieżność model–rynek 12%.

| Rynek | Waga modelu | Skala niepewności | Log-loss: model / rynek / mieszanka (test) | Δ vs rynek (test) | P(lepszy) | Typy (test) | ROI (test) | Status |
|---|---|---|---|---|---|---|---|---|
| 1X2 / zwycięzca | 0,00 | 2,03 | 1,0378 / 1,0181 / 1,0181 | 0,00000 | 0,00 | 3 | -20,7% | ⏳ w walidacji optymalna waga modelu 0.00 — rynek bez marży prognozuje lepiej |
| suma (O/U) | 0,00 | 1,34 | 0,7035 / 0,6887 / 0,6887 | 0,00000 | 0,00 | 3 | -100,0% | ⏳ w walidacji optymalna waga modelu 0.00 — rynek bez marży prognozuje lepiej |

- Strojenie: 10 typów, trafność 70,0%, średni kurs 2,17, ROI +51,7% (±34,4%), przy kursach średnich +41,0%, po podatku 12% +33,5%, CLV +2,8%, EV wobec linii zamknięcia +4,4%.
- Test: 6 typów, trafność 16,7%, średni kurs 2,35, ROI -60,3% (±39,7%), przy kursach średnich -64,5%, po podatku 12% -65,1%, CLV +10,0%, EV wobec linii zamknięcia +6,7%.

### La Liga

Sezony: 2019, 2020, 2021, 2022, 2023, 2024, 2025, 2026. Wiersze (rynek × mecz): strojenie 4020, test 1104. Źródła kursu referencyjnego: Avg, BFE, P, PS. Progi: min. EV 2%, maks. rozbieżność model–rynek 12%.

| Rynek | Waga modelu | Skala niepewności | Log-loss: model / rynek / mieszanka (test) | Δ vs rynek (test) | P(lepszy) | Typy (test) | ROI (test) | Status |
|---|---|---|---|---|---|---|---|---|
| 1X2 / zwycięzca | 0,00 | 0,91 | 0,9746 / 0,9493 / 0,9493 | 0,00000 | 0,00 | 1 | +200,0% | ⏳ w walidacji optymalna waga modelu 0.00 — rynek bez marży prognozuje lepiej |
| suma (O/U) | 0,00 | 1,13 | 0,6737 / 0,6568 / 0,6568 | 0,00000 | 0,00 | 0 | — | ⏳ w walidacji optymalna waga modelu 0.00 — rynek bez marży prognozuje lepiej |

- Strojenie: 11 typów, trafność 45,5%, średni kurs 2,32, ROI +7,4% (±38,1%), przy kursach średnich -1,4%, po podatku 12% -5,5%, CLV +1,3%, EV wobec linii zamknięcia +3,3%.
- Test: 1 typów, trafność 100,0%, średni kurs 3,00, ROI +200,0% (±—), przy kursach średnich +149,0%, po podatku 12% +164,0%, CLV +20,0%, EV wobec linii zamknięcia +16,9%.

### Bundesliga

Sezony: 2019, 2020, 2021, 2022, 2023, 2024, 2025, 2026. Wiersze (rynek × mecz): strojenie 3224, test 864. Źródła kursu referencyjnego: Avg, BFE, P, PS. Progi: min. EV 2%, maks. rozbieżność model–rynek 12%.

| Rynek | Waga modelu | Skala niepewności | Log-loss: model / rynek / mieszanka (test) | Δ vs rynek (test) | P(lepszy) | Typy (test) | ROI (test) | Status |
|---|---|---|---|---|---|---|---|---|
| 1X2 / zwycięzca | 0,00 | 0,89 | 1,0249 / 0,9574 / 0,9574 | 0,00000 | 0,00 | 1 | -100,0% | ⏳ w walidacji optymalna waga modelu 0.00 — rynek bez marży prognozuje lepiej |
| suma (O/U) | 0,00 | 1,04 | 0,6787 / 0,6321 / 0,6321 | 0,00000 | 0,00 | 0 | — | ⏳ w walidacji optymalna waga modelu 0.00 — rynek bez marży prognozuje lepiej |

- Strojenie: 5 typów, trafność 60,0%, średni kurs 2,36, ROI +53,0% (±63,2%), przy kursach średnich +40,2%, po podatku 12% +34,6%, CLV +2,2%, EV wobec linii zamknięcia +5,1%.
- Test: 1 typów, trafność 0,0%, średni kurs 3,00, ROI -100,0% (±—), przy kursach średnich -100,0%, po podatku 12% -100,0%, CLV +0,0%, EV wobec linii zamknięcia +14,7%.

### Ekstraklasa

Sezony: 2019, 2020, 2021, 2022, 2023, 2024, 2025, 2026. Wiersze (rynek × mecz): strojenie 1553, test 468. Źródła kursu referencyjnego: AvgC, BFEC, PSC. Progi: min. EV 2%, maks. rozbieżność model–rynek 12%.

| Rynek | Waga modelu | Skala niepewności | Log-loss: model / rynek / mieszanka (test) | Δ vs rynek (test) | P(lepszy) | Typy (test) | ROI (test) | Status |
|---|---|---|---|---|---|---|---|---|
| 1X2 / zwycięzca | 0,00 | 0,95 | 1,0780 / 1,0433 / 1,0433 | 0,00000 | 0,00 | 4 | +73,5% | ⏳ w walidacji optymalna waga modelu 0.00 — rynek bez marży prognozuje lepiej |

- Strojenie: 49 typów, trafność 38,8%, średni kurs 2,43, ROI -5,6% (±17,4%), przy kursach średnich -15,7%, po podatku 12% -16,9%, CLV +0,0%, EV wobec linii zamknięcia +7,4%.
- Test: 4 typów, trafność 75,0%, średni kurs 2,38, ROI +73,5% (±59,8%), przy kursach średnich +62,2%, po podatku 12% +52,7%, CLV +0,0%, EV wobec linii zamknięcia +9,5%.

## NBA

Mecze z kursami: 4301. Zanik: XI=0.004: 0,64255, XI=0.008: 0,63914, XI=0.015: 0,64146 → **XI=0.008**. Uwaga: spread/total: -110 (1.909) assumed.

| Rynek | Waga modelu | Skala niepewności | Log-loss: model / rynek / mieszanka (test) | Δ vs rynek (test) | P(lepszy) | Typy (test) | ROI (test) | Status |
|---|---|---|---|---|---|---|---|---|
| 1X2 / zwycięzca | 0,00 | 1,21 | 0,6473 / 0,6390 / 0,6390 | 0,00000 | 0,00 | 0 | — | ⏳ w walidacji optymalna waga modelu 0.00 — rynek bez marży prognozuje lepiej |
| handicap | 0,00 | 1,21 | 0,7120 / 0,6931 / 0,6931 | 0,00000 | 0,00 | 0 | — | ⏳ w walidacji optymalna waga modelu 0.00 — rynek bez marży prognozuje lepiej |
| suma (O/U) | 0,00 | 1,20 | 0,7240 / 0,6931 / 0,6931 | 0,00000 | 0,00 | 0 | — | ⏳ w walidacji optymalna waga modelu 0.00 — rynek bez marży prognozuje lepiej |

- Strojenie: brak typów.
- Test: brak typów.

Zmęczenie i terminarz (dni odpoczynku, back-to-back, podróż): **nie poprawiły modelu — wyłączone**. Log-loss surowego modelu na strojeniu bez / z: 1X2 0,63914 / 0,63880, handicap 0,71956 / 0,72156. Efekty (punkty różnicy dla gospodarza): dzień odpoczynku więcej -0,08, gospodarz b2b -2,03, gość b2b 2,17, 1000 km podróży gościa więcej 0,28.

Kontrola rozkładu (test): w ±1σ różnicy punktów 69%, sumy 69% (oczekiwane ~68%); odch. std z-score: różnica 0,98, suma 1,01; średni błąd sumy 3,2 pkt.

## Puchary (Liga Mistrzów, Liga Europy): ratingi międzyligowe

Model łączny: 26961 meczów ligowych z 21 lig krajowych (football-data.co.uk) + 2711 meczów pucharowych (API-Football 2022–2024 i bieżący sezon z bazy), 676 drużyn.

Test: 2024/25 (wszystkie fazy, model z danych sprzed 1.07.2024), 461 meczów z drużynami o wystarczającej historii. Log-loss 1X2: model **0,9915**, punkt odniesienia (częstości 1/X/2 z meczów pucharowych 2022-2024) 1,0350.

| Prognoza (średnio) | Wynik (częstość) | Liczba |
|---|---|---|
| 7% | 4% | 51 |
| 16% | 20% | 203 |
| 25% | 24% | 519 |
| 34% | 35% | 196 |
| 44% | 49% | 172 |
| 55% | 46% | 117 |
| 64% | 61% | 70 |
| 75% | 74% | 39 |

Darmowe źródła nie mają historii kursów pucharowych, więc przewagi nad rynkiem nie da się jeszcze sprawdzić: model jest pokazywany w aplikacji, typy pozostają wyłączone, a kursy zbierane codziennie posłużą do walidacji.

## Tryb rynkowy (bez modelu)

Typ = najlepszy kurs rynku co najmniej 3% powyżej kursu uczciwego (kurs referencyjny po odjęciu marży), kurs ≤ 4,0, najwyżej 15% ponad kurs średni, linie połówkowe. Reguły ustalone z góry (nic nie dobierano na danych), więc liczą się wszystkie sezony. Kluczowa miara: EV wobec linii zamknięcia (czy kurs wzięty był lepszy od uczciwego kursu tuż przed meczem) — mniej zależna od szczęścia niż ROI.

| Liga | Typy | Trafność | Śr. kurs | ROI (kurs najlepszy) | ROI po podatku | EV wobec zamknięcia | Test od 1.07.2025: typy / ROI |
|---|---|---|---|---|---|---|---|
| Premier League | 239 | 38,1% | 3,08 | +8,1% (±9,5%) | -4,8% | +3,9% | 11 / +5,7% |
| La Liga | 288 | 33,3% | 3,16 | +0,9% (±8,7%) | -11,2% | +4,3% | 8 / -12,8% |
| Bundesliga | 231 | 31,6% | 3,32 | +2,8% (±10,3%) | -9,5% | +3,4% | 10 / -30,3% |
| Ekstraklasa | 306 | 38,9% | 2,83 | +5,1% (±7,9%) | -7,5% | +5,2% | 27 / +0,3% |

NBA: archiwum ma jeden kurs na mecz (konsensus), więc trybu rynkowego nie da się sprawdzić na historii — w aplikacji działa na bieżących kursach wielu bukmacherów.

## Niskie kursy: czy to pułapka?

Wszystkie mecze z kursami (bez modelu). Kurs średni rynku przed meczem; „wygrane” = jak często selekcja w tym przedziale kursu faktycznie wygrała; zwrot = wynik obstawiania każdej takiej selekcji po 1 zł.

**Premier League** (2840 meczów, football-data.co.uk, kurs średni przed meczem):

| Kurs | Liczba | Wygrane (95% przedział) | Zakładał kurs | bez marży | Zwrot przy kursie średnim | przy najlepszym | po podatku 12% |
|---|---|---|---|---|---|---|---|
| 1,01–1,15 | 49 | 87,8% (76%–94%) | 90,1% | 87,0% | -2,7% | -0,7% | -14,4% |
| 1,15–1,25 | 128 | 79,7% (72%–86%) | 83,6% | 80,6% | -4,9% | -2,6% | -16,3% |
| 1,25–1,35 | 161 | 72,7% (65%–79%) | 77,1% | 74,3% | -5,7% | -3,4% | -17,0% |
| 1,35–1,45 | 216 | 68,1% (62%–74%) | 71,8% | 69,1% | -5,2% | -2,5% | -16,5% |
| 1,45–1,60 | 304 | 67,4% (62%–72%) | 65,8% | 63,3% | +2,4% | +5,2% | -9,9% |
| 1,60–1,80 | 441 | 55,3% (51%–60%) | 59,1% | 56,9% | -6,0% | -3,4% | -17,3% |

**La Liga** (2832 meczów, football-data.co.uk, kurs średni przed meczem):

| Kurs | Liczba | Wygrane (95% przedział) | Zakładał kurs | bez marży | Zwrot przy kursie średnim | przy najlepszym | po podatku 12% |
|---|---|---|---|---|---|---|---|
| 1,01–1,15 | 23 | 91,3% (73%–98%) | 89,8% | 86,9% | +1,7% | +3,6% | -10,5% |
| 1,15–1,25 | 100 | 85,0% (77%–91%) | 83,5% | 80,2% | +1,8% | +4,2% | -10,4% |
| 1,25–1,35 | 119 | 74,0% (65%–81%) | 77,0% | 74,0% | -4,0% | -1,5% | -15,5% |
| 1,35–1,45 | 160 | 78,1% (71%–84%) | 71,6% | 68,9% | +9,1% | +12,4% | -4,0% |
| 1,45–1,60 | 253 | 70,4% (64%–76%) | 65,9% | 63,5% | +6,8% | +10,0% | -6,0% |
| 1,60–1,80 | 424 | 56,6% (52%–61%) | 59,1% | 56,9% | -4,2% | -1,3% | -15,7% |

**Bundesliga** (2268 meczów, football-data.co.uk, kurs średni przed meczem):

| Kurs | Liczba | Wygrane (95% przedział) | Zakładał kurs | bez marży | Zwrot przy kursie średnim | przy najlepszym | po podatku 12% |
|---|---|---|---|---|---|---|---|
| 1,01–1,15 | 51 | 82,3% (70%–90%) | 90,8% | 87,4% | -9,2% | -7,0% | -20,1% |
| 1,15–1,25 | 113 | 78,8% (70%–85%) | 83,5% | 80,1% | -5,5% | -2,9% | -16,8% |
| 1,25–1,35 | 114 | 70,2% (61%–78%) | 77,2% | 74,1% | -9,1% | -6,5% | -20,0% |
| 1,35–1,45 | 154 | 77,3% (70%–83%) | 71,7% | 68,9% | +7,6% | +10,8% | -5,3% |
| 1,45–1,60 | 226 | 62,8% (56%–69%) | 65,8% | 63,2% | -4,7% | -1,8% | -16,1% |
| 1,60–1,80 | 324 | 57,1% (52%–62%) | 59,0% | 56,6% | -3,1% | -0,2% | -14,8% |

**Ekstraklasa** (2228 meczów, football-data.co.uk, kurs średni przed meczem (zamknięcie)):

| Kurs | Liczba | Wygrane (95% przedział) | Zakładał kurs | bez marży | Zwrot przy kursie średnim | przy najlepszym | po podatku 12% |
|---|---|---|---|---|---|---|---|
| 1,25–1,35 | 47 | 70,2% (56%–81%) | 76,5% | 72,9% | -8,2% | -4,5% | -19,2% |
| 1,35–1,45 | 64 | 68,8% (57%–79%) | 71,4% | 67,7% | -4,0% | +0,2% | -15,5% |
| 1,45–1,60 | 165 | 60,6% (53%–68%) | 65,6% | 62,1% | -7,6% | -4,1% | -18,7% |
| 1,60–1,80 | 295 | 55,9% (50%–61%) | 58,9% | 55,9% | -5,1% | -0,8% | -16,5% |

**NBA** (4300 meczów, sportsbookreviewsonline, moneyline zamknięcia):

| Kurs | Liczba | Wygrane (95% przedział) | Zakładał kurs | bez marży | Zwrot przy kursie średnim | przy najlepszym | po podatku 12% |
|---|---|---|---|---|---|---|---|
| 1,01–1,15 | 402 | 85,1% (81%–88%) | 91,0% | 87,3% | -6,6% | -6,6% | -17,8% |
| 1,15–1,25 | 430 | 78,1% (74%–82%) | 83,5% | 80,5% | -6,4% | -6,4% | -17,6% |
| 1,25–1,35 | 612 | 71,4% (68%–75%) | 77,2% | 74,5% | -7,5% | -7,5% | -18,6% |
| 1,35–1,45 | 572 | 68,2% (64%–72%) | 71,9% | 69,3% | -5,1% | -5,1% | -16,5% |
| 1,45–1,60 | 862 | 64,0% (61%–67%) | 65,7% | 63,7% | -2,6% | -2,6% | -14,3% |
| 1,60–1,80 | 983 | 57,3% (54%–60%) | 59,2% | 57,1% | -3,3% | -3,3% | -14,9% |

## Ograniczenia

- Kurs „najlepszy rynku” z plików to maksimum z kilkudziesięciu bukmacherów — w praktyce trudniej osiągalny niż średnia; dlatego raport podaje też ROI przy kursach średnich i po podatku 12%.
- NBA: archiwum kursów kończy się na sezonie 2022/23; spread i suma bez kursów (przyjęto 1,909).
- Brak danych o kontuzjach i składach w darmowych źródłach — model ich nie widzi, co ogranicza jego przewagę nad rynkiem.
- Mała próba = duża wariancja: ROI z kilkudziesięciu typów nie dowodzi przewagi. Decyduje przede wszystkim log-loss (właściwa reguła oceny) na okresie testowym.
