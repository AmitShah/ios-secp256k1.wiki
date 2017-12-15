Welcome to the ios-secp256k1 wiki!

Issues:

If you try to publish this in the appstore with framework file, you will likely get rejected, you must only include the library that is needed for a particular build :(

i.e. ipo -info secp256k1 
Architectures in the fat file: secp256k1 are: armv7 armv7s i386 x86_64 arm64 

https://stackoverflow.com/questions/32501484/ios-universal-framework-is-creating-issue-while-submitting-to-app-store

what you will have to do includes; http://ikennd.ac/blog/2015/02/stripping-unwanted-architectures-from-dynamic-libraries-in-xcode/