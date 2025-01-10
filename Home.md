# OSTicket-sovellus

_OSTicket on palvelupyyntöjen hallintaa tarkoitettu avoimen lähdekoodin sovellus. Se asennetaan Linux-virtuaalikoneeseen._

# Hyper-v virtuaalikone

Palvelupyyntöjen hallintajärjestelmä asennetaan **Debian 12** - virtuaalikoneeseen. Hyper-V koneen asetukset ilmenevät seuraavasta taulukosta:

| Asetus| Arvo |
|---|---|
RAM | 4GB
CPU/ydin | 3kpl
Levytila | 20 GB
Verkkoliitäntä | NatSwitch
Secure Boot | Microsoft  UEFI Certificate Authority
Kiintolevy | Helpdesk.vhdx
DVD-asema | `M:/lnx/debian-12.7.0-amd64-netinst.iso

![image](https://github.com/user-attachments/assets/28367672-0e23-4032-9507-dc3a369803b1)

Nimetään virtuaalikone (1) valitaan tallennus hakemisto (2) painetaan next (3).

![image](https://github.com/user-attachments/assets/f7c02b36-3317-44aa-b9a1-410e07164547)

Nykyaikaiset käyttöjärjestelmät kannattaa määritellä 2.sukupolven virtuaalikoneiksi (Generation 2).

![image](https://github.com/user-attachments/assets/6a27daa8-d7d8-45b1-87c5-ff9ca4c35eef)

Määritellään tarvittavan keskusmuistin minimimäärä ja mahdollistetaan dynaaminen muistin kasvatus. Tarkista aina asennettavan järjestelmän dokumentaatiosta  minimivaatimukset tai suositukset.


![image](https://github.com/user-attachments/assets/ef052955-85d8-4347-91ec-6b1ca09aee71)

Valitaan tarkoitukseen soveltuva virtuaalikytkin . `Bridged` - verkko mahdollistaa virtuaalikoneen kytkemisen suoraan todelliseen lähiverkkoon. Virtuaalikoneelle on silloin annettava oikeassa verkossa toimivat IP-asetukset. `NatSwitch` mahdollistaa sen, että virtuaalikoneella on jokin muu kuin oikean verkon IP-osoite. Kun kone liikennöi intternettiin, sen IP-osoitteen tilalle annetaan oikean koneen IP-osoite. `Default switch`-asetusta voi kokeilla, mikäli `NatSwitch`-asetuksella ei saa yhteyttä internettiin.

![image](https://github.com/user-attachments/assets/96000d74-39db-4b20-bd4c-969ba77295d3)

Virtuaalikoneelle määritellään kiintolevy, joka voidaan luoda samalla kuin virtuaalikone (1) tai virtuaalikone voi käyttää aiemmin luotua levyä (2) tai se voidaan luoda myöhemmin (3). 

> :warning: Oletuksena kiintolevyn koko on 127.GB, levyn koko OSTicketille voi olla esim 20 GB. 

![image](https://github.com/user-attachments/assets/d507dd5c-c610-4e25-9daf-45a426628c90)

Lopuksi määritellään, mistä virtuaalikoeen käyttöjärjestlmän asennusmedia löytyy. Usein on järkevää valita myöhemmin tapahtuva asennus (1). Asennuksen voi tehdä myös oikealta DVD-asemalta tai ISO-tiedostosta (2), levykkeeltä (3) tai verkon asennuspalvelimelta (4). 
