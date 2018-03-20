1) Create a new Xcode project and select Single View App
![CreateProjectScreenShot](https://s3.amazonaws.com/ps.projects/pablorovelo/documentation/nanorep/Screen+Shot+2018-03-20+at+3.42.12+PM.png)

2) Select Objective-C or Swift
![CreateProjectScreenShot](https://s3.amazonaws.com/ps.projects/pablorovelo/documentation/nanorep/Screen+Shot+2018-03-20+at+3.42.38+PM.png)


First you can get the framwork file from: [NanorepUI.framework](https://github.com/nanorepsdk/NanorepUI/releases/download/v1.0.1/NanorepUI.framework.zip)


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