# AbwesenheitsManager

Mit dem **AbwesenheitsManager** pflegen Administratoren zentrale Abwesenheitsnotizen für Microsoft 365 und Exchange Online. Sie legen fest, welche Texte für interne und externe Empfänger gelten und welche Postfächer die Anwendung prüfen soll. Mitarbeitende können persönliche Angaben wie Rückkehrdatum und Vertretung in den vorgesehenen Feldern selbst ändern.

**Aktive und geplante Abwesenheitsnotizen bleiben unangetastet.** Die Anwendung prüft und korrigiert nur Postfächer mit deaktivierten automatischen Antworten. Sie schaltet den Versand der Antworten nicht ein.

## Inhaltsverzeichnis

- [Vorlagen gestalten](#vorlagen-gestalten)
- [Postfächer und Gruppen auswählen](#auswahl)
- [Änderungen vorab prüfen](#testmodus)
- [Regelmäßige Prüfungen einrichten](#automatik)
- [Dienststatus im Infobereich](#tray)
- [Benachrichtigungen und Protokolle](#meldungen)
- [Microsoft 365 verbinden](#verbindung)
- [Erste Schritte](#start)
- [Hilfe](#hilfe)
- [Lizenz und Haftung](#lizenz)

<a id="vorlagen-gestalten"></a>

## Vorlagen gestalten

Im Reiter **Vorlagen** lassen sich die Nachrichten unter **Intern** und **Extern** unabhängig voneinander bearbeiten. So können Kolleginnen und Kollegen eine direkte Durchwahl erhalten, während externe Absender an eine zentrale Kontaktadresse verwiesen werden.

Text markieren, **Fett**, **Kursiv** oder **Unterstrichen** wählen und bei Bedarf Schriftgröße und Farbe anpassen. Mit der Eingabetaste beginnt ein neuer Absatz, mit Umschalt + Eingabe eine neue Zeile. Umlaute lassen sich direkt eingeben. Die **Live-Vorschau** zeigt das Ergebnis beim Bearbeiten. HTML-Kenntnisse sind dafür nicht erforderlich.

<a href="img/editor.png"><img src="img/editor.png" alt="Interne Vorlage mit Formatierungsleiste und Platzhaltern für die Vertretung" width="30%"></a>

### Was Mitarbeitende ändern dürfen

Über **Variable einfügen** setzen Sie Platzhalter an die Stellen, die Mitarbeitende später in Outlook ausfüllen dürfen. Im Reiter **Variablen** können Sie eigene Platzhalter und optionale Prüfregeln anlegen.

> Vielen Dank für Ihre Nachricht. Ich bin bis einschließlich **[Datum]** im Urlaub. In dringenden Fällen erreichen Sie **[Vertretung]** unter **[E-Mail-Adresse]**.

Ersetzt eine Mitarbeiterin etwa **[Datum]** durch **14. August** und **[Vertretung]** durch **Anna Müller**, bleiben diese Angaben erhalten, sofern sie den Prüfregeln entsprechen und der feste Text unverändert ist.

**Fehlt ein fester Satz, wird die gesamte betroffene Nachricht auf die Vorlage zurückgesetzt.** Bereits ausgefüllte Angaben dieser Nachricht werden dabei durch die Platzhalter ersetzt. Ist nur der externe Text betroffen, bleibt eine gültige interne Nachricht erhalten. Die Anwendung füllt die Platzhalter nicht automatisch mit Personaldaten.

Die optionale Quelltextansicht eignet sich für vorhandene HTML-Vorlagen. Beim visuellen Bearbeiten können komplexe Tabellen, Links und individuelle Formatierungen vereinfacht werden. Prüfen Sie solche Vorlagen vorab mit einem Testpostfach.

<a id="auswahl"></a>

## Postfächer und Gruppen auswählen

Unter **Postfächer** bestimmen Sie, für wen die Vorlagen gelten. Bei einer neuen Installation ist **Nur ausgewählte Postfächer** voreingestellt. Solange die Liste leer ist, ändert die Anwendung nichts.

| Auswahl | Welche Postfächer berücksichtigt werden |
|---|---|
| Alle Postfächer | Alle sichtbaren Benutzer- und freigegebenen Postfächer, auch künftig hinzugefügte |
| Nur ausgewählte Postfächer | Die markierten Einzeladressen |
| Nur ausgewählte Gruppen | Die direkten Mitglieder der markierten Gruppen mit einem unterstützten Postfach |
| Ausgewählte Postfächer und Gruppen | Die markierten Einzeladressen und die Mitglieder der gewählten Gruppen |

**Ausschlüsse haben in allen vier Modi Vorrang.** Ein mehrfach ausgewähltes Postfach wird nur einmal berücksichtigt.

<a href="img/groups.png"><img src="img/groups.png" alt="Gruppenauswahl für Buchhaltung und Vertrieb" width="30%"></a>
<a href="img/picker.png"><img src="img/picker.png" alt="Einzeladressen auswählen und Ausnahmen festlegen" width="30%"></a>

*Die Abbildungen zeigen Beispieldaten. Ein Klick öffnet das jeweilige Bild in voller Größe.*

### Einzeladressen und Ausnahmen

Unter **Einzeladressen und Ausschlüsse** können Sie Postfächer aus Exchange laden oder eine primäre E-Mail-Adresse eingeben. Mit der Suche und dem Typfilter lässt sich die Liste eingrenzen. Die Sammelauswahl gilt nur für die sichtbaren Zeilen. Über **Ausschlüsse bearbeiten** nehmen Sie einzelne Adressen dauerhaft aus der Prüfung heraus.

Beim Wechsel von Version 2.1 bleiben bestehende Auswahllisten erhalten. Prüfen Sie nach dem Update auch die Ausschlüsse, da diese jetzt ebenfalls für ausdrücklich ausgewählte Adressen gelten.

### Gruppen automatisch berücksichtigen

Wählen Sie unter **Gruppen** den Gruppentyp und klicken Sie auf **Aktualisieren**. Markieren Sie die gewünschten Gruppen. Sie können Microsoft-365-Gruppen, Verteilergruppen, E-Mail-aktivierte Sicherheitsgruppen und dynamische Verteiler kombinieren.

Bei jedem manuellen und automatischen Lauf fragt die Anwendung die Mitglieder neu ab. Vor dem Schreiben prüft sie die Auswahl erneut. Verlässt jemand eine Gruppe, entfällt die weitere Pflege, sofern die Person über keine andere Auswahl erfasst ist. Bereits hinterlegte Texte bleiben im Postfach.

- **Mitglieder anzeigen** zeigt die aktuelle Zielgruppe nach Abzug der Ausschlüsse. Ob eine Änderung erforderlich ist, zeigt der Testlauf.
- Verschachtelte Gruppen werden nicht automatisch aufgelöst. Wählen Sie benötigte Untergruppen separat aus.
- Bei dynamischen Verteilern verwendet die Anwendung die von Exchange gespeicherte Mitgliederliste. [Microsoft aktualisiert diese Liste alle 24 Stunden](https://learn.microsoft.com/en-us/powershell/module/exchangepowershell/get-dynamicdistributiongroupmember?view=exchange-ps).
- Schlägt eine Gruppenabfrage fehl, bricht der Lauf vor dem Schreiben ab. Auch im kombinierten Modus werden dann keine Einzelpostfächer geändert.

<a id="testmodus"></a>

## Änderungen vorab prüfen

Klicken Sie unter **Übersicht** auf **Dry-Run starten**. Der Testlauf zeigt, welche Postfächer geprüft oder übersprungen wurden und welche Vorlagen die Anwendung ersetzen würde. Dabei werden keine Abwesenheitsnotizen geändert. Aktivierte E-Mail-Benachrichtigungen können auch bei einem Testlauf versendet werden.

**Lauf gemäß Einstellungen** verwendet den aktuellen Testmodus unter **Betrieb**. Ist er ausgeschaltet, kann dieser Lauf unmittelbar Änderungen in Exchange vornehmen. Beide Schaltflächen verwenden die aktuellen Eingaben im Fenster. Erst **Einstellungen speichern** übernimmt diese dauerhaft für den Dienst.

Vor jeder Korrektur liest die Anwendung Status und Nachrichtentexte erneut. Haben sie sich seit der Prüfung geändert, überspringt sie das Postfach. Zwischen der letzten Prüfung und dem Schreiben bleibt ein kurzes Zeitfenster für gleichzeitige Änderungen. Bereits erfolgte Korrekturen lassen sich im Programm nicht automatisch rückgängig machen.

<a id="automatik"></a>

## Regelmäßige Prüfungen einrichten

Öffnen Sie **Betrieb**, legen Sie das Prüfintervall fest und aktivieren Sie **Automatische Dienstläufe aktivieren**. Mit **Einstellungen speichern** richtet die Anwendung den Windows-Dienst bei Bedarf ein und startet ihn. Er läuft auch bei geschlossenem Fenster und ohne angemeldeten Benutzer. Nach einem Windows-Neustart startet er automatisch.

Zum Abschalten entfernen Sie das Häkchen und speichern erneut. Dadurch wird der Dienst gestoppt und sein automatischer Start deaktiviert. Manuelle Prüfungen bleiben möglich.

<a id="tray"></a>

## Dienststatus im Infobereich

Beim Schließen des Admin-Fensters erscheint das Programmsymbol neben der Windows-Uhr, gegebenenfalls im Menü für ausgeblendete Symbole. Ein Doppelklick öffnet die Administration. Während das Fenster geöffnet ist, bleibt das Symbol ausgeblendet.

| Farbe | Bedeutung |
|---|---|
| 🟢 Grün | Dienst läuft, keine Warnungen oder Fehler gemeldet |
| 🟡 Gelb | Dienst läuft, beim letzten Lauf gab es Warnungen |
| 🔴 Rot | Dienst unerwartet gestoppt oder Fehler gemeldet |
| ⚪ Grau | Dienst bewusst deaktiviert oder Status unbekannt. Der Hinweis am Symbol zeigt den Unterschied. |

Das Kontextmenü zeigt die letzte und die nächste Prüfung, soweit bekannt. Über **Dienststatus aktualisieren** rufen Sie den aktuellen Stand ab. **Jetzt prüfen** öffnet die Übersicht, in der Sie den gewünschten Lauf auswählen. **Beenden** schließt nur das Symbol. Der Windows-Dienst läuft weiter.

Unter **Betrieb → Tray-Anwendung** lässt sich der Autostart für das betreffende Windows-Konto mit **Tray-Autostart übernehmen** ändern. Diese Einstellung ist unabhängig von den automatischen Dienstläufen.

<a id="meldungen"></a>

## Benachrichtigungen und Protokolle

Unter **SMTP** legen Sie fest, ob Sie bei Warnungen, Fehlern oder beiden Ereignissen eine E-Mail erhalten möchten. Beispielsweise kann die Anwendung vor einem bald ablaufenden Zertifikat warnen. Mit **SMTP-Testnachricht senden** prüfen Sie den Versand. Bei Anmeldung mit Benutzername und Passwort ist STARTTLS erforderlich.

Pro Lauf versendet die Anwendung höchstens eine Sammelmeldung. Sie enthält den eingestellten Betreff und die Einleitung sowie Beginn, Ende, Testmodus und die Anzahl der geprüften und geänderten Postfächer, Warnungen und Fehler. Die automatisch erstellte Zusammenfassung enthält keine Postfachadressen oder Nachrichtentexte.

Einzelheiten zum letzten Lauf finden Sie unter **Übersicht**. Unter **Betrieb** bestimmen Sie, wie ausführlich die Anwendung protokolliert. Standardmäßig zeichnet sie Warnungen und Fehler auf. Lokale Berichte können Postfachadressen enthalten. Schützen Sie den Datenordner und seine Sicherungen entsprechend.

<a id="verbindung"></a>

## Microsoft 365 verbinden

Für den Betrieb benötigen Sie einen Windows-Rechner mit grafischer Oberfläche, lokale Administratorrechte, eine maschinenweite Installation von PowerShell 7 und das Modul ExchangeOnlineManagement. Für die automatischen Prüfungen muss der Rechner eingeschaltet sein und Exchange Online erreichen können.

1. Registrieren Sie in Microsoft Entra eine eigene Anwendung für den AbwesenheitsManager. Erteilen Sie die Anwendungsberechtigung **Exchange.ManageAsApp** mit Administratorzustimmung.
2. Tragen Sie unter **Microsoft 365** die ursprüngliche Mandantendomäne, beispielsweise **firma.onmicrosoft.com**, die Anwendungs-ID und den Pfad zu PowerShell 7 ein.
3. Erstellen Sie in der Anwendung ein Zertifikat oder wählen Sie ein geeignetes vorhandenes Maschinenzertifikat über seinen Fingerabdruck aus. Hinterlegen Sie den öffentlichen Zertifikatsteil in Entra. Der private Schlüssel bleibt auf dem Rechner.
4. Weisen Sie der Anwendung die benötigten Exchange-Rechte zu. Begrenzen Sie den Schreibzugriff auf die vorgesehenen Postfächer. Für die Gruppenauswahl sind zusätzliche Leserechte für die verwendeten Gruppentypen erforderlich. Die Auswahl im Programm ersetzt die Berechtigungen in Exchange nicht.
5. Klicken Sie auf **Zertifikat prüfen** und **Exchange-Verbindung testen**. Kontrollieren Sie für Gruppen auch die Mitgliederansicht. Ein erfolgreicher Verbindungstest allein bestätigt noch keine Schreibberechtigung.

Der Dienst meldet sich mit dem Zertifikat an. Ein persönliches Microsoft-365-Kennwort wird dafür nicht benötigt. Unter **Microsoft 365** legen Sie fest, wie viele Tage vor Ablauf des Zertifikats eine Warnung erscheinen soll.

<a id="start"></a>

## Erste Schritte

- [ ] Microsoft 365 verbinden und ein Pilotpostfach auswählen.
- [ ] Interne und externe Vorlagen gestalten und die Platzhalter prüfen.
- [ ] Bei Gruppenauswahl die Empfängerliste über **Mitglieder anzeigen** kontrollieren.
- [ ] Bei Bedarf den E-Mail-Versand testen.
- [ ] **Dry-Run starten** und die geplanten Änderungen in der Übersicht prüfen.
- [ ] Den ersten automatischen Lauf mit eingeschaltetem Testmodus durchführen.
- [ ] Erst nach erfolgreicher Prüfung den Testmodus ausschalten und die Einstellungen speichern.

<a id="hilfe"></a>

## Hilfe

Das **Fragezeichen oben rechts** oder die Taste **F1** öffnet das integrierte Handbuch im Standardbrowser. Es ist auch offline verfügbar. Mit **Strg + F** durchsuchen Sie die Anleitung.

<a id="lizenz"></a>

## Lizenz und Haftung

Das Programm steht unter der MIT-Lizenz.

Der AbwesenheitsManager kann Einstellungen und Texte in Exchange Online verändern. Prüfen Sie die Vorlagen und Berechtigungen vor dem produktiven Einsatz mit Pilotpostfächern und legen Sie ein geeignetes Sicherungs- und Wiederherstellungsverfahren fest. Der Einsatz erfolgt in Verantwortung des jeweiligen Administrators.
