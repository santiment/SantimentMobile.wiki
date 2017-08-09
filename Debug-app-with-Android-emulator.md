Open terminal and select the directory where your instance of Android SDK located. Then, type:

```
cd emulator
./emulator -list-avds
```

You should see list of available emulators. Choose one of them for debugging and type:

```
./emulator @<emulator_name>
```

Don't forget to replace `<emulator_name>` with one of emulators listed above. For example:

```
./emulator @Pixel_API_26
```

Now the simulator should be launched. When Android is loaded, just type:

```
react-native run-android
```

The last command will initiate debug process.
