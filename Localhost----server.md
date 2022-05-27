[Guide](https://www.lh.pl/pomoc/jak-przeniesc-wordpressa-z-komputera-localhost-na-serwer/)

1. Wyeksportuj lokalną bazę danych do pliku

* http://127.0.0.1  [XAMPP]
* „phpMyAdmin”
* Eksport
* „Zapisz wynik do pliku”. Wybierz także kompresję .ZIP lub .GZIP.
* „Wykonaj” 

2. Zaimportuj bazę danych w swoim hostingu

* Zaloguj się do swojego panelu klienta u swojego hostingodawcy. Następnie przejdź do zakładki z bazami danych i utwórz nową bazę danych.
* „Import”
* „Wybierz plik”

##### ZMIEŃ DANE

W „wp_options” aktualizuj `siteurl` oraz `home`. („Edytuj”)

3. Przekopiuj pliki WordPressa z komputera na serwer
 
(...) zależnie od serwera

Manually 

In 'public_html'

4. Zaktualizuj plik wp-config.php o nowe dane do bazy MySQL

![obraz](https://user-images.githubusercontent.com/57706343/170664833-3e36e23b-1c35-48e8-856a-db9d0448c159.png)

*     DB_NAME: wpisz tu nazwę bazy danych (widoczna w panelu klienta)
*     DB_USER: wpisz nazwę użytkownika do bazy danych
*     DB_PASSWORD: wpisz tu hasło do logowania do bazy danych
*     DB_HOST: wpisz tu adres do bazy danych


5. Zaloguj się i zaktualizuj wszystkie pozostałe wystąpienia starego adresu URL

*     Search for – wpisz tu adres strony z localhost, czyli na przykład: http://127.0.0.1/wordpress
*     Replace with – wpisz tu nowy adres strony, czyli na przykład: https://blog.lh.pl
*     Select tables – zaznacz w tym miejscu wszystkie tabele
*     Run as dry run – dopóki ta opcja jest zaznaczona, żadne zmiany NIE zostaną wprowadzone, więc należy ją odznaczyć


## MORE

https://bravenew.pl/2018/06/wordpress-mam-domene-i-serwer-jak-zainstalowac-wordpressa/
