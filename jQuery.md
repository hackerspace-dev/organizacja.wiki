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
* (Console-Chrome)> `$('td').css({backgroundColor: "#f88"})` zmienia kolor pod danymi tabeli na czerwony. W html dodawany jest atrybut w tagach danych tabeli: style="background-color: rgb(255, 136, 136);"
* na konsoli chrome wciskając strzałkę do góry przechodzimy do komendy wcześniej napisanej, i kolejnych wstecz. Strzałką do dołu nawigujem w drugą stronę. To zaoszczędza czas potrzebny na wpisywanie całej linii od nowa
* (Console-Chrome)> `$('table').css({backgroundColor: "#f88"})` pojawia się taki sam atrybut jak w td teraz w table, cała tabela jest wyświetlana w kolorze czerwonym
* (Console-Chrome)> `$('td').css({backgroundColor: "#8f8"})` zmieniamy kolor wyświetlania podkładu danych tabeli na zielony, zgodnie z rgb (red, green, blue), analogicznie może być to zrobione dla całej tabeli, zmieniają się wtedy tylko dane koloru w odpowiednim atrybucie
* (Console-Chrome)> `$('td').css({backgroundColor:"#88f"}).fadeOut(300).delay(1000).fadeIn(300).css({backgroundColor: "#8f8"})` animowne zmiany przy użyciu delay - poczekaj o 1 sekundę, fadeout - wygaszaj przez 0,3s i fadein - wyświetlaj przez 0,3s
* (Console-Chrome)> `$("td:first").css({backgroundColor: "#f88"})` zmień pierwszy element, podobnie ostatni: `$("td:last").css({backgroundColor: "#f88"})`
* sideDown(), slideUp(), SlideToggle() odsłaniają i zasłaniaja elementy
* show(), hide(), toggle() pokazują i ukrywają elementy
* (Console-Chrome)> $('table').html() zwraca całe tbody tabeli
* DOM (=ang. Ducument Object Model) to obiektowy model dokumentu. Wyróżnia się w nim rodzica (=ang. parrent) i potomka (=ang. child). Potomki jednego rodzica tworzą rodzeństwo (=ang. siblings). W prostym dokumencie html, rodzic to HTML, potomeki to HEAD i BODY, które są też 
rodzeństwem.
* (Console-Chrome)> alert('abc') pokazuje się osobne okienko z informacją abc
* (Console-Chrome)>
  `$('body').html ('<table><tr><td>A</td><td>B</td><td>C</td><td>D</td></tr></table>')`
  `$('tbody').append('<tr><td>E</td><td>F</td><td>G</td><td>H</td></tr>')`
  `$('tbody').append('<tr><td>I</td><td>J</td><td>K</td><td>L</td></tr>')` tworzymy tabelę 4 x 
3 wiersze
* $('td') zwraca wszystkie elementy, liczone kolejno od zera, $('td').eq(4) zwraca E czwarty element, `$('td').eq(4).next()` zwraca F piaty, a `$('td').eq(5).prev(0)` E czwarty, next i prev działają tylko na elementy w danym wierszu, nie przenoszą się miedzy wierszami
* ZDARZENIA `$('td').on('click',function(){$(this).css({backgroundColor: "#f88"}) });` po kliknięciu zmienia się kolor tła danego elementu na czerwony
* > `$('td').eq(0).attr('id','a')` nadanie elementowi A atrybutu a (dostęp przez #a, hashtag a) `$('td').eq(0).attr('id','bb')` zmiana atrybutu z a na bb
* > `$('#a')` zwraca element A
* > `$('td').eq(2).attr('width','300')` zmienia szerokość kolumny 3, całej kolumny
* `.attr('data-coś_dowolnego','20')` <- w html5 zmiany
* > `$('td').on('click',function(){$(this).closest('tr').css({backgroundColor: "#88f"})})` najbliższy w górę
* > `$('td').on('click',function(){$(this).parent().css({backgroundColor: "#8f8"})})` rodzic
* w jQuery są te same tagi co w CSS
* `$(document).ready(function(){ ... });` oczekiwanie na wgranie strony, lub w wersji skróconej: $(function(){ ... });
* plik styl.css: `@CHARSET "UFT-8"; .tab{background-color: #f80;} #b{background-color: #f8f;}` dla atrybutów przez klasę lub przez id
* console.log('tekst'); wypisanie tekstu na konsolę przez stronę
* `$('.tab')` szukanie po klasie tab
* `$('.tab').prev().addclass` - dodanie klasy, odejmowanie: `$('.tab:first').removeclass('tab')`

[home](home)