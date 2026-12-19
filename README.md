# Programador Radtel RT-900

Pàgina web per programar els canals d'un walkie **Radtel RT-900 BT** per Bluetooth,
directament des de Chrome (Android o ordinador), sense instal·lar res i sense cable.

Interfície en **català i castellà** (selector a la part superior; l'elecció es guarda
al navegador).

## Què fa

- Connecta amb el walkie per Web Bluetooth (servei BLE `FFE0`, característica `FFE1`).
- Identifica el model i **llegeix tots els canals** en uns 15 segons.
- Descarrega una **còpia de seguretat completa** de la memòria en format `.bin`.
- Mostra els canals en una taula editable: nom (12 caràcters), freqüència RX,
  freqüència TX (buida = només recepció), to TX (CTCSS; els DCS existents es
  conserven), potència i amplada de banda. Permet afegir i esborrar canals.
- **Escriu només els blocs dels canals canviats**; els ajustos i la calibració
  no es toquen. Els registres sense canvis queden byte a byte com estaven.

## Seguretat

- Per escriure cal haver **llegit el walkie i descarregat la còpia de seguretat**
  en la mateixa sessió.
- Si la identificació del walkie no és una de les conegudes, la pàgina es queda
  **només en lectura** i no escriu res.
- Abans d'escriure demana confirmació amb la llista de canals que canviaran.
- Després d'escriure, el walkie es desconnecta del Bluetooth: és normal.
  Torna a connectar i llegeix els canals per verificar el resultat.
- Les dades no surten del teu dispositiu: la pàgina no envia res a cap servidor.

## Compatibilitat

Provada amb la variant Bluetooth de **999 canals** (firmware tipus V1.20P,
hardware V02BTG), la mateixa que documenta el controlador
`radtel_rt900.py` de [CHIRP](https://chirpmyradio.com/), en què es basa el protocol.
Altres variants (256/512 canals) no estan provades: amb una identificació
desconeguda la pàgina no escriurà.

Al walkie, el Bluetooth s'activa al **menú 47** i la versió es mira al **menú 49**.
Tanca l'app oficial de Radtel si la tens oberta, perquè no ocupi la connexió.

## Ús

Cal servir la pàgina per **https** (requisit de Web Bluetooth), per exemple amb
GitHub Pages o Cloudflare Pages. Obre-la amb Chrome, prem «Connecta amb el walkie»,
tria el dispositiu (s'anuncia com a «walkie-talkie») i prem
«Identifica i llegeix els canals».

També es pot instal·lar com a accés directe a l'escriptori/pantalla d'inici
amb el botó «📲 Crea un accés directe» de la mateixa pàgina.

## Fitxers

- `index.html` — tota l'aplicació (HTML, CSS i JavaScript en un sol fitxer).
- `manifest.webmanifest`, `sw.js`, `icon-192.png`, `icon-512.png` — instal·lació PWA.
- `_headers` — capçaleres per a Cloudflare Pages (opcional en altres allotjaments).

---

# Programador Radtel RT-900 (castellano)

Página web para programar los canales de un walkie **Radtel RT-900 BT** por
Bluetooth, directamente desde Chrome (Android u ordenador), sin instalar nada
y sin cable. Interfaz en catalán y castellano.

Lee todos los canales, descarga una copia de seguridad `.bin` completa y permite
editar nombre, RX, TX, tono TX, potencia y ancho de banda, añadiendo o borrando
canales. Solo escribe los bloques de los canales cambiados; no toca ajustes ni
calibración. Para escribir exige haber leído el walkie y descargado la copia en
la misma sesión, y si la identificación no es conocida se queda en solo lectura.

Probada con la variante Bluetooth de 999 canales (firmware tipo V1.20P), la misma
que documenta el controlador de CHIRP en el que se basa el protocolo. El Bluetooth
del walkie se activa en el menú 47. Debe servirse por https y abrirse con Chrome.
