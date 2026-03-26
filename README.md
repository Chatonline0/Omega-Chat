# Online chat (Node.js + Socket.IO)

Ta prosta aplikacja łączy serwer Node.js z klientem Socket.IO i pozwala prowadzić czat w czasie rzeczywistym. Serwer służy statyczne pliki z katalogu `public` oraz wystawia endpoint `/socket.io`, więc można go uruchomić lokalnie, wdrożyć na dowolnej platformie obsługującej Node.js 24 lub zamienić na usługę typu Render / Fly / Railway.

## Funkcje

- responsywny interfejs oparty na `html` + `CSS` z auto-scroll tylko w oknie wiadomości,
- tryb *właściciela* (hasło `Mateusz2701_MatixF2`) nadaje nick `MatixF2`, ukrywa edycję nicku i pokazuje ban/mute + usuwajką przy każdej wiadomości,
- rozbudowany panel restrykcji umożliwia podejrzenie i cofnięcie banów/wyciszeń bez promptów,
- system serwera przechowuje historię wiadomości (do ~200), a restrykcje mają daty wygaśnięcia i emitują powiadomienia systemowe.

## Uruchamianie lokalnie (Node.js 24+)

1. Zainstaluj zależności:

   ```bash
   npm install
   ```

2. Uruchom serwer:

   ```bash
   npm start
   ```

   Domyślnie serwer nasłuchuje na porcie `3000`. Jeśli chcesz użyć innego portu, ustaw zmienną `PORT`, np. `PORT=4000 npm start`.

3. Odwiedź `http://localhost:3000` w przeglądarce; klienci łączą się przez Socket.IO i otrzymują automatycznie historię wiadomości oraz aktualne restrykcje.

## Tryb właściciela

Kliknij prawy górny przycisk **Aktywuj administratora** i wpisz hasło `Mateusz2701_MatixF2`. Po poprawnym loginie:

- nick zostaje ustawiony na `MatixF2` i blokuje się edycja pola nicku,
- na każdej wiadomości pojawiają się przyciski `Usuń`, `Zbanuj`, `Wycisz`,
- pojawia się baner z przyciskami otwierającymi panel z aktualnymi banami i wyciszeniami.

W panelu restrykcji możesz:

- szybko podejrzeć listę zbanowanych/wyciszonych,
- cofnąć restrykcję jednym kliknięciem,
- zobaczyć czas pozostały do wygaśnięcia (jeśli jest ustawiony).

## Wdrażanie (GitHub / Netlify / inne)

- **GitHub Pages / Netlify (statycznie)** – nie obsługują serwera Socket.IO, więc frontend bez serwera nie będzie działał. Możesz użyć statycznej wersji tylko do podglądu (bez live chat).
- **GitHub + dedykowane środowisko Node 24** – możesz odpalić tę aplikację przez Render, Fly, Railway lub własny VPS. Trzymając repo na GitHubie, dodaj workflow, który instaluje Node.js 24 (np. `actions/setup-node@v4` z `node-version: "24"`), uruchamia `npm install` oraz `npm start` na potrzebnym serwerze.
- **Netlify Functions / Vercel Serverless** – potrzebne dodatkowe funkcje do obsługi Socket.IO; w tej wersji preferujemy klasyczny serwer Node (nie Netlify Functions).

## Wsparcie CI (Node 24)

Dodano pole `engines.node` w `package.json`, aby komunikować wymaganie Node.js 24. Na GitHub Actions użyj `actions/setup-node@v4` z `node-version: "24"` – dzięki temu nie pojawiają się ostrzeżenia o deprecjacji Node.js 20.

## Bezpieczeństwo

- Hasło administratora jest osadzone w kodzie frontendu – to demo. W razie potrzeby przenieś je do bezpiecznego źródła (np. `.env` z serwera).
- Bany i wyciszenia sprawdzane są po stronie serwera w `server.js`, więc łatwo dodać przechowywanie w bazie danych jeśli będziesz chciał zachować je między restartami.

## Co dalej?

1. Jeśli chcesz wdrożyć na produkcję, rozważ uruchomienie backendu na platformie obsługującej WebSockety (Render, Fly, Railway).
2. Możesz dodać autoryzację administratora (np. logowanie lub klucz w nagłówku).
3. Rozdziel frontend na komponenty, jeśli chcesz osadzić czat jako widget.
