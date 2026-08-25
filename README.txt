Jibon Tailor - GitHub FINAL FIXED package

Upload these files together to the same GitHub Pages folder:
- index.html
- manifest.json
- sw.js
- icon-192x192.png
- icon-512x512.png

Important fix in this build:
- The missing downloadBlobFile() function has been added. This fixes the Download PNG path and the WebView Print/Share fallback that previously failed.
- Chrome uses the normal print dialog.
- Android WebView uses the Android Web Share sheet when navigator.share with files is supported; otherwise it saves the PNG so it can be shared/printed manually.
- Settings triggers keep unique colors.
- Catalog section is kept intact.

Camera note:
The HTML requests the real camera with getUserMedia and also has an Android capture="environment" fallback. If an APK wrapper (including some URL-to-APK builders) opens Gallery instead of Camera, the wrapper's WebView file chooser/Camera permission is the limitation; HTML alone cannot force that wrapper to expose the native camera. The APK must grant CAMERA permission and support capture in its WebView file chooser.
