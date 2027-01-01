# KupNaRaz – polityka prywatności

Obowiązuje od 1 stycznia 2027 r.

KupNaRaz to wspólna lista zakupów dla rodziny i znajomych. Ta strona opisuje, jakie dane zbiera aplikacja, po co i jak je usunąć.

## Kto odpowiada za dane
Twórca aplikacji KupNaRaz (osoba prywatna). Kontakt: adres e-mail dewelopera podany przy aplikacji w Sklepie Google Play.

## Jakie dane zbieramy
- **Dane konta:** login, imię wyświetlane innym, adres e-mail i hasło (hasło przechowuje wyłącznie Google Firebase Authentication, my go nie widzimy). Przy logowaniu przez Google – adres e-mail i identyfikator konta Google.
- **Listy zakupów i przepisy:** nazwy produktów, ilości, notatki, kto dopisał lub kupił produkt, przepisy dodane do listy.
- **Osoby na liście:** loginy i imiona osób, z którymi dzielisz listę, oraz zaproszenia.
- **Powiadomienia:** token Firebase Cloud Messaging urządzenia – żeby wysłać powiadomienie, gdy ktoś coś dopisze albo kupi.
- **Dane techniczne:** data założenia konta, data ostatniego użycia i numer wersji aplikacji.
- **Produkty spoza katalogu:** nazwy produktów wpisanych ręcznie, których nie ma w katalogu, wraz z liczbą wystąpień – bez informacji, kto je wpisał – żeby dodawać je do katalogu.

Aplikacja nie zbiera lokalizacji, kontaktów, zdjęć ani danych o płatnościach. Nie wyświetla reklam i nie używa narzędzi analitycznych ani śledzących.

## Po co
Wyłącznie do działania aplikacji: logowania, synchronizacji wspólnych list między osobami, powiadomień i rozwoju katalogu produktów. Dane nie są sprzedawane ani udostępniane w celach marketingowych.

## Gdzie są przechowywane
- **Google Firebase** (Authentication, Cloud Firestore, Cloud Messaging) – Google LLC jako podmiot przetwarzający.
- **Cloudflare Workers** – serwer wysyłający powiadomienia; przetwarza token powiadomień i treść powiadomienia w chwili wysyłki, niczego nie zapisuje.

Połączenia są szyfrowane (HTTPS). Listę widzą tylko osoby, które do niej należą.

## Jak długo
Dane są przechowywane, dopóki masz konto. Kupione produkty możesz w każdej chwili usunąć z listy. Po usunięciu konta dane są usuwane od razu (kopie zapasowe Google znikają w ciągu ich standardowego okresu).

## Usunięcie konta i danych
Instrukcja: [Usuwanie konta KupNaRaz](usuwanie-konta.md).

## Twoje prawa
Masz prawo dostępu do swoich danych, ich poprawienia, usunięcia, ograniczenia przetwarzania i przeniesienia oraz prawo skargi do Prezesa Urzędu Ochrony Danych Osobowych.

## Dzieci
Aplikacja nie jest skierowana do dzieci poniżej 13 lat.

## Zmiany
O istotnych zmianach tej polityki poinformujemy w aplikacji („Co nowego”).
