## 1st party apps are the same as 3rd party apps

ID: 6oekpo · When: user release · Certain: yes

1st party apps are the same as 3rd party apps, possibly occasionally with some automatic priviledged API access that would require activating a developer mode and enabling safety warnings to give a 3rd party app. In this way, 1st party apps dogfood and prove that the platform is useful and extensible.

## Contact to other users starts outside the app

ID: mx34ku · When: user release · Certain: maybe

be3's 1st party apps do not expose you to unknown users unless you start contact with them outside the app (for example via a link), or you have access to a document they also have which happens through a chain (eg public link -> random users, or private link -> a contact invites their own contact). (Open): are company organizations included? (Open): how strictly should we follow this?

## An update never breaks an existing document

ID: qlr59c · When: user release · Certain: yes

be3's 1st party apps do not break existing documents on update. You can open a document from the very first frozen version in the latest version of that app, and it will still work. An exception is clearly marked prototype-phase 1st party apps that are hard to find and come with explicit warnings.

## You can revert a be-host-native app update

ID: c1cadl · When: backlog · Certain: yes

You can revert updates to be-host-native apps, or use multiple different versions at once for different files. Sometimes features may need to be restricted for old apps in a way that is annoying to bypass, for example if they turn out to have security vulnerabilities.

## be-host-native apps work forever

ID: pvwcoz · When: 3rd party apps · Certain: yes

Once you install a be-host-native app into your workspace, you cannot lose access to it. Sometimes features may need to be restricted for old apps in a way that is annoying to bypass, for example if they turn out to have security vulnerabilities. Support for old APIs is never dropped, a release from the first version of an app that conforms to a frozen API will continue to work forever. This could require special compatibility packages or a bunch of layers of translation, and the experience won't be ideal.

## The share menu is honest about who has access

ID: liva87 · When: user release · Certain: yes

For example, in a company organization when sharing a document you will see that organization administrators have access. This is best effort, sometimes parties have access that we don't know about, like an individual organization document on a company managed device, or if your encryption keys are stored in dropbox.


