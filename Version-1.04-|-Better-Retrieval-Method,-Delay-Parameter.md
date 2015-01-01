The essential part of the whole exercise is to prompt the web server to generate and cache the page. Earller versions used a web viewer to do this, but a web viewer won't delay the script until the full page has been downloaded. A script delay was used to make sure that the full page was downloaded.

This worked but it was a compromise. A delay of ten seconds was probably long enough to ensure that most if not all pages were generated and fully downloaded, but it was also much more time than was needed by most pages, making it inefficient for fast caching.

This version replaces the web viewer + delay with the Insert From URL script step. This step automatically delays the script until the entire page is downloaded so it is much more efficient – it takes only as much time as is needed. The fast cache process now runs much, much faster.

For example the relatively small [Bring Flowers](www.bringflowers.com) site (just eleven pages, but a lot of large images) fast caches in eleven seconds. The larger [Beyond Cost Plus](http://www.beyondcostplus.com) site (90+ pages, some large images with example of real-world pricing, graphs, etc.) takes just under a minute.

The drip cache now needed a delay. Rather than writing the delay value right into the script a new parameter was added – the number of seconds between each page request. Right now the test solution calls about 200 pages, so a setting of 180 seconds would leave three minutes between each request but still call each page once each day.

The change in scripting also meant that a Refresh Window step was needed to update the stats (pages/percentage complete). Other lighter options like refresh object were tried but only refresh window did what was needed.

All objects on the layout were given object names.