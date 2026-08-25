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
z rysunkami. Szuka rewizji wskazanej w nazwie zadania (czyli tej z BOM-u); modele 3D
nie mają rewizji i przechodzą wszystkie.

**Gdy na dysku jest nowsza rewizja niż w BOM-ie** (np. BOM mówi `DRW-B`, a leży już
`DRW-C`), program:

- napisze o tym w logu i w pasku na dole („nowsza rewizja: N”),
- dołączy do zadania **oba** rysunki — ten z BOM-u i nowszy,
- po wysyłce doda w zadaniu **komentarz**, że wykryto nowszą rewizję.

Dzięki temu nikt nie montuje według starego rysunku, a decyzja, która rewizja
obowiązuje, zostaje po stronie konstrukcji. Lista takich pozycji jest też w raporcie
CSV (kolumny „Rewizja z BOM” i „Nowsza rewizja”).

Kliknij **⬆ Wyślij rysunki do ClickUp**. Log pokaże, co poszło, a na końcu — listę
pozycji, dla których nie znaleziono żadnego pliku.

**Sprawdzenie stanu przed wysyłką.** Przycisk **🔎 Sprawdź stan w ClickUp** pokazuje,
co jest w zadaniach, bez wysyłania czegokolwiek:

- `✓ komplet w ClickUp` — zadanie ma już wszystkie swoje pliki,
- `⚠ w ClickUp jest 1, brakuje: …` — część plików jest, brakuje wymienionych,
- `✗ brak załączników w ClickUp` — zadanie jest puste.

Na dole widać podsumowanie: *komplet: X · częściowo: Y · brak: Z*. Wynik zostaje
w pamięci, więc wysyłka nie pyta ClickUpa drugi raz.

**Wysyłka dosyła tylko to, czego brakuje.** Zadanie, które ma już PDF, dostanie sam
brakujący podgląd JPG — nic się nie dubluje. Jeśli któreś zadanie ma **komplet**,
program zapyta:

- **Tak** — wyślij mimo to (w zadaniu pojawi się drugi raz),
- **Nie** — pomiń te pliki i wyślij tylko brakujące,
- **Anuluj** — nie wysyłaj nic.

Dzięki temu kliknięcie „Wyślij" drugi raz nie zaśmieca zadań kopiami.

**Zadania są wysyłane po kolei, każde w całości**: rysunki z BOM-u → komentarz
o nowszej rewizji → nowsza rewizja → wypisanie Cię z obserwujących. Dopiero potem
program bierze się za następne zadanie. Widać więc na bieżąco, co jest już zrobione,
a nowszy rysunek jest w ClickUpie ostatnim (czyli najświeższym) załącznikiem.

## Tabela rysunków

Ekran **Rysunki** pokazuje pozycję po pozycji. Kolumna „Stan” mówi, co wymaga reakcji:

| Stan | Znaczenie |
|---|---|
| ✗ brak plików | na dysku nie ma żadnego rysunku dla tego indeksu |
| ✗ brak w CU | pliki są, ale w zadaniu nie ma jeszcze żadnego |
| ⚠ częściowo | część plików już wisi w zadaniu, reszty brakuje (kolumna „Brakuje”) |
| ✓ komplet | zadanie ma wszystko, co miało dostać |
| ? niesprawdzone | nie pytaliśmy jeszcze ClickUpa o to zadanie |

- **Sortowanie** — kliknij nagłówek kolumny, drugi klik odwraca kolejność. Domyślnie
  braki są na górze, komplety na dole.
- **Szukaj** — wpisz nazwę zadania, nazwę pliku albo sam indeks. Myślniki i wielkość
  liter nie mają znaczenia (`tma006406` znajdzie `TMA-006406-A DRW-B.pdf`).
  `Esc` czyści pole.
