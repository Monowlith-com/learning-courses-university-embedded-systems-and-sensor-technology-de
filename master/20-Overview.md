---
document_id: university_embedded_systems_de:_index
series_id: university_embedded_systems_de:_index
series_part: 2
document_version: 0.1.3
created: '2026-11-22'
updated: '2026-11-27'
title: Kursübersicht – Embedded Systems und Sensorik
author: Stephan Kühn
document_type: Begleitseite
project_name: Learning Courses
course: Embedded Systems und Sensorik
language: de
group: Gesamtkurs
study_level: Bachelor/Master
study_role: Kurseinstieg
categories:
- Bildung/Lernkurse
- Hochschule/Embedded Systems und Sensorik
keywords:
- Embedded Systems
- Sensorik
- Studienweg
- Quellen
- Selbststudium
website: https://monowlith.com
github: https://github.com/monowlith-com/learning-courses-university-embedded-systems-and-sensor-technology-de
license: CC BY-NC-SA 4.0 International
---

# Kursübersicht – Embedded Systems und Sensorik {#kurseinstieg}

## Ziel und Umfang {#S1}

Dieser zweisprachig verfasste Selbstlernkurs verbindet Hard- und Firmwaregrundlagen, Sensorprinzipien, Messketten, Echtzeitverhalten, Systemprüfung sowie fachliche Vertiefung. Enthalten sind **26 Module mit jeweils fünf Lektionen** (130 Lektionen je Sprache) und je ein eigenständiges Lehrdiagramm pro Lektion. Die Inhalte sind Arbeitsentwürfe ohne zentrale Fachabnahme.

## Voraussetzungen und Lernziel {#S2}

Für M1–M11 werden elementare Mathematik, Programmierung und Elektrotechnik empfohlen. M12 und M23–M25 richten sich an fortgeschrittene Studierende; fehlende Grundlagen sind vorher gezielt nachzuarbeiten. Das Ziel ist die Fähigkeit, ein eingebettetes Messsystem nachvollziehbar zu modellieren, zu programmieren, zu prüfen und seine Grenzen zu benennen. Kein Labor-, Zertifizierungs- oder Studienabschluss wird ersetzt.

## Module und Direktlinks {#S3}

### M1 – Systemdenken und eingebettete Systeme

Systemgrenzen, Anforderungen und Schnittstellen werden zu überprüfbaren Modellen verbunden.

- [M1-L1 – Cyber-physikalische Systeme abgrenzen](30-M01-L01.md)
- [M1-L2 – Aufgaben und Randbedingungen definieren](30-M01-L02.md)
- [M1-L3 – Physikalisch-digitale Wirkungsketten modellieren](30-M01-L03.md)
- [M1-L4 – Schnittstellen und Architektur skizzieren](30-M01-L04.md)
- [M1-L5 – Verifikation und Nachweisplan vorbereiten](30-M01-L05.md)

### M2 – Elektrische Grundlagen für Schnittstellen

Elektrische Größen, Schutz und Toleranzen bilden die Grundlage zuverlässiger Schnittstellen.

- [M2-L1 – Spannung, Strom und Bezugspotenzial](30-M02-L01.md)
- [M2-L2 – Widerstandsnetzwerke und Spannungsteiler](30-M02-L02.md)
- [M2-L3 – Impedanz, RC-Zeitkonstante und Filterintuition](30-M02-L03.md)
- [M2-L4 – Schutz, Pegel und Niederspannungsgrenzen](30-M02-L04.md)
- [M2-L5 – Datenblätter, Toleranzen und Messprotokolle](30-M02-L05.md)

### M3 – Digitale Schaltungstechnik

Logik, Speicherzustände und Zeitbedingungen digitaler Schaltungen werden modelliert.

