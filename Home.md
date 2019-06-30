# AdPage App

De AdPage app is een school opdracht om een app te ontwikkelen in xamarin voor twee platformen. Ik heb zelf gekozen voor de platformen iOS en Android.

## Opzetten van de tests

Om de intergratie tests succesvol te kunnen afronden is het nodig om wat data in te vullen. In het project AdPage.UnitTest/LoginViewModelTests.cs moeten de credentials van app.fastpages.io ingevuld worden in LoginSuccessTest.

Ook in AdPage.UnitTest/ProjectsViewModelTests.cs moet een token worden ingevuld. Dit moet een valide api token zijn van de fastpages api (te verkrijgen via de login api call) https://app.fastpages.io/api/doc

## Requirements 
| Dotnetcore |  2.2.3 |
|------------|---|
| iOS        | iPhone XR 12.2  |
| Android    | Nexus 5x API level 27  |

Stappen voor het opzetten van het project

* Api is beschikbaar op https://app.fastpages.io/api (documentatie op https://app.fastpages.io/api/doc)
* Als package manager is nuget gebruikt download alle packages
* Vervolgens run de configuratie van Android of iOS voor het opstarten van de app
* Unit tests kunnen staan in AdPage.UnitTest lees de stappen hierboven benoemd voor het opzetten van de tests

## CI

Als CI is bitrise.io gebruikt. Aangezien bitrise.io instelbaar is hun controlepaneel beschrijf ik hier wat voor stappen ik heb ondernomen.

* bitrise.io trigger op basis van push op master
* bitrise.io download alle nuget packages
* bitrise.io runt alle tests
* bitrise.io runt vervolgens de fastlane.tools automation 
* bitrise.io stuurt een notification naar mij over of de stappen geslaagd zijn of niet