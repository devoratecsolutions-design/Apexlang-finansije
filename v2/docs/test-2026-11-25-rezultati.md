# Rezultati testa – Finansije v2 (krug 25.11.2026)
Okruženje: DEV 1290, firma Đoris, korisnik djoris_admin, godina 2026. Test zapisi: „TEST R40“.

## 0. Opšti
- OP-01 OK – Početna, u traci djoris_admin i „Osnovna org. jedinica: Đoris“.
- OP-02 BLOKIRANO – korisnik ima samo jednu org. jedinicu (Đoris), nema druge firme za prebacivanje.
- OP-03 OK – godina 2025: lista faktura prazna (KPI Fakturisano 2025 = 0), poruka o numeraciji za 2025; vraćeno na 2026.
  - Napomena: KPI Potraživanja / Obaveze / Novčana sredstva se ne mijenjaju sa godinom (vjerovatno namjerno – stanje).
- OP-04 OK uz napomene – 75 stranica menija otvoreno, nijedna ORA-/PLS- greška. Breadcrumb nedostaje na: Nalozi, Otvorene stavke, Izvodi i banke (Izvodi), Žiro računi, Kursne liste; „Projekti“ (investicije) breadcrumb nema svoju stavku; Ovjere KO: „Izlazne fakture - pregled > Izlazne fakture > Ovjere…“; UIO-KIF/KUF iz menija faktura vodi pod „UIO dokumentacija“; Klase stavki / Grupe stavki breadcrumb „Konfiguracija“ iako su u meniju Stavke.

## Priprema podataka (25.11.)
- Stavke R40A, R40B (roba), R40SB (roba sa SB), R40M (materijal), R40U (usluga); cjenovnik R40V (veleprodajni); cijene u 00V i TMP26.
- Numeracija dodata za KO, PR, KZ, KOS, PRR (falila za 2026 – lista faktura je to javljala).
- Partner R40P1 „TEST R40 PDV doo“.

## 11. Stavke i cjenovnici (dio)
- ST-01 OK – nova roba snimljena (R40A).
- ST-02 OK – „Stavka sa šifrom 000002 već postoji.“
- ST-03 (u toku) – usluga R40U snimljena.
- ST-04 (u toku) – R40SB „Prati se po SB = DA“.
- ST-11 OK – MPC 234 → VPC 200,00 (PDV 17 %); VPC 100 → MPC 117,00.
- Zapažanja: forma cjenovnika (p28) ima „Odustani“; „Datum unosa“ cijene = 09:30 kad je lokalno 10:30 (UTC, OP-11); cjenovnik nema datum važenja (ST-08/ST-09 se ne mogu izvesti kako su opisani – cijena važi od datuma unosa).

## 12. Poslovni partneri (dio)
- PP-01 OK uz greške – pravno lice snimljeno; validacija „PIB mora biti jednak JIB-u bez prve cifre“ radi.
- PP-02 GREŠKA – JIB 1234567891235 (već postoji kod DJORIS DOBAVLJAČ) prihvaćen bez upozorenja; R40P1 snimljen.
- **GREŠKA (P1): izbor konta partnera nudi svaki konto dva puta** (npr. „202000 – Potraživanja od kupaca iz FBiH“ ×2, „432100“ ×2, „605200“ ×2); izbor prvog daje „Konto ne postoji u kontnom okviru.“, drugi prolazi. Korisnik ne može znati koji je ispravan.
- Šifra partnera se ne predlaže (prazno, obavezno).
- KPI na listi partnera („Aktivni klijenti 4“) se ne osvježi poslije snimanja novog partnera.
- PP-03 OK uz GREŠKU – za fizičko lice vide se Ime, Prezime, JMBG, Broj LK; konta su sakrivena. **GREŠKA (P1): fizičko lice se ne može snimiti** – sakrivena tabela konta ima prazan red i snimanje javlja „Konto je obavezno polje.“ (korisnik ne vidi tabelu). Test nastavljen tek kad je prazan red uklonjen iz modela.
- PP-04 DJELIMIČNO – 12 cifara: „JMBG mora imati 13 cifara.“ OK; **pogrešna kontrolna cifra (0101990710005, ispravno …008) prihvaćena** – GREŠKA. Partner R40F1.
- PP-05 GREŠKA – promjena tipa Pravno → Fizičko → Pravno na postojećem partneru briše Naziv i JIB bez upozorenja (PIB ostaje).
- PP-06 BLOKIRANO – forma partnera nema žiro račune (nema gdje dodati 2 računa i označiti glavni).
- PP-07 OK – pretraga po nazivu, JIB-u i JMBG-u. (Lista za fizičko lice piše „JIB 0101990710005“ – treba „JMBG“.)
- PP-08 **GREŠKA (P1, KRITIČNO)** – partner DJORIS TRANSPORT (imao narudžbenicu ND-0001/2026 i ugovor UG/0002/2025) obrisan bez provjere („Poslovni partner je obrisan.“). ND-0001/2026 i UG/0002/2025 sada nemaju partnera. Brisanje mora biti zabranjeno kad partner ima dokumente.

