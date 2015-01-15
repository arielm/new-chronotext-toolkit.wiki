**Starting point:**
- [How to build Cinder 0.8.5 for Android and the new-chronotext-toolkit](https://github.com/arielm/new-chronotext-toolkit/wiki/How-to-build-Cinder-0.8.5-for-Android-and-the-new-chronotext-toolkit)

**Pre-requisites:**
- Relevant [Cinder blocks] (https://github.com/arielm/new-chronotext-toolkit/wiki/Cinder-blocks-associated-with-the-new-chronotext-toolkit) in place (*TextTree* only requires the new-chronotext-toolkit)
- A properly defined `NDK_MODULE_CHAIN` variable
- Android device connected and accessible via `adb`

1) Open OSX terminal (pointing to your Cinder folder) and enter the sample's folder  
`cd blocks/new-chronotext-toolkit/samples/TextTree/android`  

2) Setup (first time only)  
`. ./setup-android`  

3) Build  
`ndk-build -j4` (note: *-j4* depends on the number CPU cores)  

4) Package  
`ant debug` (note: *debug* is not related to performance, unlike with XCode or VS) 

5) Deploy on device  
`adb install -r bin/TextTree-debug.apk`  