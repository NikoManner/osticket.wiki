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