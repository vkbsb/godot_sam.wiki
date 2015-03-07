So you have cloned godot_sam under modules directory in godot source.
Now lets' look at how to get this running under android.

* Compile GoDot for Android (scons platform=android target=release)
* Copy the .so file created under bin directory to **platform/android/java/libs/armeabi/libgodot_engine.so**
* **cd platform/android/java** and run **ant release**
* You should see Godot-release-unsigned.apk under **platform/android/java/bin**
* Set the above apk as custom package under android export.

This will make sure that your module is ready in the android build. Now you can export the games / scenes that use godot_sam in them.