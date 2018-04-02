# Roadmap/Milestones

## v0.0.12 Minimum Viable Product

* Replace Modernizr with Three's own detector code
* Write tests for all the new code
* Fix typing errors
* Delete tiles that are off-view
* Setup custom domain & HTTPS cert
    * Update README with URL
* Better instructions on building Docker container

## v0.0.13 Backend improvements

* Better sea-handling - make allowance for land below sea-level
    * https://github.com/jonas-p/go-shp
    * https://github.com/golang/geo

## v0.0.14 Move Datastore

* Move datastore out of the app and into Google's backend
    * https://cloud.google.com/datastore/docs/datastore-api-tutorial#datastore-add-entity-go
    * https://cloud.google.com/docs/authentication/production

## v0.0.15 Fully Progressive Webapp

* Assess with Lighthouse https://developers.google.com/web/progressive-web-apps/checklist
* Get to full progressive: service workers?

## v0.0.16 End to end testing

* A full Sauce run-through

## v0.0.17 Get ready for the big-time

* Audit every file, check everything is working fine, and every line of code is there for a reason
* Move to a alpha-release (0.1.0-alpha)