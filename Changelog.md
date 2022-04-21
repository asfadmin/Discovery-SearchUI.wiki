
## April 20, 2022 [#1527](https://github.com/asfadmin/Discovery-SearchUI/pull/1527)

- Refresh header menu to not use hamburger menu
- Url copy moved to search button
- Derived datasets as submenu in search type selector
- Dedicated help menu
- Add product type and path/frame filter to event search products
- Dates filter both products and events in event search
- Allow products to be sorted (asc/decs) for event search products
- Show event date in event metadata
- Move hyp3 url selector into user preferences
- Automate youtube video lists in help menu
- Download manager uses native filesystem api (chrome only)
- Allow for all expired on demand products in a project (subscription) to be resubmitted

## March 29, 2022 [#1504](https://github.com/asfadmin/Discovery-SearchUI/pull/1504)

- Fix mobile map controls
- Update working on some on demand buttons
- Fix spelling mistakes throughout codebase
- Update dataset info links

## March 1, 2022 [#1498](https://github.com/asfadmin/Discovery-SearchUI/pull/1498)

- Add "experimental" indicator to download queue's Download All feature
- Use product name instead of input scene name when listing On Demand products in download queue
- Browse image selection for map overlay is now synced with browse image selection in search results center column
- Browse image selection controls no longer in map toolbar
- More clearly indicate On Demand processing option states
- Map toolbar is now collapsible and no longer draggable
- Event Search products can now be pinned for persistent map overlay directly from their image preview in the center column

## February 17, 2022 [#1493](https://github.com/asfadmin/Discovery-SearchUI/pull/1493)

- Map toolbar overhaul
- Disable "download all" option in Download Queue in non-supported browsers

## February 10, 2022 [#1489](https://github.com/asfadmin/Discovery-SearchUI/pull/1489)

- Download manager!
- On Demand/Subscription UI improvements
- Improved formatting on various screen sizes
- Re-introduce help icons to scene On Demand controls

## January 20, 2022 [#1483](https://github.com/asfadmin/Discovery-SearchUI/pull/1483)

- Update to Angular 13
- SBAS pair offset fixes (use first scene as reference in each pair)
- SBAS AOI functionality
- Minimum SBAS temporal overlap now 1 day
- Improve "reference scene" terminology usage in SBAS/Baseline
- Improved SBAS slider control
- Add mini map overlay
- Map cursor changes
- On Demand processing option layout improvements
- Corrected available options for some Subscription types
- Improved default Subscription options
- Added "Configure for MintPy" processing option
- Fix persistence of SBAS filters when switching to On Demand
- Fix search results scroll indexing bug
- Improve visibility of "approximate placement" indicator on browse images on map
- UI formatting improvements throughout

## December 21, 2021 [#1456](https://github.com/asfadmin/Discovery-SearchUI/pull/1456)

- Notifies user when search is out of date on geo search, changes "Search" to "Update"
- Zoom level persists between browse selection in image viewer
- Improve date selection stability
- Adds error message on invalid subscription start and end dates
- Add look vectors option to mintpy
- Gray Checkbox visibility improvements

## December 2, 2021 [#1433](https://github.com/asfadmin/Discovery-SearchUI/pull/1433)

- Add icons to event search
- Add notification when event has no products
- Add event search products info to image dialog
- Move path/frame filter to be and aoi option for on demand subscriptions
- Allow for multiple polarizations for on demand subscriptions
- Reorganize and restyle map controls
- Move css from htlm files into classes
- Bug fixes

## November 1, 2021 [#1380](https://github.com/asfadmin/Discovery-SearchUI/pull/1380)

- Update README re: local dev instances
- Fix extraneous Subscription parameters issue
- Fix spelling mistakes throughout codebase

## October 27, 2021 [#1375](https://github.com/asfadmin/Discovery-SearchUI/pull/1375)

- On Demand Subscriptions
- SARVIEWS code added but feature disabled temporarily

## September 29, 2021 [#1345](https://github.com/asfadmin/Discovery-SearchUI/pull/1345)

- Deployment script for setting branches on personal dev vertex deployments
- Add 'apply water mask option' for on demand insar processing
- fixes baseline export bulk-download.py download
- Style updates for scene detail

## August 26, 2021 [#1337](https://github.com/asfadmin/Discovery-SearchUI/pull/1337)

