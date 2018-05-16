### May 16th 2018:
* Finished an early implementation of the skin picker. Users can click on the dropdown and select from a number of skins. The skins are sorted by rarity, and are color coded for the most part. The dropdown is fairly large due to the sheer amount of skins available for each gun, so in the future it would be nice to be able to scroll through the skins instead.

<p align="center"><img align="center" src="https://user-images.githubusercontent.com/6385983/40134841-9987964e-5911-11e8-9b01-77bf7eb748a1.png" alt="weapon page" height="400px"></p>


### May 15th 2018:
* Fixed the way that the table works and sorts. Now, when you click on a table header, it will sort ascending first, then descending. Also, a default sort method is applied to the table. This makes it easier to read the table when multiple values of the same sort method are the same. For example, if 10 different guns have the same damage, they will then be sorted alphabetically by name (the `defaultSort`).
* Created the `unCamelCase` pipe to help change keys like `fireRate` to "fire Rate".
* Moved all models to `app/models/`

### May 14th 2018:
Early implementation of the weapon page. Shows the stats and description of the gun. The dropdown will be to select skins to view (not currently implemented). Its kinda ugly at the moment, but it works. Fixed the querying to be in a place where I think it will be okay for a bit.

<p align="center"><img align="center" src="https://user-images.githubusercontent.com/6385983/40031613-84e8c0d6-57be-11e8-9538-07ddf1b52360.png" alt="weapon page" width="75%" height="75%"></p>

### May 13th 2018:
Put the weapon type into a tabular view, also fixed the querying, although I still think it can be done better. Need to look into caching the data you already have to that my servers don't get slammed with requests.

<p align="center"><img align="center" src="https://user-images.githubusercontent.com/6385983/39998343-c9e58a4a-5753-11e8-8891-f313bd684735.png" alt="tab view for weapons" width="75%" height="75%"></p>

### May 12th 2018:
Put the table view into its own component. Working on individual weapon pages soon.

### May 10th 2018:
Created a table view for weapons and added font-awesome.

<p align="center"><img align="center" src="https://user-images.githubusercontent.com/6385983/39871893-44a086e0-5434-11e8-93e0-a18d58eae45c.png" alt="early table view" height="75%" width="75%" ></p>

### May 8th 2018:
Created wiki pages refining the database schema and explaining the file naming convention for skins. Also made a cool logo for the project. Could use a little more editing, theres a little too much shadow. The artwork is straight from the game. 

<p align="center"><img src="https://user-images.githubusercontent.com/6385983/39795143-297f5436-531c-11e8-858f-4c336a5b1cfa.png" height=200px" width="200px"/></p>

### May 7th 2018: 
Changed flexbox to css grid. Trying to get everything lined up.

### May 6th 2018: 
Populated the database with gun statistics and skin information. Cards now show a picture of the gun along with its name and category. Also implemented queries, although I don't think its implement properly quite yet. Also ditched material bootstrap for a theme off of bootswatch.com called [Materia](https://bootswatch.com/materia/).

<p align="center"><img align="center" src="https://user-images.githubusercontent.com/6385983/39703344-cb772414-51d5-11e8-998c-28e487f42512.png" alt="Early guns page mockup" height="75%" width="75%" ></p>

### May 5th 2018: 
Set up the work station. Started the project and taking my time to learn the environment. Trying to pick a CSS framework.