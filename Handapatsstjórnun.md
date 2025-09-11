Í þessu hluta ætlum við að vinna með stjórnun með handapati (e. hand gestures). Við munum notast við [MediaPipe](https://developers.google.com/mediapipe) frá Google. MediaPipe leyfir þér að bæta við vélanámi (e. Machine Learning), sjá nánar t.d. [MediaPipe for Dummies](https://www.assemblyai.com/blog/mediapipe-for-dummies/).

#### Gesture Recognition:
- [Kynning](https://www.youtube.com/watch?v=cJgDuywJv8Y) _(myndband)_
- [Gesture recognition task guide](https://ai.google.dev/edge/mediapipe/solutions/vision/gesture_recognizer) _veljum svo Web_
- [MediaPipe Studio](https://mediapipe-studio.webapps.google.com/)  _(þarft Google account), prófaðu að breyta CPU/GPU_
- [kóðadæmi](https://gunnarthorunnarson.github.io/FORR3FV05EU/handapat/gesture_recognition.html) og annað á [codepen](https://codepen.io/mediapipe-preview/pen/zYamdVd?editors=1010)

#### Hand landmark detection:
- [Kynning](https://www.youtube.com/watch?v=hV5S4iQhNkI) _(myndband)_
- [Hand landmarks detection guide](https://ai.google.dev/edge/mediapipe/solutions/vision/hand_landmarker)  _veljum svo Web_
- [kóðadæmi (rotate)](https://gunnarthorunnarson.github.io/FORR3FV05EU/handapat/handlandmark_rotate.html) og annað á [codepen](https://codepen.io/mediapipe-preview/pen/gOKBGPN) 

#### Verkefni og tutorials
- [Nemalausnir](https://github.com/GunnarThorunnarson/FORR3FV05EU/blob/master/docs/handapat/nemalausnir.md) 
- [Tutorial: Creating a 3D Hand Controller Using a Webcam with MediaPipe and Three.js](https://tympanus.net/codrops/2024/10/24/creating-a-3d-hand-controller-using-a-webcam-with-mediapipe-and-three-js/)
- Computer Vision with JavaScript [part 1](https://www.yout-ube.com/watch?v=WkHqgt2dPlg) og [part 2](https://www.yout-ube.com/watch?v=YmwjIHGnGNM). _(youtube og kóði)_ 


#### Æfingaverkefni (Tilbúið handapat) 
Notaðu eitthvað af [gesture recognition](https://developers.google.com/mediapipe/solutions/vision/gesture_recognizer) modelum; _"Closed_Fist", "Open_Palm", "Pointing_Up", "Thumb_Down", "Thumb_Up", "Victory", "ILoveYou"_: 

   1. [ ] Til að snúa* (e.rotate) 3D hlut sem þú scannaðir í síðasta verkefni (x, z, y ás) á skjá.
   1. [ ] Notaðu `drawingUtils.drawConnectos` og `drawingUtils.drawLandmarks` til að sjá gestur detection á hönd (frjáls útfærsla).
   
Sjá nánar [myndband](https://www.youtube.com/watch?v=cJgDuywJv8Y) og [kóðadæmi](https://gunnarthorunnarson.github.io/FORR3FV05EU/handapat/gesture_recognition.html).


---

#### Að vinna með Mediapipe
- Notaðu [Local port forwarding](https://code.visualstudio.com/docs/editor/port-forwarding).
- Að kanna vinnsluhraða (GPU/CPU): Pófaðu GPU í task manager. Skoðaðu `hardware acceleration` í [chrome](https://help.glorify.com/en/articles/3730301-turn-hardware-acceleration-on-in-google-chrome). Þú getur prófað síðu sem keyrir á GPU t.d. youtube eða webgl, enable þá. Notaðu `delegate GPU` í kóðanum (`delegate CPU` til vara ekki eins hraðvirkt, fer eftir tölvum hvort hentar betur).

<!-- Það er líka hægt að [Enabling HTTPS for Live Server (VS Code extension)](https://graceydev.hashnode.dev/enabling-https-for-live-server-visual-studio-code-extension) (meira vesen) -->

<!--

---

<details>
<summary>Önnur söfn (ekki nota)</summary>

<br>

- Tenserflow með Handpose
   - [3D Hand Pose with MediaPipe and TensorFlow.js](https://blog.tensorflow.org/2021/11/3D-handpose.html)
   - [MediaPipe Vs. TensorFlow: Human Pose Estimation Giants](https://medium.com/@codetrade/mediapipe-vs-c1a57a2fac7e)
   - [tfjs og Handpose kóðadæmi](https://github.com/GunnarThorunnarson/FORR3FV05EU/blob/master/docs/handgesture.html) 
- [Handtrack.js](https://victordibia.com/handtrack.js/#/) 

</details>

-->


