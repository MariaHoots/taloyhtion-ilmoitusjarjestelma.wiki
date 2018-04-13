# Taulut

## tij_users
```
Nimi              Options            Kommentti
id                PK INT NOT NULL
id_flat           FK INT             Linkittää userin asuntoon
email             Text NOT NULL      (= username =login)
password          Text NOT NULL      Totaalisesti encryptattu
first_name        Text
last_name         Text
phone             Text
role              Int NOT NULL       1 = admin (isännöitsijä)
                                     2 = huoltomies
                                     3 = asukas
last_login        date
billing_address   Text
zip               Text
city              Text
```
## tij_notifications
```
Nimi              Options            Kommentti
id                PK INT NOT NULL
id_user           FK INT NOT NULL    tij_users key (ilmoittajan id)
id_taloyhtiot     FK INT NOT NULL    tij_taloyhtiot key
id_kuitattu       FK INT             Kuka kuittas
luettu_id         text?              Kuka lukenut, tarviiko?
lahetetty         date
luettu            date
message           text
otsikko           text
ilmoitustyyppi    INT NOT NULL       Hardcoded in Helper.js 

    1 Vikailmoitus (H)
    2 Avaimet (H)
    3 Autopaikat (H)
    4 Saunavuorot (H)
    5 Lähtöilmoitus (I)
    6 Vastikeasiat (I)
    7 Häiriöilmoitus (I)
    8 Reklamaatio (I)
    9 Muu palaute (I)
    10 Yhteydenotto (I) (H)  

kuvaus            Text               teksti
kuitattu          date
kuitattu_viesti   text               Kuittaajan huomautus?
status            int                0 = poistettu
                                     1 = lukematon
                                     2 = luettu
                                     3 = aloitettu
                                     4 = keskeytynyt
                                     5 = valmis
```
## tij_housing_comp
```
Nimi              Options            Kommentti
id                PK INT NOT NULL
name              Text
address           Text
zip               Text
city              Text
business_id       Text
```
## tij_taloyhtiot
```
Nimi              Options            Kommentti
id                PK INT NOT NULL
id_huoltoyhtiot   FK INT             huoltoyhtiöID
nimi              Text
laskutusosoite    Text
postinumero       Text
postitoimipaikka  Text
ytunnus           Text
```
## tij_houses
```
Nimi              Options            Kommentti
id                PK INT NOT NULL
id_housing_comp   FK INT NOT NULL    taloyhtioID
address           Text
zip               Text
```
## tij_flats
```
Nimi              Options            Kommentti
id                PK INT NOT NULL
id_houses         FK INT NOT NULL    taloID
flat_number       Text
stairway          Text
```




