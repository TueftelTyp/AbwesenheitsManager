# AbwesenheitsManager – Build und Installation

**Sie haben bereits `AbwesenheitsManager-Setup.exe`?** Beginnen Sie bei [Installation auf dem Zielrechner](#installation). Die Entwicklungswerkzeuge benötigen Sie nur, wenn Sie das Setup selbst erstellen.

**Sie haben das Quellcode-ZIP?** Entpacken Sie es vollständig. Sobald die Werkzeuge eingerichtet sind, erzeugt `.\Scripts\Build-Setup.ps1` das vollständige Setup in einem Durchgang.

## Inhaltsverzeichnis

1. [Werkzeuge für den Build](#werkzeuge)
2. [PowerShell 7 installieren und finden](#powershell)
3. [Projektordner öffnen und Setup erstellen](#setup)
4. [Optional einzeln bauen und testen](#tests)
5. [Installation auf dem Zielrechner](#installation)
6. [Microsoft 365 verbinden und ersten Lauf prüfen](#erststart)
7. [Update und Deinstallation](#update)
8. [Fehler beheben](#fehler)

<a id="werkzeuge"></a>

## 1. Werkzeuge für den Build

| Voraussetzung | Build-Rechner | Zielrechner |
|---|---|---|
| Windows x64 mit grafischer Oberfläche | Ja | Ja |
| PowerShell 7 | Für die Skripte und das Handbuch | Maschinenweit für die Exchange-Anbindung |
| .NET SDK 10.0.x | Ja, gemäß `global.json` | Im fertigen Paket ist die Laufzeit enthalten |
| [Inno Setup 6](https://jrsoftware.org/isdl.php) | Für die Setup-EXE | Entfällt |
| ExchangeOnlineManagement ab 3.7.0 | Nur bei Exchange-Betrieb | Für alle Benutzer installieren |
| Visual Studio 2026 | Optional, mit Workload „.NET-Desktopentwicklung“ | Entfällt |

Für den ersten Build werden die NuGet-Pakete und gegebenenfalls das Windows-Laufzeitpaket heruntergeladen. Für das Erstellen der EXE brauchen Sie keinen Zugriff auf einen Microsoft-365-Mandanten.

**Hinweis zum Versionsstand**  
Diese Ausgabe verwendet [.NET 10 LTS](https://dotnet.microsoft.com/en-us/download/dotnet/10.0). [Microsoft unterstützt .NET 10 bis zum 14. November 2028](https://dotnet.microsoft.com/en-us/platform/support/policy/dotnet-core). Die selbstständig lauffähigen Programme enthalten die Laufzeit. Für Sicherheitsupdates der eingebetteten Laufzeit die Programme mit aktualisiertem SDK neu veröffentlichen und installieren.

<a id="powershell"></a>

## 2. PowerShell 7 installieren und finden

Windows PowerShell 5.1 und PowerShell 7 können gleichzeitig installiert sein. Prüfen Sie im geöffneten Fenster die tatsächlich laufende Version.

```powershell
$PSVersionTable.PSVersion
```

Für den Zielrechner empfiehlt sich die maschinenweite x64-MSI-Installation. [Microsoft beschreibt die Installation mit WinGet](https://learn.microsoft.com/en-us/powershell/scripting/install/installing-powershell-on-windows). Bei aktuellen Paketen kann WinGet ohne Angabe des Installationstyps die MSIX-Variante auswählen.

```powershell
winget install --id Microsoft.PowerShell --source winget --installer-type wix
```

Wenn WinGet bereits eine Installation meldet, prüfen Sie zuerst den Pfad. Fehlt die maschinenweite EXE, verwenden Sie den x64-MSI-Installer aus der verlinkten Microsoft-Anleitung. Verwenden Sie für den Betrieb PowerShell 7.4 oder neuer und eine dazu passende Version des Exchange-Moduls.

```powershell
Get-Command pwsh.exe -All -ErrorAction SilentlyContinue | Select-Object Source
Test-Path "$env:ProgramFiles\PowerShell\7\pwsh.exe"
```

Ergibt die letzte Zeile `True`, können Sie auch direkt aus Windows PowerShell 5.1 in die neue Sitzung wechseln.

```powershell
& "$env:ProgramFiles\PowerShell\7\pwsh.exe" -NoProfile
```

Prüfen Sie anschließend im selben Fenster die Version und den Pfad.

```powershell
$PSVersionTable.PSVersion
(Get-Process -Id $PID).Path
```

Für die Anwendung benötigen Sie den vollständigen Pfad unter **Programme**. Der Alias unter `%LOCALAPPDATA%\Microsoft\WindowsApps` ist für den Windows-Dienst ungeeignet.

<a id="setup"></a>

## 3. Projektordner öffnen und Setup erstellen

1. Das Quellcode-ZIP in einen neuen Ordner entpacken.
2. Im Explorer den Ordner öffnen, in dem **AbwesenheitsManager.sln**, **global.json**, **Scripts** und **Setup** nebeneinander liegen. Das ist der Solution-Ordner.
3. In die Adresszeile des Explorers klicken, `pwsh` eingeben und die Eingabetaste drücken. Alternativ in einer geöffneten PowerShell 7 mit `Set-Location -LiteralPath 'C:\Pfad\zum\AbwesenheitsManager'` in diesen Ordner wechseln.
4. Folgende Prüfungen ausführen. Die ersten beiden Ergebnisse sollten `True` sein. Die SDK-Version sollte mit `10.0.` beginnen.

```powershell
Test-Path .\AbwesenheitsManager.sln
Test-Path .\Scripts\Build-Setup.ps1
dotnet --version
```

**Ein Befehl für das vollständige Setup**

```powershell
.\Scripts\Build-Setup.ps1
```

Das Skript prüft den Inno-Setup-Compiler, erzeugt das Handbuch aus der README und veröffentlicht Admin-App, Windows-Dienst und Tray für Windows x64. Anschließend bündelt Inno Setup alle Komponenten.

Die fertige Installationsdatei liegt relativ zum Solution-Ordner unter

```text
setup-output\AbwesenheitsManager-Setup.exe
```

Das Skript prüft auch die Installation unter `%LOCALAPPDATA%\Programs\Inno Setup 6`. Bei einer abweichenden Inno-Setup-Installation geben Sie den tatsächlichen Pfad zu `ISCC.exe` an. Das folgende Beispiel zeigt den vom Skript erwarteten Standardpfad.

```powershell
.\Scripts\Build-Setup.ps1 -Compiler 'C:\Program Files (x86)\Inno Setup 6\ISCC.exe'
```

Für die Weitergabe genügt die fertige Setup-EXE. PowerShell 7 und das Exchange-Modul werden auf dem Zielrechner separat eingerichtet.

**Hinweis zur integrierten Hilfe**  
Das Skript liest die `README.md` direkt neben der Solution ein. Für das vollständige Handbuch verwenden Sie die README aus dem jeweiligen Quellpaket. Wenn Sie dort die separate GitHub-Kurzfassung einsetzen, wird diese zur F1-Hilfe. Ihr Ordner `img` wird vom aktuellen Setup nicht automatisch mitgeliefert.

<a id="tests"></a>

## 4. Optional einzeln bauen und testen

Die folgenden Schritte sind sinnvoll, wenn Sie Änderungen prüfen oder einen Fehler eingrenzen möchten. Das Setup-Skript führt die Tests nicht automatisch aus. Führen Sie die Befehle nacheinander aus und prüfen Sie bei einem Fehler zuerst die betreffende Ausgabe.

```powershell
dotnet restore .\AbwesenheitsManager.sln
dotnet build .\AbwesenheitsManager.sln -c Release --no-restore
dotnet run --project .\AbwesenheitsManager.Tests -c Release --no-build
.\Scripts\Test-Guards.ps1
.\Scripts\Test-Groups.ps1
```

Den Prüfstand der jeweiligen Ausgabe finden Sie in `VALIDATION.md`. Die PowerShell-Tests verwenden simulierte Exchange-Antworten. Die Verbindung zum eigenen Mandanten prüfen Sie nach der Installation.

Wenn Sie nur die drei Programmordner und die Hilfe erzeugen möchten, genügt dieser Befehl.

```powershell
.\Scripts\Publish.ps1
```

Die Ausgabe befindet sich unter `publish\Admin`, `publish\Service` und `publish\Tray`. Für ein vollständiges Setup können Sie direkt Schritt 3 verwenden. Skripte und Programmdateien immer zusammen veröffentlichen, da die Anwendung die mitgelieferten Laufzeitskripte auf Veränderungen prüft.

<a id="installation"></a>

## 5. Installation auf dem Zielrechner

1. PowerShell 7 wie in Abschnitt 2 maschinenweit installieren oder den vorhandenen Pfad prüfen.
2. **PowerShell 7 als Administrator** öffnen. Das Exchange-Modul für alle Benutzer installieren, damit auch der Windows-Dienst darauf zugreifen kann.

```powershell
Install-Module ExchangeOnlineManagement -Scope AllUsers -Repository PSGallery -MinimumVersion 3.7.0
Get-Module ExchangeOnlineManagement -ListAvailable | Select-Object Name,Version,ModuleBase
```

Prüfen Sie, ob eine kompatible Version unter `C:\Program Files\PowerShell\Modules\ExchangeOnlineManagement` aufgeführt wird. Eine Installation nur im persönlichen Dokumentenordner reicht für den Dienst nicht aus.

3. **AbwesenheitsManager-Setup.exe** ausführen und die Windows-Administratorabfrage bestätigen.
4. Das Setup installiert die Komponenten standardmäßig unter `C:\Program Files\AbwesenheitsManager`. Öffnen Sie anschließend **AbwesenheitsManager** über das Startmenü.

Die Admin-App kümmert sich bei der Aktivierung um den Windows-Dienst. Das Tray startet nach dem Schließen des Admin-Fensters. Sie müssen die drei Programme nicht einzeln öffnen.

<a id="erststart"></a>

## 6. Microsoft 365 verbinden und ersten Lauf prüfen

1. In Microsoft Entra eine eigene Anwendung registrieren. Die Anwendungsberechtigung `Exchange.ManageAsApp` mit Administratorzustimmung einrichten.
2. Unter **Microsoft 365** die ursprüngliche Mandantendomäne, etwa `firma.onmicrosoft.com`, die Client-ID und den vollständigen Pfad zu `pwsh.exe` eintragen.
3. Ein Zertifikat erstellen oder ein geeignetes vorhandenes Maschinenzertifikat auswählen. Nur den öffentlichen Teil als `.cer` in Entra hochladen. Der private Schlüssel bleibt auf dem Rechner.
4. Der Anwendung über eine [eingeschränkte Exchange-Rollengruppe](https://learn.microsoft.com/en-us/powershell/exchange/app-only-auth-powershell-v2?view=exchange-ps#step-5-assign-role-permissions-to-the-application) die benötigten Rechte zuweisen. Den Schreibbereich zuerst auf Pilotpostfächer begrenzen. Die benötigten Lesebefehle je Gruppentyp stehen in der F1-Hilfe des Quellpakets.
5. **Zertifikat prüfen** und **Exchange-Verbindung testen** ausführen. Unter **Postfächer** zunächst ein Testpostfach auswählen. Bei Gruppen zusätzlich **Mitglieder anzeigen** prüfen.
6. Unter **Vorlagen** die internen und externen Texte anpassen. Bei Bedarf SMTP einrichten und eine Testnachricht senden.
7. Unter **Betrieb** den Testmodus eingeschaltet lassen. **Einstellungen speichern**, anschließend unter **Übersicht** auf **Dry-Run starten** klicken. Die geplanten Änderungen kontrollieren.
8. Das Intervall einstellen, **Automatische Dienstläufe aktivieren** auswählen und speichern. Die Admin-App registriert und startet den Dienst. Prüfen Sie den ersten automatischen Lauf noch im Testmodus. Eine vorhandene letzte Prüfung kann den nächsten Termin beeinflussen.
9. Erst nach erfolgreichem Pilotlauf den Testmodus ausschalten und erneut speichern. Danach darf die Anwendung abweichende Texte bei deaktivierten automatischen Antworten ersetzen.

### Installation kontrollieren

```powershell
Get-Service -Name AbwesenheitsManager | Select-Object Name,Status,StartType
```

Nach erfolgreicher Aktivierung sind `Running` und `Automatic` zu erwarten. Vor der ersten Aktivierung kann die Dienstregistrierung noch fehlen. Prüfen Sie über **F1** das Handbuch und nach dem Schließen des Fensters das Symbol neben der Uhr. **Beenden** im Tray schließt nur das Symbol. Zum Stoppen des Dienstes die automatischen Läufe in der Admin-App deaktivieren und speichern.

<a id="update"></a>

## 7. Update und Deinstallation

**Update**  
Laufende Prüfungen abschließen lassen, die Konfiguration geschützt sichern und die Admin-App schließen. Das neue Setup ausführen. Es entfernt die bisherige Dienstregistrierung und erhält beim Update die Programmdaten. Anschließend die Admin-App öffnen, die Auswahl kontrollieren und den gewünschten Automatikbetrieb erneut speichern. Den Dienststatus und den nächsten Lauf überprüfen.

**Deinstallation**  
Vorher benötigte Einstellungen und Protokolle sichern. Unter **Windows-Einstellungen → Apps → Installierte Apps** den AbwesenheitsManager deinstallieren. Die Deinstallation entfernt auch Dienst, Tray-Autostarts, Einstellungen und Protokolle. Zertifikate, Entra-App, Exchange-Berechtigungen, PowerShell und Exchange-Modul bleiben bestehen. Prüfen Sie bei einer endgültigen Stilllegung, welche Zugriffe und Zertifikate noch benötigt werden.

<a id="fehler"></a>

## 8. Fehler beheben

| Meldung oder Beobachtung | Lösung |
|---|---|
| Das Skript verlangt PowerShell 7, die Sitzung zeigt 5.1 | Mit dem vollständigen Pfad aus Abschnitt 2 starten. Der Befehl `powershell` öffnet weiterhin Windows PowerShell. |
| `pwsh` wird nicht gefunden | Terminal neu öffnen und die EXE unter Programme prüfen. Bei einem reinen WindowsApps-Alias die maschinenweite MSI-Installation verwenden. |
| `Build-Setup.ps1` wird nicht gefunden | In den Ordner mit `AbwesenheitsManager.sln` wechseln. |
| Keine passende SDK-Version gefunden | Mit `dotnet --list-sdks` prüfen, ob 10.0.x installiert ist. Eine reine Laufzeit reicht zum Bauen nicht aus. |
| Inno Setup 6 fehlt | Den vollständigen Pfad zu `ISCC.exe` über `-Compiler` angeben. |
| Die Skriptausführung wird blockiert | Mit `Get-ExecutionPolicy -List` die geltenden Richtlinien prüfen. Bei einer Signaturpflicht das freigegebene Verfahren der eigenen IT nutzen. |
| Die EXE startet, aber Exchange oder das Tray funktioniert nicht | Installation unter Programme, tatsächlichen PowerShell-Pfad und Modulinstallation für alle Benutzer prüfen. Keine einzelnen EXE- oder Skriptdateien aus dem Paket austauschen. |
| Der Testlauf zeigt keine Postfächer | Bei der Voreinstellung **Nur ausgewählte Postfächer** bleibt eine leere Liste wirkungslos. Auswahl, Ausschlüsse und die Mitgliederansicht prüfen. |
| Update oder Deinstallation bricht ab | Admin-Fenster und Diensteverwaltung schließen. Das Wartungsprotokoll unter `%ProgramFiles%\AbwesenheitsManager-maintenance.log` prüfen. |

