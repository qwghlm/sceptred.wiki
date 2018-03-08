## Roadmap

Things still to do...

### Frontend

* A nice-to-have would be better sorting by distance
* Add the sea to this
    * Initial makeweight: do not show any points < 0m, add in a standard plane
    * Make allowance for land below sea-level? 
* Add debugger: https://github.com/mrdoob/three.js/blob/master/examples/webgl_buffergeometry.html#L39
* Add form controls/navigation
    * Use Riot? http://riotjs.com
    * Or https://github.com/infernojs/inferno
* Add stitching between grid squares
* Add altitude-based coloring?
    * http://gka.github.io/chroma.js/
* <s>Adaptive level-of-detail change https://threejs.org/docs/index.html#api/objects/LOD</s>
* Compatibility/older versions of ES
* Service workers?

### Backend

* Convert OS data files into Gob or similar binaries
    * Reduce precision from float to int: 40000 ints ~= 80kB per minor square
    * Files can be one per major grid square: ~8MB per major square
    * Chance to delete any that are just sea
    * Data files live on Git LFS?

### Design/interface

* Icon & Favicon
* Cross-browser testing: https://caniuse.com/#search=webgl
* Mobile testing
* Is Spectre the best CSS Framework?

### Documentation

* Write README
    * Installation
    * Demo
    * List of integrations

### Testing

* Better coverage of main app: split render layer and math layer, perhaps?
* Puppeteer testing for render layer
* Proper mocks to split testing out

### Deployment

* Remodel Docker so all dev and production is done through Docker(?)
* More caching in Docker by adding proper Go package management?

### Integrations

* Update Travis CI to be Docker-based so we are consistent throughout
* Sentry: add support for backend error tracking (plus possibly LogRocket?)
* Testing: Add Browserstack/Sauce support?

### Production

* Analyze output JS code for bloat, unnecessary weight
* Deploy to a server as a demo on Google App Engine (as a custom Docker image)
* Double-check 12F status
    * Better dependency management in Go
    * Check logging is satisfactory (Stackdriver logging)
* Use nginx not Golang for webapp?
* Add test to fail if non-production code deployed