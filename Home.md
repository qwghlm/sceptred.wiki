Welcome to the sceptred wiki!

## Roadmap

Things still to do...

### Frontend

* Make frontend fully dynamic & reactive
* Add debugger if need be https://github.com/mrdoob/three.js/blob/master/examples/webgl_buffergeometry.html#L39


### Backend

* <s>Add caching to dynamic endpoint</s>
* Convert OS data files into Gob or similar binaries
** Reduce precision from float to int
** Files can be one per major grid square
** Chance to delete any that are just sea
** Data files live on Git LFS?

### Deployment

* Remodel Docker so all dev and production is done through Docker
* Update Travis CI to be Docker-based?

### Production

* Double-check 12F status
* Deploy to a server as a demo on Google App Engine (as a custom image)

### Design/interface

* Favicon

### Misc

* Add altitude-based coloring?
* Change resolution/stream bandwidth
* Service workers?
* Cross-browser testing
* Better coverage of main app (once we modularise other stuff too)
* Is Spectre the best CSS Framework? Is there something less opinionated?
* Proper mocks for testing
* Add Browserstack/Sauce support to Travis
* Move dev inside Docker?
* More caching in Docker by adding proper package management
* Use nginx not Golang for webapp?

