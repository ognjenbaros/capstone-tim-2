# Šta smo dobili od klijenta

> Popunjava se na Času 40 (vežba 1), a odgovori klijenta posle sastanka. Ispod svakog naslova je jedna rečenica o tome šta tu piše; obrišite je kada deo popunite.

## Popis

| Izvor | Fajlova | Period | Redova | Jedan red je | Ključ, i da li je jedinstven |
|---|---|---|---|---|---|
| porudzbine (JSON) | 60 | 2024-01-01 do 2024-02-29 | 79174 porudžbine, 712016 stavki | jedna porudžbina (posle `explode`); fajl je jedan dan | `broj`, jedinstven: da (nema praznih ni ponovljenih) |
| reklamacije (JSON Lines) | 65 | 2024-01-01 do 2024-03-05 | 11285 | jedno stanje reklamacije (unos ili izmena) | `id`, jedinstven: ne (ponavlja se 2 do 3 puta) |
| proizvodi (CSV, `;`) | 1 | nema (katalog) | 132 | red u katalogu (varijanta proizvoda) | `id`, nije jedinstven (126 različitih na 132 reda) |
| dostave januar i februar (CSV) | 59 | 2024-01-01 do 2024-02-28 | 187006 | dostava | `delivery_id`, nije jedinstven (186265 različitih) |

## Nalazi


### Porudžbine
- Polje za količinu je u januaru `kol` (374060 stavki), a u februaru `kolicina` (337956 stavki). U `refined` se spajaju u jednu kolonu.
- Telefon kupca je u januaru u polju `tel`, a u februaru u `telefon`. U `refined` se spajaju u jednu kolonu.
- `ukupno` = zbir `cena × količina` minus `popust`, slaže se za svih 79174 porudžbina. Cene u stavkama su pre popusta, a `popust` je iznos.
- 6349 porudžbina (8%) nema `kupac.id` (januar 3336, februar 3013), na primer P-2024-0063347.
- Svih 78004 isporučenih porudžbina ima popunjeno `dostava`, a nijedna od 1170 otkazanih.
- `status` ima 2 vrednosti (isporučena, otkazana), a `placanje` 3 (kartica, pouzeće, vaučer). Popust ima 79137 od 79174 porudžbina.
- Mejl je prazan kod 27664 porudžbine (35%), a napomena kod 74139 (94%).
- Od 12372 kupaca, 2838 (23%) ima više od jedne adrese. U `refined.kupci` treba izabrati koja važi (predlog: poslednja po datumu porudžbine).
- Nijedan kupac nema dva različita mejla (ne računajući prazne i velika/mala slova).

### Reklamacije
- 11285 redova je 4715 različitih reklamacija, a 4399 ima više redova (na primer R-003793). Nema potpuno istih redova. U `refined` ide poslednje stanje po `id`.
- `kategorija` ima 24 načina pisanja za 7 kategorija (broj redova): kašnjenje 3353, oštećenje 2657, kvalitet 896, nedostaje artikal 851, pogrešan artikal 812, kurir 545, naplata 169.
- `kategorija` je prazna u 2002 reda (18%), a `porudzbina` u 2380 (21%).
- `status`: nova 4715, rešena 3373, u obradi 2171, odbijena 1026. `resenje` postoji samo kod rešenih (povraćaj 2643, kupon 730) i odbijenih.
- Po reklamaciji (poslednje stanje): kašnjenje 1504, oštećenje 1198, bez kategorije 550, kvalitet 400, nedostaje artikal 372, pogrešan artikal 366, kurir 244, naplata 81.
- Oštećene, nepotpune i pogrešne porudžbine su 1936 od 4715 reklamacija (41%), a 419 od njih nema upisan broj porudžbine.
- 994 reklamacije (21%) nemaju upisan broj porudžbine.

### Proizvodi
- Opis sadrži prelom reda unutar teksta, pa se fajl čita sa `multiLine`. Bez toga se dobije 135 redova umesto 132.
- 6 `id` vrednosti ima po dva reda (1006, 1087, 1097, 1101, 1140, 1145). Redovi se razlikuju u pakovanju, a kod nekih i u nazivu, poreklu ili pisanju tipa. Na primer 1006: 950 g iz Srbije i 1 l iz Italije.
- `tip` ima 29 načina pisanja za 14 tipova (velika i mala slova, bez kvačica, razmak na kraju), na primer `Kućna hemija` i `KUĆNA HEMIJA `. U `refined` se normalizuje.

