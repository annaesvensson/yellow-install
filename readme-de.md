# Install 1.0.10

Eine brandneue Webseite installieren. Erweiterung für Yellow. Entwickelt von Anna Svensson.

<p align="center"><img src="screenshot-de.png" alt="Bildschirmfoto" /></p>

## Wie man loslegt

1. [ZIP-Datei herunterladen](https://github.com/annaesvensson/yellow/archive/refs/heads/main.zip).
2. Entpacke die ZIP-Datei.
3. Kopiere alles auf deinen Webserver.
4. Öffne deine Webseite im Webbrowser, du wirst mit einem Hallo begrüßt.
5. Folge den Anweisungen auf dem Bildschirm und klicke auf `Installieren`.

Du wirst mit einem Hallo begrüßt, kannst ein Benutzerkonto erstellen und eine Sprache auswählen. Das Installationsprogramm bietet [Englisch](https://github.com/annaesvensson/yellow-install), [Deutsch](https://github.com/annaesvensson/yellow-install/tree/main/readme-de.md) und [Schwedisch](https://github.com/annaesvensson/yellow-install/tree/main/readme-sv.md) an. Darüber hinaus kannst du auswählen welche Art von Webseite du machen möchtest. Die Option `Kleine Webseite` installiert die wichtigsten Dinge für eine kleine Webseite. Die Option `Kleines Wiki` installiert zusätzlich noch die [Wiki-Erweiterung](https://github.com/annaesvensson/yellow-wiki/tree/main/readme-de.md). Die Option `Kleines Blog` installiert zusätzlich noch die [Blog-Erweiterung](https://github.com/annaesvensson/yellow-blog/tree/main/readme-de.md).

## Wie man eine Webseite bearbeitet

Du kannst deine Webseite in einem Webbrowser oder in einem Texteditor bearbeiten. Mache was am besten in deinen Arbeitsablauf passt. Falls du deine Webseite im [Webbrowser](https://github.com/annaesvensson/yellow-edit/tree/main/readme-de.md) bearbeiten möchtest, kannst du das auf deiner Webseite machen unter `http://website/edit/`. Falls du deine Webseite im [Texteditor](https://github.com/annaesvensson/yellow-core/tree/main/readme-de.md) bearbeiten möchtest, schau dir das Installations-Verzeichnis an. Das `content`-Verzeichnis enthält die Inhaltsdateien der Webseite. Hier bearbeitet man seine Webseite. Das `media`-Verzeichnis enthält die Mediendateien der Webseite. Hier speichert man seine Bilder. Das `system`-Verzeichnis enthält die Systemdateien der Webseite. Hier konfiguriert man die [Systemeinstellungen](https://github.com/annaesvensson/yellow-core/tree/main/readme-de.md#einstellungen-system).

Ganz oben auf einer Seite kannst du `Title` und andere [Seiteneinstellungen](https://github.com/annaesvensson/yellow-core/tree/main/readme-de.md#einstellungen-seite) ändern. Darunter kannst du Text und Bilder ändern. Falls du einen anderen Titel in der Navigation anzeigen willst, benutze `TitleNavigation` mit einem kurzen Titel für die Navigation. Textformatierung mit Markdown wird unterstützt. [Weitere Informationen zu Textformatierung](https://github.com/annaesvensson/yellow-markdown/tree/main/readme-de.md).

## Wie man eine Webseite anpasst

Die erste Möglichkeit besteht darin, deine Webseite mithilfe von [Erweiterungen](https://github.com/annaesvensson/yellow-update/tree/main/readme-de.md) anzupassen. Es gibt Erweiterungen mit zusätzlichen Funktionen, Sprachen und Themes die du installieren kannst. Die Idee dahinter ist, dass eine Neuinstallation die wichtigsten Dinge für eine kleine Webseite mitbringt. Du kannst später weitere Erweiterungen installieren und auch deine eigenen Erweiterungen erstellen. Das gibt dir die Möglichkeit nahezu jeden Aspekt einer Webseite anzupassen.

Die zweite Möglichkeit besteht darin, deine Webseite mithilfe von [Einstellungen](https://github.com/annaesvensson/yellow-core/tree/main/readme-de.md#wie-man-einstellungen-anpasst) anzupassen, beispielsweise den Namen deiner Webseite. Alle Systemeinstellungen werden in der Datei `system/extensions/yellow-system.ini` gespeichert. Die Systemeinstellungen enthalten die Einstellungen deiner Webseite und der installierten Erweiterungen. Bei einer Neuinstallation werden `Sitename`, `Author`, `Email`, `From` und `Language` automatisch festgelegt.

Die dritte Möglichkeit besteht darin, deine Webseite mithilfe von [HTML und CSS](https://github.com/annaesvensson/yellow-core/tree/main/readme-de.md#wie-man-html-und-css-anpasst) anzupassen. Alle HTML-Dateien befinden sich im `system/layouts`-Verzeichnis. Alle CSS-Dateien befinden sich im `system/themes`-Verzeichnis. Du kannst diese Dateien beliebig ändern und auch deine eigenen Dateien hinzufügen. Deine Änderungen werden bei der Aktualisierung der Webseite nicht überschrieben.

## Wie man die Befehlszeile benutzt

Für Entwickler und Designer stehen verschiedene [Entwicklungswerkzeuge](https://github.com/annaesvensson/yellow-maintain/blob/main/yellow-api-for-developers-and-designers.md#tools) in der Befehlszeile zur Verfügung. Das gibt dir beispielsweise die Möglichkeit eine statische Webseite zu generieren. Die verfügbaren Befehle hängen von den installierten Erweiterungen ab. Öffne ein Terminalfenster. Gehe ins Installations-Verzeichnis, dort wo sich die Datei `yellow.php` befindet. Gib ein `php yellow.php`, um die verfügbaren Befehle anzuzeigen.

Die folgenden Befehle sind verfügbar:

`php yellow.php about` = Erweiterungen anzeigen, [erfordert Update-Erweiterung](https://github.com/annaesvensson/yellow-update/tree/main/readme-de.md)  
`php yellow.php check` = Defekte Links finden, [erfordert Check-Erweiterung](https://github.com/annaesvensson/yellow-check/tree/main/readme-de.md)  
`php yellow.php clean` = Statische Webseite löschen, [erfordert Generate-Erweiterung](https://github.com/annaesvensson/yellow-generate/tree/main/readme-de.md)  
`php yellow.php generate` = Statische Webseite generieren, [erfordert Generate-Erweiterung](https://github.com/annaesvensson/yellow-generate/tree/main/readme-de.md)  
`php yellow.php install` = Erweiterungen installieren, [erfordert Update-Erweiterung](https://github.com/annaesvensson/yellow-update/tree/main/readme-de.md)  
`php yellow.php maintain` = Erweiterungen pflegen, [erfordert Maintain-Erweiterung](https://github.com/annaesvensson/yellow-maintain/tree/main/readme-de.md)  
`php yellow.php serve` = Webserver starten, [erfordert Serve-Erweiterung](https://github.com/annaesvensson/yellow-serve/tree/main/readme-de.md)  
`php yellow.php skip installation` = Installation in der Befehlszeile überspringen  
`php yellow.php traffic` = Zugriffsanalysen erstellen, [erfordert Traffic-Erweiterung](https://github.com/annaesvensson/yellow-traffic/tree/main/readme-de.md)  
`php yellow.php uninstall` = Erweiterungen deinstallieren, [erfordert Update-Erweiterung](https://github.com/annaesvensson/yellow-update/tree/main/readme-de.md)  
`php yellow.php update` = Erweiterungen aktualisieren, [erfordert Update-Erweiterung](https://github.com/annaesvensson/yellow-update/tree/main/readme-de.md)  
`php yellow.php user` = Benutzerkonten erstellen, [erfordert Edit-Erweiterung](https://github.com/annaesvensson/yellow-edit/tree/main/readme-de.md)  

## Fehlerbehebung

<details>
<summary>Yellow stopped with fatal error</summary><br />
Die Software ist abgestürzt. Aktiviere den Debug-Modus um weitere Informationen zu erhalten. Sehr wahrscheinlich funktioniert eine Erweiterung nicht richtig oder ist nicht auf dem neusten Stand. Denke daran dass experimentelle Erweiterungen per Hand aktualisiert werden müssen. Sobald die entsprechende Erweiterung aktualisiert wurde, sollte das Problem behoben sein. Wende dich an den Webmaster, falls diese Fehlermeldung ständig angezeigt wird.
</details>

<details>
<summary>Yellow requires PHP 7.0 or higher</summary><br />
Installiere die aktuelle PHP-Version auf deinem Webserver. Du benötigst `PHP 7.0` oder höher. Unter Linux benutzt man am besten die Paketverwaltung der Linux-Distribution, für Mac gibt es MAMP, für Windows gibt es XAMPP. Es wird empfohlen die neuste PHP-Version zu verwenden. Sobald die Webseite die notwendige PHP-Version findet, sollte das Problem behoben sein.
</details>

<details>
<summary>Yellow requires PHP xxx extension</summary><br />
Installiere die fehlende PHP-Erweiterung auf deinem Webserver. Du benötigst `curl gd mbstring zip`. Denke daran dass der Webserver und die Befehlszeile möglicherweise unterschiedliche PHP-Erweiterungen verwenden. Es wird empfohlen die gleichen PHP-Erweiterungen zu verwenden. Sobald die Webseite die notwendigen PHP-Erweiterungen findet, sollte das Problem behoben sein.
</details>

<details>
<summary>Yellow requires complete installation</summary><br />
Kopiere nochmal alle mitgelieferten Dateien ins Installations-Verzeichnis. Einschliesslich der `.htaccess`-Datei. Überprüfe ob deine FTP-Anwendung beim Hochladen eine Fehlermeldung anzeigt. Es passiert manchmal dass die Datenübertragung beim Hochladen unterbrochen wurde. Nachdem alle Dateien ins Installations-Verzeichnis kopiert wurden, sollte das Problem behoben sein.
</details>

<details>
<summary>Yellow requires rewrite rules</summary><br />
Überprüfe die Konfiguration deines Webservers. Der Webserver benötigt zusätzliche URL-Umschreibungsregeln, aber das hängt sehr stark vom verwendeten Webserver und dem Betriebssystem ab. Wende dich am besten an deinen Webhosting-Anbieter. Sobald der Webserver HTTP-Anfragen an die `yellow.php` weiterleitet, sollte das Problem behoben sein.
</details>

<details>
<summary>Yellow requires write access</summary><br />
Führe den Befehl `chmod -R a+rw *` im Installations-Verzeichnis aus. Du kannst auch deine FTP-Anwendung verwenden, um allen Dateien Schreibrechte zu geben. Es wird empfohlen allen Dateien und Verzeichnissen im Installations-Verzeichnis Schreibrechte zu geben. Sobald die Webseite ausreichende Schreibrechte im `system`-Verzeichnis hat, sollte das Problem behoben sein.
</details>

<details>
<summary>Can't read file</summary><br />
Die Datei kann nicht vom Dateisystem gelesen werden. Das passiert in der Regel wenn eine Datei beschädigt wurde, ein Dateiformat nicht erkannt wurde oder eine Versionsnummer inkompatibel ist. Manchmal wurde die Internetverbindung beim Aktualisieren unterbrochen. Wende dich an den Webmaster, falls du weiterhin Probleme mit dem Dateisystem hast.
</details>

<details>
<summary>Can't write file</summary><br />
Die Datei kann nicht ins Dateisystem geschrieben werden. Führe den Befehl `chmod -R a+rw *` im Installations-Verzeichnis aus. Du kannst auch deine FTP-Anwendung verwenden, um allen Dateien Schreibrechte zu geben. Manchmal ist eine Anwendung für Datei-Synchronisation nicht richtig konfiguriert. Wende dich an den Webmaster, falls du weiterhin Probleme mit dem Dateisystem hast.
</details>

<details>
<summary>Can't upload file</summary><br />
Die Datei kann nicht hochgeladen werden. Das passiert in der Regel wenn eine Datei zu groß ist, ein Dateiformat nicht unterstützt wird oder du nicht die notwendigen Benutzer-Zugriffsrechte besitzt. Die Fehlermeldung sagt dir den genauen Grund, warum die Datei nicht hochgeladen werden kann. Wende dich an den Webmaster, falls diese Fehlermeldung ständig angezeigt wird.
</details>

<details>
<summary>Can't download file</summary><br />
Die Datei kann nicht heruntergeladen werden. Diese Fehlermeldung bedeutet in der Regel, dass keine Internetverbindung besteht oder dass ausgehende HTTP-Anfragen an bestimmte Webseiten blockiert werden. Manchmal reicht es schon aus es einfach später noch einmal zu versuchen. Wende dich an den Webmaster, falls diese Fehlermeldung ständig angezeigt wird.
</details>

<details>
<summary>Can't send email message</summary><br />
Die E-Mail-Nachricht kann nicht versendet werden. Möglicherweise musst du die E-Mail-Adresse für ausgehende Nachrichten so konfigurieren, dass die E-Mail-Adresse deinen Domainnamen enthält. Manchmal funktioniert die voreingestellte E-Mail-Adresse nicht oder der Mailserver ist falsch konfiguriert. Wende dich an den Webmaster, falls diese Fehlermeldung ständig angezeigt wird.
</details>

<details>
<summary>Can't generate static page</summary><br />
Die entsprechende Seite wird in einer statischen Webseite nicht unterstützt. Der statische Generator hat gewisse technische Beschränkungen, beispielsweise kann kein E-Mail-Kontaktformular generiert werden. Theoretisch könnte jede Seite als statische Seite generiert werden, jedoch wären dann zusätzliche Dienste erforderlich, um HTTP-Anfragen zu verarbeiten.
</details>

## Beispiele

Inhaltsdatei für die Startseite:

    ---
    Title: Startseite
    ---
    [image photo.jpg Beispiel]

    [edit - Du kannst diese Seite bearbeiten] oder einen Texteditor benutzen.

Installation in der Befehlszeile überspringen:

`php yellow.php skip installation`  

Statische Webseite in der Befehlszeile generieren:

`php yellow.php generate`  

Verfügbare Befehle in der Befehlszeile anzeigen:

`php yellow.php`  

## Einstellungen

Die folgenden Einstellungen können in der Datei `system/extensions/yellow-system.ini` vorgenommen werden:

`Sitename` = Name der Webseite  
`Author` = Name des Webmasters  
`Email` = E-Mail des Webmasters  
`From` = E-Mail für ausgehende Nachrichten  
`Language` = Standard-Sprache, z.B. `de`  

Die folgenden Dateien sind wichtig für die Funktionsweise der Webseite:

`system/extensions/yellow-system.ini` = Datei mit Systemeinstellungen  
`system/extensions/yellow-language.ini` = Datei mit Spracheinstellungen  
`system/extensions/yellow-user.ini` = Datei mit Benutzereinstellungen  
`system/extensions/yellow-update-installed.ini` = Datei mit Aktualisierungseinstellungen für installierte Erweiterungen  
`system/extensions/yellow-update-maintained.ini` = Datei mit Aktualisierungseinstellungen für gepflegte Erweiterungen  
`system/extensions/yellow-website.log` = Logdatei der Webseite  

Die folgenden Webserver werden unterstûtzt:

Apache = [siehe Beispielkonfiguration](https://github.com/annaesvensson/yellow-maintain/blob/main/yellow-web-server-configuration.md#apache)  
Caddy = [siehe Beispielkonfiguration](https://github.com/annaesvensson/yellow-maintain/blob/main/yellow-web-server-configuration.md#caddy)  
LiteSpeed = [siehe Beispielkonfiguration](https://github.com/annaesvensson/yellow-maintain/blob/main/yellow-web-server-configuration.md#apache)  
Nginx = [siehe Beispielkonfiguration](https://github.com/annaesvensson/yellow-maintain/blob/main/yellow-web-server-configuration.md#nginx)  

## Danksagung

Diese Erweiterung enthält Beiträge von David Fehrmann und Mark Seuffert. Danke für die gute Arbeit.
