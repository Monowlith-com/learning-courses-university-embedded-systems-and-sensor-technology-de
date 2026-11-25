---
document_id: "university_embedded_systems_de:_index"
series_id: "university_embedded_systems_de:_index"
series_part: 1
document_version: "0.1.2"
created: "2026-11-22"
updated: "2026-11-24"
title: "Kursübersicht – Embedded Systems und Sensorik"
author: "Stephan Kühn"
document_type: "Begleitseite"
project_name: "Learning Courses"
course: "Embedded Systems und Sensorik"
language: "de"
group: "Gesamtkurs"
study_level: "Bachelor/Master"
study_role: "Kurseinstieg"
categories: ["Bildung/Lernkurse", "Hochschule/Embedded Systems und Sensorik"]
keywords: ["Embedded Systems", "Sensorik", "Studienweg", "Quellen", "Selbststudium"]
website: "https://monowlith.com"
github: "https://github.com/monowlith-com/learning-courses-university-embedded-systems-and-sensor-technology-de"
license: "CC BY-NC-SA 4.0 International"
---

# Kursübersicht – Embedded Systems und Sensorik {#kurseinstieg}

## Ziel und Umfang {#S1}

Dieser zweisprachig verfasste Selbstlernkurs verbindet Hard- und Firmwaregrundlagen, Sensorprinzipien, Messketten, Echtzeitverhalten, Systemprüfung sowie fachliche Vertiefung. Enthalten sind **26 Module mit jeweils fünf Lektionen** (130 Lektionen je Sprache) und je ein eigenständiges Lehrdiagramm pro Lektion. Die Inhalte sind Arbeitsentwürfe ohne zentrale Fachabnahme.

## Voraussetzungen und Lernziel {#S2}

Für M1–M11 werden elementare Mathematik, Programmierung und Elektrotechnik empfohlen. M12 und M23–M25 richten sich an fortgeschrittene Studierende; fehlende Grundlagen sind vorher gezielt nachzuarbeiten. Das Ziel ist die Fähigkeit, ein eingebettetes Messsystem nachvollziehbar zu modellieren, zu programmieren, zu prüfen und seine Grenzen zu benennen. Kein Labor-, Zertifizierungs- oder Studienabschluss wird ersetzt.

## Module und Direktlinks {#S3}

### M1 – Systemdenken und eingebettete Systeme

- [M1-L1 – Cyber-physikalische Systeme abgrenzen](M1-L1.md)
- [M1-L2 – Aufgaben und Randbedingungen definieren](M1-L2.md)
- [M1-L3 – Physikalisch-digitale Wirkungsketten modellieren](M1-L3.md)
- [M1-L4 – Schnittstellen und Architektur skizzieren](M1-L4.md)
- [M1-L5 – Verifikation und Nachweisplan vorbereiten](M1-L5.md)

### M2 – Elektrische Grundlagen für Schnittstellen

- [M2-L1 – Spannung, Strom und Bezugspotenzial](M2-L1.md)
- [M2-L2 – Widerstandsnetzwerke und Spannungsteiler](M2-L2.md)
- [M2-L3 – Impedanz, RC-Zeitkonstante und Filterintuition](M2-L3.md)
- [M2-L4 – Schutz, Pegel und Niederspannungsgrenzen](M2-L4.md)
- [M2-L5 – Datenblätter, Toleranzen und Messprotokolle](M2-L5.md)

### M3 – Digitale Schaltungstechnik

- [M3-L1 – Logikpegel und Boolesche Funktionen](M3-L1.md)
- [M3-L2 – Kombinatorik und Zustandsautomaten](M3-L2.md)
- [M3-L3 – Flipflops, Register und Zähler](M3-L3.md)
- [M3-L4 – Takt, Setup, Hold und Metastabilität](M3-L4.md)
- [M3-L5 – Digitale Schaltungen simulieren und testen](M3-L5.md)

### M4 – Mikrocontroller und SoC-Architektur

