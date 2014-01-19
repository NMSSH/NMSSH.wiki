### Build the framework

* Clone git repository or download a ZIP archive (and unzip)

* Open the `NMSSH-iOS.xcodeproj` project in Xcode

* Select `NMSSH Framework` target

![Select target](images/iOS-SelectTarget.png)

* Click `Product -> Build` or `⌘B`

* The framework is located in the `NMSSH\Products` folder

![Locate framework](images/iOS-LocateFramework.png)

### Use in your project

* Copy `NMSSH.framework` into your project

![Drag into project](images/iOS-AddFramework.png)

* Open `Build Phases` in your project settings and drag `NMSSH.framework` into the group `Link Binary With Libraries`

![Link framework](images/iOS-LinkBinary.png)

* Then also click the `+` and add `libz.dylib` and `CFNetwork.framework`

![Link libz.dylib](images/iOS-LinkLibz.png)![Link CFNetwork.framework](images/iOS-LinkCFNetwork.png)

* Done!