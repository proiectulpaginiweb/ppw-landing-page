# PPW — optimizări SEO și indexarea în Google

Data documentului: **13 noiembrie 2026**  
Ultima actualizare: **25 noiembrie 2026** (vezi [secțiunea 8](#8-actualizare-25-noiembrie-2026))  
Site canonic: **[www.proiectulpaginiweb.ro](https://www.proiectulpaginiweb.ro/)**

Acest document descrie modificările realizate, verificările efectuate și pașii rămași pentru publicare și monitorizare. Este documentație a proiectului, nu o pagină destinată rezultatelor Google; nu este inclus în sitemap și nu trebuie adăugat în pachetul public al site-ului.

## 1. Starea implementării

| Componentă | Stare la redactare |
| --- | --- |
| Optimizările HTML, CSS, imaginile și generatoarele | Implementate și verificate local; modificările nu au fost publicate în această intervenție |
| Redirecționarea HTTP → HTTPS în Cloudflare | Activată și verificată public |
| Antetele canonical pentru copiile Markdown | Regula Cloudflare este activă pentru cele șapte căi configurate |
| `noindex` pentru fișierele auxiliare | Activ în Cloudflare pentru trei căi exacte |
| Verificarea SEO automată și build-ul | Trec pentru toate cele șapte pagini HTML |
| Verificarea mobilă | Cele șapte pagini verificate la 390 px, fără depășire orizontală |
| Google Search Console și Rich Results Test | Nu au fost folosite pentru validarea noii versiuni în această intervenție |
| Core Web Vitals din trafic real | Nu au fost măsurate |

Tabelul descrie starea de la auditul din 13 noiembrie. Starea locală și publică din 25 noiembrie este în [secțiunea 8](#8-actualizare-25-noiembrie-2026).

La auditul public din 13 noiembrie, înaintea publicării modificărilor locale, `/echipa/` răspundea cu **404**, iar sitemap-ul public nu includea pagina. Existența fișierelor în repository sau funcționarea lor pe localhost nu le face accesibile Google pe domeniul public.

## 2. Ce am modificat în site

### Metadate și URL-uri coerente

Am actualizat titlurile și descrierile pentru a explica mai clar serviciile și subiectele paginilor. Titlurile și descrierile sunt distincte, iar fiecare pagină are o singură adresă canonical, pe HTTPS și cu `www`.

Generatorul `scripts/seo.py`, apelat de `scripts/build_discovery.py`, uniformizează:

- canonicalele, directivele de indexare și metadatele Open Graph/Twitter;
- legăturile către variantele Markdown și sitemap;
- încărcarea fonturilor și versiunile CSS/JavaScript bazate pe conținut;
- datele structurate, pornind de la conținutul paginilor.

Open Graph și Twitter ajută previzualizările la distribuire; nu înlocuiesc semnalele de indexare Google. Titlurile și descrierile propuse pot fi afișate diferit de Google. [Ghid Google pentru titluri](https://developers.google.com/search/docs/appearance/title-link), [ghid pentru descrieri](https://developers.google.com/search/docs/appearance/snippet).

### Date structurate și informații editoriale

| Pagină | Date structurate |
| --- | --- |
| Pagina principală | `Organization`, `WebSite`, `WebPage`, `Service` |
| Lista de articole | `CollectionPage`, `ItemList`, `BreadcrumbList` |
| Echipa | `ProfilePage`, `Person`, `BreadcrumbList` |
| Fiecare articol | `WebPage`, `BlogPosting`, `BreadcrumbList` |

Am adăugat autori vizibili, legături către echipă, breadcrumbs și articole conexe. Autorul declarat al articolelor este **Proiectul Pagini Web**, ca organizație; nu am atribuit unei persoane articole fără confirmare.

Datele editoriale existente au fost păstrate. Publicarea este preluată din primul `<time>` al antetului articolului, iar modificarea din atributul `data-date-modified`. Data actualizării este vizibilă când diferă de publicare. Nu am adăugat recenzii, evaluări sau date de contact inventate.

Marcajele trebuie să descrie conținutul real al paginii. JSON-LD valid nu garantează afișarea unui rezultat îmbogățit. [Regulile Google pentru date structurate](https://developers.google.com/search/docs/appearance/structured-data/sd-policies).

### Performanță și afișare

- Fonturile variabile DM Sans și Manrope sunt găzduite local în WOFF2, cu subseturile Latin și Latin-ext pentru diacritice, licențe OFL, `font-display: swap` și două preîncărcări Latin. Am eliminat conexiunile Google Fonts din încărcarea paginilor.
- Am separat CSS-ul paginii principale de stilurile comune și am introdus minificarea la build. Blogul încarcă aproximativ **14 KB CSS**, față de **31 KB** înainte. Sursele rămân lizibile; HTML-ul folosește fișierele `*.min.css` cu hash de conținut.
- Am corectat contrastul textelor, numele accesibile ale siglei și linkurilor de articole. Animația siglei folosește doar opacitate, cu preferința pentru mișcare redusă păstrată.
- Serverul local folosește gzip, cereri condiționale și cache lung numai pentru resurse statice cu hash valid. Aceste antete sunt pentru preview; compresia și cache-ul domeniului public țin de GitHub Pages/Cloudflare.
- Am comprimat fără pierderi sigla PNG: **25.752 → 24.880 bytes**, cu pixeli și metadate păstrate.
- Imaginile au dimensiuni explicite. Graficele aflate sub primul ecran sunt încărcate cu `loading="lazy"`; portretul principal rămâne prioritar.
- Am verificat afișarea pe mobil și aspectul paginii principale pe desktop.

Aceste modificări reduc întârzieri și riscuri de deplasare a conținutului. Ele nu reprezintă o măsurare Core Web Vitals. [Recomandări Google despre experiența paginii](https://developers.google.com/search/docs/appearance/page-experience).

### Verificarea Lighthouse după remedieri

Am repetat raportul deschis în Chrome pentru `http://localhost:4173/blog/`, pe desktop, cu **Lighthouse 13.5.0**. Configurația celor două rapoarte este identică; extensiile browserului au rămas active. Raportul final a fost capturat la **13 noiembrie 2026, 20:10**, ora României.

| Indicator | Înainte | După |
| --- | --- | --- |
| Performanță | 88 | 100 |
| Accesibilitate | 95 | 100 |
| Bune practici | 100 | 100 |
| SEO | 100 | 100 |
| Agentic Browsing | 3/3 | 3/3 |
| FCP | 0,9 s | 0,3 s |
| LCP | 0,9 s | 0,4 s |
| Speed Index | 8,8 s | 0,3 s |
| Total Blocking Time | 0 ms | 0 ms |
| Cumulative Layout Shift | 0 | 0 |

Au dispărut constatările privind contrastul, minificarea CSS, CSS-ul neutilizat, animația necompozitată, cache-ul și lipsa compresiei documentului. Au trecut și build-ul, verificările SEO/GEO pentru șapte pagini, verificările mobile la 390 px și verificările HTTP ale serverului local.

Avertizarea de **13 KiB JavaScript** rămasă indică două fișiere `chrome-extension://`, nu scripturi PPW. Estimarea de **130 ms** pentru resurse care blochează randarea se referă la cele două foi CSS locale necesare afișării; am păstrat încărcarea normală pentru a evita afișarea temporară fără stiluri. Google recomandă reducerea CSS-ului necesar primei afișări și arată că majoritatea site-urilor pot atinge țintele de performanță fără tehnici avansate de CSS inline. [Documentația Chrome despre render-blocking](https://developer.chrome.com/docs/performance/insights/render-blocking), [animații compozitate](https://developer.chrome.com/docs/lighthouse/performance/non-composited-animations).

Aceste rezultate provin dintr-un test local de laborator pentru Blog. Nu sunt măsurători din trafic real și nu reprezintă scoruri confirmate pentru toate paginile publicate. Resursele noi și fișierele HTML trebuie publicate împreună, apoi domeniul public trebuie testat separat.

### Optimizare mobil — 13 noiembrie 2026

Am inclus CSS-ul minificat comun și specific paginii direct în HTML, prin generatorul de metadate. Astfel dispar cele două cereri CSS care blocau prima afișare. Ordinea regulilor, media queries și stilurile fără JavaScript sunt păstrate; URL-urile fonturilor sunt adaptate inclusiv pentru articolele din subdirectoare. Fișierele CSS lizibile rămân sursele de editat.

Am adăugat subseturi variabile mici pentru diacriticele românești și preîncarc cele patru fișiere folosite efectiv: Latin și românesc pentru fiecare familie. Fonturile Latin-ext originale rămân disponibile pentru celelalte caractere. Pentru conținutul românesc, fonturile transferate scad de la **114.876 la 55.248 bytes (−51,9%)**. Scriptul opțional `scripts/subset_fonts.py` verifică metricile, contururile și axele variabile. Sigla din homepage folosește WebP fără pierderi, cu PNG fallback: **27.596 → 19.692 bytes (−28,6%)**.

Pe mobil, secțiunile de sub primul ecran sunt randate când se apropie de viewport, folosind `content-visibility: auto` și dimensiuni inițiale. Ancorele, elementele focalizate și navigarea cu tastatura activează imediat secțiunea necesară.

Google Analytics este în `analytics.js`, cu tag `defer` imediat după scriptul de interacțiuni pe fiecare dintre cele opt pagini. Evenimentele sunt puse în coadă imediat; biblioteca Google se încarcă cu prioritate mică după evenimentul `load`, când browserul are timp liber. Restricția la domeniile de producție prin HTTPS rămâne activă.

Măsurătorile folosesc **Lighthouse 13.5.0**, Chrome headless 157, profilul mobil implicit (412 × 823, rețea simulată 1.638,4 Kbps / 150 ms RTT, CPU ×4), cu cache resetat. Profilul și throttling-ul nu au fost relaxate.

| Pagina principală, local | Înainte | După |
| --- | --- | --- |
| Performanță mobil | 99 | 100, în trei rulări consecutive |
| FCP | 1,36 s | 0,60 s |
| LCP | 1,81 s | 1,36 s |
| Speed Index | 1,36 s | 0,60 s |
| CLS | 0 | 0 |
| Performanță desktop | — | 100 |

În testul HTTP local, unde biblioteca Google Analytics nu se activează, toate cele **opt pagini** au obținut **100/100 la performanță mobilă**: homepage, Blog, Echipă și cele cinci articole. Build-ul și verificările SEO/GEO trec pentru toate cele opt pagini. Două build-uri consecutive produc fișiere identice. Meniul mobil, parcursul interactiv și afișarea unui articol la 390 px au fost verificate în browser, fără depășire orizontală.

Am testat separat copia locală HTTPS/HTTP2, același protocol ca Cloudflare, cu Google Analytics activ pe toate paginile. Rețeaua raportului confirmă încărcarea bibliotecii Google și trimiterea `page_view`, fără blocarea sau simularea Analytics. Pagina principală a obținut **100 pe mobil în două rulări consecutive** (FCP 0,77 s, LCP 1,29 s, TBT 54–57 ms, CLS 0), plus **100 pe desktop**. Blogul, Echipa și trei articole au obținut 100; articolele GEO și costuri/tokeni au obținut 99, cu aproximativ 106–116 ms TBT. Scorurile cu scriptul Google pot varia cu încărcarea externă și timpul de procesare; acestea sunt valorile observate, fără modificarea profilului mobil.

Rezultatele sunt teste locale de laborator. Domeniul public a variat între 99 și 100 înaintea acestei actualizări; acest lucru nu confirmă publicarea versiunii noi. Publicarea trebuie să includă toate cele opt HTML-uri regenerate, noile fișiere WOFF2 și WebP, apoi scorul trebuie reverificat pe URL-ul public.

### Fișiere statice cu amprentă de conținut

Build-ul generează fișiere fizice cu hash SHA-256 în `assets/static/`, inclusiv scripturi, fonturi, sigle, portret și graficele articolelor. Referințele HTML, preîncărcările, CSS-ul inline, metadatele sociale, JSON-LD și linkurile de imagini din exporturi sunt actualizate împreună. Fișierele neschimbate păstrează URL-ul, iar versiunile anterioare rămân disponibile. Manifestul este `assets/asset-manifest.json`.

Workflow-ul GitHub Pages rulează testele și `npm run build:pages` la fiecare push pe `main`. Pachetul `dist/` include și resursele istorice reconstruite din istoricul Git complet al ramurii publicate. Sursa Pages trebuie setată o singură dată la **GitHub Actions** în setările repository-ului. Configurarea Cloudflare pentru Browser TTL de un an se aplică exclusiv prefixului `/assets/static/`; HTML-ul și manifestul rămân cu durată scurtă. Build-ul nu modifică antetele publice sau contul Cloudflare.

### UTF-8 și fișiere de descoperire

Fișierele Markdown au fost verificate pentru UTF-8, diacritice românești și normalizare Unicode NFC. Generatorul citește și scrie explicit UTF-8, iar serverul local declară `charset=utf-8` pentru răspunsurile text.

Build-ul regenerează copiile Markdown, `robots.txt`, `sitemap.xml`, `llms.txt` și `llms-full.txt`. Sitemap-ul conține cele șapte adrese HTML canonice, fără duplicate Markdown sau aliasuri `index.html`.

Nu am introdus date `lastmod` artificiale. Dacă vor fi adăugate, acestea trebuie să reflecte modificări semnificative reale, nu momentul fiecărui build. `priority` și `changefreq` nu au fost adăugate. [Documentația Google pentru sitemap](https://developers.google.com/search/docs/crawling-indexing/sitemaps/build-sitemap).

## 3. Ce am activat în Cloudflare

### HTTPS obligatoriu

Am activat **Always Use HTTPS**. Cererile HTTP sunt redirecționate permanent către HTTPS, păstrând calea și parametrii. Redirecționarea existentă de la domeniul fără `www` conduce ulterior la varianta canonică.

Exemplul verificat public a ajuns la destinația corectă:

```text
http://proiectulpaginiweb.ro/blog/?seo-check=2
→ https://www.proiectulpaginiweb.ro/blog/?seo-check=2
```

### Canonical pentru Markdown

Regula **PPW SEO - canonical Markdown** adaugă un antet HTTP către pagina HTML corespunzătoare. Exemplu:

```http
Link: <https://www.proiectulpaginiweb.ro/blog/diferenta-dintre-chat-ia-si-agent-ia/>; rel="canonical"
```

Regula acoperă o listă explicită de 13 copii `index.md`: pagina principală, indexul blogului, toate cele opt articole cu adresele românești și cele patru adrese vechi din tabelul de migrare din `README.md`. Pe 29 noiembrie 2026, `/echipa/index.md` a fost scos odată cu pagina Echipa, iar cele șapte căi românești lipsă au fost adăugate; toate au răspuns public cu antetul `Link` canonical corect. Când apare o pagină nouă, lista Cloudflare trebuie extinsă; build-ul local nu modifică automat CDN-ul. Serverul local derivă antetul din fișierul HTML corespunzător.

Canonicalul indică versiunea preferată a conținutului duplicat; Google poate selecta o altă variantă. Copiile Markdown rămân accesibile crawlerelor pentru ca antetul să poată fi citit. Nu folosim `robots.txt` sau `noindex` în locul canonicalului pentru aceste copii. [Documentația Google despre canonicalizare](https://developers.google.com/search/docs/crawling-indexing/consolidate-duplicate-urls).

### Fișiere auxiliare excluse din rezultate

Regula **PPW SEO - noindex fisiere auxiliare** setează `X-Robots-Tag: noindex` numai pentru:

- `/llms.txt`;
- `/llms-full.txt`;
- `/README.md`.

Paginile HTML canonice nu primesc această directivă. Fișierele LLM rămân disponibile agenților; ele sunt resurse suplimentare și nu înlocuiesc mecanismele Google de descoperire și indexare.

## 4. Ce contează pentru indexare

### Accesibilitatea publică este primul pas

Pagina dorită în rezultate trebuie să poată fi accesată de Googlebot, să răspundă cu **HTTP 200** și să ofere conținut indexabil. Nu trebuie să necesite autentificare sau să fie blocată accidental de `robots.txt`, reguli CDN ori `noindex`.

`index, follow` nu obligă Google să indexeze pagina. Un test HTTP cu identificatorul „Googlebot” nu dovedește accesul crawlerului Google real. Verificarea specifică se face prin **URL Inspection** în Search Console. [Cerințele tehnice Google](https://developers.google.com/search/docs/essentials/technical).

### Conținutul trebuie să merite indexat

Paginile trebuie să răspundă clar unor nevoi reale, cu informații originale și verificabile, titluri descriptive, surse și autori corecți. Legăturile interne trebuie să ajute vizitatorul să descopere paginile relevante. Evităm repetarea artificială a cuvintelor-cheie și crearea de pagini doar pentru motoare de căutare. [Recomandările Google pentru conținut util](https://developers.google.com/search/docs/fundamentals/creating-helpful-content), [politicile antispam](https://developers.google.com/search/docs/essentials/spam-policies).

### Semnalele trebuie să indice aceeași versiune

Linkurile interne, redirecturile, canonicalele și sitemap-ul trebuie să folosească aceeași adresă preferată. Sitemap-ul ajută la descoperire, însă nu garantează indexarea. Paginile inexistente trebuie să întoarcă un 404 real, fără a fi prezentate drept pagini funcționale.

Descoperirea unei adrese, indexarea conținutului și poziționarea în rezultate sunt etape diferite. Nici implementarea tehnică, nici un scor de performanță bun nu garantează indexarea sau o anumită poziție.

## 5. Publicare și verificare

1. Rulează `npm ci` la prima instalare, apoi `npm run build` și rezolvă eventualele erori.
2. Publică toate paginile HTML, stilurile, scripturile, imaginile și fișierele generate împreună. Include sitemap-ul actualizat. Lista fișierelor de publicat este în `README.md`.
3. Verifică pe domeniul public că fiecare adresă canonică răspunde cu 200, că redirecturile funcționează și că nu există `noindex` pe paginile dorite în Google.
4. Verifică în Search Console procesarea [sitemap-ului PPW](https://www.proiectulpaginiweb.ro/sitemap.xml). Trimite-l dacă nu este deja înregistrat.
5. Folosește URL Inspection pentru pagina principală, Echipa și un articol: acces, test live, indexare permisă și canonical ales de Google. Solicită indexarea paginilor noi sau actualizate atunci când este cazul.
6. Verifică pagini reprezentative în [Rich Results Test](https://search.google.com/test/rich-results) și performanța în [PageSpeed Insights](https://pagespeed.web.dev/). Monitorizează ulterior rapoartele de indexare și Core Web Vitals din Search Console.

Google nu oferă un termen garantat pentru indexare; evită solicitările repetate fără o schimbare sau o problemă concretă de verificat. [Recomandările Google pentru recrawl](https://developers.google.com/search/docs/crawling-indexing/ask-google-to-recrawl).

## 6. Întreținere și limitele verificărilor

```sh
# Regenerează metadatele și fișierele de descoperire, apoi verifică SEO.
npm run build

# Verifică starea existentă fără regenerare.
npm run check:seo

# Pornește previzualizarea locală cu antete UTF-8 și SEO.
npm run dev
```

Validatorul `scripts/check_seo.py` verifică metadatele, canonicalele, datele structurate și concordanța lor cu textul vizibil, breadcrumbs, linkuri și ancore locale, dimensiunile imaginilor, fonturile și sitemap-ul. Am verificat și că respinge un canonical greșit într-o copie temporară a proiectului.

Build-ul este idempotent: o repetare fără modificări nu schimbă fișierele generate. Au fost verificate și răspunsurile HTTP locale pentru șapte pagini HTML, șapte copii Markdown și cele trei fișiere auxiliare.

Aceste verificări nu înlocuiesc rapoartele Google, evaluarea calității conținutului sau măsurarea experienței utilizatorilor reali. La fiecare pagină nouă, menține accesul din navigație, metadatele și datele editoriale corecte, regenerează sitemap-ul și actualizează regula Cloudflare pentru noua copie Markdown.

## 7. GEO — vizibilitate în răspunsurile cu IA

Raportul separat și pașii de întreținere sunt în [GEO.md](GEO.md).

În această intervenție, GEO înseamnă **Generative Engine Optimization**: conținut clar, verificabil și accesibil pentru oameni și pentru sistemele care caută surse pentru răspunsuri cu IA.

Verificarea ulterioară din Search Console, în aceeași zi, a confirmat că proprietatea PPW este verificată și moștenește controlul **Search generative AI: Include** de la domeniu. Setarea era deja activă și nu a fost modificată. Panoul raporta șase pagini indexate și lipsa datelor Core Web Vitals. Aceasta este starea raportată de Google pentru versiunea publică, nu validarea modificărilor locale noi; Rich Results Test nu a fost rulat.

### Modificări realizate în proiect

- Definiție vizibilă a Proiectului Pagini Web, plus o întrebare frecventă despre serviciile oferite.
- Adrese cu fragment pentru fiecare serviciu: `#agenti-ia`, `#automatizari`, `#aplicatii-web`.
- Câte trei idei „Pe scurt” în fiecare dintre cele patru articole, accesibile la `#pe-scurt`. Acestea rezumă argumentele existente, fără rezultate sau experiențe inventate.
- Actualizări editoriale reale datate **13 noiembrie 2026**, fără schimbarea datelor publicării inițiale.
- Numele complet al organizației, rezumate `abstract` și surse `citation` în articole, toate preluate din textul vizibil. Profilurile personale rămân asociate persoanei.
- Conversie Markdown recursivă, care păstrează rezumatele, listele imbricate, evidențierile, codul, figurile și tabelele simple. Linkurile relative au fost transformate în linkuri absolute, inclusiv în fișierul agregat.
- Un index `llms.txt` mai clar și verificări automate prin `npm run check:geo`, integrate în build.

Aceste modificări sunt locale până la publicarea noii versiuni HTML și a fișierelor generate.

### Acces pentru crawlere și limite

Auditul public a găsit `robots.txt` cu acces permis și răspunsuri 200 pentru homepage la cereri cu identificatorii Googlebot, bingbot, OAI-SearchBot, ChatGPT-User, Claude-SearchBot, Claude-User, PerplexityBot și Perplexity-User. Acest test nu confirmă accesul de la IP-urile crawlerelor reale și nici includerea în răspunsuri.

Nu am schimbat preferințele de antrenare sau protecțiile CDN. Accesul pentru căutare este separat de antrenarea modelelor: de exemplu, OpenAI distinge OAI-SearchBot de GPTBot, iar Anthropic distinge Claude-SearchBot de ClaudeBot. [OpenAI Crawlers](https://developers.openai.com/api/docs/bots), [Anthropic Crawlers](https://privacy.claude.com/en/articles/8896518-does-anthropic-crawl-data-from-the-web-and-how-can-site-owners-block-the-crawler).

### Ce trebuie urmărit după publicare

Google cere o bază SEO corectă și pagini eligibile pentru indexare și fragmente de rezultat. Ghidul actual indică și verificarea includerii în funcțiile generative din Search Console. Nu există un format GEO special obligatoriu; Google nu folosește `llms.txt` pentru vizibilitate sau ranking. Rezumatele sunt pentru cititori, nu o cerință tehnică Google. [Ghidul Google pentru IA generativă](https://developers.google.com/search/docs/fundamentals/ai-optimization-guide).

După publicare, urmărește rapoartele disponibile în Search Console și, pentru Bing, [AI Performance](https://blogs.bing.com/webmaster/2026/2/Introducing-AI-Performance-in-Bing-Webmaster-Tools-Public-Preview/). Compară în timp paginile citate, întrebările relevante și vizitele utile. Nu există o citare sau o poziție garantată în ChatGPT, Google, Claude ori Perplexity.

## 8. Actualizare: 25 noiembrie 2026

După audit au fost adăugate trei articole: [Rust lângă Java](../blog/rust-java-module-rapide-sigure/index.html) (17 noiembrie), [testarea unui agent IA](../blog/cum-testezi-un-agent-ia/index.html) (23 noiembrie) și [Ce este MCP](../blog/ce-este-mcp-model-context-protocol/index.html) (25 noiembrie). Cifrele din secțiunile anterioare rămân valabile pentru momentul auditului.

### Starea locală

| Verificare | Rezultat pe 25 noiembrie |
| --- | --- |
| Pagini HTML canonice | 11: pagina principală, Echipa, Blog și opt articole |
| `npm run build`, `check:seo`, `check:geo` | Trec pentru toate cele 11 pagini |
| Build repetat | Nu modifică niciun fișier generat |
| Teste (`npm test`) | 29 de teste trec |
| Sitemap local | 11 adrese HTML canonice; câte o copie `index.md` pentru fiecare articol |
| Verificare mobilă la 390 px | Fără depășire orizontală pentru Blog și articolele despre testare și MCP; celelalte pagini nu au fost reverificate |

Pe cardul articolului MCP din listă, marca de trei litere ieșea din chenar. Clasa `blog-card-mark-wide` din `blog.css` folosește un font mai mic pentru asemenea mărci.

### Starea publică

Verificare făcută cu cereri HTTP către `www.proiectulpaginiweb.ro`:

| Adresă | HTML | `index.md` | Antet `Link` canonical pe Markdown |
| --- | --- | --- | --- |
| `/` | 200 | 200 | Da |
| `/echipa/` | 200 | 200 | Da |
| `/blog/` | 200 | 200 | Da |
| `/blog/internetul-agentic-este-aici/` | 200 | 200 | Da |
| `/blog/diferenta-dintre-chat-ia-si-agent-ia/` | 200 | 200 | Nu |
| `/blog/antrenarea-modelelor-ia-pentru-afaceri/` | 200 | 200 | Nu |
| `/blog/java-ruby-javascript-costuri-tokeni-mvp/` | 200 | 200 | Nu |
| `/blog/indexare-site-chatgpt-ia-geo/` | 200 | 200 | Nu |
| `/blog/rust-java-module-rapide-sigure/` | 200 | 200 | Nu |
| `/blog/cum-testezi-un-agent-ia/` | 404 | 404 | Nepublicat |
| `/blog/ce-este-mcp-model-context-protocol/` | 404 | 404 | Nepublicat |

- Sitemap-ul public conține 9 adrese; cel local conține 11.
- Vechile adrese ale celor patru articole redenumite răspund cu 200 și cu pagina de rezervă `noindex`, care redirecționează prin meta refresh. Redirecționările 301 din Cloudflare nu sunt încă configurate.
- `llms.txt` și `llms-full.txt` răspund cu 200 și `X-Robots-Tag: noindex`. Varianta publică a `llms.txt` nu include încă cele două articole nepublicate.

Search Console și Rich Results Test nu au fost folosite în această actualizare.

### Pașii rămași

1. Publică versiunea curentă prin `npm run build:pages` sau prin workflow-ul GitHub Pages.
2. ~~Extinde lista regulii Cloudflare **PPW SEO - canonical Markdown** cu cele șapte căi de articol fără antet~~ — făcut pe 29 noiembrie 2026:
   - `/blog/diferenta-dintre-chat-ia-si-agent-ia/index.md`
   - `/blog/antrenarea-modelelor-ia-pentru-afaceri/index.md`
   - `/blog/java-ruby-javascript-costuri-tokeni-mvp/index.md`
   - `/blog/indexare-site-chatgpt-ia-geo/index.md`
   - `/blog/rust-java-module-rapide-sigure/index.md`
   - `/blog/cum-testezi-un-agent-ia/index.md`
   - `/blog/ce-este-mcp-model-context-protocol/index.md`
3. Configurează în Cloudflare redirecționări 301 pentru cele patru adrese vechi din tabelul de migrare din `README.md`.
4. După publicare, verifică pe domeniul public răspunsurile 200, antetele `Link` și sitemap-ul cu 11 adrese.
5. În Search Console, retrimite sitemap-ul și cere indexarea celor două articole noi prin URL Inspection.
