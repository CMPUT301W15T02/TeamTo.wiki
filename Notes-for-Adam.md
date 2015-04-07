The tests should all work without this but if you want to run the app there are a few hoops to jump through.

The included google-play-services_lib needs to be imported into the actual workspace for maps integration.
Once imported, right click the google-play-services_lib package and select properties.
Select Android and make sure "is Library" is checked.
Then go to:
TeamToApp=>Properties=>Android=>Add... and select google-play-services_lib

The target API is 17, but I've heard conflicting reports about what api is needed for map functionality. It should work on 19. It is also import you select a Google API instead of AOSP for the build target.
 Go to:
TeamToApp=>Properties=>Android and select the Build Target to be Google APIs 4.4.2

If you can't get it working feel free to email Kyle.