- **Pokaż** — filtr: *Do wysłania*, *Bez plików na dysku*, *Nowsza rewizja*, *Komplet*…
- **Przejście do zadania** — kolumna „ID zadania” pokazuje identyfikator z ClickUpa.
  Kliknij go (albo dwuklik w wiersz, `Enter`, przycisk **↗ Otwórz zadanie w ClickUp**),
  żeby otworzyć zadanie w przeglądarce. Prawym przyciskiem skopiujesz **ID** — do
  wklejenia w wyszukiwarkę ClickUpa — albo link i listę plików.

W trakcie wysyłki wiersze przeskakują na `✓ komplet`, gdy ich zadanie zostanie
domknięte, a pasek na dole pokazuje **ile jeszcze zostało**:
`Zadanie 21 z 172: … (12%) · pozostało ≈ 8 min`. Czas jest szacowany z dotychczasowego
tempa, więc gdy ClickUp każe czekać na limit — sam się wydłuża.

Jeśli spróbujesz zamknąć program (przyciskiem „Zakończ” albo krzyżykiem), zanim
rysunki pójdą do ClickUpa, program zapyta, czy na pewno — i powie, ilu zadań to
dotyczy.

## Tylko rysunki (bez tworzenia zadań)

Na ekranie **Start** wybierz *Tylko rysunki do istniejących zadań*, wskaż listę
i zadanie nadrzędne, a program dopasuje rysunki do zadań, które już są w ClickUp
(po indeksie `TMA-XXXXX` w nazwie zadania).

**Zadanie nadrzędne zawęża to, co zobaczysz.** Gdy je wskażesz, w tabeli pojawią się
wyłącznie jego subtaski (na dowolnym poziomie) — reszta listy nie ma z importem nic
wspólnego. Zostawione „— brak —” pokazuje całą listę. Pierwsza linia logu mówi wprost,
skąd wzięły się pozycje.

Jeśli na liście jest **kilka zadań o tej samej nazwie** (ten sam detal w różnych
technologiach albo ilościach), każde z nich dostanie swój komplet rysunków — nie
tylko pierwsze.

## Częste pytania

**Uruchomiłem drugi raz na tym samym pliku — czy zrobią się duplikaty?**
Nie. Program pobiera nazwy zadań z listy (razem z zamkniętymi) i oznacza je jako
„już istnieje”, odznaczając je w podglądzie.

**Program czeka i pisze coś o limicie.**
ClickUp ogranicza liczbę żądań na minutę. Program sam odczekuje i ponawia — nie
przerywaj, nie klikaj ponownie.

**W zadaniu wylądował ten sam model dwa razy.**
Tak było do v1.1: w folderze leżą `TMA-1-A.step` i `TMA-1-A (1).step` (ślad po
ponownym pobraniu) i oba szły jako osobne załączniki. Teraz program bierze z takiej
pary nowszy plik i pisze w logu, ile kopii pominął. Stare duplikaty w ClickUpie
trzeba usunąć ręcznie.

**Nie znaleziono rysunku, choć plik jest.**
Sprawdź, czy nazwa pliku zaczyna się od indeksu detalu (`TMA-007793…`) i czy typ
pliku jest zaznaczony w ustawieniach.

**W logu jest „plik jest dostępny tylko w chmurze”.**
OneDrive pokazuje taki plik normalnie, ale jego treści nie ma na dysku — najczęściej
dlatego, że **synchronizacja jest wstrzymana**. Wznów ją (ikona OneDrive w zasobniku)
albo kliknij folder z rysunkami prawym przyciskiem → *Zawsze zachowuj na tym
urządzeniu*, a potem powtórz wysyłkę. Program pomija taki plik, ale resztę
załączników zadania wysyła normalnie.

**Czy program dopisze mnie do obserwujących setek zadań?**
Nie. ClickUp robi to automatycznie przy każdym zadaniu, komentarzu i załączniku,
więc program po domknięciu zadania sam Cię z niego wypisuje. Przełącznik jest
w ustawieniach ⚙, sekcja „ClickUp — powiadomienia”.

**Skąd program wie, jak przypisać kolumny?**
Za pierwszym razem zgaduje po nazwach. Twoje poprawki zapamiętuje jako profil dla
tego układu kolumn — następny taki sam BOM zmapuje się sam.
