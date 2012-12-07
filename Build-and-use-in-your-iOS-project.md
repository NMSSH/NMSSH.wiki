### Build the framework

To build the project, first run the the installer for **Real framework** in the [iOS Universal Framework](https://github.com/kstenerud/iOS-Universal-Framework) project. This will add a project template to Xcode for working with Static iOS Frameworks.

* Clone git repository or download a ZIP archive (and unzip).

* Open the NMSSH-iOS project in Xcode.

* Click `Product -> Build` or `⌘B`

* Open the `Products` group in the file browser, right click `NMSSH-iOS.framework` and click `Show in Finder`

![Show in Finder](http://clients.9muses.se/github/nmssh/show-framework-in-finder.jpg)

### Use in your project

* Copy `NMSSH-iOS.framewework` into your project

![Drag into project](http://clients.9muses.se/github/nmssh/drag-into-your-project.png)

* Open `Build Phases` in your project settings. Drag `NMSSH-iOS.framework` into the group `Link Binary with Libraries`.

![Link framework](http://clients.9muses.se/github/nmssh/link-framework.png)

* Then also click the `+` and add `libz.dylib`

* Done!