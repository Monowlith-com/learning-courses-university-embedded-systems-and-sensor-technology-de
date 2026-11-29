---
document_id: "university_embedded_systems_de:introduction"
series_id: "university_embedded_systems_de:_index"
series_part: 1
document_version: "0.1.1"
created: "2026-11-26"
updated: "2026-11-29"
title: "Einführung – Embedded Systems und Sensorik"
author: "Stephan Kühn"
document_type: "Begleitmaterial"
project_name: "Learning Courses"
course: "Embedded Systems und Sensorik"
language: "de"
group: "Begleitmaterial"
study_level: "Bachelor/Master"
study_role: "Facheinstieg"
categories: ["Bildung/Lernkurse", "Hochschule/Embedded Systems und Sensorik"]
keywords: ["Embedded Systems und Sensorik", "Einführung", "Embedded Systems und Sensorik"]
website: "https://monowlith.com"
github: "https://github.com/monowlith-com/learning-courses-university-embedded-systems-and-sensor-technology-de"
license: "CC BY-NC-SA 4.0 International"
---
# Einführung – Embedded Systems und Sensorik {#introduction}

## Rechner als Teil der physischen Welt {#S1}

Ein eingebettetes System ist ein Rechner, der als Bestandteil eines technischen Geräts eine bestimmte Aufgabe erfüllt. Anders als ein allgemeiner Arbeitsplatzrechner ist seine Funktion häufig eng an die Umgebung gebunden. Ein Temperaturregler verarbeitet Messwerte, eine Maschine überwacht ihre Betriebszustände, und ein tragbares Messgerät muss mit begrenzter Batterieenergie auskommen. Sensoren machen physikalische Größen für solche Rechner zugänglich. Sie bilden damit eine Verbindung zwischen dem beobachteten Vorgang und seiner digitalen Beschreibung.

## Warum zuverlässige Messsysteme wichtig sind {#S6}

Eingebettete Systeme machen es möglich, physische Vorgänge vor Ort zu beobachten und Geräte darauf reagieren zu lassen. In der Gebäudeautomation kann dies den Betrieb an den tatsächlichen Bedarf anpassen; in der Industrie helfen Messdaten, Abweichungen zu erkennen. Dabei reicht eine schnelle Berechnung allein nicht aus: Fehlerhafte oder verspätete Daten können zu unangemessenen Entscheidungen führen.

## Vom Mikroprozessor zum vernetzten Gerät {#S7}

Ein wichtiger Entwicklungsschritt war die Integration der zentralen Recheneinheit auf einem Chip. Der Intel 4004 von 1971 ist ein Beispiel dafür; er benötigte noch zusätzliche Bausteine. Mikrocontroller integrieren dagegen typischerweise Prozessor, Speicher und Ein-/Ausgabefunktionen für Geräteaufgaben. Die Integration erleichtert es, Rechenfunktionen unmittelbar in technische Geräte einzubauen.

## Entwurf unter Randbedingungen {#S3}

Ein Sensorknoten soll vielleicht lange ohne Batteriewechsel arbeiten und trotzdem seltene Ereignisse rechtzeitig erfassen. Häufigere Messungen liefern mehr Daten, beanspruchen aber Ressourcen. Eine Übertragung über ein Netzwerk kann zusätzliche Verzögerungen verursachen. Die sinnvolle Lösung hängt vom Zweck des Geräts und den Folgen einer verspäteten oder fehlerhaften Meldung ab.

Welche Messgröße und welcher Messbereich sind erforderlich? Welche Antwortzeit muss das System einhalten? Wie lassen sich Fehler erkennen und begrenzte Ressourcen so einsetzen, dass die vorgesehene Funktion zuverlässig erfüllt wird?

## Von der Messung zur Entscheidung {#S2}

Betrachte als Beispiel ein Gerät zur Überwachung der Raumtemperatur. Das Sensorelement wandelt einen physikalischen Einfluss in ein elektrisches Signal um. Eine Schaltung bereitet das Signal auf; ein Wandler stellt einen digitalen Wert bereit. Die Firmware kann mehrere Werte mitteln, eine Änderung erkennen oder eine Meldung auslösen. Jede dieser Stufen beeinflusst, was am Ende über die Temperatur ausgesagt werden kann.

Eine Zahl mit vielen Nachkommastellen ist deshalb nicht automatisch eine genaue Messung. Der Messort, die Reaktionszeit, elektrische Störungen und die Kalibrierung können die Aussage begrenzen. Auch eine mathematisch richtige Auswertung kann zu einer falschen Entscheidung führen, wenn die Eingangsdaten unzuverlässig sind. Wer eingebettete Messsysteme entwickelt, muss daher sowohl die Eigenschaften der Messkette als auch die Verarbeitung im Rechner verstehen.

Digitale Schaltungen und Mikrocontroller übernehmen die Verarbeitung; Sensorik, analoge Signalaufbereitung und Analog-Digital-Wandlung bilden den Eingangspfad. Firmware, Zeitsteuerung und Kommunikationsschnittstellen verbinden die Teilfunktionen. Ein geschlossenes Regelsystem kann zusätzlich über einen Aktor auf den beobachteten Prozess einwirken.

## Methoden: Kalibrierung und Systemnachweise {#S8}

