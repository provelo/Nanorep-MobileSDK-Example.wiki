1) Create a new Xcode project and select Single View App

![CreateProjectScreenShot](https://s3.amazonaws.com/ps.projects/pablorovelo/documentation/nanorep/Screen+Shot+2018-03-20+at+3.42.12+PM.png)

2) Select the language Objective-C or Swift. In this example, we will use Objective-C.
![CreateProjectScreenShot](https://s3.amazonaws.com/ps.projects/pablorovelo/documentation/nanorep/Screen+Shot+2018-03-20+at+3.42.38+PM.png)


3) You should have something similar to this:
![CreateProjectScreenShot](https://s3.amazonaws.com/ps.projects/pablorovelo/documentation/nanorep/Screen+Shot+2018-03-20+at+3.41.49+PM.png)

4) In order to use the SDK, first you need to include the framework. This hierarchical directory encapsulates shared resources, such as a dynamic shared library, nib files, image files, localized strings, header files, and reference documentation in a single package. 
You can get the latest framework file from: [NanorepUI.framework](https://github.com/nanorepsdk/NanorepUI/releases/download/v1.0.1/NanorepUI.framework.zip)

5) Once you download it, you need to import those into the Xcode project:
![CreateProjectScreenShot](https://s3.amazonaws.com/ps.projects/pablorovelo/documentation/nanorep/Screen+Shot+2018-03-20+at+3.42.52+PM.png)




In the ViewController.m

Import 
`#import <NanorepUI/NanorepUI.h>`


```
- (IBAction)loadNanorep:(UIButton *)sender {
    AccountParams *account = [AccountParams new];
//    account.account = @"rbs";
//    account.knowledgeBase = @"KnowledgeBaseMobile";
    account.account = @"gojek";
    account.knowledgeBase = @"English";
    account.nanorepContext = @{@"DeviceType": @"iOS"};
    [[NanoRep shared] prepareWithAccountParams:account];
    [[NanoRep shared] setFetchConfiguration:^(NRConfiguration *configuration, NSError *error) {
        dispatch_async(dispatch_get_main_queue(), ^{
            NRWidgetViewController *controller = [NRWidgetViewController new];
            [self presentViewController:controller animated:YES completion:nil];
        });
    }];
}
```