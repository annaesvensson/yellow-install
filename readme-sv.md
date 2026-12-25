# Install 1.0.10

Installera en helt ny webbplats. Tillägg för Yellow. Utvecklad av Anna Svensson.

<p align="center"><img src="screenshot-sv.png" alt="Skärmdump" /></p>

## Hur man kommer igång

1. [Ladda ner-ZIP filen](https://github.com/annaesvensson/yellow/archive/refs/heads/main.zip).
2. Packa upp ZIP-filen.
3. Kopiera allt till din webbserver. 
4. Öppna din webbplats i en webbläsare, du hälsas med ett hej.
5. Följ instruktionerna på skärmen och klicka på `Installera`.

Du hälsas med ett hej, kan skapa ett användarkonto och välja ett språk. Installationsprogrammet erbjuder [engelska](https://github.com/annaesvensson/yellow-install), [tyska](https://github.com/annaesvensson/yellow-install/tree/main/readme-de.md) och [svenska](https://github.com/annaesvensson/yellow-install/tree/main/readme-sv.md). Dessutom kan du välja vilken typ av webbplats du vill göra. Alternativet `Liten webbsida` installerar de viktigaste funktionerna för en liten webbsida. Alternativet `Liten wiki` installerar också [wiki-tillägget](https://github.com/annaesvensson/yellow-wiki/tree/main/readme-sv.md). Alternativet `Liten blogg` installerar också [blogg-tillägget](https://github.com/annaesvensson/yellow-wiki/tree/main/readme-sv.md).

## Hur man redigerar en webbplats

Du kan redigera din webbplats i en webbläsare eller i en textredigerare. Gör det som passar bäst in i ditt arbetsflöde. Om du vill redigera din webbplats i en [webbläsare](https://github.com/annaesvensson/yellow-edit/tree/main/readme-sv.md) kan du göra det på din webbplats på `http://website/edit/`. Om du vill redigera din webbplats i en [textredigerare](https://github.com/annaesvensson/yellow-core/tree/main/readme-sv.md) kan du titta i installationsmappen. Mappen `content` innehåller webbplatsens innehållsfilerna. Du kan redigera din webbplats här. Mappen `media` innehåller webbplatsens mediefilerna. Du kan lagra dina bilder här. Mappen `system` innehåller webbplatsens systemfilerna. Du kan konfigurera [systeminställningarna](https://github.com/annaesvensson/yellow-core/tree/main/readme-sv.md#inställningar-system) här. 

Högst upp på en sida kan du ändra `Title` och andra [sidinställningar](https://github.com/annaesvensson/yellow-core/tree/main/readme-sv.md#inställningar-page). Nedan kan du ändra text och bilder. Om du vill att ett annat namn ska visas i navigeringen, använd `TitleNavigation` med ett kort namn för navigeringen. Textformatering med Markdown stöds. [Läs mer om textformatering](https://github.com/annaesvensson/yellow-markdown/tree/main/readme-sv.md).

## Hur man anpassar en webbplats

Det första alternativet är att anpassa din webbplats med hjälp av [tillägg](https://github.com/annaesvensson/yellow-update/tree/main/readme-sv.md). Det finns tillägg med ytterligare funktioner, språk och teman som du kan installera. Tanken är att en ny installation inkluderar de viktigaste sakerna för en liten webbsida. Du kan installera fler tillägg senare och även göra dina egna tillägg. Detta ger dig möjlighet att anpassa nästan alla aspekter av en webbplats.

Det andra alternativet är att anpassa din webbplats med hjälp av [inställningar](https://github.com/annaesvensson/yellow-core/tree/main/readme-sv.md#hur-man-anpassar-inställningar), till exempel namnet på din webbplats. Alla systeminställningar lagras i filen `system/extensions/yellow-system.ini`. Systeminställningarna innehåller inställningarna för din webbplats och installerade tillägg. En ny installation kommer automatiskt att ställa in `Sitename`, `Author`, `Email`, `From` och `Language`.

Det tredje alternativet är att anpassa din webbplats med hjälp av [HTML och CSS](https://github.com/annaesvensson/yellow-core/tree/main/readme-sv.md#hur-man-anpassar-html-och-css). Alla HTML-filer finns i `system/layouts` mappen. Alla CSS-filer finns i `system/themes` mappen. Du kan ändra dessa filer som du vill och även lägga till dina egna filer. Dina ändringar kommer inte att skrivas över när webbplatsen uppdateras.

## Hur man använder kommandoraden

För utvecklare och formgivare finns olika [utvecklingsverktyg](https://github.com/annaesvensson/yellow-maintain/blob/main/yellow-api-for-developers-and-designers.md#tools) tillgängliga i kommandoraden. Detta ger dig möjlighet att till exempel generera en statisk webbplats. De tillgängliga kommandona beror på installerade tillägg. Öppna ett terminalfönster. Gå till installationsmappen där filen `yellow.php` finns. Skriv `php yellow.php` för att visa tillgängliga kommandona.

Följande kommandon är tillgängliga:

`php yellow.php about` = Visa tillägg, [kräver update-tillägg](https://github.com/annaesvensson/yellow-update/tree/main/readme-sv.md)  
`php yellow.php check` = Hitta trasiga länkar, [kräver check-tillägg](https://github.com/annaesvensson/yellow-check/tree/main/readme-sv.md)  
`php yellow.php clean` = Rengör statisk webbplats, [kräver generate-tillägg](https://github.com/annaesvensson/yellow-generate/tree/main/readme-sv.md)  
`php yellow.php generate` = Generera statisk webbplats, [kräver generate-tillägg](https://github.com/annaesvensson/yellow-generate/tree/main/readme-sv.md)  
`php yellow.php install` = Installera tillägg, [kräver update-tillägg](https://github.com/annaesvensson/yellow-update/tree/main/readme-sv.md)  
`php yellow.php maintain` = Underhålla tillägg, [kräver maintain-tillägg](https://github.com/annaesvensson/yellow-maintain/tree/main/readme-sv.md)  
`php yellow.php serve` = Starta webbserver, [kräver serve-tillägg](https://github.com/annaesvensson/yellow-serve/tree/main/readme-sv.md)  
`php yellow.php skip installation` = Hoppa över installationen på kommandoraden  
`php yellow.php traffic` = Skapa trafikanalyser, [kräver traffic-tillägg](https://github.com/annaesvensson/yellow-traffic/tree/main/readme-sv.md)  
`php yellow.php uninstall` = Avinstallera tillägg, [kräver update-tillägg](https://github.com/annaesvensson/yellow-update/tree/main/readme-sv.md)  
`php yellow.php update` = Uppdatera tillägg, [kräver update-tillägg](https://github.com/annaesvensson/yellow-update/tree/main/readme-sv.md)  
`php yellow.php user` = Skapa användarkonton, [kräver edit-tillägg](https://github.com/annaesvensson/yellow-edit/tree/main/readme-sv.md)  

## Felsökning

<details>
<summary>Yellow stopped with fatal error</summary><br />
Programvaran har kraschat. Aktivera felsökningsläget för att få mer information. Troligtvis fungerar ett tillägg inte som det ska eller är inte uppdaterat. Tänk på att man måste uppdatera experimentella tillägg manuellt. Så snart det relevanta tillägget har uppdaterats bör problemet lösas. Kontakta webbmastern om detta felmeddelande visas hela tiden.
</details>

<details>
<summary>Yellow requires PHP 7.0 or higher</summary><br />
Installera den aktuella PHP-versionen på din webbserver. Du behöver `PHP 7.0` eller högre. På Linux är det bäst att använda pakethanteringen av Linux-distributionen, för Mac finns det MAMP, för Windows finns det XAMPP. Det rekommenderas att använda den senaste PHP-versionen. Så snart webbplatsen hittar den nödvändiga PHP-versionen bör problemet lösas.
</details>

<details>
<summary>Yellow requires PHP xxx extension</summary><br />
Installera saknade PHP-tillägget på din webbserver. Du behöver `curl gd mbstring zip`. Tänk på att webbservern och kommandoraden kan använda olika PHP-tillägg. Det rekommenderas att använda samma PHP-tillägg. Så snart webbplatsen hittar de nödvändiga PHP-tilläggen bör problemet lösas.
</details>

<details>
<summary>Yellow requires complete installation</summary><br />
Kopiera igen alla medföljande filer till installationsmappen. Inklusive filen `.htaccess`. Kontrollera om din FTP-applikation visar ett felmeddelande under uppladdningen. Ibland händer det att dataöverföringen avbröts under uppladdningen. Efter att alla filer har kopierats till installationsmappen bör problemet lösas.
</details>

<details>
<summary>Yellow requires rewrite rules</summary><br />
Kontrollera konfigurationen av din webbserver. Webbservern kräver ytterligare regler för omskrivning av URL-adresser, men det beror mycket på vilken webbserver och vilket operativsystem du använder. Det är bäst att kontakta din webbhotell för hjälp. Så snart webbservern vidarebefordrar HTTP-förfrågningar till `yellow.php` bör problemet lösas.
</details>

<details>
<summary>Yellow requires write access</summary><br />
Kör kommandot `chmod -R a+rw *` i installationsmappen. Du kan också använda din FTP-applikation för att ge skrivbehörighet till alla filer. Det rekommenderas att ge skrivbehörighet till alla filer och mappar i installationsmappen. Så snart webbplatsen har tillräcklig skrivåtkomst i `system`-mappen bör problemet lösas.
</details>

<details>
<summary>Can't read file</summary><br />
Filen kan inte läsas från filsystemet. Detta händer vanligtvis när en fil har blivit korrupt, ett filformat inte har identifierats eller ett versionsnummer är inkompatibelt. Ibland blev internetanslutningen avbruten under aktualisieringen. Kontakta webbmastern om du fortfarande har problem med filsystemet.
</details>

<details>
<summary>Can't write file</summary><br />
Filen kan inte skrivas till filsystemet. Kör kommandot `chmod -R a+rw *` i installationsmappen. Du kan också använda din FTP-applikation för att ge skrivbehörighet till alla filer. Ibland är en applikation för filsynkronisering felaktigt konfigurerat. Kontakta webbmastern om du fortfarande har problem med filsystemet.
</details>

<details>
<summary>Can't upload file</summary><br />
Filen kan inte laddas upp. Detta händer vanligtvis när en fil är för stor, ett filformat inte stöds eller du inte har nödvändiga användarrättigheter. Felmeddelandet berättar exakt varför filen inte kan laddas upp. Kontakta webbmastern om detta felmeddelande visas hela tiden.
</details>

<details>
<summary>Can't download file</summary><br />
Filen kan inte laddas ner. Det här felmeddelandet betyder vanligtvis att det inte finns någon internetanslutning eller att utgående HTTP-förfrågningar till vissa webbplatser blockeras. Ibland räcker det med att helt enkelt försöka det igen senare. Kontakta webbmastern om detta felmeddelande visas hela tiden.
</details>

<details>
<summary>Can't send email message</summary><br />
E-postmeddelandet kan inte skickas. Du kan behöva konfigurera e-postadressen för utgående meddelanden så att e-postadressen innehåller ditt domännamn. Ibland fungerar inte standard-e-postadressen eller så är e-postservern felkonfigurerad. Kontakta webbmastern om detta felmeddelande visas hela tiden.
</details>

<details>
<summary>Can't generate static page</summary><br />
Den motsvarande sidan stöds inte i en statisk webbplats. Det finns vissa tekniska begränsningar för vad den statiska generatorn kan göra, till exempel kan den statiska generatorn inte generera ett e-postkontaktformulär. Teoretiskt sett kan vilken sida som helst genereras som en statisk sida, men då behöver man ytterligare tjänster för att hantera HTTP-förfrågningar.
</details>

## Exempel

Innehållsfil för hemsidan:

    ---
    Title: Hem
    ---
    [image photo.jpg Exempel]

    [edit - Du kan redigera den här sidan] eller använda en textredigerare.

Hoppa över installationen på kommandoraden:

`php yellow.php skip installation`  

Generera statisk webbplats på kommandoraden:

`php yellow.php generate`  

Visa tillgängliga kommandona på kommandoraden:

`php yellow.php`  

## Inställningar

Följande inställningar kan konfigureras i filen `system/extensions/yellow-system.ini`:

`Sitename` = webbplatsens namn  
`Author` = webmasterns namn  
`Email` = webmasterns email  
`From` = email för utgående meddelanden  
`Language` = standardspråk, t.ex. `sv`  

Följande filer är viktiga för webbplatsens funktion:

`system/extensions/yellow-system.ini` = fil med systeminställningar  
`system/extensions/yellow-language.ini` = fil med språkinställningar  
`system/extensions/yellow-user.ini` = fil med användarinställningar  
`system/extensions/yellow-update-installed.ini` = fil med uppdateringsinställningar för installerade tillägg  
`system/extensions/yellow-update-maintained.ini` = fil med uppdateringsinställningar för underhållna tillägg  
`system/extensions/yellow-website.log` = webbplatsens loggfil  

Följande webbservrar stöds:

Apache = [se exempelkonfiguration](https://github.com/annaesvensson/yellow-maintain/blob/main/yellow-web-server-configuration.md#apache)  
Caddy = [se exempelkonfiguration](https://github.com/annaesvensson/yellow-maintain/blob/main/yellow-web-server-configuration.md#caddy)  
LiteSpeed = [se exempelkonfiguration](https://github.com/annaesvensson/yellow-maintain/blob/main/yellow-web-server-configuration.md#apache)  
Nginx = [se exempelkonfiguration](https://github.com/annaesvensson/yellow-maintain/blob/main/yellow-web-server-configuration.md#nginx)  

## Tack

Detta tillägg innehåller bidrag från David Fehrmann och Mark Seuffert. Tack för ett bra jobb.
