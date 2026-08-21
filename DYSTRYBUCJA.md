# Generator zadań do ClickUp — instrukcja

Aplikacja generuje zadania w ClickUp na podstawie BOM-u z Excela i dołącza do nich
rysunki z OneDrive. Zastępuje ręczny import przez stronę ClickUpa i ręczne wgrywanie
rysunków do każdego zadania osobno.

## Instalacja

1. Pobierz `GeneratorZadanCU.exe` z najnowszego wydania (zakładka **Releases**).
2. Skopiuj plik do **lokalnego** folderu, np. `C:\GeneratorZadanCU\`.
   Na pulpicie zostaw tylko skrót.
   > Nie uruchamiaj programu z folderu OneDrive — synchronizacja blokuje plik
   > i aktualizacja się nie powiedzie.
3. Uruchom `GeneratorZadanCU.exe`. Instalacja nie jest potrzebna.

Aktualizacje zgłaszają się same żółtym paskiem u góry okna — wystarczy kliknąć
„⬇ Pobierz i zainstaluj”.

## Pierwsze uruchomienie — ustawienia (⚙)

1. **Token API ClickUp** — w ClickUp: awatar → *Settings* → *Apps* → *API Token*
   (`Generate`/`Copy`). Wklej go w polu „Token API”.
2. Kliknij **Wykryj** przy „Team ID” — rozwinie się lista zespołów, do których
   token ma dostęp (np. `TMA_Produkcja (1553698)`). Wybierz właściwy.
3. **Folder z rysunkami** — kliknij **Wykryj**. Program szuka zsynchronizowanego
   folderu OneDrive z rysunkami. Możesz też wskazać go ręcznie (`…`) albo wkleić
   link SharePoint.
4. **Typy plików** — zaznacz, co ma trafiać do zadania (domyślnie `.pdf`).
   Te pliki idą do ClickUpa takie, jakie leżą na OneDrive.
5. **`.jpg` — podgląd stron z PDF** — zaznaczone dokłada do zadania rysunek jako
   obrazek, **obok** pliku PDF (ClickUp pokazuje go od razu, bez pobierania).
   DPI 150 to dobry kompromis między czytelnością a rozmiarem.
   > Chcesz sam podgląd, bez PDF-a do pobrania? Odznacz `.pdf`, zostaw `.jpg`.
6. **Zapisz** (zobaczysz „✓ Zapisano”).

## Tworzenie zadań z BOM-u

1. **Start** → *Utwórz zadania z Excela i dołącz rysunki*.
2. **Plik Excel** → wskaż BOM, sprawdź arkusz i wiersz nagłówka, kliknij
   *Odśwież podgląd*.
   > Jeśli pojawi się ostrzeżenie o niepoliczonych formułach — otwórz plik w Excelu
   > i zapisz go, albo wybierz na nazwę zadania inną kolumnę.
3. **Lokalizacja** → w drzewie rozwiń folder i kliknij **listę**. Wszystkie pozycje
   BOM-u powstaną w statusie *Open*.
   - **Zadanie nadrzędne jest opcjonalne.** Zostaw „— brak: zadania bezpośrednio na
     liście —”, jeśli lista sama jest celem (tak bywa najczęściej). Wybierz zadanie
     tylko wtedy, gdy detale mają być jego subtaskami.
   - Pole wyszukiwania u góry filtruje drzewo. Listy w folderach doczytują się
     dopiero przy rozwinięciu folderu (żeby nie obciążać ClickUpa), więc dopóki
     tego nie zrobisz, wyszukiwarka ich nie widzi — pasek na dole mówi, ilu
     folderów to dotyczy.
   - **⤓ Wczytaj wszystkie listy** dociąga całe drzewo naraz (jedno zapytanie na
     folder) — wtedy wyszukiwarka przeszukuje wszystko.
4. **Kolumny** → program sam proponuje przypisanie (nazwa zadania, ilość, sekcja,
   unit). Sprawdź i popraw. Kolumny z „— nie importuj —” zostaną pominięte.
5. **Wartości** → dla list rozwijanych: wartość z Excela → opcja w ClickUp
   (np. `05-PAC5` → `PAC5`). Licznik po prawej pokazuje, ile wartości ma już
   odpowiednik. Brakującą opcję spróbuj dodać przyciskiem **+ Dodaj opcję w CU**;
   jeśli ClickUp na to nie pozwoli, dodaj ją ręcznie w ustawieniach pola na liście
   i wróć do programu.
6. **Podgląd** → tabela wszystkich zadań do utworzenia.
   - Żółty wiersz = zadanie o tej nazwie **już jest** na liście; nie zostanie
     utworzone drugi raz (można je zaznaczyć ręcznie, jeśli naprawdę chcesz duplikat).
   - Czerwony wiersz = problem (np. brak nazwy albo niedopasowana wartość listy).
   - Klikaj w kolumnę **Wyślij**, żeby włączać i wyłączać pojedyncze wiersze.
   - *Eksportuj podgląd do CSV* zapisuje to, co widzisz, do pliku.
7. **Dalej** → potwierdzasz i program tworzy zadania. Log pokazuje każde zadanie,
   pasek — postęp.

## Wgrywanie rysunków

Po utworzeniu zadań program przechodzi do kroku **Rysunki** i sam przeszukuje folder
z rysunkami. Dla każdego detalu bierze **najwyższą rewizję** rysunku (`DRW-A`, `DRW-B`,
`DRW-C` → `DRW-C`); modele 3D nie mają rewizji i przechodzą wszystkie.

Kliknij **⬆ Wyślij rysunki do ClickUp**. Log pokaże, co poszło, a na końcu — listę
pozycji, dla których nie znaleziono żadnego pliku.

## Tylko rysunki (bez tworzenia zadań)

Na ekranie **Start** wybierz *Tylko rysunki do istniejących zadań*, wskaż listę
i zadanie nadrzędne, a program dopasuje rysunki do zadań, które już są w ClickUp
(po indeksie `TMA-XXXXX` w nazwie zadania).

## Częste pytania

**Uruchomiłem drugi raz na tym samym pliku — czy zrobią się duplikaty?**
Nie. Program pobiera nazwy zadań z listy (razem z zamkniętymi) i oznacza je jako
„już istnieje”, odznaczając je w podglądzie.

**Program czeka i pisze coś o limicie.**
ClickUp ogranicza liczbę żądań na minutę. Program sam odczekuje i ponawia — nie
przerywaj, nie klikaj ponownie.

**Nie znaleziono rysunku, choć plik jest.**
Sprawdź, czy nazwa pliku zaczyna się od indeksu detalu (`TMA-007793…`) i czy typ
pliku jest zaznaczony w ustawieniach.

**Skąd program wie, jak przypisać kolumny?**
Za pierwszym razem zgaduje po nazwach. Twoje poprawki zapamiętuje jako profil dla
tego układu kolumn — następny taki sam BOM zmapuje się sam.
