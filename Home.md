# Roadmap/Milestones

## v0.0.14 Move Datastore

* Invert data matrix on server-side, and update corresponding code on client
    * Delete entire collection
    * https://docs.scipy.org/doc/numpy-dev/reference/generated/numpy.flipud.html#numpy.flipud
    * Remove reversal of arrays in client
    * Rebuild collection (small sample first) and check
    * Tiny refactor of grid code, move to for loop and stepSize
* Move datastore from Mongo to Google Datastore? May have to be a total reinstall (but that's OK)
    * https://cloud.google.com/datastore/docs/datastore-api-tutorial
    * https://cloud.google.com/datastore/docs/tools/datastore-emulator
    * https://cloud.google.com/docs/authentication/production
    * https://cloud.google.com/datastore/docs/export-import-entities
* Create mocks and a server-side testing environment
    * https://github.com/GoogleCloudPlatform/google-cloud-go/issues/409

### Sanity check

* Update/delete install.sh
* Do a complete reinstall of the repo from scratch and see where that leads us
* Add DB build to README
* Build mocks for DB in tests

## v0.0.15 Frontend improvements

* How to turn off Sentry in dev?
    * https://github.com/getsentry/raven-python/issues/538#issuecomment-66835959
    * Detect `SCEPTERED_ENV` and register both server and client side checks for production
* Switch Shift & Ctrl keys on controls
* Performance is now sluggish! Can we improve?
    * Reduce render workload down to zero, do JS analysis of loading to see what is holding us up
    * In `vertices` build:
        * Set `I*3` as permanent value to reduce calls (unlikely to do much)
        * Use `TypedArray.set()` value to copy directly
    * In `faces` build:
        * Pre-set faces size, remove calls to `.push()` to speed up face build
        * Use a Uint16Array?
    * Possible offload some parsing to WebWorkers
    * Smooth out flat areas of sea on land tiles
    * Adjust quality of tiles depending on distance from camera: https://threejs.org/docs/#api/objects/LOD
* Redo the UI in Vue.js
* Accessibility: add keys to autocomplete menu
* Possible full-screen mode?
    * https://stackoverflow.com/questions/10672101/how-to-make-three-js-fullscreen
* Leaner CSS?
    * https://picturepan2.github.io/spectre/getting-started.html#custom
    * https://github.com/picturepan2/spectre/blob/master/src/spectre.scss
* Leaner JS?
    * Test again with JS size

## v0.0.16 Fully Progressive Webapp

* Re-assess with Lighthouse https://developers.google.com/web/progressive-web-apps/checklist
* Get to fully progressive: service workers?
    * https://medium.com/@firt/progressive-web-apps-on-ios-are-here-d00430dee3a7

## v0.0.17 End to end testing

* A full Sauce run-through

## v0.0.18 Get ready for the big-time

* Lint everything!
* Audit every file, check everything is working fine, and every line of code is there for a reason
* Move to a alpha-release (0.1.0-alpha)