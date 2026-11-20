Útvíkkaður veruleiki (XR) er hugtak sem vísar til alls konar blandaðs umhverfis raunveruleika og sýndarveruleika, sem og samskipta manna og véla sem verða til með tölvutækni og klæðanlegum búnaði. Bókstafurinn „X“ stendur fyrir breytilega stærð sem getur táknað hvers kyns núverandi eða framtíðar tækni á sviði rýmislegrar tölvuvinnslu (spatial computing).

XR nær meðal annars yfir helstu birtingarmyndir á borð við viðbættan veruleika (AR) og sýndarveruleika (VR), auk þess rýmis og millistiga sem liggja þar á milli.

[OpenXR](https://www.khronos.org/openxr/) er nýr opinn staðall sem er ætlaður til notkunar á mörgum mismunandi kerfum (cross-platform standard).

#### AR þróunarumhverfi

- [Google ARCore](https://developers.google.com/ar) 
   - [Documentation](https://developers.google.com/ar/develop)
   - [XR Glasses](https://www.android.com/xr/)
- [Apple ARKit](https://developer.apple.com/augmented-reality/)  
   - [Apple Vision Pro](https://www.apple.com/apple-vision-pro/) 

---

### WebXR

[WebXR](https://immersiveweb.dev/) is a group of open standards that allows AR and VR in browsers, <br>

1. Kynning og samantekt um WebAR, [vefgrein](https://medium.com/life-at-apollo-division/web-augmented-reality-in-2022-db695edf3288).
1. Prófaðu með símanum þínum WebAR með Three.js [kóðasýnidæmi](https://threejs.org/examples/?q=webxr).
1. Tutorial: Hello WebXR (sólblóm, v0.126.0); [vefgrein](https://developers.google.com/ar/develop/webxr/hello-webxr) og [myndband](https://www.youtube.com/watch?v=gAzIkjkJSzM)
1. [AR nemaverkefni](https://github.com/GunnarThorunnarson/FORR3FV05EU/blob/master/docs/AR/readme.md)


<details>

<summary>Aðrir tutorials</summary>

<br>

- [NikLever: Learn to Create WebXR, VR and AR, Experiences with Three.JS](https://www.youtube.com/playlist?list=PLFky-gauhF45UADAbdYMla_Gl4uz9O-Lh) og [kóðaskrár](https://github.com/NikLever/Learn-WebXR) 
- Til að prófa jaðarlausnir skoðaðu [WebAR experiments](https://shirinstar.github.io/webAR_experiments_page/#webxr).
- [Grae n](https://www.youtube.com/channel/UC_EkMqKOm7Ej_g03Ryv0UZw/videos) _(youtube myndbönd)_
- WebXR Image Tracking: 
   - [WebAR with Image Marker Detection](https://www.queppelin.com/webar-with-image-marker-detection/)
   - [What is WebXR Image Tracking](https://engine.needle.tools/docs/how-to-guides/xr/image-tracking.html#what-is-webxr-image-tracking) 
   - [Image Tracking with Webxr (tutorial)](https://www.youtube.com/watch?v=9LwTDKWC9G0&t=77s) 
   - [Creating good markers](https://github.com/Carnaux/NFT-Marker-Creator/wiki/Creating-good-markers). 
- [AR on the Web Masterclass: from Zero to Expert](https://www.webxracademy.com/masterclass) _(kostar)_


</details>


#### Að vinna með WebAR 
1. Við þurfum síma/spjaldtölvu með ARCore stuðning, sjá [ARCore supported devices](https://developers.google.com/ar/devices#google_play_devices).
1. Notaðu `Live Server` og [Local Port Forwarding í VS Code](https://code.visualstudio.com/docs/editor/port-forwarding) í tölvunni (ath. vera loggaður á símanum líka á GitHub).
1. WebXR virkar ekki í Firefox eða Safari
1. [WebXR Viewer fyrir Iphone](https://apps.apple.com/us/app/webxr-viewer/id1295998056)
1. WebXR only works over secure **HTTPS** connections, with the exception that non-SSL HTTP servers running on localhost are allowed (td. Live Server). 

<!--  
- Hætt: [Hololens](https://www.microsoft.com/en-us/hololens), [Lightform](https://lightform.com/). 
- Ef Chrome vafri virkar ekki, prófa þá Chrome Dev vafra. 
- [WebXR Viewer fyrir Iphone](https://apps.apple.com/us/app/webxr-viewer/id1295998056)
-->


---

<!--

#### AR Nemendaverkefni (dæmi)

- [Epli (AR)](https://kristjanomar.github.io/docs/)
- [Körfubolti (AR)](https://hroihrolfs.github.io/vidmotsforr_2024/)
- [Emil bodyscan](https://github.com/GilliGalli/FORR3FV05EU-lokaverkefni?tab=readme-ov-file) 
- [Andlit með gleraugu (app)](https://github.com/ThorgeirKa/vidmotsforritun_lokaverk)  
-->