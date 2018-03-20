# Roadmap/Milestones

## v0.0.9 Deployed in production

* Deploy to a server on Google App Engine (as a custom Docker image)
    * https://cloud.google.com/appengine/docs/flexible/custom-runtimes/quickstart
    * https://cloud.google.com/appengine/docs/flexible/custom-runtimes/build
    * possibly https://cloud.google.com/appengine/docs/flexible/custom-runtimes/configuring-your-app-with-app-yaml

* Add Health handler

## v0.0.10 Fully progressive webapp

* Add gzipping https://echo.labstack.com/middleware/gzip
* Add static headers (with custom Middleware? https://echo.labstack.com/cookbook/middleware)
    * https://jakearchibald.com/2016/caching-best-practices/
    * https://developers.google.com/web/fundamentals/performance/optimizing-content-efficiency/http-caching
* Assess with https://developers.google.com/speed/pagespeed/insights/
* Assess with Lighthouse https://developers.google.com/web/progressive-web-apps/checklist
    * Get to full progressive: service workers?

## v0.0.11 Polish rough edges 

* Better sea-handling - make allowance for land below sea-level
* Better sorting by distance on camera
* Geolocation

## v0.0.12 Get ready for the big-time

* Audit every file, check everything is working fine, and every line of code is there for a reason
* Move to a alpha-release (0.1.0-alpha)