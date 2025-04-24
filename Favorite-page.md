
<img width="1361" alt="Scherm­afbeelding 2025-04-24 om 08 21 04" src="https://github.com/user-attachments/assets/c23fbcfb-604f-4c16-b03f-7a3495948429" />

***

## Het proces
<img width="400" alt="Scherm­afbeelding 2025-04-24 om 08 27 53" src="https://github.com/user-attachments/assets/7c1fee36-b0ca-4b18-99ca-82d82734b3e0" />

<img width="400" alt="Scherm­afbeelding 2025-04-14 om 11 37 11" src="https://github.com/user-attachments/assets/8c18b8e1-59c7-4cdf-ba32-f1000167e515" />


<details>
<summary>UX, UI Design</summary>
Mijn idee voor de UX, UI was dat het makkelijk werd voor de gebruiker om te zien welke dieren ze hadden geliked. In dit geval waren het meerdere dieren, dus is het het handigst om de dieren naast elkaar weer te geven. Bij elk dier krijgt de gebruiker de 2 opties:
<br>
1) De detail pagina te bekijken van het dier
<br>
2) Het dier verwijderen uit de favorieten

De overview page heeft van styling wel wat overeenkomsten met de overview, ook met een reden, zodat de gebruiker weet hoe alles werkt en wat ze kunnen verwachten. 

Ik heb een blank state toegevoegd, als de gebruiker nog geen dier heeft toegevoegd aan hij/zij favorieten!
<img width="500" alt="Scherm­afbeelding 2025-04-24 om 08 29 56" src="https://github.com/user-attachments/assets/14a4b9c8-4b4d-48aa-ae57-d055a1500f33" />
<br>

Bij de delete button is express een hartje neergezet omdat dit weer de gebruiker feedback geeft over de handeling die zij net hebben uitgevoerd op de home / overview page. 
<br>
<img width="285" alt="Scherm­afbeelding 2025-04-24 om 08 31 12" src="https://github.com/user-attachments/assets/efc65425-754c-4546-b4ed-eb227439a0f7" />

</details>

<details>
<summary>Web api & content api</summary>
Voor de api's heb ik voor deze pagina gebruik gemaakt van: 
- de content api : Petfinder 
- WebAPI : Fetchen, Node Local Storage

Voor deze pagina gebruik ik voor data: 
- De dieren die zijn gePOST met hun id als favoriet, deze worden in de map /scratch opgeslagen. Deze is niet te zien voor de client want het wordt op ServerSide opgeslagen. 

<img width="500" alt="Scherm­afbeelding 2025-04-24 om 08 39 36" src="https://github.com/user-attachments/assets/0b29bdbd-4a9d-4e31-a217-3a2c63c02e36" />

</details> 

<details>
<summary>Functionaliteiten</summary>
Main functionaliteit : Node local storage, GePoste dieren weergeven met de boolean= true voor gepost naar mapje Scratch
- Gebruiker kan dier bekijken op detailpagina (knopje)
- Gebruiker kan dier verwijderen uit favorieten (knopje)
</details>

<details>
<summary>Bronnen</summary>
<br>
- https://www.npmjs.com/package/body-parser
<br>
- https://www.npmjs.com/package/node-localstorage
<br>
- https://chatgpt.com/share/e/6809ddd8-f758-8004-b239-d514f4d2be7c
</details>
