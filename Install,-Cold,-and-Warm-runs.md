J2ME.js has at least three different kinds of runs

* Install run only happens once, and is expected to be slow, since it spends time optimizing and precompiling the very first run in order to make subsequent runs faster
* Cold runs require starting up both foreground and background midlets, if needed
* Warm runs only require starting up a foreground midlet; the interpreter should already be warm, thanks to being awoken once a minute for background code to run

![](https://cloud.githubusercontent.com/assets/812428/7572315/0a3a174e-f7d2-11e4-811d-5e1a38caa439.png)