Komponenty serwerowe (Monitor) mają udostępniać swoje usługi przez interfejs REST (usługa sieciowa stosująca
protokół HTTP). Metodologia tworzenia usług w paradygmacie REST oznacza m.in., że:
1. System rozproszony jest zespołem „zasobów”, które mają swoje identyfikatory – URI.
2. Na każdym z zasobów można wykonać tylko cztery proste operacje, tzw. CRUD:
    * **C (Create)**: stworzenie nowego zasobu    
    * **R (Read)**: odczytanie stanu zasobu     
    * **U (Update)**: zmiana stanu zasobu
    * **D (Delete)**: usunięcie zasobu
3. Powyższe operacje odwzorowują się na metody protokołu HTTP następująco (‘<…>’ oznacza treść wiadomości
(‘body’) przesyłanej do serwera):
    * **GET {URI}** pobranie stanu zasobu
    * **POST {URI_kolekcji}** <reprezentacja_zasobu> utworzenie nowego zasobu
    * **POST {URI_zasobu}** <zmiana_stanu> (częściowa) zmiana stanu zasobu
    * **PUT {URI} <nowy_stan>** całkowita podmiana stanu zasobu na nowy
    * **DELETE {URI}** usunięcie zasobu
4. Wszystkie bardziej złożone operacje są efektem ubocznym zmiany stanu o zasobu.
    * Przykładowo operacja POST http://www.example.com/orders/123 <{"status": "paid"}>
spowoduje zmianę statusu zamówienia na „zapłacono”, ale również spowoduje efekty uboczne:
przekazanie zamówienia do działu realizacji, nadanie paczki, wysłanie e-maila z powiadomieniem, itp.
5. Serwer nigdy nie powinien przechowywać tzw. stanu sesji (czyli stanu aplikacji). Innymi słowy wszystkie
operacje na serwerze są bezso tanowe.
    * Przykład: bezstanowy koszyk na zakupy (http://alandean.blogspot.com/2008/11/on-restful-basketstate.html)
