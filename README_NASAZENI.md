# Web „Slané ořechové dipy“ – nasazení a správa

Finální statický web v1.0 (7. 7. 2026). Bez závislostí, bez buildu – stačí nahrát soubory.

## Obsah složky

| Soubor | Účel |
|---|---|
| index.html | hlavní stránka (hero, dipy, párování, trojbalení, výroba, B2B formulář, FAQ) |
| styles.css, script.js | vzhled a chování (mobilní menu, animace) |
| zasady-ochrany-osobnich-udaju.html | GDPR zásady (NÁVRH – doplnit adresu a IČO!) |
| dekujeme.html | potvrzení po odeslání formuláře |
| 404.html | chybová stránka (GitHub Pages ji použije automaticky) |
| robots.txt, sitemap.xml, .nojekyll | SEO a technické soubory |
| assets/ | optimalizované obrázky (webp), logo, favicony, OG obrázek |

## Nasazení na GitHub Pages (nejrychlejší)

1. Vytvořit repozitář (např. `slane-dipy`), nahrát VŠECHNY soubory této složky do kořene (včetně skrytého `.nojekyll`).
2. Repozitář → Settings → Pages → Source: „Deploy from a branch“, branch `main`, folder `/ (root)` → Save.
3. Web poběží na `https://<uzivatel>.github.io/slane-dipy/`.
4. Vlastní doména: Settings → Pages → Custom domain → `www.bozskeorisky.cz` (nebo subdoména `dipy.bozskeorisky.cz`); u registrátora domény nastavit CNAME záznam na `<uzivatel>.github.io` a zapnout „Enforce HTTPS“.

## Nasazení na hosting s doménou

Nahrát obsah složky přes FTP/SFTP do adresáře webu (např. `/slane-orechove-dipy/`). Nic dalšího není potřeba – web je čistě statický.

## ⚠ Před ostrým spuštěním zkontrolovat

1. **Formulář:** používá službu FormSubmit (bez registrace). Po nasazení odeslat PRVNÍ testovací poptávku – na info@bozskeorisky.cz přijde aktivační e-mail FormSubmit, který je nutné potvrdit. Teprve pak chodí poptávky. Alternativa: Formspree (vyžaduje účet) – vyměnit `action` formuláře.
2. **GDPR stránka:** doplnit adresu sídla a IČO (označeno [doplnit]), ideálně nechat zkontrolovat.
3. **URL:** pokud web nepoběží na `https://www.bozskeorisky.cz/slane-orechove-dipy/`, upravit v `index.html` canonical, og:url, og:image a twitter:image + v `robots.txt` a `sitemap.xml` adresu sitemap/loc.
4. **Instagram odkaz:** v JSON-LD (`sameAs`) ověřit skutečnou adresu profilu.
5. Po spuštění: ověřit sdílení ve Facebook Sharing Debuggeru a odeslat sitemap do Google Search Console.

## Pravidla obsahu (závazná z master briefu)

- ŽÁDNÉ ceny na webu, dokud není schválena kalkulace (D-014/D-015). Nyní všude „cena bude potvrzena po pilotní kalkulaci“.
- Žádné zdravotní/výživové claimy (bez cukru, vegan, zdravé…) – každá úprava textu přes CLAIMY_A_KONTROLA.
- Lifestylové fotografie jsou AI vizualizace – v patičce je uvedeno „ilustrační“; produktové packshoty jsou reálné. Doporučení: postupně nahrazovat lifestyle snímky reálnými fotkami z pilotu.
- Sekci „Kde koupíte“ přidat až po rozběhnutí pilotních prodejen (se souhlasem prodejen).

## Stav schválení

Web je NÁVRH K POTVRZENÍ (D-022). Před ostrým spuštěním potvrdit texty majitelem a zapsat do DECISION_LOG.
