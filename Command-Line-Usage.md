# CLI Current Progress

The framework is done and some operations are fully functional. Saving to any supported type is functional. The current state is best communicated by a printout of the CLI usage instructions (--help):

```
Tacent View 1.0.35 in CLI Mode. Call with --help for instructions.
tacentview Version 1.0.35 by Tristan Grimmer

USAGE: tacentview.exe [options] [inputfiles] 

Options:
--autoname -a           : Autogenerate output file names
--cli -c                : Use command line mode (required when using CLI)
--help -h               : Print help/usage information
--intype -i arg1        : Input file type(s)
--op arg1               : Operation
--outtype -o arg1       : Output file type
--overwrite -w          : Overwrite existing output files
--paramsAPNG arg1 arg2  : Save parameters for APNG files
--paramsBMP arg1        : Save parameters for BMP  files
--paramsGIF [8 args]    : Save parameters for GIF  files
--paramsJPG arg1        : Save parameters for JPG  files
--paramsPNG arg1        : Save parameters for PNG  files
--paramsQOI arg1 arg2   : Save parameters for QOI  files
--paramsTGA arg1 arg2   : Save parameters for TGA  files
--paramsTIFF [3 args]   : Save parameters for TIFF files
--paramsWEBP [3 args]   : Save parameters for WEBP files
--syntax -s             : Print syntax help
--verbosity -v arg1     : Verbosity from 0 to 2

Parameters:
[inputfiles]            : Input image files

MODE
----
You MUST call with -c or --cli to use this program in CLI mode.

Use the --help (-h) flag to print this help. To view generic command-line
syntax help use the --syntax (-s) flag. For example, to print syntax usage you
could call tacentview.exe -cs which expands to tacentview.exe -c -s

Set output verbosity with --verbosity (-v) and a single integer value after it
from 0 to 2. 0 means no text output, 1* is normal, and 2 is full/detailed.

INPUT IMAGES
------------
Each parameter of the command line shoud be a file or directory to process. You
may enter as many as you need. If no input files are specified, the current
directory is processed. You may also specify a manifest file containing images
to process using the @ symbol.

eg. @list.txt will load files from a manifest file called list.txt. Each line
of a manifest file should be the name of a file to process, the name of a dir
to process, start with a line-comment semicolon, or simply be empty.

When processing an entire directory of images you may specify what types of
input files to process. A type like 'tif' may have more than one accepted
extension (tif and tiff). The extension is not specified, the type is.
Use the --intype (-i) option to specify an input type. You may have more than
one -i to process multiple types. No -i means all supported types.

Supported input file types: tga png jpg gif webp qoi dds ktx ktx2 astc exr hdr 
apng bmp ico tif 
These cover file extensions: tga png jpg jpeg gif webp qoi dds ktx ktx2 astc 
exr hdr rgbe apng bmp ico tif tiff 

OPERATIONS
----------
Operations are specified using --op opname(arg1,arg2)
There most be no spaces between arguments. The operations get applied in the
order they were specified on the command line. Default argument values are
specified with an asterisk. Optional argumets are marked with an asterisk.
When either optional arguments are not provided or * is entered, the default
value is used. eg. --op zap(a,b,c*,d*) may be called with --op zap(a,b) which
would do the same thing as --op zap(a,b,*,*).

--op resize(wid,hgt,filt*,edge*)
  Resizes image by resampling. Allows non-uniform scale.
  wid:  Width. An int in range [4, 32768], 0*, or -1. If set to 0 or -1 it
        preserves the aspect ratio by using the height and original aspect.
  hgt:  Height. An int in range [4, 32768], 0*, or -1. If set to 0 or -1 it
        preserves the aspect ratio by using the width and original aspect.
  filt: Resample filter. Default is bilinear*. Only used if dimensions changed
        for the image being processed. See below for valid filter names.
  edge: Edge mode. Default is clamp*. Only used if dimensions changed for the
        image being processed. See note below for valid edge mode names.

--op canvas(wid,hgt,anc*,fill*,ancx*,ancy*)
  Resizes image by modifying the canvas area of the image. Vertical or
  horizontal letterboxes may be needed.
  wid:  Width. An int in range [4, 32768], 0*, or -1. If set to 0 or -1 it
        preserves the aspect ratio by using the height and original aspect.
  hgt:  Height. An int in range [4, 32768], 0*, or -1. If set to 0 or -1 it
        preserves the aspect ratio by using the width and original aspect.
  anc:  Anchor. One of tl, tm, tr, ml, mm*, mr, bl, bm. br. These are
        abbreviations for top-left, top-middle, top-right, etc.
  fill: Fill colour. Either specify with a hex in form #RRGGBBAA or use one of
        the predefined colours: black*, white, grey, red, green, blue, yellow
        cyan, or magenta.
  ancx: Explicit anchor X position. An int in range [-1*, 32768]. If -1 used
        the anc argument above takes priority.
  ancy: Explicit anchor Y position. An int in range [-1*, 32768]. If -1 used
        the anc argument above takes priority.

Supported filters: nearest box bilinear bicubic bicubic_catmullrom 
bicubic_mitchell bicubic_cardinal bicubic_bspline lanczos_narrow lanczos 
lanczos_wide 
Supported edge modes: clamp wrap 

OUTPUT IMAGES
-------------
The output files are generated based on the input files and chosen operations.
The extract, flipbook, and combine operations consume the current set of input
images when they create their output images. Extract creates one or more new
images. Flipbook and combine create a single new image. All other operations
work on each image separately.

The type of the output images is specified with the --outtype option. If no
outtype is specified the default is tga.
Supported output file types: tga png jpg gif webp qoi apng bmp tif 

In cases where the input images are processed and not consumed, the output
filename matches the input filename except that the extension/type may be
different. Eg. Seascape.jpg would save as Seascape.tga if the outtype was tga.

By default if an output file already exists, it is not overwritten. To allow
overwrite use the --overwrite (-w) flag. To have the tool try a different
filename if it aready exists, use the --autoname (-a) flag. It will append the
string _NN to the name where NN is a number that keeps incrementing until no
existing file is found.

OUTPUT PARAMETERS
-----------------
Different output image types have different features and may support different
parameters when saving. The following options cover setting these parameters.
These options do not have single-letter short forms. In all cases entering an
asterisk (*) means use the default value. In the desriptions below the *
indicates which is the default.

--paramsAPNG bpp dur
  bpp:  Bits per pixel. 24, 32, or auto*. Auto means decide based on opacity.
  dur:  Frame duration override in milliseconds. -1* means use current frame
        duration. 0 or more means override all frames to supplied value.

--paramsBMP bpp
  bpp:  Bits per pixel. 24, 32, or auto*. Auto means decide based on opacity.

--paramsGIF bpp qan loop alp dur dith filt samp
  bpp:  Bits per pixel from 1 to 8*. Results in palette colours from 2 to 256.
  qan:  Quantization method for palette generation.
        fixed:   Use a fixed colour palette for the chosen bpp. Low quality.
        spatial: Use scolorq algorithm. Slow but good for 32 colours or fewer.
        neu:     Use neuquant algorithm. Good for 64 colours or more.
        wu*:     Use XiaolinWu algorithm. Good for 64 colours or more.
  loop: Times to loop for animated GIFs. Choose 0* to loop forever. 
  alp:  Alpha threshold. Choose -1 for opaque(*). Otherwise in [0, 255] and
        if pixel alpha <= threshold the pixel is transparent.
  dur:  Frame duration override, -1* means no override. Otherwise in 1/100 s.
  dith: Dither level. Value in range 0.0 to 2.0+. Only applies to spatial
        quantization. 0.0* means auto-determine a good value for the current
        image based on its dimensions. Greater than zero means manually set the
        amount. A dither value of 0.1 results in no dithering. 2.0 results in
        significant dithering.
  filt: Filter size. Only applies to spatial quantization. Must be 1, 3*, or 5.
  samp: Sample factor. Only applies to neu quantization. 1* means whole image
        learning. 10 means 1/10 of image only. Max value is 30 (fastest).

--paramsJPG qual
  qual: Quality of jpeg as integer from 1 to 100. Default is 95*

--paramsPNG bpp
  bpp:  Bits per pixel. 24, 32, or auto*. Auto means decide based on opacity.

--paramsQOI bpp spc
  bpp:  Bits per pixel. 24, 32, or auto*. Auto means decide based on opacity.
  spc:  Colour space. srgb, lin, or auto*. Auto means keep the currenly loaded
        space. Use srgb for the sRGB space. Use lin for linear.

--paramsTGA bpp comp
  bpp:  Bits per pixel. 24, 32, or auto*. Auto means decide based on opacity.
  comp: Compression. none* or rle. Use rle for run-length encoded.

--paramsTIFF bpp zlib dur
  bpp:  Bits per pixel. 24, 32, or auto*. Auto means decide based on opacity.
  zlib: Use Zlib Compression. T* or F. This is a boolean. See note below.
  dur:  Frame duration override, -1* means no override. Otherwise units are ms.

--paramsWEBP loss qual dur
  loss: Generate lossy image. T or F*. This is a boolean. See note below.
  qual: Quality or compression amount in range 0.0 to 100.0. Default is 90.0*.
        Interpreted as quality for lossy images. Larger looks better but bigger
        files. Interpreted as compression strength for non-lossy. Larger values
        compress more but images take longer to generate.
  dur:  Frame duration override, -1* means no override. Otherwise units are ms.

For boolean arguments you may use "true", "t", "yes", "y", "on", "enable",
"enabled", "1", "+", and strings that represent non-zero integers as true.
These are case-insensitive. False is the result otherwise.
```

