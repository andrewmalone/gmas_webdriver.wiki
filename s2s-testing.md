# Testing S2S submissions with gmas-webdriver
Support is in place for building different kinds of S2S submissions.

## Basic usage
```python
# basic imports
import gmas_webdriver
import gmas_webdriver.scripts.request.s2s as s2s

# create a webdriver instance
p = gmas_webdriver.init("Firefox", "gdev")

# create and submit
p = s2s.s2s_r01_d(p)
```
This will do the following:

* create a new S2S proposal using PA-DD-R01
* Add all mandatory attachments
* Answer all mandatory grants.gov questions
* Submit the proposal with all mandatory forms

## Additional parameters
### forms
The `forms` parameter can be used to specify which optional forms to submit. It takes a list of tuples of the format `(form_name, form_level)`

Form names are defined in the [/scripts/request/ggov_forms.py](https://github.com/andrewmalone/gmas_webdriver/blob/master/scripts/request/ggov_forms.py) file.

* sf424
* rr_other
* performance_site
* key_person
* cover_page_supplement
* research_plan
* modular_budget
* budget
* assignment_request
* inclusion_enrollment
* sub_budget
* career_dev

Mandatory forms for the opportunity will be included by default. To specify optional forms, do the following:
```python
# define the forms list
forms = [
    ("budget", "validate"),
    ("assignment_request", "full")
]
# create and submit
p = s2s.s2s_r01_d(p, forms)
```

Possible form levels that can be used are:

* **minimal** - this will answer the minimum possible of questions and attachments to allow submission. For example - this would only include the Research Strategy attachment on the research plan form.
* **validate** - this will fill out the data to attempt to be complete for NIH validations
* **full** - this will include every attachment and attempt to answer all parent/child questions

### data
Any of the default data can be overridden with custom values. For the most part, this data is passed into the [rgs](rgs_script) (request guided steps) script.

For example, to set a different title:
```python
forms = [
    ("budget", "validate"),
    ("assignment_request", "full")
]

# set some custom data
data = {
    "title": "My custom title"
}

# create and submit
p = s2s.s2s_r01_d(p, forms, data)
```

### submission
By default, requests are submitted - but this can be overridden
```python
p = s2s.s2s_r01_d(p, forms, data, submit=False)
```

## Additional opportunities
So far, two opportunities are supported...

* PA-DD-R01 - use the `s2s_r01_d()` method
* PD-DD-K02 - use the `s2s_k02_d()` method