- [M3-L1 – Logikpegel und Boolesche Funktionen](30-M03-L01.md)
- [M3-L2 – Kombinatorik und Zustandsautomaten](30-M03-L02.md)
- [M3-L3 – Flipflops, Register und Zähler](30-M03-L03.md)
- [M3-L4 – Takt, Setup, Hold und Metastabilität](30-M03-L04.md)
- [M3-L5 – Digitale Schaltungen simulieren und testen](30-M03-L05.md)

### M4 – Mikrocontroller und SoC-Architektur

Prozessor, Speicher und Peripherie werden aus Sicht der Mikrocontrollerarchitektur untersucht.

- [M4-L1 – CPU, Register und Befehlspfad](30-M04-L01.md)
- [M4-L2 – Speicherraum und Speicherabbild](30-M04-L02.md)
- [M4-L3 – GPIO und Speicherabbild der Peripherie](30-M04-L03.md)
- [M4-L4 – Taktbaum, Reset und Bootsequenz](30-M04-L04.md)
- [M4-L5 – Datenblatt und Referenzhandbuch lesen](30-M04-L05.md)

### M5 – Firmware mit C und C++

Hardwarenahe Programmierung, Buildprozesse und testbare Firmware stehen im Mittelpunkt.

- [M5-L1 – Bitoperationen und feste Integerbreiten](30-M05-L01.md)
- [M5-L2 – Zeiger und Registerzugriffe](30-M05-L02.md)
- [M5-L3 – Übersetzung, Linker und Speichersegmente](30-M05-L03.md)
- [M5-L4 – Zustandsbasierte Firmwarearchitektur](30-M05-L04.md)
- [M5-L5 – Modultests und Host-Simulation](30-M05-L05.md)

### M6 – Interrupts, Timer und Zeitbasis

Ereignisse, Timer und Zeitstempel werden mit ihren Laufzeitgrenzen betrachtet.

- [M6-L1 – Polling und Interrupts vergleichen](30-M06-L01.md)
- [M6-L2 – ISR-Laufzeit und Ereignisfolgen](30-M06-L02.md)
- [M6-L3 – Timer, Capture und PWM](30-M06-L03.md)
- [M6-L4 – Zeitstempel, Überläufe und Jitter](30-M06-L04.md)
- [M6-L5 – Interrupt-Fehlerbilder reproduzieren](30-M06-L05.md)

### M7 – Serielle Schnittstellen und Busse

Serielle Busse werden anhand von Übertragung, Adressierung und Fehlerverhalten verglichen.

- [M7-L1 – UART-Framing und Diagnose](30-M07-L01.md)
- [M7-L2 – I²C-Adressierung, ACK und Timing](30-M07-L02.md)
- [M7-L3 – SPI-Modi und Chip-Select](30-M07-L03.md)
- [M7-L4 – CAN-Nachrichten und Fehlerkonzepte](30-M07-L04.md)
- [M7-L5 – Protokollanalysator als Simulation](30-M07-L05.md)

### M8 – Firmwarearchitektur und Treiber

Treiber und abstrahierte Schnittstellen unterstützen wartbare und überprüfbare Firmware.

- [M8-L1 – Hardwareabstraktion und Treibergrenzen](30-M08-L01.md)
- [M8-L2 – Zustandsmaschinen und ereignisbasierter Aufbau](30-M08-L02.md)
- [M8-L3 – Fehlersignalisierung und Recovery](30-M08-L03.md)
- [M8-L4 – Testbare Firmware-Schnittstellen](30-M08-L04.md)
- [M8-L5 – Konfigurationsmanagement und reproduzierbare Builds](30-M08-L05.md)

### M9 – RTOS und Nebenläufigkeit

Aufgaben, Synchronisation und Ressourcenkonflikte werden im Echtzeitbetrieb untersucht.

- [M9-L1 – Tasks und Scheduling-Grundbegriffe](30-M09-L01.md)
- [M9-L2 – Semaphore, Mutex und Queues](30-M09-L02.md)
- [M9-L3 – Interrupt-zu-Task-Kommunikation](30-M09-L03.md)
- [M9-L4 – Ressourcenkonflikte und Priority Inversion](30-M09-L04.md)
- [M9-L5 – Deterministische Tests paralleler Abläufe](30-M09-L05.md)

