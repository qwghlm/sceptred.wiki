# Roadmap/Milestones

## v0.0.2: Improved backend

* Fix JS unit tests
* Update Travis unit tests to ignore test file
* Remove files from Git LFS (too expensive) and move to S3. Add install.sh script

Goal: A high (>90%) test coverage of backend

## v0.0.3: Full frontend functionality

* Add form controls & navigation
    * Let's try https://preactjs.com
    * https://engineering.linkedin.com/blog/2018/03/how-we-built-the-same-app-twice-with-preact-and-glimmerjs
    * https://dominicstpierre.com/how-to-start-with-typescript-and-preact-a9ea3e0ba4dc
* Check frontend production size

## v0.0.4: Cross-browser tested

* Cross-browser testing on local machine
    * **Desktop:** Chrome, Firefox, Safari, Edge, IE11, Opera(?)
    * **Mobile:** iOS, Chrome Mobile, Firefox Mobile, UC Browser
* A less crappy/convoluted way of getting Modernizr in
    * https://github.com/TypeStrong/ts-loader/issues/239#issuecomment-271986011
* Fix Stats by directly importing https://github.com/mrdoob/stats.js/blob/master/src/Stats.js
* Check compatibility and error handling for those that are not compatible
    * IE10, Opera Mini, Android Browser

## v0.0.5: Deployable

* Double-check Docker deployment still works
* Remodel Docker so all dev and production is done through Docker
https://semaphoreci.com/community/tutorials/how-to-deploy-a-go-web-application-with-docker
* More caching in Docker by adding proper Go package management? https://github.com/golang/dep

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

* Add stitching between grid squares
* Add altitude-based coloring
    * http://gka.github.io/chroma.js/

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