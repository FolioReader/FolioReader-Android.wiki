#### Receive Highlight Events

you can get highlight event in your main application when a new highlight is added, removed or modified.
the data in the highlight is received as [Highlight](https://github.com/FolioReader/FolioReader-Android/wiki/Highlight) and its respective action as [HighlightAction](https://github.com/FolioReader/FolioReader-Android/wiki/Highlight-Action)

```java
folioReader.registerHighlightListener(new OnHighlightListener() {
    @Override
    public void onHighlight(HighLight highlight, HighLight.HighLightAction type) {
        // Do something with the received highlight
    }
);
```