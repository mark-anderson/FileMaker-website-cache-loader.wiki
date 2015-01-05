As of version 1.11 the solution gathers and deletes URLs at the direction of the user. This version gives the user access to those urls.

A list of urls on the sitemap(s) can come in handy. This project started off being something very different but the ability to just copy a list of urls is interesting enough to pursue.

Like most of the other new features this has two options – site-specific and all sites. The interface is also consistent with the other features – if you want site-specific urls you click the button in the portal row for the site. If you want all urls you click the button at the top of the portal.

In both cases a popover window opens up. Inside it is a field that contains the desired urls. The user simply copies them from the field.

The list of urls for each site is calculated using a calculation field in each site record that uses the FileMaker List function. It is this field that is displayed to the user in the popover when they do a site-specific request.

When they request a list of all urls the solution goes to the first portal row and adds the contents of the calculated field mentioned above into a global field in the UI table. It then loops through each portal row, appending the url list from each site to this global field.

When the loop is complete the popover opens, this time displaying the global field that contains all of the urls.