## 2. Ulazne fakture (dio)
- UF-01 OK – KUF/00008/2026 (R40-UF-001, R40P1, Roba, P1 2.900 + 493 = 3.393), status U pripremi.
- UF-02 OK – drugi unos „R40-UF-001“ za istog dobavljača: „Faktura ovog dobavljača sa brojem R40-UF-001 već je unesena (KUF/00008/2026).“ – blokira.
- UF-03 OK – Namjena Roba / Usluge snimljena i vidi se pri otvaranju.
- UF-04 OK – KUF/00009: P1 1.000/170 + R1 (bez prava na odbitak) 300/51 = 1.521.
- UF-05 OK – KUF/00010: R4 uvoz 500/85, polja JCI se pojavljuju tek za uvozni indikator; JCI broj i datum snimljeni.
- UF-06 OK (samo zaključavanje) – KUF/00008 „Faktura je snimljena. Faktura je zaključana.“ (bez potvrde).
- OP-09 OK uz napomenu – dvoklik na Snimi napravio samo jednu fakturu, ali forma je poslije prikazala „Nova ulazna faktura · Faktura je i ne može se mijenjati“ (prazan status, sva polja zaključana) dok se ne otvori ponovo.
- Zapažanje: KUF/00003 (stari) Bez PDV 100, PDV 17, Sa PDV 100 – zbir ne odgovara.

## 4. Veleprodaja (dio)
- Prijemnica PR/0004/2026/VP001 (R40A 10×80, R40B 10×150, R40SB 3×200), SB-R40-001…003 uneseni u dijalogu SB (4. SB odbijen).
- VP-02 OK – KALK/000003/2026/VP001: faktura 2.900 (cijena sa prijemnice) + prevoz 100 po vrijednosti → 27,59 / 51,72 / 20,69; nabavne 82,759 / 155,172 / 206,8967; marža 20,83 / 28,89 / 45 %; zaključena, prijemnica zaključena.
- VP-03 OK – faktura i zavisni trošak dodati u kalkulaciju, trošak raspoređen proporcionalno.
- Zapažanja: izbor ulazne fakture u novoj kalkulaciji ne nudi ništa dok se kalkulacija prvi put ne snimi („No results found.“ – i na engleskom); pretraga u izboru prijemnice po „PR/0004“ ne nalazi ništa; nabavna cijena sa 3 ili 4 decimale (82,759 / 206,8967); na prijemnici region „Serijski brojevi“ ne prikazuje unesene SB (kolona prazna, samo 3 / 3).
- VP-04 **GREŠKA (P1)** – KUF/00008 iz koje je napravljena zaključena KALK/000003 može se otključati (bez potvrde i bez provjere kalkulacije), izmijeniti osnovica 2.900 → 3.500 i snimiti; kalkulacija ostaje na 2.900. Vraćeno na 2.900 i ponovo zaključeno. Na zaključenoj fakturi vidi se dugme „Dodaj red“.

## 1. Izlazne fakture (dio)
- IF-01 OK – VP001, kupac R40P1 → KIF/00017/2026, U pripremi, tip cijene V (veleprodaja).
- IF-02 OK – R40A ×2 (VPC 100), R40B ×1 (200), usluga R40U ×1 (50): cijene iz cjenovnika 00V, iznosi i PDV odmah (450 / 76,50 / 526,50).
- IF-03 OK – promjena artikla na stavci (R40U → 000001) preračunava red; prikazuje se naziv indikatora „A1 - 17% izdate fakture…“, ne broj.
- IF-04 OK – rabat 10 % na R40B: 180 / 210,60; ukupno 430 / 73,10 / 503,10; PDV specifikacija A1 430 / 73,10 / 503,10.
- IF-05 OK – količina 50: „Na datum dokumenta (25.11.2026) raspoloživo je 10 - količina ne može biti veća.“
- IF-06 (prvi dio) OK – SB dijalog: nepostojeći SB odbijen („Nije raspoloživ… (npr. SB-NEPOSTOJI)“), SB-R40-001 dodat 1 / 1. Prikaz „0 / 1.00“ (na prijemnici „0 / 3“).
- IF-07 OK – zaključena uz potvrdu; vezana OTP-000005/VP001; stanje VP001 umanjeno.
- IF-08 OK – stavke zaključane fakture se ne mogu mijenjati.
- IF-09 OK – otključavanje, R40A 2 → 3, ponovo zaključeno: stanje R40A 7, R40B 9, R40SB 2 (vrijednost 579,31 / 1.396,55 / 413,79).
  - GREŠKA (P3): poslije ponovnog zaključavanja zbirovi pišu „Osnovica (bez PDV-a) (1)“, „PDV (1)“ i dodatno „Protivvrijednost u KM“ – umjesto oznake valute (BAM) prikazuje se ID valute.
