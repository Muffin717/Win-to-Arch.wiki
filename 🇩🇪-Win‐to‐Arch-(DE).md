# Win-to-Arch: Eine einfache Anleitung für die Migration von Windows zu Arch Linux

| 📝 **Quote** |
|--------------|
|"Wie groß die Krisen auch sein mögen, die aus der Freiheit erwachsen, sie sind nie gefährlicher als die falsche Sicherheit von zu viel Unterdrückung.“ |
| - Mustafa Kemal Atatürk (Übersetzt) |

## Einleitung

**Win-to-Arch** ist eine einfache Schritt-für-Schritt-Anleitung, die komplett von mir geschrieben wurde, um jedem zu helfen, der von seinem Windows 10/11-System auf ein Arch Linux-basiertes System umsteigen möchte, wobei der Prozess so einfach wie möglich gehalten wird, ohne das Betriebssystem unnötig aufzublähen.

Ich glaube, der beste Weg, dies zu tun, ist, Erfahrungen zu teilen; daher wird dieser Leitfaden hauptsächlich auf meinen persönlichen Erfahrungen auf dieser Reise basieren, zugeschnitten auf jeden, der sich auf dem gleichen Weg befindet.

**⚠ WARNUNG:** Win-to-Arch richtet sich an Benutzer, die ein gewisses Maß an Wissen über GNU/Linux haben und mit dem Terminal vertraut sind. Auch wenn dieses Dokument darauf abzielt, Arch so benutzerfreundlich und grafisch wie möglich zu gestalten, stellen Sie bitte sicher, dass Sie genug über GNU/Linux und das Terminal recherchieren, bevor Sie die Migration versuchen, da Sie das Terminal benutzen müssen, um Probleme zu lösen oder sogar Pakete/Anwendungen zu installieren.
>
> Es wird empfohlen, diese Anleitung vollständig zu lesen, bevor Sie einen der Schritte durchführen, um zukünftige Komplikationen zu vermeiden. 
>
> > Alles, was in diesem Leitfaden verwendet werden soll, ist **vollständig freie und quelloffene Software**.

---

## Vorbereiten der Arch-Installation

Arch Linux selbst hat keinen grafischen Installationsbildschirm, was für diejenigen schwierig sein kann, die die Einfachheit und Leichtigkeit von Arch nutzen möchten, ohne sich die Mühe zu machen oder das Risiko einzugehen, die Installation zu verpfuschen.

Daher wäre die beste Option für diesen Fall die Verwendung von **EndeavourOS**. EndeavourOS ist ein Arch-basiertes Betriebssystem, das den gleichen Prinzipien wie Arch folgt und laut Distrowatch die beliebteste Arch-basierte Distribution ist.

Um Arch (EndeavourOS) zu installieren, müssen Sie ein bootfähiges Laufwerk erstellen. Die empfohlene Methode ist, einen USB-Stick (mindestens **2 GB empfohlen**) zu verwenden und ihn in ein bootfähiges Laufwerk zu verwandeln, das für die Installation von EndeavourOS verwendet wird.

Unter Windows 10/11 gibt es mehrere Tools, die diese Aufgabe ausführen können, z. B. **Ventoy** und **Rufus**. Das empfohlene Programm für diese Anleitung ist **Rufus**, da ich es verwendet habe, aber Sie können auch jedes andere Programm verwenden, wenn Sie wissen, wie es geht.

### Schritte zum Erstellen eines bootfähigen USB-Laufwerks

