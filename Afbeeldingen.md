> Onderzoek wat er gebeurt als plaatjes niet kunnen worden getoond. Chrome settings > images uitzetten

<img width="424" alt="Screenshot 2024-04-15 at 14 09 01" src="https://github.com/Jason2426/break-the-web/assets/143999883/edfa5229-b265-47cc-b082-34c94a521472">

DOMContentLoaded is een moment waarop de HTML pagina klaar is om met JavaScript te werken, ook voordat alle afbeeldingen en andere bestanden zijn geladen.

## Medium Ⓜ️ 

Alle images op de Medium site hebben alt teksten dus die zul je zien als images zijn disabled of niet werken om een of andere reden. 

<img width="500" src="https://github.com/Jason2426/break-the-web/assets/143999883/dcefb206-803f-46b5-acc2-492ba4ae0887">

DOMContentLoaded: 452 ms , Load: 550 ms

## NOS 📰 

Daarintegen gebruikt NOS geen alt teksten voor alle images op de website, waardoor je alleen het 'no image icon zult zien'. Wat de gebruikerservaring verminderd. 

<img width="500" src="https://github.com/Jason2426/break-the-web/assets/143999883/1746038d-d142-495a-b8ce-8e65fe093d8a">

DOMContentLoaded: 195 ms, Load: 497 ms

## Reddit 💬 

Reddit is nog minder gebruikersvriendelijk als images disabled zijn dan verdwijnt het IMG element uit de HTML, wat geen hints achter laat voor de gebruiker. 

<img width="500" src="https://github.com/Jason2426/break-the-web/assets/143999883/54657ffe-6f91-4c61-a5ad-f9a7123e02dd">

DOMContentLoaded: 884 ms, Load: 1.47 s


*** 

### Conclusie  

Ik merk dat veel websites OOK NOS en Reddit geen alt teksten schrijven voor images wat de toegankelijkheid eigenlijk makkelijk zou kunnen verbeteren, het is iets simpels en het laat goede feedback achter voor de gebruiker ookal is het kort en simpel. ChatGPT kan goede alt teksten generen dus het is makkelijk om op te lossen. 

Medium en NOS gebruiken [Lazy Loading](https://developer.mozilla.org/en-US/docs/Web/Performance/Lazy_loading) wat de performance en de toegankelijkheid verbeterd. Dit zal ik ook proberen toe te passen in de aankomende sprint. 




