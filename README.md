# Demoniääni

Selaimessa toimiva äänenmuunnin puheeseen ja lauluun. Pääefekti on saatanallinen riitasointu: oma ääni soi samaan aikaan tritonuksen, oktaavin ja pienen sekunnin päässä itsestään, kuin pahaenteinen kuoro. Mukana on myös auto-tune, puhelin, megafoni, radiopuhelin, robotti, sävelkorkeuden muutokset, tuplaus, viive, lo-fi ja muita tehosteita. Käyttöliittymä on yhden ruudun laite: esiasetukset vetovalikossa, säädöt kiertonupeissa.

**Käytä tästä:** https://jussinasi.github.io/demoniaani/

## Mitä sillä voi tehdä

- **Kuuntele livenä** kuulokkeilla, efekti päällä.
- **Nauhoita** otto. Ääni tallentuu puhtaana ja efekti lisätään vasta toistossa ja viennissä, joten samaa ottoa voi kokeilla millä tahansa asetuksella.
- **Lataa äänitiedosto**, esimerkiksi DAWista viety vokaali, ja käsittele se.
- **Tallenna** tulos WAV- tai MP3-tiedostona.
- **Auto-tune**: valitse sävellaji ja asteikko (kaikki, duuri, molli). Täysillä korjaus on välitön ja robottimainen, pienemmällä luonnollisempi.
- **Omat asetukset**: säädä nupeilla ja tallenna asetus omalla nimellä. Asetukset säilyvät selaimessa.

## Esiasetukset

| Ryhmä | Asetukset |
|---|---|
| Demoni | Saatanallinen, Tritonus, Musta rukous, Symbiootti, Demoni, Peto, Riivattu, Kummitus |
| Auto-tune | Kova auto-tune, Trap-autotune, Luonnollinen viritys, Auto-tune + oktaavi, Demoni-autotune |
| Sävelkorkeus | Syvä, Tosi syvä, Korkea, Orava, Oktaavituplaus, Tuplaus, Harmonia (kvintti) |
| Hahmot ja laitteet | Puhelin, Megafoni, Radiopuhelin, Robotti, Alien, Kone, Veden alla |
| Musiikki | Puhdas, Lo-fi, Slapback, Viive, Stadion, Luola |

## Puhelimeen sovellukseksi

Avaa linkki Androidin Chromessa, salli mikrofoni ja valitse valikosta **Lisää aloitusnäytölle**. Sovellus aukeaa silloin omaan ikkunaansa ilman selaimen palkkeja.

## Vinkit

- Livekuunteluun kuulokkeet, muuten kaiutin kiertää mikrofoniin. Langalliset ovat parhaat, Bluetooth lisää viivettä.
- Lauluihin paras tapa on nauhoittaa puhdas vokaali ja viedä se tästä WAV-tiedostona DAWiin.

## Nupit

Vedä nuppia ylös tai alas, rullaa hiirellä tai käytä nuolinäppäimiä. Tuplaklikkaus palauttaa oletusarvon.

## Tekniikka

Yksi HTML-tiedosto, ei palvelinta eikä asennusta. Ääni käsitellään kokonaan selaimessa Web Audio API:lla, eikä mitään lähetetä minnekään. Sävelkorkeuden muutos tehdään viivelinjoihin perustuvalla pitch shifterillä, jota on neljä rinnakkain harmonioita varten. Auto-tune tunnistaa sävelkorkeuden autokorrelaatiolla ja korjaa sen lähimpään asteikon säveleen. MP3-vienti käyttää [lamejs](https://github.com/zhuker/lamejs)-kirjastoa.

Paikallisesti: avaa `index.html` Chromessa.
