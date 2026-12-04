# Francesco Biondani — sito personale

Sito statico (HTML + CSS, niente build) pensato per GitHub Pages.

## File
- `index.html` — tutto il contenuto (bio, news, pubblicazioni, contatti)
- `style.css` — stile (chiaro/scuro automatico)
- `cv.pdf` — da aggiungere tu
- `photo.jpg` — opzionale, vedi commento nell'`index.html` vicino a `class="avatar"`

## Da completare prima di pubblicare
Cerca `TODO` in `index.html`:
1. Ruolo (Ph.D. Student?) e bio
2. Username GitHub e LinkedIn
3. Indirizzo email nella sezione Contact
4. `cv.pdf`

## Pubblicazione su GitHub Pages
1. Su GitHub crea un repository **pubblico** chiamato esattamente `FBiondo.github.io`.
2. Carica `index.html`, `style.css` (e `cv.pdf`, `photo.jpg`) nella root:
   ```
   git init
   git add index.html style.css README.md
   git commit -m "First version of personal website"
   git branch -M main
   git remote add origin https://github.com/FBiondo/FBiondo.github.io.git
   git push -u origin main
   ```
3. Settings → Pages → Source: *Deploy from a branch*, Branch: `main` / `(root)`.
4. Dopo 1–2 minuti il sito è su `https://FBiondo.github.io`.

Dominio personale (come capogrosso.eu): Settings → Pages → Custom domain, poi aggiungi un record CNAME dal tuo provider DNS verso `FBiondo.github.io`.

## Aggiungere una pubblicazione
Copia un blocco `<li class="pub">…</li>` in cima alla lista. Aggiungi `data-selected` per farla comparire nel filtro "Selected".
