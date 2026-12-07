# ZDiTM Szczecin — Offline Transit Map

Aplikacja na Androida do przeglądania mapy, tras, przystanków i rozkładów jazdy komunikacji miejskiej ZDiTM w Szczecinie w pełni offline.

Główne funkcje

* *Mapa wektorowa offline* oparta o silnik MapLibre GL
* *Wyszukiwanie linii oraz wybór wariantów*
* *Wizualizacja tras i przystanków na mapie* wraz z automatycznym dopasowaniem kamery.
* *Rozkład odjazdów z przystanków* po kliknięciu przystanku na mapie (z uwzględnieniem kalendarza, kursów po północy w strefie `Europe/Warsaw` oraz oznaczeń przystanków na żądanie)(w trakcie implementacji)
* *Ustawienia i lokalizacja na żądanie* (filtry rodzajów komunikacji, widoczność nazw ulic, ukrywanie przystanków bez zatrzymania oraz wskaźnik bieżącej pozycji włączany przyciskiem na mapie)(w trakcie implementacji)

Stack technologiczny

* Kotlin i Jetpack Compose
* MapLibre GL Native (renderowanie mapy offline z `.pmtiles`)
* Room (lokalna baza danych GTFS: linie, przystanki, kształty, warianty, kursy, czasy odjazdów, kalendarz)
* DataStore (przechowywanie ustawień użytkownika)

Dane offline

Aplikacja korzysta tylko z lokalnych danych w katalogu `assets` (`szczecin.pmtiles` oraz paczka GTFS), importowanych do bazy Room przy pierwszym uruchomieniu bez konieczności połączenia z internetem.
