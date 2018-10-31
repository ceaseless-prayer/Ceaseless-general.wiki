This page is intended as alternative for the issues in the different repos (at the moment we have quite a few open issues containing feature requests and it can be difficult to overview them).
Once a suggestion is approved by the team we can add it as a note to the [project plan](https://github.com/orgs/ceaseless-prayer/projects/1).

I would like to reduce the number of open issues as otherwise it may be hard to have an overview about all of them.

Possible features/enhancements:
* Add possibility to send messages directly from the app which then also contain information about the app version, the operating system etc. - a possible software for this would be [doorbell.io](https://doorbell.io/pricing), see their free plan on the pricing page or instabug
* Opt-out analytics and/or crashreports on initial app startup and via the settings

Internal features:
* Run Android lint and XCode static analyze Clang (or OCLint) to detect problems, perhaps already done in the past?
* Detect unused strings to avoid unnecessary translations wih android lint and ijoshsmith`s abandoned strings tool 
* Static code analysis:  [https://fbinfer.com/](https://fbinfer.com/) or [StaCoAn](https://github.com/vincentcox/StaCoAn)
* Security App analysis: [Mobile Security Framework](https://github.com/MobSF/Mobile-Security-Framework-MobSF) or Appknox, Kiuwan, codified Security and others
* Just a thought: include fastlane or hockeyapp(seems to be discontinued and replaced by Microsoft AppCenter)