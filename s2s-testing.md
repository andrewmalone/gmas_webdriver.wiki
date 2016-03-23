# Testing S2S submissions with gmas-webdriver
Support is in place for building different kinds of S2S submissions.

## Basic usage
````
# basic imports
import gmas_webdriver
import gmas_webdriver.scripts.request.s2s as s2s

# create a webdriver instance
p = gmas_webdriver.init("Firefox", "gdev")

# create and submit
p = s2s.s2s_r01_d(p)
````
This will do the following:

* create a new S2S proposal using PA-DD-R01
* Add all mandatory attachments
* Answer all mandatory grants.gov questions
* Submit the proposal with all mandatory forms

## Additional parameters
### forms
The `forms` parameter can be used to specify which optional forms to submit. It takes a list of tuples of the format `(form_name, form_level)`