- IF-06 (drugi dio) OK – na KIF/00018 SB-R40-001 (prodat na KIF/00017) odbijen; SB-R40-002 prihvaćen.
- IF-10 OK – storno KIF/00017 → KIF/00019/2026 (isti brojač, −830 / −971,10), OTP storniran, stanje vraćeno (R40A 10, R40B 10); potvrda opisuje posljedice. Napomena: storno faktura u koloni Naplata piše „Naplaćena“.
- IF-12 OK – KIF/00018 fizičkom licu R40F1: indikator B1 (neobveznik RS), 300 / 51 / 351, zaključena (OTP-000006). Štampa van kruga.
- IF-14 DJELIMIČNO – AV/0005/2026 (avans 100 + 17), KIF/00020 (R40A ×2 = 234) sa uračunatim avansom 58,50 → „Za uplatu 175,50“, nastao AVZ/0004/2026; Otvoreni avansi kupaca: AV/0005 zatvoreno 58,50, otvoreno 58,50 ✔. PDV specifikacija same fakture ne pokazuje umanjenje za avans (umanjenje je u AVZ dokumentu) – provjeriti da li je to očekivano; u tabeli uračunatih avansa na zaključenoj fakturi „Raspoloživo“ i dalje 117,00.
- IF-15 OK uz napomene – PR/0001/2026 (R40P2, R40B ×3 = 702) zaključen → „Napravi fakturu iz predračuna“ napravila KIF/00021/2026 (U pripremi, 600 / 702); predračun nije na listi faktura. Napomene: poslije klika dijalog se samo zatvori, bez poruke i bez otvaranja nove fakture; predračun i dalje „Zaključena“ (nema statusa „realizovan“ ni veze); na predračunu tekst „Faktura je zaključena…“.
- IF-16 **GREŠKA (P1)** – KO na osnovu KIF/00020: „Odnosi se na fakturu“ preuzima stavke (R40A −2, iznosi negativni, indikator „O6 - 17% obračunski PDV na odobrenja kupcima“), ali i Snimi i Snimi i zaključaj javljaju „PDV indikator nije izlazni indikator.“ – KO se ne može snimiti.
- IF-17 BLOKIRANO – nema KO za ovjeru (zbog IF-16).
- IF-19 OK – filter po kupcu R40P1: 5 dokumenata, Ukupno 250,00 / 292,50 = zbir pojedinačnih. Napomene: AV/0005 ima status naplate „Naplaćena“ iako uplate nije bilo (samo djelimično zatvaranje 58,50); na pregledu (p30) KPI „Nenaplaćeno – Dospjelo 93.600,00 (2 fakt.)“, a tabela „Dospjela potraživanja po kupcu“ ESSCOM 5 faktura 182.754,00 – brojevi se ne slažu (GREŠKA P2).
- IF-21 GREŠKA – ručna uplata: unos 1.000 na fakturu od 234 (za uplatu 175,50) prihvaćen bez upozorenja → „Naplaćena 1.000“; unos se sabira (dozvoljen i negativan −1.000). Kad je uplaćeno tačno 175,50 (iznos umanjen za avans) status ostaje „Djelimično“ – status naplate ne računa uračunati avans. Uplata kroz izvod nije testirana.
- IF-22 **GREŠKA (P1)** – KIF/00021 (u pripremi, ručno uplaćeno 100) obrisana dugmetom Obriši bez provjere uplate. Zaključane fakture nemaju Obriši (OK). Ručna uplata je dozvoljena i na fakturi u pripremi.
- IF-20 BLOKIRANO – UIO-KIF za Novembar 2026: tabela prazna, „Generiši KIF“ ne nudi nijednu fakturu („Nema pronađenih podataka.“) – vjerovatno traži proknjižene fakture, a knjiženje je van kruga. Treba ponoviti poslije knjiženja.
- IF-11, IF-13, IF-18 – Van kruga.
- UF-07 OK – KUF/00009 sa ručnom uplatom 500 nema dugme Obriši (dok IF-22 dozvoljava brisanje plaćene izlazne fakture).
- UF-08 OK (bez naloga) – storno KUF/00010 → KUF/00011 (isti brojač, −500 / −85), veze ORIG/STORNO. Dodatno: storno KUF/00008 koja je u kalkulaciji odbijen („Faktura je vezana za kalkulaciju – storniranje nije dozvoljeno…“) ✔ – ali otključavanje iste fakture je dozvoljeno (VP-04).
- UF-09 OK – „Primljeno knjižno odobrenje“ KUKO/00001/2026 vezano za KUF/00009 (−100 / −17), veza vidljiva u oba smjera. Provjere rade: KO na fakturu sa zatvaranjem avansa odbijeno; KO na fakturu u pripremi odbijeno („…samo na zaključenu fakturu“) – ali izbor „Odnosi se na“ nudi i nezaključene fakture. Izbor vezne fakture prepisuje njenu PDV specifikaciju sa pozitivnim iznosima (korisnik mora sam staviti minus).
- UF-10 OK – KUAV/00002/2026 (avans 200, P3) zaključen; KUF/00012 (1.000 + 170) „konačna, uračunati avansi“, zatvara 150 → KUAVZ/00002/2026; Otvoreni avansi dobavljačima: zatvoreno 150, otvoreno 50 ✔. (Avansi kupaca se prikazuju sa PDV-om, avansi dobavljača bez PDV-a – nejednako.)
- UF-11 DJELIMIČNO – ručna uplata 500 → „Djelimično“ ✔; uplata kroz izvod nije testirana.
- UF-12 NIJE TESTIRANO – „Preuzmi KUF“ preuzima iz vanjskog sistema.
- UF-15 BLOKIRANO – kao IF-20 (UIO traži knjiženje).

