**Starting point:**
- Cinder 0.8.5: from [github](https://github.com/cinder/Cinder/tree/v0.8.5) or [pre-packaged](http://libcinder.org/releases/cinder_0.8.5_mac.zip).
- A [few files](https://github.com/arielm/patches/tree/master/cinder_0.8.5) to replace.

If you don't want to rebuild, you should be ready to develop for OSX and iOS with the toolkit. Otherwise...
 
**Prerequisites:**
- OSX 10.10.3 (other versions may work)
- XCode 6.3.1 (other versions may work)
- *Command Line Tools* for your OSX + XCode pair.

1) Rebuild Boost via the [chronotext-boost repository](https://github.com/arielm/chronotext-boost/tree/1.53).

2) Rebuild Cinder:  
`cd Cinder/xcode`  
`./fullbuild.sh` 

**Notes:**
- Libraries will be built for the following targets: OSX (i386, x86_64) and iOS (armv7, arm64, i386, x86_64.)
- iOS apps based on Cinder's *AppNative* are not working anymore when using *modern* XCode + iOS SDK pairs (in any case: iOS apps based on the [CinderSketch](https://github.com/arielm/new-chronotext-toolkit/blob/master/src/chronotext/cinder/CinderSketch.h) system are fully-supported...)
