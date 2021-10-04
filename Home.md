Welcome to the ICP_6_Web wiki!

In this  ICP, we demostrate about mashup application which uses api's for user recipe formation and venue recommendations.

We use foursquare API for venue search, so we sign up for the api and get the Client Id and secret.

![](https://github.com/RithinPaul-Stack/ICP_6_Web/blob/main/Documentation/Screenshot%20(319).png?raw=true)

In this step, we sign up for the edamam api and get the client id and client secret

![](https://github.com/RithinPaul-Stack/ICP_6_Web/blob/main/Documentation/Screenshot%20(320).png?raw=true)

In this step, search-recipe.component.ts file where the core logic and functionality is implemented is being demonstrated.

HttpClient module is imporetd here to make a REST API call via GET request.

![](https://github.com/RithinPaul-Stack/ICP_6_Web/blob/main/Documentation/Screenshot%20(321).png?raw=true)

Here we used three kinds of interfaces Venue Search Response, Recipe Search Response and Venue to modularize the functionality 

![](https://github.com/RithinPaul-Stack/ICP_6_Web/blob/main/Documentation/Screenshot%20(322).png?raw=true)

![](https://github.com/RithinPaul-Stack/ICP_6_Web/blob/main/Documentation/Screenshot%20(323).png?raw=true)


Here, getVenue is the function where the venue recommendation is taking place based on user input, here api calls are also being made using the above retrieved client id and secret with the corresponding end points provided

![](https://github.com/RithinPaul-Stack/ICP_6_Web/blob/main/Documentation/Screenshot%20(324).png?raw=true)

This is the landing page

![](https://github.com/RithinPaul-Stack/ICP_6_Web/blob/main/Documentation/Screenshot%20(325).png?raw=true)

![](https://github.com/RithinPaul-Stack/ICP_6_Web/blob/main/Documentation/Screenshot%20(326).png?raw=true)

This is the Search Recipe module page

![](https://github.com/RithinPaul-Stack/ICP_6_Web/blob/main/Documentation/Screenshot%20(327).png?raw=true)

Here we give the user input as Burger as the recipe and Dallas as the venue.

![](https://github.com/RithinPaul-Stack/ICP_6_Web/blob/main/Documentation/Screenshot%20(328).png?raw=true)

The result is being shown here, with the recipe preparation tips and respective venues where the item can be found.

![](https://github.com/RithinPaul-Stack/ICP_6_Web/blob/main/Documentation/Screenshot%20(329).png?raw=true)

![](https://github.com/RithinPaul-Stack/ICP_6_Web/blob/main/Documentation/Screenshot%20(330).png?raw=true)

![](https://github.com/RithinPaul-Stack/ICP_6_Web/blob/main/Documentation/Screenshot%20(331).png?raw=true)

Source Code: https://github.com/UMKC-APL-WebMobileProgramming/ICP6-RithinPaul-Stack/tree/main

Video Explanation: https://umsystem.hosted.panopto.com/Panopto/Pages/Viewer.aspx?id=57324505-6a02-4b19-b56e-adb7008a943b