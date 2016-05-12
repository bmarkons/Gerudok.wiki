h1{font-size:2em}. GeRuDok

---

---

table{float:right;width:25%;margin-left:20px}.
|\2=. *GeRuDok* |
|\2. !{width:95%;padding:10px}logo.png(GeRuDok)!:https://student.ftn.uns.ac.rs/redmine/projects/sims-2016-tim1-1/repository |
|_. Verzija |=. 0.2 |
|_. Jezik|=. Java (Swing) |
|_. Kompatibilnost|=. Windows, Linux |
|_. Svrha programa |=. Rukovalac dokumentima |
|_. Autori |=. Tim 1.1 SIMS 2016 |
|_. Minimalni zahtevi |=. "Java 1.7 JRE":http://www.oracle.com/technetwork/java/javase/downloads/index.html |
|_. Licenca |=. "GNU GPL":http://www.gnu.org/licenses/gpl-3.0.en.html |


p(. *GeRuDok* predstavlja programsko rešenje za kreiranje i generičko rukovanje dokumentima. Generičnost implementacije ogleda se u upotrebi kako tekstualnog, tako i nekoliko vrsta grafičkih elemenata koje je moguće upotrebljavati. Na ovaj način se korisniku na jednostavan način omogućava sloboda u kreiranju sadržaja, bez ograničavanja na upotrebu pojedinačnih softverskih paketa. Na raspolaganju su intuitivan interfejs programa kao i mogućnost kreiranja jednostavnih dokumenata, kao i složenih projekata u zavisnosti od individualnih potreba korisnika. Da bi se ostvarila što veća kompatibilnost programsko rešenje predstavlja Java aplikaciju koja se može pokretati na mašinama sa odgovarajućom Java Virtualnom Mašinom.

p(. Priloženi softverski proizvod predstavlja projektni zadatak studenata Fakulteta tehničkih nauka u Novom Sadu na predmetu Osnovi informacionih sistema i softverskog inženjerstva 2015/2016 godine, na smeru Primenjene računarske nauke i informatika. Više o autorskom timu možete pročitati u segmentu stranice [[GeRuDok#Autori|Autori]].

&nbsp;

{{toc}}

---

---

h1. Motivacija 

GeRuDok (v1.1) je projekat studenata sa odseka za Računarstvo i automatiku na Fakultetu tehničkih nauka u Novom Sadu. Rezultat je višemesečnog ulaganja vremena i truda, od strane našeg malog tima, i dobre sinergije uspostavljene među ljudima unutar njega. Cilj kome smo težili, tokom izrade, je da rešimo problem rukovanja različitom vrstom sadržaja. GeRuDok predstavlja rešenje centralizacije takvog rukovanja sa jasno definisanom hijerarhijskom strukturom nad elementima kojima se rukuje.

Ovim putem, želimo da izrazimo zahvalnost svima koji su na neki način doprineli razvoju ovog studentskog projekta.
Posebno smo zahvalni profesoru Dr. Branku Perišiću, asistentu MS. Inž. Danijelu Venusu, i našem kolegi, studentu Zlatanu Prečanici, na nesebičnoj pomoći pri izradi GeRuDok-a.

%{float:right;font-size:1em}[[GeRuDok#GeRuDok| *Povratak na vrh stranice* ]]%

---

---

table{float:right;width:35%}.
| {{thumbnail(gerudok_opste.png, size=2000, title=GeRuDok Screenshot)}} |
|=. *Grafički korisnički interfejs* |

h1. Radno okruženje 

Radno okruženje aplikacije predstavlja grafički korisnički interfejs koji se sastoji od celina:

* [[GeRuDok#Meni i naslovna linija|Naslovna linija]] 
* [[GeRuDok#Meni i naslovna linija|Linija sa menijem]] 
* [[GeRuDok#Linija sa alatima|Linija sa alatima]]
* [[GeRuDok#Prikaz stabla|Prikaz stabla]] 
* [[GeRuDok#Radna površina|Radna površina]]
* [[GeRuDok#Statusna linija|Statusna linija]]  


&nbsp;

Grafički interfejs razvijen je u programskom jeziku Java upotrebom biblioteke Swing i njenih standardnih komponenti. Za izradu interfejsa upotrebljena je i biblioteka za postavljanje komponenti (Layout) "MiG Layout":http://www.miglayout.com/ , kao i Look and Feel koji je omogućen posredstvom teme "Synthetica":http://www.jyloo.com/synthetica/themes/ . 

---

h2. Meni i naslovna linija

{{thumbnail(gerudok_meni_naslovna.png, size=600, title=GeRuDok meni i naslovna linija)}} 

Naslovna linija sadrži standardne komponente za uvećani prikaz, minimizaciju i isključivanje aplikacije, kao i naziv aplikacije i logotip. Meni aplikacije sastoji se od komandi za upravljanje kako aplikacijom, tako i strukturom i sadržajem projekata, dokumenata, stranica i slotova. 

Pored standardnih point-and-klik funkcionalnosti omogućena je upotreba akceleratora radi brže i efikasnije upotrebe editora.

|_. Akcelerator |_. Akcija |
|=. ALT+F |=. File |
|=. ALT+P |=. Project |
|=. ALT+E |=. Edit |
|=. ALT+V |=. View |
|=. ALT+H |=. Help |

---

h2. Linija sa alatima

table{float:right}.
|_. Mnemonik |_. Akcija |_. Ikona |
|=. CTRL+N |=. Novi projekat |=. {{thumbnail(addproj.png)}} |
|=. CTRL+D |=. Novi dokument |=. {{thumbnail(adddoc.png)}} |
|=. CTRL+P |=. Nova stranica |=. {{thumbnail(addpage.png)}} |
|=. CTRL+G |=. Novi grafički slot |=. {{thumbnail(newgslot.png,size=1)}} |
|=. CTRL+T |=. Novi tekstualni slot |=. {{thumbnail(newtxt.png)}} |
|=. CTRL+O |=. Otvaranje projekta |=. {{thumbnail(openproj.png)}} |
|=. CTRL+F1 |=. Sačuvavanje projekta |=. {{thumbnail(save.png)}} |
|=. SHIFT+P |=. Brisanje projekta |=. {{thumbnail(delproj.png)}} |
|=. SHIFT+D |=. Brisanje dokumenta |=. {{thumbnail(deldoc.png)}} |
|=. SHIFT+P |=. Brisanje stranice |=. {{thumbnail(delpage.png)}} |
|=. ALT+C |=. Kaskadni prikaz |=. {{thumbnail(ch.png)}} |
|=. ALT+H |=. Horizontalni prikaz |=. {{thumbnail(th.png)}} |
|=. ALT+V |=. Vertikalni prikaz |=. {{thumbnail(tv.png)}} |
|=. ALT+G |=. Grid raspored |=. {{thumbnail(grid.png)}} |
|=. ALT+A |=. About |=. {{thumbnail(about.png)}} |

{{thumbnail(gerudok_toolbar.png, size=600, title=GeRuDok linija sa alatima)}} 

Linija sa alatima sastoji se od pet celina koje sadrže funkcije za:


* *Dodavanje elemenata*
** projekta (1)
** dokumenta (2)
** stranice (3)
** grafičkog slota (4)
** teksutalnog slota (5)

* *Upravljanje projektima*
** otvaranje projekta (6)
** čuvanje projekta na disk (7)

* *Brisanje elemenata*
** projekta (8)
** dokumenta (9)
** stranica (10)
** slotova (11)

* *Opcije prikaza*
** kaskadno (12)
** horizontalno (13)
** vertikalno (14)
** grid layout (15)

* *Prikaz informacija o programu*
** about (16)

Funkcionalnostima je ubrzano moguće pristupiti pomoću mnemonika kao i kroz upotrebu stavki [[GeRuDok#Meni i naslovna linija|menija]].

---

h2. Prikaz stabla i radna površina

table{float:left;margin-right:20px}.
| {{thumbnail(gerudok_stablo.png,size=400)}} |
|=. *Grafički prikaz stabla* |

Stablo je komponenta grafičkog korisničkog interfejsa koja na krajnje jednostavan i strukturiran način omogućava prikaz, navigaciju i upravljanje elementima radnog prostora koji su strukutralno organizovani. Detaljniji opis strukture, nalazi se u sekciji [[GeRuDok#Struktura rukovanja |struktura rukovanja]].

&nbsp;

Radna površina predstavlja prostor za prikaz i interaktivno upravljanje i izmenu dokumenata. Radna površina organizovana je tako da omogućava prikaz više projekata u isto vreme tako što se svaki projekat prikazuje u odvojenom prozoru radi lakše manipulacije. Kako bi se omogućila dobra preglednost nad otvorenim projektima omogućava se prikaz otvorenih projekata na nekoliko načina:

table{margin-left:20px;width:50%}.
| {{thumbnail(gerudok_kaskadni_prikaz.png, size=500, title=Kaskadni prikaz projekata)}} | {{thumbnail(gerudok_horizontalni_prikaz.png, size=500, title=Horizontalni prikaz projekata)}} | {{thumbnail(gerudok_vertikalni_prikaz.png, size=500, title=Vertikalni prikaz projekata)}} | {{thumbnail(gerudok_grid_prikaz.png, size=500, title=Grid prikaz projekata)}} |
|=. Kaskadni prikaz |=. Horizontalni prikaz |=. Vertikalni prikaz |=. Grid prikaz |


Dokumenti u okviru projekata prikazuju se po tabovima koji sadržavaju ime dokumenta radi lakše navigacije. Svaki dokument omogućava dodavanje stranica koje čine jednu celinu. Na svaku stranicu moguće je dodavati slotove raznih tipova i njima upravljati iz njima svojstvenih linija za upravljanje (Toolbar).

---

h2. Statusna linija

Statusna linija omogućava brz pregled osnovnih parametara upravljanja dokumentima i radnim okruženjem programa.

| {{thumbnail(gerudok_statusbar.png, size=800, title=GeRuDok statusna linija)}} |
|=. *Statusna linija GeRuDok-a* |

%{float:right;font-size:1em}[[GeRuDok#GeRuDok| *Povratak na vrh stranice* ]]%

---

---

h1. Struktura rukovaoca

table{float:right;margin-left:20px}.
| {{thumbnail(gerudok_dijagram.png,size=500)}} |
|=. *Dijagram hijerarhije elemenata* |

Radi najefikasnijeg rukovanja sadržajem, struktura je organizovana hijerarhijski u šest nivoa. Svakom nivou hijerarhije odgovaraju određeni tipovi elemenata gde svaki element može da sadrži u sebi kolekciju elemenata isključivo iz nivoa niže, a može eventualno da bude sadržan u elementima isključivo iz nivoa više.

Hijerarhija:
# Radni prostor (Workspace)
# Projekat
# Dokument
# Stranica
# Slot (tekstualni i grafički)
# Elementi (tekstualni i grafički)

Pomoću ovako uređene strukture, sadržaj se može podeliti na logičke celine, gde se svakom može nezavisno manipulisati.

Svaki tip elementa podržava određene akcije nad njim. Korisniku su sve akcije dostupne putem dugmadi [[GeRuDok#Linija sa alatima|linije sa alatima]], [[GeRuDok#Meni i naslovna linija|menija]], prečica sa tastature, ili pak, putem kontekstnog menija stabla.

---

h2. Radni prostor (Workspace)

Tip elementa na prvom nivou hijerarhije. U jednom trenutku, za vreme rada Gerudoka, otvoren je tačno jedan radni prostor. Nije moguće imati više otvorenih radnih prostora.
Može da sadrži kolekciju proizvoljnog broja projekata.

Moguće akcije nad radnim prostorom su:

* Dodavanje praznog projekta
* Dodavanje postojećeg projekta sa diska
* Brisanje projekta

---

h2. Projekat

table{float:right;margin-left:20px}.
| {{thumbnail(gerudok_projekat.png,size=300)}} |
|=. *Prikaz projekta* |

Tip elementa na drugom nivou hijerarhije. U jednom trenutku, za vreme rada Gerudoka, može biti otvoren proizvoljan broj projekata gde svi pripadaju istom radnom prostoru.
Može da sadrži kolekciju proizvoljnog broja dokumenata.

Moguće akcije nad projektom su:
* Dodavanje novog dokumenta
* Brisanje dokumenta
* Promena naziva projekta

---

h2. Dokument

table{float:left;margin-right:40px}.
| {{thumbnail(gerudok_dokument.png,size=300)}} |
|=. *Prikaz dokumenta* |

Tip elementa na trećem nivou hijerarhije. U jednom trenutku, za vreme rada Gerudoka, može biti otvoren proizvoljan broj dokumenata gde svaki pripada jednom od otvorenih projekata.

Može da sadrži kolekciju proizvoljnog broja stranica.

Moguće akcije nad dokumentom su:
* Dodavanje nove stranice
* Dodavanje, već postojeće, stranice iz drugog dokumenta
* Brisanje stranice
* Promena naziva dokumenta

---

h2. Stranica

table{float:right;margin-left:20px}.
| {{thumbnail(gerudok_stranica.png,size=300)}} |
|=. *Prikaz stranice* |


Tip elementa na četvrtom nivou hijerarhije. U jednom trenutku, za vreme rada Gerudoka, može biti otvoren proizvoljan broj stranica gde svaka može biti deljena između više otvorenih dokumenata.

Može da sadrži kolekciju proizvoljnog broja slotova (tekstualnih ili grafičkih).

Moguće akcije nad stranicom su:
* Dodavanje novog slota
* Brisanje slota
* Promena naziva stranice

---

h2. Slot

Slot je tip elementa na petom nivou hijerarhije. Predstavlja nosioca konkretnog sadržaja, tipa određenog tipom slota.
Zavisno od sadržaja postoje dva tipa slota:
* Tekstualni
* Grafički

&nbsp;

h3. Grafički slot

table{float:left;margin-right:40px}.
| {{thumbnail(gerudok_grafickislot.png,size=450)}} |
|=. *Prikaz grafičkog slota* |

Grafički tip slota može da sadrži u okviru sebe isključivo grafičke elemente, proizvoljnog broja.

Moguće akcije nad grafičkim slotom su:
* Dodavanje grafičkog elementa
* Brisanje grafičkog elementa

U okviru ovog tipa slota, podržano je poništavanje pozivanih akcija putem UNDO - REDO mehanizma.
Korišćenje mehanizma moguće je iz linije sa alatkama u okviru samog grafičkog slota.

&nbsp;

h3. Tekstualni slot


table{float:left;margin-right:20px}.
| {{thumbnail(gerudok_tekstslot.png,size=450)}} |
|=. *Prikaz tekstualnog slota* |

Tekstualni tip slota podržava rukovanje tekstom kao sadržajem. Putem linije sa alatkama u okviru samog tekstualnog slota moguće je formatiranje sadržaja unutar njega.

&nbsp;
&nbsp;
&nbsp;

%{float:right;font-size:1em}[[GeRuDok#GeRuDok| *Povratak na vrh stranice* ]]%

---



---

h1. Instalacija i deinstalacija

%{float:right;font-size:1em}[[GeRuDok#GeRuDok| *Povratak na vrh stranice* ]]%

Instalacija i deinstalacija softverskog proizvoda Gerudok v1.1 je podržana automatski.

---

---

h1. Podešavanja


U okviru programskog rešenja GeRuDok moguće je vršiti podešavanje radnog okruženja tako da odgovara potrebama korisnika. Radi toga je omogućen izbor nekoliko jezika za prikaz programa koji su u upotrebi na geografskom području Vojvodine. Na ovaj način više korisnika može komforno i precizno da upotrebljava programsko rešenje. Na sličan način je omogućeno da korisnici trajno mogu da sačuvaju svoja podešavanja tako što će kreirati svoje naloge i pomoću njih upotrebljavati GeRuDok - u okruženju kojeg nije potrebno naknadno podešavati.

---

h2. Lokalizacija

Kako GeRuDok želimo da približimo širokom krugu korisnika, omogućena je lokalizacija rešenja. Lokalizacija obuhvata prikaz komandi i interfejsa na jednom od ponuđenih jezika:

* Engleski
* Srpski - ćirilica
* Srpski - latinica
* Mađarski


---

h2. Personalizacija

Kako bi korisnici mogli da svoje preferencije u korišćenju programa, poput izabranog jezika, mogli da sačuvaju, GeRuDok omogućava logovanje korisnika. Potrebno je kreirati svoj nalog i pomoću njega je okruženje spremno da nastavi sa radom na način na koji ste izabrali.

%{float:right;font-size:1em}[[GeRuDok#GeRuDok| *Povratak na vrh stranice* ]]%

---

---

h1. Dokumentacija

Dokumentacija je zamišljena da pruži informacije o svim tehničkim detaljima korišćenja aplikacije od strane korisnika. S obzirom da je Gerudok v1.1 još uvek nov proizvod, dokumentacija je nepotpuna i još uvek u izradi.

---

h2. Tutorijal

U izradi...

---

h2. Korisničko uputstvo

U izradi...

---

h2. Formalna specifikacija

U izradi...

%{float:right;font-size:1em}[[GeRuDok#GeRuDok| *Povratak na vrh stranice* ]]%

---

---

h1. Autori

table{float:right;margin-left:40px;}.
| {{thumbnail(vs.jpg, size=150, title=Viktor Šanca)}} | {{thumbnail(mb.jpg, size=150, title=Marko Bogdanović)}} |
|=. Viktor Šanca |=. Marko Bogdanović |


Članovi tima koji su radili na projektu Gerudok v1.1, a ujedno i studenti treće godine Fakulteta tehničkih nauka na odseku za Računarstvo i automatiku u Novom Sadu, jesu Viktor Šanca i Marko Bogdanović.

Viktor je u dosadašnjem toku studia ostvario maksimalni mogući prosek ocena, što ga postavlja u sam vrh mladih stručnjaka iz oblasti Softverskog inženjerstva. Između ostalog, bavi se muzikom i fotografijom.

Marko je takođe ostvario izuzetan uspeh u dosadašnjem toku studija, sa visokim prosekom. Hobi mu je planinski biciklizam gde je, u srednjoškolskim danima, ostvarivao zapažene rezultate.


---

---
