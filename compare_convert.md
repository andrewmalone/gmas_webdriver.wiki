## Overview

compare_convert.py is a custom class created for testing jsf conversion as part of GMAS 2.0. It will allow for parallel testing between environments.

The comparison will test all data that can be read from a page object - currently, no edit actions will be compared. Page load performance is also measured.

## Prerequisites

For this test to work, the following should already be in place:

* a page should be as fully defined as possible (with whatever data can be read from the page)
* locators should be defined for both the old jsp version and the new jsf version. For example:
		
		class SCR_0560(Page):
			# old locators
			locators = {
				"one": "css=.one td"
			}
			# new locators
			_locators = {
				"one": "css=.two td"
			}
			
* Any table rows in the page object need to be defined as a list exposed as a property. The list should return a `Row` class for each row present on the page.
* For convenience, a url method should be implemented for the page as a class method. This should take whatever parameters are needed to construct the url to navigate directly to the page

		@classmethod
		def url(cls, segment_id, account_id):
        """
        Direct navigation to SCR_0560
        """
        url = "{{}}/gmas/dispatch?ref=%2Faccount%2FSCR0187AccountDetail.jsp&ViewGLHistoryEvent=&accountId={}&segmentId={}&formName=AccountDetailForm"
        return url.format(account_id, segment_id)
			
## Basic usage

To test any specific page, first import the appropriate files. This example user screen 560 as the page under test

````
import gmas_webdriver
from gmas_webdriver.pages.SCR0560 import SCR0560
from gmas_webdriver.scripts.compare_convert import wrapper
````

Then, create a new wrapper instance with whatever environments are appropriate (in this case gdev and gsand)

````
p1 = gmas_webdriver.init("Chrome", "gdev", True, position="left")
p2 = gmas_webdriver.init("Chrome", "gint", True, position="right")
p = wrapper(p1, p2)
````

To run the test for only one page...

````
segment_id = 205086
account_id = 12766
p = p.goto_url(SCR0560.url(segment_id, account_id)
p.compare()
````

The compare function will read everything possible from the page objects in both environments and compare the results

It might be more useful to do this in a loop. For this example, you could use a query to get lots of segment/account pairs

````
select
  '(' || ag.segment_id || ', ' || a.account_id || '),'
from
  accounts a
  join rf_account_statuses ras on a.account_status_id = ras.account_status_id
  join account_groups ag on a.account_group_id = ag.account_group_id
where
  ras.description in ('Active', 'Closed')
````

Then loop through some of the pairs:

````
accounts = [
    (205086, 12766),
    (10822843, 5145331),
    (9613117, 5103438),
]
for segment, account in accounts:
    p = p.goto_url(SCR0560.url(segment, account))
    print segment, account
    p.compare(formats)
````

## Working with data formats

You can optionally pass a set of formatting options to the compare function. This is useful when the data format for the jsp page is different from the jsf page - but the underlying data are the same. Sub properties within table row classes can be defined using dot notation.

````
formats = {
	"idc_rate": "percent",
	"history.rate": "percent",
	"history.date": "date"
}
p.compare(formats=formats)
````

Currently, the defined formatters are:

### percent

Converts from 00.00 format to 0% (for example, 64.50 -> 64.5%)

### date

Converts from mm-dd-yyyy format to Mon d, yyyy (07-05-2014 -> Jul 5, 2014)

### custom formatters

You can also define a custom format function to be used by using a function reference in the formats dictionary instead of a string. For example:

````
def custom_format(string):
	return string + " more text"
	
formats = {
	"date": "date",
	"customfield": custom_format
}
p.compare(formats=formats)
````

## Output

Currently the comparison output prints to stdout with simple True/False for whether the fields are equal.

Better output and reporting need to be developed.





