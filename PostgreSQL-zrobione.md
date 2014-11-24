## PostgreSQL
* ściągnięcie pakietu: `postgresql-9.3.5-3-windows.exe` (wersja 32-bit lub 64-bit)
* uruchomienie wg str 76-78 [1]:
* hasło, hasło (powtórnie)
* port: `5432` > next
* administrowanie bazą: `pgAdmin III`
* baza - plik sql:
`-- Table: users`

`DROP TABLE users;`

`CREATE TABLE users`
`(`
  `id serial NOT NULL,`
  `date timestamp without time zone,`
  `name character varying DEFAULT 40,`
  `CONSTRAINt "PK" PRIMARY KEY (id)`
`)`
`WITH (`
  `OIDS=FALSE`
`);`
`ALTER TABLE users`
  `OWNER TO postgres;`

## Literatura
* [1] PostgreSQL, Zdzisław Dybikowski, wydanie II, helion 2012
* [2] PostgreSQL receptury dla administratora, Simon Riggs, Hannu Krosing, helion 2011


[home](home)