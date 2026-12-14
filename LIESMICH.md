# Inventur-Abgleich – Version 3 (Abgleich nach Gebäude)

## Was ist neu
- **Abgleich nach Gebäude statt nach Raum.** Oben wählen Sie das Gebäude, in dem Sie scannen. Die Namen der Gebäude kommen aus der MACH-Liste (Spalten Campus und Gebäude, z. B. „KR Süd · A (KR)“). Abgeglichen wird die Anlagennummer mit dem Gebäude.
- **Ein Raum ist freiwillig.** Sie können ihn eintragen, müssen es aber nicht.
- **Inventarbereich je Position.** Mehrere Bereichslisten (z. B. V431, V427) oder eine Gesamtliste können zusammen geladen werden. Jede Position behält ihren Bereich. Danach kann nach Bereich gefiltert werden.
- **Statusmeldungen beim Scannen:**
  - Vorhanden
  - Laut MACH in anderem Gebäude
  - Gehört zu anderem Inventarbereich
  - Nicht in der Liste
- **Uminventarisierung vormerken.** Dafür sind ein Zielbereich und eine Begründung nötig.
- **Excel-Ergebnis mit dem Blatt „Änderungen für MACH“.** Es listet:
  - abweichende Gebäude,
  - Uminventarisierungen,
  - Nummern, die nicht in der Liste stehen,
  - ergänzte Angaben.
- **Speicher für mehrere tausend Positionen.** Getestet wurde mit 8.000 Positionen.
- **Daten früherer Versionen.** Wird die App unter derselben Adresse geöffnet, übernimmt sie die Daten der Vorversion einmalig.

## Woher kommt der Inventarbereich?
In der MACH-Excel steht der Bereich nur einmal am Ende der Datei („Ausprägung: V431“). Er steht nicht in jeder Zeile.
- Bei einer **Bereichsliste** wird diese Angabe übernommen. In der Vorschau können Sie sie vor dem Laden ändern.
- Bei einer **Gesamtliste** erkennt die App Zwischenüberschriften der Form „Inventarbereich V431“, falls der Export solche enthält.
- **Noch nicht bestätigt:** Wie eine echte Gesamtliste aus MACH aussieht, ist nicht bekannt. Bitte schicken Sie ein Beispiel, damit das geprüft werden kann. Wenn der Bereich darin fehlt, lässt sich die Gesamtliste auch als mehrere Bereichslisten laden.

## Dateien
- `Inventur-Abgleich.html` – für den PC. Doppelklicken, das Programm läuft im Browser. Die Daten bleiben auf diesem PC, in diesem Browser.
- `handy-app/` – für das Handy. Die App muss auf einer https-Adresse liegen, z. B. GitHub Pages oder einem Webspace der Hochschule. Danach im Browser „App installieren“ wählen. Sie funktioniert dann auch ohne Netz.

**Wichtig:** Legen Sie keine echten Inventarlisten in den Webordner. Die Listen werden in der App geladen und nur auf dem Gerät gespeichert.

## Datensicherung
Unter „Liste & Daten“ können Sie die Datensicherung speichern. Tun Sie das regelmäßig, denn Browserdaten können beim Löschen des Verlaufs verloren gehen. Sicherungen der Versionen 1 und 2 lassen sich ebenfalls laden.

## Getestet
Getestet wurde automatisch in Chrome (Desktop und Handy-Ansicht mit simulierter Kamera), nicht auf echten Handys:
- Gebäude über den Orts-Barcode wählen,
- Etikett scannen,
- Aufkleberfoto lesen,
- Arbeiten ohne Netz,
- Installierbarkeit,
- PC-Datei per Doppelklick,
- 8.000 Positionen.

Andere Browser (Firefox, Safari/iPhone) wurden nicht getestet.
