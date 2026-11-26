Í þessu hluta ætlum við að vinna með stjórnun með handapati (e. hand gestures). Við munum notast við [MediaPipe](https://developers.google.com/mediapipe) frá Google sem leyfir þér að bæta við vélanámi (e. Machine Learning).

### Gesture Recognizer
- [Kynning](https://www.youtube.com/watch?v=cJgDuywJv8Y) _(myndband)_
- [Gesture Recognizer](https://ai.google.dev/edge/mediapipe/solutions/vision/gesture_recognizer) 
- [Kóðadæmi (v0.10.3)](https://gunnarthorunnarson.github.io/FORR3FV05EU/handapat/gesture_recognition.html)

#### Æfingaverkefni 
Notaðu valið hand gesture; _"Closed_Fist" / "Open_Palm" eða "Thumb_Down" / "Thumb_Up"

1. Til að snúa (e.rotate) 3D hlut í Three.js á skjá.
1. Notaðu `drawingUtils.drawConnectos` og `drawingUtils.drawLandmarks` til að teikna hönd (frjáls útfærsla).

---

### Hand Landmarker
- [Kynning](https://www.youtube.com/watch?v=hV5S4iQhNkI) _(myndband)_
- [Hand Landmarker](https://ai.google.dev/edge/mediapipe/solutions/vision/hand_landmarker)  

#### Æfingaverkefni:
Notaðu Hand Landmarker til gera yaw (rotate) á 3D hlut í Three.js á skjá.
- [Rotate útskýringar](https://gunnarthorunnarson.github.io/FORR3FV05EU/handapat/hand_yaw_math_mediapipe_to_three_js.html)
- [Rotate kóðadæmi (v0.10.3)](https://gunnarthorunnarson.github.io/FORR3FV05EU/handapat/handlandmark_rotate.html) 

> prófaðu líka yaw, pich og roll á 3D hlut td. flugvél eða haus.

---

### Tutorials 
- [Nemaverkefni](https://github.com/GunnarThorunnarson/FORR3FV05EU/blob/master/docs/handapat/readme.md) 
- [Creating a 3D Hand Controller](https://tympanus.net/codrops/2024/10/24/creating-a-3d-hand-controller-using-a-webcam-with-mediapipe-and-three-js/)
- Computer Vision [part 1](https://www.yout-ube.com/watch?v=WkHqgt2dPlg) og [part 2](https://www.yout-ube.com/watch?v=YmwjIHGnGNM). 

---

### Að vinna með Mediapipe
- Nota þarf LiveServer í VSCode. Ef þú villt nota símann þá [Local port forwarding](https://code.visualstudio.com/docs/editor/port-forwarding).
- Að kanna vinnsluhraða (GPU/CPU): Pófaðu GPU í task manager. Skoðaðu `hardware acceleration` í [chrome](https://help.glorify.com/en/articles/3730301-turn-hardware-acceleration-on-in-google-chrome). Þú getur prófað síðu sem keyrir á GPU t.d. youtube eða webgl, enable þá. Notaðu `delegate GPU` í kóðanum (`delegate CPU` til vara ekki eins hraðvirkt, fer eftir tölvum hvort hentar betur).


---


