KasmVNC provides a growing list of features, which have various support depending on your local operating system, browser, and browser version. This is a compilation of support for various features across different browsers. Browsers that are a fork of Chromium should work within the same versions of Chrome, therefore, we do not list all the various browsers based on Chromium, with the exception of MS Edge.

Feature            | Firefox  | Chrome | Edge  | IE  | Safari  | Safari iOS | Chrome Android
-------------------|----------|--------|-------|-----|---------|------------|----------------
General            | >= 60    | >= 61  | >= 17 | - | >= 12<sup>1</sup> | 14<sup>1</sup> | >= 80<sup>2</sup>
Game Pointer Mode  | >= 60    | >= 61  | >= 17 | - | - | - | >= 80<sup>2</sup>
Pointer Lock       | >= 60    | >= 61  | >= 17 | - | - | - | >= 80<sup>2</sup>
Webp Images        | >= 65    | >= 61  | >= 79 | - | - | - | >= 80<sup>2</sup>
Seamless Clipboard | -        | >= 62  | >= 79 | - | - | - | >= 80<sup>2</sup>
Binary Clipboard   | -        | >= 62  | >= 79 | - | - | - | >= 80<sup>2</sup>

<sup>1</sup> Safari does not support basic auth on a websocket connection. Safari will work if alternative authentication is integrated as is the case for the Kasm Workspaces Platform.

<sup>2</sup> Our testing abilities are limited to Chrome version 80 and higher on Android devices.