### KM2: 17 maja 2018
1. Klient ma możliwość pobrania z Monitora listy wszystkich monitorowanych zasobów i dostarczanych dla nich
pomiarów.

_**Dodać dodatkową zakładkę i w nie tabele z hostami i dostępnymi dla nich zasobami na podsumowanie?**_ #Jedrzej: aktualnie na przycisku jest pobieranie 100 measurementow z wszystkich metryk kazdego hosta w postaci JSONa, tak zostawiam

2. Klient może przeszukiwać Monitor przy pomocy zapytań:
    * wyszukiwać monitorowane zasoby spełniające określone kryteria, np. "wszystkie hosty, mają w nazwie ciąg
‘zeus’".

_**Dodać więcej parametrów zapytania a nie tylko nazwe hosta? Np. wyszukać które mają daną metrykę**_ #Jedrzej: o ile wiem to juz zalatwione przez Kamila B.

3. Pomiary proste (dostarczane bezpośrednio przez sensory) powinny być udostępniane przez Monitor jako lista
wartości. Domyślnie zwracana jest lista kilku ostatnich pomiarów. 

_**[TO JEST CHYBA JUŻ OK]**_

4. W przeglądarce można:
    * Przeglądać listy dostępnych zasobów i pomiarów. _**[TO JEST CHYBA JUŻ OK]**_
    * Podglądać ostatnie wartości pomiarów. _**[Tutaj też proponuje dodać AJAX i odświeżać co pewien czas]**_
    * Wyszukiwać dostępne zasoby i pomiary (np. po nazwie). _**[Skomentowane w punkcie 2]**_
    * Wyświetlać wybrane pomiary na wykresie, uaktualnianym automatycznie co pewien czas (np. 5 sekund). _**[AJAX i odświeżać co pewien czas]**_
5. Sensory mierzą co najmniej dwie różne metryki i obsługują co najmniej dwie różne platformy. _**[TO JEST CHYBA JUŻ OK]**_

***

## Monitor
* Dodać pole platform
* Zwiększyć ilość dopuszczalnych znaków
* Napisać metodę (albo wykorzystać to co jest) zwracającą listę hostname z ostatnich x-podanych sekund (sprawdzić jakie pomiary były w wykonane w ciągu x ostatnich sekund). Tutaj problemem będzie to, że jeżeli odświeżamy np co 5 sekund pomiary, a coś pobierane jest co 20 sekund to może być problem z wyłapanie tego.
* Zmapować urle, żeby nie było na sztywno numerów identyfikacyjnych np.

Przykłady:

https://pz-monitor.herokuapp.com/hosts/{hostname_mac} 
https://pz-monitor.herokuapp.com/hosts/testowyhost_5c-f9-dd-53-0a-c5

Zamiast
https://pz-monitor.herokuapp.com/hosts/1 

https://pz-monitor.herokuapp.com/hosts/{hostname_mac}/metrics/{type_period_seconds}/measurements/
https://pz-monitor.herokuapp.com/hosts/testowyhost_5c-f9-dd-53-0a-c5/metrics/CPUMeanWin10_2/measurements/

Zamiast
https://pz-monitor.herokuapp.com/hosts/1/metrics/1/measurements/

Uwaga: Proponuje również zostawić aktualną implementacje obsługującą {ID}, żeby tego nie wywalić, bo potem WebServer umrze

***
### WebServer
* Sprawdzić czy dla załączonego Template są zaincludowane dobre biblioteki - zdawało mi się, że ktoś dał szablon Boostrap 4, a biblioteki z Boostrap 3 #DoneByJedrzej
* Dodać plugin DataTable https://datatables.net/examples/styling/bootstrap4 -> Tutaj wrzucam przykładowy HTML https://pastebin.com/sYAidCmr dla https://ibb.co/fjpQfo #DoneByJedrzej
* Dodać pole Name! Każdemu z monitorów przypiszemy nazwy i zamiast raw linków podpiąć name i po kliknięciu przekieruje do monitora #Zrobione acz zakomentowane bo nie dzialal cos makemigration+migrate na heroku
* Ostatnie 20 pomiary - dodać AJAX i np. co 5 sec pytać baze o nowe dane i je odświeżać, żeby było widać, że dwadzieścia ostatnich pomiarów #DoneByJedrzej
* Dodać na stronie nowe "miejsce/pole" w ktorym listują się akutalnie działające sensory (trzeba użyć AJAX, np. co 5 sekund sprawdzamy i listujemy które sensory były aktywne) - fajnie takie coś mieć, żeby pokazywało kiedy ostatnio odzywał się dany sensor :) #DoneByJedrzej