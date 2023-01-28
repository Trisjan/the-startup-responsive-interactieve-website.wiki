# Media queries
## Mobile (Small sized screen)
De code is mobile first gemaakt. Dus het is voor schermen kleiner dan 30em / 480px. Hiervoor was geen media query nodig

## Tablets (Medium sized screen)
![image](https://user-images.githubusercontent.com/74552944/215164012-dd407c65-79e6-41b2-9d6e-9da44d5b864d.png)


## Laptop (Large screen)
![image](https://user-images.githubusercontent.com/74552944/215165096-ea690bc7-f7f3-4299-bbeb-4923c856bd78.png)


## Monitors (Extra large screen)
![image](https://user-images.githubusercontent.com/74552944/215165156-0a6bbfa3-a7f6-4977-99f4-d0bdda6bb02a.png)


## Korte uitleg
Voor de verschillende breedtes schermen heb ik een media query gebruikt. Door middel van het stukje code `@media (min-width: 30em)` kan je andere regels / gedrag aan je website vertonen. Simpelgezegd wilt dit stukje code zeggen: "Zodra het scherm 480px breed is, moet je deze code uitvoeren. Als er al code stond voor een container, vervallen die en gelden deze nu." En dat dan ook voor alle andere breedtes schermen.

# Custom properties
![image](https://user-images.githubusercontent.com/74552944/215165242-45d61258-6fe3-4c93-87f1-2787db7fb9c4.png)

Aan het begin heb ik custom properties gemaakt. Dit heb ik gedaan omdat ik zelf wist dat ik meerdere malen bepaalde stukjes code / styling vaker terug zou laten komen. Dit heb ik dus in een custom property gedaan. Mocht de huisstijl veranderen kan je dit makkelijker aanpassen ipv alle selectors na gaan om de kleur bijvoorbeeld aan te passen.

# Grid
![image](https://user-images.githubusercontent.com/74552944/215165784-14f7104c-c744-4c59-8a6a-0fecc478e12b.png)

Op de about us pagina heb ik gebruik gemaakt van grid. Zo was het makkelijker voor mij om de layout te veranderen tussen small / medium sized scherm en large / extra large schermen.

# Mobiele menu
## HTML
![image](https://user-images.githubusercontent.com/74552944/215167835-08e3965a-f4b1-4270-9dc0-ccc4aa0a577e.png)

In de html heb ik voor de gehele nav een section gemaakt. Daarin zijn de logo, navbar items en de hamburger menu ingestopt. De menu items zitten in de `<nav class="navigation">`. Dit heb ik gedaan zodat ik deze items apart kan stylen in de css van de logo  en de hamburger menu icon. De hamburger menu is simpel weg een item ik in een div heb gezet.

## Javascript
![image](https://user-images.githubusercontent.com/74552944/215167946-b42f0f8e-4728-46e5-b9bb-bdff0082234b.png)

Ik heb een de classes open-menu & navigation van de html in een variable gezet in de javascript. Vervolgens heb ik een eventlistener gezet op de variabele van de open-menu class. De eventlistener moet reageren op een click van een user input. Zodra deze click wordt herkent, wordt er een function aangeroepen. Vervolgens heb ik de function defined. De function showMenu zet een class "active" in de css aan of uit op html element met de class navigation.

## CSS
![image](https://user-images.githubusercontent.com/74552944/215261909-870499b7-d1b2-4341-9c1f-810934d2e271.png)

Dit is de code voor de small en medium screens. Deze code wordt dus geactiveerd wanneer de schermen kleiner zijn dan 50.5em of 808px.

![image](https://user-images.githubusercontent.com/74552944/215259771-dcc8b843-6f9a-462a-b082-3feea0757e71.png)

Deze code wordt uitgevoerd voor large of extra large screens. Bijvoorbeeld dat de navigation items gedisplayed worden in de nav terwijl ze eerst op display:none stonden. Ook wordt de hamburger menu display op none gezet.
