# Roadmap/Milestones

## v0.0.1: Basic functionality

* Add debugger if `debug` is set to true: https://github.com/mrdoob/stats.js
* Icon & Favicon
* Better detection script (use Modernizr's not Three's)
* Resize handler
* Puppeteer testing for render layer
    * Split out unit & E2E tests
* Full mocks in client-side unit tests
* Fix README

Goal: A high (>90%) test coverage of frontend

## v0.0.2: Improved backend

* Convert OS data files into Gob or similar binaries
    * walk through each folder https://golang.org/pkg/path/filepath/#Walk
    * Files can be one per major grid square: ~8MB per major square
    * save to Gob http://www.robotamer.com/code/go/gotamer/gob.html
* Optimisations:
    * Reduce precision from float to int: 40000 ints ~= 80kB per minor square
    * Chance to delete any that are 100% sea
    * Data files live on Git LFS https://git-lfs.github.com/

Goal: A high (>90%) test coverage of backend

## v0.0.3: Full frontend functionality

* Add form controls/navigation
    * Use Riot? http://riotjs.com
    * Or https://github.com/infernojs/inferno
    * Or https://preactjs.com
* Check frontend production size

## v0.0.4: Cross-browser tested

* Cross-browser testing on local machine including mobile
* Check compatibility, older versions of ES, error handling for those that are not compatible
    * https://caniuse.com/#feat=webgl vs. http://kangax.github.io/compat-table/es6/
    * Fallback for incompatible browsers

## v0.0.5: Deployable

* Remodel Docker so all dev and production is done through Docker(?)
https://semaphoreci.com/community/tutorials/how-to-deploy-a-go-web-application-with-docker
* More caching in Docker by adding proper Go package management? https://github.com/golang/dep
* Bundle binary files?
    * https://stackoverflow.com/questions/13904441/whats-the-best-way-to-bundle-static-resources-in-a-go-program
    * https://stackoverflow.com/questions/30059122/deploying-golang-web-app-static-files-with-docker-container

## v0.0.6: Integrations fully added

* Update Travis CI to be Docker-based so we are consistent throughout
* Sentry: add support for backend error tracking (plus possibly LogRocket?)
* Testing: Add Browserstack/Sauce support?
    * https://saucelabs.com/open-source
    * https://docs.travis-ci.com/user/sauce-connect/
    * https://docs.travis-ci.com/user/browserstack/

## v0.0.7 A better renderer

* Add stitching between grid squares
* Add altitude-based coloring
    * http://gka.github.io/chroma.js/

## v0.0.8 Fully progressive webapp

* Assess with Lighthouse https://developers.google.com/web/progressive-web-apps/checklist
    * Get to full progressive: service workers?

## v0.0.9 Documented

* Write README
    * Installation
    * Demo
    * List of integrations

## v0.0.10 Deployed in production

* Double-check 12F status
    * Better dependency management in Go
    * Check logging is satisfactory (Stackdriver logging)
* Analyze output JS code for bloat, unnecessary weight
* Use nginx not Golang for webapp?
* Deploy to a server as a demo on Google App Engine (as a custom Docker image)
* Add test to fail if non-production code deployed

## v0.0.11 Polish rough edges 

* Better sea-handling - make allowance for land below sea-level
* Misc small things
    * Better sorting by distance on camera
* Geolocation?

## v0.0.12 Get ready for the big-time

* Audit every file, check everything is working fine, and every line of code is there for a reason
* Move to a alpha-release (0.1.0-alpha)