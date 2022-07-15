# What are these files?
These files are used by Oxygen to generate images while exporting.<br/>


Advantages between simple TGA images and Oxygen's image generator:
- User-customizable<br/>
You can use vars in this file, so that the user can customize the values.
- Cleaner files<br/>
You can generate multiple images with a single file, which is cleaner if you need to make a large amount of images in a folder.
- Uses popular bitmap formats<br/>
The image generator can import the most common image formats, such as PNG, JPG or BMP, making it easy to create/view the source images.
- Correct Steam colors<br/>
Oxygen tries to correct image colors because Steam does not render exactly the same colors as the image (Note: Not completely finished ([ #1 ](https://github.com/Piripe/Oxygen/issues/1)))

# Content

In a `*.tga.xml` file, the root must be an `<images>` tag, witch represent an image folder.
In an image folder, you can put different tags:

- `<images>` Generate multiple images in the folder (Represent an image folder)
- `<folder name="">` Generate a folder with multiple images in it (Represent an image folder)
- `<image width="" height="" name="">` Generate an image with the given width and height. The content must consist of `<src>` tags.

The `<src>` tag is a layer in your image.<br/>
The value is the path to your source image, if it starts with a wave character (`~`) the path will be relative to the root of the skin, otherwise it will be relative to the path of the folder of the current `*.tga.xml` file combined with the file name without `.xml`.<br/>
`<src>` attributes:

- `offset` Rendering coordinates of the image based on the upper left corner. Default: "0 0"
- `color` Color of the image. Can be a JS `Color` or a `Gradient`.<br/>
The gradient is currently a bit system-D because it doesn't use the JS engine. (Note: Gradient will use the JS Engine in version 0.2)<br/>


Any tag can contain the `if` attribute, the attribute value is JS code and will be evaluated when exporting, if true the folder/image/source will be rendered, otherwise it will be ignored.

## Exemple

Page not finished.