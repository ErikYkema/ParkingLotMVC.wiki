Java Dojo Parking Lot https://github.com/ErikYkema/ParkingLotMVC

The project combines:
* Spring Autowiring
* Spring MVC/WebApp/JSP
* JUnit
* JDBC (with DerbyDB), Spring JPA 
And some minor stuff like:
* SLF/logging

Instructions:
* run the webapp with -- maven clean (to force latest class versions to deployable) -- maven tomcat7:run-war (includes running all tests...)
* point the browser to [http://localhost:8080](http://localhost:8080)
* go to the maintenance page
(* setup and fill the database with cars/license plates and parking lot properties)
(* check the list of setup data at the maintenance page.)
* go to the home page, go to entrance. Drive into the parking lot with a car's license plate
** BAR and BAZ are unknown, ELEC generates a licenseplate with a random number, ELEC1, ELEC2, ELEC3 are electrical cars too.
* leave the parking lot by entering again the license plate, on the exit page. The page will tell you the cost of your stay in [PotCoins](https://en.wikipedia.org/wiki/PotCoin)
* check the usage and current totals totals in the admin page
* plain REST resources: are shown on the admin page
