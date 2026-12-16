# Podział na dni

> 🇬🇧 [English version](EN-Day-split)

Po wyznaczeniu trasy i dostosowaniu opcji trybu automatycznego oraz trasy na dziko
użytkownik podaje w preferencjach liczbę dni, poziom, rodzaje noclegów. Aplikacja dzieli trasę tak, żeby każdy dzień kończył się przy noclegu, a dni były możliwie równe.

## Noclegi do wyboru

| w aplikacji | rodzaje | skąd |
|---|---|---|
| zakwaterowanie | hotel, kwatera, hostel | OSM, Lasy Państwowe |
| schronisko | schronisko, chatka | OSM, Lasy Państwowe |
| pole namiotowe | pole namiotowe, miejsce biwakowe | OSM, Lasy Państwowe |
| na dziko | „Zanocuj w lesie” (Polska), nocleg na dziko (Maramureș) | wyznaczane przez nas ([Baza danych](PL-Baza-danych)) |

## Jak to działa

1. **Backend** szuka noclegów w pasie 5 km wokół trasy. Gdy podział się nie udaje, poszerza pas (do 15 km).
2. **Routing** (`planner.py`):
   - liczy czas całej trasy (DIN 33466) i docelowy czas dnia,
   - odrzuca od razu niemożliwe przypadki z podpowiedzią, np. „Zbyt wymagająca trasa…” albo „Zbyt krótkie etapy…”,
   - dla każdej pary możliwych postojów liczy czas etapu, wliczając dojście do noclegu,
   - **programowaniem dynamicznym** wybiera dokładnie tyle etapów, ile dni, tak by były najbardziej równe; kara rośnie za duże podejścia, skoki długości między dniami i noclegi daleko od trasy, a kolejne dni liczą się trochę dłużej (zmęczenie),
   - dokleja dojście do noclegu: dzień kończy się w noclegu, następny zaczyna się powrotem na trasę.
3. Wynik to trasa z dojściami, czasy etapów, wybrane noclegi i GPX z osobnym śladem na każdy dzień.

Zalecany czas marszu dziennie: początkujący 4–6 h, średni 5–8 h, zaawansowany 7–15 h.
