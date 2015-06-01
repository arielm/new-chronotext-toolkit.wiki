**Starting point:**
- [Preparing your Mac for Android software development](https://github.com/arielm/new-chronotext-toolkit/wiki/Preparing-your-Mac-for-Android-software-development)
- [Safetydank's Cinder fork / android-dev branch / commit fecbb291](https://github.com/safetydank/Cinder/tree/fecb2914adce1b081a1ed0884f1c0289b8923af8)
- A [few files](https://github.com/arielm/patches/tree/master/cinder_android_0.8.5) to replace.

**Pre-requisites:**
- OSX 10.10.3 (other versions may work)
- [NDK r10e](https://developer.android.com/tools/sdk/ndk) (any version supporting GCC 4.9 should work)
- [SDK Tools r24.2.0](http://developer.android.com/tools/sdk/tools-notes.html), with SDK Platform 16 (other versions may work)

1) Quickstart:  
    `cd Cinder/android`  
    `. ./setup-android`  

2) Define the NDK_MODULE_PATH variable, e.g.  
    `export NDK_MODULE_PATH=~/Documents/Cinder/android/prebuilt`  

3) Build libcinder.a:
    `ndk-build -j4`  

**Notes:**
- The only supported architecture is arm-v7:
  - Older ARM architectures are not supported anyway on Android 4+ systems.
  - Architectures like Intel or MIPS not mostly irrelevant.
  - Support for ARM 64-bit will follow (meanwhile: 64-bit devices are capable of running 32-bit apps.)
- Android apps based on Cinder's *AppNative* are not intended to work (in any case: Android apps based on the [CinderSketch](https://github.com/arielm/new-chronotext-toolkit/blob/master/src/chronotext/cinder/CinderSketch.h) system are fully-supported...)
- Boost can be rebuilt for Android via the [chronotext-boost repository](https://github.com/arielm/chronotext-boost).