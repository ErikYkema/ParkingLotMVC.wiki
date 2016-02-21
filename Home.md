Java Dojo Parking Lot https://github.com/ErikYkema/ParkingLotMVC

The project combines:
* Spring Autowiring
* Spring MVC/WebApp/JSP
* JUnit
* JDBC (with DerbyDB), Spring JPA 
* REST

And some minor stuff like:
* SLF/logging
* JAXB

Instructions:
* run the webapp with 
** maven clean (to force latest class versions to the deployable)
** maven tomcat7:run-war (includes running all tests...)
* point the browser to [http://localhost:8080](http://localhost:8080)
* go to the Admin page
** take note of the defined cars and their type and license plates.
* go to the home page, go to entrance. Drive into the parking lot with a car's license plate
* leave the parking lot by entering again the license plate, on the exit page. The page will tell you the cost of your stay in [PotCoins](https://en.wikipedia.org/wiki/PotCoin)
* try to park too many ELEC cars, or use an unknown licenseplate on entry or exit.
* check the usage and current totals totals in the admin page
* plain REST resources: are shown on the admin page