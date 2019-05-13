Welcome to the Challenge-optimiser wiki!
PROJECT:	Business Challenge optimiser
VERSION: 	1.0	


This document will entail all the necessary information to successfully implement the given project.
It is divided in two parts; the functional documentation which describes what it is our team is building and the technical documentation, which describes how our program will be build.

CONTENTS
1	DOCUMENT PROPERTIES	2
1	FUNCTIONAL DOCUMENTATION	3
1.1	Project Scope	3
1.2	Real World	3
1.3	Entity Relationship model (ER)	4
1.4	Entitty Relationship diagram (ERD)	5
2	TECHNICAL DOCUMENTATION	5


 
1	DOCUMENT PROPERTIES

PROPERTIES AT THE START OF THE DOCUMENT
Authors	Bernard Berlamont
Date	26 feb 2019

HISTORY
Date	Version	Author	Description
26 februari 2019	1.0	Bernard Berlamont	Functional Documentation
			
			
			
			
			
			
			
			
			
			
			
			
			

ACTUAL STATUS
Status	Draft

 

1	FUNCTIONAL DOCUMENTATION
This section describes what the software will do we are building.
1.1	Project Scope
Context: in the course ‘Databases, Statistiek en netwerkmodellering’ teams work together to deliver a project based on a relational database starting from a given business case. 
1.1.1	PROJECT JUSTIFICATION
Het structureren en visualiseren van uitdagingen en leerdoelen die bij de bijhorende modules horen.
1.1.2	PROJECT SCOPE
Voor elke les moeten we 4 uitdagingen volbrengen en deze uitdagingen worden gekoppeld aan leerdoelen. Meerdere leerdoelen van verschillende vakken kunnen gehaald worden met slechts een uitdaging, dus wij zullen en programma ontwikkelen die dit alles structureert en weergeeft welke uitdagingen bij welke vakken en bij welke leerdoelen horen, en ook tot welk semester deze behoren.
1.1.3	NOT IN SCOPE
We hoeven geen uitdagingen van andere klasgenoten te gebruiken. De database is slechts voor 1 persoon, niet voor andere klasgenoten.
1.1.4	PROJECT SUCCESS HABITA
•	Overzicht van welke leerdoelen en uitdagingen er voor de modules van een bepaald semester nog moeten gehaald worden.
•	Visualisatie van de aangevinkte leerdoelen bij eventueel verschillende modules die bij de uitdagingen behaald zijn.
1.1.5	PROJECT DELIVERABLES
On regular base this Specification ‘lastenboek” will be updated on Github:
-	Progress reports
-	Issue reports
-	Meeting notes
-	

1.2	Real World
Deze database zal de uitdagingen, de leerdoelen, de modules,… bevatten. Indien de student steeds ingeeft wat hij of gedaan heeft of nog moet doen gaat het rgramma van start.
Er wordt een databasemodel gemaakt om bij te houden welke leerdoelen in welke modules worden gevraagd. Ook zal dit vinkjes bevatten bij uitdagingen die voor een bepaald leerdoel in aanmerking komen.
Ook als een student een uitdaging samen met een medestudent maakt, zal dit gemarkeerd worden. Zodat je niet meer hoeft te tellen zal de database voor jou bijhouden hoeveel uitdagingen je nog moet doen en hoeveel er al gemaakt zijn. Indien je leerdoelen niet gehaald hebt, zal dit meegegeven worden. Indien je deze gemaakt hebt geef je dit aan en vinkt de database de behaalde leerdoelen aan. Ook zoekt het welke leerdoelen bij een bepaalde uitdaging passen indien je dit nog niet weet.

1.3	ENTITY RELATIONSHIP MODEL (ER)
1.3.1	THE MODEL
 
Source of the figure: https://www.lucidchart.com/invitations/accept/d68dcd95-05b4-4c4f-8e6f-d234758429ac 

1.3.2	DESCRIPTION OF THE ER
Het programmatje zal minstens een van de aangevinkte factoren bevatten. Deze factoren zijn uitdagingen, leerdoelen, modules en semesters.
Er zijn 4 uitdagingen per module, de student hoeft deze niet allemaal te maken om geslaagd te zijn voor de richting Netwerkeconomie. Als er een leerdoel niet gehaald is, wordt er een punt van de totale 20 punten van een module afgetrokken, dus de student krijgt door middel van uitdagingen de kans om deze leerdoelen alsnog te behalen.
Er zijn 5 verschillende modules en 2 semesters. Aan elk leerdoel is een module gelinkt. De leerdoelen worden steeds beschrijven en behoren tot een bepaalde module.
1.4	ENTITTY RELATIONSHIP DIAGRAM (ERD)

 

2	TECHNICAL DOCUMENTATION


