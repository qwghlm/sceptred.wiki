# Roadmap/Milestones

## v0.0.7 A better renderer

* `data.ts` : Replace `n` assignment with `i` assignment (`n = 3*i`)
* Then extend gridWidth/gridHeight by 1 and check to see if still works
* `grid.ts` : Update `getSurroundingSquares`, split off lookup into function `getNeighboringSquare(gridref: string, x: number, y: number)`
* Add stitching between grid squares
    * When a square is downloaded, check the four adjacent are already loaded...
    * If both exist, then stitch (left -> right) and (down -> up). Else skip
    * If right or up is a null square, just extend the same values
    * Else, take the first row/column from right or down, and copy it into left or up
* Add TODO to ignore polygon if all three below sea-level?

## v0.0.8 Documented

* Write README
    * Architecture
    * Installation
    * List of integrations
* Make sure code is fully documented
    * also check out if Sublime has a good Go formatter?

## v0.0.9 Deployed in production

* Analyze output JS code for bloat, unnecessary weight
* Add gzipping https://echo.labstack.com/middleware/gzip
* Add static headers (with custom Middleware? https://echo.labstack.com/cookbook/middleware)
    * https://jakearchibald.com/2016/caching-best-practices/
    * https://developers.google.com/web/fundamentals/performance/optimizing-content-efficiency/http-caching
* Deploy to a server as a demo on Google App Engine (as a custom Docker image)

## v0.0.10 Fully progressive webapp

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