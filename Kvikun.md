<!--
([myndband](https://www.viget.com/articles/the-state-of-web-animation-part-1/)). 
-->
Kvikun (e. animation) er þegar við látum eitthvað hreyfast eftir ákveðnum reglum. Kvikun er frábær leið til að koma skilaboðum til neytandans á skemmtilegan og áhrifaríkan hátt.

Til eru mismunandi leiðir til að vinna að kvikun (e. animation) sem hver hefur sína kosti og galla en það fer eftir viðfangsefni hverju sinni hvað hentar best. 

- [SVG Animation (SMIL)](https://medium.com/prod-io/an-intro-to-svg-animations-smil-6476c03a397c) var vinsælt áður fyrr og er innbyggt en er **ekki notað** í dag. 
- [Web Animations API](https://developer.mozilla.org/en-US/docs/Web/API/Web_Animations_API) notar CSS og JavaScript og er innbyggt í vafra. Það býður uppá meiri stjórn og flóknari effecta en stuðningur í dag er **enn ábótavant** (_draft_).  
- [CSS animation](https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_Animations/Using_CSS_animations) er sniðugt í litlum UI tengdum hreyfimyndum og táknum en er **frekar takmarkað** og býður ekki uppá mikla gagnvirki. 
- [JavaScript söfn](https://medium.com/@ghostsmaw/10-best-javascript-animation-libraries-to-use-in-2023-c1adec47da88) bjóða upp á **mestu möguleikana** í kvikun í dag.  

<!--
[A Comparison of Animation Technologies](https://css-tricks.com/comparison-animation-technologies/)
-->

---

<details>
<summary>Grunnatriðin í kvikun</summary>

<br>
1. [Kvikun](https://bok.vefforritun.is/19.kvikun)
1. [Animated icons](https://m2.material.io/design/iconography/animated-icons.html#usage)
1. [Understanding motion](https://material.io/design/motion/understanding-motion.html#principles)   
1. [Speed](https://material.io/design/motion/speed.html#controlling-speed)   
1. [Choreography](https://material.io/design/motion/choreography.html#sequencing).
1. [Shape and motion](https://m2.material.io/design/shape/shape-motion.html#usage)
1. [States](https://m2.material.io/design/interaction/states.html#hover)

<!-- [Illusion of life](https://vimeo.com/93206523) (myndband) -->

</details>

<details>
<summary>CSS kvikun</summary>

<br>

Í CSS er hægt að gera hreyfingar með transition og animation eigindunum:
- [CSS Transitions and Transforms for Beginners](https://thoughtbot.com/blog/transitions-and-transforms)
- [CSS Animation for Beginners](https://thoughtbot.com/blog/css-animation-for-beginners)
- [Animate SVG with CSS](https://blog.logrocket.com/animating-svg-with-css-83e8e27d739c/)
- [SVG Line Drawing Animation](https://css-tricks.com/svg-line-animation-works/) og [Animated line drawing in SVG](https://jakearchibald.com/2013/animated-line-drawing-svg/)
- [Creating Morphing Animations with CSS clip-path](https://blog.bitsrc.io/creating-morphing-animations-with-css-clip-path-3c3bf5e4335f),  sjá [kóðasýnidæmi](https://codepen.io/chriscoyier/pen/NRwANp)

</details>


<details>
<summary>Tímaverkefni (æfing)</summary>

<br>

Útfærðu CSS kvikun fyrir SVG icon eða logo, [sýnidæmi](https://m2.material.io/design/iconography/animated-icons.html#usage) og [Icons Animation Inspiration](https://medium.muz.li/icons-animation-inspiration-73a907732bca). 

`<style>` á að vera innan um `<SVG>`, dæmi: 
 
 ```
 <svg viewBox="0 0 10 10" xmlns="http://www.w3.org/2000/svg">
  <style>
    circle {
      fill: gold;
      stroke: maroon;
      stroke-width: 2px;
    }
  </style>
  <circle cx="5" cy="5" r="4" />
</svg>
 ```

- [ ] Notaðu CSS `Animation` til að gera samsetta kvikun (e. sequencing) sem varir í 200ms (e. average).
- [ ] Notaðu CSS `transitions` (easing) til að gera mjúka breytingu frá einni stöðu í aðra stöðu á logo/icon.
- [ ] Notaðu CSS `transforms` (rotate, scale, skew, translate) til að breyta frá einni stöðu í aðra stöðu á logo/icon. 
- [ ] Notaðu CSS Line drawing animation eða morphing.

</details>


<!--
### Anime.js
- [Anime.js Makes Animating CSS and SVG Easy](https://www.jotform.com/blog/anime-js-css-svg-98489/)
- [Creating JavaScript Animations with Anime.js](https://medium.com/@ajmeyghani/creating-javascript-animations-with-anime-js-f2b14716cdc6)
-->
