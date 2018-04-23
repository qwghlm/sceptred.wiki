# Roadmap/Milestones

## v0.0.15 Frontend improvements

* Fix `meta` bug
* Offload parsing to WebWorkers
    * https://github.com/webpack-contrib/worker-loader
* Adjust quality of tiles depending on distance from camera? https://threejs.org/docs/#api/objects/LOD
* UI fixes
    * Possible full-screen mode?
        * https://stackoverflow.com/questions/10672101/how-to-make-three-js-fullscreen
        * https://stackoverflow.com/questions/7130397/how-do-i-make-a-div-full-screen
    * Mouseover and other tweaks to drop-down keys
* Webapp tweaks
    * Add CORS https://echo.labstack.com/middleware/cors
    * HTTP redirect to HTTPS on prod https://www.owasp.org/index.php/HTTP_Strict_Transport_Security_Cheat_Sheet

## v0.0.16 Fully Progressive Webapp

* Get to fully progressive
    * Service workers to cache API responses?
        * https://michalzalecki.com/progressive-web-apps-with-webpack/
        * https://developers.google.com/web/fundamentals/primers/service-workers/
        * https://developer.mozilla.org/en-US/docs/Web/API/Service_Worker_API/Using_Service_Workers
    * Add a webapp manifest
        * Manifest's short_name will (not) be truncated when displayed on homescreen
        * https://medium.com/@firt/progressive-web-apps-on-ios-are-here-d00430dee3a7
    * Custom brand screen?
    * Address bar
    * `<noscript>` content?
* Re-assess with Lighthouse https://developers.google.com/web/progressive-web-apps/checklist

## v0.0.17 Better secret management

* Add integration with Google secrets storage https://cloud.google.com/kms/docs/store-secrets
* Move non-secret config into env:
    * Google Maps API keys
    * Raven/Sentry API keys

## v0.0.18 Performance

* Add memcache memory for data
    * https://cloud.google.com/appengine/docs/standard/python/memcache/
    * https://github.com/bradfitz/gomemcache

## v0.0.19 End to end testing & linting

* Add specific integration tests?
    * https://semaphoreci.com/community/tutorials/how-to-perform-integration-testing-on-go-applications-with-docker
    * https://medium.com/rv-data/go-database-integration-testing-with-docker-cb145b5f942c
    * https://hharnisc.github.io/2016/06/19/integration-testing-with-docker-compose.html
    * https://github.com/ory/dockertest
    * https://blog.couchbase.com/continuously-deploying-golang-application-using-travis-ci/
* A full Sauce run-through
* Add source maps for Sentry
* Lint/format everything!
    * `eslint` for Typescript
    * `go lint`/`go fmt` for Go
    * `black` for Python
* Improve Go coverage
   * Mock a failure for JSON parsing
   * Mock a database access failure
   * Turn on `PRODUCTION` for tests?

## v0.0.20 Get ready for the big-time

* Audit every file, check everything is working fine, and every line of code is there for a reason
* Move to a alpha-release (0.1.0-alpha)