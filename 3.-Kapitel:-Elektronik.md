# Das Netzteil

Irgendwie habe ich immer alte Netzteile aufgehobn - was mir jetzt bei meiner neuen Beschäftigung mit der IoT-Welt zu großem Vorteil gereicht. Denn die ganzen Microcontroller wollen alle 5V oder 3,3V haben. Und geraden die alten Handyladegeräte liefern eine sehr stabile Spannung und sind ideal für diese Zwecke.

![Mittel (Netzteil)](https://github.com/user-attachments/assets/a742db5d-7dbe-424e-8e51-19f247ca22d3)

Das von mir verwendete Netzteil stammt von einem alten Samsung Handy und ist wunderbar stabilisiert. Ich habe es von seiner Hülle befreit und auf eine Platine gesetzt, um es besser befestigen zu können. Ausserdem konnte ich so die Netzstromversorgung direkt anschließen.

# Die Rückseite der Hauptplatine

An der Innenseite des Deckels sitzt über den Schaltern das Board mit der eigentlichen Elektronik. Zunächst ein Blick auf die Rückseite:

![Mittel (Platine-hinten)](https://github.com/user-attachments/assets/3c58aad7-ae32-4c1f-a614-cb41e3b18db6)

Links oben ist ein zweipoliger JST-Stecker. Hier kommen die 5V vom Netzteil an. 

Rechts daneben der Buck-Konverter, der sie auf 3,3V transformiert. Verdeckt von ihm am Rand der Platine ist noch ein zweiter JST-Stecker für die Kontroll-LED.

Ganz rechts der Microcontroller. Er liegt auf einer Adapterplatine für SMT-Transistoren. So konnte ich ihn mit echten Steckern versehen und in einen Steckadapter setzen. Ich habe seine GPIOs dann zu fünf Steckern gelegt die ich davor angebracht habe. So kann man den Programmieradapter an- und abstecken ohne den Chip aus dem Steckadapter zu entfernen. Und das musste ich oft tun ... sehr oft. Im Übrigen habe ich mir angewöhnt bei den kleinen ESPs immer ein Kabel mit Buchse an den GPIO0 zu löten und den lasse ich auch dran wenn das Programmieren beendet ist. Nichts ist nerviger als dieses Käbelchen wieder neu an dem winzigen Lötpunkt zu befestigen wenn man doch nochmal programmieren muss.

(Für diejenigen die sich da nicht auskennen: man muss den GND beim ESP 2x ausführen. Einmal der normale GND, der in diesem Fall am Pin 2 hängt und dann noch einmal auf dem GPIO0. Beim Flashen muss der GPIO0 auf GND gelegt sein, zum Starten muss er weg.)

Ausserdem mag dem aufmerksame Betrachter meine Steckergarage aufgefallen sein. Der kleine liegende Steckplatz links neben dem Board dient einfach nur der Lagerung des Kabels und Steckers. Damit das nicht so in der Gegend herumirrt. 

Die rote Platine unter dem Stromstecker ist ein Logic-Level-Converter. Auch dazu später mehr.

Ganz unten sieht man die Verdrahtung der LEDs auf der Vorderseite der Platine. Und das ist sie:

# Die Vorderseite der Platine

![Mittel (Platine-vorne)](https://github.com/user-attachments/assets/3b70c747-2c36-46cd-893e-b67b628ea2b1)

Jetzt werden mich die ganz spitzfindigen wieder mit Hohn und Spott überziehen, weil das so schrecklich aussieht. Aber es funktioniert und muss keinen Schönheitspreis gewinnen. 

(P.S.: nicht so genau hinschauen. Ich hatte beim Verdrahten einen Fehler gemacht, ihn korrigiert, aber vergessen dann ein Foto zu machen. Jetzt baue ich das Ding aber nicht mehr auseinander. Es soll ja eh nicht nachgebaut werden ...)

Das wirklich Interessante sind hier die LEDs.

# Die LEDs WS2812D/APA-106

Der kleine ESP hat nur fünf freie GPIOs und einen analogen Eingang. Auf der hier zu sehenden Oberseite befinden sich nur zwei GPIOs. Wie kann man damit drei LEDs steuern? Hier kommen die WS2812D (Original) oder APA-106 (Nachbau) ins Spiel.


![Mittel ( led)](https://github.com/user-attachments/assets/4cbe4a66-7954-4131-a50a-bfdc9c017ac4)


Ihre Funktion einfach erklärt:

Zunächst benötigen Sie eine Stromversorgung von 5V (die mittleren Beinchen - ACHTUNG: das lange Beinchen ist GND!). Die äusseren Beinchen sind DATA-IN und DATA-OUT. Die erste LED wird mit DATA-IN an eine GPIO angeschlossen. DATA-OUT wird dann an DATA-IN von LED 2 angeschlossen und so fort (siehe das gelbe Kabel im Bild). So kann man theoretisch unbegrenzt viele LEDs miteinander verbinden. In der Programmierung gibt man an wieviele LEDs in einer Kette hängen. Das Programm schickt dann eine entsprechende Menge an "Datenpaketen" los. Davon nimmt sich LED 1 das erste Paket und führt es aus. Die anderen schickt sie weiter. Nun ist das Datenpaket 2 das erste Paket in der Reihe - die LED 2 nimmt sich dieses Paket, führt die Anweisungen aus und schickt die anderen weiter usw. usw.


![APA-106](https://github.com/user-attachments/assets/6dcaff90-7d59-42aa-b9d3-a8ad8793ffc3)


Diese LEDs werden oft in LED-Bändern eingesetzt, man kann sie aber auch als einzelne LEDs für SMD als auch für THD erwerben. Ganz billig sind sie allerdings nicht. Bei AliExpress bezahlt man schon so 50cent pro Stück.

Das dumme an der Sache: auch die Steuerspannung muss 5V betragen. 

Wie soll man das realisieren wenn der ESP nur 3,3V Spannung auf den GPIO bei HIGH legt ...

Hier kommt ein schönes Bauteil ins Spiel, dass in keiner IoT-Werkstatt fehlen darf:

# Der Logic-Level-Converter

Diese kleine Bauteil ist von seiner Funktion in etwa mit einem Optokoppler zu vergleichen. Wird auf der einen Seite geschaltet bekommt die andere Seite das mit und schaltet auch. Allerdings passiert das beim LLC kapazitativ. Dazu am Besten einen Blick auf einen handelsüblichen LLC:

<img width="633" height="361" alt="llc" src="https://github.com/user-attachments/assets/315e8598-c364-4f35-b248-6eaa54e75073" />

Das Board ist in drei untereinanderliegende Segmente und zwei Seiten unterteilt. Die linke Seite ist LV = Low Voltage. Hier liegen die 3,3V an. Die rechte Seite ist HV = High Voltage, hier liegen die 5V an.

Das mittlere Segment ist die Stromversorgung. Jede Seite bekommt ihre eigene Stromversorgung - links 3,3V, rechts 5V.

Im oberen und im unteren Segment können zwei Geräte bidirektional angeschlossen werden - die Pfeile zeigen das deutlich (hoffentlich). Die beiden obersten Pins heißen TXI (TX-IN) und TXO (TX-OUT). Wird TXI (3,3V) auf LOW gezogen, dann passiert das auch bei TXO (5V). Die beiden Pins darunter (RX) sind anders herum. Hier ist I auf der 5V Seite. Wird also RXI (5V) auf LOW gezogen, dann passiert das auch bei RXO (3,3V).

Über dieses kleine Board können also zwei Geräte oder Module miteinander reden, die mit unterschiedlichen Spannungen arbeiten. Der LLC ist ein Universalübersetzer. Für die Ansteuerung der LEDs brauchen wir aber nur einen der vier Kanäle - die LEDs senden ja nichts zurück ...). Bei den paar Cent die so ein Board aber kostet ist das verschmerzbar. Also wird auf der LV-Seite der GPIO des ESP an TXI angeschlossen und auf der HV-Seite der DATA-IN der ersten LED an TXO. Strom dran - und das war's.

Und da wir ja ein Netzteil mit einer Ausgangsspannung von 5V benutzen haben wir den 5V-Stromkreis quasi kostenfrei dazubekommen. Es kann so einfach sein - wenn man weiß wie es geht. Aber jetzt zum wichtigsten Bauteil:

# Der ESP-02S

Einer der kleinsten Microcontroller den man kaufen kann ist der ESP-02S. Soweit ich recherchieren konnte hat ursprünglich Tuya diese Chip entwickeln lassen (TYWE2S). Er steckt in vielen älteren smarten Tuya Lampen, Steckdosen, Bewegungsmeldern usw. Dann hat aber Tuya den Lieferanten gewechselt und setzt seitdem Beken-Chips ein.

![ esp](https://github.com/user-attachments/assets/544552b3-a8a0-4ce0-865e-177711432550)

Der ESP-02S ist seitdem für wenig Geld frei erhältlich und er hat - im Gegensatz zu dem Tuya-Modell jetzt 1MB Speicher. Damit kann man richtig was anfangen! Man kann Tasmota flashen oder ihn mit Arduino programmieren. Er eignet sich hervorragend für Sensoren oder den Modellbau. Und man kann Tuya-Geräte öffnen, den baugleichen Beken-Chip gegen den ESP ersetzen, mit Tasmota flashen ... und damit seine smarten Geräte aus den Klauen des roten Drachen befreien.

<img width="499" height="277" alt="ESP-02S" src="https://github.com/user-attachments/assets/ae303f21-7747-4730-bd04-8ff95232d0b3" />

Nachteile: 

- er hat nur 5 GPIOs und einen analogen Eingang (AD).
- er ist für die Durchsteckmontage gedacht und lässt sich schlecht auf ein Board montieren

Der erste Nachteil liegt im Auge des Betrachters - wenn man nicht viele GPIOs benötigt - z.B. weil man einen analogen Sensor auslesen oder eine LED ansteuern will - ist er ideal geeignet.

Für den zweiten Nachteil gibt es [HIER](https://www.ebay.de/itm/166160863000?itmmeta=01K80PRJTT0HAX9AYQCAYVEDGP&hash=item26aff58f18:g:RwkAAOSwqGZkg1SZ) Abhilfe!

