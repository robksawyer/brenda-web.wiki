# How to pack your file for uploading

You can upload your files to the Brenda Web Interface either packed or unpacked. If you have no special needs, like using fonts or video textures, it is preferable to pack the .blend file and upload it packed.

## Using Packed files

In order to pack your file, just go to File → External Data → Pack into .blend file.

After doing this you must save the file. Now all texture files in your scene are saved inside the .blend file so your scene can render correctly. Read after the image if you use linked libraries.

When using linked libraries, it's possible to pack them in the .blend file when using Blender 2.66 or higher.

**Here's how to do it:**

* Make sure all linked libraries have the textures packed. Even if using Cycles, blender 2.66+ will render properly with the textures packed
* Use the "Pack Blender Libraries" command. As of 2.66, this is not linked in the menu. Just press spacebar and then search for the command.

That will pack the linked libraries in the blend file. Now you can upload it to Brenda Web Interface and render it.

> If you use addons in your project, you should know that this is currently not supported.

If you use fonts in your file, you should note that fonts cannot be packed in the .blend files. This is a limitation of Blender. If you prefer to use packed files and use fonts, the only workaround for this is to convert the fonts to curves.

**Here's how to do it:**

* select the object
* press alt-C on your keyboard
* this brings up the contextual menu for converting the text
* select "curves from mesh/text" or "mesh from text"
* both option should work. Depends of what suits you best, the mesh or curve object

Please note that video textures, as well as image sequence textures do not get packed in the .blend file. If you use such textures, consider uploading the files unpacked instead.

## Uploading unpacked files

In order to upload the files unpacked, please make sure you use relative paths in your file.

**To do so, follow these steps:**

*   Zip the .blend file and all the directories containing your data (textures and others)
*   Make sure the zip structure has only your main .blend file in the zip root folder.
*   Upload the ZIP file either via the browser or via an S3 client of your choice.

Alternatively, upload the entire directory with the .blend file and the textures in a separate folder via FTP. You'll then be able to select the folder in the FTP file list.


_Have a special requirement that is not addressed above? Please [get in touch](https://github.com/robksawyer/brenda-web/issues/new?labels=enhancement) and we'll try to help you._