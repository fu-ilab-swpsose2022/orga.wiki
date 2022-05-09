Please, add your ideas.

- Room Control: Indoor localization via multiple microcontrollers. Multiple MCUs run a small firmware that utilizes sensors to detect movement in a room, and exchange their data. A server then builds a map of these movements and visualizes it. Possible applications include intruder detection. Using temperature sensors, one could also build heatmaps of rooms. (Valentin)
- Speaker Panic: Multiple MCUs are deployed in a room and can play sounds. The sounds are generated on the individual boards, but which sound they play is given by the person controlling a frontend. One could also automate this, allowing the boards to play tunes on specific times of day. The simplest use case could be an alarm clock. (Valentin)
- Water Your Plants: Develop a system which regulates MCUs to water plants regularly. A frontend allows setting up schedules for each individual microcontroller. (Valentin)
- Silent Sniffer: I am not that great with the terminology or the state of the art, so bare with me, but maybe one could develop a small MCU firmware for catching pakets along a connection and sending them to peers in a network or to a central server? (Valentin)
- RIOT support for WebUSB: Maybe one could just contribute to the RIOT project? They are currently lacking support for WebUSB e.g., see https://github.com/RIOT-OS/RIOT/issues/16832. (Valentin)


- CO2 Regler:
Hintergrund: Ich habe gesehen, dass ein Dozent ein Gerät verwendet um den CO2-Gehalt im Raum zu ermitteln. Dieses Gerät signalisiert dann, ob der CO2-Gehalt zu niedrig ist (3 verschiedene Farbsignale Grün, Gelb, Rot). Wenn also diese Ampel auf Rot fällt belüftet man den Raum (Fenster öffnen). Das Fenster konnte man dann wieder schließen, sobald die Ampel wieder auf grün stand. Dies passierte jedoch in relativ geringen Abständen, sodass wir immerwieder die Fenster schließen und öffnen mussten.
Idee: Man könnte einen CO2 Messer mit einem Fenster verbinden und immer wenn der CO2-Gehalt zu niedrig ist, öffnet sich das Fenster. (Kaan)


- Automatischer Wasserkocher
Hintergrund: Meine Familie und ich trinken sehr gerne Tee. Wäre es nicht toll, wenn man immer heißes Wasser hat, sobald man es braucht?
Idee: Das gibt es bestimmt schon, jedoch finde ich es persönlich richtig cool. Wenn man auf dem Weg nachhause ist und nur noch paar Minuten braucht oder aber gerade aufgewacht ist, soll sich der Wasserkocher einschalten. Oder aber man entwickelt eine kleine Applikation für das Handy, welche zur Steuerung eines Wasserkochers dient. Das Wasser muss man jedoch immernoch selber nachfüllen. (Kaan)
Extra: Es gibt Häuser in denen man das Wasser fürs Baden oder Duschen zuerst vorbereiten muss, indem man es erhitzt. Das wäre sogar noch praktischer. (Kaan)

-> Dazu: Wie wäre es mit einem System von Microcontrollern, welche völlig unabhängig den Tee machen könnten? Einer könnte mithilfe von einem Laufband oder irgendeiner anderen Einrichtung den Teebeutel nehmen, ihn in eine Tasse packen, ein anderes könnte Wasser in den Wasserkocher füllen und jenen starten, und ein anderer Microcontroller könnte die beiden zusammenführen und dann am Ende, wenn alles fertig ist und der Tee gezogen ist, den Beutel automatisch entsorgen und einen Ton abgeben. Hier kommt viel Mechatronik zusammen, insbesondere ist das Timing und die Kommunikation unter den Controllern recht zentral. Und es ist eine reine IoT-Anwendung. (Valentin)

- Keyfinder:
An MCU on the key localizes itself with the help of stations with ultra wide band antennas, which are distributed e.g. at home, and sends that location to the phone. If the key is not at home, a GPS module(not sure about that yet, maybe not energy efficient enough) can be used to get a more general location information.
As an extension or alternative: We could use multiple MCUs which are located by the stations to create some kind of game concept. (David, Yolanda)

- Control the content displayed on a E-Ink Display from remote via P2P Communication: https://github.com/elenaf9/internet-communication-swp/blob/main/docs/ideas/01_digital-fax.md (Elena)
- Build application for local, on-demand file sharing between a group of peers: https://github.com/elenaf9/internet-communication-swp/blob/main/docs/ideas/02_p2p-file-sharing.md (Not directly an IoT application, but still belongs to the field of internet-communication) (Elena)

--- 



Project | Interested People | Final Groups
-|-| -
Room Control | 
Speaker Panic | 
Water Your Plants 1 | | David, Yolanda, Christian S.
Water Your Plants 2 | | Valentin, Christian M., Kaan, Jonas
Silent Sniffer |
RIOT support for WebUSB / * | 
CO2 Regler |
Automatischer Wasserkocher | 
Keyfinder | 
E-Ink Display | | Elena, Bruno, Leo, Paco
IPFS | 