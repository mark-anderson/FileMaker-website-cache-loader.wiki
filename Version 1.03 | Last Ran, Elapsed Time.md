A parameter (type) was added to the site-specific primer script. It should be passed in as the first in a list of values (other parameters may be added later) and have one of these two values:

* **Drip**
* There is a delay between each page visit to avoid placing too high a demand on the web server and skewing results. This is the default mode, intended to always be running. This is the parameter used when the prime site script is called by the parent script that loops through all sites in the portal.

* **Fast**
* The prime routine will run as fast as possible using a single connection – as soon as one page is completely loaded it will move immediately to the next. This meant to be used when changes have been made to a site or content has been added and the entire site needs to be re-primed asap.

These parameters also allow the recording of the last ran and elapsed time of each job type. Elapsed time is the time it took to complete the prime, last ran is the date/time that site/type was last completed. In all cases the values are only set if the job completes.

This is all to give the user better feedback. If they see that the last fast cache took just 30 seconds they might be more inclined to run it than if it took three hours.