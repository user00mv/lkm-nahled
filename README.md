# LKM – Servis pro váš domov

Web Lukáše Křivského (malířské a natěračské práce, dekorativní stěrky, drobné opravy).
Statická stránka bez buildu, připravená pro GitHub Pages: obsah repozitáře = obsah webu.

## Nasazení na GitHub Pages

1. Na GitHubu vytvořte nový repozitář, např. `lkm-web`, a nastavte ho jako **Public**
   (na bezplatném účtu Pages funguje jen pro veřejné repozitáře).
2. Nahrajte do něj celý obsah této složky tak, aby `index.html` byl v kořeni repozitáře.
   - přes web: *Add file → Upload files*, přetáhněte všechny soubory a složky, *Commit changes*
   - nebo přes git:
     ```bash
     git init
     git add .
     git commit -m "Web LKM"
     git branch -M main
     git remote add origin https://github.com/UZIVATEL/lkm-web.git
     git push -u origin main
     ```
3. V repozitáři otevřete *Settings → Pages*. V části *Build and deployment* zvolte
   *Source: Deploy from a branch*, větev `main`, složku `/ (root)` a dejte *Save*.
4. Za minutu nebo dvě web poběží na `https://UZIVATEL.github.io/lkm-web/`.

Všechny cesty v `index.html` jsou relativní, takže web funguje i v podsložce repozitáře.
Soubor `.nojekyll` vypíná zpracování Jekyllem (web ho nepotřebuje).

## Vlastní doména (např. www.lkm-servis.cz)

1. *Settings → Pages → Custom domain*: zadejte doménu a uložte. GitHub sám vytvoří soubor `CNAME`.
2. U registrátora domény nastavte DNS:
   - `www` → záznam **CNAME** na `UZIVATEL.github.io`
   - kořenová doména (bez www) → čtyři záznamy **A**:
     `185.199.108.153`, `185.199.109.153`, `185.199.110.153`, `185.199.111.153`
3. Až se DNS projeví (může to trvat až 24 hodin), zapněte *Enforce HTTPS*.

## Úpravy

Všechno je v `index.html` (HTML, CSS i JS v jednom souboru). Nastavení je úplně dole v bloku `CONFIG`:

- `formEndpoint` – GitHub Pages neumí zpracovat formulář. Když necháte prázdné, formulář po vyplnění
  nabídne odeslání přes WhatsApp nebo e-mail. Pro odesílání přímo z webu založte formulář
  ve službě jako Formspree nebo Web3Forms a jeho URL vložte sem.
- `PROJECTS` – hotové zakázky v sekci „Realizace“. Fotky jsou v `img/realizace/`
  (`pX-NN.webp` velké do prohlížeče, `pX-cover.webp` náhled na kartě). Nová zakázka = nový záznam:
  id, kategorie (`byt`, `bd`, `nat`, `firma`), název, popis a seznam fotek.

## Soubory

- `index.html` – celý web
- `img/logo/` – logo (hlavička, tmavá a světlá verze)
- `img/realizace/` – fotky zakázek (WebP)
- `favicon.svg`, `favicon-32.png`, `apple-touch-icon.png` – ikony webu
- `mascot.webp`, `lukas-avatar.webp` – maskot z plakátu
- `fonts/` – písma Barlow a Barlow Condensed (licence OFL), hostovaná lokálně, bez Google Fonts

## Ještě doplnit

- Kde pan Křivský působí (město, okres): pomůže zákazníkům i vyhledávání v okolí.
- Sídlo podnikání do patičky: podnikatel musí mít na webu jméno, IČO a sídlo.
