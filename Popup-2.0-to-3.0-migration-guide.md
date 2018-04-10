## Breaking Change
The Popup's attachmentBehavior option of `none` has been removed and replaced with `push`.

## Steps for uplifting
If you were previously using an attachmentBehavior of `none` update your attachmentBehavior to be `push`.

```diff
- <Popup attachmentBehavior="none" /> 
+ <Popup attachmentBehavior="push" />
```

No other changes are necessary.