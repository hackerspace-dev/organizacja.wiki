# Hibernate 4 JPA

## Ustawienia sewera

W katalogu serwera **TomEE**, w podkatalogu **lib**

należy umieścić plik 

_hibernate-jpa-2.1-api-1.0.0.Final.jar_,

który można będzie znaleźć w repozytorium lokalnym maven'a

w katalogu 

_%USER%\.m2\repository\org\hibernate\javax\persistence\hibernate-jpa-2.1-api\1.0.0.Final_

Plik ten znajdzie się tam **po zaktualizowaniu** projektu (Git) i 

aktualizacji zależności maven'a, przez 

_Eclipse(menu podręczne projektu)->Maven->Update Project..._


***

## Konfiguracja Hibernate pod JPA (2015.01.03)
* dodanie pliku import.sql: jest to skrypt natywny MySQL'a, który wywołuwany jest tylko, gdy Hibernete dostanie polecenie zbudowania schematu bazy danych:
`<property name="hibernate.hbm2ddl.auto" value="create"/>`
Polecenie to powoduje usunięcie danych z bazy. Aby przywrócić dane do testów przydaje się plik import.sql. 

***


[home](home)