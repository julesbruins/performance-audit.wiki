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