- Improved csv processing for list importing
- Confirmation dialog with saved searches
- Better errors for file imports

## August 19, 2021 [#1328](https://github.com/asfadmin/Discovery-SearchUI/pull/1328)

- Toggle to add lat/lon gridlines to map
- Update code to use strict template mode
- Update styling on file import landing pad
- Add option to user profile to control number of concurrent downloads
- In supported browser/files use allow users to download files using the download queue as a download manager
- Toggle off RAW data filtering if search is only RAW data

## August 5, 2021 [#1314](https://github.com/asfadmin/Discovery-SearchUI/pull/1314)

- Add default search filters to user preferences
- Change master to reference for sbas/baseline
- Add help link to each filter section
- Add file landing pad to list search
- Move file upload landing pad into geo-search filters
- Expired jobs can be added back to queue or resubmitted
- Add toasts for when duplicate jobs get added
- Allow for custom product searches to be saved/loaded

## June 19, 2021 [#1278](https://github.com/asfadmin/Discovery-SearchUI/pull/1278)

- Search results center column overhaul
- Option to save filter sets
- User-defined processing queue sort options
- Basic granule/product list search file import (csv, geojson, kml, metalink)
- More message normalization to toast framework
- Toast messages formatting improvements
- Respect auth expiration
- Better handling of HyP3 auth errors
- Bulk Download filename fix (always matches help description within file now)
- Upgrade to Angular 12 and Material 12
- Improved documentation links re: HyP3
- Experimental SBAS overlap requirement filter options (non-prod only until we like the solution)
- Use "reference" parameter on SearchAPI baseline queries
- Prune unused actions (maintenance/upkeep)
- Link to documentation for SBAS and Baseline in filters panel
- Automatically open SBAS and Baseline filters panel if no reference scene provided
- AOI Import button on map tool ribbon
- Reorganize Search button pulldown menu
- Options to re-submit/re-queue previous On Demand jobs

## June 7, 2021 [#1234](https://github.com/asfadmin/Discovery-SearchUI/pull/1234)

- Improved behavior when switching search types
- Pagination support for HyP3 processed jobs
- SBAS auto searches when appropriate
- Improved download queue scrolling across device types
- Add search/cancel buttons to filter dialogs and do not auto-search when changing filters
- Show developer->network activity item in hamburger menu on mobile
- Support for multi-orbit products
- Refactors, minor bug fixes
- 3rd party library updates

## May, 20 2021 [#1216](https://github.com/asfadmin/Discovery-SearchUI/pull/1216)

- Support for handling products with multiple orbits
- Add new InSAR parameters (include dem, include inc. map, include, wrapped phase)
- Update formatting, los to LOS

## May, 5 2021 [#1194](https://github.com/asfadmin/Discovery-SearchUI/pull/1194)

* Fix bug where switching search type's does an auto-search on an empty search
* Disable auto search from save state on on demand searches
* Add docs link to on demand queue header
* Fix visual glitch with results menu resize handle
* Fix bug where vertex wouldn't search first minute of the day
* hyp3 Info links point to product's page
* Processing options are cleared when queue is fully cleared

## April 29, 2021 [#1186](https://github.com/asfadmin/Discovery-SearchUI/pull/1186)

- Create unified vertex notification system 
- Integrate new info and error notification calendars 
- Better support for insar and autorift jobs in on demand queue and when viewing processed products
- Improve mobile view of On Demand queue
- Save search state when Search Type is changed (for geo -> baseline -> geo workflow)
- Add to on demand queue menu normalized across all search types (this was to remove confusion about what processing type was being added to on demand queue)
- Add help icons to add to on demand queue menu
- Add job product name filter with autocomplete to on demand searches (for filtering on demand jobs by scene name)
- Add `dem_name` as option for on demand RTC jobs

## April 2, 2021 [#1153](https://github.com/asfadmin/Discovery-SearchUI/pull/1153)

- Include baseline values in all formats when exporting metadata from Baseline Tool
- On Demand single-tab clearing
- Add option to copy product URLs from download queue
- UI performance improvements
- Add functionality for in-app notification (toastr)

## March 24, 2021 [#1132](https://github.com/asfadmin/Discovery-SearchUI/pull/1132)

- Baseline tool seasonal filtering
- InSAR GAMMA On Demand support
- autoRIFT On Demand support
- On Demand workflow overhaul
- Download Queue overhaul
- Various bugfixes

