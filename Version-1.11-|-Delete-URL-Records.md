The last change allowed for the logging of URL records. This also meant that there would need to be a way to manage those URL records once created.

This version allows two options for doing that. The user can delete all of the url records for a single specific site by clicking on the "delete" button in the portal row for that site, or they can click the "Delete All" button.

The site-specific method calls a site-specific delete script with the site uuid as the parameter. This script opens a new hidden window, finds all of the url records for that site and deletes them. If there are no url records for that site the error message is suppressed – the user clicked the button because they didn't want any url records, and there aren't any url records, so everything worked out. The script will however exit false in that situation, and also if it is called without getting a site uuid in the parameter.

The blanket delete option works a little differently. The original plan was to have it loop through the portal rows calling each site-specific script in turn (like the earlier cache script). In this case it was a little more complicated because we are leaving the layout and the portal to go to the hidden window to do the find and delete.

Although surmountable the focus is on fast changes do the blanket delete script took a different – it goes to the same hidden window, shows all records and deletes them. Again – the user clicked the button because they wanted the records deleted and this seems like the best and quickest way to be sure of that.

Otherwise implementation of this feature mirrors that of the caching – the site-specific option button appears in the portal row, the global option appears above it at the top of the portal. The next couple of features will follow this direction.