![FolioReader logo](https://raw.githubusercontent.com/FolioReader/FolioReaderKit/assets/folioreader.png)

 <h1 align="center"> <strong>Welcome to the FolioReader-Android wiki!</strong></h1>

FolioReader-Android is an ePub reader and parser framework written in Java.

### Usage

First add activity tag for FolioActivity in your AndroidManifest.xml

```xml
<activity
    android:name="com.folioreader.ui.folio.activity.FolioActivity"
    android:configChanges="orientation|screenSize"
    android:theme="@style/AppTheme.NoActionBar"/>
```

To use FolioReader, get singleton object of **FolioReader**.

```java
FolioReader folioReader = FolioReader.getInstance(getApplicationContext());
```

Call the function openBook().

##### opening book from assets

```java
folioReader.openBook("file:///android_asset/adventures.epub");
```
##### opening book from raw

```java
folioReader.openBook(R.raw.barrett);
```