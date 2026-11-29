# Katalog ERP test slučajeva – Finansije v2 (krug 29.11.2026)
Izvor: tipični test slučajevi modernih ERP sistema (SAP B1 / Dynamics 365 BC / Odoo / Pantheon) prilagođeni aplikaciji. Van kruga: knjiženje (nalozi, GK), budžet, fiskalizacija, štampa/slanje.
Test podaci: oznaka „TEST R50“.

## A. Opšte (svi moduli)
- A01 Validacija datuma: nepostojeći datum (31.02.), datum u budućnosti (> 1 god.), datum u zatvorenoj godini.
- A02 Granične vrijednosti brojeva: 0, negativno, 15+ cifara, 3+ decimale, tekst u numeričkom polju, razmak/zarez kao separator.
- A03 Obavezna polja: snimanje praznog obrasca → jasna poruka na našem jeziku, bez ORA- teksta.
- A04 Specijalni znakovi i dugi tekstovi: Đ/ž/ć, apostrof ('), navodnici, < > &, 4000+ znakova u napomeni (XSS / SQL escape).
- A05 Istovremena izmjena (2 taba) – zaštita od izgubljenog ažuriranja.
- A06 Dupli submit (dvoklik) – bez duplikata.
- A07 Napuštanje forme sa nesnimljenim izmjenama – upozorenje.
- A08 Pretraga / filter / sortiranje / paginacija na listama; pretraga sa dijakritikom i bez nje.
- A09 Izvoz liste (CSV/Excel) – brojevi i datumi ispravni.
- A10 Revizijski trag: ko i kada je kreirao / mijenjao / zaključio dokument.
- A11 Numeracija: bez rupa i duplikata; brisanje u pripremi; nova godina.
- A12 Direktan URL na tuđi / nepostojeći ID (manipulacija parametrom) – bez curenja podataka, uredna poruka.
- A13 Prava pristupa i meniji (samo ono što korisnik smije).
- A14 Performanse: lista sa svim podacima < 3 s; nema „Processing…“ zaglavljivanja.
- A15 Responsivnost (uski ekran).

## B. Matični podaci
- B01 Partner: duplikat JIB/PIB/JMBG/naziva, kontrolne cifre, format IBAN-a / žiro računa, e-mail format.
- B02 Partner: deaktivacija (blokiran partner se ne nudi u novim dokumentima), brisanje sa dokumentima.
- B03 Kreditni limit / blokada kupca zbog dugovanja (ako postoji).
- B04 Stavka: duplikat šifre, promjena JM poslije prometa, promjena „prati SB“ poslije prometa, brisanje sa prometom, deaktivacija.
- B05 Stavka: PDV stopa / indikator – promjena utiče samo na nove dokumente.
- B06 Cjenovnik: cijena 0, negativna, više cijena za isti artikal, valuta, istorija cijena.
- B07 Skladište / prodajno mjesto: duplikat šifre, brisanje sa prometom, deaktivacija.
- B08 Valute i kursna lista: kurs na datum dokumenta, nedostajući kurs, preračun u KM.

## C. Prodaja (izlazne fakture, predračuni, avansi, KO)
- C01 Faktura u stranoj valuti (EUR): kurs, protivvrijednost, PDV u KM.
- C02 Zaokruživanje: 3 × 0,333; rabat 33,333 %; zbir stavki vs zbir PDV specifikacije.
- C03 Količina sa decimalama za komadne JM.
- C04 Rabat > 100 %, negativan rabat.
- C05 Datum valute prije datuma fakture.
- C06 Faktura blokiranom / neaktivnom kupcu.
- C07 Prodaja ispod nabavne cijene (upozorenje marže).
- C08 Prodaja više od stanja (negativne zalihe), prodaja usluge bez stanja.
- C09 Izmjena kupca na fakturi sa stavkama (indikator PDV se preračunava).
- C10 KO veće od fakture; KO na stornirani dokument; drugi KO na istu fakturu preko iznosa.
- C11 Avans: uračunavanje više od raspoloživog, na drugog kupca, storno fakture sa uračunatim avansom.
- C12 Predračun: istekla rezervacija (datum < danas), izmjena predračuna poslije fakturisanja.
- C13 Uplata: djelimična / višestruka / preplata / storno uplate; status naplate.
- C14 Storno fakture sa uplatom; storno storna.
- C15 Izmjena zaključene fakture direktnim URL-om / preko IG.

## D. Nabavka (ulazne fakture, narudžbenice, kalkulacije)
- D01 Duplikat broja dobavljača (isti broj kod drugog dobavljača – dozvoljeno).
- D02 Ulazna faktura u stranoj valuti, kurs, zavisni troškovi u valuti.
- D03 Faktura bez stavki / sa iznosom 0.
- D04 Narudžbenica → prijem djelimično → ostatak → zatvaranje; prijem preko naručene količine (dozvoljeno odstupanje %).
- D05 Kalkulacija: negativna marža, zavisni trošak bez osnovice, dvostruka upotreba fakture / prijemnice.
- D06 Povrat dobavljaču više od primljenog.

## E. Zalihe (robno / materijalno)
- E01 Negativno stanje: izlaz veći od stanja na datum (unazad datiran izlaz kad je stanje kasnije).
- E02 Unazad datiran ulaz poslije izlaza – preračun prosječne cijene.
- E03 Međuskladišni prenos na isto skladište; prenos neaktivnom skladištu.
- E04 SB: dupli SB pri prijemu, prodaja istog SB dvaput, povrat SB.
- E05 Popis: dva otvorena popisa za isto skladište na isti dan; izmjena zaključenog popisa.
- E06 Storno dokumenta čija je roba već izdata (stanje bi otišlo u minus).
- E07 Izvještaj stanja na raniji datum = kartica.

## F. Osnovna sredstva / investicije
- F01 Nabavna vrijednost 0 / negativna; ispravka > nabavne; vijek 0.
- F02 Otpis dvaput istog sredstva; prenos zatvorenog sredstva.
- F03 Amortizacija preko pune otpisanosti (ne smije ispod 0 / rezidualne).
- F04 Duplikat inventarnog broja.

## G. Ugovori / narudžbenice / trebovanja
- G01 Ugovor: istekao ugovor u novoj fakturi; fakturisanje preko vrijednosti; aneks.
- G02 Trebovanje: odobravanje sam sebi, realizacija preko trebovane količine, djelimična realizacija.

## H. Izvještaji i pregledi
- H01 Zbirovi u izvještajima = zbir dokumenata; filteri po periodu (granični dani 01. i 31.).
- H02 KPI na početnim stranama = detaljni pregled.
