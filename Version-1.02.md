Three fields were added to the sites table to help keep the user apprised of the progress of their caching job.

The first field (number) keeps track of the total number of urls that appear in the site map and are scheduled to be cached. This number is calculated using the native FileMaker Get ( PatternCount ) function with the parameter "<url>" as soon as the site map is retrieved.

The second field (number) keeps track of the total number of pages that have been retrieved. This field is set to zero each time a site map is retrieved (at the same time that we set the total mentioned above) and then increased by one after a page is retrieved.

The third field is a number calculation. It divides the number retrieved pages by the total pages to give us the percentage that has been completed.

Together these fields give the user a better sense of the progress of the cache process. In future a bar graph or estimated time to completion might be good additions.

A refresh was not required to update the values onscreen, probably because the web viewer is causing a refresh already.