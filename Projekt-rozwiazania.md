# Projekt rozwiązania

**Przeznaczenie strony:** architektura, model danych, interfejsy i integracje.
**Odpowiedzialny za aktualizację:** [imię i nazwisko]

## Architektura
- Frontend: [technologia, do ustalenia]
- Backend: [technologia, do ustalenia]
- Baza danych: [technologia, do ustalenia]
- Uruchamianie: Docker Compose (aplikacja + baza)
- Diagram architektury: [do dodania]

## Model danych
[do uzupełnienia]

Relacje: klient 1 do N rezerwacji, masażysta 1 do N rezerwacji i dostępności, usługa 1 do N rezerwacji, masażysta N do M usługi.

## Zasady projektowe
- Kolizje terminów blokowane na poziomie bazy
- Cena zapisana w rezerwacji w chwili jej utworzenia
- Odwołanie zmienia status, nie usuwa rekordu
- Hasła tylko jako hash

## Interfejsy (API)
[lista endpointów do uzupełnienia]

## Integracje
[brak w wersji 1 / do ustalenia]