#### 1. Rufus herunterladen
- Besuchen Sie die [offizielle Rufus-Website](https://rufus.ie/) und laden Sie die für Ihr System geeignete Version herunter.
- Sie können zwischen der Standard- und der portablen Version wählen.

#### 2. EndeavourOS-ISO herunterladen
- Besuchen Sie die [offizielle EndeavourOS-Website](https://endeavouros.com/) und laden Sie die neueste ISO-Version, die für Ihr System geeignet ist, von den aufgeführten Spiegelservern herunter.
- Ziehen Sie den Download der **Signaturdatei** für den 3.
- Um den gesamten Prozess zu beschleunigen, wählen Sie einen Mirror, der Ihrem geografischen Standort am nächsten liegt.

#### 3. Überprüfen Sie die ISO-Datei (optional, aber dringend empfohlen)
Um die Authentizität und Sicherheit der heruntergeladenen ISO-Datei zu überprüfen, können Sie **GPG** verwenden. In dieser Anleitung wird empfohlen, GPG über **WSL (Windows Subsystem for Linux)** zu verwenden.

1. Installieren Sie WSL, indem Sie **PowerShell als Administrator** starten und ausführen:
(Die Standard-Distribution in WSL ist **Ubuntu**, aber da dieser Leitfaden nur freie und quelloffene Software verwenden will, wird stattdessen Debian verwendet).

   ```Powershell
   wsl --install -d Debian
   ```
3. Starten Sie Ihren Computer neu, sobald die Installation abgeschlossen ist.

4. Ueberpruefen Sie, ob GPG installiert ist, indem Sie die
   ```bash
   sudo apt install gpg
   ```
   Wenn es nicht installiert ist, installieren Sie es mit dem obigen Befehl.
5. Folgen Sie den Anweisungen auf der EndeavourOS-Website, um die ISO-Datei mit den Befehlen **sha512** und **gpg** zu verifizieren.
6. Wenn die Überprüfung **"OK “** ergibt, fahren Sie mit dem nächsten Schritt fort.

#### 4. Erstellen eines bootfähigen USB mit Rufus
1. Stecken Sie Ihren **USB-Stick** ein und öffnen Sie **Rufus**.
2. Wenn Rufus Ihren USB nicht automatisch erkennt, wählen Sie ihn manuell aus.
   **⚠ WARNUNG:** Stellen Sie sicher, dass Sie das richtige Laufwerk auswählen, da **alle Daten gelöscht werden**.
3. Wählen Sie unter „Image Option“ die **EndeavourOS ISO**-Datei aus (die Signaturdatei wird nach der Verifizierung nicht mehr benötigt).
4. Wählen Sie das entsprechende Partitionsschema:
   - Wenn Ihr Computer **UEFI** unterstützt, wählen Sie:
     - **GPT** als das Partitionsschema.
     - **UEFI (nicht CSM)** als Zielsystem.
   - Wenn Ihr Computer **sehr alt** ist und **keine** UEFI-Unterstützung bietet, wählen Sie:
     - **MBR** als Partitionsschema.
     - **BIOS oder UEFI** als Zielsystem.
5. Belassen Sie die anderen Optionen als Standard.
6. Klicken Sie auf **START**. Wenn Sie dazu aufgefordert werden, auch wenn Rufus empfiehlt, „Write in ISO Image mode“ zu wählen, **wählen** Sie diese Option noch nicht.
   - Diese Anleitung **empfiehlt die Auswahl von „Write in DD Image mode “**, um zukünftige Probleme zu vermeiden.

   **⚠ WARNUNG:** Die Auswahl dieser Option kann dazu führen, dass Sie nach dem Schreiben des ISO-Images nicht mehr vollständig auf den USB-Stick zugreifen können, stellen Sie also sicher, dass Sie einen USB-Stick **ausschließlich für diese Aufgabe verwenden.**

7. Bestätigen Sie die Warnungen vor Datenverlust und warten Sie, bis der Vorgang abgeschlossen ist.
8. Sobald der Vorgang abgeschlossen ist, wird ein grünes Feld mit der Aufschrift **"BEREIT “** angezeigt.
9. Sie haben nun erfolgreich ein bootfähiges USB-Laufwerk erstellt. Sie können es nun bei Bedarf auswerfen.

---

## Installation von Arch über EndeavourOS

- Um EndeavourOS auf Ihrem System zu installieren, stecken Sie das bootfähige USB-Laufwerk in das Gerät, auf dem Sie Arch verwenden möchten, während es **nicht läuft**.

Fahren Sie mit dem Booten Ihres Systems fort und drücken Sie ständig die richtige Taste, um Ihr BIOS/UEFI-Interface aufzurufen. Wenn Sie nicht wissen, welches die richtige Taste ist, können Sie auf der Website des Herstellers Ihres Computers/Motherboards danach suchen, oder Sie können ein paar gängige Tasten wie DEL, F2, F10 und ESC ausprobieren, um zu sehen, welche davon funktioniert.

**⚠ WARNUNG:** Wenn Sie GNU/Linux auf einem Windows-System installieren, das mit Malware infiziert ist, stellen Sie sicher, dass Sie den richtigen Schlüssel kennen. Wenn Sie Ihr infiziertes Betriebssystem versehentlich mit eingestecktem USB-Laufwerk starten, kann es je nach Art und Verhalten der Malware ebenfalls infiziert werden. Dieser Leitfaden empfiehlt Ihnen, sicherzustellen, dass Ihr infiziertes System in keiner Weise auf das Netzwerk zugreifen kann, und den richtigen Schlüssel zu testen, **bevor Sie das System mit dem eingesteckten USB-Laufwerk booten**, um sicher zu prüfen, ob Sie erfolgreich in Ihr BIOS/UEFI booten können, ohne größere Risiken einzugehen.
>
> Diese Methode ist im Allgemeinen sicher für Geräte, bei denen nur das Betriebssystem infiziert ist und nicht der Bootloader/BIOS/UEFI. Gehen Sie mit Vorsicht vor.
>
> Sie können diese Warnung ignorieren, wenn Ihr System nicht infiziert ist.

Sobald Sie Ihr BIOS/UEFI mit Ihrem bootfähigen USB-Laufwerk sicher gebootet haben, können Sie fortfahren, indem Sie das USB-Laufwerk aus dem Boot-Menü auswählen. Wenn Sie Schwierigkeiten haben, das USB-Laufwerk zu finden, müssen Sie möglicherweise die Quellen des Herstellers Ihres Computers/Motherboards überprüfen.


EndeavourOS wird mit dem Calamares-Systeminstallationsprogramm geliefert, einem Installationsprogramm mit grafischer Benutzeroberfläche.

EndeavourOS wird nur mit den folgenden Paketen ausgeliefert, die Sicherheit bieten und dazu beitragen, ein vollständiges Arch-System zu haben: Firefox, Pacman, Yay, FirewallD, Pipewire, Nvidia Installer, Dracut, Power-Profiles-Daemon.

Während der Installation werden die meisten Optionen in der von Ihnen bevorzugten Sprache klar verständlich sein. 


- Bei der Auswahl der Desktop-Umgebung empfiehlt dieser Leitfaden KDE Plasma, da es sich dabei um eine vollständige Desktop-Umgebung mit allen grundlegenden Funktionen von Windows und einem App-Ökosystem mit ähnlichem Aussehen und Gefühl handelt. Außerdem ist sie sehr anpassungsfähig. Es steht Ihnen jedoch frei, eine andere Desktop-Umgebung oder einen anderen Fenstermanager zu wählen.

**⚠ WARNUNG:** Während des **"Partition “**-Abschnitts der Installation werden Sie aufgefordert, die Partitionen Ihres Laufwerks zu bearbeiten und eine auszuwählen, auf der das Betriebssystem installiert werden soll.
>
> Wenn Sie Windows mit Arch dual-booten möchten, können Sie eine neue Partition erstellen und Ihre Windows-Partition beibehalten. Die Mindestanforderung, die auf der offiziellen EndeavourOS-Website genannt wird, beträgt 15 GB.
>
> Wenn Sie jedoch Ihre Festplatte komplett löschen möchten (empfohlen für Benutzer, die Windows nicht auf ihrem System behalten möchten), können Sie alle aufgeführten Partitionen löschen und EndeavourOS auf einer davon installieren.
>
> Bitte stellen Sie sicher, dass Sie **alle Daten Ihres Systems, die Sie behalten möchten**, sichern, bevor Sie fortfahren.

Sie werden auch die Möglichkeit haben, Ihre Festplatte zu verschlüsseln. 

Die Festplattenverschlüsselung ist eine Option, mit der Sie Ihr Laufwerk vollständig verschlüsseln können, was dazu führt, dass Sie mehr als sonst Passwörter eingeben müssen. Wenn Sie Ihre Daten vor dem Zugriff bei einem Diebstahl des Laufwerks schützen möchten, sollten Sie diese Option aktivieren. Besonders empfehlenswert für Laptop-Benutzer.


Wenn Sie mit der Partitionierung der Festplatte fertig sind, können Sie mit den nächsten Schritten fortfahren und die Installation abschließen.


## Booten in Arch
 
Wenn der Installationsprozess abgeschlossen ist, werden Sie aufgefordert, Ihr System neu zu starten. Nach dem Neustart sollten Sie mit Ihrer neuen Arch-Installation begrüßt werden. Wenn dies nicht der Fall ist, müssen Sie möglicherweise in Ihr BIOS/UEFI booten und die Bootreihenfolge ändern oder die Einstellungen des Bootmenüs überprüfen.

**HINWEIS:** EndeavourOS ist im Wesentlichen nur Arch Linux mit einem grafischen Installationsbildschirm, um den Prozess zu vereinfachen, und einigen vorinstallierten Paketen (die bereits erwähnt wurden), von denen Sie die meisten während des Installationsbildschirms nicht installieren möchten. Nach der Installation läuft auf Ihrem System Arch Linux. 

In dieser Anleitung wird erwähnt, dass die Software, die in dieser Anleitung verwendet wird, komplett frei und Open-Source ist.

Für Nvidia-Benutzer: Wenn Sie auch möchten, dass die gesamte Software in Ihrem System frei und quelloffen ist, sollten Sie die quelloffenen Nouveau-Treiber anstelle der proprietären Closed-Source-Treiber von Nvidia verwenden. Um dies zu erreichen, können Sie `sudo nvidia-inst -n` in Ihrem bevorzugten Terminal ausführen und fortfahren. 

Wenn Sie keine Nvidia-Grafikkarte verwenden und Ihr System vollständig frei und quelloffen halten wollen, können Sie nach allen Paketen suchen, die möglicherweise in Ihrem System enthalten sind und mit den proprietären Nvidia-Treibern in Verbindung stehen, da die neuesten EndeavourOS-ISO-Versionen mit ihnen ausgeliefert werden, und sie entfernen.

---

**Danke, dass Sie dieser Anleitung gefolgt sind, und herzlichen Glückwunsch zu Ihrem neuen Arch-System!