# Roadmap/Milestones

## v0.0.16 Fully Progressive Webapp

* Get to fully progressive
    * Service workers to cache API responses?
        * https://michalzalecki.com/progressive-web-apps-with-webpack/
        * https://developers.google.com/web/fundamentals/primers/service-workers/
        * https://developer.mozilla.org/en-US/docs/Web/API/Service_Worker_API/Using_Service_Workers
    * Fix SVG crappiness
    * Build out icons
    * Test https://developers.google.com/web/tools/chrome-devtools/progressive-web-apps
    * Check on an actual Android emulator?
* Re-assess with Lighthouse https://developers.google.com/web/progressive-web-apps/checklist
* Custom brand screen?

## v0.0.17 Better secret management

* Add integration with Google secrets storage https://cloud.google.com/kms/docs/store-secrets
* Move non-secret config into env:
    * Google Maps API keys
    * Raven/Sentry API keys

## v0.0.18 Performance & misc bugfixes

* Offload parsing to WebWorkers
    * https://github.com/webpack-contrib/worker-loader
* HSTS header not working over HTTP
* CORS header not working either
* Add memcache memory for data
    * https://cloud.google.com/appengine/docs/standard/python/memcache/
    * https://github.com/bradfitz/gomemcache

## v0.0.19 End to end testing & linting

* Write TS client-side tests
* Better tests on server side (enable production to get coverage up?)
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