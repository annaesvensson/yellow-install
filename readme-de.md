# Install 1.0.4

Eine brandneue Webseite installieren. Entwickelt von Anna Svensson.

<p align="center"><img src="screenshot.png" alt="Bildschirmfoto" /></p>

## Wie man loslegt

1. [ZIP-Datei herunterladen](https://github.com/annaesvensson/yellow/archive/refs/heads/main.zip).
2. Entpacke die ZIP-Datei.
3. Kopiere alles auf deinen Webserver.
4. Öffne deine Webseite im Webbrowser, du wirst mit einem Hallo begrüßt.
5. Folge den Anweisungen auf dem Bildschirm und klicke auf `Installieren`.

Du wirst mit einem Hallo begrüßt, kannst ein [Benutzerkonto](https://github.com/annaesvensson/yellow-edit/tree/main/readme-de.md) erstellen und eine Sprache auswählen. Darüber hinaus kannst du auswählen welche Art von Webseite du machen möchtest. Die Option `Kleine Webseite` installiert die wichtigsten Dinge für eine kleine Webseite. Die Option `Kleines Wiki` installiert zusätzlich noch die [Wiki-Erweiterung](https://github.com/annaesvensson/yellow-wiki/tree/main/readme-de.md). Die Option `Kleines Blog` installiert zusätzlich noch die [Blog-Erweiterung](https://github.com/annaesvensson/yellow-blog/tree/main/readme-de.md). Du kannst später weitere Erweiterungen installieren. [Weitere Informationen zu Erweiterungen](https://github.com/annaesvensson/yellow-update/tree/main/readme-de.md).

## Wie man die Installation überspringt

Du kannst die Installation in der Befehlszeile überspringen. Das ist praktisch für Entwickler und Designer die Installationen ohne einen Webbrowser durchführen möchten. Öffne ein Terminalfenster. Gehe ins Installations-Verzeichnis, dort wo sich die Datei `yellow.php` befindet. Gib ein `php yellow.php skip installation`. Deine Webseite ist sofort erreichbar. Falls du interessiert bist, es stehen verschiedene Entwicklungswerkzeuge in der Befehlszeile zur Verfügung. [Weitere Informationen zur Befehlszeile](https://github.com/annaesvensson/yellow-core/tree/main/readme-de.md#wie-man-die-befehlszeile-benutzt)

## Wie man eine Webseite bearbeitet

Du kannst deine Webseite im Webbrowser oder Texteditor bearbeiten. Mache was am besten in deinen Arbeitsablauf passt. Falls du deine Webseite im [Webbrowser](https://github.com/annaesvensson/yellow-edit/tree/main/readme-de.md) bearbeiten möchtest, kannst du das auf deiner Webseite machen unter `http://website/edit/`. Falls du deine Webseite auf deinem [Computer](https://github.com/annaesvensson/yellow-core/tree/main/readme-de.md) bearbeiten möchtest, schau dir das `content`-Verzeichnis an. Probier es einfach mal aus. Ganz oben auf einer Seite kannst du `Title` und andere [Seiteneinstellungen](https://github.com/annaesvensson/yellow-core/tree/main/readme-de.md#einstellungen-seite) ändern. Darunter kannst du Text und Bilder ändern. [Weitere Informationen zu Textformatierung](https://github.com/annaesvensson/yellow-markdown/tree/main/readme-de.md).

## Beispiele

Installation in der Befehlszeile überspringen:

`php yellow.php skip installation`  

## Einstellungen

Die folgenden Systemeinstellungen werden bei der Installation geändert:

`Sitename` = Name der Webseite  
`Author` = Name des Webmasters  
`Email` = E-Mail des Webmasters  
`From` = E-Mail für ausgehende Nachrichten  
`Language` = Standard-Sprache, z.B. `de`  

Die folgenden Dateien werden bei der Installation geändert:

`content/1-home/page.md` = Inhaltsdatei für die Startseite  
`content/9-about/page.md` = Inhaltsdatei für die Informationsseite  
`content/shared/page-new-default.md` = Inhaltsdatei für neue Seite  
`content/shared/page-new-wiki.md` = Inhaltsdatei für neue Wikiseite, [falls Wiki ausgewählt wurde](https://github.com/annaesvensson/yellow-wiki/tree/main/readme-de.md)  
`content/shared/page-new-blog.md` = Inhaltsdatei für neue Blogseite, [falls Blog ausgewählt wurde](https://github.com/annaesvensson/yellow-blog/tree/main/readme-de.md)  
`content/shared/page-error-404.md` = Inhaltsdatei für Fehlerseite  
`system/extensions/yellow-system.ini` = Datei mit Systemeinstellungen  
`system/extensions/yellow-language.ini` = Datei mit Spracheinstellungen  
`system/extensions/yellow-update-installed.ini` = Datei mit Aktualisierungseinstellungen für installierte Erweiterungen  
`system/extensions/yellow-user.ini` = Datei mit Benutzereinstellungen  
`system/extensions/yellow-website.log` = Logdatei der Webseite  

## Danksagung

Diese Erweiterung enthält Beiträge von David Fehrmann und Mark Seuffert. Danke für die gute Arbeit.
