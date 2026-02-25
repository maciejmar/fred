# FRED: Pyramid Escape

Prosta gra przeglądarkowa (HTML + Canvas + JS), bez bundlera i bez Node.js.

## Uruchomienie lokalne

1. Przejdź do katalogu projektu.
2. Uruchom lokalny serwer HTTP, np.:

```powershell
py -m http.server 8084
```

3. Otwórz: `http://localhost:8084`

## Struktura projektu

- `index.html` - główny plik aplikacji (UI + logika gry).
- `assets/images/` - grafiki sprite'ów i elementów gry.
- `config/nginx/` - przykładowe konfiguracje Nginx.
- `.gitignore` - reguły ignorowania plików.

## Uwagi

- Do poprawnego działania używaj serwera HTTP (nie `file:///...`).
- Domyślny port używany w projekcie: `8084`.
