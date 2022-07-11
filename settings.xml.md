# What is this file?
This file is used by Oxygen to display the interface/components of the skin editor.

# Content

First you have the `<settings>` element, it's the root element.<br/>
Inside it you have the `<category>` element, it's a page in the editor or a `<script>` element to execute JS code.<br/>
And in the `<category>` element you can put all the elements you want.

Exemple content of `settings.xml`
```html
<settings>
    <category>
        <title>Category Title</title>
        <label>A Text in my settings</label>
        <checkbox id="checkbox1" value="true" onchange="checkboxUpdated">A checked checkbox</checkbox>
    </category>
    <category>
        <title>A second page</title>
        <label>This is the 2nd page</label>
    </category>
    <script>
        document.getElementById("checkbox1").value = checkboxCheck; // Define the value of the checkbox with the saved value
    </script>
</settings>
```

## Elements

### `<checkbox>`

It's a checkbox lol

#### Attributes

`value`<br/>
Type: bool<br/>
Default: false<br/>
Checked state of the checkbox

`onchange`<br/>
Type: EventHandler<br/>
The value must be a JS function that will be executed when the value is change.

#### Value
Text displayed after the checkbox.

### `<color>`
An input where the user can enter a color.

#### Attributes

`value`<br/>
Type: string (Hex color)<br/>
Default: #000<br/>
Selected color of the input.

`onchange`<br/>
Type: EventHandler<br/>
The value must be a JS function that will be executed when the color is change.

#### Value
Text displayed before the color input.

### `<combo>`
A combobox (Also called dropdown)

#### Attributes

`value`<br/>
Type: string<br/>
Default: "0"<br/>
Value of the selected option

`default-value`<br/>
Type: string<br/>
Default: ""<br/>
Default value of an option created in editable mode.

`values`<br/>
Type: string[]<br/>
Array of all options in the combobox.

`simple`<br/>
Type: bool<br/>
Default: false<br/>
Display the combobox as a simple

`editable`<br/>
Type: bool<br/>
Default: false<br/>
Work with the simple attribute. Add buttons to allow the user to edit the options of the combobox. (Reorganize, Rename, Add, Remove)

`height`<br/>
Type: number<br/>
Default: 196<br/>
Set the height of the combobox when the `simple` attribute is true.

`onchange`<br/>
Type: EventHandler<br/>
The value must be a JS function that will be executed when the selected option is change.

#### Value
Contains the inner text of the element and a list of `<option>`.<br/>
Exemple:
```html
<combo value="first">
    Title of the combo
    <option value="first">First Value</option>
    <option value="second">Second Value</option>
</combo>
```

### `<image>`
An image.

#### Attributes

`src`<br/>
Type: string<br/>
Default: "false"<br/>
Path of the image in the skin.

#### Value
No value.

### `<label>`
A label.

#### Attributes

`font-size`<br/>
Type: number<br/>
Default: 12<br/>
Size of the font.

`font-width`<br/>
Type: number<br/>
Default: 400<br/>
Width of the font.

`font-italic`, `font-underline` and `font-strikeout`<br/>
Type: bool<br/>
Default: false<br/>
Style of the font.

#### Value
Text of the label.

### `<link>`
A clickable link.

#### Attributes

`font-size`<br/>
Type: number<br/>
Default: 12<br/>
Size of the font.

`font-width`<br/>
Type: number<br/>
Default: 400<br/>
Width of the font.

`font-italic`, `font-underline` and `font-strikeout`<br/>
Type: bool<br/>
Default: false<br/>
Style of the font.

`href`<br/>
Type: string<br/>
Default: ""<br/>
URL of the link.

#### Value
Text of the link.

### `<script>`
A JS script executed when the element is parsed.

#### Attributes

`src`<br/>
Type: string<br/>
Path of the script in the skin.

#### Value
If the attribute `src` is null, the value is used as a script.

### `<title>`
Title of the category.

#### Value
Title.

### `<track>`
A trackbar

#### Attributes

`value`<br/>
Type: number<br/>
Default: 0<br/>
Value of the trackbar.

`min`<br/>
Type: number<br/>
Default: 0<br/>
Minimum value of the trackbar.

`max`<br/>
Type: number<br/>
Default: 100<br/>
Maximum value of the trackbar.

`step`<br/>
Type: number<br/>
Default: 1<br/>
The value will be a multiple of it.

`onchange`<br/>
Type: EventHandler<br/>
The value must be a JS function that will be executed when the value is change.

#### Value
Text displayed before the trackbar.


## Global elements attributes

`id`<br/>
Type: string<br/>
Used to get the element with the JS function `document.getElementById()`.

Note: Can also be used for `<category>` and `<option>`

`margin-top`<br/>
Type: number<br/>
Default: 0<br/>
Represents the top margin of the element.

`margin-bottom`<br/>
Type: number<br/>
Default: 6<br/>
Represents the bottom margin of the element.

`visible` and `disabled`<br/>
Type: bool<br/>
Default: false<br/>
Represents if the element is visible or disabled.

`onclick`, `ondblclick`, `onmousedown`, `onmouseenter`, `onmouseleave`, `onmousemove`, `onmouseup`, `onkeydown`, `onkeypress`, `onkeyup`, `onfocus`, `onfocusin`, `onfocusout` and `onwheel`<br/>
Type: EventHandler<br/>
The value must be a JS function that will be executed when the event is triggered.
