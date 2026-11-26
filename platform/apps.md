## Previewing an app is safe even if the app is malicious

ID: ko4jjn · When: backlog · Certain: yes

be-host can run an app to show a preview of what it draws, automatically and on your own machine, even when the app was sent to you by someone trying to harm you. A previewed app can't read other documents, reach the network, or keep running once the preview is gone. This is the least an app can be trusted with. This trust level could mandate software rendering, stronger isolation, or other performance-reducing features for security and hardening. Special care needs to be taken implementing this.

## Installing an app is a separate, higher level of trust

ID: 9gpy5e · When: 3rd party apps · Certain: yes

Installing an app, so that it shows up when making new documents and wherever else apps appear, is an explicit step distinct from previewing. be-host shows what an installed app can access before you install it, and many permissions cannot be granted this way, instead requiring explicit prompts. Some dangerous permissions may be very annoying to grant, especially for unsigned apps.

## Installed apps are still well sandboxed

ID: oqwxff · When: backlog · Certain: yes

While it is a higher level of trust to install apps, apps should still be well sandboxed and it should be as safe or safer to install a mallicious app than it is to visit a mallicious website. Special care needs to be taken here.

## be-host-native apps are installed as documents

ID: q9hr09 · When: 3rd party apps · Certain: yes

## The app protocol doesn't depend on any GUI framework

ID: 2lcgsa · When: 3rd party apps · Certain: yes

An app can be written with any GUI framework that can render offscreen, not only beui. The protocol between be-host and an app contains no concepts of one framework, so a framework like egui can be used unchanged. beui is the SDK's recommended framework, not a requirement.

## Web technology apps are supported on every platform

ID: 59z42w · When: be-host-native apps · Certain: yes

An app can be built with HTML, CSS and JavaScript and runs on every platform be-host supports, with the same document, sharing and history features as any other app.

## An app, including 3rd party apps, can offer its own way in

ID: lmrh7s · When: backlog · Certain: maybe

The file tree is not the only way to reach an app's documents. An app can offer an entry point of its own, the way the Google Sheets app opens to a list of your sheets and a button to make one. A 3rd party app could make its own app be the preferred way to view its documents, with a manual bypass available if it also offers a be-host-native version. Specific examples of possibilities: a separate mobile app, a separate native app, a separate website, etc.

## Another product can connect to your account and edit its documents

ID: miya9s · When: backlog · Certain: yes

A third party's own product, with its own website and login, can be connected to a person's account and edit documents of its formats, wherever they are and on any server, without our involvement. The person can see and revoke each connection, and these connections show up in the share menus to relevant documents.