Systemtechnik macht solche Zielkonflikte sichtbar. Das NASA-Handbuch zur Systemtechnik erläutert, warum technische Anforderungen, Schnittstellen und Nachweise gemeinsam betrachtet werden müssen. Übertragen auf ein eingebettetes Messgerät bedeutet das: Vor der Wahl einer Schaltung oder eines Algorithmus ist zu klären, welche Funktion unter welchen Bedingungen erfüllt werden soll und wie sich dies überprüfen lässt.

Bei einer Kalibrierung wird unter festgelegten Bedingungen eine Beziehung zwischen Referenzwerten und Anzeigen einschließlich ihrer Unsicherheiten ermittelt. Sie ist nicht mit einer Justierung gleichzusetzen (VIM 2.39). Simulationen, Messungen am realen Gerät, Zeitmessungen und gezielte Fehlertests liefern unterschiedliche Nachweise. Die Ergebnisse sind an den zuvor festgelegten Anforderungen zu messen.

## Anwendungen in realen Umgebungen {#S9}

Diese Fragen begegnen in der Gebäudeautomation, in industriellen Messsystemen, im Verkehr und in wissenschaftlichen Experimenten. Die Anforderungen unterscheiden sich je nach Anwendung. Ein experimenteller Prototyp und ein sicherheitsrelevantes Seriengerät benötigen beispielsweise unterschiedliche Nachweise. Ein erfolgreicher Test am Rechner allein belegt noch keine zuverlässige Funktion unter realen Umgebungsbedingungen.

## Zusammenspiel der Disziplinen {#S10}

Das Fach ist aus der Verbindung von Elektronik, Informatik, Messtechnik und Systemtechnik entstanden. Die zunehmende Integration von Rechenfunktionen in Geräte hat die gemeinsame Betrachtung dieser Disziplinen wichtiger gemacht. Die Perspektive cyber-physikalischer Systeme erweitert den Blick auf die Wechselwirkung zwischen digitalen und physischen Komponenten sowie den Menschen, die sie nutzen. Das Rahmenwerk des NIST benennt dabei unter anderem Zeitverhalten, Daten, Vertrauenswürdigkeit und Systemgrenzen als Gesichtspunkte der Analyse.

Die Physik beschreibt die Messgröße und das Sensorprinzip, Elektrotechnik die Schaltung und Signalaufbereitung, Informatik die Algorithmen und das Zeitverhalten der Software. Regelungstechnik betrachtet die Rückwirkung von Stellgrößen auf den Prozess. Die Systemtechnik verbindet diese Perspektiven zu überprüfbaren Anforderungen und Schnittstellen.

## Vernetzung und Gerätesicherheit {#S11}

Bei vernetzten Sensoren müssen neben der Messfunktion auch Kommunikationsausfälle, unbefugte Zugriffe und die Pflege der Firmware berücksichtigt werden. Der NIST-Katalog für IoT-Geräte beschreibt unter anderem Geräteidentifikation, Datenschutz, Zugangsbeschränkungen und sichere Softwareaktualisierungen. Welche Fähigkeiten erforderlich sind, hängt vom Einsatzfall und seinem Risiko ab. Vernetzung allein verbessert weder die Messgenauigkeit noch die Betriebssicherheit.

## Ausblick: verlässliche eingebettete Systeme {#S4}

Das Fach verbindet physikalische Messung, digitale Verarbeitung und nachweisbares Verhalten unter realen Randbedingungen. Entscheidend ist, dass eine technische Entscheidung auf geeigneten Daten beruht und die Funktion unter den vorgesehenen Bedingungen überprüfbar bleibt. Die [Kursübersicht](20-Overview.md) zeigt den darauf aufbauenden Lernweg; der [Studienweg](50-Study-Path.md) bietet weitere Orientierung.

## Quellen (extern) {#S5}

- [NIST – Framework for Cyber-Physical Systems: Volume 1, Overview](https://www.nist.gov/publications/framework-cyber-physical-systems-volume-1-overview) · Abstract: Wechselwirkung der Komponenten und Analysegesichtspunkte · Zuletzt abgerufen: 2026-11-22 · Inhaltlich geprüft: 2026-11-26
- [NASA – Fundamentals of Systems Engineering](https://www.nasa.gov/reference/2-0-fundamentals-of-systems-engineering/) · Kapitel 2, Einleitung und 2.1: Anforderungen, Schnittstellen, Integration und Nachweise · Zuletzt abgerufen: 2026-11-22 · Inhaltlich geprüft: 2026-11-26
- [Computer History Museum – 1971: Microprocessor Integrates CPU Function onto a Single Chip](https://www.computerhistory.org/siliconengine/microprocessor-integrates-cpu-function-onto-a-single-chip/) · Entwicklung des 4004 und Mikrocontroller · Zuletzt abgerufen: 2026-11-29 · Inhaltlich geprüft: 2026-11-29
- [NIST – Technical Device Cybersecurity Capabilities Catalog](https://pages.nist.gov/IoT-Device-Cybersecurity-Requirement-Catalogs/technical/) · Geräteidentifikation, Daten- und Schnittstellenschutz, sichere Updates · Zuletzt abgerufen: 2026-11-29 · Inhaltlich geprüft: 2026-11-29
- [BIPM/JCGM – VIM 2.39: Calibration](https://jcgm.bipm.org/vim/en/2.39.html) · Definition und Abgrenzung von Justierung · Zuletzt abgerufen: 2026-11-29 · Inhaltlich geprüft: 2026-11-29
