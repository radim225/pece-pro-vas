# Web kosmetického salonu Péče PRO VÁS — pravidla

Jednostránkový statický web reálné firmy. Live: <https://www.peceprovas.cz>.
Žádný build step, žádné závislosti, výstupní adresář je kořen repozitáře.
Hosting: **Cloudflare Pages** (projekt `peceprovas` na účtu peceprovas@gmail.com, napojený na GitHub). Od 14. 11. 2026 vede `www` ve Websupportu (Active24, účet mamky) CNAME na `peceprovas.pages.dev`; dřív `0ee3286100abb1d2.vercel-dns-017.com`, poznámka je přímo u záznamu. Apex `peceprovas.cz` zůstává A záznamem na Vercelu, který jen přesměruje 308 na www, a `vercel.json` proto zůstává. MX/SPF/DMARC (Active24 mail) se nemění. Push do `main` = **okamžitý deploy na živý web**.
Klientkou je Radimova mamka, která salon provozuje — její formulace mají přednost před našimi.

## Slovník — závazné

**Slovo „ošetření" se na webu nesmí objevit.** *(mamka, 2026-07-25)* Používá se **„kosmetická péče"**, ve zkrácené podobě **„péče"**.

Platí to na **celý web**, ne jen na viditelný text: nadpisy, menu, popisky karet, `alt`, `aria-label`, meta description i kotvy v URL (sekce má proto `id="kosmeticka-pece"`, ne `#osetreni`).

Nejde o hledání a nahrazení jedním výrazem — čeština to nedovolí. Řiď se smyslem věty:

| Nefunguje | Použij |
|---|---|
| „Každé ošetření volím…" → „Každá péče volím…" | „Péči volím vždy…" |
| „Každé ošetření je prožitek" | „Kosmetická péče je u nás prožitek" |
| „před ošetřením a po něm" | „před návštěvou salonu a po ní" |
| „Vyberte ošetření" + „zahrnuje kompletní **péči**" | přeformuluj druhou půlku, ať se „péče" neopakuje dvakrát v sousedních větách |

Kontrola před commitem: `grep -i "ošetř" index.html` musí být prázdné.

## Otevírací doba — nikdy nezobrazovat

Salon funguje **jen na objednání**. Otevírací doba se nesmí objevit nikde: ve viditelném textu, ve schema.org (`openingHours`, `openingHoursSpecification`) ani v Google profilu. *(Radim přes Grok bota, Notion projekt Mamky web, 2026-10-16)*

Kontrola před commitem: `grep -n -i -E "openingHours|otevírací" index.html` musí být prázdné.

## Recenze

