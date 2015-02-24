**Starting point:**
- [Preparing your Mac for Android software development](https://github.com/arielm/new-chronotext-toolkit/wiki/Preparing-your-Mac-for-Android-software-development)
- [Safetydank's Cinder fork / android-dev branch / commit fecbb291](https://github.com/safetydank/Cinder/tree/fecb2914adce1b081a1ed0884f1c0289b8923af8)
- A [few makefiles](https://github.com/arielm/patches/tree/master/cinder_android_0.8.5) to replace.

**Pre-requisites:**
- Boost 1.53 in the top Cinder directory (should be there by default)
- OSX 10.9.5 (other versions may work)
- [NDK r10b](https://developer.android.com/tools/sdk/ndk) (any version supporting GCC 4.8 should work)
- [ADT 23.0.2](http://developer.android.com/tools/sdk/eclipse-adt.html) or [SDK Tools r23.0.2](http://developer.android.com/tools/sdk/tools-notes.html), with SDK Platform 15 (other versions may work)

1) Quickstart:  
    `cd Cinder/android`  
    `. ./setup-android`  

2) Define the NDK_MODULE_PATH variable, e.g.  
    `export NDK_MODULE_PATH=~/Documents/Cinder/android/prebuilt`  

3) Build libcinder.a (currently: only for the arm-v7 architecture):  
    `ndk-build -j4`  