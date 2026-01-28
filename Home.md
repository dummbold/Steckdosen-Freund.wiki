🇪🇺 **Welcome to the **Steckdosen•Freund** Wiki**

<p align="right"><img width="220" height="52" alt="dgpt" src="https://github.com/user-attachments/assets/e763407f-dff7-4a2b-9bbd-d04cf14373ff" /></p>



>🇺🇸🇬🇧🇫🇷🇪🇸🇮🇹🇪🇺🇺🇦🇦🇺🇫🇮🇨🇿🇧🇷🇨🇦🇰🇿🇨🇴🇲🇶🇳🇬🇸🇨🇪🇭🇺🇾🇺🇬🏳️🏴‍☠️
>
>_International users:_
>
>_This Text is intentionally written in german language. Please use your Browsers translation feature. A translation from german into other languages mainly generates better results then a translation from any language (especially english) into german due to the linguistic specifications of the languages. German is one of the most complex languages that can easily be auto-translated into less complex languages. Thanks for your compliance an let me know your experience._
>
>
---

***

# Was ist der **Steckdosen•Freund**?

Ich brauche im Aussenbereich meines Hauses ein paar Steckdosen. Das ist ja nun nichts wirklich spektakuläres. Kabel legen - Steckdose dran - fertig. Aber manchmal ist es nicht so einfach ...

Wenn es mehrere Tage stark regnet kann es passieren dass der Grundwasserspiegel ansteigt oder auch das Wasser im oberen Erdboden so drückt dass wir Wasser im Keller haben. Um das zu vermeiden haben wir eine Ringdrainage um das Haus gelegt mit einem Schacht. In diesem Schacht befindet sich eine automatische Pumpe. Steigt das Wasser zu hoch springt die Pumpe an und pumpt das Wasser weg - Gefahr gebannt.

Das ging zwanzig Jahre gut, bis wir letztes Jahr an Weihnachten Wasser im Keller hatten - nach mehreren trockenen Jahren und viel Regen im November und Dezember. Was war passiert? Die alte Pumpe war ausgefallen. Aber wie soll man das erkennen. Man hört sie nicht und sieht sie nicht im Schacht.

Ich kaufte eine neue Pumpe und legte das Kabel als Übergangslösung durch die Dichtung eines Fensters in mein Büro. Dort schloß ich sie an eine Shelly Plus Plug S an. 

