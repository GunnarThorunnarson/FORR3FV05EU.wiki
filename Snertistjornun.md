### Að vinna með snertingu á skjá.
- Hægt er að nota [Developer tól](https://developer.chrome.com/docs/devtools/device-mode/#type) í vafra til að prófa touch virkni með einum fingri t.d. swipe (multitouch virkar ekki). 
- Notaðu `Live Server` og [Local Port Forwarding í VS Code](https://code.visualstudio.com/docs/editor/port-forwarding) í tölvunni til að prófa multi-touch virkni í síma (ath. vera loggaður á símanum líka á GitHub, notaðu live server og port 5500).

---

### Pointer Events (mús, touch og stylus á skjá)

Hægt er að nota [Developer tól](https://developer.chrome.com/docs/devtools/device-mode/#type) í vafra til að prófa touch virkni með einum fingri t.d. swipe (multitouch virkar ekki). Notaðu `Live Server` og [Local Port Forwarding í VS Code](https://code.visualstudio.com/docs/editor/port-forwarding) í tölvunni til að prófa touch virkni í síma (ath. vera loggaður á símanum líka á GitHub, notaðu live server og port 5500).
 
1. [Why you should be using Pointer events](https://medium.com/@_ric/why-you-should-be-using-pointer-events-5b1e68171bac) 
1. [Pointer events: MDN](https://developer.mozilla.org/en-US/docs/Web/API/Pointer_events/Using_Pointer_Events)
1. [Pointer events: Javascript.info](https://javascript.info/pointer-events) 
1. [Kóðasýnidæmi](https://gunnarthorunnarson.github.io/FORR3FV05EU/pointer/index.html)
1. [Nemaverkefni](https://github.com/GunnarThorunnarson/FORR3FV05EU/blob/master/docs/pointer/readme.md)

> [Map í JavaScript](https://javascript.info/map-set) 

---

### UI & UX
- [UI: Gestures](https://m2.material.io/design/interaction/gestures.html#principles) _(Material Design)_
- [UX: Fitts's Law](https://lawsofux.com/fittss-law/)

<br>

![Gestures](https://github.com/GunnarThorunnarson/FORR3FV05EU/blob/master/Myndir/touch-chart-large-opt.jpg)


### Hnitin (x og y)
[clientX vs pageX vs offsetX](https://medium.com/@greenduckstudiogames/the-javascript-mouse-event-mystery-clientx-pagex-offsetx-explained-eccd8231fc81)

![Mynd](https://github.com/GunnarThorunnarson/FORR3JS05DU/blob/master/Myndir/pageY_clientY_screenY.png)
- The screenY Property	The Screen area
- The clientY Property	The Window area
- The pageY Property	The Page (Document)
- The offsetY Property	The target Element (parent element), pointer’s position relative to the element that triggered the event.

---



<!-- 
Útbúa leiðbeiningar:
1. vscode: 
logg í Github
setja live server í gang
smella á port forwarding takka í terminal
slá inn 5500
stillingar private, https 
senda link á síma

2. sími: 
opna chrome og login  í github
tengja síma við tölvu með usb snúru
usb transfer
usb controlled by This device
fara á link í símann í chrome.  
samþykkj  glugga
---

[CodePen](https://codepen.io/) til að redda sér.
Önnur lakari http lausn [myndbandi](https://www.youtube.com/watch?v=TaPdgj8mucI) og [remote debugging](https://developer.chrome.com/docs/devtools/remote-debugging/) (Android síma). 

https://stackoverflow.com/questions/32574241/unable-to-inspect-android-device-via-chrome-inspect

1. passa að stilla usb á file transfer ekki default charging
1. slökkva kveikja á usb debuggin
1. While in Chrome, keep chrome://inspect/#devices page opened
1. Click and accept, Android Phone -> Settings -> Developer Options -> Revoke USB debugging authorizations
1. Turn off USB debugging
1. Turn on USB debugging, accept Allow USB debugging.
-->

---

### Touch Events _(ekki nota)_
1. [Touch Events API](https://developer.mozilla.org/en-US/docs/Web/API/Touch_events) 
1. [Touch Events Tutorial & kóðasýnidæmi](https://www.codeguage.com/courses/js/touch-events-introduction)
1. [Kóðasýnidæmi](https://gunnarthorunnarson.github.io/FORR3FV05EU/touch/index.html)
1. [Swipe gestures með kóðasýnidæmi (touch events)](https://www.codeguage.com/v1/courses/js/touch-events-basics#Swipe_gestures)
1. [Touch events and mobile-specific considerations](https://borstch.com/blog/javascript-touch-events-and-mobile-specific-considerations) _Time-Based Touch Interactions_

> Safari vafrinn styður ekki touch events.

<!-- > [Tutorial: Build a Touch Slider](https://www.youtube.com/watch?v=5bxFSOA5JYo) _(youtube)_ -->

