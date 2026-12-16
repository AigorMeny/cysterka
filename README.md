# Cysterka

Gra w stylu Snake: prowadzisz cysternę po drodze otoczonej zielenią i zbierasz paliwa. Z każdym zebranym paliwem cysterna dostaje kolejny zbiornik. Jeden plik HTML, bez zależności – wystarczy otworzyć `index.html` w przeglądarce.

## Paliwa

| Paliwo | Kolor     | Punkty |
|--------|-----------|--------|
| PB95   | zielony   | +1     |
| PB98   | granatowy | +2     |
| ON     | czarny    | +1     |
| ON+    | srebrny   | +3     |

## Sterowanie

- **Strzałki** lub **W / A / S / D** – zmiana kierunku
- **Spacja** lub **Enter** – start / pauza / restart
- **Telefon**: przesunięcie palcem zmienia kierunek, dotknięcie = start / pauza

## Tryby gry

Wybierasz je w trzech okienkach na dole ekranu. Każdy tryb ma osobny rekord.

- **CIENIAS** – możesz wyjechać za ścianę i wracasz z drugiej strony planszy.
- **PRO** – zjechanie z drogi na trawę kończy grę.
- **MEGA PRO** – jak PRO, a na drodze leżą opony i spaceruje jeleń. Z każdym zebranym paliwem przybywa opon.

## Zasady

W obu trybach uderzenie we własną naczepę kończy grę wybuchem i napisem BOOOM!. W trybie PRO to samo dotyczy zjechania z drogi. Im więcej punktów, tym szybciej jedzie cysterna. Rekord zapisuje się w przeglądarce.

## Uruchomienie online (GitHub Pages)

1. Repozytorium musi być publiczne.
2. Wejdź w **Settings → Pages**, wybierz **Deploy from a branch**, gałąź `main` i folder `/ (root)`, kliknij **Save**.
3. Po minucie gra będzie dostępna pod `https://TWOJ-LOGIN.github.io/NAZWA-REPO/`.

## Metalhammer

W folderze `metalhammer/` jest druga gra: **METALHAMMER — Ostatnia Lampa** (by AigorMeny), arcade'owa strzelanka run-and-gun na PC: pixel art, trzy misje z bossami, czołg do wsiadania i dźwięk. Sterowanie: strzałki, Z/A strzał, X/S skok, C/D granat. Gra jest chroniona hasłem.

Adres po włączeniu GitHub Pages: `https://aigormeny.github.io/cysterka/metalhammer/`

## Metalhammer: Mrok Katedry (izometryczna)

W folderze `metalhammer-iso/` jest wersja w rzucie izometrycznym w stylu klasycznych gier RPG akcji z lat 90: klik myszą to ruch i atak, losowe lochy, łup, poziomy postaci i trzech bossów. Adres: `https://aigormeny.github.io/cysterka/metalhammer-iso/`

## Licencja

MIT

## Metalhammer 3D (multiplayer)

W folderze `metalhammer-3d/` jest wersja 3D z kamerą z góry: wspólny loch dla wszystkich graczy online, nicki nad głowami, czat (Enter) i lista graczy. Wygląd postaci zmienia się po założeniu broni, zbroi, hełmu albo pierścienia. 10 misji w różnych krainach (las, góry, ruiny zamku, wieś, katedra, lochy), klimatyczna muzyka i lektor czytający historię (N); klawisz H pokazuje sterowanie. Pierwsza osoba w grze prowadzi świat, a gdy wyjdzie, przejmuje go ktoś inny. Połączenia idą przez darmowy publiczny serwer PeerJS. Adres: `https://aigormeny.github.io/cysterka/metalhammer-3d/`

Modele postaci i szkieletów w Metalhammer 3D: KayKit Character Pack — Adventurers i Skeletons, autor Kay Lousberg (www.kaylousberg.com), licencja CC0.
