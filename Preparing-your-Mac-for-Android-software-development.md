**Pre-requisites**
- OSX 10.9.5 (other versions may work)
- Java (TODO: describe further)

**SDK**
- Download [SDK Tools r23.0.2](http://dl.google.com/android/android-sdk_r23.0.2-macosx.zip)
- Extract archive, e.g. resulting in the following folder: `~/Downloads/android-sdk-macosx`
- Create the `android-sdk` symbolic link:
```
cd $HOME
ln -s ~/Downloads/android-sdk-macosx android-sdk
```

**NDK**
- Download [NDK r10b](http://dl.google.com/android/ndk/android-ndk32-r10b-darwin-x86_64.tar.bz2)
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
- Assuming the TextEdit app (or similar) has been launched, insert the following:  
`export PATH=${PATH}:~/android-sdk/sdk/tools`  
`export PATH=${PATH}:~/android-sdk/platform-tools`  
`export PATH=${PATH}:~/android-ndk`  
- Save file and exit TextEdit
- `source ~/.bash_profile`
- Exit Terminal (for changes to take effect)

**SDK Manager setup***
- Open Terminal and type `android`
- The current version of the toolkit is known to work with the following components (TODO)