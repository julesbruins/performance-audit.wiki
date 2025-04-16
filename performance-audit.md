# Web Vitals metrics
Een ieder heeft te maken met verschillende apparaten, situaties, bundels etc. Het is belankgrijk dat echter de website snel is.

Een goede website voldoet onder andere aan de 'Web Vitals metrics'.
* loading performance: largest contentful paint (LPC)
* interactivity: interaction to next paint (INP)
* visual stability: cumulative layout shift.

Met de volgende drie testen kunnen je helpen performance te verbeteren.
Ik heb mijn [oude middelbare school](https://www.veluwscollege.nl/walterbosch/) getest. 



## 1) lighthouse test

<img width="569" alt="Screenshot 2025-04-15 at 17 31 17" src="https://github.com/user-attachments/assets/fed64754-8f8e-428a-9837-1e9468d7a910" />

### diagnostics:
* Largest Contentful Paint element (-5,930ms):
_Meet hoelang het duurt tot dat de content in de viewport is gerenderd op het scherm. Dus tot wanneer het zichtbaar is voor gebruikers._

* avoid large layout shifts (2 layout shifts found):
_Let op de de invloed van een verandering in grootte of positie van een element op de pagina van de content er omheen._

* Serve images in next-gen formats (potential savings of 1,149 KiB):
_De afbeelding formaten 'WebP' en 'AVIF' zijn sneller te downloaden en lager in data gebruik._

* Reduce unused CSS (potential savings of 140 KiB):
_Probeer ongebruikte CSS te verwijderen._

* Efficiently encode images (potential savings of 40 KiB):
_Berekent of je afbeeldingen niet beter kunt optimaliseren._

* Image elements do not have explicit width and height:
_afbeeldingen hebben geen vaste hoogte en breedte_


### passed audits:
* defer offscreen images:
_Afbeeldingen worden pas geladen nadat de belangrijke bronnen zijn ingeladen, dit om de tijd tot interactie te verkorten._

* minify CSS:
_Schrijf geen overbodige / dubbele CSS._

* enable text compression:
_Tekstgebaseerde bronnen moeten met compressie (gzip, deflate of brotli) worden aangeboden om het totale aantal netwerkbytes te minimaliseren._

* avoid multiple page redirects:
_Vermijd meerdere pagina omleidingen._

* use HTTP/2:
_HTTP/2 bedient de bronnen van je pagina sneller en met minder gegevens die over de draad gaan._


### verschil desktop en mobile
Zoals te zien is de score een stuk hoger. Er zijn 2 extra passed audits. Verder zijn er maar 3 rode diagnostics, terwijl dit bij mobile een hele waslijst aan rode alleen al was. De overeenkomsten van de diagnostics zijn de 'serve images in next-gen formats', 'eliminate render-blocking resources' & 'efficiently encode images'.

<img width="536" alt="Screenshot 2025-04-15 at 18 46 41" src="https://github.com/user-attachments/assets/a9975546-2019-43a5-9989-34f9a2affe64" />



## 2) PageSpeed Insights
<img width="721" alt="Screenshot 2025-04-15 at 18 52 05" src="https://github.com/user-attachments/assets/e74e6fb0-5097-472c-984b-26025bdc92d0" />
<img width="723" alt="Screenshot 2025-04-15 at 18 52 18" src="https://github.com/user-attachments/assets/b31d4b1d-4b01-4d85-9ddd-d5a950e75493" />

Grofweg gezien zijn inderdaad de testresultaten hetzelfde. De mobile is weer een stuk lager en trager dan de dekstop versie. De pagespeed performance ligt wel iets lager nog dan de lighthouse test. Dezelfde punten kwamen verder naar voren. 



## 3) WebPageTest
[Link naar de eerste Waterfall chart](https://www.webpagetest.org/result/250415_AiDc5G_E9H/1/details/#waterfall_view_step1)

In de grafiek lees je per onderdeel af hoelang het duurt voordat deze ingeladen is en ook wat de volgorde is (van boven naar beneden). Verder kun je ook aflezen dat er pas gerenderd wordt bij ongeveer 4.5 seconden. Het volledig inladen van de content duurt zelfs tot 11 seconden. 
