Welcome to the clueRide-angular wiki!

Here are the broad classes of users for the applications:

![users-and-apps](https://github.com/jettmarks/clueRide-angular/blob/master/cluerideDocs/users-and-apps.png)

Here are the dependencies amongst the modules found in this repo:

![moduleDependencies](https://github.com/jettmarks/clueRide-angular/blob/master/moduleDependencies.png)

# Components
## Front-end
Shown in blue.
* `clueride` - The front-end for the Game Client.
* `crMain` - The front-end for the Network Editor.
## Back-end
* `crCore` - shared pieces between the two front-ends.
* 
*NOTE: At this time, persistent storage is implemented with JSON-formatted text files which are loaded into memory at server start-up.  As the data grows, this will move toward a PostGRESQL database with Geospatial extensions.*

# Other dependencies
## Bootstrappy Front-end
* [Angular-JS](https://angularjs.org/)
* [Angular UI Bootstrap](https://angular-ui.github.io/bootstrap/) (Bootstrap for Angular)
* [Mobile Angular UI](http://mobileangularui.com/) - Mobile tools
## Maps
* [Leaflet](http://leafletjs.com/) - Drawing Maps
* [Leaflet Angular](http://angular-ui.github.io/ui-leaflet/#!/) - Angular directives wrapping Leaflet
