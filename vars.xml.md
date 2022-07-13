# What is this file?
This file is used by Oxygen to get which JS variables will be saved/loaded.

This file is loaded after [oxygen/oxygen.js]() but before [settings.xml](settings.xml).
Variables are not declared in this file, you must declare them in [oxygen/oxygen.js]() first.

# Content
First you have the root element, `<vars>`, and within that you have a list of elements `<var>` where the value of each element represents a variable.

Exemple content of `vars.xml`

```xml
<vars>
    <var>checkboxCheck</var>
</vars>
```