# KM1: 12 kwietnia 2018
Projekt systemu. Jego głównymi elementami ma być projekt interfejsu REST, tj. listy zasobów, ich reprezentacji, a także
projekt działania podstawowych scenariuszy użycia systemu z wykorzystaniem interfejsów REST.
Produkty:
* Dokument opisujący projekt API.
* Projekt widoków GUI. 
# KM2: 17 maja 2018
Działa kilka sensorów rozmieszczonych na różnych komputerach, które mierzą co
najmniej dwie metryki (np. obciążenie CPU i zużycie pamięci).
Produkty:
* Prototyp systemu + demonstracja działania.
1. Klient ma możliwość pobrania z Monitora listy wszystkich monitorowanych zasobów i dostarczanych dla nich
pomiarów.
2. Klient może przeszukiwać Monitor przy pomocy zapytań:
    * wyszukiwać monitorowane zasoby spełniające określone kryteria, np. "wszystkie hosty, mają w nazwie ciąg
‘zeus’".
3. Pomiary proste (dostarczane bezpośrednio przez sensory) powinny być udostępniane przez Monitor jako lista
wartości. Domyślnie zwracana jest lista kilku ostatnich pomiarów. 
4. W przeglądarce można:
    * Przeglądać listy dostępnych zasobów i pomiarów.
    * Podglądać ostatnie wartości pomiarów.
    * Wyszukiwać dostępne zasoby i pomiary (np. po nazwie).
    * Wyświetlać wybrane pomiary na wykresie, uaktualnianym automatycznie co pewien czas (np. 5 sekund).
5. Sensory mierzą co najmniej dwie różne metryki i obsługują co najmniej dwie różne platformy.
# KM3: 14 czerwca 2018
Produkty:
* Prototyp systemu + demonstracja działania.
* Pakiety instalacyjne systemu.
* Podręcznik instalacji.
* Podręcznik użytkownika. 

6. Klient ma możliwość stworzenia nowego pomiaru (złożonego) w Monitorze. **<--- Kamil M, Piotr P, Piotr J **:D
    * Ograniczamy się do jednego typu pomiaru złożonego: agregacji przez obliczanie średniej ruchomej
    * Przykład: średnie obciążenie CPU z ostatnich 5 minut, obliczane co 1 minutę. (Długość ruchomego okna
czasowego = 5 minut, częstotliwość obliczania = 1 minuta). 
    * Pomiar złożony powinien być dostarczany przez Monitor w ten sam sposób jak prosty (jako lista ostatnich
wartości).
    * Pomiar złożony można usuwać. 
7. Systemie posiada mechanizm uwierzytelniania i autoryzacji użytkowników. Przykładowo, tylko użytkownik, który
utworzył pomiar złożony może go usunąć. **<--- Kamil B**
8. Monitor ma zapisywać historię wszystkich pomiarów do bazy danych. **<--- To już jest od samego początku chyba**
9. W przeglądarce dodatkowo można:
    * Podłączać się do wielu Monitorów. **To już jest chyba**
    * Definiować nowy pomiar złożony jako średnią ruchomą istniejącego pomiaru. <--- 6.
    * Usuwać wcześniej zdefiniowany pomiar złożony. <--- 7. 6.
    * Uzyskiwać dostęp do historycznych pomiarów zgromadzonych w Archiwum **<--- Seba**
        * Można tworzyć wykresy historycznych pomiarów z zadanego okresu czasu. (Wykresy te są
statyczne, tj. nie odświeżają się tak jak wykresy pomiarów bieżących).
        * Na jednym wykresie można umieścić wiele pomiarów (oś X jest wspólna, osi Y jest kilka)
        * Z gotowego wykresu można importować dane na nim widoczne do formatu CSV.
10. Ma być zaimplementowany klient automatyczny, tj. program, który działa podobnie jak komenda ‘top’: wypisuje
i co pewien czas odświeża top 10 najbardziej obciążonych maszyn. **<--- Kasia**
    * Klient automatyczny może podłączyć się do kilku Monitorów jednocześnie.
    * Klient automatyczny musi uwzględniać zmiany, np. musi wykrywać dodanie nowych lub usunięcie
istniejących maszyn z listy monitorowanych zasobów. 