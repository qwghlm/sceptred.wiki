# Roadmap/Milestones

## v0.0.14 Move Datastore

* Double-check how empty strings are stored in MongoDB, try again
* Move datastore from Mongo to Google Datastore? May have to be a total reinstall (but that's OK)
    * https://cloud.google.com/datastore/docs/datastore-api-tutorial
    * https://cloud.google.com/docs/authentication/production
    * https://cloud.google.com/datastore/docs/tools/datastore-emulator
    * https://cloud.google.com/datastore/docs/export-import-entities
* Create mocks and a server-side testing environment
    * https://github.com/GoogleCloudPlatform/google-cloud-go/issues/409

### Sanity check

* Update/delete `install.sh`
* Do a complete reinstall of the repo from scratch and see where that leads us
* Add DB build to README
* Build mocks for DB in tests

## v0.0.15 Frontend improvements

* Definite improvements
    * Move colour function to library, rather than reinstantiating for each tile
    * Offload parsing to WebWorkers
    * Adjust quality of tiles depending on distance from camera? https://threejs.org/docs/#api/objects/LOD

* UI fixes
    * Split out form elements from main app
    * Accessibility: add keys to autocomplete menu
    * Possible full-screen mode? https://stackoverflow.com/questions/10672101/how-to-make-three-js-fullscreen

* Leaner CSS?
    * https://picturepan2.github.io/spectre/getting-started.html#custom
    * https://github.com/picturepan2/spectre/blob/master/src/spectre.scss

* Leaner JS?
    * Test again with JS size analysis

* Webapp tweaks
    * Add CORS https://echo.labstack.com/middleware/cors
    * HTTP redirect to HTTPS on prod https://stackoverflow.com/questions/33878825/how-to-permanently-redirect-http-and-www-urls-to-https-on-google-app-engi

* Lint/format everything!
    * `eslint` for Typescript
    * `go lint`/`go fmt` for Go
    * `black` for Python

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

## v0.0.17 End to end testing

* A full Sauce run-through

## v0.0.18 Get ready for the big-time

* Lint everything!
* Audit every file, check everything is working fine, and every line of code is there for a reason
* Move to a alpha-release (0.1.0-alpha)