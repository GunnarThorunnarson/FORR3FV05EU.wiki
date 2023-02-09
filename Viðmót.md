## Í vinnslu

### Graphical user interface (GUI)
A form of user interface that allows users to interact with electronic devices through graphical icons and audio indicator such as primary notation, instead of text-based user interfaces, typed command labels or text navigation. [Wikipedia](https://en.wikipedia.org/wiki/Graphical_user_interface). <br>

[7GUIs](https://eugenkiss.github.io/7guis/) (7 Graphical User Interfaces) is a programming benchmark to compare implementations in terms of their notation. 7GUIs defines 7 tasks that represent typical challenges in GUI programming. [7GUIs](https://7guis.bradwoods.io/) by Brad Woods implements the 7 tasks using vanilla HTML, CSS & JavaScript.

---

### Custom UI Elements

1. SVG + CSS + JS, að búa til UI component frá grunni.
1. [Material Design](https://material.io/components) 
1. [Web Components](https://coderpad.io/blog/development/intro-to-web-components-vanilla-js/) 
    -  make custom elements with dedicated UI, style, and logic in one consolidated place 
1. [JavaScript modules](https://v8.dev/features/modules)
1. State Based UI
   - [State-Based UI](https://github.com/GunnarThorunnarson/FORR3JS05DU/wiki/Template)
   - [State Based UI - Kennari](https://github.com/GunnarThorunnarson/Kennari-FORR3JS05DU/blob/master/UI/StateBasedUI.md)
1. JS UI Söfn: 
   - [React](https://reactjs.org/), Vue.js
   - [Writing a Front End Component With Vanilla JS](https://medium.com/swlh/writing-a-front-end-component-with-vanilla-js-8a8fbff56299)

### State-Based UI

<!--
[What is the state of an app?](https://mfrachet.github.io/create-frontend-framework/state/intro.html#understanding-with-a-concrete-example)
-->

### DOM manipulation 

- Vefgrein: [State based UI vs. manual DOM manipulation](https://gomakethings.com/state-based-ui-vs.-manual-dom-manipulation/) 
- Kóðadæmi: [Manual DOM manipulation](https://codepen.io/cferdinandi/pen/yZgQyY)

---

### State-based UI
- Vefgrein: [State-based UI with JS](https://gomakethings.com/state-based-ui-with-vanilla-js/)
- Kóðadæmi: [State-based UI](https://codepen.io/cferdinandi/pen/exvbwP) 
- Kóðadæmi: [State-based UI with sanitize and localStorage](https://codepen.io/cferdinandi/pen/WPpPRJ)

State is data at a particular moment in time. It’s the present "state" of your data. You use JavaScript to build the DOM based on the current data state. Given our data, this is how the DOM should look. Then you render an updated layout.<br>

With a state-based UI approach we need three things:

1. A data object, where you store all of the data.	
	```JavaScript
	let data = {
		listItems: [
			'Veterinarian',
			'Beach Bum',
			'Web Developer'
		]};
	```
1. A template for how the UI should look based on different data states.
   - Use [template literals](https://gomakethings.com/template-literals-in-vanilla-js/) and [Ternary Operators](https://gomakethings.com/ternary-operators/)
1. A function to render the template into the DOM.
   - Don't use InnerHTML
<br>

**Note! Sanitize and cross-siting scripting** <br>
Whenever strings are converted to DOM (through whatever method) it has to be checked thoroughly to make sure they are safe. <br>
In general, converting strings to DOM is not a good idea. The better way is to us use `textContent` and `append` methods.


- Vefgrein: [How to create a state-based UI component](https://gomakethings.com/how-to-create-a-state-based-ui-component-with-vanilla-js/)
- Kóðadæmi: [State-based UI with template literal](https://codepen.io/cferdinandi/pen/ZEbvojj) 
- Kóðadæmi: [reusable state-based UI component](https://codepen.io/cferdinandi/pen/bGVaKGa)

---

<!--

### Ítarefni: Reactive state-based UI component.
- [Kóðadæmi](https://codepen.io/cferdinandi/pen/ExVoqjE)
- Vefgrein: [How to create a reactive state-based UI component with vanilla JS Proxies](https://gomakethings.com/how-to-create-a-reactive-state-based-ui-component-with-vanilla-js-proxies/)
	- Vefgrein: [How vanilla JS Proxies work](https://gomakethings.com/how-vanilla-js-proxies-work/)
	- Vefgrein: [How to detect changes to nested arrays and objects inside a Proxy](https://gomakethings.com/how-to-detect-changes-to-nested-arrays-and-objects-inside-a-proxy/)

-->

  
---
