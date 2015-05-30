### Changelog:
- Wersja 0.0.1:
  * Dodana obsługa odczytu danych w postaci tekstu z nalepek NFC
  * Dodana obsługa przycisku START i STOP
  * Dodany pomiar czasu biegu w oparciu o stoper
  * Zaimplementowana pierwsza wersja logiki analizującej kolejność odczytania nalepek

- Wersja 0.0.2:
  * Dodane sprawdzenie czy urządzenie posiada NFC i GPS oraz czy są one włączone
  * Zaimplementowana mapa Google i ślad trasy na niej z punktami oraz informacjami
  * Dodany przycisk WCZYTAJ TRASĘ
  * Dodane rozwijane po lewo menu (z przechodzeniem do poszczególnych okien)
  * Dodane: Informacje o miejscu, Historia biegów, Najlepszy Wynik, Ustawienia, O aplikacji (bez funkcjonalności)
  * Dodane: Zapis biegu do historii, Najwyższy wynik (bez funkcjonalności)
  * Zmienione uruchamianie stopera (uruchamia się dopiero wtedy gdy zostanie zeskanowana pierwsza nalepka, aniżeli wtedy gdy zostanie wciśnięty od razu przycisk START)

- Wersja 0.0.3 (w trakcie rozwoju):
  * Dodana pełna funkcjonalność historii biegów (tabela, pamiętanie wyników biegów)
  * Dodane okno do otwierania pliku tekstowego zawierającego trasę
  * Poprawione główne okno aplikacji (mapa w całym oknie i przyciski z informacjami na niej)
  * W pełni gotowe okno "O aplikacji"
  * Dodane zliczanie przebiegniętego dystansu (liczony od momentu zeskanowania pierwszej nalepki)
  * Poprawienie rysowanie śladu (rysuje się dopiero od zeskanowania pierwszej nalepki)
  * Dodane: prędkość biegu, wysokość terenu i ilość zeskanowanych oraz wszystkich nalepek w oknie głównym aplikacji
  * Poprawiona obsługa stopera (pomiar do 3 miejsc w przypadku milisekund)
  * Powiązanie współrzędnych geograficznych z nalepkami (aby zeskanować nalepkę należy być w odpowiednim miejscu, co uniemożliwia dokonywanie oszustw w postaci np: przeklejania nalepek w inne miejsce)
  * Zrobione okienko "Informacje o miejscu"
  * Gotowe zapisywanie wyników do historii biegów
  * Opracowana metoda przekazywania danych do okienek typu Dialog - przekazywanie czasu biegu do okienka służącego do zapisywania nazwy biegu (tym samym wiadomo jak zrobić przekazywanie pozostałych danych do tych okienek)
  * Opracowana metoda przekazywania z okienek typu Dialog do innych Activity (gotowy zamysł)