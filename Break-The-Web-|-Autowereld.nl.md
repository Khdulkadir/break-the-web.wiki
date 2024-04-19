# Performance test & Internet snelheid

Desktop: 


![desktop](https://github.com/Khdulkadir/break-the-web/assets/144004145/e90df853-7989-4dbe-8829-c57ee751d690)

Mobile:


![mobile](https://github.com/Khdulkadir/break-the-web/assets/144004145/1820abaf-3e6b-4dc2-8247-cabb27b7dd49)

**First Contentful Paint:**

-Hoe lang het duurt voordat de eerste element van de pagina in de browser gerenderd is.
Op desktop doet Autowereld het goed, op mobiel is de score lager.

**Largest Contentful Paint:**

-Hoe lang het duurt voordat het grootste element gerenderd is.
Op desktop doet Autowereld het goed, op mobiel is de score lager.


**Total Blocking time:**

-Hoe lang het duurt voordat de gebruiker kan interageren met de pagina.
Op desktop doet Autowereld het goed, op mobiel is de score lager.

**Speed Index:**

-Hoe lang het duurt voordat de website visueel geladen is.
Op desktop doet Autowereld het goed, op mobiel is de score lager.


**Cumulative Layout Shift:**

-Hoeveel de pagina verschuift tijdens het renderen.
De pagina verschuift niet en dus is CLS 0.

Verbeterpunten volgens de pagespeed test: 

![Screenshot_5](https://github.com/Khdulkadir/break-the-web/assets/144004145/bdcecfaf-e67b-4877-8e28-eb58a3e33579)

Er is te veel onnodig javascript gebruikt (waar ook html en css mogelijk was), wat de score verlaagt


# Afbeeldingen

Via DevTools heb ik het laden van afbeeldingen uitgezet. Wat er dan gebeurt op Autowereld.nl is dat er alleen de alt-tags worden getoond. Autowereld heeft dit netjes gedaan:


![image](https://github.com/Khdulkadir/break-the-web/assets/144004145/259dbe59-e5b8-44d4-9853-4c654179969a)


# Custom fonts/Icon fonts

Via Firefox instellingen heb ik het laden van custom fonts uitgezet. De custom font van Autowereld.nl is Roboto. Na het uitzetten van deze font blijkt dat Autowereld.nl een backup font heeft namelijk Sans Serif, wat standaard aanwezig is op (bijna) alle systemen. Hierdoor behoudt Autowereld.nl de controle over hoe de website tekst eruit ziet zonder een customfont.

# Muis/Trackpad

Zonder Muis of Trackpad is de enige optie om met een toetsenbord te navigeren. In eerste instantie leek dat goed te gaan op Autowereld.nl door te tabben. Alle links werden 1 voor 1 omlijnd tijdens het tabben: 

![image](https://github.com/Khdulkadir/break-the-web/assets/144004145/10ddde08-c677-40a4-8ef5-45b9983e16fc)

Maar het bleek onmogelijk om het filtersysteem te gebruiken met het tabben, omdat de filters geen omlijning hebben wanneer ze gefocust zijn en omdat sommige filters helemaal niet gekozen kunnen worden met tab.

Dit kan opgelost worden door de filters met css :focused een omlijning te geven en de filters met goede html te bouwen waardoor ze te navigeren zijn met tab. De filters zijn deels met select en deels met javascript gemaakt. De select filters werken wel. Maar de javascript filters konden bijvoorbeeld met modal gebouwd worden ipv met javascript.

# JavaScript (volledig)

Ik heb Javascript uitgezet met  DevTools. In eerste instantie leek de website goed te werken zonder Javascript. Maar toen bleek dat de filters niet meer functioneerden. De filter zou alleen moeten kunnen werken met goede HTML, zodat deze niet onbruikbaar zijn zonder javascript.

Een ander groot probleem is dat de cookie popup niet geaccepteerd kon worden waardoor de website helemaal onbruikbaar was. Een oplossing hiervoor is dat als Autowereld een gebruiker zonder javascript de cookiepopup niet toont.


# Content/Ad blockers

Tijdens het gebruik van Ad Blockers werkte de site goed. Eventuele ongerelateerde advertenties werden correct geblokkeerd.