## be-host feels native on iOS

ID: i9gt2w · When: iOS release · Certain: yes

On iOS, back navigation, sheets, long press, text selection and scrolling behave the way iOS users expect. For scrolling, this means native-accurate acceleration curves.

## be-host-native apps are restricted to comply with app store "mini-app" rules

ID: qf8fa1 · When: iOS 3rd party apps · Certain: yes

(2026)

This will likely involve running be-host-native apps fully in a sandboxed browser session, basically turning all be-host-native apps into web-native apps that run a be-host runtime. For the best experience, third party apps need to deploy as their own separate apps to the app store. Only be-host-native apps listed on a list may be allowed to load, other apps will need to error or link out to a web browser, depending on what is acceptable. Testing apps you develop will need to be done via a browser or a custom development tool and cannot be done in the main be-host app.

## A flag in the code makes it possible to have ideal quality be-host-native apps

ID: 4e5y03 · When: backlog · Certain: no

It would be nice to have support in the code for proper good quality be-host-native apps on iOS, but a real build of this could not be deployed to the app store in any region.
