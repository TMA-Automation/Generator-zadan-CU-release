# Generator zadań do ClickUp — instrukcja

Aplikacja ma **trzy moduły**: *Generator zadań - konstrukcja mechaniczna* generuje
zadania w ClickUp na podstawie BOM-u z Excela i dołącza do nich rysunki z OneDrive;
*Generator zadań - automatyka* generuje zadania instalacji elektryczno-pneumatycznej
na podstawie listy urządzeń i dołącza do każdego widok właściwej strony schematu PDF;
*Aktualizacja BOM o technologię obróbki* czyta z ClickUpa technologię obróbki
poszczególnych detali i zapisuje ją w kopii BOM-u dla magazynu. Generatory zastępują
ręczny import przez stronę ClickUpa i ręczne wgrywanie załączników do każdego zadania
osobno.

## Instalacja

1. Pobierz `GeneratorZadanCU.exe` z najnowszego wydania (zakładka **Releases**).
2. Skopiuj plik do **lokalnego** folderu, np. `C:\GeneratorZadanCU\`.
   Na pulpicie zostaw tylko skrót.
   > Nie uruchamiaj programu z folderu OneDrive — synchronizacja blokuje plik
   > i aktualizacja się nie powiedzie.
3. Uruchom `GeneratorZadanCU.exe`. Instalacja nie jest potrzebna.

Aktualizacje zgłaszają się same żółtym paskiem u góry okna — wystarczy kliknąć
„⬇ Pobierz i zainstaluj”.

## Wybór modułu

Po starcie program pyta, który moduł otworzyć — trzy kafelki, klikalne w całości
(podświetlają się pod myszką). Program zapamiętuje ostatnio używany i oznacza go
etykietą „ostatnio używany”.

Nazwa aktywnego modułu jest widoczna cały czas pod tytułem okna (np. „Moduł: Generator zadań - automatyka”).
Przycisk **⇆ Zmień moduł** w prawym górnym rogu nagłówka wraca do wyboru modułu bez
zamykania programu — jeśli bieżący moduł ma niedokończoną pracę (np. zadania
czekające na wysyłkę), program o to zapyta przed przełączeniem, tak samo jak przy
zamknięciu okna.

Ustawienia (token ClickUp, foldery, przełączniki) są **wspólne dla wszystkich modułów**.

## Pierwsze uruchomienie — ustawienia (⚙)

Okno ustawień ma cztery zakładki: **Ogólne**, **Konstrukcja mechaniczna**,
**Automatyka** i **Aktualizacje**.

1. Zakładka **Ogólne** → **Token API ClickUp** — w ClickUp: awatar → *Settings* →
   *Apps* → *API Token* (`Generate`/`Copy`). Wklej go w polu „Token API”.
2. Zakładka **Ogólne** → kliknij **Wykryj** przy „Team ID” — rozwinie się lista
   zespołów, do których token ma dostęp (np. `TMA_Produkcja (1553698)`). Wybierz
   właściwy. Tu też jest przełącznik powiadomień („ClickUp — powiadomienia”).
3. Zakładka **Konstrukcja mechaniczna** → **Folder z rysunkami** — kliknij
   **Wykryj**. Program szuka zsynchronizowanego folderu OneDrive z rysunkami. Możesz
   też wskazać go ręcznie (`…`) albo wkleić link SharePoint.
4. Zakładka **Konstrukcja mechaniczna** → **Typy plików** — zaznacz, co ma trafiać do
   zadania (domyślnie `.pdf`). Te pliki idą do ClickUpa takie, jakie leżą na OneDrive.
5. Zakładka **Konstrukcja mechaniczna** → **`.jpg` — podgląd stron z PDF** —
   zaznaczone dokłada do zadania rysunek jako obrazek, **obok** pliku PDF (ClickUp
   pokazuje go od razu, bez pobierania). DPI 150 to dobry kompromis między
   czytelnością a rozmiarem.
   > Chcesz sam podgląd, bez PDF-a do pobrania? Odznacz `.pdf`, zostaw `.jpg`.
6. Zakładka **Automatyka** → **schemat**: dwa niezależne przełączniki. „Dołącz
   oryginalny PDF wybranej strony schematu” — **domyślnie włączone** — dokłada
   oryginalny, wektorowy PDF strony schematu, przydatny do wydruku. „Dołącz też
   podgląd JPG wybranej strony schematu” — **domyślnie wyłączone** — dokłada
   dodatkowo obrazek (widać go w ClickUp bez pobierania); JPG dubluje treść PDF-a,
   więc zostaje jako opcja, nie domyślne zachowanie. Dotyczy tylko modułu Automatyka.
7. Zakładka **Aktualizacje** — repozytorium, z którego program pobiera nowe wersje
   (zostaw domyślne).
8. **Zapisz** (zobaczysz „✓ Zapisano”).

Moduł *Aktualizacja BOM o technologię obróbki* korzysta tylko z ustawień z zakładki
**Ogólne** (token i Team ID).

## Moduł: Generator zadań - konstrukcja mechaniczna — tworzenie zadań z BOM-u

1. **Start** → *Utwórz zadania z Excela i dołącz rysunki*.
2. **Plik Excel** → wskaż BOM, sprawdź arkusz i wiersz nagłówka, kliknij
   *Odśwież podgląd*. Podgląd Excela (we wszystkich modułach) ma pole **Szukaj**,
   sortowanie po kliknięciu w nagłówek kolumny (drugi klik odwraca kolejność)
   i licznik „widocznych: X z Y”.
   > Jeśli pojawi się ostrzeżenie o niepoliczonych formułach — otwórz plik w Excelu
   > i zapisz go, albo wybierz na nazwę zadania inną kolumnę.
3. **Lokalizacja** → w drzewie rozwiń folder i kliknij **listę**. Wszystkie pozycje
   BOM-u powstaną w statusie *Open*.
   - **Zadanie nadrzędne jest opcjonalne** i wybiera się z osobnego drzewa pod
     listą (nie z rozwijanej listy) — zostaw „— brak: zadania bezpośrednio na
     liście —”, jeśli lista sama jest celem (tak bywa najczęściej). Wybierz zadanie
     tylko wtedy, gdy detale mają być jego subtaskami; można wskazać dowolny
     subtask, na dowolnej głębokości, nie tylko zadanie najwyższego poziomu.
     Wpisanie fragmentu nazwy w polu wyszukiwania nad drzewem filtruje je na
     dowolnym poziomie zagnieżdżenia naraz, a przy znalezionym zadaniu pokazuje
     **całe jego poddrzewo** — możesz od razu zejść niżej, do właściwego subtaska. Przy listach z bardzo wieloma
     subtaskami pobranie ich wszystkich bywa długie (pasek na dole pokazuje,
     ile już pobrano) — to jednorazowy koszt przy pierwszym kliknięciu listy.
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

## Moduł: Generator zadań - automatyka — zadania instalacji elektryczno-pneumatycznej

Kreator ma siedem kroków: **Start → Plik Excel → Schemat → Lokalizacja → Kolumny →
Wartości → Zadania**.

1. **Plik Excel** — lista urządzeń, jeden wiersz = jedno urządzenie = jedno zadanie.
2. **Schemat** — wskaż plik PDF ze schematem elektryczno-pneumatycznym. Program
   skanuje go w tle (kilkaset stron to ok. 1,5 s) i buduje indeks numerów stron,
   czytając blok tytułowy każdej strony. **Numer strony PDF-a to nie to samo, co
   numer schematu** — nazwa zadania (np. „301MM1”) wskazuje numer schematu 301,
   niezależnie od tego, która to fizycznie strona w pliku.
   > Program zapamiętuje ostatnio użyty plik i skanuje go automatycznie przy
   > kolejnym uruchomieniu — nie trzeba wskazywać go ponownie.
3. **Lokalizacja** i **Kolumny** — identyczne jak w module mechanicznym: to samo
   drzewo Space → Folder → Lista, ten sam ekran mapowania. **Sekcja, peryferia
   i unit nie są sztywnymi rolami kolumn** — to zwykłe custom fieldy ClickUp,
   dopasowywane tu tak samo jak każde inne pole (auto-zgadywanie po nazwie,
   z możliwością poprawki).
4. **Wartości** — jak w module mechanicznym, dla pól typu lista rozwijana.
5. **Zadania** — jeden ekran (tabela + wysyłka), tak jak „Rysunki” w module
   mechanicznym:
   - **Wyszukiwarka i filtr** nad tabelą: *Do wysłania*, *Nowe*, *Istniejące
     z brakami*, *Bez wybranej strony schematu*, *Niesprawdzone*, *Komplet*.
   - **Kolumny**: Wyślij (checkbox) / Stan / Oznaczenie / Strona / W CU (liczba
     załączników) / ID zadania / Brakuje (czego istniejącemu zadaniu jeszcze nie
     dostaje). Klik w nagłówek sortuje, drugi klik odwraca kolejność.
   - **Klik w ID zadania** otwiera je w przeglądarce; prawy przycisk kopiuje ID
     albo link.
   - Program **sam sprawdza stan** istniejących zadań w ClickUp od razu po
     wejściu na ten ekran (raz — powrót przez „Wstecz” nie pyta API drugi raz).
   - Przycisk **⬆ Wyślij zaznaczone zadania** tworzy i uzupełnia zadania —
     **zadanie po zadaniu, każde w całości**, zanim ruszy kolejne. Wysyłkę można
     bezpiecznie przerwać (**Pauza**/**Anuluj**): to, co już wysłano, zostaje
     w ClickUp, reszta czeka na kolejne uruchomienie.

**Numer schematu na więcej niż jednej stronie (albo na żadnej).** Gdy numer z nazwy
zadania wskazuje kilka stron PDF-a naraz (albo żadnej), program **nie zgaduje** —
przed wysyłką pokazuje zbiorczo listę takich pozycji z listą kandydatów do wyboru
(i przyciskiem „Pokaż stronę”, żeby zerknąć, zanim się zdecydujesz). Można też
zostawić pozycję bez strony — zadanie i tak powstanie, tylko bez widoku schematu.

**Co dostaje każde zadanie:**
- tagi `automatyka` i `offline` (muszą już istnieć w ClickUp — jeśli nie, program
  zgłosi błąd przy pierwszej próbie),
- oryginalny PDF wybranej strony schematu — **domyślnie włączone** w ustawieniach,
- podgląd JPG tej samej strony — **jeśli włączone w ustawieniach** (domyślnie
  wyłączone; patrz sekcja „Automatyka — schemat” wyżej),
- **komentarz z danymi z tabeli „Parts list” schematu** (producent, numer typu,
  part number, ilość, opis) — jeśli dla oznaczenia urządzenia znajdzie się
  dopasowanie w tej tabeli. Komentarz jest **prawdziwą tabelą** w ClickUp (tą
  samą, jaką dostaniesz po ręcznym wklejeniu tabeli z Excela), nie zwykłym
  tekstem. Brak dopasowania w Parts list nie jest błędem — nie każde urządzenie
  ma tam swój wpis, wtedy ten krok po prostu nic nie robi.

**Uzupełnianie braków w istniejących zadaniach.** Zadanie, które już istnieje na
liście, nie jest tworzone od nowa — program sprawdza, czego mu brakuje (tagów,
JPG-a, PDF-a, komentarza) i dosyła tylko to. Każdy plik liczy się do kompletu
**niezależnie**: jeśli wysyłka PDF-a się nie powiedzie, a JPG już poszedł, kolejna
próba wyśle tylko brakujący PDF — nic się nie zdubluje. Zadanie z dopasowaniem
w Parts list, ale bez wysłanego jeszcze komentarza, ma w tabeli osobny stan
**„brak komentarza”** — odróżnia się od „brak schematu”, żeby było widać, że
akurat TO konkretnie jeszcze czeka.

## Moduł: Aktualizacja BOM o technologię obróbki

Moduł **nic nie tworzy w ClickUp — tylko czyta**. Dla każdego detalu z BOM-u sprawdza,
jaką technologię obróbki wpisano w jego zadaniu (pole „Technologia obrobka”),
sprowadza ją do jednej z 13 grup magazynowych i zapisuje **kopię BOM-u** z kolumną
„Features.Info dla magazynu”. Uwzględnia tylko pozycje BOM-u z producentem
**„Obróbka”** — pozostałe są pomijane (program podaje, ile ich było) i zostają puste
w kolumnie wynikowej.

Kreator ma sześć kroków: **Start → Plik Excel → Lokalizacja → Pole i kolumna →
Technologie → Zapis**.

1. **Plik Excel** — wskaż BOM, tak samo jak w pozostałych modułach.
2. **Lokalizacja** („Skąd czytać technologie”) — wskaż listę ClickUp z zadaniami
   rysunków. Opcjonalnie wybierz zadanie nadrzędne — wtedy program czyta tylko jego
   subtaski.
3. **Pole i kolumna** — program sam proponuje pole ClickUp „Technologia obrobka”
   oraz kolumnę BOM-u z indeksem detalu (np. „Indeks TMA”). Sprawdź i w razie potrzeby
   popraw. Zadania są dopasowywane po **indeksie rysunku, bez rewizji**
   (`TMA-007793-A` i `TMA-007793-B` to ten sam detal).
4. **Technologie** — tabela z jednym wierszem na każdy indeks rysunku. Kolumna „Stan”
   mówi, czy trzeba coś zrobić:

   | Stan | Znaczenie |
   |---|---|
   | ✓ spójna | wszystkie zadania tego indeksu mają technologię z tej samej grupy |
   | ⚠ różne grupy | zadania tego indeksu mają technologie z różnych grup — **musisz wybrać** |
   | ✗ brak zadań w CU | na liście nie ma żadnego zadania z tym indeksem |
   | ? pole puste | zadanie jest, ale technologia nie jest w nim wypełniona |

   Wiersz z ⚠ rozstrzygasz **dwuklikiem** — wybierasz grupę z listy. Wybór dotyczy
   **wszystkich wierszy BOM-u z tym indeksem**. Dopóki nie rozstrzygniesz wszystkich
   konfliktów, przycisk **Dalej** jest zablokowany. Puste pole w części zadań nie jest
   konfliktem. Tabelę można sortować kliknięciem w nagłówek kolumny (drugi klik
   odwraca kolejność) i przeszukiwać polem **Szukaj**; licznik „widocznych: X z Y”
   pokazuje, ile wierszy przeszło przez filtr.
5. **Zapis** — program zapisuje kopię `{nazwa}_Podzial_Obrobki.xlsx` **w tym samym
   folderze** co BOM. Grupa trafia do kolumny „Features.Info dla magazynu”:
   - jeśli kolumna już jest (BOM z ERP) — jej zawartość zostaje **nadpisana**,
   - jeśli jej nie ma (BOM z Onshape) — jest **dopisana na końcu** tabeli.

   Plik źródłowy **nie jest zmieniany**.
   > Kopia jest zapisywana innym narzędziem niż Excel, więc obrazy, wykresy
   > i kontrolki formularzy z BOM-u mogą w niej nie przetrwać. Oryginał zostaje bez zmian.

**Grupy technologii.** Opcji w polu „Technologia obrobka” jest kilkadziesiąt
(grubości płyt, średnice prętów…), a magazyn potrzebuje kilkunastu folderów, więc
program przypisuje opcje do grup według nazwy. **„Obróbka zewnętrzna” jest pierwszą
i najważniejszą grupą** — detale oddawane na zewnątrz.

| Grupa | Przykładowe opcje |
|---|---|
| Obróbka zewnętrzna | Obróbka zewnętrzna |
| Aluminium płyta C250 | PA … C250 |
| Aluminium – inne gatunki | PA, PAC (inne niż C250) |
| POM | POM |
| Pręty | Pręt … |
| Poliwęglan | Poliwęglan |
| Inne tworzywa i płyty | PE, PTFE, PVDF, tworzywo sztuczne, Tekstolit, HDF, Dibond, Gąbka |
| Profile, rury, kątowniki | Profil, Rura, Kątownik |
| Miedź i mosiądz | Miedź, Mosiądz |
| Obróbka CNC HAAS | opcje z „HAAS” w nazwie |
| Druk 3D | opcje z „Druk3D” w nazwie |
| Laser | opcje z „Laser” w nazwie |
| Pozostałe | Element handlowe, Produkcja, Rysunek złożeniowy oraz każda nierozpoznana opcja |

Opcja, której program nie rozpoznaje, trafia do grupy „Pozostałe” i jest oznaczona
**ostrzeżeniem** — warto wtedy zgłosić ją twórcy programu, żeby dopisał regułę.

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
w ustawieniach ⚙, zakładka **Ogólne**, sekcja „ClickUp — powiadomienia”.

**Skąd program wie, jak przypisać kolumny?**
Za pierwszym razem zgaduje po nazwach. Twoje poprawki zapamiętuje jako profil dla
tego układu kolumn — następny taki sam BOM zmapuje się sam.
