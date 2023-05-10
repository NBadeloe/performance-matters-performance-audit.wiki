# pagespeed insights results

PageSpeed ​​Insights (PSI) rapporteert over de gebruikerservaring van een pagina op zowel mobiele als desktopapparaten en geeft suggesties over hoe die pagina kan worden verbeterd.


# Metrics en hoe dit verbeterd kan worden

Vroeger werden webprestaties gemeten met de load-gebeurtenis. De load-gebeurtenis wordt geactiveerd wanneer de hele pagina is geladen, inclusief alle afhankelijke bronnen zoals stylesheets, scripts, iframes en afbeeldingen. Dit in vergelijking tot DOMContentLoaded, dat wordt geactiveerd zodra de DOM-pagina is geladen, zonder te wachten tot de bronnen volledig zijn geladen.

Om ervoor te zorgen dat de statistieken relevant zijn voor gebruikers, heeft Google dit gekaderd in rond een paar belangrijke vragen:

* Gebeurt het?
Is de webstite gestart? Heeft de server gereageerd?
* Is het nuttig? 
Is er voldoende inhoud weergegeven zodat gebruikers ermee kunnen omgaan?
* Is het bruikbaar?
 Kunnen gebruikers interactie hebben met de pagina of verspringt het?
* Is het fijn te gebruiken?
 Zijn de interacties soepel en natuurlijk, vrij van vertraging en onderberkingen?


# Largest Contentful Paint (LCP)
De Largest Contentful Paint is score die verteld hoe snel de grootste elementen van een pagina inladen. Het wordt gementen door de tijd bij te houden tot het element ingeladen is. 4.0 seconde is de basis maar je wilt streven naar een inlaad tijd van 2.5 sec.
![image](https://github.com/NBadeloe/performance-matters-performance-audit/assets/48018083/06e2d657-e04e-40d0-b358-abc21f1de5ed)



# Cumulative Layout Shift (CLS) 
De Cumulative Layout Shift (CLS) is een score op basis van de tijd die er nodig is om de gehele website in te laden. Het is pas volledig in geladen als er geen content shifts meer zijn.
![image](https://github.com/NBadeloe/performance-matters-performance-audit/assets/48018083/a1056ec5-56f9-40f6-b191-92d06b0f99f2)

# First Contentful Paint (FCP)
De First Contentful Paint (FCP) wordt gemeten op basis van de waargenomen laadsnelheid. Dit kan je meten door de tijd bij te houden van het eerst ingeladen dom element.
![image](https://github.com/NBadeloe/performance-matters-performance-audit/assets/48018083/59af37c1-fd6d-41f5-9463-34ea18a6a00b)


# Speed Index (SI)
De Speed Index (SI) meet hoe snel de inhoud ingeladen wordt op een pagina
![image](https://github.com/NBadeloe/performance-matters-performance-audit/assets/48018083/95e60c8d-c876-4c99-b2c0-4c02492a18f1)

# Total Blocking Time (TBT)
De Total Blocking Time (TBT) meet de tijd dat de gebruiker de pagina niet kan gebruiken.
![image](https://github.com/NBadeloe/performance-matters-performance-audit/assets/48018083/36380c3f-977a-4c25-b83d-f302d02c20df)


Bron:
[https://pagespeed.web.dev/analysis/https-www-uniqlo-com-eu-en-home/w9jjpkg0at?form_factor=mobile](https://pagespeed.web.dev/analysis/https-www-uniqlo-com-eu-en-home/w9jjpkg0at?form_factor=mobile)
