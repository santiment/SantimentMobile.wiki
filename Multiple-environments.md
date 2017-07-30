## Library Installation

Start integration with command in terminal:

```
npm install react-native-config --save
```

Alternatively, you can use `yarn` instead of `npm`:

```
yarn add react-native-config
```

Don't forget to link the library:

```
react-native link react-native-config
```

Next step is to setup your IDE.

## Xcode environment

Click at `Product -> Schemes -> Manage Schemes`. You will see new window with list of currently existing schemes in the project.

Add new scheme, name it, for example, `Staging` and click `Edit` button. In new window, select `Build -> Pre-actions` and type the script:

```
echo "staging.env" > /tmp/envfile
```

Note that `staging.env` is a relative path to configuration file for `Staging` scheme. The `.env` file should be located in project's root directory. If you want to place it in any other directory, change the path, for example:

```
echo "app/config/staging.env" > /tmp/envfile
```

The script above will search for configuration file named `staging.env` in project's `app/config` directory.

Now do the same for your primary scheme. It's a common practice to use primary scheme, created automatically by Xcode, for production builds. But, anyway, you can have as many configurations as you need.

Now let's change few settings in Xcode project:

- Open .xcodeproj file and select `Build Settings` tab.
- Find `Preprocess Info.plist File` and set it to `Yes` value.
- Also, set `Info.plist Preprocessor Prefix File` to `${CONFIGURATION_BUILD_DIR}/GeneratedInfoPlistDotEnv.h`.
- Set `Info.plist Other Preprocessor Flags` to `-traditional`.

The last thing is to create `.env` file for each of your project schemes and put them at correct paths.

## Android Studio environment

Edit your module Gradle file (should be stored at `android/app/build.gradle` path):

```
apply plugin: "com.android.application"
apply plugin: 'io.fabric'

project.ext.envConfigFiles = [
        staging: "staging.env",
        production: "production.env",
]

apply from: project(':react-native-config').projectDir.getPath() + "/dotenv.gradle"
```

This is how it should look after your edits. Each key within `project.ext.envConfigFiles` is a name of product flavor (similar to schemes in Xcode). Each value is a path to environment file for specified product flavor.

Now create product flavors:

```
android {

	...
	
	productFlavors {
        production {
            applicationId 'com.company.yourapp'
        }

        staging {
            applicationId 'com.company.yourapp.stg'
        }
    }
}
```

To build and run app with specific (not default) flavor, type commands in terminal:

```
react-native run-android --variant <flavor and build type>
```

Replace `<flavor and build type>` with name of preferred flavor and one of standard build types: `Debug` or `Release`. Example:

```
react-native run-android --variant productionDebug
react-native run-android --variant stagingDebug
react-native run-android --variant stagingRelease
```
