By default four map pins are installed via the OSM plugin. 

If you are extending beyond four tours then you will need to also extend the OSM Plugin icon set. You can do this by adding new pin icons to the OSM Plugin folder within your WordPress installation (this should be done directly on the server). Pins we have used before (see [issue #82](https://github.com/edina/CuriousEdinburgh2/issues/82)) include:

* mic_orange_pinother_02.png ![orange pin](https://user-images.githubusercontent.com/925133/34111704-72d8148a-e402-11e7-90a9-df1fad192845.png)
* mic_pink_pinother_02.png ![pink pin](https://user-images.githubusercontent.com/925133/34111705-72f40546-e402-11e7-93db-79cfc7faf063.png)
* mic_purple_pinother_02.png ![purple pin](https://user-images.githubusercontent.com/925133/34111706-730e20f2-e402-11e7-9d2a-1ada5e1a383c.png)
* mic_brown_pinother_02.png ![brown pin](https://user-images.githubusercontent.com/925133/34111710-735dfba4-e402-11e7-8544-7ff555ad856a.png)
* mic_yellow_pinother_02.png ![yellow pin](https://user-images.githubusercontent.com/925133/34111709-73396320-e402-11e7-887c-81cfa186d1fc.png)
* mic_turquoise_pinother_02.png ![turquoise pin](https://user-images.githubusercontent.com/925133/34111707-73258d78-e402-11e7-8923-98c49989f676.png)
* mic_lightblue_pinother_02.png ![light blue pin](https://user-images.githubusercontent.com/925133/34111711-7391a562-e402-11e7-8f04-d263f8de5aca.png)
* mic_lime_pinother_02.png ![lime pin](https://user-images.githubusercontent.com/925133/34111712-73aae950-e402-11e7-9156-d9933cd5afd0.png)

For each new tour to be added to Curious Edinburgh the following need to be true:

* Posts MUST be in the appropriate category for the tour. 
* Posts MUST have a tour name and stop number defined in the field tour_stop
* Posts MUST have a location (lat,long).
* Posts MUST have a suitable map pin associated 
* Category for the new tour must be set to live (Tick Tour Status box)
* The posts (tour stops) must be published/live.
* The tour page must be live.
* The tour map page should be live.

The final stage of new tour creation is addition to the (web version) menu, and inclusion on the tours pages. 
