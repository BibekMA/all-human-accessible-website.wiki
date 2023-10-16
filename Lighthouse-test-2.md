### Dit is de lighthouse test 


 De accesebility score van de website van mijn oude school is 54%. 

- De images hebben geen alt tribute: Met een alt tribute geef je duidelijker aan wat de img is en dat kan op momenten handig zijn. 
- De links hebben geen discernable name. Dus volgens mij horen mensen met een screen reader bijvoorbeeld: Read more, maar dat is niet duidelijk genoeg. Ze moeten dus een aria-label toevoegen.
- User scalable no. Dus er gaat iets niet goed met inzoomen.

Voorbeeld voor fout 2: 
aria-label="Read more about Seminole tax hike">[Read more...] 

Hier zijn een aantal dingen die wel goed gingen:

- Website maakt gebruikt van title
- Achtergrond en voorgrond hebben goede contrast ratio
- Heading elements komen in goede volgorde 


<img width="1440" alt="Scherm­afbeelding 2023-10-16 om 11 39 40" src="https://github.com/BibekMA/all-human-accessible-website/assets/144009662/0ff50feb-a232-4a0c-b9f3-e7d8ac3a4fda">



## Handmatige test 

- De keyboard test: Met tab kun je bijna alles bereiken. Alleen heb je rechtsboven in de site een zoek button staan waar je met tab niet op komt. Voor de rest deed die het goed.

- De voice over test: De voice over doet het goed. Bij alle tabs is er een uitleg over wat er in staat en hoe je er mee op klikt via toetsenbord. 