- [M4-L1 – CPU, Register und Befehlspfad](M4-L1.md)
- [M4-L2 – Speicherraum und Speicherabbild](M4-L2.md)
- [M4-L3 – GPIO und Speicherabbild der Peripherie](M4-L3.md)
- [M4-L4 – Taktbaum, Reset und Bootsequenz](M4-L4.md)
- [M4-L5 – Datenblatt und Referenzhandbuch lesen](M4-L5.md)

### M5 – Firmware mit C und C++

- [M5-L1 – Bitoperationen und feste Integerbreiten](M5-L1.md)
- [M5-L2 – Zeiger und Registerzugriffe](M5-L2.md)
- [M5-L3 – Übersetzung, Linker und Speichersegmente](M5-L3.md)
- [M5-L4 – Zustandsbasierte Firmwarearchitektur](M5-L4.md)
- [M5-L5 – Modultests und Host-Simulation](M5-L5.md)

### M6 – Interrupts, Timer und Zeitbasis

- [M6-L1 – Polling und Interrupts vergleichen](M6-L1.md)
- [M6-L2 – ISR-Laufzeit und Ereignisfolgen](M6-L2.md)
- [M6-L3 – Timer, Capture und PWM](M6-L3.md)
- [M6-L4 – Zeitstempel, Überläufe und Jitter](M6-L4.md)
- [M6-L5 – Interrupt-Fehlerbilder reproduzieren](M6-L5.md)

### M7 – Serielle Schnittstellen und Busse

- [M7-L1 – UART-Framing und Diagnose](M7-L1.md)
- [M7-L2 – I²C-Adressierung, ACK und Timing](M7-L2.md)
- [M7-L3 – SPI-Modi und Chip-Select](M7-L3.md)
- [M7-L4 – CAN-Nachrichten und Fehlerkonzepte](M7-L4.md)
- [M7-L5 – Protokollanalysator als Simulation](M7-L5.md)

### M8 – Firmwarearchitektur und Treiber

- [M8-L1 – Hardwareabstraktion und Treibergrenzen](M8-L1.md)
- [M8-L2 – Zustandsmaschinen und ereignisbasierter Aufbau](M8-L2.md)
- [M8-L3 – Fehlersignalisierung und Recovery](M8-L3.md)
- [M8-L4 – Testbare Firmware-Schnittstellen](M8-L4.md)
- [M8-L5 – Konfigurationsmanagement und reproduzierbare Builds](M8-L5.md)

### M9 – RTOS und Nebenläufigkeit

- [M9-L1 – Tasks und Scheduling-Grundbegriffe](M9-L1.md)
- [M9-L2 – Semaphore, Mutex und Queues](M9-L2.md)
- [M9-L3 – Interrupt-zu-Task-Kommunikation](M9-L3.md)
- [M9-L4 – Ressourcenkonflikte und Priority Inversion](M9-L4.md)
- [M9-L5 – Deterministische Tests paralleler Abläufe](M9-L5.md)

### M10 – Zeitverhalten und Echtzeitanalyse

- [M10-L1 – Deadlines und Perioden unterscheiden](M10-L1.md)
- [M10-L2 – Antwortzeit und WCET abschätzen](M10-L2.md)
- [M10-L3 – Festprioritäts-Scheduling prüfen](M10-L3.md)
- [M10-L4 – EDF und Lastgrenzen vergleichen](M10-L4.md)
- [M10-L5 – Timing- und Messnachweise dokumentieren](M10-L5.md)

### M11 – Energie, Robustheit und Ressourcen

- [M11-L1 – Speicher- und Laufzeitbudget aufstellen](M11-L1.md)
- [M11-L2 – Leistungsaufnahme und Energie bilanzieren](M11-L2.md)
- [M11-L3 – Sleep-Modi und Wake-up-Quellen](M11-L3.md)
- [M11-L4 – Brownout, Watchdog und Fehlerzustände](M11-L4.md)
- [M11-L5 – Energie-Latenz-Kompromisse evaluieren](M11-L5.md)

### M12 – Systemmodellierung und Hardware/Software-Partitionierung

