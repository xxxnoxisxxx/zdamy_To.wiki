### Heroku

Heroku jest podłączone do repozytoriów Monitora i Webservera. 
Każda zmiana na masterze jest testowana przez Travisa, i jeżeli wszystkie testy przejdą automatycznie wysylana na heroku.
Istnieje możliwość wgrania zmian na heroku przed wrzuceniem ma mastera, wystarczy zalogować się danymi ze Slacka, i w zakladce "Deploy" wybrac odpowiednią gałązkę. 

Na heroku migracje trzeba przeprowadzać ręcznie, po zalogowaniu się można otworzyć konsolę. 

Wszystkie biblioteki wymagane przez projekt powinny znaleźć się w pliku requirements.txt w głównym katalogu repozytorium. 


### Workflow

Proponuje następujący przebieg pracy:
- chce wprowadzić jakieś zmiany
- zakladam nową gałąź wychodząc z mastera
- dokonuje zmian
- puszczam testy/dodaje nowe
- wypycham gałązkę i wystawiam Pull Request, sprawdzam czy wszystkie testy przechodzą i czy pokrycie testami się nie pogorszyło
- dodaje wszystie osoby z mojego zespołu + liderów do review
- czekam na review przynajmniej jednej osoby
- klikam merge i usuwam gałąź
