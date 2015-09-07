# Troubleshooting

## Failed to resolve: VisualSearchSDK:visualsearchsdk:x.x.x

Make sure the jcenter repository is added to your top app grade file:

```java
repositories {  
   jcenter()  
}
```

Add the library to the dependencies to the gradle config file within your app folder (not the top one):

```java
dependencies {
    compile 'VisualSearchSDK:visualsearchsdk:0.6.0'
}
```

* The **groupId** is **VisualSearchSDK**
* The **artifactId** **visualsearchsdk**
* Check for the latest version in the release notes

## java.lang.OutOfMemoryError: Java heap space

Increase the heap size

```java
android {
        dexOptions {
            incremental true
            javaMaxHeapSize "2048M"
        }
    }
```

## duplicate files copied in APK xxx

Add to your build.grade:

```java
android {
    packagingOptions {
        exclude 'xxx'
    }
}
```