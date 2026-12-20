---
type: artikel
title: Ein neues NAS? Manchmal lohnt sich ein Blick auf das, was man bereits besitzt
description: Aus der Idee eines neuen SSD-NAS wurde die Wiederentdeckung vorhandener Technik. Wie ich mein altes TrueNAS wiederbelebt, modernisiert und ihm eine neue Aufgabe als Fotospeicher gegeben habe – ganz ohne zusätzliche Hardware und für exakt null Euro.
pubDate: 2026-12-20T11:56:03.113Z
draft: false
section: Erfahrungen
heroAlt: "Heimischer Arbeitsplatz mit NAS, Computer und Kaffeetasse im warmen Morgenlicht"
categories: []
tags: []
seoTitle: ""
seoDescription: ""
canonical: ""
ogImage: ""
fmContentType: artikel
updatedDate: 2026-12-20T12:04:21.528Z
heroImage: /images/heroes/nas-vorhandene-technik.png
---

Eigentlich begann alles mit einer sonntäglichen Überlegung bei einer Tasse Kaffee. Ein kompaktes, möglichst lautloses NAS auf SSD-Basis wäre doch eine interessante Ergänzung meiner heimischen IT-Infrastruktur.

Insbesondere die aktuellen Möglichkeiten von Unraid und kompakte Systeme wie die LincStation hatten mein Interesse geweckt.

## Zwischen Wunsch und Wirklichkeit

Die Idee eines kleinen, energieeffizienten SSD-NAS gefiel mir ausgesprochen gut. Weniger begeistert war ich allerdings von den aktuellen Preisen für SSDs. Selbst gebrauchte Enterprise-Laufwerke werden mittlerweile zu Preisen angeboten, bei denen ich mich ernsthaft nach dem Verhältnis von Kosten und Nutzen fragte.

Doch benötigte ich überhaupt ein neues System?

## Eine Bestandsaufnahme

Ein Blick auf meine vorhandene Infrastruktur brachte die eigentliche Lösung zum Vorschein.

Neben einem älteren QNAP-NAS betreibe ich ohnehin einen Proxmox-Server. Auf diesem befand sich noch eine inzwischen außer Betrieb genommene TrueNAS-Installation mit einer Samsung Enterprise-SSD von 960 GB.

Die Daten waren ebenfalls noch vorhanden. Im Zuge einer früheren Umstrukturierung hatte ich sie auf das QNAP übertragen, den ursprünglichen Speicher jedoch nicht gelöscht.

Anstatt also neue Hardware anzuschaffen, erschien es sinnvoll, die vorhandenen Ressourcen neu zu bewerten.

## Von TrueNAS CORE zu SCALE

Die bisherige Installation basierte noch auf TrueNAS CORE. Anstatt das System vollständig neu aufzusetzen, entschied ich mich für eine schrittweise Migration zu TrueNAS SCALE.

Über mehrere Zwischenversionen führte der Weg von Dragonfish über Electric Eel und Fangtooth schließlich zu TrueNAS 25.10.8 Goldeye.

Abgesehen von einem fehlgeschlagenen Download verlief die Migration erfreulich unkompliziert. Der vorhandene ZFS-Pool wurde übernommen, die SMB-Freigaben funktionierten weiterhin und sämtliche Dateien waren wie gewohnt über den Finder erreichbar.

Auf eine Aktualisierung der ZFS-Feature-Flags verzichtete ich bewusst, um mir die Möglichkeit einer Rückkehr zu einer älteren Systemversion nicht unnötig einzuschränken.

## Eine neue Aufgabe für vorhandene Hardware

Mit vier virtuellen CPU-Kernen und 8 GB Arbeitsspeicher zeigt sich das virtualisierte TrueNAS im bisherigen Betrieb ausgesprochen genügsam.

Künftig soll es vor allem als schneller und lautloser Speicher für meine fotografischen Arbeiten dienen. Das QNAP bleibt als ergänzender Archiv- und Backupspeicher erhalten.

Damit ergeben sich zwei unterschiedliche Aufgabenbereiche für die bereits vorhandenen Systeme, ohne dass zusätzliche Hardware erforderlich wäre.

## Fazit

Aus der ursprünglichen Überlegung, ein neues NAS anzuschaffen, wurde letztlich die Modernisierung eines vorhandenen Systems.

Die Investitionskosten betrugen exakt null Euro.

Natürlich bleibt der verfügbare Speicherplatz begrenzt. Aber solange dieser meinen tatsächlichen Anforderungen genügt, besteht kein Grund, daran etwas zu ändern.

Manchmal ist die interessanteste technische Lösung eben nicht die Anschaffung neuer Hardware, sondern die Wiederentdeckung dessen, was man bereits besitzt.
