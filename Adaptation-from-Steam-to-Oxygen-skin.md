# Creating the skin
First, you need to create a new Oxygen skin before copying your Steam skin

- Make a folder (The root folder of the skin)
- In the root folder, create files called `infos.xml`, `settings.xml`, `vars.xml` and make the folder `oxygen` with `oxygen.js` inside it.

## Write the basic files of Oxygen

### `infos.xml`

This file is used by Oxygen to get basic informations about the skin (Name, description and thumbnail)

<br/>

Exemple `infos.xml` file:

```xml
<infos>
    <title>Skin name</title>
    <description>Skin description</description>
    <thumbnail>https://exemple.com/thumbnail.png</thumbnail>
</infos>
```
If you want more infos about this file, go to the [infos.xml](https://github.com/Piripe/Oxygen/wiki/infos.xml) page.

### `settings.xml`

This file is the most important, it is where you write all the elements to be displayed in the editor.<br/>
It look's like HTML (but it's not)

First you have the `<settings>` element, it's the root element.<br/>
Inside it you have the `<category>` element, it's a page in the editor.<br/>
And in the `<category>` element you can put all the elements you want.

<br/>

Exemple `settings.xml` file:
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
If you want more infos about this file, go to the [settings.xml](https://github.com/Piripe/Oxygen/wiki/settings.xml) page.

### `vars.xml`

This file contains a list of all variables to be saved (In relation with `oxygen/oxygen.js`)<br/>
Warning: While loading the vars, Oxygen doesn't declare them, the vars must already be declared in the file `oxygen/oxygen.js`

<br/>

Exemple `vars.xml` file:

```xml
<vars>
    <var>checkboxCheck</var>
</vars>
```
If you want more infos about this file, go to the [vars.xml]() page.

### `oxygen/oxygen.js.xml`

In this file you can declare all your vars (This file is executed before `settings.xml` and `vars.xml`)

<br/>

Exemple `oxygen/oxygen.js` file:

```xml
let checkboxCheck = true;

function checkboxUpdated(e) {
    checkboxCheck = e.target.value;
}
```
If you want more infos about this file, go to the [oxygen/oxygen.js]() page.

## Try the skin
Now you can put your folder in a zip file (With the extension `.skin.zip`)<br/>
Open Oxygen and select your `.skin.zip` file.

# Integrate the Steam skin
Now that you have a working skin, you need to integrate your Steam skin.

## Copy the Steam skin
First, copy the different files and folders of your Steam skin in the root folder of your Oxygen skin.

## Understand the exporter
Before modifying your skin files, you need to understand how work the exporter.

The exporter get all [Image Generation files]() and render every images in the export folder. After that the exporter get all [VGUI files]() and pre-process it to the export folder.<br/>
So, the `*.tga`, `*.js`, `*.css` or any other file are not copied to the export folder. (Note: JS and CSS files will be supported in a future version of Oxygen)
## Use the VGUI Preprocessor
Each [VGUI file]() is passed to the preprocessor.<br/>
In the preprocessor you have two features:
- If
> With the keywords `#IF()`,`#ELSE`,`#ELSEIF()` and `#ENDIF` you can add a condition in your VGUI file.<br/><br/>
> Exemple of use:
> ```css
> Button {
>     #IF(checkboxCheck)
>         bgcolor=white
>     #ELSE
>         bgcolor=dark
>     #ENDIF
> }
> ```
- JS integration
> With a dollar sign and curly braces `${}` you can integrate JS code into the VGUI file.<br/><br/>
> Exemple of use:
> ```css
> Button {
>         bgcolor=${checkboxCheck?"white":"dark"}
> }
> ```
> Warning: It's inline and you can't put a closing brace on it (But you can call a function from another JS file)

If you want more infos about this feature, go to the [VGUI file]() page.

## Use the image generator
The image generator is organized in a way that allow you to make multiple images with one file<br/>
In a `*.tga.xml` file, the root must be an `<images>` tag.<br/>
In the root, you can put different tags:

- `<images>` Generate multiple images in the current folder (Receives the same tags as the root content)
- `<folder name="">` Generate a folder with multiple images in it (Receives the same tags as the root content)
- `<image width="" height="" name="">` Generate an image with the given width and height. The content must consist of `<src>` tags.

<br/>

Exemple `*.tga.xml` file:
```xml
<images>
    <image width="16" height="16" name="image.tga">
        <src color="Color.Red">source.png</src>
    </image>
</images>
```

If you want more infos about this feature, go to the [Image Generation file]() page.