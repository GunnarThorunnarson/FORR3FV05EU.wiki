Kvikun (e. animation) er þegar við látum eitthvað hreyfast eftir ákveðnum reglum frá einni stöðu í aðra. Til eru mismunandi leiðir til að vinna að kvikun sem hver hefur sína kosti og galla en það fer eftir viðfangsefni hverju sinni hvað hentar best. 

- [SVG Animation (SMIL)](https://medium.com/prod-io/an-intro-to-svg-animations-smil-6476c03a397c) var vinsælt áður fyrr og er innbyggt en er **ekki notað** í dag. 
- [CSS animation](https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_Animations/Using_CSS_animations) er sniðugt í litlum UI tengdum hreyfimyndum og táknum en er **frekar takmarkað** og býður ekki uppá mikla gagnvirkni eða tímastjórnun. 
- [Web Animations API](https://developer.mozilla.org/en-US/docs/Web/API/Web_Animations_API) (WAAPI) notar CSS og JavaScript og er innbyggt í vafra. Það býður uppá meiri stjórn og flóknari effecta.   
- [JavaScript söfn](https://medium.com/@ghostsmaw/10-best-javascript-animation-libraries-to-use-in-2023-c1adec47da88) bjóða upp á **mestu möguleikana** í kvikun í dag. 

---

### CSS kvikun

- [Kafli 19: Kvikun (á íslensku)](https://bok.vefforritun.is/19.kvikun)
- [CSS Transitions and Transforms for Beginners](https://thoughtbot.com/blog/transitions-and-transforms)
   - [cubic-bezier hröðunartól](https://cubic-bezier.com/)
- [CSS Animation for Beginners](https://thoughtbot.com/blog/css-animation-for-beginners)
- [SVG 24 examples](https://svg-tutorial.com/)
- [SVG Line Drawing Animation](https://css-tricks.com/svg-line-animation-works/) 
- [SVG Shape Morphing](https://css-tricks.com/books/greatest-css-tricks/shape-morphing/)
- [Morphing shapes með Inkscape](https://www.youtube.com/watch?v=FYC_fVWOIyE) _myndband_
- [click event í JS og CSS kvikun](https://github.com/GunnarThorunnarson/FORR3FV05EU/blob/master/docs/kvikun/clickcss.html)


<!--
- [Awesome CSS animations (css og js með web animation api )](https://phuoc.ng/collection/css-animation/)
- [An Interactive Guide to CSS Transitions](https://www.joshwcomeau.com/animation/css-transitions/)
- [CSS tricks: How CSS Perspective Works](https://css-tricks.com/how-css-perspective-works/)
- [Animate SVG with CSS](https://blog.logrocket.com/animating-svg-with-css-83e8e27d739c/)
- [Creating Morphing Animations with CSS clip-path](https://blog.bitsrc.io/creating-morphing-animations-with-css-clip-path-3c3bf5e4335f) 
-->

---

### Web Animations API (WAAPI)
- [An intro to animating with the Web Animations API](https://mainmatter.com/blog/2021/01/29/web-animations-intro/)
- [Using the WAAPI (MDN)](https://developer.mozilla.org/en-US/docs/Web/API/Web_Animations_API/Using_the_Web_Animations_API)
- [20+ Web Animations API Snippets](https://freefrontend.com/web-animations-api/)

---

### Anime.js (v4.5.0)
- [anime.js](https://animejs.com/)
- [Kóðasýnidæmi á codepen](https://codepen.io/search/pens?q=anime.js++v4)
- [Fleiri sýnidæmi](https://freefrontend.com/anime-js-examples/)
- [Nemaverkefni](https://github.com/GunnarThorunnarson/FORR3FV05EU/blob/master/docs/kvikun/readme.md)

<!--
<details>
<summary>AnimeJS (JavaScript)</summary>

<br>

- [anime.js](https://animejs.com/) 
- [Part 1: Basics, Keyframes, Staggering, Timeline](https://www.youtube.com/watch?v=uRDLFXxihgc&t=0s) _youtube_
- [Part 2: SVG Path, Morphing, Line Drawing](https://www.youtube.com/watch?v=mAKYW_1f-dw) _youtube_
- [Part 1: Basic Animations](https://dev.to/mohsenkamrani/become-an-animation-master-with-animejs-part-1-setting-up-the-environment-and-basic-animations-1pad) _vefgrein_
- [Part 2: Timing, Easing, and Keyframes](https://dev.to/mohsenkamrani/animation-techniques-with-animejs-timing-easing-and-keyframes-4986) _vefgrein_
- [SVG (morphing, line Drawing)](https://www.educative.io/answers/how-to-animate-svg-using-animejs) _vefgrein_
- [How to Use Anime.js for Complex Web Animations](https://blog.pixelfreestudio.com/how-to-use-anime-js-for-complex-web-animations/)

</details>

-->

<!--
<details>
<summary>Æfingaverkefni (CSS Kvikun)</summary>

<br>

Útfærðu CSS kvikun fyrir SVG icon eða logo. Skoðaðu [Animated icons](https://m2.material.io/design/iconography/animated-icons.html#usage) og [Icons Animation Inspiration](https://medium.muz.li/icons-animation-inspiration-73a907732bca). 

`<style>` á að vera innan um `<SVG>`, dæmi: 
 
 ```
 <svg viewBox="0 0 100 100" xmlns="http://www.w3.org/2000/svg" version="1.1">
  <style>
    circle {
      fill: gold;
      stroke: maroon;
      stroke-width: 2px;
    }
  </style>
  <circle cx="50" cy="50" r="40" />
</svg>
 ```

- [ ] Notaðu CSS `Animation` til að gera samsetta kvikun (e. sequencing) sem varir í 200ms (e. average).
- [ ] Notaðu CSS `transitions` (easing) til að gera mjúka breytingu frá einni stöðu í aðra stöðu á logo/icon.
- [ ] Notaðu CSS `transforms` (rotate, scale, skew, translate) til að breyta frá einni stöðu í aðra stöðu á logo/icon. 
- [ ] Notaðu CSS Line drawing animation eða morphing.

</details>
-->

<!--
<details>
<summary>Fræði & hönnun</summary>

<br>

1. [Animated icons - Material Design 2](https://m2.material.io/design/iconography/animated-icons.html#usage)
1. [Easing and duration - Material Design 3](https://m3.material.io/styles/motion/easing-and-duration/applying-easing-and-duration)
1. [Transitions - Material Design 3](https://m3.material.io/styles/motion/transitions/transition-patterns)
1. [Understanding motion](https://material.io/design/motion/understanding-motion.html#principles)   
   1. [Speed](https://material.io/design/motion/speed.html#controlling-speed)   
   1. [Choreography](https://material.io/design/motion/choreography.html#sequencing).
1. [Shape and motion](https://m2.material.io/design/shape/shape-motion.html#usage)
1. [States](https://m2.material.io/design/interaction/states.html#hover)

</details>
-->