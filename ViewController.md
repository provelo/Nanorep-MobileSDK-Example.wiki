Go to the AppDelegate.h file and import the framework.

![AppDelegate.h](https://s3.amazonaws.com/ps.projects/pablorovelo/documentation/nanorep/Screen+Shot+2018-03-20+at+4.17.44+PM.png)

You want to have a button that calls the SDK controller. For this we will start by adding a button.

1) Go to Main.storyboard and add a button into the View Controller

![Button](https://s3.amazonaws.com/ps.projects/pablorovelo/documentation/nanorep/Screen+Shot+2018-03-20+at+4.17.44+PM.png)

2) Connect the button and the ViewController by selecting the button on the Main.storyboard, click control and drag the button into the ViewController.



3) Add the following code that calls the Search SKD
```
- (IBAction)callSearchSDK:(id)sender {
    AccountParams *account = [AccountParams new];
    account.account = {{YOUR_ACCOUNT}};
    account.knowledgeBase = {{YOUR_KNOWLEDGEBASE}}";
    account.nanorepContext = {{YOUR_CONTEXT if required}};
    [[NanoRep shared] prepareWithAccountParams:account];
    [[NanoRep shared] setFetchConfiguration:^(NRConfiguration *configuration, NSError *error) {
        dispatch_async(dispatch_get_main_queue(), ^{
            NRWidgetViewController *controller = [NRWidgetViewController new];
            [self presentViewController:controller animated:YES completion:nil];
        });
    }];
}
```

4) Add another button for the Conversation

5) Connect new button to the ViewController

6) Add the following code to call the Conversation SDK
```
- (IBAction)callConversationSDK:(id)sender {
    AccountParams *accountParams = [AccountParams new];
    accountParams.account = {{YOUR_ACCOUNT}};
    accountParams.knowledgeBase = {{YOUR_KNOWLEDGE}};
    accountParams.apiKey = {{YOUR_APIKEY}};
    NRBotConfiguration *botConfig = [NRBotConfiguration new];
    botConfig.chatContentURL = [NSURL URLWithString:@"https://cdn-customers.nanorep.com/MobileSDK/view-rbs.html"];
    //        botConfig.chatContentURL = URL.init(string: "http://localhost/ConversationalWebView/view-rbs.html")
    botConfig.withNavBar = NO;
    [accountParams performSelector:@selector(setServer:) withObject:@"eu1-bot1"];
    NRConversationalViewController *controller = [[NRConversationalViewController alloc] initWithAccountParams:accountParams];
    controller.configuration = botConfig;
    [self.navigationController pushViewController:controller animated:YES];
}
```

## ScreenShots
* ViewController with both buttons

![Search Demo 1](https://s3.amazonaws.com/ps.projects/pablorovelo/documentation/nanorep/Screen+Shot+2018-03-20+at+5.09.59+PM.png)

* Search SDK

![Search Demo 2](https://s3.amazonaws.com/ps.projects/pablorovelo/documentation/nanorep/Screen+Shot+2018-03-20+at+5.11.27+PM.png | width=100)

![Search Demo 2](https://s3.amazonaws.com/ps.projects/pablorovelo/documentation/nanorep/Screen+Shot+2018-03-20+at+5.11.27+PM.png | width=100)

![Search Demo 3](https://s3.amazonaws.com/ps.projects/pablorovelo/documentation/nanorep/Screen+Shot+2018-03-20+at+5.11.42+PM.png | width=100)

![Search Demo 3](https://s3.amazonaws.com/ps.projects/pablorovelo/documentation/nanorep/Screen+Shot+2018-03-20+at+5.12.34+PM.png | width=100)






































