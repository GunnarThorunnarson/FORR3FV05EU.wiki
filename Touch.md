### Að vinna með touch 
- Hægt er að nota [Developer tól](https://developer.chrome.com/docs/devtools/device-mode/#type) í vafra til að prófa touch virkni með einum fingri t.d. swipe (multitouch virkar ekki). 
- Til að prófa multi-touch virkni í síma þá er hægt að tengja hann við `Live Server` í VSCode og vinna þannig beint á símann, sjá leiðbeiningar í [myndbandi](https://www.youtube.com/watch?v=TaPdgj8mucI) og [remote debugging](https://developer.chrome.com/docs/devtools/remote-debugging/) (Android síma). Önnur lausn er að nota [Local Port Forwarding í VS Code](https://code.visualstudio.com/docs/editor/port-forwarding#:~:text=In%20both%20cases%2C%20VS%20Code,can%20access%20the%20forwarded%20service) (ath. vera loggaður á símanum líka á github). Svo er líka hægt að nota t.d. [CodePen](https://codepen.io/) til að redda sér.

> Safari vafrinn styður ekki touch events.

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

https://stackoverflow.com/questions/32574241/unable-to-inspect-android-device-via-chrome-inspect

1. passa að stilla usb á file transfer ekki default charging
1. slökkva kveikja á usb debuggin
1. While in Chrome, keep chrome://inspect/#devices page opened
1. Click and accept, Android Phone -> Settings -> Developer Options -> Revoke USB debugging authorizations
1. Turn off USB debugging
1. Turn on USB debugging, accept Allow USB debugging.
-->

---

### Greinar & tutorials

1. [Touch Events API](https://developer.mozilla.org/en-US/docs/Web/API/Touch_events)
1. [Touch Events Tutorial & kóðasýnidæmi](https://www.codeguage.com/courses/js/touch-events-introduction)
1. [Kóðasýnidæmi](https://gunnarthorunnarson.github.io/FORR3FV05EU/touch/index.html)
1. [Touch events and mobile-specific considerations](https://borstch.com/blog/javascript-touch-events-and-mobile-specific-considerations) _Time-Based Touch Interactions_

> [Tutorial: Build a Touch Slider](https://www.youtube.com/watch?v=5bxFSOA5JYo) _(youtube)_

---

### UI & UX
- [UI: Gestures](https://m2.material.io/design/interaction/gestures.html#principles) 
- [UX: Fitts's Law](https://lawsofux.com/fittss-law/)

<br>

![Gestures](https://github.com/GunnarThorunnarson/FORR3FV05EU/blob/master/Myndir/touch-chart-large-opt.jpg)

---

<!--
#### Aðrir UI events

- [Pointer events](https://javascript.info/pointer-events)
- [Drag and drop](https://www.codeguage.com/courses/js/drag-and-drop-basics)
-->

<!-- https://tammergard.se/blog/mouse-touch-and-pointer-events/ -->

<!-- 
- [Mobile touch controls](https://developer.mozilla.org/en-US/docs/Games/Techniques/Control_mechanisms/Mobile_touch) (Pure JavaScript approach) og [demo](https://end3r.github.io/JavaScript-Game-Controls/)
- [@use-gesture](https://use-gesture.netlify.app/docs/) _ experimental safn_ 
-->
