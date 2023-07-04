# Hidde de Vries
## Toegankelijkheids expert

## Dialog Dilemma's

Hidde:
* Front end developer
* Freelance, mozilla en w3c
* hidde.blog

tip neem een blog

## Presentatie

Content is linear.
Nu liggen allemaal elementen over elkaar.

Popup en dialog element zijn upcoming en klaar om te gebruiken.

Termen:
* Modal vs non-modal
* Modal:Een element dat modal is het enige waar je interactie mee kan hebben.
* Voorbeeld cookies, schermvullende popups zouden modal moeten zijn anders krijg je problemen.

Niet modal een share popop, een popup waar je dismiss kan gebruiken, widgets.

Een modal element is drastisch, want de gebruiker kan alleen dit doen

Light vs Explicit dismiss.
Light als het elment automatisch verstopt als je op een knop klickt.

z-index vs toplayer:
* met z index kan je elementen overelkaar plaatsen. Zo krijg je laagjes. 
* met top weet je zeker dat het bovenop ligt. Het zit boven alles. 
* voorbeelden, full screen, dialog en popovers

Backdrop is een laag achter een element.
Toplayers hebben standaard een backdrop. ::bakdrop.

Keyboard focus trap. Soms wil je dat gebruikers niet weg gaan tabben. dit is altijd tijdelijk. voorbeeld is een kalender.

Dialog is een element waar een gebruiker een interactie mee heeft. Wil je verder gaan ja of nee. 

Bij modal is de focus binnen de content, bij non modal kan je ook erbuitn komen.
modal heeft een top layer, non modal niet.
Modal heeft een escape, non modal niet.

Dialog element krijg sementics. je kan ook een div een rol dialog meegeven. 
div popover is een attr. Als je het toevoegt krijgt het een aantal dingen. dit doe je voor elementen die bovenelkaar zitten. je krijgt geen semantics. 
popover wordt gebruikt als datapicker, tooltips.

Opover buiten content, en heeft een topover.

dialog heeft veel browser support net als details en summary.
popover is nog nergens ondersteund. je kan het in chrome wel testen met experimentals. 

anchor positioning.
disclosure widgets.
aria controls.
aria expanded.

open ui.
een groep die html elementen maakt die developers kunnen stylen of mee bouwen. 

styles are hints.