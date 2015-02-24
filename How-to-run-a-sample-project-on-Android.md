**Starting point:**
- [How to build Cinder 0.8.5 for Android and the new-chronotext-toolkit](https://github.com/arielm/new-chronotext-toolkit/wiki/How-to-build-Cinder-0.8.5-for-Android-and-the-new-chronotext-toolkit)

**Pre-requisites:**
- Relevant [Cinder blocks] (https://github.com/arielm/new-chronotext-toolkit/wiki/Cinder-blocks-associated-with-the-new-chronotext-toolkit) in place (The *TextTree* sample only requires the *new-chronotext-toolkit* block)
- Android device connected and accessible via `adb`

1) Define the `CINDER_PATH` variable, e.g.  
`export CINDER_PATH=~/Documents/Cinder`

2) Go to the sample's `android` folder  
`cd $CINDER_PATH/blocks/new-chronotext-toolkit`  
`cd samples/TextTree/android`  

3) Setup (first time only)  
`./setup.sh`  

4) Compile (C++)  
`ndk-build -j8` (note: *-j8* depends on the number CPU cores)  

5) Compile (Java) and package  
`ant debug` (note: *debug* is not related to performance, unlike with XCode or VS) 

6) Deploy on device  
`adb install -r bin/TextTree-debug.apk`  