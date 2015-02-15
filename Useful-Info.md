If you have issues while deploying the app, you face issue any referencing problems

For e.g ``can't find referenced class android.provider.DocumentsContract`` or other

Include the following lines in your ``proguard-project.txt`` 

    -dontskipnonpubliclibraryclasses
    -dontskipnonpubliclibraryclassmembers
    -dontpreverify

For more reference

![proguard settings](https://github.com/jainakhil88/android-commons/blob/master/wiki/proguard-settings.png)