### M10 – Zeitverhalten und Echtzeitanalyse

Zeitbudgets, Antwortzeiten und Ablaufmodelle machen Echtzeitanforderungen überprüfbar.

- [M10-L1 – Deadlines und Perioden unterscheiden](30-M10-L01.md)
- [M10-L2 – Antwortzeit und WCET abschätzen](30-M10-L02.md)
- [M10-L3 – Festprioritäts-Scheduling prüfen](30-M10-L03.md)
- [M10-L4 – EDF und Lastgrenzen vergleichen](30-M10-L04.md)
- [M10-L5 – Timing- und Messnachweise dokumentieren](30-M10-L05.md)

### M11 – Energie, Robustheit und Ressourcen

Speicher, Energie und Fehlerbehandlung bestimmen die Betriebsgrenzen.

- [M11-L1 – Speicher- und Laufzeitbudget aufstellen](30-M11-L01.md)
- [M11-L2 – Leistungsaufnahme und Energie bilanzieren](30-M11-L02.md)
- [M11-L3 – Sleep-Modi und Wake-up-Quellen](30-M11-L03.md)
- [M11-L4 – Brownout, Watchdog und Fehlerzustände](30-M11-L04.md)
- [M11-L5 – Energie-Latenz-Kompromisse evaluieren](30-M11-L05.md)

### M12 – Systemmodellierung und Hardware/Software-Partitionierung

Systemmodelle helfen, Funktionen zwischen Hardware und Software aufzuteilen.

- [M12-L1 – Diskrete Zustandsmodelle](30-M12-L01.md)
- [M12-L2 – Datenfluss- und Ereignismodelle](30-M12-L02.md)
- [M12-L3 – Hardware/Software-Partitionen vergleichen](30-M12-L03.md)
- [M12-L4 – Simulation gegen Spezifikation prüfen](30-M12-L04.md)
- [M12-L5 – Verifikation modellierter Eigenschaften](30-M12-L05.md)

### M13 – Messkette und Messgrößen

Messgrößen und Signalwege werden mit ihren Fehlerquellen beschrieben.

- [M13-L1 – Messgröße, Messobjekt und Einflussgrößen](30-M13-L01.md)
- [M13-L2 – Transduktion bis digitaler Messwert](30-M13-L02.md)
- [M13-L3 – Kennlinie und Empfindlichkeit](30-M13-L03.md)
- [M13-L4 – Messbereich, Auflösung und Dynamik](30-M13-L04.md)
- [M13-L5 – Messkette für einen Temperatursensor entwerfen](30-M13-L05.md)

### M14 – Physikalische Sensorprinzipien

Physikalische Wirkprinzipien unterschiedlicher Sensoren werden verglichen.

- [M14-L1 – Resistive und kapazitive Sensorwirkung](30-M14-L01.md)
- [M14-L2 – Induktive und magnetische Sensorwirkung](30-M14-L02.md)
- [M14-L3 – Thermische Messprinzipien](30-M14-L03.md)
- [M14-L4 – Optische und photoelektrische Sensorik](30-M14-L04.md)
- [M14-L5 – Inertial- und Drucksensoren](30-M14-L05.md)

### M15 – Sensorelemente, MEMS und Mikrosysteme

Mikrosysteme und Sensorelemente verbinden physikalische Effekte mit elektrischen Signalen.

- [M15-L1 – Halbleitersensor und Transduktionsmechanismus](30-M15-L01.md)
- [M15-L2 – MEMS-Strukturen und mechanische Größen](30-M15-L02.md)
- [M15-L3 – Sensorgehäuse, Montage und Drift](30-M15-L03.md)
- [M15-L4 – Störeinflüsse und Querempfindlichkeiten](30-M15-L04.md)
- [M15-L5 – Sensorwahl anhand eines Messszenarios](30-M15-L05.md)

