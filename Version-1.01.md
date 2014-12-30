This fixed a couple of issues and included some changes to the interface:

* a default FileMaker theme was applied
* a cancel button was added, halts any running cache script. Even in basic testing it was obvious that you might want to cancel an ongoing drip cache to fast cache a particular site, or cancel one fast cache and run another
* onscreen instruction/documentation was added. The goal is for this to be so simple it's barely needed but better to error on the side of caution.
* used a condition to hide the "fast cache" button in the last portal row where it was not relevant. The last portal row has to appear because that is where new sites/maps are added to the list, but the fast cache cannot be run until a site map has been entered


