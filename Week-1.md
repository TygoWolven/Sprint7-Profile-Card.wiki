## Analyseren

Om deze sprint te beginnen moet ik een aantal dingen regelen:
- De instructies van de opdracht doorlezen.
- De leertaak forken op Github.
- NodeJS installeren op mijn laptop.
- De Node Package Manager installeren.

<br>

Nu ik dit allemaal heb gedaan, heb ik een goed beeld van wat er <br>
komen gaat voor het begin van deze sprint. Alle voorbereidingen <br>
zijn getroffen, laat het project maar beginnen!

## Ontwerpen

In deze eerste iteratie van de Development-Lifecycle slaan we het ontwerpen over, omdat wij ons visitekaartje in Sprint 1 al hebben ontworpen en gemaakt. Zodra wij ons visitekaartje gaan refactoren zal daar mogelijk wel een nieuw ontwerp bij komen kijken.  

## Bouwen

Nu ik weet wat de bedoeling is ben ik begonnen met al mijn code overzetten op de nieuwe repository, waar ik een database kan gaan gebruiken. Ik heb de HTML verdeeld in een aantal verschillende kopjes. Namelijk de foot, head en de index. Dit word gedaan omdat veel delen van de HTML op elke site hetzelfde zijn, en dat voorkomt herhaling. Daarna heb ik ook al mijn CSS code overgezet op de nieuwe repository. Hierbij kwam niks speciaals kijken, simpel een copy & paste.

## Testen

Het moment dat ik alle code had overgezet op de server, werd het tijd om te kijken of het werkt. Bij mijn eerste test had ik problemen met de images die in mijn visitekaartje stonden, deze werden niet vertoond op de pagina omdat ze waarschijnlijk niet goed gelinked waren. Om dit op te lossen moest ik de images opnieuw verwijzen naar hun root-folder.

Nu ik dit probleem heb opgelost opende ik opnieuw de pagina, alleen mijn achtergrond werkte nog niet. Ik had simpelweg de image die in het CSS-bestand staat over het hoofd gezien. Dit had dus ook te maken met de root-folder. Nadat ik ook deze opnieuw heb gelinked werkte alles op mijn pagina als behoren.

## Integreren

Om mijn werk te bekijken moet ik in de Terminal van Visual Studio Code een 'npm start' uitvoeren. Hiermee maak ik een LocalHost aan waar de code word weergegeven als webpagina. Ook heb ik deze gepubliceerd in cyclic, hierdoor heb ik nu een [link](https://witty-ruby-cobra.cyclic.app/) waardoor je ook op mijn visitekaartje terecht komt.