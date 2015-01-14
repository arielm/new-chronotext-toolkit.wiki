**Starting point:**  
- [safetydank's Cinder fork / android-dev branch / commit fecbb291](https://github.com/safetydank/Cinder/tree/fecb2914adce1b081a1ed0884f1c0289b8923af8/android)
- Updated files to replace (TODO: link)

**Pre-requisites:**
- boost 1.53 in the top Cinder directory (should be there by default)
- OSX 10.9.5 (other versions may work as well)
- Android NDK r10b (any version supporting gcc 4.8 should work)

1) Quickstart:  
    `cd Cinder/android`  
    `. ./setup-android`  

2) Define the NDK_MODULE_PATH variable, e.g.  
    `export NDK_MODULE_PATH=~/Documents/Cinder/android/prebuilt`  

3) Build libcinder.a (currently: only for the arm-v7 architecture):  
    `ndk-build -j4`  
