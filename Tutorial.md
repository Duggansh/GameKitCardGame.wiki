# Overview

FIXME 

# Tutorial
---
## Important Details to Note

Sadly, Apple requires you to have a developer account in order to make use of GameKit, specifically Game Center, in your project. At the time of creating this tutorial, an Apple Developer account costs $99 a year and provides a variety of features in addition to what is covered in this tutorial. Without a developer account, features such as achievements, leaderboards, and multiplayer will not be feasible through this tutorial, but you may still follow along to create the games that we've created here.

## Configuring Game Center in App Store Connect

Before we begin development, there are a couple housekeeping things that need to be addressed. This section of the tutorial will provide the setup for these essential tasks.

1. Create an Xcode project. Under the iOS tab, select App for the template, and then hit next. Then, for the Organization Identifier, enter something relevant to either you or your organization. Since my team is doing this project through GVSU we used gvsu, but all that really matters is that it's something you can remember and use. For Interface, select SwiftUI instead of Storyboard, and then for Language ensure that Swift is the selected language instead of Objective-C, although in order to use SwiftUI it should clamp the language to Swift. The rest of the settings don't matter too much, so don't worry about them for our use case. The important thing is that you make note of your Bundle Identifier, which is created based on your Product Name and Organization Identifier.

2.  In App Store Connect, add an app to your account that matches the Bundle Identifier from the previous step. Enable this version of your app for Game Center and ensure Game Center is checked in the 1.0 Prepare for Submission tab. You should see a Game Center section under Growth & Marketing, where we will later add our achievements. It is important to note that since we are doing this project through our university, our professor had to configure this step since we do not have a developer account and didn't want to pay $99 for one, so the result of this step may vary. If this doesn't work for you, refer to the following Apple documentation:

[Overview of Game Center](https://developer.apple.com/help/app-store-connect/configure-game-center/overview-of-game-center)

## Enabling Game Center In Xcode:

In your Xcode project, click on the top level of the app (the folder with the App Store logo on it and click the + on the taskbar. Type in Game Center, and add it to the project. This should work as long as the previous setup step is complete. If successful, you should see Game Center in the Signing & Capabilities tab.

## Initializing Game Center

The first step in utilizing GameKit is initializig Game Center. Game Center is what makes GameKit features such as achievements, leaderboards, and multiplayer possible. It is essentially the backbone that GameKit is built upon. If you try to access Game Center features without being authenticated, your game will receive the `GKError.Code.notAuthenticated` error.

[Enabling and configuring Game Center](https://developer.apple.com/documentation/gamekit/enabling-and-configuring-game-center)

To enable Game Center, follow these steps:
1. In Xcode, select the 