# CLI Design Notes

These are just thoughts on what could be implemented over time to make Tacent View usable in build pipelines or for patch processing of large numbers of files.

First, there will be no interactivity when executing these options so calls can be made in pipelines without needing further input. Operations will either succeed or not. When batch processing many files, there will be options allow checking if the operation needs to be recalculated or if the current output files already represents the completed operation. This is optional and when enabled accomplished by saving a sidecar file along with the processed image. This sidecar file includes the information specifying what the current output file represents (what operations were performed, when, and what the input file and modification date were). With this information the tool can decide whether it needs to redo the operation or not.

There will be an arbitrary number of input files, a set of operations that get applied to the inputs (in a particular order), followed by saving the output files(s).

There is not necessarily a one-to-one mapping between input files and output files. For example, generating a contact-sheet would have many inputs, but only one output. Conversely, extracting frames from an image would have one input file, and many outputs. The input files are specified explicitly, the output files are implicit with options to control the naming and format.

Here's an example of specifying input files. The order may or may not be important. For example, when generating a contact sheet order is important.

`viewer.exe @filelist.txt landscape.jpg building.png`

Operations are divided into two flavours: standard and extended. The former work my modifying a particular image without other dependencies. A one-to-one mapping of input image to output. Things like cropping, resizing, quantizing, etc fall into this category. The extended operations are ones that do not modify the input images, but rather use them to generate a new image or images. This includes extracting frames, generating a flipbook image, or combining multiple images into one multi-page or animated image.

Standard Operations are specified using the operation option: --op (-o) followed by one of the following operations. They are applied in the order specified.
* resize
* canvas
* crop
* flip
* rotate
* levels
* contrast
* brightness
* quantize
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
