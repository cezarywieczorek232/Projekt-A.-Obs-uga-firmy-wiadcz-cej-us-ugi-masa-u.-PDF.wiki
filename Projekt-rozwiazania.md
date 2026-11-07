**Przeznaczenie strony:** architektura, model danych, interfejsy i integracje.
**Odpowiedzialny za aktualizację:** Programista backendu

## Architektura
- Frontend: [technologia, do ustalenia]
- Backend: [technologia, do ustalenia]
- Baza danych: [wybór w trakcie prac nad środowiskiem bazy]
- Uruchamianie: Docker Compose (aplikacja i baza)
- Diagram architektury: [do dodania]

## Model danych (wersja robocza)
- users: id, email, password_hash, imie, nazwisko, telefon, rola (klient, pracownik, administrator)
- services: id, nazwa, opis, cena, czas_trwania_min, aktywna
- availability: id, worker_id, data, godzina_od, godzina_do
- bookings: id, client_id, worker_id, service_id, start_at, end_at, status, cena_w_chwili_rezerwacji

Relacje: klient 1 do N rezerwacji, pracownik 1 do N rezerwacji i dostępności, usługa 1 do N rezerwacji, pracownik N do M usługi.

## Zasady projektowe
- Kolizje terminów blokowane na poziomie bazy
- Cena zapisana w rezerwacji w chwili jej utworzenia
- Odwołanie zmienia status, nie usuwa rekordu
- Hasła tylko jako hash

## Interfejsy (API, propozycja)
- GET /api/availability: dostępne terminy
- POST /api/bookings: utworzenie rezerwacji
- GET /api/bookings/{id}: potwierdzenie rezerwacji
- GET /api/worker/calendar: kalendarz pracownika
- PATCH /api/bookings/{id}/status: zmiana statusu i anulowanie

## Integracje
[brak w wersji 1 / do ustalenia]

## Powiązane zgłoszenia w Jirze
- SCRUM-7 (projekt struktury bazy danych): https://leppniz.atlassian.net/browse/SCRUM-7