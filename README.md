# CharityVegas – návod

Vánoční charitativní kasino o body. Soubory:

| Soubor | K čemu |
|---|---|
| `index.html` | Kasino pro hráče (7 her) |
| `admin.html` | Admin panel (mobil first) |
| `firestore.rules` | Bezpečnostní pravidla do Firebase |

## Demo režim (bez Firebase)
Dokud v `index.html` **i** `admin.html` nevyplníš `FIREBASE_CONFIG`, stránka běží v **demo režimu**: vše se ukládá jen v prohlížeči, máš testovací hráče a můžeš si proklikat kasino i admin. Demo jde vynutit i s vyplněnou konfigurací přidáním `?demo` do adresy (např. `.../index.html?demo`). V adminu je tlačítko na reset demo dat (záložka Hry & RTP úplně dole).

## Nasazení (cca 10 minut)
1. **Firebase projekt** – console.firebase.google.com → Přidat projekt (např. `charityvegas`), Analytics nepotřebuješ.
2. **Web app** – ikona `</>` → zaregistruj aplikaci → zkopíruj objekt `firebaseConfig`.
3. **Vlož config** – v `index.html` i `admin.html` najdi `const FIREBASE_CONFIG = {` a vyplň hodnoty (stejné v obou souborech).
4. **Přihlášení** – Authentication → Sign-in method → **Google** → Zapnout.
   Authentication → Settings → **Authorized domains** → přidej `lakisekk.github.io`.
5. **Databáze** – Firestore Database → Create database → production mode → region `eur3` (Evropa).
6. **Pravidla** – Firestore → Rules → vlož celý obsah `firestore.rules` → Publish.
7. **GitHub Pages** – nový repozitář `charityvegas`, nahraj `index.html` a `admin.html` → Settings → Pages → branch `main` → web poběží na `https://lakisekk.github.io/charityvegas/`.
8. **První přihlášení** – otevři kasino a přihlas se jako `cipror9@gmail.com`. Tím se založí nastavení her a ty se staneš hlavním adminem. Admin panel: `.../charityvegas/admin.html` (na iPhonu Sdílet → Přidat na plochu).

## Role
- **Hlavní admin** (`cipror9@gmail.com`, napevno v kódu i v pravidlech): vše – body, RTP, max. sázky/výplaty, zap/vyp her, jmenování pomocníků, blokace účtů.
- **Pomocník**: jen připisuje/odebírá body a vidí přehled. Jmenuješ ho v adminu (záložka Tým nebo v detailu hráče). Musí se předtím aspoň jednou přihlásit do kasina.
- **Hráč**: začíná vždy s 0 body.

## RTP a limity (u každé hry zvlášť)
- **RTP** bez limitu, i nad 100 %. Hra podle něj přepočítá výplaty – ověřeno simulací (80/95/120 % sedí na desetinu procenta). Výjimka: u blackjacku RTP platí pro hráče, kteří hrají optimálně, takže běžní hráči reálně dostanou o něco méně.
- **Max. sázka** – limit na jedno kolo / otočku (0 = bez limitu).
- **Max. výplata** – strop výhry za jedno kolo (0 = bez limitu). V Santově letu se při dosažení stropu automaticky vybírá.
- **Hlavní vypínač kasina** a vypínač každé hry. Změny se hráčům projeví okamžitě.
- V Přehledu vidíš body v oběhu, vsazeno, vyplaceno a skutečné RTP.

## Bezpečnost – na co pamatovat
Hry běží v prohlížeči hráče (bez placeného backendu). Pravidla Firestore proto hlídají, že hráč smí měnit jen svoje body, jen když je hra zapnutá, a jen o maximálně *max. sázku* dolů a *max. výplatu* nahoru za jeden zápis. **Proto je max. výplata ve výchozím stavu 2 000 bodů – nedávej ji na 0 (bez limitu), pokud to není nutné.** – zdatný podvodník s vývojářskými nástroji by si jinak teoreticky mohl připsat libovolnou „výhru“. S nastaveným stropem je škoda omezená a v Přehledu ho uvidíš v živém výpisu her.
