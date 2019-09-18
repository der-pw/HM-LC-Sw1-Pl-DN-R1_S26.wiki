### Details zum S26
 
 Anders als beim Sonoff Basic oder Sonoff S20, befindet sich der ESP8266 auf einer zweiten Platine, die in einem Slot mit der Hauptplatine verlötet ist.
 Es ist also möglich, das WiFi-Modul durch eine selbst entwickelte Platine auszutauschen um den S26 auf Basis von AskSin++ zu betreiben.
 
 #### Pinbelegung und Vergleich
 
Eine Übersicht über die Belegung der einzelnen Anschlüsse.
 
 Bez. PCB | WiFi-Mod  | Funktion    | ATmega 
----------|-----------|-------------|--------
 J1       | V         | 3V3         | 3V3
 J2       | G         | GND         | GND
 J3       | GPIO 12   | Relais      | GPIO 8
 J4       | GPIO 0    | Button      | GPIO 4
 J5       | GPIO 13   | Status LED  | GPIO 5
 J10      | RX        | ser. RX     | NC
 
- Die blaue / ggf. grüne Status-LED schaltet bei LOW-Signal an J5 ein. Damit sie also nur bei Aktion leuchtet (blinkt) muss das Ausgangssignal am GPIO5 des ATmega invertiert werden. Asksinn++ bietet mit `sdev.led().invert(true);` die Möglichkeit, dies per Software zu lösen.
Die rote Indikator-LED für ON/OFF schaltet zusammen mit dem Relais.

- Dem Relais an J5 ist ein S8550 Transistor in SMD-Bauweise vorgeschaltet. Der GPIO des ATmega wird bei angezogenem Relais mit ca. 5mA belastet

- Der Button verbindet J4 mit GND. Es ist also möglich, über den internen Pullupwiderstand, den Tastendruck auszuwerten.

#### S26 Hauptplatine
![Ansicht S26 Hauptplatine](https://github.com/der-pw/HM-LC-Sw1-Pl-DN-R1_S26/raw/master/img/S26_main.jpg "Ansicht S26 Hauptplatine")

#### Vorderansicht S26 WiFi-Modul 
![Ansicht S26 WiFi-Modul Vorderseite](https://raw.githubusercontent.com/der-pw/HM-LC-Sw1-Pl-DN-R1_S26/master/img/S26_wifi_front.jpg "Ansicht S26 WiFi-Modul Vorderseite")

#### Rückansicht S26 WiFi-Modul 
![Ansicht S26 WiFi-Modul Rückseite](https://raw.githubusercontent.com/der-pw/HM-LC-Sw1-Pl-DN-R1_S26/master/img/S26_wifi_back.jpg "Ansicht S26 WiFi-Modul Rückseite")

### Vergleich
![Vorderansicht](https://raw.githubusercontent.com/der-pw/HM-LC-Sw1-Pl-DN-R1_S26/master/img/vergl_f.jpg)
![Rueckansicht](https://raw.githubusercontent.com/der-pw/HM-LC-Sw1-Pl-DN-R1_S26/master/img/vergl_b.jpg)