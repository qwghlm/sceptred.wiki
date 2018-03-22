# Roadmap/Milestones

## v0.0.11 End to end testing

* Get setup with Sauce etc.
* Add source maps for production scripts
* Fix bugs in Sentry

## v0.0.12 UI improvements

* Geolocation + autocomplete
    * https://picturepan2.github.io/spectre/experimentals.html
* Use the usual pan controls
* Add instructions at bottom
* Expand block below search
* Check mobile sizing of form & button
* Delete tiles that are off-view

## v0.0.13 Backend improvements

* Better sea-handling - make allowance for land below sea-level
    * https://github.com/jonas-p/go-shp
    * https://github.com/golang/geo

* Better instructions on building Docker container

## v0.0.14 Move Datastore

* Move datastore out of the app and into Google's backend
    * https://cloud.google.com/datastore/docs/datastore-api-tutorial#datastore-add-entity-go
    * https://cloud.google.com/docs/authentication/production

## v0.0.15 Fully Progressive Webapp

* Assess with Lighthouse https://developers.google.com/web/progressive-web-apps/checklist
* Get to full progressive: service workers?

## v0.0.16 Get ready for the big-time

* Setup custom domain & HTTPS cert
* Audit every file, check everything is working fine, and every line of code is there for a reason
* Move to a alpha-release (0.1.0-alpha)