### M16 – Analoge Signalaufbereitung

Verstärkung, Filterung und Störeinflüsse analoger Signale werden untersucht.

- [M16-L1 – Quellimpedanz, Eingangslast und Puffer](30-M16-L01.md)
- [M16-L2 – Operationsverstärker: Verstärkung und Grenzwerte](30-M16-L02.md)
- [M16-L3 – Differenzverstärkung und ratiometrische Brückenmessung](30-M16-L03.md)
- [M16-L4 – Rauschquellen, Bandbreite und Fehlerbudget](30-M16-L04.md)
- [M16-L5 – Analoge Tiefpässe, Anti-Aliasing und ADC-Einschwingen](30-M16-L05.md)

### M17 – Abtastung und Wandler

Abtastung und Wandlung verbinden kontinuierliche Messsignale mit digitalen Daten.

- [M17-L1 – Abtasttheorem und Aliasing](30-M17-L01.md)
- [M17-L2 – Quantisierung, Auflösung und ENOB](30-M17-L02.md)
- [M17-L3 – ADC-Architekturen und Referenzen](30-M17-L03.md)
- [M17-L4 – DAC und Rückkopplungspfade](30-M17-L04.md)
- [M17-L5 – Takt- und Abtastfehler nachweisen](30-M17-L05.md)

### M18 – Digitale Sensordatenverarbeitung

Digitale Filter und Auswerteverfahren werden auf Sensordaten angewandt.

- [M18-L1 – Digitale Signale und Differenzengleichungen](30-M18-L01.md)
- [M18-L2 – FIR- und IIR-Filter vergleichen](30-M18-L02.md)
- [M18-L3 – Spektren und diskrete Fouriertransformation](30-M18-L03.md)
- [M18-L4 – Offsetkompensation und Ausreißer](30-M18-L04.md)
- [M18-L5 – Signalpfad mit Testdaten validieren](30-M18-L05.md)

### M19 – Kalibrierung und Messunsicherheit

Kalibrierung und Unsicherheitsmodelle machen Messergebnisse nachvollziehbar.

- [M19-L1 – Kalibrierung, Justierung und Rückführung](30-M19-L01.md)
- [M19-L2 – Statische und dynamische Fehlerquellen](30-M19-L02.md)
- [M19-L3 – Typ-A- und Typ-B-Unsicherheit](30-M19-L03.md)
- [M19-L4 – Unsicherheiten kombinieren und berichten](30-M19-L04.md)
- [M19-L5 – Messbericht mit begründeten Grenzen](30-M19-L05.md)

### M20 – Mehrsensorik und Datenfusion

Mehrere Messsignale werden unter Berücksichtigung ihrer Grenzen zusammengeführt.

- [M20-L1 – Zeitstempel und Sensor-Synchronisierung](30-M20-L01.md)
- [M20-L2 – Komplementäre Messungen vergleichen](30-M20-L02.md)
- [M20-L3 – Gewichtete Schätzer und Varianz](30-M20-L03.md)
- [M20-L4 – Kalman-Filter an linearem Beispiel](30-M20-L04.md)
- [M20-L5 – Fusion gegen unabhängige Referenz prüfen](30-M20-L05.md)

### M21 – Vernetzte Sensorsysteme

Kommunikation und Zeitbezug vernetzter Sensoren werden untersucht.

- [M21-L1 – Lokale Sensorbusse als Gesamtsystem](30-M21-L01.md)
- [M21-L2 – Paketformate, CRC und Fehlerraten](30-M21-L02.md)
- [M21-L3 – Funkknoten und Latenzbudgets](30-M21-L03.md)
- [M21-L4 – Takt- und Datenkonsistenz im Netz](30-M21-L04.md)
- [M21-L5 – Energie und Robustheit beim Datenversand](30-M21-L05.md)

### M22 – Test, Labor und elektromagnetische Verträglichkeit

