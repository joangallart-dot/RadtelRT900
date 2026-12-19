# Programador Radtel RT-900

Autor · QRZ: **EA3GNF** · QRA: **Joan**

Pàgina web per programar els canals i els ajustos dels menús d'un walkie **Radtel RT-900 BT** per Bluetooth,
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
- Mostra també els **ajustos dels menús** (squelch, VOX, llum de pantalla, bip,
  tecles laterals, reducció de soroll…) en una pestanya editable. L'interruptor
  de Bluetooth no hi és, perquè apagar-lo tallaria la connexió.
- **Restaura una còpia `.bin`** anterior si cal recuperar els canals o ajustos.
- Organitzat en pestanyes (Home, Canals, Ajustos, Registre), amb indicadors
  sempre visibles de connexió, canvis pendents per escriure i còpia pendent.
- En escriure envia **tots els blocs de canals ocupats** més VFO, ajustos i
  DTMF: aquest firmware esborra els canals dels blocs que no rep. La
  calibració no es toca i els registres sense canvis queden byte a byte.

## Seguretat

- Per escriure cal haver **llegit el walkie** en la mateixa sessió. La còpia de
  seguretat és opcional (recomanable de tant en tant) i un indicador avisa
  quan l'estat escrit encara no està descarregat.
- Si la identificació del walkie no és una de les conegudes, la pàgina es queda
  **només en lectura** i no escriu res.
- Abans d'escriure demana confirmació amb la llista de canals i ajustos que canviaran.
- Després d'escriure, el walkie es desconnecta del Bluetooth: és normal.
  La pàgina reconnecta sola quan cal llegir o escriure; només la primera
  tria del dispositiu necessita el botó de connectar.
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

Página web para programar los canales y los ajustes de los menús de un walkie **Radtel RT-900 BT** por
Bluetooth, directamente desde Chrome (Android u ordenador), sin instalar nada
y sin cable. Interfaz en catalán y castellano.

Lee todos los canales, descarga una copia de seguridad `.bin` completa y permite
editar nombre, RX, TX, tono TX, potencia y ancho de banda, añadiendo o borrando
canales, y también los ajustes de los menús (squelch, VOX, luz de pantalla,
pitido, teclas laterales, reducción de ruido…; el interruptor de Bluetooth no
está, porque apagarlo cortaría la conexión). También restaura copias `.bin`
anteriores. Está organizado en pestañas (Home, Canales, Ajustes, Registro)
con indicadores de conexión, cambios pendientes y copia pendiente. Al escribir
envía todos los bloques de canales ocupados más VFO, ajustes y DTMF (este
firmware borra los canales de los bloques que no recibe); no toca la
calibración. Para escribir exige haber leído el walkie en la misma sesión; la
copia es opcional. Si la identificación no es conocida se queda en solo
lectura, y reconecta solo tras la primera elección del dispositivo.

Probada con la variante Bluetooth de 999 canales (firmware tipo V1.20P), la misma
que documenta el controlador de CHIRP en el que se basa el protocolo. El Bluetooth
del walkie se activa en el menú 47. Debe servirse por https y abrirse con Chrome.
