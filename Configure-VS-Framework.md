## Add VSAumentia

* Create new Android Studio **Blank Activity** project. ( **Using Android Plugin Version 1.0.0** )
  <br/>
  The minimum SDK should be **API 14**

<img src="https://s3-us-west-1.amazonaws.com/aumentia/wiki/visualsearch_android/pic1.png" width=700 />

* Import the library.
<br/>
You can locate it in the sample code:
<br/>
<code>
HelloVisualSearch/VSAumentia/VSAumentia.aar
</code>
<br/><br/>
Double click over the **app** folder:
<br/>
<code>
<br/>
New -> Module -> Import .JAR or .AAR Package -> browser VSAumentia.aar file -> Finish 
</code>
<br/><br/>
<img src="https://s3-us-west-1.amazonaws.com/aumentia/wiki/visualsearch_android/pic2.png" width=700 />
<br/><br/><br/>
<img src="https://s3-us-west-1.amazonaws.com/aumentia/wiki/visualsearch_android/pic3.png" width=700 />
<br/><br/>
You should reach the following view:
<br/><br/>

<img src="https://s3-us-west-1.amazonaws.com/aumentia/wiki/visualsearch_android/pic4.png" width=700 />

<br/><br/>

Add the below line to your **dependencies** block in Gradle:
<br/>
<code>
compile project(':VSAumentia')
</code>
<br/><br/><br/>
<img src="https://s3-us-west-1.amazonaws.com/aumentia/wiki/visualsearch_android/pic5.png" width=700 />
<br/><br/>
**Now you should be able to import the library and start using it!**

<br/><br/>

## Setup VSAumentia

### Using the built in camera

**Init the Visual Search Engine**

```java
// FrameLayout where we will add the camera view
frame = (FrameLayout) findViewById(R.id.cameraFrameId); 

vsAumentia = new VSAumentia(this, API_KEY, VSAumentia.SCREEN_ORIENTATION_PORTRAIT, PreviewSizeWidth, PreviewSizeHeight, true, ImageFormat.NV21, frame);
```
  - API_KEY - The provided key to unlock the engine
  - PreviewSizeWidth, PreviewSizeHeight - Preview size you want to display
  - Enable / disable the auto focus and set the preview format (i.e. YUV or RGB )
  - Create a FrameLayout where the camera will be added

**Filter results**

We recommend to enable the filter. It will decrease a little the frame rate but it will reduce the chances of getting false positive results.

```java
// Filter results
vsAumentia.enableFilter(true);
```

**Set recognition threshold**

The threshold can be a value between 0 to 10.
<br/><br/>
0 -> almost any image, even the ones with very weak fingerprints, will be added to the pool
<br/>
10 -> only rich texture images will be added to the pool
<br/><br/>
 
  <b>A pool is stronger and better in terms of recognition when it has images with higher score.</b>

```java
// Only images with a score of 5 or bigger will be added to the matching pool
vsAumentia.setRecognitionThreshold(5);
```

**Register the callback**

In order to receive the matching results, you'll need to register the callback and implement its methods:

```java
public class MainActivity extends ActionBarActivity implements OnImageMatched
```

```java
// Register callback
vsAumentia.setImageRecognitionCallback( this );
```

```java
@Override
public void onImageMatchedResult(int i) 
{        
}
```