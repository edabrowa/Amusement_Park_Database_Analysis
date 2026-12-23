# Projekt bazy danych dla parku rozrywki
## O projekcie


## Mój wkład



## Przegląd plików
| Nr | Plik | Zawartość |
| :--- | :--- | :--- |
| 1 | **Czesc_1_Schemat_bazy.json.vuerd** | Schemat projektu bazy danych, znajduje się w nim zarówno diagram zależności relacyjnych pomiędzy tabelami, wizualizacja tabel w postaci grafu, wstępny kod SQL do wygenerowania tabel oraz generator kodu. |
| 2 | **baza.sql** | Plik tworzący bazę o nazwie Park_Rozrywki. W nim zawarty został kod tworzący wszystkie tabele w bazie, łączący je odpowiednimi relacjami oraz aktualizujący poszczególne tabele i ich kolumny. |
| 3 | **generator_danych.py** | Skrypt generujący dane dla krajów, miast, cennika biletów, adresów oraz ubezpieczeń. |
| 4 | **dane_wygenerowane.sql** | Zbiór danych w formacie SQL będący wynikiem działania powyższego skryptu generującego. |
| 5 | **generator_danych_2.py** | Plik, w którym zdefiniowane zostały funkcje generujące losowe dane do tabel: Atrakcje, Przeglady_atrakcji, Awarie_atrakcji, Pracownicy, Koszty_dzialalnosci, Goscie, Wizyty, Uzycie_atrakcji, Wypadki, Typy_wypadkow, Transakcje. Zdefiniowana została również funkcja pomocnicza generująca losowe daty z określonego przez użytkownika przedziału oraz funkcja obliczająca wiek gości na podstawie daty urodzenia i daty wizyty. |
| 6 | **zapytania.sql** | Skrypt pomocniczy służący do zarządzania danymi w tabelach. Zawiera instrukcje czyszczące zawartość bazy, co pozwala na szybkie przywrócenie bazy do stanu początkowego i ponowne przeprowadzenie procesu generowania danych. |
| 7 | **analiza.py** | Plik, w którym zawarta jest cała analiza danych, wykonujący obliczenia m.in rentowności, bezpieczeństwa parku. Skrypt łączy się z bazą danych i za pomocą zapytań SQL oraz biblioteki Pandas przetwarza surowe rekordy w konkretne informacje. |
| 8 | **[Wykaz imion męskich 2024](https://github.com/edabrowa/Amusement_Park_Database_Analysis/blob/main/3_-_Wykaz_imion_męskich_nadanych_dzieciom_urodzonym_w_2024_r._wg_pola_imię_pierwsze__statystyka_ogólna_dla_całej_Polski.csv)** | Plik z wykazem imion nadanych dzieciom (płeć męska) w roku 2024. |
| 9 | **[Wykaz imion żeńskich 2024](https://github.com/edabrowa/Amusement_Park_Database_Analysis/blob/main/3_-_Wykaz_imion_żeńskich_nadanych_dzieciom_urodzonym_w_2024_r._wg_pola_imię_pierwsze__statystyka_ogólna_dla_całej_Polski.csv)** | Plik z wykazem imion nadanych dzieciom (płeć żeńska) w roku 2024. |
| 10 | **nazwiska_męskie-osoby_żyjące.csv** | Plik z wykazem nazwisk w rodzaju męskim osób żyjących na dzień 22.01.2025 |
| 11 | **nazwiska_żeńskie-osoby_żyjące_efby1gw.csv** | Plik z wykazem nazwisk w rodzaju żeńskim osób żyjących na dzień 22.01.2025. |
| 12 | **Folder "wyniki_analiza"** | Zawiera pliki wygenerowane przez skrypt "analiza.py" jako wyniki analizy, w celu wyciągnięcia wniosków i sporządzenia raportu. |
| 13 | **bezpieczenstwo.csv** | Plik zawierający informacje o bezpieczeństwie atrakcji. |
| 14 | **bilety.csv** | Plik z informacjami na temat sprzedaży biletów. |
| 15 | **demografia.csv** | Plik zawierający podstawowe statystyki demograficzne gości. |
| 16 | **finanse.png** | Plik zawierający wykres wyniku finansowego parku. |
| 17 | **geograficzne.csv** | Plik ze statystykami geograficznymi gości. |
| 18 | **lojalnosc.csv** | Plik zawierający liczbę osób powracających do parku. |
| 19 | **raport_trend.png** | Wykres przedstawiający miesięczny trend zmian liczby klientów w czasie. |
| 20 | **rentownosc.csv** | Plik z informacjami na temat rentowności atrakcji. |
| 21 | **trend_finansowy.csv** | Plik zawierający miesięczne przychody, koszty oraz zyski parku. |
| 22 | **trend_finansowy.png** | Wykres przedstawiający trend przychodów, kosztów i zysków parku. |
| 23 | **wynik_finansowy.csv** | Plik z całkowitymi poniesionymi przez park kosztami, osiągniętymi przychodami oraz zyskami. |

## Kolejność i sposób uruchamiania plików
### Konfiguracja połączenia
Projekt wykorzystuje lokalne środowisko serwerowe, dostarczające serwer bazy danych oraz narzędzia administracyjne XAMPP oraz bazę danych MariaDB.
    Nazwa połączenia: (dowolna)
    Host: localhost
    Użytkownik: root
    Port: 3306
    Hasło: (brak)
    Nazwa bazy: mysql

### Kolejność uruchomienia plików:
1. baza.SQL
2. generator_danych.py
3. dane_wygenerowane.SQL
4. generator_danych_2.py
5. analiza.py
6. Raport.rmd

## Narzędzia i technologie
### Baza danych
- XAMPP (lokalne środowisko serwerowe)
- MariaDB/MySQL
  
### Języki programowania
- Python
- SQL
- R 

### Biblioteki Python:
pandas – przetwarzanie danych i wykonywanie zapytań SQL,
mysql-connector-python – komunikacja między Pythonem a bazą,
matplotlib oraz seaborn – wizualizacja wyników analizy,
faker - generowanie losowych adresów,
random - losowość generowanych danych,
datetime - obsługa dat,
dateutil - wykonywanie operacji na datach.

### Biblioteki R:
knitr - generowanie raportu, wstawienie tabel.

## Źródła danych
Pliki
- 3_-_Wykaz_imion_męskich_nadanych_dzieciom_urodzonym_w_2024_r._wg_pola_imię_pierwsze__statystyka_ogólna_dla_całej_Polski.csv
- 3_-_Wykaz_imion_żeńskich_nadanych_dzieciom_urodzonym_w_2024_r._wg_pola_imię_pierwsze__statystyka_ogólna_dla_całej_Polski.csv
- nazwiska_męskie-osoby_żyjące.csv
- nazwiska_żeńskie-osoby_żyjące_efby1gw.csv

dostępne są do pobrania na stronie [gov.pl](https://dane.gov.pl/pl/dataset)

## Autorzy
- Katarzyna Bednarkiewicz - [GitHub](https://github.com/kbednarkiewicz)
- Ewelina Dąbrowa - [GitHub](https://github.com/edabrowa)
- Marcela Nieto-Kuczyńska - [GitHub](https://github.com/marcelakuczynska)
