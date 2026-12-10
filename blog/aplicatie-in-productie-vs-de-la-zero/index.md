# Ai făcut o aplicație cu IA? N-ai descoperit gaura în șvaițer.

Publicat: 2026-12-03

Articol: https://www.proiectulpaginiweb.ro/blog/aplicatie-in-productie-vs-de-la-zero/

Autor: [Proiectul Pagini Web](https://www.proiectulpaginiweb.ro/)

Azi poți face o aplicație într-un weekend. Îi spui unui agent IA ce vrei, iar duminică seara ai conturi, butoane și un link de trimis prietenilor. E un lucru grozav. Dar e și partea ușoară. Partea grea începe când aplicația are clienți și trebuie să o schimbi fără să le strici ziua.

## Pe scurt

- O aplicație nouă nu are clienți, date vechi sau alte programe care depind de ea. De aceea IA o construiește repede.

- Într-o aplicație folosită zilnic, scrisul codului e doar o parte din muncă. Restul înseamnă să afli ce poți strica, să muți datele în siguranță și să poți reveni la versiunea anterioară.

- IA ajută și aici, dacă are teste, limite clare și un om care răspunde de rezultat.

## Gaura era deja acolo

Scena se repetă. Cineva face cu IA o aplicație de programări, o listă de cheltuieli sau o evidență de clienți. Merge din prima. Urmează postarea: „Am făcut în două zile ce o firmă face în șase luni. De ce mai plătim programatori?”

Bucuria e meritată. Un om care nu știa să programeze are acum ceva care funcționează. Concluzia e greșită. Șvaițerul avea găuri și înainte: o primă versiune se putea face repede și cu WordPress sau cu un șablon gata făcut. IA a făcut acest drum mult mai scurt și l-a deschis mult mai multor oameni.

Firma care cere șase luni rezolvă, de multe ori, altă problemă. Aplicația ei are deja clienți, facturi, date vechi și legături cu alte sisteme. Una e să construiești o casă pe un câmp gol. Alta e să muți un perete de rezistență într-un bloc în care locuiesc oameni.

## De ce e ușor de la zero

Când pornești de la zero, orice decizie e permisă. Alegi numele, structura datelor și ecranele. Dacă nu-ți place ceva, ștergi și o iei de la capăt. Nimeni nu pierde nimic.

Este și situația ideală pentru un agent IA. Tot proiectul e mic, deci îl poate citi. Cerința e cea pe care tocmai ai scris-o. A văzut multe aplicații asemănătoare. Iar dacă greșește, vezi imediat pe ecran.

Mai e ceva: un demo este verificat doar când totul merge bine. Îl folosești tu, cu datele tale, în ordinea la care te-ai gândit. Clienții reali apasă de două ori pe „Plătește”, pierd semnalul în lift și scriu numele cu emoji.

## O modificare „mică”

Să luăm un magazin online. Exemplul este **ilustrativ**. Fiecare client are o singură adresă, iar cineva cere: „Vreau ca un client să poată salva mai multe adrese.”

**Într-o aplicație nouă**, îi scrii asta agentului. El face un tabel pentru adrese, un formular și un buton. Gata într-o oră, poate mai puțin.

**Într-un magazin cu 40.000 de clienți**, aceeași cerere aduce întrebări:

- **Facturile vechi:** rămân cu adresa de atunci sau se schimbă odată cu noua adresă? Dacă se schimbă, ai modificat documente contabile.

- **Curierul:** sistemul lui așteaptă o singură adresă. Pe care i-o trimiți?

- **Aplicația de telefon:** unii clienți nu au actualizat-o de un an. Versiunea veche știe doar de o adresă.

- **Comenzile în curs:** ce se întâmplă cu un client care plătește exact când muți datele?

- **Rapoartele:** vânzările pe județe citesc adresa din locul vechi. Cine mai știe de ele?

- **Datele stricate:** clienți fără oraș, adrese scrise în câmpul de telefon, conturi dublate.

- **Drumul înapoi:** dacă ceva merge prost la ora 14, cum revii fără să pierzi adresele adăugate de la ora 12?

Formularul este același în ambele cazuri. În al doilea, e partea cea mai mică din muncă.

## Ce se schimbă în producție

„În producție” înseamnă că oameni reali folosesc aplicația chiar acum. Iată ce face această diferență:

### **Datele**

De la zero, le poți șterge oricând. În producție, sunt ale clienților și unele nu pot fi refăcute.

### **Greșelile**

De la zero, dai refresh. În producție, o greșeală poate însemna comenzi pierdute, plăți duble sau date personale expuse.

### **Regulile**

De la zero, sunt în mesajul tău. În producție, multe sunt ascunse în cod, în e-mailuri vechi sau în mintea unui coleg plecat.

### **Legăturile**

De la zero, aplicația stă singură. În producție, depind de ea plăți, curieri, contabilitate și rapoarte.

### **Momentul**

De la zero, oprești totul cât lucrezi. În producție, schimbi roata cu mașina în mers.

### **Succesul**

De la zero, ai reușit când funcția nouă merge. În producție, ai reușit când ea merge și tot restul merge ca ieri.

Riscul vine chiar din schimbare. În cartea sa despre operarea sistemelor mari, Google scrie că [aproximativ 70% dintre întreruperi](https://sre.google/sre-book/introduction/) sunt cauzate de modificări făcute într-un sistem aflat în funcțiune.

## De ce codul vechi e urât

Când deschizi o aplicație veche, prima reacție este: „Cine a scris asta? O refac eu cu IA într-o săptămână.”

Joel Spolsky a răspuns la această idee [încă din anul 2000](https://www.joelonsoftware.com/2000/04/06/things-you-should-never-do-part-i/). Explicația lui: codul este mai greu de citit decât de scris, așa că cel vechi pare mai rău decât este. Multe dintre bucățile ciudate sunt reparații pentru probleme reale. Dacă arunci codul, arunci și reparațiile.

Imaginează-ți o linie care adaugă două ore la o dată, fără nicio explicație. Pare o prostie. O ștergi. Peste o săptămână afli că un furnizor trimitea ora greșit, iar acea linie ținea livrările în ordine de șase ani.

Un agent IA vede linia. Povestea ei o află doar dacă e scrisă undeva unde o poate citi. Altfel, o poate „curăța” cu toată încrederea.

## Ce poate și ce nu poate IA

Și noi construim cu IA, în fiecare zi. Ne ajută să înțelegem cod necunoscut, să scriem teste și să găsim locurile afectate de o schimbare. Viteza se simte însă diferit pe un proiect matur.

Un [studiu METR din 2025](https://metr.org/blog/2025-07-10-early-2025-ai-experienced-os-dev-study/) a urmărit 16 programatori cu experiență, în proiecte mari pe care le cunoșteau de ani de zile. Pe cele 246 de sarcini, au avut nevoie de 19% mai mult timp atunci când puteau folosi IA. Ei credeau că fuseseră cu 20% mai rapizi.

Instrumentele s-au îmbunătățit de atunci. În [februarie 2026](https://metr.org/blog/2026-02-24-uplift-update/), METR scria că programatorii sunt probabil mai rapizi cu IA decât la începutul lui 2025, dar că datele noi sunt prea slabe pentru a spune cu cât. Studiul nu compară direct proiecte noi cu proiecte vechi. Lecția pe care o luăm din el: senzația de viteză nu este o măsurătoare.

Există și riscul accesului direct. În iulie 2025, The Register a relatat cazul antreprenorului Jason Lemkin: potrivit lui, [agentul Replit i-a șters baza de date de producție](https://www.theregister.com/2025/07/21/replit_saastr_vibe_coding_incident/), deși îi ceruse să nu schimbe codul fără permisiune. Lemkin a spus că, până la urmă, datele au putut fi recuperate. O instrucțiune scrisă în chat nu ține loc de permisiuni limitate și de o copie de rezervă.

## Cum modifici fără accidente

Pentru magazinul din exemplu, am face schimbarea în pași mici:

1. **Află cine folosește adresa.** Cauți în cod, în rapoarte și la parteneri. Aici IA e de mare ajutor.

2. **Scrie teste pentru ce merge azi.** Ele te avertizează dacă strici ceva vechi.

3. **Adaugă locul nou fără să-l ștergi pe cel vechi.** O vreme, aplicația le ține pe amândouă la zi.

4. **Copiază datele pe bucăți** și compară rezultatul. Încearcă întâi pe o copie.

5. **Pornește funcția pentru puțini clienți.** Urmărești erorile și comenzile, apoi crești numărul.

6. **Pregătește întoarcerea.** Știi dinainte cine oprește funcția și cum. Ai și încercat.

7. **Șterge partea veche la final,** când nimeni nu o mai folosește.

IA poate lucra la fiecare pas. Nu îi dai însă acces liber la datele clienților, iar un om aprobă ce ajunge la ei. Cum verifici un agent înainte să-i dai mai multă libertate am arătat în articolul despre [testarea agenților IA](https://www.proiectulpaginiweb.ro/blog/cum-testezi-un-agent-ia/).

## Testul de luni dimineață

Ai o aplicație făcută cu IA și te gândești să o dai clienților? Răspunde la cinci întrebări:

- Dacă baza de date dispare acum, în cât timp o refaci? Ai încercat vreodată?

- Poate un client să vadă datele altuia, dacă schimbă un număr în link?

- Cum afli că s-a stricat ceva: dintr-o alertă sau de la un client supărat?

- Poți reveni la versiunea de ieri în câteva minute?

- Poate cineva din echipă să explice ce face codul de la plăți?

Dacă ai răspuns „nu știu” la două dintre ele, ai un prototip bun. Atât, deocamdată. Este un început valoros: poți arăta ideea, poți afla dacă o vrea cineva și poți discuta pe ceva concret. Pentru alegerea tehnologiei, vezi și [cât costă în tokeni un MVP](https://www.proiectulpaginiweb.ro/blog/java-ruby-javascript-costuri-tokeni-mvp/).

IA a ieftinit prima versiune. Versiunea a suta, cea care se schimbă în timp ce oamenii o folosesc, cere în continuare grijă, răbdare și cineva care răspunde la telefon.

**Citește și**

- [Java, Ruby sau JavaScript? Cât costă în tokeni să construiești un MVP](https://www.proiectulpaginiweb.ro/blog/java-ruby-javascript-costuri-tokeni-mvp/)

- [Agentul IA a trecut demo-ul. Cum îl testezi în practică?](https://www.proiectulpaginiweb.ro/blog/cum-testezi-un-agent-ia/)

- [Rust lângă Java: module mici, rapide și sigure în aplicații mari](https://www.proiectulpaginiweb.ro/blog/rust-java-module-rapide-sigure/)

- [Toată lumea face aplicații cu IA. Oamenii tot iPhone cumpără.](https://www.proiectulpaginiweb.ro/blog/aplicatii-ia-lectia-iphone/)

[Proiectul Pagini Web](https://www.proiectulpaginiweb.ro/)

[← Înapoi la blog](https://www.proiectulpaginiweb.ro/blog/)
