# Roadmap/Milestones

## At an undetermined version

* Fix typing issue for Trackball

## v0.0.6: Integrations fully added

* Fix testing so that only a small test DB is downloaded in Travis
* Sentry: Add support for error tracking both in backend and frontend
    * https://github.com/getsentry/raven-go
    * https://docs.sentry.io/clients/javascript/install/
* Testing: Add Browserstack/Sauce support?
    * https://saucelabs.com/open-source
    * https://docs.travis-ci.com/user/sauce-connect/
    * https://docs.travis-ci.com/user/browserstack/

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