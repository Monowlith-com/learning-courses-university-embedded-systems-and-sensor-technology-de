---
document_id: "university_embedded_systems_de:introduction"
series_id: "university_embedded_systems_de:_index"
series_part: 1
document_version: "0.1.0"
created: "2026-11-26"
updated: "2026-11-26"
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

Das Fach ist aus der Verbindung von Elektronik, Informatik, Messtechnik und Systemtechnik entstanden. Die zunehmende Integration von Rechenfunktionen in Geräte hat die gemeinsame Betrachtung dieser Disziplinen wichtiger gemacht. Die Perspektive cyber-physikalischer Systeme erweitert den Blick auf die Wechselwirkung zwischen digitalen und physischen Komponenten sowie den Menschen, die sie nutzen. Das Rahmenwerk des NIST benennt dabei unter anderem Zeitverhalten, Daten, Vertrauenswürdigkeit und Systemgrenzen als Gesichtspunkte der Analyse.

## Von der Messung zur Entscheidung {#S2}

Betrachte als Beispiel ein Gerät zur Überwachung der Raumtemperatur. Das Sensorelement wandelt einen physikalischen Einfluss in ein elektrisches Signal um. Eine Schaltung bereitet das Signal auf; ein Wandler stellt einen digitalen Wert bereit. Die Firmware kann mehrere Werte mitteln, eine Änderung erkennen oder eine Meldung auslösen. Jede dieser Stufen beeinflusst, was am Ende über die Temperatur ausgesagt werden kann.

Eine Zahl mit vielen Nachkommastellen ist deshalb nicht automatisch eine genaue Messung. Der Messort, die Reaktionszeit, elektrische Störungen und die Kalibrierung können die Aussage begrenzen. Auch eine mathematisch richtige Auswertung kann zu einer falschen Entscheidung führen, wenn die Eingangsdaten unzuverlässig sind. Wer eingebettete Messsysteme entwickelt, muss daher sowohl die Eigenschaften der Messkette als auch die Verarbeitung im Rechner verstehen.

## Entwurf unter Randbedingungen {#S3}

Ein Sensorknoten soll vielleicht lange ohne Batteriewechsel arbeiten und trotzdem seltene Ereignisse rechtzeitig erfassen. Häufigere Messungen liefern mehr Daten, beanspruchen aber Ressourcen. Eine Übertragung über ein Netzwerk kann zusätzliche Verzögerungen verursachen. Die sinnvolle Lösung hängt vom Zweck des Geräts und den Folgen einer verspäteten oder fehlerhaften Meldung ab.

Systemtechnik macht solche Zielkonflikte sichtbar. Das NASA-Handbuch zur Systemtechnik erläutert, warum technische Anforderungen, Schnittstellen und Nachweise gemeinsam betrachtet werden müssen. Übertragen auf ein eingebettetes Messgerät bedeutet das: Vor der Wahl einer Schaltung oder eines Algorithmus ist zu klären, welche Funktion unter welchen Bedingungen erfüllt werden soll und wie sich dies überprüfen lässt.

Diese Fragen begegnen in der Gebäudeautomation, in industriellen Messsystemen, im Verkehr und in wissenschaftlichen Experimenten. Die Anforderungen unterscheiden sich je nach Anwendung. Ein experimenteller Prototyp und ein sicherheitsrelevantes Seriengerät benötigen beispielsweise unterschiedliche Nachweise. Ein erfolgreicher Test am Rechner allein belegt noch keine zuverlässige Funktion unter realen Umgebungsbedingungen.

## Was der Kurs vermittelt {#S4}

Die Lernenden erwerben ein Verständnis für digitale Schaltungen, Mikrocontroller, hardwarenahe Software und deren Zeitverhalten. Darauf aufbauend untersuchen sie Sensorprinzipien, Messsignale, Kalibrierung, Unsicherheit und die Verbindung mehrerer Sensoren. Sie lernen, begrenzte Speicher- und Energieressourcen bei technischen Entscheidungen zu berücksichtigen und das Zusammenwirken von Komponenten zu modellieren.

Im Mittelpunkt steht nicht das Auswendiglernen einzelner Produktnamen, sondern die Fähigkeit, Anforderungen und Ergebnisse nachvollziehbar miteinander zu verbinden. Dazu gehört, eine Messung zu interpretieren, eine zeitliche Anforderung zu prüfen und einen Fehlerfall bewusst zu untersuchen. Die Integrationsaufgaben ermöglichen es, diese Fähigkeiten in einer dokumentierten Simulation zusammenzuführen. Wer später in der Entwicklung, Prüfung oder Forschung arbeitet, kann auf diese Denkweise aufbauen; auch im Alltag hilft sie, technische Messwerte und automatisierte Entscheidungen kritisch einzuordnen.

[Zur Kursübersicht](20-Overview.md) · [Zum Studienweg](50-Study-Path.md)

## Quellen (extern) {#S5}

- [NIST – Framework for Cyber-Physical Systems: Volume 1, Overview](https://www.nist.gov/publications/framework-cyber-physical-systems-volume-1-overview) · Abstract: Wechselwirkung der Komponenten und Analysegesichtspunkte · Zuletzt abgerufen: 2026-11-22 · Inhaltlich geprüft: 2026-11-26
- [NASA – Fundamentals of Systems Engineering](https://www.nasa.gov/reference/2-0-fundamentals-of-systems-engineering/) · Kapitel 2, Einleitung und 2.1: Anforderungen, Schnittstellen, Integration und Nachweise · Zuletzt abgerufen: 2026-11-22 · Inhaltlich geprüft: 2026-11-26
