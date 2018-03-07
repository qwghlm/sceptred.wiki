## Roadmap

Things still to do...

### Frontend

* Make frontend fully dynamic & reactive according to camera frustrum
* Add debugger: https://github.com/mrdoob/three.js/blob/master/examples/webgl_buffergeometry.html#L39
* Add form controls/navigation
* Add stitching of grid squares
* Add altitude-based coloring?
* Adaptive resolution change
* Service workers?

### Backend

* <s>Add caching to dynamic endpoint</s>
* Convert OS data files into Gob or similar binaries
    * Reduce precision from float to int: 40000 ints ~= 80kB per minor square
    * Files can be one per major grid square: ~8MB per major square
    * Chance to delete any that are just sea
    * Data files live on Git LFS?

### Testing

* Better coverage of main app: split render layer and math layer, perhaps?
* Puppeteer testing for render  layer
* Proper mocks to split testing out

### Deployment

* Remodel Docker so all dev and production is done through Docker(?)
* More caching in Docker by adding proper Go package management?

### Integrations

* Update Travis CI to be Docker-based so we are consistent throughout?
* Sentry: add support for backend error tracking (plus possibly LogRocket?)
* Testing: Add Browserstack/Sauce support?

### Production

* Double-check 12F status
* Deploy to a server as a demo on Google App Engine (as a custom Docker image)
* Use nginx not Golang for webapp?
* Add test to fail if non-production code deployed

### Design/interface

* Icon & Favicon
* Cross-browser testing
* Mobile testing
* Is Spectre the best CSS Framework?

### Documentation

* Write README
