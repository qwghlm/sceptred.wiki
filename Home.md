Welcome to the sceptred wiki!

## Roadmap

Things still to do...

### Frontend

* Make frontend fully dynamic & reactive
* Add debugger if need be https://github.com/mrdoob/three.js/blob/master/examples/webgl_buffergeometry.html#L39
* Add altitude-based coloring?
* Adaptive resolution

### Backend

* <s>Add caching to dynamic endpoint</s>
* Convert OS data files into Gob or similar binaries
    * Reduce precision from float to int
    * Files can be one per major grid square
    * Chance to delete any that are just sea
    * Data files live on Git LFS?

### Testing

* Better coverage of main app (once we modularise other stuff too)
* Proper mocks for testing

### Deployment

* Remodel Docker so all dev and production is done through Docker(?)
* More caching in Docker by adding proper Go package management?

### Integrations

* Update Travis CI to be Docker-based so we are consistent throughout?
* Dependabot/Snyk?
* Sentry: add support for backend error tracking (plus possibly LogRocket?)
* Testing: Add Browserstack/Sauce support?

### Production

* Double-check 12F status
* Deploy to a server as a demo on Google App Engine (as a custom image)
* Use nginx not Golang for webapp?
* Add test to fail if non-production code deployed

### Design/interface

* Favicon
* Cross-browser testing
* Is Spectre the best CSS Framework? Is there something less opinionated?

### Miscellaneous

* Service workers?
* Write README