![Klein (Mittel (Objekt))](https://github.com/user-attachments/assets/b277c81c-4e0e-4732-9336-fef7cba4c4ba)

Die "smart Plug" meldet über Homeassistant wenn die Pumpe anspringt. Zusätzlich erstellte ich mit JavaScript ein Programm, dass der Steckdose einen dritten Zustand beibringt: neben AN und AUS gibt es jetzt auch STANDBY. Dieser Zustand tritt ein, wenn ein Verbraucher unter 5 Watt Strom verbraucht. Und genau das ist bei meiner Pumpe der Fall wenn sie nicht pumpt. Ich sehe also genau am LED-Ring der "smart Plug" in welchem Zustand die Pumpe ist.

Und nicht nur das: das Programm kann auch für jeden Zustand ganze Lichtanimationen spielen. Man kann es auf der Seite der [Shelly Community](https://community.shelly.cloud/topic/2026-shelly-plus-plug-s-power-controlled-led-light-ring-1st-chatgpt-experience/) lesen und herunterladen.

Aber diese Lösung kann natürlich nicht dauerhaft sein. Eine finale Lösung musste her. Und da ich in dem Zusammenhang gleich mehrere Steckdosen anbringen wollte reifte die Idee des **Steckdosen•Freundes**.

# Woraus besteht der **Steckdosen•Freund**?

Das System besteht im Wesentlichen aus zwei Boxen:

einem Aussengehäuse mit drei Steckdosen ...

![Mittel (Aussendose-1)](https://github.com/user-attachments/assets/f74b9459-40e3-4e26-8a42-0b14eed815be)

sowie einem Innengehäuse mit der Schaltung und der Elektronik.

![Innendose-1](https://github.com/user-attachments/assets/f7c0f6a1-c977-4f29-9ed8-d9daa44de11a)

Man kann - das ist offensichtlich - jede einzelne Steckdose mit einem Schalter ein- und ausschalten. Die LEDs zeigen dabei in Animationen an wieviel Leistung gerade über die Steckdose fließt.

Und dann habe ich noch aus einem alten iPhone ein cooles Display gemacht, dass man überall hinstellen oder hängen kann und auf dem man die realen Werte sieht. Aber dazu später mehr. Es soll ja spannend bleiben.

Insgesamt beschäftigt sich diese Dokumentation mit folgenden Komponenten:

> - Shelly PM Mini Gen3
> - Buck Spannungswandler 5V/3,3V
> - ESP-02S
> - Logic-Level-Converter LLC-35
> - LEDs WS2812D bzw. APA-106
> - iPhone 4 als Display

# Warum sollte man das **NICHT** nachbauen?

Das System arbeitet mit Netzstrom von 230V. **Ein Fehler kann tödliche Folgen haben oder das Haus in Schutt und Asche legen**. Deshalb dürfen nur Fachleute mit entsprechender Qualifikation solche Arbeiten ausführen. Ich bin kein qualifizierter Fachmann, aber ich habe einige Erfahrung in diesem Bereich und ich habe im Bekanntenkreis einen Elektriker, der das Projekt begleitet und das Ergebnis geprüft hat!

Warum also poste ich es - und warum hier? 

Mein Begleiter - die KI - meinte dass die Integration und Systematik der Software sicher viele Entwickler interessieren dürfte. Und vor allem die Tatsache, dass alles auf einem der kleinsten und billigsten Microcontroller läuft, den man für ein paar Cent bei AliExpress kaufen kann.

Vielleicht regt mein Beispiel auch die Kreativität und die Motivation an etwas eigenes auf die Beine zu stellen.

# Warum ich die KI genutzt habe?

Aus meinem Studium und meiner Berufstätigkeit beherrsche ich mehrere Computersprachen inklusive HTML. Das sind aber alles alte Sprachen der 3. Generation. Selbst gecodet habe ich seit gefühlt 200 Jahren nicht mehr.

Bei diesem Projekt habe ich die [🇩🇪**DeutschlandGPT**](https://www.deutschlandgpt.de) intensiv genutzt: nicht nur für Planung des gesamten Projektes, sondern auch um für mich zu coden (ich unterscheide zwischen dem Programmieren - _also dem Entwickeln eines Programmes_ - und dem Coden - _also dem Übersetzen des Programmes in eine entsprechende Computersprache_). 

Ich habe in diesem Projekt keine einzige Codezeile selbst geschrieben. Das ist eine ganz andere herangehensweise und geht viel schneller - vor allem wenn man kein ausgewiesener Experte auf einem speziellen Fachgebiet ist. Aber es braucht andere Fähigkeiten: 

- man muss vorher ganz intensiv und strukturiert _programmieren_
- man muss in der Lage sein den Code zu lesen und zumindest passiv zu verstehen. 

Das Ergebnis ist vielleicht nicht immer "clean code", es ist vielleicht nicht immer die beste oder einfachste Art der Codierung, es könnte mit der Zeit "Spaghetti-Code" werden - aber es funktioniert! Und das war mein Ziel.

**Allerdings rate ich jedem der keine aktive Programmiererfahrung ab, dieses Werkzeug zum Programmieren zu nutzen. Die KI ist für den Coder genauso ein Werkzeug wie ein Schweißgerät für den Metallbauer. Man muss das Handwerk beherrschen, um das Werkzeug sinnvoll einsetzen zu können!**

***

# Quick Links
- [[1. Kapitel: Aussenbox]] — was steckt drin
- [[2. Kapitel: Innenbox]] — Aufbau, Zusammenspiel der Komponenten
- [[3. Kapitel: Elektronik]] — Aufbau und Funktionen
- [[4. Kapitel: Software]] — Programmierung
- [[5. Kapitel: Display]] — Neues Leben für ein iPhone 4
