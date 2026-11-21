### XR

XR nær yfir helstu birtingarmyndir á borð við viðbættan veruleika (AR) og sýndarveruleika (VR), auk þess rýmis og millistiga sem liggja þar á milli. [OpenXR](https://www.khronos.org/openxr/) er nýr opinn staðall sem er ætlaður til notkunar á mörgum mismunandi kerfum (cross-platform standard).

#### XR þróunarumhverfi

- [Google ARCore](https://developers.google.com/ar), [Documentation](https://developers.google.com/ar/develop), [XR Glasses](https://www.android.com/xr/)
- [Meta](https://developers.meta.com/vr/develop/iwsdk/), [Meta glasses](https://www.meta.com/en-gb/emerging-tech/)
- [Apple ARKit](https://developer.apple.com/augmented-reality/), [Apple Vision Pro](https://www.apple.com/apple-vision-pro/) 

---

### WebXR

[WebXR](https://immersiveweb.dev/) er safn opinna staðla sem gerir AR og VR kleift í vöfrum. <br>

1. [Three.js Augmented Reality](https://threejsresources.com/ar)
1. WebXR með Three.JS [kóðasýnidæmi](https://threejs.org/examples/?q=webxr).
1. Tutorial: Hello WebXR (sólblóm, v0.126.0); [vefgrein](https://developers.google.com/ar/develop/webxr/hello-webxr) og [myndband](https://www.youtube.com/watch?v=gAzIkjkJSzM)
1. [WebAR nemaverkefni](https://github.com/GunnarThorunnarson/FORR3FV05EU/blob/master/docs/AR/readme.md)


<details>

<summary>Tutorials og tilraunir</summary>

<br>

- [WebAR experiments](https://shirinstar.github.io/webAR_experiments_page/#webxr)
- [Grae n](https://www.youtube.com/channel/UC_EkMqKOm7Ej_g03Ryv0UZw/videos) 
- WebXR Image Tracking: 
   - [WebAR with Image Marker Detection](https://www.queppelin.com/webar-with-image-marker-detection/)
   - [What is WebXR Image Tracking](https://engine.needle.tools/docs/how-to-guides/xr/image-tracking.html#what-is-webxr-image-tracking) 
   - [Image Tracking with Webxr (tutorial)](https://www.youtube.com/watch?v=9LwTDKWC9G0&t=77s) 
   - [Creating good markers](https://github.com/Carnaux/NFT-Marker-Creator/wiki/Creating-good-markers). 

<!--
Gamalt:
- [AR on the Web Masterclass: from Zero to Expert](https://www.webxracademy.com/masterclass) _(kostar)_
- [NikLever](https://www.youtube.com/playlist?list=PLFky-gauhF45UADAbdYMla_Gl4uz9O-Lh) og [kóðaskrár](https://github.com/NikLever/Learn-WebXR) 
-->

</details>

---

### Að vinna með WebAR 
1. Við þurfum síma/spjaldtölvu með ARCore stuðning, sjá [ARCore supported devices](https://developers.google.com/ar/devices#google_play_devices).
1. Notaðu `Live Server` og [Local Port Forwarding í VS Code](https://code.visualstudio.com/docs/editor/port-forwarding) í tölvunni (ath. vera loggaður á símanum líka á GitHub).
1. WebXR virkar ekki í Firefox eða Safari
1. [WebXR Viewer fyrir Iphone](https://apps.apple.com/us/app/webxr-viewer/id1295998056)
1. WebXR virkar aðeins yfir öruggar **HTTPS**-tengingar, localhost virkar þó án https (td. Live Server).

