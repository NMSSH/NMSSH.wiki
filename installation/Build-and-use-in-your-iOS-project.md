### Build the framework

* Clone git repository or download a ZIP archive (and unzip).

* Open the NMSSH-iOS project in Xcode.

* Select `NMSSH Framework` target

![Select target](images/iOS-SelectTarget.png)

* Click `Product -> Build` or `⌘B`

* The framework is located in the `NMSSH\Products` folder

![Locate framework](images/iOS-LocateFramework.png)

### Use in your project

* Copy `NMSSH.framework` into your project

![Drag into project](http://clients.9muses.se/github/nmssh/drag-into-your-project.png)

* Open `Build Phases` in your project settings. Drag `NMSSH.framework` into the group `Link Binary with Libraries`.

![Link framework](http://clients.9muses.se/github/nmssh/link-framework.png)

* Then also click the `+` and add `libz.dylib`

* Done!