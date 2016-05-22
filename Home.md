#Welcome to the Thriftory wiki!

##Why this app?
###1.   The problem:

Two friends who liked to buy and resell items from yard sales, estate auctions and craigslist were tracking inventory via pen and paper, transferring the data to an excel spreadsheet, taking photos with a digital camera then uploading those photos later having no connection to which item it was for. Inventory was difficult to track, view at a glance and derive reports from.

###2.   The solution:

Create a one-stop-shop to collect data on items on first touch
*  Collect item information such as description, source, cost, and upload photos immediately
*  Calculate mileage to source for tax purposes
*  Calculate profit and loss for each item and inventory overall
*  Record sales, shipping and other information as it happens
*  See Thriftory statistics at a glance 
*  Search by category or by item keyword
*  Export to Excel-ready format


##Plans for Thriftory include:

###Costs page
*  add item line color to indicate profit/loss
*  format sums at bottom to line up
*  paginate
*  only integers, add floats everywhere
*  right justify column to line up decimals

###Inventory
*  paginate in React component?
*  move Elasticsearch to partial for inclusion on Categories search page, style -- this was added then scrapped as Heroku add-on requirement for Bonsai is paid only. See Elasticsearch branch for code.
*  create default "no image" image for new items, overwrite on first add
*  limit photos to 3 on show page, format side by side
*  create fully RESTful Items controller and routes by making `update subcat` methods private and use callbacks
* remote asset pipeline issue with item create default image on Heroku

###Sources
*  add ability to see distance from current_user by year source was added

###Testing
*  Minitest tests added 2016: Unit, Spec, Capybara. Selenium removed for speed and accuracy enhancement.
*  remove unnecessary generated controller tests
*  Travis CI added in branch, in progress 3/2016
*  Add teardown to all tests!
