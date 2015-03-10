* Create new Android Studio **Blank Activity** project. ( **Using Android Plugin Version 1.0.0** )
  <br/>
  The minimum SDK should be **API 14**

<img src="https://s3-us-west-1.amazonaws.com/aumentia/wiki/visualsearch_android/pic1.png" width=800 />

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
<img src="https://s3-us-west-1.amazonaws.com/aumentia/wiki/visualsearch_android/pic2.png" width=600 />
<br/><br/><br/>
<img src="https://s3-us-west-1.amazonaws.com/aumentia/wiki/visualsearch_android/pic3.png" width=800 />
<br/><br/>
You should reach the following view:
<br/><br/>

<img src="https://s3-us-west-1.amazonaws.com/aumentia/wiki/visualsearch_android/pic4.png" width=800 />

<br/><br/>

Add the below line to your **dependencies** block in Gradle:
<br/>
<code>
compile project(':VSAumentia')
</code>
<br/><br/><br/>
<img src="https://s3-us-west-1.amazonaws.com/aumentia/wiki/visualsearch_android/pic5.png" width=600 />
<br/><br/>
**Now you should be able to import the library and start using it!**