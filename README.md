# Projekt bazy danych dla parku rozrywki
## O projekcie
Projekt obejmował opracowanie i implementację relacyjnej bazy danych dla parku rozrywki znormalizowanej do postaci EKNF oraz przeprowadzenie analizy danych dotyczących funkcjonowania obiektu. Analiza objęła m.in. rentowność i bezpieczeństwo atrakcji, sprzedaż biletów, demografię oraz pochodzenie geograficzne gości, ich lojalność, a także miesięczne trendy i całkowity wynik finansowy parku. Efektem prac są wizualizacje wyników oraz raport końcowy przygotowany w R Markdown. Projekt został przygotowany w ramach zaliczenia kursu akademickiego **Bazy danych**.

## Mój wkład
Mój wkład w projekt obejmował:
- przygotowanie schematu relacyjnej bazy danych oraz znormalizowanie jej do postaci EKNF,
- budowę bazy danych, tworzenie tabel oraz ich aktualizację za pomocą zapytań SQL,
- przygotowanie skryptów w języku Python do generowania danych i uzupełniania tabel.

## Przegląd plików
| Nr | Plik | Zawartość |
| :--- | :--- | :--- |
| 1 | `Czesc_1_Schemat_bazy.json.vuerd` | Schemat projektu bazy danych; zawiera diagram zależności relacyjnych pomiędzy tabelami, wizualizację tabel w postaci grafu, wstępny kod SQL do wygenerowania tabel oraz generator kodu. |
| 2 | `baza.sql` | Plik tworzący bazę o nazwie Park_Rozrywki. Zawarty w nim został kod tworzący wszystkie tabele w bazie, łączący je odpowiednimi relacjami oraz aktualizujący poszczególne tabele i ich kolumny. |
| 3 | `generator_danych.py` | Skrypt generujący dane dla krajów, miast, cennika biletów, adresów oraz ubezpieczeń. |
| 4 | `dane_wygenerowane.sql` | Zbiór danych w formacie SQL będący wynikiem działania skryptu `generator_danych.py`. |
| 5 | `generator_danych_2.py` | Plik, w którym zdefiniowane zostały funkcje generujące losowe dane do tabel: Atrakcje, Przeglady_atrakcji, Awarie_atrakcji, Pracownicy, Koszty_dzialalnosci, Goscie, Wizyty, Uzycie_atrakcji, Wypadki, Typy_wypadkow, Transakcje. Zdefiniowana została również funkcja pomocnicza generująca losowe daty z określonego przez użytkownika przedziału oraz funkcja obliczająca wiek gości na podstawie daty urodzenia i daty wizyty. |
| 6 | `zapytania.sql` | Skrypt pomocniczy służący do zarządzania danymi w tabelach. Zawiera instrukcje czyszczące zawartość bazy, co pozwala na szybkie przywrócenie bazy do stanu początkowego i ponowne przeprowadzenie procesu generowania danych. |
| 7 | `analiza.py` | Plik, w którym zawarta jest cała analiza danych, wykonujący obliczenia m.in. rentowności i bezpieczeństwa parku. Skrypt łączy się z bazą danych i za pomocą zapytań SQL oraz biblioteki Pandas przetwarza surowe rekordy w konkretne informacje. |
| 8 | `Raport.Rmd` | Plik zawierający kod do generowania końcowego raportu. |
| 9 | `Raport.pdf` | Raport zawierający wyniki analizy oraz tabele. |
| 10 | **[Wykaz imion męskich 2024](https://github.com/edabrowa/Amusement_Park_Database_Analysis/blob/main/3_-_Wykaz_imion_męskich_nadanych_dzieciom_urodzonym_w_2024_r._wg_pola_imię_pierwsze__statystyka_ogólna_dla_całej_Polski.csv)** | Plik z wykazem imion nadanych dzieciom (płeć męska) w roku 2024. |
| 11 | **[Wykaz imion żeńskich 2024](https://github.com/edabrowa/Amusement_Park_Database_Analysis/blob/main/3_-_Wykaz_imion_żeńskich_nadanych_dzieciom_urodzonym_w_2024_r._wg_pola_imię_pierwsze__statystyka_ogólna_dla_całej_Polski.csv)** | Plik z wykazem imion nadanych dzieciom (płeć żeńska) w roku 2024. |
| 12 | `nazwiska_męskie-osoby_żyjące.csv` | Plik z wykazem nazwisk w rodzaju męskim osób żyjących na dzień 22.01.2025. |
| 13 | `nazwiska_żeńskie-osoby_żyjące_efby1gw.csv` | Plik z wykazem nazwisk w rodzaju żeńskim osób żyjących na dzień 22.01.2025. |
| 14 | `wyniki_analiza/` | Folder z plikami wygenerowanymi przez skrypt "analiza.py" na potrzeby wyciągnięcia wniosków i sporządzenia raportu. |
| 15 | `↳ bezpieczenstwo.csv` | Plik zawierający informacje o bezpieczeństwie atrakcji. |
| 16 | `↳ bilety.csv` | Plik z informacjami na temat sprzedaży biletów. |
| 17 | `↳ demografia.csv` | Plik zawierający podstawowe statystyki demograficzne gości. |
| 18 | `↳ finanse.png` | Plik zawierający wykres wyniku finansowego parku. |
| 19 | `↳ geograficzne.csv` | Plik ze statystykami geograficznymi gości. |
| 20 | `↳ lojalnosc.csv` | Plik zawierający liczbę osób powracających do parku. |
| 21 | `↳ raport_trend.png` | Wykres przedstawiający miesięczny trend zmian liczby klientów w czasie. |
| 22 | `↳ rentownosc.csv` | Plik z informacjami na temat rentowności atrakcji. |
| 23 | `↳ trend_finansowy.csv` | Plik zawierający miesięczne przychody, koszty oraz zyski parku. |
| 24 | `↳ trend_finansowy.png` | Wykres przedstawiający trend przychodów, kosztów i zysków parku. |
| 25 | `↳ wynik_finansowy.csv` | Plik z całkowitymi poniesionymi przez park kosztami, osiągniętymi przychodami oraz zyskami. |

## Kolejność i sposób uruchamiania plików
Projekt wykorzystuje lokalne środowisko serwerowe XAMPP oraz bazę danych MariaDB.
### Konfiguracja połączenia
- Nazwa połączenia: (dowolna)
- Host: localhost
- Użytkownik: root
- Port: 3306
- Hasło: (brak)
- Nazwa bazy: mysql (służy tylko do początkowego połączenia w kliencie SQL, przy późniejszych próbach połączenia wpisujemy nazwę bazy "Park_Rozrywki")

### Kolejność uruchomienia
1. baza.sql
2. generator_danych.py
3. dane_wygenerowane.sql
4. generator_danych_2.py
5. analiza.py
6. Raport.Rmd

## Narzędzia i technologie
### Baza danych
- XAMPP
- MariaDB/MySQL
  
### Języki programowania
- Python
- SQL
- R

### Biblioteki Python:
- pandas - przetwarzanie danych i wykonywanie zapytań SQL,
- mysql-connector-python - komunikacja między Pythonem a bazą,
- matplotlib oraz seaborn - wizualizacja wyników analizy,
- faker - generowanie losowych adresów,
- random - losowość generowanych danych,
- datetime - obsługa dat,
- python-dateutil - wykonywanie operacji na datach.

### Biblioteki R:
- knitr - generowanie raportu, wstawianie tabel.

## Źródła danych
Pliki
- 3_-_Wykaz_imion_męskich_nadanych_dzieciom_urodzonym_w_2024_r._wg_pola_imię_pierwsze__statystyka_ogólna_dla_całej_Polski.csv
- 3_-_Wykaz_imion_żeńskich_nadanych_dzieciom_urodzonym_w_2024_r._wg_pola_imię_pierwsze__statystyka_ogólna_dla_całej_Polski.csv
- nazwiska_męskie-osoby_żyjące.csv
- nazwiska_żeńskie-osoby_żyjące_efby1gw.csv

dostępne są do pobrania na stronie [dane.gov.pl](https://dane.gov.pl/pl/dataset).

## Autorzy
- Katarzyna Bednarkiewicz - [GitHub](https://github.com/kbednarkiewicz)
- Ewelina Dąbrowa - [GitHub](https://github.com/edabrowa)
- Marcela Nieto-Kuczyńska - [GitHub](https://github.com/marcelakuczynska)