## 3. Materijalno (dio)
- MAT-01 OK – PST-000002/MAT0001: R40M 100×5, 000007 10×250, 000008 20×12,5 = 3.250, zaključen.
- MAT-02 OK – KUF/00013 (R40-UF-005, 600) + PR/0002/2026/MAT0001 (R40M 100×6) + prevoz 50 → KALK/000002/2026/MAT0001: nabavna 6,50 (6,00 + 0,50), zbir 650 = 600 + 50; nova prosječna 5,75 ((500 + 650) / 200). Potvrda zaključavanja sada govori o materijalu (R26 tačka 10 ispravljena).
- MAT-03 DJELIMIČNO – nova kalkulacija ne prima fakturu bez prijemnice („Prvo dodajte prijemnicu…“); KUF/00013 ima raspoloživo 0 – dvostruka upotreba provjerena u scenariju 5.
- MAT-04 OK (bez naloga) – IZD-000003/MAT0001 na MT 001: R40M 30 × 5,75 (prosječna) = 172,50.
- MAT-05 OK – količina 500 (stanje 200): količina vraćena na 0, snimanje „Količina mora biti veća od nule.“
- MAT-15 OK (bez naloga) – IZD-000003 otključan / zaključan, storniran → IZD-000004 („materijal se vraća na stanje“).
- MAT-06 OK – ISI-000003 (R40M 5 na Test Test, MT 001) i RSR-000001 (2 kom); kod RSR raspoloživo kod radnika = 5, količina 7 odbijena.
- MAT-07 DJELIMIČNO – REV-000001 (antena 3 na Test Test) i REVP-000001 (povrat 3, raspoloživo za povrat 3) OK; RSV / RSVP nisu rađeni.
- MAT-08 (prvi dio) OK – IOS-000005 (antena 2 × 250 = 500, MT 001, Ristanović). Donos OS – vidi OS-08.
- MAT-10 (prvi dio) OK – MPR-000002 R40M 10 → MAT001POM (raspoloživo 195). Prijem MPP nije urađen (traži prebacivanje na drugo skladište).
- MAT-11 OK – PDB-000001 R40M 5 po prosječnoj 5,75 (dobavljač R40P1; veza sa fakturom nije obavezna).
- MAT-17 OK – ZSA-000001 R40M 5 → 000008: PATCH 25 kom, prosjek 11,15 (250 + 28,75), vrijednost R40M umanjena 28,75.
- Stanje MAT0001 poslije svih dokumenata: R40M 175 × 5,75 = 1.006,25; antena 8 × 250; PATCH 25 × 11,15 – slaže se sa dokumentima.
- GREŠKA (P3): „Materijal i oprema → Stanje skladišta“ otvara se na skladištu VP001 (robno) umjesto izabranog MAT0001; mora se ručno promijeniti.
- MAT-12 OK – POP-000002/MAT0001 (5 artikala): „Prepiši knjigovodstveno“, R40M 170 (manjak 5 = −28,75), antena 9 (višak 1) → RIM-000001 zaključen (28,75), RIV-000002 u pripremi (unesena cijena 250, zaključen).
- MAT-16 OK uz napomenu – kartica R40M: PST 100 → PRI 100 → ISI −5 → MPR −10 → PDB −5 → ZSA −5 → RIM −5 = 170, vrijednost 977,50 = stanje. IZD-000003 i njen storno IZD-000004 se ne vide na kartici (provjeriti da li je namjerno).
- MAT-09 – vidi INV-03; MAT-13 – nije urađen; MAT-14 – vidi Trebovanja.