- [M12-L1 – Diskrete Zustandsmodelle](M12-L1.md)
- [M12-L2 – Datenfluss- und Ereignismodelle](M12-L2.md)
- [M12-L3 – Hardware/Software-Partitionen vergleichen](M12-L3.md)
- [M12-L4 – Simulation gegen Spezifikation prüfen](M12-L4.md)
- [M12-L5 – Verifikation modellierter Eigenschaften](M12-L5.md)

### M13 – Messkette und Messgrößen

- [M13-L1 – Messgröße, Messobjekt und Einflussgrößen](M13-L1.md)
- [M13-L2 – Transduktion bis digitaler Messwert](M13-L2.md)
- [M13-L3 – Kennlinie und Empfindlichkeit](M13-L3.md)
- [M13-L4 – Messbereich, Auflösung und Dynamik](M13-L4.md)
- [M13-L5 – Messkette für einen Temperatursensor entwerfen](M13-L5.md)

### M14 – Physikalische Sensorprinzipien

- [M14-L1 – Resistive und kapazitive Sensorwirkung](M14-L1.md)
- [M14-L2 – Induktive und magnetische Sensorwirkung](M14-L2.md)
- [M14-L3 – Thermische Messprinzipien](M14-L3.md)
- [M14-L4 – Optische und photoelektrische Sensorik](M14-L4.md)
- [M14-L5 – Inertial- und Drucksensoren](M14-L5.md)

### M15 – Sensorelemente, MEMS und Mikrosysteme

- [M15-L1 – Halbleitersensor und Transduktionsmechanismus](M15-L1.md)
- [M15-L2 – MEMS-Strukturen und mechanische Größen](M15-L2.md)
- [M15-L3 – Sensorgehäuse, Montage und Drift](M15-L3.md)
- [M15-L4 – Störeinflüsse und Querempfindlichkeiten](M15-L4.md)
- [M15-L5 – Sensorwahl anhand eines Messszenarios](M15-L5.md)

### M16 – Analoge Signalaufbereitung

- [M16-L1 – Quellimpedanz, Eingangslast und Puffer](M16-L1.md)
- [M16-L2 – Operationsverstärker: Verstärkung und Grenzwerte](M16-L2.md)
- [M16-L3 – Differenzverstärkung und ratiometrische Brückenmessung](M16-L3.md)
- [M16-L4 – Rauschquellen, Bandbreite und Fehlerbudget](M16-L4.md)
- [M16-L5 – Analoge Tiefpässe, Anti-Aliasing und ADC-Einschwingen](M16-L5.md)

### M17 – Abtastung und Wandler

- [M17-L1 – Abtasttheorem und Aliasing](M17-L1.md)
- [M17-L2 – Quantisierung, Auflösung und ENOB](M17-L2.md)
- [M17-L3 – ADC-Architekturen und Referenzen](M17-L3.md)
- [M17-L4 – DAC und Rückkopplungspfade](M17-L4.md)
- [M17-L5 – Takt- und Abtastfehler nachweisen](M17-L5.md)

### M18 – Digitale Sensordatenverarbeitung

- [M18-L1 – Digitale Signale und Differenzengleichungen](M18-L1.md)
- [M18-L2 – FIR- und IIR-Filter vergleichen](M18-L2.md)
- [M18-L3 – Spektren und diskrete Fouriertransformation](M18-L3.md)
- [M18-L4 – Offsetkompensation und Ausreißer](M18-L4.md)
- [M18-L5 – Signalpfad mit Testdaten validieren](M18-L5.md)

### M19 – Kalibrierung und Messunsicherheit

- [M19-L1 – Kalibrierung, Justierung und Rückführung](M19-L1.md)
- [M19-L2 – Statische und dynamische Fehlerquellen](M19-L2.md)
- [M19-L3 – Typ-A- und Typ-B-Unsicherheit](M19-L3.md)
- [M19-L4 – Unsicherheiten kombinieren und berichten](M19-L4.md)
- [M19-L5 – Messbericht mit begründeten Grenzen](M19-L5.md)

### M20 – Mehrsensorik und Datenfusion

