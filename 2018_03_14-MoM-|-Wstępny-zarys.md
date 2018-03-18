# Krótki opis projektu
## SENSOR
* Platformy Windows/Linux
* Ilość sensorów N - zależna od ilości komputerów, które chcemy podpiąć
* Będzie to skrypt zbierający statystyki np. zużycie CPU, pamięci, łącza sięciowego
* Dane będą wysyłane w formie JSON'a i trafiały do odpowiedniego monitora
* Sensor powinien wiedzieć, gdzie wysyłać dane
* Sensor sprawdza, czy da się połączyć z monitorem
* Dane będą wysyłane w ustalonych odstępach czasu
* Skrypt działający w tle lub podpięty do schedulera
## MONITOR
* Monitor odbiera dane
* Monitor przerabia dane i je zapisuje w bazie danych
* Odpowiada na żądanie klienta
* Konfigurowalna liczba klientów
* Monitory będą znajdować się na jakieś platformie np. Heroku
## BAZA Danych
Lokalna albo rozwiązanie z chmury
## Klient
* Aplikacja
* Dwa rodzaje klientów
* Będzie znajdował się na którejś z dostępnych platfrom IBM, Google, Azure, Amazon