## February 24, 2021 [#1088](https://github.com/asfadmin/Discovery-SearchUI/pull/1088)

- Add support for PALSAR L2.2

## February 19, 2021 [#1085](https://github.com/asfadmin/Discovery-SearchUI/pull/1085)

- Add url linging to Dialog's (on demand queue, download queue, help dialog's)

## January 28, 2021 [#1060](https://github.com/asfadmin/Discovery-SearchUI/pull/1060)

- GRD_HS support for HyP3
- filter non-ASF data from on-demand list

## January 20, 2021 [#1055](https://github.com/asfadmin/Discovery-SearchUI/pull/1055)

- AoI wrapping fix
- Filter GRFN data out of S1 searches
- Add "Z" indicator to all timestamps
- Add Vertex commit/version info to developer menu
- Allow on-demand/download queues to be opened even if empty, for access to help/info therein
- Fix focus-grab of Feedback button in queues
- Clarified label on some dates attached to on demand products (scene date vs. processing date)

## December 15, 2020 [#1033](https://github.com/asfadmin/Discovery-SearchUI/pull/1033)

- Add new input for ASF Global search

## February 20, 2020 [#777](https://github.com/asfadmin/Discovery-SearchUI/pull/777)

- Search button now has **controls for saved searches** and search history
- Add **search history** option when in sidebar, saves last 10 searches
- Button to save current search in search-button menu
- Update to **angular 9** as well as update npm packages
- Improve styles and format of saved search sidebar
- Use `jsonlite2` for more condensed api response
- Refactor `dataset` and `product-type` selector, env file format, customize env (test only)
- Update google analytics
- Allow for test URS to be used for auth (test only)
- Datasets now just in models file instead of filters store

## January 29, 2020 [#753](https://github.com/asfadmin/Discovery-SearchUI/pull/753)

- Add a dialog for saving geographic and list searches across devices
- Profile preferences (default dataset, max results, map layer)
- Add campaign to info bar
- Add `vertex-retired.daac.asf.alaska.edu` to list of url to redirect to `search.asf.alaska.edu`

## December 19, 2019 [#707](https://github.com/asfadmin/SearchUI/pull/707)

- Browse image view now supports multiple browse images for a single scene
- Browse image viewer refactored to use flexbox and not overflow bottom of dialog
- Removed checkbox from browse viewer on mobile
- Auth uses more direct method for login and jwt for urs username
- Remove `queue` from wording when talking about `download queue` to match label in header and just be `downloads`

## November 18, 2019 [#681](https://github.com/asfadmin/SearchUI/pull/681)

# Add full featured mobile support!

- Realizable results menu
- Add [banner service](https://github.com/asfadmin/SearchBanner) based off google calendar
- Toggle filtering scenes with no browse images in browse viewer
- Hide filters in nav-bar as screen gets smaller to reduce wasted space. Hidden filters are moved into the filters menu.
- Update links that changed with new website deployment
- Update dataset subtype filter to match other filters
- Add clear button to path/frame filter
- Small performance improvements
 

## October 11 2019 [#624](https://github.com/asfadmin/SearchUI/pull/624/files)

- Select first scene when results load if none is already selected
- Update style of search filters to mimic download queue
- Update icons on scene metadata for adding values as filters
- Hide AOI controls when in list search mode
- Major update to browse dialog: allow pan and zoom in on browse's, list of scenes browse images, show scenes metadata, allow for products to be queued and downloaded
- Make result polygons transparent so features on map can still be seen when results are loaded
- Limit file size when importing AOI from file to 10 MB
- Various bug fixes and UI improvements 
- When in `dev mode` show selected maturity and save selection between page loads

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

## July 24 2019 [#460](https://github.com/asfadmin/SearchUI/pull/460)

* Remove kml as listed import format
* Add time back to downloaded metadata files
* Update site meta description

## July 23 2019 [#457](https://github.com/asfadmin/SearchUI/pull/457)

* Update branding to 'ASF Data Search'
* Remove unused hamburger menu
* flexible scene/file name lengths depending on screen size
* Use unwrapped polygons from api for nice display on date line

## July 22 2019 [#451](https://github.com/asfadmin/SearchUI/pull/451)

* Fix sea ice link in thematic dataset menu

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
