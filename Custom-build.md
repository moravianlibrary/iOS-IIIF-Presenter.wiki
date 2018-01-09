Application allows you to create your own build using custom list of IIIF items. To do so, you have to:

* be running macOS
* own apple ID included in an apple developer program
* clone this repository

If all requirements above are met, these are steps to create your own build:

1. Create a top-level IIIF Collection and make it publicly available.
2. In file **Constants.swift** override value of _testUrl_ property for release version (line 34) so that it links to the top-level collection.
4. Update project's settings with your bundle id, certificate and provisioning profile.
5. Publish the generated application.

Separating the top-level collection from the application's build allows you to modify the collection without need to update the application.