## 4. Veleprodaja (nastavak)
- VP-05 OK – OTP nastaje iz fakture (OTP-000005…8), u listi robnih dokumenata samo za pregled.
- VP-06 OK – „Predračun - rezervacija“ (PR/0002/2026, R40B 8, zaključen → REZ/0001/2026/VP001, rezervacija do 02.12.2026); nova faktura za R40B 5: „raspoloživo je 2“. Napomene: REZ nije mogao nastati dok se ne doda brojač REZ, a baner na listi faktura javlja samo IN (ne i REZ); ručno pravljenje REZ u robnim dokumentima daje „Dokument REZ nastaje kroz izlaznu fakturu“ – vrstu ne treba nuditi u izboru; rezervacija dobija broj iz brojača predračuna (PR/0002) a ne PRR.
- VP-07 BLOKIRANO – povrat od kupca ide kroz KO, a KO se ne može snimiti (IF-16).
- VP-08 OK – PVM-000002/VP001 (R40A 3 × 82,759 = 248,28) → UVM-000002/MP26 „Preuzmi“: 3 × MPC 140,40 = 421,20.
- VP-09 (prvi dio) OK – PMV-000002/MP26 (R40A 1 × 140,40), čeka prijem na VP001.
- VP-10 (MAT → VP / VP → MAT) – nije urađen.

## 5. Maloprodaja
- MP-02 OK – KIF/00022 iz MP26 fizičkom licu: cijena 120 bez PDV (MPC 140,40), indikator A5 gotovinski; PMP-000004/MP26. Napomena: sa načinom plaćanja „Gotovina“ faktura se ne može snimiti: „Smjena od 13.11.2026 nije zatvorena – zatvorite je prije novog računa.“ (stara otvorena smjena blokira gotovinsku prodaju); R40B koga nema u MP26 odbijen („raspoloživo je 0“).
- MP-05 OK – MPC R40A 140,40 → 154,44: NIVM-000003/MP26 automatski, 28,08 = 2 × 14,04.
- MP-06 OK – MPC R40SB (bez stanja u MP26) 351 → 386,10: cijena snimljena, NIVM nije napravljena (vrijednost 0).
- MP-07 OK – storno KIF/00022 → KIF/00023, PMP-000005 storno po 140,40 (cijena u vrijeme prodaje).
- MP-03, MP-04 – Van kruga (fiskalizacija / kasa).
- Zapažanje: u cijeni MP cjenovnika „Prosječna nabavna“ prazna, a marža ostaje 20 %.

