# Roadmap/Milestones

## At an undetermined version

* Fix typing issue for Trackball

## v0.0.5: Deployable

* Add proper fatal error for lack of database
* Get rid of `SRCPATH` variable
* Remodel Docker so all dev and production is done through Docker
    * https://semaphoreci.com/community/tutorials/how-to-deploy-a-go-web-application-with-docker
    * https://medium.com/statuscode/golang-docker-for-development-and-production-ce3ad4e69673
* More caching in Docker by adding proper Go package management
    * https://github.com/golang/dep
    * https://dev.to/craigchilds94/hot-reloading-go-programswith-docker-glide--fresh
* Add a docker-compose file to make config easier?
    * https://www.surenderthakran.com/articles/tech/dockerized-development-and-production-environment-golang
    * https://medium.com/@McMenemy/godorp-docker-compose-for-development-and-production-e37fe0a58d61
* Make into a multi-stage build?
    * https://docs.docker.com/develop/develop-images/multistage-build/#use-multi-stage-builds
* Get rid of `npm run serve` command

## v0.0.6: Integrations fully added

* Update Travis CI to be Docker-based so we are consistent throughout
* Sentry: add support for backend error tracking (plus possibly LogRocket?)
    * Update Go code to properly log errors
* Testing: Add Browserstack/Sauce support?
    * https://saucelabs.com/open-source
    * https://docs.travis-ci.com/user/sauce-connect/
    * https://docs.travis-ci.com/user/browserstack/
* E2E tests, either here or using Puppeteer

## v0.0.7 A better renderer

* Add altitude-based coloring
    * http://gka.github.io/chroma.js/
* Add stitching between grid squares
* Better error handling on frontend - fix bad searches etc.
* Check UX on repeated searches
* Don't show canvas until search is initiated?

## v0.0.8 Fully progressive webapp

* Assess with Lighthouse https://developers.google.com/web/progressive-web-apps/checklist
    * Get to full progressive: service workers?

## v0.0.9 Documented

* Write README
    * Architecture
    * Installation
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