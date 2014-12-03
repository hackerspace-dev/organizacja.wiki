# jQuery

## Literatura
### viedeo tutorial:
* [jQuery tutorial #1](https://www.youtube.com/watch?v=hMxGhHNOkCU): Start
* [jQuery tutorial #2](https://www.youtube.com/watch?v=G-POtu9J-m4): Zdarzenia
* [jQuery tutorial #3](https://www.youtube.com/watch?v=Cc3K2jDdKTo): Kwerenda
* [jQuery tutorial #4](https://www.youtube.com/watch?v=LYKRkHSLE2E): DOM traversal
* [jQuery tutorial #5](https://www.youtube.com/watch?v=1nWrIBB_bMA): Tab panel
* [jQuery tutorial #6](https://www.youtube.com/watch?v=KkzVFB3Ba_o): Image slider
* [jQuery tutorial #7](https://www.youtube.com/watch?v=fEYx8dQr_cQ): AJAX 1
* [jQuery tutorial #8](https://www.youtube.com/watch?v=5nL7X1UMWsc): AJAX 2
* [jQuery tutorial #9a](https://www.youtube.com/watch?v=GbNWPn8vodo): AJAX 3
* [jQuery tutorial #9b](https://www.youtube.com/watch?v=Y6KrUwmlrNE): AJAX 4

## papierowe
* [1] jQuery. Rusz głową! Ryan Benedetti, Ronan Cranley, helion 2012 [spis treści](http://pdf.helion.pl/jquerg/jquerg.pdf)
* [2] jQuery. Leksykon kieszonkowy, David Flanagan, helion 2011
* [3] jQuery. Kod doskonały, Paweł Mikołajewski, helion 2012
* [4] jQuery. Ćwiczenia praktyczne, Marcin Lis, Helion 2013
* [5] jQuery. Od nowicjusza do wojownika ninja, Earle Castledine, Craig Sharkie, helion 2012
* [6] jQuery. Tablice informatyczne, Włodzimierz Gajda, helion 2012
* [7] AJAX. Tablice informatyczne, Marcin Lis, helion 2008

## Notatki z zajęć 29.11.2014 (RM animos3d)
* jQuery to biblioteka języka JavaScript (JS) wyspecjalizowana w zmienianiu w locie dokumentów strony www, obsłudze AJAX i DOM.
* jQuery jest biblioteką, ze wzgledu, że jest mała nie można określić jej jako Framework (= ang. struktura), jak to ma miejsce w przypadku np. frameworku AngularJS
* plik [jquery-1.11.1.min.js] jest do pobrania ze strony http://jquery.com - jest to wersja 11, minalna (min), czyli skompresowana.
* jQuery można oprócz ajaxa uruchamiać samą przegladarką pisząc tekst html prostym edytorem - po zapisaniu trzeba odświerzyć przeglądarkę. Uruchomiać jQuery można z eclipse przy użyciu serwera automtycznie przeładowujacego stronę po jej zapisaniu. Nie może to być serwer JBoss, który wykorzystuje w swojej zawodowej pracy WT, bo przeładowuje się on zbyt wolno.
* Szkielet strony internetowej można stworzyć z Eclipse: new > [Web] HTML File ... opasty na znacznikach <html>, <head> i <body>. W <head> powinien być wstawiony: `<meta charset="UTF-8">`, aby wyświetlały się polskie znaki. Dodatkowo trzeba tam wstawić: `<script type="text/javascript" src="jquery-1.11.1.min.js"></script>`. Dobrą praktyką jest wydzielenie podkatalogu np. "resources" na JS i inne dodatkowe elementy strony, ale nie jest to konieczne.
* $ to wrapper (= ang. pakowacz) wg [1], skrót wg [2], alias wg [4] i [5] funkcji globalnej, głównej jQuery. Czyli jQuery() => $().
* jQuery (query = ang. pytanie) umieszczane jest w pliku html w zakresie <head> pomiędzy tagami `<script> i </script>` i jako funkcja składa się z selektora, wybieraka, selekcjonera (może być opcjonalne) i kwerendy czyli pytania.
* Z przegladarki Chrome otwierajac szkielt `<html> <head> <body>` z jquery_src, prawym przyciskiem myszy wybieramy "zbadaj element" => dostajemy konsolę (Console), z której używając jQuery możemy zmieniać ten dokument html. Wychodzimy z czystego dokumentu.
* (Console-Chrome)> `$('body').html ('<table><tr><td>abc</td></tr></table>')` => otrzymujemy element tabeli, opakowany dodatkowo w środku tagu <table> w tag <tbody>...</tbody> a na ekranie przeglądarki jest tekst "abc".
* (Console-Chrome)> `$('td')` zwraca na konsoli element `<td>abc</td>`, czyli table data (=td) z jedynego wierza tej tabeli, table row (=tr)
* (Console-Chrome)> `$('tr').append('')` powoduje zwrócenie całego wiersza na konsolę, nic nie dodaje
* (Console-Chrome)> `$('tr').append('<td>123</td>')` dodaję kolejny element tabeli w wierszu, na ekranie przeglądarki pojawia się abc 123
* (Console-Chrome)> `$('td').append(' X')` powoduje dodanie do każdego elementu spacji i dużej litery X, a na ekranie przeglądarki widać abc X 123 X, co potocznie nazywa się wg [1] konkatenacją (= łac. concatenatio) - łączenie ze sobą różnych tekstów. Obiekt ten jest na przeglądarce Chrome kolekcją, czyli "abc" " X"  i "123" " X", a łączy się dopiero po zapisaniu do pliku html.
* cdn ...

[home](home)