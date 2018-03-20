1) Create a new Xcode project and select Single View App

![CreateProjectScreenShot](https://s3.amazonaws.com/ps.projects/pablorovelo/documentation/nanorep/Screen+Shot+2018-03-20+at+3.42.12+PM.png)

2) Select the language Objective-C or Swift. In this example, we will use Objective-C.

![CreateProjectScreenShot](https://s3.amazonaws.com/ps.projects/pablorovelo/documentation/nanorep/Screen+Shot+2018-03-20+at+3.42.38+PM.png)


3) You should have something similar to this:

![CreateProjectScreenShot](https://s3.amazonaws.com/ps.projects/pablorovelo/documentation/nanorep/Screen+Shot+2018-03-20+at+3.41.49+PM.png)

4) In order to use the Mobile SDKs, **first you need to include the framework**. This hierarchical directory encapsulates shared resources, such as a dynamic shared library, nib files, image files, localized strings, header files, and reference documentation in a single package. 
You can **get the latest framework file from: [NanorepUI.framework]**(https://github.com/nanorepsdk/NanorepUI/releases/download/v1.0.1/NanorepUI.framework.zip)

5) Once you download it, you need to **import the framework into the Xcode project as Embedded Binaries **by clicking the plus sign:

![CreateProjectScreenShot](https://s3.amazonaws.com/ps.projects/pablorovelo/documentation/nanorep/Screen+Shot+2018-03-20+at+3.56.31+PM.png)

6) Select ``Add Others`` on the bottom left corner.

![CreateProjectScreenShot](https://s3.amazonaws.com/ps.projects/pablorovelo/documentation/nanorep/Screen+Shot+2018-03-20+at+3.56.48+PM.png)

7) Check ``Copy items if needed`` and click on ``Finish``

![CreateProjectScreenShot](https://s3.amazonaws.com/ps.projects/pablorovelo/documentation/nanorep/Screen+Shot+2018-03-20+at+3.57.16+PM.png)

You should see the Embedded Binaries in the Xcode Project like this:

![CreateProjectScreenShot](https://s3.amazonaws.com/ps.projects/pablorovelo/documentation/nanorep/Screen+Shot+2018-03-20+at+3.57.27+PM.png)

