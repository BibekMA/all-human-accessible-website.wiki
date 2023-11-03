Welkom op de wiki van onze Squad Page. 
_Gemaakt door: Bibek, Mirac & Lisa._

***

# Analyseren
Aan het begin van dit project zijn we begonnen met schetsen. Daarna hebben we als groep naar de schetsen gekeken, en besloten om voor een ontwerp van Mirac te kiezen. 
Ook hebben we een team canvas gemaakt, zoals hieronder te zien is.

<img width="550" alt="Scherm­afbeelding 2023-09-20 om 10 07 41" src="https://github.com/lisagjh/your-tribe-squad-page/assets/131701505/a7a140a7-6861-4510-83a6-4948b2bb0e53">


# Ontwerpen
Aan de hand van de schetsen zijn we verder gaan bedenken hoe we willen dat het eruit komt te zien. We wilden naast de deur die je een willekeurig kaartje laat zien, ook een soort gallery, waar je een overzicht heb van alle kaartjes van squad 1D. Ook wilden we dat de deur en het landschap een dag en nachtmodus kreeg, met een switch. Met deze ideeen zijn we verder gaan schetsen. 
De schetsen zijn te bekijken in de wikis van elk groepslid.

# Bouwen
Na het maken van de schetsen zijn we begonnen met bouwen. Mirac heeft grotendeels de pagina van de deur gemaakt. Bibek heeft de dag nacht switch, de navbar en nog een aantal andere dingen gemaakt. Lisa heeft de profilecard gallery pagina gemaakt. We hebben op momenten dat we niet op school waren contact gehad via whatsapp, en elkaar via daar up to date gehouden over de voortgang. 

# Integreren
In week 3 van sprint 1 zijn we begonnen met al onze delen goed samen te voegen, zorgen dat alles werkt en er goed uitziet. Hier hebben we de navbar en switch, de deur, en de profilecard gallery eindelijk samengevoegd tot een pagina. 

De issuess van ons project zijn hier te vinden: https://github.com/Miracc38/Squad-Page/issues . We hebben eerst in die repository gewerkt, en in week 3 naar deze geforkte repo verplaatst.

# Testen

### Lighthouse test op eigen website


Mijn eerste lighthouse test is op de client-website. De accessibility is 100%

<img width="1440" alt="Scherm­afbeelding 2023-10-16 om 11 30 39" src="https://github.com/BibekMA/all-human-accessible-website/assets/144009662/4ef67d02-88ee-4d92-bdc4-4f6f03cd2b25">

### Lighthouse test 2

Ik heb de lighthouse test gedaan op de website van mijn middelbare school. 

***
De accesebility score van de website van mijn oude school is 54%. 


<img width="1440" alt="Scherm­afbeelding 2023-10-16 om 11 39 40" src="https://github.com/BibekMA/all-human-accessible-website/assets/144009662/0ff50feb-a232-4a0c-b9f3-e7d8ac3a4fda">

Alles wat niet goed gaat:

 - Image elements do not have [alt] attributes

In de images staan geen alt tributes, dit is voor als je screen reader gebruikt niet handig, want dan weet je niet wat er in de image staat. Ook is het handiger voor in je code om je images goed te beschrijven als je bijvoorbeeld in een team werkt. Oplossing is dus duidelijke beschrijving in de alt, bij je images.

 - Links do not have a discernible name

De links hebben geen duidelijke beschrijven. Het kan voor mensen die screen readers gebruiken onhandig zijn als ze niet duidelijk te horen krijgen waar de link naar toe gaat. Oplossing is om een duidelijke beschrijving in de a (link) te zetten zodat de mensen die screen readers gebruiken weten waar ze naar toe gaan

 - [user-scalable="no"] is used in the <meta name="viewport"> element or the [maximum-scale] attribute is less than 5.

 De functie om te zoomen is uitgeschakeld, niet handig voor mensen met minder zicht.


## Handmatige test

Keyboard test gaat goed alles is te bereiken met tab. Er is alleen 1 button (search button) rechtsboven waar die niet op komt, mensen die tab gebruiken kunnen dus niks opzoeken. 

De voice over test werkt ook goed. Alle wordt duidelijk uitgelegd, en er word genoeg informatie vernoemd. 

- Interactive elements 

Er staan veel linkjes, de meeste linkjes hebben een hover effect waardoor het duidelijk is dat het een button is. Alleen is hover niet genoeg. Want als je over de website heen kijkt zonder muis heb je best wat links waarbij het niet duidelijk is dat het klikbaar is. Dit is omdat de meeste linkjes gewoon een stukje tekst is zonder underline of iet anders. 

- Heading and landmarks

Er worden in de site meerder maal verschillende soorten h1 h2 h3 etc. gebruikt. Alleen niet begin het soms met bijvoorbeeld h4 en komt daarna h5 of h6. Het is dus beter om te beginnen met h1 en daarmee verder te gaan en niet met h4 of 5 te beginnen


## Kleur en contrast
 

- Ik heb de kleur en contrast test gedaan op de website waar we niet mee bezig zijn.

Task: Check the contrast for all normal-sized text.
Check the contrast for all normal-sized text.

De test in de navbar was geslaagd voor 1.4.3 en 1.2.6 en had een contrast verhouding van 6,3:1. Hij was alleen niet geslaagd voor 1.4.6 (wel voor de grootte van de tekst.) 

De reden dat de contrast verhouding niet slaagt is omdat die niet aan het minimum verhouding van 7:1 doet. 

Voor de rest van de website is alles wel goedgekeurd. Dit komt omdat we veel gebruik maken van zwarte en witte kleuren + we hebben vaak groot font-size wat ook helpt. 

<img width="500" alt="Scherm­afbeelding 2023-10-18 om 11 04 01" src="https://github.com/BibekMA/all-human-accessible-website/assets/144009662/1c94c5fe-bf74-4666-8f59-e8e2b6fec924">

Task: Check the contrast for all large-sized text.

De test is hierbij goed gegaan. 

<img width="500" alt="Scherm­afbeelding 2023-10-18 om 11 12 18" src="https://github.com/BibekMA/all-human-accessible-website/assets/144009662/90438777-1afa-4c1e-8522-8c73379aca5f">

Ook hier is die goed gegaan

<img width="500" alt="Scherm­afbeelding 2023-10-18 om 11 13 24" src="https://github.com/BibekMA/all-human-accessible-website/assets/144009662/259258e8-6bd1-4784-aee0-cf9851ac61f3">

Hierbij gaat de test niet helemaal goed. Hij is namelijk niet geslaagd voor 1.4.6 De reden hiervoor is om dat hij niet voldoet aan het minimumcontrast van 7:1

<img width="500" alt="Scherm­afbeelding 2023-10-18 om 11 14 08" src="https://github.com/BibekMA/all-human-accessible-website/assets/144009662/cb2ded0c-b46f-4039-9b47-52270521bc73">





## Feedback van Joost 

Betere structuur en indeling 

Ik moet wat beter letten op de structuur/indeling van mijn WIKI. Ik kan bijvoorbeeld nieuwe pagina's maken zodat er niet te veel op 1 pagina op komt. En ik moet wat beter omgaan met de headers/titels. Ik heb bijvoorbeeld bij kleur en contrast een grotere titelwaarde gegeven terwijl het hoort bij de handmatige test. 

Voor de test zelf kan ik ook de oplossingen gaan opschrijven i.p.v. alleen de problemen. Hierdoor weet ik ook meteen hoe ik het moet oplossen als ik de zelfde fouten maak in mijn websites.
