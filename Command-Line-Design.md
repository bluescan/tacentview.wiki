# Design Notes on Commandline Options

These are just thoughts on what could be implemented over time to make Tacent View usable in build pipelines or for patch processing of large numbers of files.

First, there will be no interactivity when executing these options so calls can be made in pipelines without needing further input. Operations will either succeed or not. When batch processing many files, there will be options allow checking if the operation needs to be recalculated or if the current output files already represents the completed operation. This is optional and when enabled accomplished by saving a sidecar file along with the processed image. This sidecar file includes the information specifying what the current output file represents (what operations were performed, when, and what the input file and modification date were). With this information the tool can decide whether it needs to redo the operation or not.

There will be an arbitrary number of input files, a set of operations that get applied to the inputs (in a particular order), followed by saving the output files(s).

There is not necessarily a one-to-one mapping between input files and output files. For example, generating a contact-sheet would have many inputs, but only one output. Conversely, extracting frames from an image would have one input file, and many outputs. The input files are specified explicitly, the output files are implicit with options to control the naming and format.

Here's an example of specifying input files. The order may or may not be important. For example, when generating a contact sheet order is important.

`viewer.exe @filelist.txt landscape.jpg building.png`

Operations are divided into two flavours: standard and extended. The former work my modifying a particular image without other dependencies. A one-to-one mapping of input image to output. Things like cropping, resizing, quantizing, etc fall into this category. The extended operations are ones that do not modify the input images, but rather use them to generate a new image or images. This includes extracting frames, generating a flipbook image, or combining multiple images into one multi-page or animated image.

Standard Operations are specified using the operation option: --op (-o) followed by one of the following operations. They are applied in the order specified.
* quantize
* resizeimage
* resizecanvas
* levels
* contrast
* brightness
* crop
* flip
* rotate
* multalpha

These options get specified after --op. One per --op. Order is important. Here's an example of specifying a colour quantize followed by a rotation.

`viewer.exe landscape.jpg --op quantize --op rotate`

For specifying different operation parameters you may include them as a comma-delimited list inside brackets. For example, when adjusting brightness, you get to specify the brigtness delta/percent.

`viewer.exe landscape.jpg -op brightness(+12%) -op rotate(fill,8.2) --filetype tga`

The extended operations are extract, flipbook, and combine. You may only use one of these at a time on the command line. If you need to chain them, call the tool again. These operations are also mutually exclusing with standard operations. This allows standard operations to run with less memory requirements as only one image needs to be loaded at a time.
* --extract (extract one or more frames from an animated image).
* --flipbook (create a single flipbook image from a collection of individual frame images).
* --combine (create an animated image from a collection of individual frame images).
Extract takes a single argument specifying which frame numbers to extract from the input images. eg. --extract (3,8,22)
Flipbook takes in parameters to specify the resolution of individual frames, how to resample them, etc.
Combine also takes in parameters to specify the resolution of individual frames, how to resample them, etc.

Output files generally keep the same basename of the corresponding input file. You can either specify the type of all output files or keep the same type/extension as the input files. If keeping, you may either have it overwrite existing files with the same name silently, or generate new filenames until one is available to be saved.
The following options are available. The ones that take no arguments are just boolean flags.
* --keeptype
* --overwrite
* --filetype type
* --autorename (overwrite not needed if this specified)
* --outfile filename (only for situations where a single output file is generated. eg. Extracting a single image from an animation, only processing a single input file, generating a contact-sheet/flipbook image.)
* --dependencies mode (mode is sidecar, modonly, none)

By default, if there is no output specified (no keeptype, no filetype, and no outfile), the viewer opens the first file/directory in the GUI.

Finally, the majority of options are for controlling the parameters for how to generate the various output files. For example, if --filetype gif was specified, there are numerous ways to generate a gif including quantization method, palette size, whether to encode transparency etc. Most of the filetypes have at least some parameters that may be controlled to genereate output.
