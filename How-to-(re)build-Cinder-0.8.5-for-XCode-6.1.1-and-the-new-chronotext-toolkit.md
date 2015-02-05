[Pre-compiled libs](https://github.com/arielm/patches/tree/master/cinder_0.8.5/lib) are available for OSX (i386, x86_64) and iOS (armv7, arm64, i386, x86_64)

**Prerequisites:**
- OSX 10.9.5 (other versions may work)
- XCode 6.1.1
- [Command Line Tools (OSX 10.9) for XCode 6.1.1](https://developer.apple.com/download)

**Starting point:**
- Cinder 0.8.5: from [github](https://github.com/cinder/Cinder/tree/v0.8.5) or [pre-packaged](http://libcinder.org/releases/cinder_0.8.5_mac.zip).
- [Boost 1.5.3](http://sourceforge.net/projects/boost/files/boost/1.53.0)

1) Rebuild boost:
- The [original instructions](http://libcinder.org/docs/v0.8.5/_cinder_boost.html) are demonstrating the principle.
- Simply use this [modified version](https://github.com/arielm/patches/blob/master/boost_1_53_0/tools/build/v2/user-config.jam) of `user-config.jam`.

2) Rebuild Cinder:
- Changes to apply to [cinder.xcodeproj/project.pbxproj](https://github.com/arielm/patches/blob/0382de1f6e38911060aef414eaac73fe054fbb0b/cinder_0.8.5/xcode/cinder.xcodeproj/project.pbxproj#L2538-2747)