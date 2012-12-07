### Build the framework

* Clone git repository or download a ZIP archive (and unzip).

* Open the NMSSH project in Xcode.

* Click `Product -> Build` or `⌘B`

* Open the `Products` group in the file browser, right click `NMSSH.framework` and click `Show in Finder`

![Show in Finder](http://clients.9muses.se/github/nmssh/show-framework-in-finder.jpg)

### Use in your project

* Copy `NMSSH.framewework` into your project

![Drag into project](http://clients.9muses.se/github/nmssh/drag-into-your-project.png)

* Open `Build Phases` in your project settings. Drag `NMSSH.framework` into the group `Link Binary with Libraries`.

![Link framework](http://clients.9muses.se/github/nmssh/link-framework.png)

* Click `Add Build Phase` in the lower right of the screen. Pick `Add Copy Files`. Set **Destination** to **Frameworks** and drag `NMSSH.framework` inside.

![Copy Files](http://clients.9muses.se/github/nmssh/copy-files-phase.png)

* Done!