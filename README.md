# Sylwia buduje z AI — strona internetowa

Strona z usługami: strony widoczne w Google i ChatGPT, agenci AI, systemy CRM, generator karuzel na social media, osobisty asystent AI i sekretarka głosowa AI.

- `index.html` — wersja polska (strona główna)
- `en/index.html` — wersja angielska
- `dziekuje.html`, `en/dziekuje.html` — strona „Dziękuję” po wysłaniu formularza
- `assets/` — zdjęcie i ikona strony
- `llms.txt` — opis firmy dla asystentów AI (ChatGPT, Claude, Perplexity)
- `robots.txt`, `sitemap.xml` — dla Google
- `.nojekyll` — mówi GitHub Pages, żeby nie przerabiał plików

## Jak wrzucić stronę na GitHub Pages

1. Zaloguj się na github.com i kliknij **New repository**.
2. Nazwa repozytorium: `sylwia-buduje-z-ai`, ustaw **Public**, kliknij **Create repository**.
3. Kliknij **uploading an existing file** i przeciągnij **całą zawartość** tego folderu (pliki i foldery `en`, `assets`). Kliknij **Commit changes**.
   - Plik `.nojekyll` jest ukryty: jeśli go nie widzisz, strona i tak zadziała.
4. Wejdź w **Settings → Pages**. W „Source” wybierz **Deploy from a branch**, branch **main**, folder **/ (root)**, kliknij **Save**.
5. Po 1–2 minutach strona będzie pod adresem:
   `https://skrysiak726-png.github.io/sylwia-buduje-z-ai/`

## Ważne po pierwszym uruchomieniu

- **Adres strony:** https://skrysiak726-png.github.io/sylwia-buduje-z-ai/ — przy zmianie na własną domenę trzeba go podmienić w plikach `index.html`, `en/index.html`, `sitemap.xml`, `robots.txt`, `llms.txt`.
- **Formularz kontaktowy** wysyła wiadomości na skrysiak726@gmail.com przez darmową usługę FormSubmit. Przy **pierwszym** wysłaniu formularza przyjdzie email z prośbą o aktywację: kliknij link w tym mailu, potem wiadomości będą przychodzić normalnie.
- **Google:** dodaj stronę w Google Search Console (search.google.com/search-console) i zgłoś plik `sitemap.xml`, żeby Google szybciej ją zaindeksował.
- **Własna domena** (np. sylwiabudujezai.pl): w **Settings → Pages → Custom domain** wpisz domenę i ustaw rekordy DNS u swojego dostawcy domeny.

## Do uzupełnienia później

- Realizacje: nazwy, opisy, zrzuty ekranu i linki do projektów (sekcja „Realizacje”).
- Przykładowa cena `[CENA]` w rozmowie z sekretarką AI.
