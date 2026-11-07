**Przeznaczenie strony:** role, odpowiedzialności, komunikacja i zasady pracy z zadaniami.
**Odpowiedzialny za aktualizację:** Koordynator projektu

## Role i odpowiedzialności
Skład osobowy jest w Jirze. Role: przedstawiciel klienta, koordynator projektu, analityk i projektant rozwiązań, programiści backendu, programista interfejsu użytkownika, tester automatyczny, tester manualny, DevOps. Każda rola ma wyznaczonego zastępcę. Podział odpowiedzialności jest ustalany na warsztacie zespołu (decyzja nr 5) i zostanie uzupełniony poniżej.

| Obszar | Rola odpowiedzialna | Zastępstwo |
|---|---|---|
| Administracja Jirą i środowiskiem | [do ustalenia] | [do ustalenia] |
| Porządkowanie wymagań i backlogu | [do ustalenia] | [do ustalenia] |
| Aktualizacja dokumentacji (wiki) | [do ustalenia] | [do ustalenia] |

## Sposób pracy
- Sprinty, każdy około 2 tygodni. Studiujemy zaocznie, więc większość pracy wykonujemy w weekendy i po pracy, a krótszy sprint nie byłby domykany.
- Planowanie na początku sprintu, przegląd postępów na jego końcu.
- Komunikacja: [kanał i dzień cotygodniowego spotkania].

## Typy zgłoszeń w Jirze
| Typ | Przeznaczenie | Przykład |
|---|---|---|
| Epik | duży obszar funkcjonalny | Rezerwacja i obsługa wizyt |
| Historyjka | funkcja z punktu widzenia użytkownika | Klient rezerwuje usługę w dostępnym terminie |
| Zadanie | praca techniczna bez bezpośredniej wartości dla użytkownika | Konfiguracja repozytorium |
| Podzadanie | część historyjki z osobą odpowiedzialną | Wybór technologii bazodanowej |
| Błąd | usterka wykryta podczas weryfikacji | Rezerwacja przyjmuje już zajęty termin (ćwiczenie) |

## Przepływ pracy
Statusy i kolumny tablicy: Do zrobienia (To Do), W trakcie (In Progress), Do weryfikacji (Awaiting Verification), Zakończone (Done).

- Do zrobienia do W trakcie: osoba przypisana, gdy zaczyna pracę.
- W trakcie do Do weryfikacji: autor, gdy jego zdaniem spełnione są kryteria akceptacji, z komentarzem opisującym wykonaną pracę.
- Do weryfikacji do Zakończone: osoba weryfikująca (inna niż autor) po sprawdzeniu każdego kryterium.
- Zwrot do poprawy: weryfikator przenosi zgłoszenie do W trakcie z komentarzem, którego kryterium nie spełniono.
- Niedozwolone: pominięcie weryfikacji.
- Spór autora i weryfikatora rozstrzyga koordynator po krótkiej rozmowie zespołu.
- Priorytety: Najwyższy, Wysoki, Medium, Niski. Blokada: flaga w Jirze i komentarz z powodem.

## Zadanie próbne
[opis po przeprowadzeniu błędu przez przepływ: kto weryfikował i czy zwrócono do poprawy]

## Definicja ukończenia
- Kod w repozytorium, zweryfikowany przez inną osobę niż autor
- Spełnione wszystkie kryteria akceptacji
- Testy przechodzą
- Dokumentacja zaktualizowana, jeśli zmiana tego wymaga

## Zasady pracy z git
- Gałęzie: `feature/SCRUM-xx-krotki-opis`
- Commity zaczynają się od klucza zadania, np. `SCRUM-21: endpoint rezerwacji`
- Zmiany przez pull request, wymagana akceptacja jednej osoby

## Ograniczenia
- Confluence jest dostępny tylko przez 30 dni próbnych, więc dokumentację prowadzimy w wiki GitHuba.
- Przejścia statusów nie są wymuszane technicznie, więc pilnujemy ich zgodnie z zasadami powyżej.