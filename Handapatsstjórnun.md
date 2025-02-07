Í þessu hluta ætlum við að vinna með stjórnun með handapati (e. hand gestures). Við munum notast við [MediaPipe](https://developers.google.com/mediapipe) frá Google. MediaPipe leyfir þér að bæta við vélanámi (e. Machine Learning), sjá nánar t.d. [MediaPipe for Dummies](https://www.assemblyai.com/blog/mediapipe-for-dummies/).

- [Gesture recognition](https://github.com/GunnarThorunnarson/FORR3FV05EU/blob/master/docs/handapat/hand_gesture_recognition.html) _(kóðasýnidæmi)_
- [Hand landmark detection](https://codepen.io/mediapipe-preview/pen/gOKBGPN) _(kóðasýnidæmi)_
- [Nemalausnir](https://github.com/GunnarThorunnarson/FORR3FV05EU/blob/master/docs/handapat/nemalausnir.md)

---

### Að vinna með Mediapipe
- Notaðu http**s** með [port forwarding](https://code.visualstudio.com/docs/editor/port-forwarding#:~:text=In%20both%20cases%2C%20VS%20Code,can%20access%20the%20forwarded%20service). Einnig hægt að [Enabling HTTPS for Live Server (VS Code extension)](https://graceydev.hashnode.dev/enabling-https-for-live-server-visual-studio-code-extension). Svo er hægt að hýsa á Github en það er hægvirkt.
- Að kanna vinnsluhraða (GPU/CPU): Pófaðu GPU í task manager. Skoðaðu `hardware acceleration` í [chrome](https://help.glorify.com/en/articles/3730301-turn-hardware-acceleration-on-in-google-chrome). Þú getur prófað síðu sem keyrir á GPU t.d. youtube eða webgl, enable þá. Notaðu `delegate GPU` í kóðanum (`delegate CPU` til vara ekki eins hraðvirkt, fer eftir tölvum hvort hentar betur).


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


