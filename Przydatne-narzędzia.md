# Dokumentownie API - wskazówki od prowadzącego
[REST API Twitter](https://dev.twitter.com/rest/public)

[GET](https://developer.twitter.com/en/docs/tweets/post-and-engage/api-reference/get-statuses-retweets-id)

> Proszę zwrócić uwagę jak udokumentowane są różne parametry 'query' (występujące w URI po znaku zapytania).

[POST](https://developer.twitter.com/en/docs/accounts-and-users/manage-account-settings/api-reference/post-account-settings )

> UWAGA - to API jest bardzo dobre, ale nie w pełni REST-owe, np. używa się URI oznaczające operacje. Również stosuje się przesyłanie danych do POST-a przez URI. Proszę tak nie robić. Zamiast tego wszystkie dane POST-a powinny być przesyłane w treści wiadomości (body).

> Z innych materiałów pomocniczych o projektowaniu API REST-owych polecam:
> * różne artykuły sieciowe (poszukiwanie “designing restful apis” lub “designing web apis” przynosi niezłe rezultaty)`
> * listę dyskusyjną 'rest-discuss' (na yahoo)
> * książki, zwłaszcza "RESTful Web APIs" oraz "Building Hypermedia APIs..." -- są w nich również rozdziały o dokumentowaniu.

# Reprezentacja zasobów API
* JSON API http://jsonapi.org/ (biblioteki: http://jsonapi.org/implementations/)
* HAL http://stateless.co/hal_specification.html (biblioteki: https://github.com/mikekelly/hal_specification/wiki/Libraries)
* Collection+JSON http://amundsen.com/media-types/collection/
* Siren https://github.com/kevinswiber/siren

