https://click.apache.org/docs/user-guide/html/ch06.html

http://tomcat.apache.org/tomcat-6.0-doc/realm-howto.html#DataSourceRealm

http://tomee.apache.org/examples-trunk/realm-in-tomee/README.html

http://docs.oracle.com/cd/E16439_01/doc.1013/e13981/servsecr004.htm

Mieliśmy błąd: NameNotFoundException: Name [...] is not bound in this Context.
związany z Realm. 
Rozwiązaniem okazało się, że Realm nie szuka JNDI-Beanów w tym samym kontekście, w którym sam jest. Trzeba mu podać localDataSource="true".

[home](home)