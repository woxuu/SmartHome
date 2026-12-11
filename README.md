# Super Projekt – SmartHome AI (wersja przeglądarkowa)

Wersja demonstracyjna na GitHub Pages opracowana na podstawie programu `SmartHome_Poprawiony.zip` i poprawki `Poprawka_zakladki_Animacje.zip` z 3.12.2026.

## Uruchomienie

Rozpakuj całe archiwum, zachowując katalog `assets`. Otwórz `index.html` w przeglądarce. Nie trzeba instalować Pythona, PyTorch, Node.js ani dodatkowych bibliotek. Jeżeli przeglądarka blokuje pliki lokalne, uruchom prosty serwer HTTP w tym katalogu (np. rozszerzeniem Live Server w VS Code) lub opublikuj stronę w GitHub Pages.

## Publikacja na GitHub Pages

1. Rozpakuj archiwum. W głównym katalogu repozytorium umieść `index.html`, `style.css`, `script.js`, `simulation.js`, `assets/` i `.nojekyll`. Nie wgrywaj jedynie ZIP-a.
2. Możesz użyć GitHub Desktop (sklonuj repozytorium, skopiuj pliki, Commit to main, Push origin). W przeglądarce GitHub duży katalog zasobów trzeba czasem przesyłać partiami.
3. W Settings → Pages pozostaw istniejącą konfigurację publikacji. Jeżeli strona ma być publikowana z głównego katalogu: Deploy from a branch → main → /(root).
4. Gdy publikacja się zakończy, otwórz dotychczasowy adres strony. Jeżeli kod QR prowadzi właśnie tam, nie trzeba go zmieniać.

## Struktura

```
index.html             # szkielet interfejsu
style.css              # styl Pygame, układ 1440 × 900 i układ mobilny
script.js              # interfejs, animacje, wykresy, eksport
simulation.js          # model fizyczny i sterowniki, obliczanie decyzji AI
assets/
  config.js            # parametry modelu, katalog grafik i filmów
  scenarios.js         # scenariusze referencyjne wygenerowane w Pythonie
  ai/
    rainbow.js         # wyeksportowane wagi Rainbow DQN
    snn.js             # wyeksportowane wagi SNN
  new_visuals/         # oryginalne grafiki i warstwy PNG
    atlases/           # bezstratnie złożone klatki animacji (mniej plików)
  videos/              # oryginalne 99 archiwalnych klipów
  videos_extra/        # dodatkowe zasoby oryginału
```

## Tryby

- Dom: wybór pomieszczenia, sterowanie w MANUAL, start/pauza, krok, reset, tempo x0.5–x64, szybki tydzień, pełny rzut.
- Animacje: niezależny podgląd PNG i biblioteka MP4, zmiana pory dnia i stanów urządzeń.
- Harmonogram, Statystyki, Historia zdarzeń, Dane i skoroszyt (eksport CSV), Modele AI i Ustawienia.
- Ustawienia pozwalają wybrać MANUAL, AUTO (reguły), LOSOWY (test), RAINBOW DQN i SNN. Zmiany kontrolera i profilu oceny wymagają rozpoczęcia nowego eksperymentu.
- Oryginalna nagroda v4 jest domyślna. Opcjonalny profil „Trudniejsza ocena (demo)” zwiększa koszt poboru energii i karę za komfort poniżej 92%. Nie zmienia wytrenowanych wag i nie jest wynikiem treningu w tym profilu.

## Zgodność i ograniczenia

- Grafiki, położenie warstw, mapa pomieszczeń, logika termiczna, harmonogram, 29 akcji i wektor 58 obserwacji pochodzą z oryginalnych plików. Czcionka i ikony są odpowiednikami przeglądarkowymi. Na telefonie panele układają się pionowo.
- Oba modele AI wykonują inferencję na rzeczywistych wagach bazowych `models/bazowe/*_najlepszy.pt` z archiwum: Rainbow 470 i SNN 4320 ukończonych epizodów według metadanych checkpointów. Nie są to aktualne wagi szkolnych stanowisk. Nie ma treningu z aktualizacją wag w przeglądarce; do tego służy Python.
- Przeglądarkowa wersja nie łączy się z fizyczną makietą ani z SQLite. Eksperymenty są przechowywane w pamięci bieżącej sesji i można je wyeksportować do CSV. Nie odtwarza zewnętrznego programu ekranów bocznych przez sieć LAN.
- Wyniki sprawdzenia portu: dla seeda 123, scenariusza losowego, profilu v4 i tych samych modeli, po 672 krokach wartości poboru energii z sieci dla AUTO, Rainbow i SNN są zgodne z Pythonem do sześciu miejsc po przecinku. Różnice nagrody wynoszą poniżej 0,001 (zaokrąglenia JS/Python). Nie jest to dowód zgodności każdego możliwego scenariusza.
- Interfejs przetestowany na 1440 × 900 i 390 × 844 przez test przeglądarkowy z lokalnie osadzonymi zasobami. Publikacja GitHub Pages nie została wykonana.

Uwaga: publikuj tylko zasoby i wagi, do których zespół ma prawo. Wszystkie pliki tej wersji znajdują się w archiwum; brak zewnętrznych CDN i wymaganych usług.
