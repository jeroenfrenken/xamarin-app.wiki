# AdPage App

De AdPage app is een school opdracht om een app te ontwikkelen in xamarin voor twee platformen. Ik heb zelf gekozen voor de platformen iOS en Android.

## Opzetten van de tests

Om de intergratie tests succesvol te kunnen afronden is het nodig om wat data in te vullen. In het project AdPage.UnitTest/LoginViewModelTests.cs moeten de credentials van app.fastpages.io ingevuld worden in LoginSuccessTest.

Ook in AdPage.UnitTest/ProjectsViewModelTests.cs moet een token worden ingevuld. Dit moet een valide api token zijn van de fastpages api (te verkrijgen via de login api call) https://app.fastpages.io/api/doc