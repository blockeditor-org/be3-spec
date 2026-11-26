## Taking over an account does not reveal its content

ID: fj2uky · When: user release · Certain: yes

Because user data is end to end encrypted and the server cannot have access to the encryption keys, signing into an account is not enough to be able to view documents. You need to authorize the sign-in from another device, or use a recovery phrase. A design where password entropy is shared between the encryption key and the server is ruled out. Server administrators cannot recover your data if you lost access to all your devices and your recovery phrase.

## Anyone can run their own server

ID: s7ba67 · When: user release · Certain: yes

A person or organization can host a be3 server themselves, including authentication and data storage. be-host has a default server, but it easily supports third party servers. Third party be3 apps that have their own entrypoint (for example their own website, or their own mobile app) should also allow this, but do have the technical ability to impose restrictions.

## (Open) Agent accounts

ID: vrpflu · When: user release · Certain: yes

You may grant scoped access to AI agents or CLI tools by creating an agent account for them, which is a sub-account of your own account and requires explicitly granted access. (Open): Can you share a document with one of your agent accounts even if you don't have Manage permission on it?