### VP-11 / MP-08 Popis (nastavak)
- "Zaključaj više popisa" (POP-000001/MP26 + POP-000002/VP001): MP26 zaključen (RIM-000001/MP26, manjak 154.44) – OK. VP001 odbijen sa jasnom porukom: "Na skladištu postoje izlazni dokumenti u pripremi do datuma popisa (REZ/0001/2026/VP001)…" – kontrola radi (OK). **Napomena P3**: rezervacija (REZ) nije fizički izlaz – upitno da blokira popis; prvi pokušaj je vratio zastarjelu poruku umjesto rezultata.
- MP-08 (popis MP manjak → RIM): OK (RIM-000001/MP26 kreiran).
- VP-12 SB popis: ostala 2 SB (SB-R40-001, SB-R40-003) – OK.
- IF (dodatno) Predračun-rezervacija → faktura: PR/0002 → "Napravi fakturu iz predračuna" → KIF/00024/2026, rezervisana roba REZ/0001 prenesena na OTP-000009/VP001; Snimi i zaključaj OK. Ponovno fakturisanje spriječeno (dugme sakriveno, prikaz "Fakturisano: KIF/00024/2026") – OK. **P3**: lista predračuna nema kolonu/oznaku "Fakturisano" – status je i dalje samo "Zaključena".
- VP-11 nastavak: nakon fakturisanja rezervacije, "Snimi i zaključaj popis" bez osvježavanja → blokirano "Knjigovodstveno stanje skladišta na dan popisa se promijenilo… Osvježite popis" – OK (odlična kontrola). "Osvježi stanje" ažurira knjig. (R40B 10→2) i zadržava popisano – OK. Nakon ispravke popisano=1 → zaključen, RIM-000002/VP001 manjak 155.17 – OK.
- VP-11b (dodatno) Zaključavanje perioda popisom: nova PRI na VP001 sa datumom 24.11.2026 → "Na skladištu postoji zaključan popis POP-000002/VP001 na dan 25.11.2026. Dokument ne može imati datum prije datuma posljednjeg popisa." – OK.
- **P3** Prijemnica (PRI): skriveni tekst potvrde zaključavanja (P331_POTVRDA_ZAK) glasi "…a roba se skida sa stanja" – za ulazni dokument netačno (provjeriti prikazani dijalog).
- **P3** Lista "Novi dokument" na VP001 nudi i PMP (prodaja u maloprodaji), REZ i RIM/RIV – vrste koje se ne smiju/ne mogu ručno praviti na VP skladištu.
- VP-09 Prijem povrata iz MP (UMV): PMV-000002/MP26 prikazan "na čekanju", Preuzmi → UMV-000002/VP001 zaključen, cijena 82.759 (nabavna VP, ne MP 140.40) – OK. **P3**: dokument sa datumom = datum zaključenog popisa (25.11) dozvoljen – mijenja stanje na dan već zaključenog popisa.
- MP-11 Prodaja artikla bez MPC u cjenovniku (MP26, R40U): stavka se dodaje sa cijenom 0 bez ikakve poruke, faktura KIF/00025 se SNIMA; zaključavanje blokirano ("Stavke sa cijenom 0 ili količinom 0 se moraju ispraviti prije zaključavanja") → **DJELIMIČNO / GREŠKA P2**: očekivana jasna poruka pri dodavanju stavke. KIF/00025 obrisana (moja test).
- **P3** LOV artikla u stavci fakture prikazuje "No results found." prije nego što se pretraga izvrši (i na engleskom).
- **P3** Na MP26 trajno upozorenje "nije definisana numeracija za Internu fakturu (IN)".
- VP-14 / MP-10 Izvještaji (stanje na dan, kartica, rezultati popisa):
  - MP26 stanje: R40A 1 kom × 154.44 (UVM 3 − PMP 1 + storno 1 − PMV 1 − RIM 1 = 1) – OK, po MPC – OK.
  - VP001 stanje: R40A 6 (5 + UMV 1), R40B 1 (2 − RIM 1), R40SB 2 – OK.
  - **GREŠKA P1**: artikal 000003 ORACLE APEX licence na VP001 – kartica i "Stanje zaliha na dan" pokazuju stanje **1**, a popis POP-000002/VP001 (osvježen neposredno prije zaključavanja) pokazuje knjigovodstveno **3**, popisano 3, razlika 0. Popis je zaključen bez RIV od 2 kom → popis i stvarno stanje se ne slažu. Na kartici su svi dokumenti 000003 datirani 09.11. (isti dan kao POP-000001/VP001: RIM, OTP-000002, PVM-000001, UMV-000001) – sumnja na obračun knjig. stanja popisa koji ne uzima dokumente sa datumom ranijeg popisa.
  - **P2** Kartica 000003: OTP-000002 izlaz po 11,700 dok je prosjek nakon RIM-000001 bio 11,800 (23,600/2); vrijednost 1 kom ostaje 11,900 → prosječna cijena se ne poštuje pri izlazu (podaci iz R26 testa, 09.11.).
  - **P3** Izvještaji uvijek otvaraju skladište MP26 (globalno posljednje izabrano u drugom modulu) – pri promjeni izvještaja skladište se resetuje.