### Dostave
- 741 `delivery_id` se pojavljuje dva puta (187006 redova, 186265 dostava), na primer 30022.
- 109639 dostava (59%) nema porudžbinu u izvozu.
- Od 741 ponovljenih `delivery_id`, 704 su identični redovi, a 37 se razlikuje (kod 2 se razlikuje `courier_id`).
- `order_value` se razlikuje od `ukupno` za 301 od 76626 uparenih porudžbina (0,4%).
- 1378 isporučenih porudžbina nema dostavu u dnevnim fajlovima: 1358 je od 29.02. i 20 od 28.02, a dnevne dostave idu do 28.02.
- U dostavama postoje 3 različita `courier_id`.

## Veze


| Veza | Ukupno | Nađeno par | % |
|---|---|---|---|
| porudžbine → dostave | 78004 | 76626 | 98% |
| dostave → porudžbine | 186265 | 76626 | 41% |
| stavke → proizvodi | 712016 | 709357 | 99,6% |
| proizvodi → stavke | 126 | 120 | 95% |
| reklamacije → porudžbine | 4715 | 3721 | 79% |
| porudžbine → reklamacije | 79174 | 3631 | 4,6% |

## Pitanja za klijenta

 # | Pitanje | Odgovor klijenta | Šta zbog toga radimo |
|---|---|---|---|
| 1 | 994 reklamacije (21%) nemaju broj porudžbine, na primer R-000002. Kako da ih vežemo za porudžbinu? | Operater ga nije uneo, a nekad ga je upisao u tekst. Ostale ne mogu da povežu. | Broj tražimo u tekstu; ostale vodimo kao nepovezane. |
| 2 | 4399 reklamacija ima više redova, na primer R-003793. Da li uvek važi poslednja verzija? | Svaka izmena pravi nov red. Važi poslednji. | U `refined` ide poslednji red po `id`. |
| 3 | Za 2659 januarskih stavki nema proizvoda u katalogu, na primer BK-1025 (Novogodišnji paket slatkiša, 910 stavki). Da li su to sezonski proizvodi izbačeni iz kataloga i koji im je tip? | Novogodišnji asortiman, povučen 10. januara i obrisan iz kataloga. | Stavke zadržavamo; tip označavamo kao novogodišnji asortiman. |
| 4 | Reklamacija nema polje za proizvod. Kako da znamo koji je od naručenih proizvoda oštećen, pogrešan ili nedostaje (1936 reklamacija)? | bez odgovora | Proveravamo da li se proizvod pominje u tekstu. |
| 5 | Za 301 porudžbinu `ukupno` se razlikuje od `order_value`, na primer P-2024-0000128. Koji iznos je tačan? | Kupac je telefonom dodao artikal. Važi iznos iz porudžbine. | Koristimo `ukupno`, ne `order_value`. |
| 6 | 6349 porudžbina (8%) nema id kupca, na primer P-2024-0063347. Da li su to kupci bez naloga? | Gost, poručio je bez naloga. Ne zna se da li je isti gost poručio više puta. | Porudžbine gostiju zadržavamo bez `kupac_id`. |
| 7 | 2838 kupaca ima više adresa, na primer kupac 10000. Da li je to preseljenje ili više adresa za dostavu? | To je adresa na koju je roba otišla; kupac može poručiti i na drugu. | Adresa je podatak porudžbine, ne kupca. |
| 8 | 550 reklamacija (12%) nema kategoriju, na primer R-000009. Da li je određujemo iz teksta ili ih vodimo kao nepoznate? | bez odgovora | Predlog: `nepoznato`, ne nagađamo. |
| 9 | 6 šifara ima po dva različita proizvoda u katalogu, na primer 1006 (950 g i 1 l). Koji red važi i od kada? | Od 1. februara pakovanje je manje. Stari red nije obrisan; važi manji. | Od 01.02. manje pakovanje, za januar veće. |
| 10 | Za 109639 dostava (59%) nema porudžbine, na primer 1. Gde su te porudžbine? | Telefonske i partnerske porudžbine ne ulaze u KorpaShop, o njima nema podataka. | Izveštaj pokriva samo porudžbine iz aplikacije. |

## Otvorena pitanja

## Otvorena pitanja

> Ono na šta klijent nije odgovorio, a utiče na tabele. Dok je pitanje ovde, niko ne nagađa odgovor: ni član tima, ni AI alat.

- Reklamacija nema polje za proizvod: kako znamo koja je stavka oštećena, pogrešna ili nedostaje?
- Šta je kurirska služba: da li je to `courier_id` (3 vrednosti) i gde su nazivi?
- Šta radimo sa reklamacijama bez kategorije (550)?
- Zašto se 741 `delivery_id` ponavlja i koji red važi kod 37 različitih?


