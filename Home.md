# Roadmap/Milestones

## v0.0.13 Backend improvements

Better sea-handling, make allowance for land below sea-level

* Reorganise data folder
* Add conversion code from Grid Reference square to (eastings, northings) https://www.movable-type.co.uk/scripts/latlong-os-gridref.html
* Calculate for each individual square
    * Performance enhancement: slice up grid into regions, divide & conquer?
* Store as `"land":[[1,1,0,...]]` values in JSON
    * Performance enhancement: store as MessagePack?
* Remove database for the moment, and serve static JSON files
* Update land algorithm: remove additional sea tile. If `land[x][y] == 1`, colour is green. Else set height = 0 and colour = sea blue
* Remove grouping to improve performance

## v0.0.14 Move Datastore

* Move datastore out of the app and into a NoSQL db e.g. Mongo?
* Google's backend
    * https://cloud.google.com/datastore/docs/datastore-api-tutorial#datastore-add-entity-go
    * https://cloud.google.com/datastore/docs/tools/datastore-emulator
    * https://cloud.google.com/datastore/docs/export-import-entities
    * https://cloud.google.com/docs/authentication/production

## v0.0.15 Frontend improvements

* Switch Shift & Ctrl keys on controls
* Possible offload some parsing to WebWorkers
* Adjust quality of tiles depending on distance from camera
* Redo the UI in Vue.js
* Accessibility: add keys to autocomplete menu
* Possible full-screen mode?
* Leaner CSS?

## v0.0.16 Fully Progressive Webapp

* Re-assess with Lighthouse https://developers.google.com/web/progressive-web-apps/checklist
* Get to fully progressive: service workers?
    * https://medium.com/@firt/progressive-web-apps-on-ios-are-here-d00430dee3a7

## v0.0.17 End to end testing

* A full Sauce run-through

## v0.0.18 Get ready for the big-time

* Audit every file, check everything is working fine, and every line of code is there for a reason
* Move to a alpha-release (0.1.0-alpha)