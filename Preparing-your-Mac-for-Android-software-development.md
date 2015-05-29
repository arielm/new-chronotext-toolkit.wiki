**Pre-requisites**
- OSX 10.9.5 (other versions may work.)
- Java SDK and Apache Ant, both running from the command-line.

**Install SDK**
- Download [SDK Tools r23.0.2](http://dl.google.com/android/android-sdk_r23.0.2-macosx.zip) (other versions may work.)
- Extract archive, e.g. resulting in the following folder: `~/Downloads/android-sdk-macosx`
- Create the `android-sdk` symbolic link:
```
cd $HOME
ln -s ~/Downloads/android-sdk-macosx android-sdk
```

**Install NDK**
- Download [NDK r10b](http://dl.google.com/android/ndk/android-ndk32-r10b-darwin-x86_64.tar.bz2) (other versions may work.)
- Extract archive, e.g. resulting in the following folder: `~/Downloads/android-ndk32-r10b-darwin-x86_64`
- Create the `android-ndk` symbolic link:
```
cd $HOME
ln -s ~/Downloads/android-ndk32-r10b-darwin-x86_64 android-ndk
```

**Create Terminal shortcuts**
- Open Terminal
- `touch ~/.bash_profile`
- `open ~/.bash_profile`
- Assuming TextEdit (or a similar app) has been launched, insert the following:  
`export PATH=${PATH}:~/android-sdk/tools`  
`export PATH=${PATH}:~/android-sdk/platform-tools`  
`export PATH=${PATH}:~/android-ndk`  
- Save the file and close TextEdit
- `source ~/.bash_profile`
- Leave Terminal, for changes to take effect.
- Next time you enter Terminal, commands such as `adb` or `ndk-build` will be available

**Install additional SDK components**
- Open Terminal and launch the SDK Manager via the `android` command
- The [latest stable release of the new-chronotext-toolkit](https://github.com/arielm/new-chronotext-toolkit/tree/v4.0.0) requires the following components:
  + Tools
    - Android SDK Tools r23.0.2
    - Android SDK Platform-tools r21
    - Android SDK Build-tools r21.1.2
  + Android 4.0.3 (API 15)
    - SDK Platform
    - ARM EABI v7a System Image
    - Google APIs