Text recenzí z Google profilu se přebírá **doslova** (pole `RECENZE` na konci `index.html`), nic se nezkracuje ani neupravuje. **Jméno autora jen zkrácené** na křestní + iniciálu příjmení přesně podle podpisu na Googlu („Daniela F.“), nic nedomýšlet. Na žádost autora recenzi i jméno hned odstranit. Pod průměrem zůstává poznámka „Výběr z recenzí na Google. Neověřujeme, zda autoři službu využili.“ *(Radim, #11, 2026-10-16 21:34)* Do schema.org se nedává `aggregateRating`: Google hvězdičky z vlastních recenzí firmy na jejím webu nezobrazuje.

Pole needituj ručně, plní ho `scripts/recenze_sync.py` (konfigurace `scripts/recenze.json`, zdroj `maps-public` jen pro test, cílově `gbp-api`). GitHub Action `Recenze sync` ho jednou týdně spustí a při změně otevře PR `recenze/auto`. Merge dělá člověk. Lokálně na macOS s Pythonem z python.org: `SSL_CERT_FILE=/etc/ssl/cert.pem python3 scripts/recenze_sync.py --check`. `scripts/` a `.github/` jsou ve `.vercelignore`, na web nejdou.

## Popisky produktů a ošetřujících úkonů

**Piš jen to, co je doložitelné** — text na obalu produktu nebo už existující text webu. Nic nedomýšlej, nedopočítávej texturu ani účinky z fotky. Dřívější návrh obsahoval smyšlený claim („posilují přirozenou obranu pleti"), faktickou chybu („tělové mléko", ačkoli na tubě stojí jen `BODY`) a claim přiřčený produktům, na kterých natištěný není. U kosmetiky na webu reálné firmy je to kategorie chyb, která se nesmí dostat ven.

**Cizí reklamní banner potřebuje rámec.** `product.JPG` a `tonikum_bruno.JPEG` jsou hotové reklamy Bruno Vassari s vysázenou grafikou a neklikatelnými tlačítky. Salon **nic neprodává online** — každé CTA vede na `tel:` nebo `wa.me`. Banner musí sedět v sekci, která ho vysvětlí a nabídne funkční akci (telefon), jinak slibuje něco, co web neumí.

## Technické pasti

- **Přípony `.JPG`/`.JPEG` velkými písmeny** (`main.JPG`, `product.JPG`, `bruno_katalog.JPEG`, `tonikum_bruno.JPEG`). Cloudflare Pages i Vercel běží na case-sensitive filesystemu — `main.jpg` vrátí 404. Nepřejmenovávej bez úpravy `index.html`.
- **Push velkých binárek přes HTTP padá** na `send-pack: unexpected disconnect`. Prochází s `git -c http.postBuffer=524288000 push origin main`. **Vždy ověř, že push dosedl:** `git rev-list --left-right --count origin/main...HEAD` musí dát `0 0` (git umí zavádějícně hlásit „Everything up-to-date").
- **Rám fotky se přizpůsobuje fotce, ne naopak.** Poměry stran v CSS odpovídají nativním rozměrům, aby `object-fit: cover` neuřízl vysázený text na bannerech ani polovinu srovnávacího snímku před/po.
- **Cloudflare Web Analytics** (místo Vercel Web Analytics). Inline skript před `</body>` vloží beacon `https://static.cloudflareinsights.com/beacon.min.js` jen když v `localStorage` není příznak `peceprovas-nesledovat`. `?nesledovat` příznak uloží dřív, než se beacon vloží; `?sledovat` ho smaže. Když `localStorage` nejde použít, stránka musí dál fungovat. Inline skript nemazat a nevracet nepodmíněný `<script src>`, jinak se opt-out obejde a měření tiše umře. Navíc `functions/_middleware.js` při `?nesledovat` nastaví cookie `peceprovas-nesledovat=1` ze serveru (400 dní, s každou návštěvou se prodlouží; `?sledovat` ji smaže) — Safari localStorage po 7 dnech bez návštěvy maže, serverovou cookie ne. Inline skript čte i cookie, proto nesmí být HttpOnly.
- **Počítadlo pro mamčinu aplikaci:** stejný inline skript (až po opt-outu) posílá `navsteva` a kliky na `tel:` / `https://wa.me/` na `/api/udalost` (`functions/api/udalost.js`). Ta přes RPC `web_hit` přičte 1 do `web_events` v Supabase (projekt `ffyjubuvdeywlhjzckdv`, migrace v repu `cosmetic_dashboard`). Ukládá se jen den, typ, doména odkazu a mobil/počítač, bez cookie a IP. Čte se v appce kosmetika-trzby, záložka „🌐 Web“. Nové kontaktní tlačítko musí mít `href` začínající `tel:` nebo `https://wa.me/`, jinak se jeho kliky nezapočítají.
- **`_redirects` neumí přesměrování podle hostitele.** `kosmetikamamka.vercel.app` → `https://www.peceprovas.cz/` zůstává ve `vercel.json`. `/soukromi` servíruje Pages ze `soukromi.html` samo; `404.html` v kořeni je stránka pro neznámé cesty se stavem 404.

## Jak ověřovat změny

Lokálně `python3 -m http.server 8899 --bind 127.0.0.1`, pak v prohlížeči přes `<iframe>` s pevnou šířkou (screenshot celého okna je moc široký a ořezává). Standardní sada:

- responzivní sweep na **320 / 360 / 390 / 430 / 600 / 768 / 861 / 1000 / 1024 / 1440 px** — horizontální scroll, kolize v hlavičce, poměry fotek
- žádná rozbitá fotka (`img.complete && img.naturalWidth > 0`) — pozor, `loading="lazy"` fotky mimo viewport hlásí `false` legitimně
- žádná mrtvá kotva (`href="#…"` bez odpovídajícího `id`)
- `html { scroll-behavior: smooth }` znamená, že `scrollTo()` animuje — při měření používej `behavior:'instant'`

Skutečné breakpointy: **1000 px** (desktop nav ↔ hamburger + plovoucí lišta), **430 px** (skrytí tagu „KOSMETIKA"), **360 px** (zmenšení wordmarku vedle tlačítka Zavolat).

## Wiki

Po každém smysluplném kusu práce aktualizuj `Radim OS/Wiki/pages/projects/Kosmetika Péče PRO VÁS.md`, `Wiki/index.md` a připiš do `Wiki/log.md` — postup ve `Radim OS/Wiki/CLAUDE.md`.
