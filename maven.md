## Maven
* Configure > Convert to Maven Project
* gdy nie ma pliku pom.xml to będzie on stworzony automatycznie

## Apache
* Uwolnienie portu 8080 (->JanMat) jest możliwe przez usunięcie softu `Apache/PHP2.4.10-5.5.17` z poziomu windows, usuń dodaj programy, z panelu sterowania

### Instalowanie Apache tomEE (wg filmu instruktażowego: https://www.youtube.com/watch?v=Lr8pxEACVRI )
*  z a) servletem
*  z b) EJB
1. 1. Ściągnięcie pliku: `apache-tomee-1.7.1-jaxrs.zip` z http://tomee.apache.org/
2. 2. Rozpakowanie go do katalogu (np. programem `7-zip`)
3. 3. Możliwe jest uruchamianie serwera z katalogu /bin przez `startup.bat` i zamykanie przez `shutdown.bat` bez 
eclipse, na stronie (przy uruchomionym serwerze)`localhost:8080` jest informacja o apache
4. 4. Uruchomienie eclipse w wersji EE, z `eclipse.exe` w rozzipowanym pliku: `eclipse-jee-luna-SR1-win32.zip` [ewentualnie wersja 64 bitowa, zależnie od zainstalowanego systemu windows]
5. 5. wybór workspace - nowego
6. 6. File > New > [Web] Dynamic Web Project > nazwa > New Runtime > Apache Tomcat v7.0 > next > Browse (directory) [to gdzie jest katalog apache] > Open > Finish > Finish
7. 7. (Java Resources)[src] > New > Servlet > nazwa_pakietu > nazwa->HelloServlet > Finish
8. 8. Edycja automatycznie wygenerowanego servletu: do doGet dodanie:
    - `response.setContentType("text/html");`
    - `final java.io.Writer writer = response.getWriter();`
    - `writer.append("<html>");`
    - `writer.append("<body>");`
    - `writer.append("<h1>Hello Servlet!</h1>");`
    - `writer.append("</body>");`
    - `writer.append("</html>");`
9. 9. (HelloServlet.java) > Run As > Run on Server > [x] Always use the server when running this project > Finish
10. 10. Strona localhost:8080/nazwa_projektu/HelloServlet wyświetli: Hello Servlet!
11. 11. (Java Resources)[src] > New > Other > [EJB] Session Bean (EJB 3.x) > Next
    class_name>HelloBean > Finish
12. 12. Edycja pliku HelloBean.java, w klasie HelloBean wpisanie:
    - `public String from(){`
    - `return "EJB";`
    - `}`
13. 13. Edycja HelloServlet.java, dodanie w klasie HelloServlet:
    - `@javax.ejb.EJB`
    - `private HelloBean bean;`
    dodanie w doGet:
    - `writer.append("<h1>Hello "+bean.from()+"!</h1>");`
14. 14. Wyświetla się: Hello Servlet! Hello EJB
15. 15. [WEB-INF] > New > File > beans.xml > Finish <= pusty plik
16. 16. (Java Resources)[src] > New > Class > HelloPojo > Finish
17. 17. Edycja pliku HelloPojo.java, w klasie HelloPojo wpisanie:
    - `public String from(){`
    - `return "CDI";`
    - `}`
18. 18. Edycja HelloServlet.java, dodanie w klasie HelloServlet:
    - `@javax.inject.INJECT`
    - `private HelloPojo pojo;`
    dodanie w doGet:
    - `writer.append("<h1>Hello "+pojo.from()+"!</h1>");`
19. 19. Wyświetla się: Hello Servlet! Hello EJB! Hello CDI!


## Commity master
1. 2014.11.08 EJB 3.1 plik zip  8304 bajtów
* 2014.11.15 SQL/JPA plik zip 11037 bajtów
* 2014.11.29 jQuery, DOM, Ajax, Rest plik zip 46359 bajtów
* 2014.12.06 DAO plik 48374 bajtów

## pierwszy komit
![commit1](http://www.animos.pl/portal/hs1.jpg)

## kolejny komit
![commit7](http://www.animos.pl/portal/hs7.jpg)

### literatura papierowa
* [1] Apache Receptury, Rich Boven, Ken Coar, helion, wydanie II, 2009
* [2] Apache 2. Leksykon kieszonkowy, Andrew Ford, helion 2010
* [3] Java. Przewodnik dla początkujących, Herbert Schildt, helion 2012
* [4] J2EE. Podstawy programowania aplikacji korporacyjnych, Alan Monnox, helion 2006
* [5] J2EE. Vademecum profesjonalisty, Stephanie Bodoff ..., helion 2005
* [6] Java EE6. Programowanie aplikacji www, Krzysztof Rychlicki-Kicior, helion 2010
* [7] Java EE6. Leksykon kieszonkowy, Arun Gupta, helion 2013

[home](home)