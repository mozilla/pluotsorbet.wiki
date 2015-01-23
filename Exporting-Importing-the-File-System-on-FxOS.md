## Exporting
1) Connect WebIDE and start dev tools

2) In console run:
```javascript
   cd(frames[0]);
   ```
   and 
```javascript
fs.exportStore(function(blob) {
  var filename = "fs-" + Date.now() + ".json";  
  saveAs(blob, filename);
  console.log("adb pull /sdcard/downloads/" + filename);
});
```

3) Take the `adb pull ...` command the above logs(takes a few seconds) and run it in a real terminal.

## Importing
1) Move your json filesystem dump into the j2me.js directory.

2) Install and run the app in WebIDE and start dev tools

3) In the console:
```javascript
cd(frames[0]);
```
and (replace \<your json file name\>)
```javascript
load("app://j2mejs.mozilla.org/<your json file name>", "blob").then(function(blob) {
  fs.importStore(blob, function() { console.log("imported"); });
});
```