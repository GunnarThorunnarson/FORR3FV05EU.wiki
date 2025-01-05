Scalable Vector Graphics (SVG) er stafrænt myndasnið fyrir vigurmyndir (bæði stillimyndir og hreyfimyndir) þróaður af W3C frá árinu 1999. [Wikipedia](https://en.wikipedia.org/wiki/Scalable_Vector_Graphics).

* SVG hentar mjög vel í alla flata 2D grafík t.d. logo og icons.
* SVG er hægt að skala án þess að tapa gæðum og er með litla skráarstærð.
* SVG getur notað CSS og JavaScript til að breyta útlit, lögun og kvikun. 
* Hægt að búa til SVG t.d. með [Inkscape](https://github.com/GunnarThorunnarson/FORR3FV05EU/wiki/Inkscape) og VSCode. 

Dæmi um SVG: 

 ```HTML
 <svg viewBox="0 0 10 10" xmlns="http://www.w3.org/2000/svg">
  <circle cx="5" cy="5" r="4" />
</svg>
 ```
Hér eru [dæmi](http://slides.com/sdrasner/svg-can-do-that) um hvað hægt er að gera með SVG.

> [Bezier curve](https://javascript.info/bezier-curve)

---

<details>
<summary>SVG Tutorials</summary>

- [MDN: SVG Tutorial: Introducing SVG from Scratch](https://developer.mozilla.org/en-US/docs/Web/SVG/Tutorial)
- [Pocket Guide to Writing SVG](https://svgpocketguide.com/)
- [24 examples](https://www.freecodecamp.org/news/svg-tutorial-learn-to-code-images/) og [youtube](https://youtu.be/kBT90nwUb_o)
- [How to Scale SVG](https://css-tricks.com/scale-svg/)

<!--
- [Ítarefni (myndbönd): Everything You Need To Know About SVG](https://css-tricks.com/lodge/svg/)
-->

</details>


<details>
<summary>Tól og ritlar </summary>

- [Visual Studio Code](https://code.visualstudio.com/)  _náðu í SVG og SVG Previewer extensions_
- [CodePen](https://codepen.io/search/pens?q=SVG)
- [svgomg](https://jakearchibald.github.io/svgomg/) eða [SVG optimiser](https://svgoptimizer.com/) til að hreinsa SVG
- [cubic-bezier tól](https://cubic-bezier.com/#.17,.67,.83,.67)

</details>

<details>
<summary>Tímaverkefni (æfing)</summary>


Hannaðu með [SVG](https://github.com/GunnarThorunnarson/FORR3FV05EU/wiki/SVG) þitt eigið [logo eða icon](https://m2.material.io/design/iconography/product-icons.html#icon-treatments) í Inkscape og VSCode, [sýnidæmi](https://icons8.com/icons/set/logo). 

1. Notaðu _Pen tool_ í [Inkscape](https://github.com/GunnarThorunnarson/FORR3FV05EU/wiki/Inkscape) til að teikna eingöngu útlínur (Bezier curve) á logo. 
1. Notaðu því næst [tól](https://github.com/GunnarThorunnarson/FORR3FV05EU/wiki/SVG#t%C3%B3l-og-ritlar) til að hreinsa SVG teikningu (fækka punktum og óþarfa kóða) sem þú gerðir með Inkscape. 
1. Færðu SVG skránna yfir í VSCode og kláraðu logi með kóða, notaðu _**Inline SVG**_. 

SVG Logo þarf að innihalda eftirfarandi:

- [ ] Bezier curve `<path>` notkun með Inkscape. 
- [ ] Hugað er að Fills og Strokes í VSCode.
- [ ] Inniheldur grunnform `<rect> <circle> <ellipse> <line> <polyline> <polygon>` og `<g>`í VSCode.
- [ ] Stilltu af `viewBox viewport` svæðið, SVG þarf að vera [skalanlegt](https://css-tricks.com/scale-svg/) gert í VSCode.

<br>

> Valkvæmt:  <br> _Text, Transformations (translation, rotation, scaling, skewing), gradients, pattern, clipping and masking, embedding raster images, filter effects, use, defs_ 

</details>