- [M20-L1 – Zeitstempel und Sensor-Synchronisierung](M20-L1.md)
- [M20-L2 – Komplementäre Messungen vergleichen](M20-L2.md)
- [M20-L3 – Gewichtete Schätzer und Varianz](M20-L3.md)
- [M20-L4 – Kalman-Filter an linearem Beispiel](M20-L4.md)
- [M20-L5 – Fusion gegen unabhängige Referenz prüfen](M20-L5.md)

### M21 – Vernetzte Sensorsysteme

- [M21-L1 – Lokale Sensorbusse als Gesamtsystem](M21-L1.md)
- [M21-L2 – Paketformate, CRC und Fehlerraten](M21-L2.md)
- [M21-L3 – Funkknoten und Latenzbudgets](M21-L3.md)
- [M21-L4 – Takt- und Datenkonsistenz im Netz](M21-L4.md)
- [M21-L5 – Energie und Robustheit beim Datenversand](M21-L5.md)

### M22 – Test, Labor und elektromagnetische Verträglichkeit

- [M22-L1 – Messaufbau, Instrumente und Protokoll](M22-L1.md)
- [M22-L2 – Oszilloskop- und Logikauswertung](M22-L2.md)
- [M22-L3 – Grenzwerte und Fehlerfälle testen](M22-L3.md)
- [M22-L4 – EMV-Kopplungswege und Störresistenz](M22-L4.md)
- [M22-L5 – Simulation, HIL und Reproduzierbarkeit](M22-L5.md)

### M23 – Technische Safety und Security

- [M23-L1 – Gefährdungen und Fehlermodi analysieren](M23-L1.md)
- [M23-L2 – Fail-Safe und Fault-Tolerant unterscheiden](M23-L2.md)
- [M23-L3 – Secure Boot und Firmware-Integrität](M23-L3.md)
- [M23-L4 – Threat Modeling an einem Sensorgerät](M23-L4.md)
- [M23-L5 – Nachweisgrenzen und Normenanwendung](M23-L5.md)

### M24 – Vertiefung integrierter und spezialisierter Sensorik

- [M24-L1 – Rauschbegrenzte Sensor-Ausleseschaltungen](M24-L1.md)
- [M24-L2 – Mixed-Signal-Design und Wandlerwahl](M24-L2.md)
- [M24-L3 – Radar als Laufzeit- und Frequenzmessung](M24-L3.md)
- [M24-L4 – Ultraschall und akustische Verfahren](M24-L4.md)
- [M24-L5 – Biosensorprinzipien und Anwendungsgrenzen](M24-L5.md)

### M25 – Fortgeschrittener Systementwurf

- [M25-L1 – Verteilte Echtzeit und Ressourcenreservierung](M25-L1.md)
- [M25-L2 – Entwurfsmodelle für heterogene Plattformen](M25-L2.md)
- [M25-L3 – Formale Eigenschaften und Verifikation](M25-L3.md)
- [M25-L4 – Leistung, Energie und Genauigkeit co-optimieren](M25-L4.md)
- [M25-L5 – Forschungsergebnisse kritisch reproduzieren](M25-L5.md)

### M26 – Integrationsprojekte und wissenschaftlicher Nachweis

- [M26-L1 – Projekt A: Umweltmessgerät simulieren](M26-L1.md)
- [M26-L2 – Projekt B: Sensorknoten mit Fehlerfällen](M26-L2.md)
- [M26-L3 – Messunsicherheit und Timing budgetieren](M26-L3.md)
- [M26-L4 – Software- und Hardwaretests dokumentieren](M26-L4.md)
- [M26-L5 – Abschlussbericht, Reproduzierbarkeit und Grenzen](M26-L5.md)

## Lernweg und Nachweise {#S4}

Beginne bei M1 oder absolviere einen kurzen Voraussetzungencheck. Bearbeite je Lektion Modell, Hosttest, Selbstkontrolle und Quellen. Dokumentiere reale und simulierte Ergebnisse getrennt. Die Pflichtseiten [Studienweg](pages/studienweg.md) und [Quellenverzeichnis](pages/quellenverzeichnis.md) helfen bei Reihenfolge und Belegprüfung. Im Quellenverzeichnis stehen übernommene und neue Belege mit unterschiedlichem Prüfstatus; keine pauschale Neuverifikation aller Links.
