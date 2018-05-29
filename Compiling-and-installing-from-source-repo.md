installing from forked repo, your fix has been added: beyonderyue/ios-secp256k1

Brew install autoconf
Brew install automake

Brew install lib tool

./secp256k1.sh - update uncomment gitCloneSrc

Run ./secp256k1.sh

IN TARGET SETTING
-Link Framework in Xcode
-update “Framework Search Paths” to your framework directory + recursive
-update “User Header Search Paths” to your framework directory + recursive
IN PROJECT SETTING (NOT TARGET SETTING)
-update “User Header Search Paths” to your framework directory + recursive
