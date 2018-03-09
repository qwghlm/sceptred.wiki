## Roadmap

Things still to do...

### Renderer

* Better sea-handling - make allowance for land below sea-level
* Add debugger: https://github.com/mrdoob/three.js/blob/master/examples/webgl_buffergeometry.html#L39
* Add stitching between grid squares
* Add altitude-based coloring
    * http://gka.github.io/chroma.js/
* <s>Adaptive level-of-detail change https://threejs.org/docs/index.html#api/objects/LOD</s>
* Small things
    * Better sorting by distance

### Design/interface

* Add form controls/navigation
    * Use Riot? http://riotjs.com
    * Or https://github.com/infernojs/inferno
* Geolocation?
* Icon & Favicon
* Cross-browser testing: https://caniuse.com/#search=webgl
* Mobile test
* Make 
* Is Spectre the best CSS Framework?
* Check compatibility, older versions of ES, error handling for those that are not compatible
    * https://caniuse.com/#feat=webgl vs. http://kangax.github.io/compat-table/es6/
* Service workers?

### Backend

* Convert OS data files into Gob or similar binaries
    * walk through each folder https://golang.org/pkg/path/filepath/#Walk
    * Files can be one per major grid square: ~8MB per major square
    * save to Gob http://www.robotamer.com/code/go/gotamer/gob.html

* Optimisations:
    * Reduce precision from float to int: 40000 ints ~= 80kB per minor square
    * Chance to delete any that are just sea
    * Data files live on Git LFS https://git-lfs.github.com/

### Documentation

* Write README
    * Installation
    * Demo
    * List of integrations

### Testing

* Puppeteer testing for render layer
    * Split out unit & E2E tests
* Full mocks in client-side unit tests

### Deployment

* Remodel Docker so all dev and production is done through Docker(?)
https://semaphoreci.com/community/tutorials/how-to-deploy-a-go-web-application-with-docker
* More caching in Docker by adding proper Go package management? https://github.com/golang/dep
* Bundle static & binary files: 
    * https://stackoverflow.com/questions/13904441/whats-the-best-way-to-bundle-static-resources-in-a-go-program
    * https://stackoverflow.com/questions/30059122/deploying-golang-web-app-static-files-with-docker-container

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