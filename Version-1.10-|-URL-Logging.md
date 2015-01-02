This change added the option to create a record for each url as that page is primed.

Each site record in the portal row lets you toggle this new url logging feature on or off. When on the solution will create a new url record each time it primes a page.

The url records are very simple and consist of just three fields – the url, the uuid of the parent site and the creation timestamp. They are created by script when it reaches through a multi-predicate relationship that uses the current url and parent site uuid as match fields and sets the timestamp field. This sets all three of the fields in the url record with the proper data.

It's also efficient in that it handles duplicates automatically because the url is one of the predicates. There is a potential flaw in that approach though, because FileMaker only indexes the first 110 characters of a text field. That means that if two different urls started with the same 110 characters FloristWare would not recognize the difference in this context and only one record would be created. A different approach to record creation, one that covers this possibility, may have to be explored in the future. For now this approach was in keeping with getting things done and moving forward.

The urls records could be used for a few different things in the future. They could store errors encountered during retrieval, size of the page, time to retrieve, etc. All that could be useful. We could also scrape the contents of all the pages and create link records.

For now the goal was to get a list of all pages. That is a little outside the scope of the original project but there is significant value to it.

The [Beyond Cost Plus](http://www.beyondcostplus.com/pricing-resources/) site used in testing is a good example. It is a pricing resources with a pricing glossary that contains definitions of terms used in pricing and basic economics, examples and real world case studies of different pricing practices, etc.

The most recent changes allow us to see (and eventually export) a list of all pages, and subsequent changes could let us generate a list of all the many links.



 