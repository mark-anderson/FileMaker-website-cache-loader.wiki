This first release is limited, almost comically so. The goal was to get something that provided the absolute minimum functionality out the door and build it from there.

The idea is that the user enters a list of xml site maps. Entering new sites/sitemaps should be easy, and this version accomplishes that.

The solution then loops through all of the urls in each site map, loading each page using the Insert From URL step that was introduced in FileMaker 12. Assuming that the dynamic website is configured to allow caching this should prime the cache – the next visitor won't have to wait for the html to be generated, they'll get the cached version, and that should be quicker.

Initial testing is being done on two different websites...



**[Bring Flowers](http://www.bringflowers.com)**
This very small (less than fifteen pages) site is about flowers and how they are the perfect gift for so many occasions. The small number of pages makes it ideal for testing a complete loop through an entire site map in a short amount of time.

**[Beyond Cost Plus](http://www.beyondcostplus.com)**
This is a larger site (over 100 pages). The site looks at alternatives to the traditional cost-plus pricing model and includes pages with some more advanced elements (like dynamic Javascript charts). It works well for seeing how well the priming solution works when dealing with larger, more complicated sites.



Both sites are examples of the kind of site that would benefit from this kind of cache priming. They are always being worked on, their caches are often purged, and (being niche sites) they don't get a ton of traffic. The idea is that the cache priming solution takes the hit of being the first to visit each page so that real visitors get better performance.