Testplanung, Laborgrenzen und elektromagnetische Verträglichkeit ergänzen die Modellarbeit.

- [M22-L1 – Messaufbau, Instrumente und Protokoll](30-M22-L01.md)
- [M22-L2 – Oszilloskop- und Logikauswertung](30-M22-L02.md)
- [M22-L3 – Grenzwerte und Fehlerfälle testen](30-M22-L03.md)
- [M22-L4 – EMV-Kopplungswege und Störresistenz](30-M22-L04.md)
- [M22-L5 – Simulation, HIL und Reproduzierbarkeit](30-M22-L05.md)

### M23 – Technische Safety und Security

Sicherheitsanforderungen und Schutz gegen Manipulation werden systematisch unterschieden.

- [M23-L1 – Gefährdungen und Fehlermodi analysieren](30-M23-L01.md)
- [M23-L2 – Fail-Safe und Fault-Tolerant unterscheiden](30-M23-L02.md)
- [M23-L3 – Secure Boot und Firmware-Integrität](30-M23-L03.md)
- [M23-L4 – Threat Modeling an einem Sensorgerät](30-M23-L04.md)
- [M23-L5 – Nachweisgrenzen und Normenanwendung](30-M23-L05.md)

### M24 – Vertiefung integrierter und spezialisierter Sensorik

Spezialisierte Sensorprinzipien und integrierte Messsysteme vertiefen die Grundlagen.

- [M24-L1 – Rauschbegrenzte Sensor-Ausleseschaltungen](30-M24-L01.md)
- [M24-L2 – Mixed-Signal-Design und Wandlerwahl](30-M24-L02.md)
- [M24-L3 – Radar als Laufzeit- und Frequenzmessung](30-M24-L03.md)
- [M24-L4 – Ultraschall und akustische Verfahren](30-M24-L04.md)
- [M24-L5 – Biosensorprinzipien und Anwendungsgrenzen](30-M24-L05.md)

### M25 – Fortgeschrittener Systementwurf

Fortgeschrittene Entwurfs- und Nachweismethoden verbinden Architektur und Forschung.

- [M25-L1 – Verteilte Echtzeit und Ressourcenreservierung](30-M25-L01.md)
- [M25-L2 – Entwurfsmodelle für heterogene Plattformen](30-M25-L02.md)
- [M25-L3 – Formale Eigenschaften und Verifikation](30-M25-L03.md)
- [M25-L4 – Leistung, Energie und Genauigkeit co-optimieren](30-M25-L04.md)
- [M25-L5 – Forschungsergebnisse kritisch reproduzieren](30-M25-L05.md)

### M26 – Integrationsprojekte und wissenschaftlicher Nachweis

Zwei Simulationsprojekte führen Anforderungen, Messmodelle, Tests und Abschlussnachweise zusammen.

- [M26-L1 – Projekt A: Umweltmessgerät simulieren](30-M26-L01.md)
- [M26-L2 – Projekt B: Sensorknoten mit Fehlerfällen](30-M26-L02.md)
- [M26-L3 – Messunsicherheit und Timing budgetieren](30-M26-L03.md)
- [M26-L4 – Software- und Hardwaretests dokumentieren](30-M26-L04.md)
- [M26-L5 – Abschlussbericht, Reproduzierbarkeit und Grenzen](30-M26-L05.md)

## Lernweg und Nachweise {#S4}

Beginne bei M1 oder absolviere einen kurzen Voraussetzungencheck. Bearbeite je Lektion Modell, Hosttest, Selbstkontrolle und Quellen. Dokumentiere reale und simulierte Ergebnisse getrennt. Die Pflichtseiten [Studienweg](50-Study-Path.md) und [Quellenverzeichnis](60-Sources.md) helfen bei Reihenfolge und Belegprüfung. Im Quellenverzeichnis stehen übernommene und neue Belege mit unterschiedlichem Prüfstatus; keine pauschale Neuverifikation aller Links.
- [Einführung](10-Introduction.md)
