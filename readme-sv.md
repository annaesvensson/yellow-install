# Install 1.0.4

Installera en helt ny webbplats. Utvecklad av Anna Svensson.

<p align="center"><img src="screenshot.png" alt="Skärmdump" /></p>

## Hur man kommer igång

1. [Ladda ner-ZIP filen](https://github.com/annaesvensson/yellow/archive/refs/heads/main.zip).
2. Packa upp ZIP-filen.
3. Kopiera allt till din webbserver. 
4. Öppna din webbplats i en webbläsare, du hälsas med ett hej.
5. Följ instruktionerna på skärmen och klicka på `Installera`.

Du hälsas med ett hej, kan skapa ett [användarkonto](https://github.com/annaesvensson/yellow-edit/tree/main/readme-sv.md) och välja ett språk. Dessutom kan du välja vilken typ av webbplats du vill göra. Alternativet `Liten webbsida` installerar de viktigaste funktionerna för en liten webbsida. Alternativet `Liten wiki` installerar också [wiki-tillägget](https://github.com/annaesvensson/yellow-wiki/tree/main/readme-sv.md). Alternativet `Liten blogg` installerar också [blogg-tillägget](https://github.com/annaesvensson/yellow-wiki/tree/main/readme-sv.md). Du kan installera fler tillägg senare. [Läs mer om tillägg](https://github.com/annaesvensson/yellow-update/tree/main/readme-sv.md).

## Hur man hoppar över installationen

Du kan hoppa över installationen på kommandoraden. Öppna ett terminalfönster. Detta är praktiskt för utvecklare och formgivare som vill köra installationer utan en webbläsare. Gå till installationsmappen där filen `yellow.php` finns. Skriv `php yellow.php skip installation`. Din webbsida är omedelbart tillgänglig. Om du är intresserad, det finns olika utvecklingsverktyg tillgängliga i kommandoraden. [Läs mer om kommandoraden](https://github.com/annaesvensson/yellow-markdown/tree/main/readme-sv.md#hur-man-använder-kommandoraden).

## Hur man redigerar en webbplats

Du kan redigera din webbplats i en webbläsare eller i en textredigerare. Gör det som passar bäst in i ditt arbetsflöde. Om du vill redigera din webbplats i en [webbläsare](https://github.com/annaesvensson/yellow-edit/tree/main/readme-sv.md) kan du göra det på din webbplats på `http://website/edit/`. Om du vill redigera din webbplats på din [dator](https://github.com/annaesvensson/yellow-core/tree/main/readme-sv.md) kan du titta i `content` mappen. Prova gärna. Högst upp på en sida kan du ändra `Title` och andra [sidinställningar](https://github.com/annaesvensson/yellow-core/tree/main/readme-sv.md#inställningar-page). Nedan kan du ändra text och bilder. [Läs mer om textformatering](https://github.com/annaesvensson/yellow-markdown/tree/main/readme-sv.md).

## Exempel

Hoppa över installationen på kommandoraden:

`php yellow.php skip installation`  

## Inställningar

Följande systeminställningar kommer att ändras under installationen:

`Sitename` = webbplatsens namn  
`Author` = webmasterns namn  
`Email` = webmasterns email  
`From` = email för utgående meddelanden  
`Language` = standardspråk, t.ex. `sv`  

Följande filer kommer att ändras under installationen:

`content/1-home/page.md` = innehållsfil för hemsidan  
`content/9-about/page.md` = innehållsfil för informationssidan  
`content/shared/page-new-default.md` = innehållsfil för ny sida  
`content/shared/page-new-wiki.md` = innehållsfil för ny wikisida, [om wiki valdes](https://github.com/annaesvensson/yellow-wiki/tree/main/readme-sv.md)  
`content/shared/page-new-blog.md` = innehållsfil för ny bloggsida, [om blogg valdes](https://github.com/annaesvensson/yellow-blog/tree/main/readme-sv.md)  
`content/shared/page-error-404.md` = innehållsfil för felsidan  
`system/extensions/yellow-system.ini` = fil med systeminställningar  
`system/extensions/yellow-language.ini` = fil med språkinställningar  
`system/extensions/yellow-update-installed.ini` = fil med uppdateringsinställningar för installerade tillägg  
`system/extensions/yellow-user.ini` = fil med användarinställningar  
`system/extensions/yellow-website.log` = webbplatsens loggfil  

## Tack

Detta tillägg innehåller bidrag från David Fehrmann och Mark Seuffert. Tack för ett bra jobb.
