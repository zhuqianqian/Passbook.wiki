After you clone or download the source code of Passbook, you _**cannot**_ build it directly since some IDs are not included. You have to add the IDs or change the source to build the project.

You have to use **[Android Studio](http://developer.android.com/tools/studio/index.html)** to build the project with the required Android SDK and Build Tools installed (The versions are specified in [build.gradle](https://github.com/zhuqianqian/Passbook/blob/master/app/build.gradle)) .

**If you want to build the free version**, which includes Google Admob Ads, do the following:
Create a new file under src/free/res/values/ directory and put the following content in the file:
```xml
<?xml version="1.0" encoding="utf-8"?>
<resources>
  <string name="app_id" translatable="false">XXX</string>
  <string name="admob_ad_unit" translatable="false">YYY</strings>
</resources>
```
Replace XXX and YYY with your own Google Cloud Project ID and Admob Unit ID respectively. If you do not care about them, just put some random number and it will also do for the build. The output Android App will also function except for the ads and synchronization.

**If you want to build the paid version**, perform these steps:
Create a new file under src/paid/res/values/ directory and put the following content in the file:
```xml
<?xml version="1.0" encoding="utf-8"?>
<resources>
  <string name="app_id" translatable="false">XXX</string>
</resources>
```
Replace XXX with your own Google Cloud Project ID or a random number if you do not care about the synchronization.