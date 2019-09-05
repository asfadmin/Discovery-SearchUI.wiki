## September 3 2019 [#556](https://github.com/asfadmin/SearchUI/pull/556/files)

* Use correct map tile size (512x512) in openlayers
* Improve banner layout
* add required attributions for [maptiler copywrite](https://www.maptiler.com/copyright/) 

## August 29 2019 [#548](https://github.com/asfadmin/SearchUI/pull/548)

* Allow polygons with 3 or more points to be parsed in legacy vertex format
* Execute search when max results is changed and results are loaded
* Improve hamburger menu 
* Add text to login/download cart for improved clarity
* Switch to [Maptiler](https://www.maptiler.com/) for equatorial map tiles (satellite/street)
* Usability improvements
* Bug fixes

## Aug 21 2019 [#526](https://github.com/asfadmin/SearchUI/pull/526)

* Automatically display banner if api/cmr is being flaky

## Aug 19 2019 [#518](https://github.com/asfadmin/SearchUI/pull/518)

* Move login/queue icons into main nav bar to be more prominent on page
* Change scene thumbnails to be rounded boxes instead of circles
* Added `zoom-to-fit` button for all loaded results
* Add max results to be saved as url param
* Change displayed date to use month abbreviation
* Bug fix with legacy vertex format
* Remove banner pointing to old vertex
* Reduce decimal places in polygon AOI input

## August 13 2019 [#510](https://github.com/asfadmin/SearchUI/pull/510)

* Improve how meatball and map controls interact with map
* Add animations for additional filters and aoi options on enter and exit
* Add tooltip on map when drawing shapes
* Make path/frame inputs have similar error behavior to date inputs
* Add missing beam modes on ALOS dataset and cleanup/reorder attributes on all datasets
* Show additional search params in nav bar

## June 20 2019

* Improve format of lat/lon mouse position
* Add search loading bar
* Show earthdata username when logged in and create a more explicit logout button
* Switch to virtual scrolling instead of paging
* Add ability to config api url with config file
* Update to Angular 8
* Allow user to set filter values based on granules from their search results
* Hide irrelevant metadata properties/filters based on dataset
* Add date/time to filenames when downloading metadata from download queue
* Add stack size to granule detail card
* Filter out path/frame filter if not relevant to dataset
* Invalidate aoi input when bad wkt is input
* Save download queue between page refreshes
* Add restore button to download queue after it's cleared
* Add Street map style for equatorial view
* Map satellite/street layer selector independent of projection
* Add controls to granule list header for queue all results and selecting previous/next granules
* Granule list header controls and icons in equatorial view selector
* Use Angular Material sidebar
* Show how many products (queued/total) are currently queued in granule list
* Clear aoi input if input value is not valid wkt
* Add icon to copy list example to clipboard
* Only clear filters for selected search type
* Move x/y into a more reasonable location 
