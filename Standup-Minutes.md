Standup meetings were conducted via Slack each working day of the Sprint. Minutes have been compiled and are as follows:

_(note: 'DW' refers to Danielle Walker, 'DE' refers to Daniel Elkington and 'LB' refers to Luke Bayliss)_
#Sprint 1
##Day 1 - 26/08/2016
* Post charts and relevant images on Github? [DW]
* Initial Schema design and SQL script complete. Added triggers in place of check constrains. [DE]
* Plan to work on some of the backend PHP tomorrow. [DE]
* Will look at triggers for use with our SQL script. [DE]
* Will be doing a few hours of coding tonight. Will also take screenshots of the burndown chart afterwards. [DW]
* Will set up the front end tonight [LB]
* Will upload minutes as plain text to slack at the end of each day. [LB]

##Day 2 - 27/08/2016
* Merging into the master branch for Git should be handle individually. [DW]
* Planning on expanding php classes and setting up Travis CI tonight. [DW]
* Getting database testing set up took longer than expected. Will add more tests later [DE]
* Have starting planning out a wireframe. Plan to have it completed and uploaded to the wiki as soon as possible.[LB]
* Looking into CodeCoverage Analysis over the next few days [DW]

##Day 3 - 29/08/2016
* Have been working on the Wiki; mostly copying across scope. [DW]
* Plan on doing more backend work tonight. [DW]
* Have completed database testing for database constraints. All are passing. [DE]
* Also been working on the wiki. unlikely to have the chance to do much else. [DE]
* Have been working on implemented the basic HTML, Angular and CSS for the front end. [LB]
* Will hope to expand to the sales, report and product pages in the next day or two. [LB]

##Day 4 - 30/08/2016
* Added code coverage analysis via CodeCov. [DW]
* Added Dbase functions for returning all the Product Groups & another function which returned all product items of a particular group. [DW]
* Added Dbase function for returning all the product groups
* Didn't do much else besides updating the wiki. [DE]
* Unlikely to do more than updating wiki and attend todays meeting. [DE]
* Spent time setting up the LAMP stack so I could test the front end was working correctly. [LB]
* Created the add sale page, implemented some basic angular to mimic functionality for the time being. [LB]

##Day 5 - 31/08/2016
* Nothing done apart from updating wiki and documentation. [DE]
* Fixed some typos and wrote a few more tests. [DW]
* Also updated the wiki, adding information about the PHP Unit Tests. [DW]
* Starting working on a new front end. New design and implementing angular. [LP]

##Day 6 - 02/08/2016
* Created updates for back-end/front-end communication. [DW]
* Made progress on Angular calling PHP functions. Products are now populated from the database. [DE]
* Finished implementing the add sale page and the relevant angular. It needs a little polish but is functional as is. [LB]

##Day 7 - 03/08/2016
* After another attempt at Angular/JSON, add sale is working as it should.[DE]
* Made favicon and edited HTML to implement it.[DW]
* Started working on Back-end for sales display (Display All Sales)  [DW]
* No progress was made. Looked into possible Unit tests for Angular. [LB]

##Day 8 - 05/08/2016
* Finished working on Back-end for sales display by adding SQL queries for weekly & monthly sales [DW]
* Have been working on the pHP calls for displaying All, weekly and monthly sales. They should all be working okay now. [DW]
* Completed working on deleting sales. Appears to be totally functional. [DE]
* Will start working on connecting display sales to the back-end. [DE]
* Started working on the report pages. Completed for GUI as well as relevant AngularJS for each. [LB]
* Implemented CSV generation. Will look into adding end-to-end communication if I get time over the next day or two. [LB]

##Day 9 - 06/08/2016
* Have been working on a lot of PHP debugging as well as extending the PHP function and the relevant tests. [DW]
* Finished working on Displaying sales. There was a Angular bug regarding displaying the date, fixed by attaching the date to a property of a scope variable. [DE]
* Looking into getting Angular Unit tests set up for the project. Not having a great deal of luck, particularly in finding a solution involving TravisCI integration.[LB]

##Day 10 - 07/08/2016
* Added some basic validation, so that in the Add Sales screen, only products with Qty greater than 0 will be displayed. [DW]
* Deleted code for certain PHP functions as they used the wrong approach. Will refactor during sprint #2. [DW]
* Continued to try and get AngularJS unit testing set up. A lot of difficulties in getting the different frameworks loaded into the project as well as node.js to function appropriately. [LB]

#Sprint 2
##Day 1 - 23/09/2016
* Added ability to edit individual salelines. [DE]
* Made a few changes to DB triggers. [DE]
* Almost completed SQL query for predicting stock to order. [DW]
* Starting working on Predictions GUI [LB]

##Day 2 - 24/09/2016
* Helped write SQL query for sales predictions. [DE]
* Committed competed code for Predictions GUI, planning to move onto product GUI's next. [LB]
* Okies, Order Prediction is updated to display all products (regardless of whether there was any sales in the last 4 weeks), also added a column to display the current Qty on Hand for a product. [DW]

##Day 3 - 26/09/2016
* Today’s standup update: nothing done today unfortunately, have a mid-semester exam tomorrow which is getting a lot of my attention. [DE]
* Started working on the product UI, set up the HTML to continue work on Wednesday. [LB]

##Day 4 - 27/09/2016
* Some values currently display as 'Null', so I'll look at adjusting it tonite after the lecture, so that null values display as 0 (zero). [DW]
* Unfortunately my earlier plans have not gone too well and I won’t be able to do further work tonight. [DE]
* Next opportunity for substantive work is Friday (and due to no classes I should be able to get a lot done). [DE]
* Couldn't find the time to make any real contribution to the system today. Will have some time tomorrow spare to work on the product UI. [LB]

##Day 5 - 28/09/2016
* I honestly think adding a boolean field to the database as to whether the product is 'active' is the best approach for deleting a product.  When they "delete" the product it makes it 'inactive'. [DW]
* Worked on the product UI to get as much done as possible. I've committed the code as what should be a good, functional, starting point for the UI. [LB]

##Day 6 - 30/09/2016
* completed add/edit/delete products end-to-end. [DE]
* went thru the PHP logs on the Server to identify any major PHP bugs in the code - which is how i identified the php validation in AddEditProduct. [DW]
* Worked on the validation for the adding of sales. Will move onto validation for products next.[LB]

##Day 7 - 1/10/2016
* Performed some maintenance on the order forecasting page. [DW]
* Didn't get anything done today. Will attempt end to end for predictions tomorrow. [DE]
* completed the validation for the product form. Noticed a few of the other validation tasks were inadvertently completed by the other tasks and/or were unnecessary. [LB]

##Day 8 - 3/10/2016
* Finished working on the end-to-end code for order predictions[DE] 
* Made some modifications to the homepage template and display [DW]
* Didn't get the chance to do any work today. [LB]

##Day 9 - 4/10/2016
* Did some wiki updates filling out some empty pages to make sure everything up to date. [DW]
* Furthered the form validations. Added fix for the footer bug with the UI. Not a perfect solution but should be functional for Wednesdays demonstration. [DE]
* Started working on the usability testing for the various forms in our system. Went with a quick and dirty approach given the little time remaining. [LB]

##Day 10 - 5/10/2016
* Made some changed to the information display across the site regarding the issues uncovered by yesterdays usability testing. [LB]