## 6. Osnovna sredstva (R40)
Napomena: OS-01, 06, 07, 10, 13, 14, 19, 21, 22, 26 i ODF su detaljno testirani 19.11. (dokument "Test R36f - Osnovna sredstva"); ovdje su ponovljeni samo ključni i testirane nove funkcije.
- OPS-0003/2026 (31.10.2026, "TEST R40 OPS nepotpun / umnožavanje"): 3 reda, klasa 25.1.3.
- OS-04 Ručni inv. broj (77) bez grupe → "Za ručni inventarni broj prvo izaberite klasifikacionu grupu." – OK.
- OS-02 Red bez MT i radnika → snimljen, red ostaje; panel "Šta još fali: Red 3: nema mjesta troška, zaduženog radnika" – OK.
- OS-03 "Snimi i zaključaj" onemogućeno dok je dokument nepotpun – OK.
- OS-01 Prazan inv. broj dodijeljen automatski – OK, ali **P3**: u istom snimanju prvi red dobio 19, a sljedeći 78 (max+1 poslije ručnog 77) – dvije različite logike numeracije; u tabeli dokumenta broj prikazan kao "0000000019" umjesto 25.1.3-00019.
- OS-05 Umnoži 5 kopija → "Napravljeno je kopija: 5.", nove stavke 79–83 sa istim podacima – OK.
- OS-07 Zaključan OPS-0003 → "sredstva su upisana u registar" – OK. **GREŠKA P2 (ponovljena, R36f #3)**: OPS sa datumom 31.10.2026 i dalje se zaključava iako je OAM 11/2026 zaključen.
- OS-11 Otpis (OOT-0005/2026) bez broja i datuma odluke → panel "Šta još fali: Otpis: unesite broj i datum odluke (zapisnika)", Snimi i zaključaj onemogućeno – OK.
- OS-12 Djelimičan otpis 30 % (način Procenat) na 25.1.3-…19 (NV 1.200): stavka NV 360,00, "Procenat 30.00 %", gubitak −360,00; zaključen poslije unosa odluke R40-ODL-1 – OK (registar provjeren niže).
- **P2** Inventarni brojevi u LOV-u / registru se prikazuju kao "0000000019", "0000000005" bez prefiksa klase; sredstva iz R36f testa (E 25.1.1-00006, C 25.1.2-00009) sada se vide kao 0000000005 i 0000000008 – provjeriti da li je prikaz ili se broj promijenio.
- OS-12 registar: 0000000019 NV 840,00 (1.200 − 30 %), Aktivno, U upotrebi – OK.
- **GREŠKA P2 (OS-01)**: automatski inv. broj NIJE "po grupi" – nova sredstva dobijaju globalni 10-cifreni broj (0000000019, 0000000078…), dok stara iz R36f imaju format klase (25.1.1-00006, 25.1.2-00009). Registar za nova sredstva ne prikazuje broj u formatu grupe. Ručni broj 77 sa izabranom grupom 25.1.3 snimljen kao 0000000077 (bez prefiksa grupe).
- **GREŠKA P1 (OS-15)** Reklasifikacija ORK-0001/2026 (0000000077 iz 25.1.3 Monitori u 29.1.1 Stolice, odluka R40-ODL-2): "Snimi i zaključaj" → "Došlo je do neočekivane greške … referentni broj: CORP-20261125-0000002181", ponovljeno: CORP-20261125-0000002182; i sa grupom 25.1.2 Notebook: CORP-20261125-0000002183 – greška nije vezana za ciljnu grupu. Dokument ostaje u pripremi. Zaglavlje pokazuje "nabavna 0.00" a tabela 1.200,00 (P3). U izboru nove grupe nudi se i trenutna grupa (P3).
- OS-16 Razdvajanje ORS-0001/2026 (izvor 0000000078, NV 1.200, opcija "Zatvara se (zbir dijelova = 100 %)"):
  - bez novih sredstava → "dodajte najmanje dva nova sredstva" – OK;
  - 60 % + 30 % → "zbir dijelova … različit od 100 % (90.00 %)", zaključavanje onemogućeno – OK; **P3**: drugi red istovremeno prikazuje NV 480 (ostatak = 40 %) iako je upisano 30 %;
  - 60 % + 40 % → zaključen; NV 720 / 480; MT, radnik i datum preuzeti sa izvora – OK.
  - **P3** Inventarni brojevi novih sredstava (84, 85) troše se već pri snimanju dokumenta u pripremi.
- OS-17 Spajanje OSJ-0001/2026 (0000000079 + 0000000080, NV 1.200 + 1.200): bez sredstava → "izaberite najmanje dva sredstva" i "unesite podatke novog sredstva" – OK; novo "TEST R40 OSJ spojeno" NV 2.400,00, datum aktivacije 31.10.2026 (najraniji) – OK; zaključen – OK.
- **GREŠKA P1 (OS-18)** Storno OSJ-0001/2026 → "Sredstvo TEST R40 OS1 bez inv je zatvoreno - prvo stornirajte dokument zatvaranja." – a dokument zatvaranja je upravo taj OSJ. Spajanje se ne može stornirati (provjera zatvorenosti izvornih sredstava ne isključuje sam dokument koji se stornira).
- **GREŠKA P1 (OS-18)** Storno ORS-0001/2026 → ista greška: "Sredstvo TEST R40 OS3 bez MT i radnika je zatvoreno - prvo stornirajte dokument zatvaranja." Razdvajanje se ne može stornirati. **P3**: na zaključenom ORS polje "Sredstvo koje se razdvaja" je prazno, a "Vrijednosti izvornog sredstva" pokazuju nabavna 0.00.
- OS-18 Storno OOT-0005 (djelimičan otpis) → OOT-0006/2026, registar 0000000019 vraćen na NV 1.200 – OK.
- OS-25 Pretraga registra po starom inv. broju "STARI-R40" → samo 0000000078 – OK; filteri Nadređena grupa i Donirano postoje.
- Registar poslije ORS/OSJ: 78, 79, 80 Zatvoreno (NV 0), 84 = 720, 85 = 480, 86 = 2.400 Aktivno – OK.
- OS-20 Obračun za tekući mjesec 11/2026 (25.11.): forma upozorava "Obračun se može zaključiti tek kad mjesec završi (od 30.11.2026)"; probni obračun OAM-0006 (183,89) moguć, zaključavanje odbijeno "Obračun za 11.2026 nije dozvoljen - mjesec nije završen" – OK. OAM-0006 obrisan.
  - Napomena: OAM-0001 (11/2026, iz R36f testa, zaključen 19.11. – prije ove kontrole) i OAM-0003 (12/2026) su u međuvremenu stornirani (OAM-0005, OAM-0004) – nije moje.
  - Iznosi u probnom obračunu: monitor 1.200/60 = 20,00; I monitor (1.200 − rezidualna 100)/36 = 30,56 – OK.
  - **GREŠKA P2**: sredstva nastala razdvajanjem/spajanjem 25.11. (84, 85, 86, datum aktivacije 31.10. preuzet sa izvora) NISU u obračunu za 11/2026, a izvorna (78, 79, 80) su zatvorena 25.11. → amortizacija za novembar za 3.600 KM nabavne vrijednosti se gubi.
- OS-27 Zatvaranje godine (p296): 2025 → odbijeno "U 2025. godini ima dokumenata u pripremi: OPS-0001/2025" (tuđi dokument – nisam dirao); izbor 2026 → "Prvo zatvorite 2025. godinu." – kontrole rade (OK). Samo zatvaranje / blokada izmjena / poništenje: **BLOKIRANO** (potreban OPS-0001/2025 riješiti; nije moj podatak).

## 7. Investicije u toku (R40)
- INV-01 Novi projekat: bez org. cjeline → "Tip projekta, organizaciona cjelina, mjesto troška i odgovorna osoba su obavezni" – OK; MT 001 (već ima aktivni projekat P0001) → "Mjesto troška već ima drugi aktivni projekat…" – OK (dobra kontrola); sa MT 002 snimljen **P-0001** "TEST R40 investicioni projekat", investicioni broj (Novo OS, 25.1.3), "Otvori projekat" → Otvoren – OK.
  - **P3** Šifra auto = "P-0001", a postojeći projekat ima "P0001" – različit format, lako zamijeniti.
- INV-02 Raspodjela ulazne fakture (IRF): **BLOKIRANO** – faktura se pojavljuje na projektu tek kad je proknjižena na prelazno konto investicija u toku (knjiženje je van kruga testa). Isto važi za INV-04/05/06/07/09/12 koji zavise od salda projekta iz faktura – testirani samo dio sa materijalom (IIN).
- INV-03 / MAT-09 Izlaz materijala na investiciju IIN-000001/MAT0001 (R40M 2 kom × 5,75 = 11,50, projekat P-0001) – zaključen; na "Pregled dokumenata projekta" vidi se 11,50 Neraspoređen – OK. **P3** datum IIN je samo za prikaz (uvijek današnji) – ne može se unijeti datum izlaza.
- INV-04 Raspodjela izlaza IRI: iznos 15,00 > 11,50 → snimljeno, ali zaključavanje odbijeno "vrijednost 11.50, raspoređeno 15.00 - izlaz se raspoređuje u cijelosti" – OK (P3: provjera tek na zaključavanju); sa 11,50 → IRI-0001/2026 zaključen "troškovi su na investicionim brojevima" – OK.
- INV-10/11 Registar investicija u toku (p388): I0000000001 · P-0001 · 11,50 · Otvoren; kartica investicije pokazuje IRI-0001 – OK. Pregled investicija (p391): P-0001 u toku 11,50, neraspoređeno 0 – OK. "Sredstva u pripremi" u OS (p297) na dan 25.11. → "Nema sredstava u pripremi" iako investicija u toku iznosi 11,50 → **GREŠKA P2 (INV-11 / OS-28)**: iznosi u dva modula se ne slažu.
- INV-06/07/08/09/12 (ITP, IKO → ODI, IOT/IPR, storno kolaudacije): **NIJE IZVRŠENO** – u UI-u (projekat p381, registar p388, pregled p391, dokumenti p386) nisam našao ulaz za tehnički prijem / kolaudaciju; projekat nudi samo "Završi / Obustavi / Vrati u pripremu". Treba potvrditi gdje se pokreće.

## 9. Narudžbenice (R40)
- NAR-01 Nova narudžbenica dobavljaču R40P1 sa 3 stavke → NAR/0005/2026 u pripremi, iznosi tačni (10 + 10 + 50) – OK. (Obrisana nakon testa.)
- NAR-02 Negativna cijena → "Unesite cijenu (0 ili veću)" – OK; rok isporuke prije datuma → "Rok isporuke ne može biti prije datuma narudžbenice" – OK. **P3**: količina 0 se ne odbija nego se tiho pretvara u 1.
- **P3** Format brojeva narudžbenica nije ujednačen: NAR/0004/2026, ND-0002/2026, NK-0001/2026.

## 8. Ugovori (R40)
- UG-02 Kraj ugovora prije početka → "Kraj ugovora ne može biti prije početka." (zajedno sa porukama za obavezna polja) – OK. Ugovor nije snimljen.
- **Posljedica PP-08 (P1)**: UG/0002/2025 i aneks UG/0002-1/2025 u listi ugovora imaju PRAZNU kolonu Klijent (partner DJORIS TRANSPORT obrisan) – potvrđeni "siročići".
- **P3** Ugovori iz 2026. nose broj sa godinom 2025 (UG/0002/2025, period od 09.11.2026).
