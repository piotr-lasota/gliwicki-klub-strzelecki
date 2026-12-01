# Gliwicki Klub Strzelecki — strona www

Statyczna strona klubu (HTML/CSS/JS) hostowana w Azure Static Web Apps.

## Struktura

```
public/
├── index.html          # strona główna
├── style.css
├── fonts.css           # lokalne definicje @font-face
├── fonts/              # Barlow Condensed i Manrope (woff2) + licencje OFL
├── assets/             # logo i zdjęcie poglądowe
├── 404.html            # strona błędu
├── staticwebapp.config.json  # konfiguracja hostingu Azure
└── metryczka/          # aplikacja do wypełniania metryczek PDF
    └── data/
        ├── kluby.json   # lista klubów do wyszukiwarki
        └── zawody.json  # lista zawodów do wyboru daty
```

## Fonty

Barlow Condensed i Manrope są hostowane lokalnie w `public/fonts/` (format
woff2, pełny zestaw znaków łącznie z polskimi). Nie ma już zależności od
Google Fonts. Obie rodziny objęte są licencją SIL OFL 1.1 — pliki licencji
znajdują się w `public/fonts/` i muszą pozostać w repozytorium przy
dystrybucji fontów. Definicje `@font-face` są w `public/fonts.css`.

## Aplikacja metryczki

Dostępna pod `/metryczka/`. Dane zawodnika i zawodów wpisuje się raz,
a checkboxami wybiera od 1 do 4 konkurencji: BIG PISTOL (BP),
LITTLE PISTOL (LP), SMALL RIFLE (SR) i SHOTGUN (SG).

Do wygenerowania PDF lub wydruku wymagane są pola **Imię**, **Nazwisko**,
**Klub**, **Rok urodzenia**, **Data zawodów** oraz co najmniej jedna
konkurencja. Przyciski pozostają nieaktywne, dopóki formularz nie jest
kompletny. Po najechaniu na nieaktywny przycisk pojawia się podpowiedź
z informacją, czego brakuje.

- Podgląd metryczek to czysty HTML/CSS w układzie oryginalnego formularza
  (bez grafiki w tle) — dwie metryczki na stronę A4.
- Pole **Klub** jest wyszukiwarką klubów z listy
  `public/metryczka/data/kluby.json` (po nazwie skróconej i pełnej).
  Po wybraniu klubu pole **Siedziba klubu** uzupełnia się automatycznie
  adresem z listy.
- Pole **Zawody** (na górze formularza) pozwala wybrać zawody z
  `public/metryczka/data/zawody.json` i uzupełnić nimi **Datę zawodów**.
  Kliknięcie pola zawsze otwiera pełną listę, posortowaną od najnowszych.
  Wybrać można zawody przyszłe oraz te sprzed nie więcej niż 14 dni.
  Starsze pozycje są widoczne, ale przekreślone i nieaktywne.
- **Pobierz** generuje wektorowy PDF A4 o tym samym układzie co podgląd
  (bez skanu formularza i grafiki tła), po dwie metryczki na stronie A4.
  Drukować: A4, pionowo, 1 strona na arkusz, jednostronnie.
- **Drukuj** drukuje podgląd HTML (2 metryczki na A4).
- Data zawodów jest uzupełniana miejscowością Gliwice
  (np. „Gliwice, 2026.11.27”).
- Imię i nazwisko na metryczce są drukowane wielkimi literami — w formularzu
  można je wpisać dowolną wielkością liter.
- Wyniki, stanowisko, zmiana i podpisy pozostają puste do uzupełnienia
  na zawodach.

Dane nie są nigdzie zapisywane — po zamknięciu strony trzeba je wpisać
ponownie. Wypełnienie metryczki nie jest zgłoszeniem na zawody.

## Wdrożenie

Publikacja odbywa się z brancha `main`: push na `main` uruchamia GitHub
Actions i wdraża zawartość katalogu `public/` do Azure Static Web Apps.
Konfiguracja hostingu znajduje się w `public/staticwebapp.config.json`
(katalog `app_location` z workflow — Azure szuka pliku konfiguracji
właśnie tam).

## Pull requesty

Zmiany zbieramy na branchu `staging`, a `main` służy wyłącznie do
publikacji. Oba branche są chronione — zmiany wchodzą tylko przez pull
requesty, a `main` może scalać wyłącznie maintainer. Force push do `main`
może wykonać tylko właściciel repozytorium; inni, w tym administratorzy,
są zablokowani.

1. Zforkuj repozytorium i utwórz branch w swoim forku.
2. Wyślij pull request **do brancha `staging`**. Pull requesty do `main`
   są zarezerwowane dla maintainera.
3. Pull request z brancha w tym repozytorium uruchamia GitHub Actions
   i tworzy podgląd strony dla tego PR-a. Po zamknięciu PR-a workflow
   usuwa środowisko podglądowe.
4. Pull request z forka **nie uruchamia pipeline'u** — forki nie mają
   dostępu do sekretów repozytorium. Aby zobaczyć zmiany z forka na żywo,
   maintainer przenosi je na branch w tym repozytorium. Dzięki temu
   podglądy nie powstają automatycznie dla każdego zgłoszenia i nie
   zużywają zasobów Azure przez boty.
5. Maintainer scala `staging` do `main` ręcznie, partiami, gdy uzbiera
   gotowe zmiany. Dopiero ten merge uruchamia wdrożenie produkcyjne.

Pull request wysyła mail do mnie więc zauważę :-)

## Rozwój

Strona nie wymaga Node.js ani procesu budowania. Do lokalnego podglądu
wystarczy dowolny serwer HTTP uruchomiony w katalogu `public/`, np.:

```bash
python3 -m http.server 8000 --directory public
```
