# Drzewo genealogiczne Jaczun

Strona o historii rodziny Jaczun. Strona główna: Jan Jaczun i Alina.
Wygląd i generator pochodzą z repozytorium [drzewo-genealogiczne-kulisz](https://github.com/Machmi-pro/drzewo-genealogiczne-kulisz), dane są osobne.

## Struktura

| Ścieżka | Do czego służy |
| --- | --- |
| `index.html` | Strona główna (Jan i Alina). |
| `drzewo.html` | Podsumowanie: całe drzewo i widok listy. |
| `mapa.html` | Mapa miejsc. |
| `*.html`, `*.css`, `*.js` w katalogu głównym | Gotowa strona. Tworzy ją generator, nie edytuj ręcznie. |
| `zdjecia/`, `skany/` | Zdjęcia oraz skany aktów i dokumentów. |
| `zrodlo/dane/rodzina.json` | Dane wszystkich osób. Tu dodajesz nowe. |
| `zrodlo/dane/mapa.json` | Miejsca na mapie. |
| `zrodlo/dane/podklad.json` | Podkład mapy (granice państw). |
| `zrodlo/zasoby/` | Oryginały plików wyglądu i działania strony. |
| `zrodlo/zbuduj.py` | Generator strony. |

## Jak zmienić stronę

1. Zmień dane w `zrodlo/dane/` albo wygląd w `zrodlo/zasoby/`.
2. Zbuduj: `python3 zrodlo/zbuduj.py` (Python 3.12 lub nowszy, bez dodatkowych pakietów).
3. Sprawdź `index.html` w przeglądarce, potem zatwierdź i wypchnij zmiany.

## Jak dodać parę (np. rodziców Jana)

Dopisz w `"pary"` nowy wpis z własnym `"id"` i `"pokolenie": 2`, a u Jana ustaw `"rodzice"` na to `id`
oraz `"ojciec"` i `"matka"` (imiona i nazwiska). Menu, drzewo i linki uzupełnią się same.

```json
{"id": "imie-i-imie", "pokolenie": 2,
 "on": {"imie": "…", "nazwisko": "…"}, "ona": {"imie": "…", "nazwisko": "…"},
 "dzieci": [{"imie": "Jan", "strona": "jan-i-alina"}]}
```

## Pola osoby i pary

- Osoba: `ur`, `zm` (lata), `ur_data`, `ur_miejsce`, `zm_data`, `zm_miejsce`, `fakty`, `uwaga` oraz `portret` (`plik`, `podpis`, `zrodlo`, a przy bardzo małym zdjęciu `"maly": true`). Nieznanych pól nie wpisuj, wtedy nie pokażą się na stronie.
- Dzieci: `"dzieci": [{"imie": "…"}]`.
- Opowieść: `"tresc"` to lista rozdziałów (`tytul`, `lata`, `historie`). Elementy historii: `akapit`, `punkty`, `zdjecie`, `galeria`, `transkrypcja`, `przypis`, `akt`.
- Akty: pełny tekst każdego aktu jest raz w `"akty"` (`jezyk`, `oryginal`, `przeklad`, `uwaga`), a w historii wstawia go element `{"akt": "klucz"}`. Akt po polsku nie potrzebuje pola `przeklad`. Miejsca nieczytelne oznaczaj w nawiasie kwadratowym.

## Jak dodać miejsce na mapie

W `zrodlo/dane/mapa.json` dopisz region w `"regiony"` i miejsce w `"miejsca"`. `kod` to pełny Plus Code z Google Maps,
a `e` to lista osób: kto, `id` strony, opis i opcjonalnie `"r"` dla rodzeństwa. `"okolica"` to nazwa przycisku z widokiem najbliższych miejsc,
a region z `"daleko": true` do tego widoku nie wchodzi.

```json
{"okolica": "…",
 "regiony": {"skrot": {"n": "Nazwa regionu", "k": "Krótka nazwa"}},
 "miejsca": [{"id": "miejsce", "n": "Nazwa", "kod": "…", "reg": "skrot", "s": "opis miejsca",
              "e": [["Jan Jaczun", "jan-i-alina", "opis"]]}]}
```

## GitHub Pages

Settings → Pages → Source: **Deploy from a branch** → **main**, folder **/ (root)** → Save.
