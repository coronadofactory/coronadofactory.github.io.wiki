### Install de software

* Download de software
* Unzip the software in PHP directory `sugardir`
* Modify the following dir

        cd sugardir
        sudo chown -R php_user:php_group custom cache modules upload config.php config_override.php sugarcrm.log
* Read guide: [Installation and Setup](http://support.sugarcrm.com/01_Get_Started/02_Administrators/02_Community_Edition/01_Installation_and_Setup)

### To update languages

        cd sugardir
        touch manifest.php
        sudo chown -R php_user:php_group include manifest.php





### Documentation
* [User Guides](http://support.sugarcrm.com/02_Documentation/01_Sugar_Editions/05_Sugar_Community_Edition)
* [Sugar Developer Guide 6.5](http://support.sugarcrm.com/02_Documentation/04_Sugar_Developer/Sugar_Developer_Guide_6.5)
* [SchemaSpy Analysis of ss6513ce](http://apidocs.sugarcrm.com/schema/6.5.14/ce/)


### References
* [Sugar DeveloperZone - Web Services (REST)](http://developers.sugarcrm.com/docs/OS/5.5/-docs-Developer_Guides-Sugar_Developer_Guide_5.5-Chapter%202%20Application%20Framework.html#9000209)
* [Learning and Presenting the REST API at SugarCon 2011](Learning and Presenting the REST API at SugarCon 2011)(http://asakusuma.com/blog/sugarcrm/learning-and-presenting-the-rest-api-at-sugarcon-2011/)

### Java API
* [Calling SugarCRM via REST from Java using Apache http](http://www.providentcrm.com/news/being-restful-with-sugarcrm-api-and-java/)

### PHP API
* [Being RESTful with SugarCRM](http://www.ibm.com/developerworks/library/x-sugarcrmrest/)
* [Check out the first API wrapper class for the Sugar 7 RESTful API](http://developers.sugarcrm.com/wordpress/2013/09/13/check-out-the-first-api-wrapper-class-for-the-sugar-7-restful-api/)
* [Make json output look nicer for command line testing with jq](http://developers.sugarcrm.com/wordpress/2013/09/20/make-json-output-look-nicer-for-command-line-testing-with-jq/)

### Javascript API
* [Adding javascript files to Edit and Detail Views](http://developers.sugarcrm.com/wordpress/2013/09/06/adding-javascript-files-to-edit-and-detail-views/)
* [SugarCRM custom form validation with UnderscoreJS](http://developers.sugarcrm.com/wordpress/2013/08/19/sugarcrm-custom-form-validation-with-underscorejs/)
* [SugarCRM: Create a custom javascript validation before saving in Edit view](http://developers.sugarcrm.com/wordpress/2013/04/04/sugarcrm-create-a-custom-javascript-validation-before-saving-in-edit-view/)
* [SugarCRM REST API example with javascript](http://developer.sugarcrm.com/2013/05/08/sugarcrm-rest-api-example-with-javascript/)


### Social
* [Adding a Twitter Widget to SugarCRM](http://developers.sugarcrm.com/wordpress/2013/03/20/adding-a-twitter-widget-to-sugarcrm/)

### Tutorials
* [Using the SugarCRM REST API](http://www.slideshare.net/asakusuma/using-the-sugarcrm-rest-api)

### Views
* [Manipulating Buttons on Layouts](http://support.sugarcrm.com/02_Documentation/04_Sugar_Developer/Sugar_Developer_Guide_6.7/03_Module_Framework/02_Metadata/Examples/Manipulating_Buttons_on_Layouts)