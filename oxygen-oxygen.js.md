# What is this file?
This file is a simple [Javascript file]() but this one is executed before [settings.xml](settings.xml) and [vars.xml](vars.xml).<br/>
This file is made to declare variables (But you can use it for anything else).

# Content
Exemple content of `oxygen/oxygen.js`

```js
let checkboxCheck = true;

function checkboxUpdated(e) {
    checkboxCheck = e.target.value;
}
```