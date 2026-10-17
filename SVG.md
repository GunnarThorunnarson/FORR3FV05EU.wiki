Scalable Vector Graphics ([SVG](https://developer.mozilla.org/en-US/docs/Web/SVG)) er stafrænt myndasnið fyrir vigurmyndir (bæði stillimyndir og hreyfimyndir) þróaður af W3C frá árinu 1999. [Wikipedia](https://en.wikipedia.org/wiki/Scalable_Vector_Graphics). SVG 1.1 Second Edition er sú útgáfa sem er notðuð (uppfært 2011) í dag. SVG2 er í vinnslu hjá W3C.

* SVG hentar mjög vel í alla 2D grafík t.d. logo og icons.
* SVG er hægt að skala án þess að tapa gæðum og er með litla skráarstærð.
* SVG getur notað CSS og JavaScript til að breyta útlit, lögun og kvikun. 
* Hægt að búa til SVG t.d. með Inkscape og VSCode (_náðu í SVG extension_). 

Hér er [samantekt](http://slides.com/sdrasner/svg-can-do-that) um hvað hægt er að gera með SVG.

Dæmi um SVG: 

 ```HTML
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


### SVG Tutorials

- [Pocket Guide to Writing SVG](https://svgpocketguide.com/)
- [MDN: SVG Tutorial: Introducing SVG from Scratch](https://developer.mozilla.org/en-US/docs/Web/SVG/Tutorial)
- [24 examples](https://www.freecodecamp.org/news/svg-tutorial-learn-to-code-images/) og [youtube](https://www.youtube.com/watch?v=kBT90nwUb_o)
- Path
   - [Bezier curve](https://javascript.info/bezier-curve)  
   - [SVG Path Visualizer](https://svg-path-visualizer.netlify.app/) 
   - [Path commands (d)](https://developer.mozilla.org/en-US/docs/Web/SVG/Reference/Attribute/d#path_commands)
   - [Inkscape](https://github.com/GunnarThorunnarson/FORR3FV05EU/wiki/Inkscape#paths) _teikna paths_
- [svgomg](https://jakearchibald.github.io/svgomg/) 
   - Tól til að hreinsa SVG teikningu (fækka path punktum og óþarfa kóða) úr Inkscape. 
   - Skoða stillingar, taka m.a. af _`Shapes to (smaller) paths`_
- [How to Scale SVG](https://css-tricks.com/scale-svg/)
