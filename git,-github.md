# Git, Github
#GIT CHEAT SHEET


##ZANIM ZACZNIESZ
* `git config --global user.name "Jan Kowalski"`
* `git config --global user.email "twoj@mail.pl"`
* `git config --global color.ui auto`

##NOWE REPOZYTORIUM
* `git init` (zainicjuj gita w aktualnym folderze)
* `git add.` (dodaj wszystkie pliki rekursywne do repozytorium)
* `git commit -m "initial commit"` (wykonaj pierwszy commit)

###POCZĄTEK PRACY Z ISTNIEJĄCYM REPOZYTORIUM
* `git clone https://server/repozytorium.git` (sklonuj repozytorium przez HTTPS)
* `git clone git@server.repozytorium.git` (sklonuj repozytorium przez HSS)

##PRACA Z BRANCHAMI
* `git branch` (lista lokalnych branchy)
* `git branch -a` (lista wszystkich branchy)
* `git checkout nazwa_brancha` (przełącz się na innego brancha)
* `git branch nazwa_brancha` (stwórz nowy branch)
* `git checkout -b nowy_branch` (stwórz nowy branch i przełącz się na niego)
* `git branch nowy_branch stary_branch` (stwórz nowy branch na podstawie starego)
* `git branch -m stara_nazwa nowa_nazwa` (zmień nazwę brancha)
* `git branch -d nazwa_brancha` (usuń lokalny branch)
* `git push` (wyślij commity do zdalnego repozytorium)
* `git push origin --delete zdalny_branch` (usuń zdalny branch)
* `git merge nazwa_brancha` (wprowadź zmiany z innego brancha w aktualnym branchu)

##AKTUALIZACJA LOKLANEG REPOZYTORIUM
* `git fetch` (ściągnij zmiany ze zdalnego repozytorium)
* `git pull` (ściągnij zmiany i zaktualizuj lokalnego brancha)

##COMMITOWANIE
* `git add sciezka_do pliku` (dodaj plik do indeksu)
(-> zmiany w pliku wejdą w skład następnego commita)
* `git add -A / git add.` (dodaj wszystkie pliki do indeksu)
* `git commit -m "komentarz"` (wykonaj commit z komentarzem)
* `git commit -am "komentarz"` (wykonaj commit wszystkich zmian)
(-> nie wymaga git add, ale nie bierze pod uwagę nowych i usuniętych plików)

##PREZENTACJA ZMIAN
* `git status` (pokaż status repozytorium, w tym listę zmodyfikowanych plików)
* `git diff branch1 branch2` (pokaż różnice między dwoma branchami)
* `git diff branch1 branch2 plik` (pokaż różnice między dwoma branchami w pliku)
* `git show abcde` (pokaż commit o sha "abcde")
* `git log` (pokaż historię commitów)
* `git log -p sciezka_do_pliku` (historia zmian jednego pliku)
* `git log --online --graph` (pokaż krótszą wersję historii z graficzną prezentacją drzewa commitów)
* `git --all` (graficzne narzędzie do prezentacji commitów)

##WYCOFYWANIE ZMIAN
* `git checkout sciezka_do_pliku` (przywróć plik do stanu z ostatniego commita)
* `git reset --hard` (przywróć wszystkie pliki do stanu z ostatniego commita)
* `git reset --soft HEAD^` (operacja odwrotna do git commit)
* `git reset sciezka_do_pliku` (operacja odwrotna do git add)
* `git reset --hard HEAD^` (usuń ostatniego commita)
(-> nie polecane jeżeli commit jest już w zdalnym repozytorium)
* `git revert abcde` (wykonaj commit odwrotny do commita "abcde")
* `git commit --amend` (edycja ostatniego commita - można dodać więcej zmian lub zmienić komentarz)

##GIT FLOW
* `git flow init` (skonfiguruj git-flow)
* `git flow feature/release/hotfix start nazwa` (stwórz nowy feature/release/hotfix branch)
* `git flow feature/release/hotfix publish nazwa` (wyślij feature/release/hotfix branch do zdalnego repozytorium)
* `git flow feature/release/hotfix track nazwa` (pobierz feature/release/hotfix branch ze zdalnego repozytorium)
* `git flow feature/release/hotfix checkout nazwa` (przełącz się na feature/release/hotfix branch)
* `git flow feature/release/hotfix finish nazwa` (zakończ feature/release/hotfix branch)



## Literatura
* [git-scm.com/book/pl/Pierwsze-kroki-Podstawy-Git](http://git-scm.com/book/pl/v1/Pierwsze-kroki-Podstawy-Git)
* [git-scm.com/documentation](http://git-scm.com/documentation)
* [try.github.com](https://try.github.com)
* Git. Rozproszony system kontroli wersji, Włodzimierz Gajda, helion 2013, brak w BN!
* artykuły w magazynie programista [programistamag.pl](http://programistamag.pl/):
* Koncepcja modelu Git-flow z wykorzystaniem w SourceTree, Łukasz Mazur, Programista 5/2013(12), str. 6-12
* Git - Głupi Protokolant Treści, Bartosz Taudul, Programista 6/2013(13), str. 6-12


[home](home)