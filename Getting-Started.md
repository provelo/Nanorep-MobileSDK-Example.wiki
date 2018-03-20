Welcome to the Nanorep-Search-iOS wiki!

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