Starting point: [safetydank's Cinder fork / android-dev branch / commit fecbb291](https://github.com/safetydank/Cinder/tree/fecb2914adce1b081a1ed0884f1c0289b8923af8/android)

**Pre-requisites (alternative versions may work as well):**
* boost 1.53 in the top Cinder directory (should be there by default)
* OSX 10.9.5
* Android NDK r10b

**Quickstart:**  
    `cd Cinder/android`  
    `. ./setup-android`  
    `export NDK_MODULE_PATH=$CINDER_PATH/android/prebuilt`  
    `ndk-build -j4`  
