# CLI Current Progress

All per-image operations are fully functional. Saving to any supported type is functional. Extract, flipbook, and combine operations are not yet implemented. These are the operations that do not have a one-to-one mapping of input image to output image. The current state is best communicated by a printout of the CLI usage instructions (--help):

```
Tacent View 1.0.36 in CLI Mode. Call with --help for instructions.
tacentview Version 1.0.36 by Tristan Grimmer

USAGE: tacentview [options] [inputfiles] 

Options:
--autoname -a           : Autogenerate output file names
--cli -c                : Use command line mode (required when using CLI)
--earlyexit -e          : Early exit / no skipping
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
Operations are specified using --op opname[arg1,arg2]
There most be no spaces between arguments. The operations get applied in the
order they were specified on the command line. Default argument values are
specified with an asterisk. Optional argumets are marked with an asterisk.
When either optional arguments are not provided or * is entered, the default
value is used. eg. --op zap[a,b,c*,d*] may be called with --op zap[a,b] which
would do the same thing as --op zap[a,b,*,*]. If the operation has all optional
arguments you may include an empty arg list with [] or leave it out. For
example if zap[*a,b*] you may call with --op zap[] or just --op zap as well.

--op resize[wid,hgt,filt*,edge*]
  Resizes image by resampling. Allows non-uniform scale.
  wid:  Width. An int in range [4, 32768], 0*, or -1. If set to 0 or -1 it
        preserves the aspect ratio by using the height and original aspect.
  hgt:  Height. An int in range [4, 32768], 0*, or -1. If set to 0 or -1 it
        preserves the aspect ratio by using the width and original aspect.
  filt: Resample filter. Default is bilinear*. Only used if dimensions changed
        for the image being processed. See below for valid filter names.
  edge: Edge mode. Default is clamp*. Only used if dimensions changed for the
        image being processed. See note below for valid edge mode names.

--op canvas[wid,hgt,anc*,fill*,ancx*,ancy*]
  Resizes image by modifying the canvas area of the image. You specify the new
  width and height. Vertical or horizontal letterboxes may be needed. This
  operation does not perform resampling.
  wid:  Width. An int in range [4, 32768], 0*, or -1. If set to 0 or -1 it
        preserves the aspect ratio by using the height and original aspect.
  hgt:  Height. An int in range [4, 32768], 0*, or -1. If set to 0 or -1 it
        preserves the aspect ratio by using the width and original aspect.
  anc:  Anchor. One of tl, tm, tr, ml, mm*, mr, bl, bm. br. These are
        abbreviations for top-left, top-middle, top-right, etc.
  fill: Fill colour. If letterboxes needed this is their colour. Either specify
        with a hex in form #RRGGBBAA or use one of the predefined colours:
        black*, white, grey, red, green, blue, yellow, cyan, magenta, or trans.
  ancx: Explicit anchor X position. An int in range [-1*, 32768]. If -1 used
        the anc argument above takes priority.
  ancy: Explicit anchor Y position. An int in range [-1*, 32768]. If -1 used
        the anc argument above takes priority.

--op aspect[asp,mode,anc*,fill*,ancx*,ancy*]
  Resizes image by modifying the canvas area of the image. You specify the new
  aspect ratio in the form NUM:DEN. Vertical or horizontal letterboxes may be
  needed. This operation does not perform resampling.
  asp:  Aspect ratio specified in form MM:NN where MM and NN are natural
        numbers. Default* for whole argument yields 16:9. Defaults for
        components are 16*:9*. These are also used if numbers <= 0 are input.
  mode: Mode when resizing. Accepts crop* or letter. In crop mode some of the
        image pixels may be cropped to get the correct aspect. In letterbox
        mode al the image pixels are guaranteed to be kept, but it may be
        necessary to add either horizontal or vertical letterboxes (not both).
  anc:  Anchor. One of tl, tm, tr, ml, mm*, mr, bl, bm. br. These are
        abbreviations for top-left, top-middle, top-right, etc.
  fill: Fill colour. If letterboxes needed this is their colour. Either specify
        with a hex in form #RRGGBBAA or use one of the predefined colours:
        black*, white, grey, red, green, blue, yellow, cyan, magenta, or trans.
  ancx: Explicit anchor X position. An int in range [-1*, 32768]. If -1 used
        the anc argument above takes priority.
  ancy: Explicit anchor Y position. An int in range [-1*, 32768]. If -1 used
        the anc argument above takes priority.

--op deborder[col*,chan*]
  Removes same-colour borders from images. Looks around the perimeter of the
  image to see if all rows or columns have the same test-colour and decides
  whether to remove or not. You may check any combination of RGBA colour
  channels. You may retrieve the test-colour from the image itself.
  col:  Test colour. Either specify with a hex in form #RRGGBBAA or use one of
        the predefined colours: black*, white, grey, red, green, blue, yellow,
        cyan, magenta, or trans. The default* is to get the colour from the
        origin of the image being processed. This is the bottom-left pixel.
  chan: Colour channels to test. You may test the border by looking only for
        matches in particular colour channels. These are specified with any
        combination of the letters RGBA or rgba. Default is RGBA*. At least one
        valid channel should be specified otherwise the default is used. Eg. RG
        tests the red and green channels. abG tests alpha, blue, and green.

--op crop[mode,x,y,mw,mh,fill*]
  Crops an image. You get to specify the lower-left origin and either a new
  width/height or the top-right corner. The values are pixels starting at 0.
  If the crop area you specify goes outside the image being processed, the fill
  colour is used. The resultant image must be at least 4x4.
  mode: Coordinate mode. Either abs* or rel. In absolute mode mw and mh are the
        position of the top right extent of the crop area. Pixels outside of
        this are cropped. In relative mode mw and mh are the new width and
        height of the cropped image.
  x:    The x of the lower-left origin of the crop area. Included in final
        pixels. Defaults to 0*.
  y:    The y of the lower-left origin of the crop area. Included in final
        pixels. Defaults to 0*.
  mw:   The max x of the upper-right extent of the crop area OR the new image
        width if in rel mode. Included in final pixels. Defaults to 3* in
        absolute mode or 4* in relative mode. Both defaults result in a 4x4.
  mh:   The max y of the upper-right extent of the crop area OR the new image
        height if in rel mode. Included in final pixels. Defaults to 3* in
        absolute mode or 4* in relative mode. Both defaults result in a 4x4.
  fill: Fill colour. Either specify with a hex in form #RRGGBBAA or use one of
        the predefined colours: black, white, grey, red, green, blue, yellow,
        cyan, magenta, or trans*. Trans is transparent-black.

--op flip[mode*]
  Flips an image either horizontally or vertically.
  mode: Either horizontal or vertical. Synonyms include h, v, H, V, Horizontal
        and Vertical. If mode not specified or specified as *, default is
        horizontal* which is about the vertical axis (left becomes right and
        vica-versa.

--op rotate[ang,mode*,upft*,dnft*,fill*]
  Rotates an image. Use negative angles for clockwise rotations. At a minimum
  you must supply the rotation angle in degrees or radians. There is also the
  ability to specify different sampling filters to get quality results, or
  preserve original colours for pixel art. After rotation is complete the areas
  not containing image pixels may be filled with a specified colour, or the
  image may be cropped and possibly resized back to original dimensions.
  ang:  Rotation angle. Specified in degrees. Defaults to 0.0* degrees. To
        specify in radians include the letter 'r' after the value. eg. -1.2r.
        Negatives rotate clockwise. For exact 90 and 180 degree rotations the
        following strings should be used so it uses a faster exact algorithm:
          For 90 Degree Anticlockwise :  90  90.0 acw ccw
          For 90 Degree Clockwise     : -90 -90.0 cw
          For 180 Degree Rotation     : 180 180.0
  mode: Rotation mode. One of fill, crop*, or resize. Fill mode will result in
        larger images and the fill-colour is used because the image bounds get
        rotated outside of the original area. Preserves all image content. Crop
        mode does the rotation and then crops anywhere that went outside. This
        may crop a little of the image depending on angle, but no fill is used.
        Resize mode does the same as crop but then proceeds to resample the
        image back to the original dimensions. Resampling does lose a little
        quality so this is not the default. Use resize mode when it is
        desireable to preserve the image size.
  upft: Upsample filter. See below for filter names. Default is bilinear*.
        Upsampling is used to create a larger image before rotation to give
        much better results. It is also valid to enter 'none' in which case no
        scaling-up of the image is performed. In this case all original pixel
        colours are preserved by using nearest neighbour colours. This is fast
        and a good choice for pixel-art and sprites.
  dnft: Downsample filter. Only used if up-filter is not none. This filter is
        used to restore image size after rotation. Specifying none* here uses
        a special upsample method that produces sharper results. Using box
        filter here is also a good choice. See below for valid filter names.
  fill: Fill colour. Only used if mode was fill. Either specify with a hex in
        form #RRGGBBAA or use one of the predefined colours: black*, white,
        grey, red, green, blue, yellow, cyan, magenta, or trans.

--op levels[bp,mp,wp,obp,owp,fram*,chan*,alg*]
  Adjusts image levels in a manner similar to photo-editing software. You
  specify black, mid, and white points, whether to operate on all frames or a
  single frame, which channel to use, and the gamma algorithm to use. At a
  minimum you must specify the 5 black, mid, and white points.
  bp:   Black point. Value must be between 0.0* and 1.0.
  mp:   Mid point. Value must be between blackpoint and whitepoint. If set to *
        or -1.0 the midpoint is computed automatically as the halfway point
        between the blackpoint and whitepoint.
  wp:   White point. Value must be between midpoint and 1.0*.
  obp:  Output black point. Value must be between 0.0* and 1.0.
  owp:  Output white point. Value must be between 0.0 and 1.0* and bigger than
        the output black point.
  fram: Frame number. This is the 0-based frame number to apply the levels
        adjustments to. If set to -1* all frames are adjusted. If frame number
        is too big campared to the number of frames in the current image, it
        will get clamped to the number available (last frame).
  chan: The channels the level adjustments should be made to. Choices are RGB*,
        R, G, B, and A. Lower-case also works.
  alg:  Power midpoint gamma algorithm. Boolean defaulting to true*. Lets you
        decide between 2 algorithms for the curve on the mid-tone gamma. If
        true uses a continuous base-10 power curve that smoothly transitions
        the full range. For this algo the gamma range is [0.1, 10.0] where 1.0
        is linear. This approximates GIMP. If false it tries to mimic Photoshop
        where there is a C1 discontinuity at gamma = 1. In this mode the gamma
        range is [0.01, 9.99] where 1.0 is linear. See below for valid
        arguments to supply boolean true or false.

--op contrast[cont,fram*,chan*]
  Adjusts contrast. Specify the contrast, whether to operate on all frames or a
  single frame, and which channel(s) to use.
  cont: Contrast value from 0.0 (none) to 1.0 (full contrast). A value of 0.5*
        leaves the image unmodified.
  fram: Frame number. This is the 0-based frame number to apply the contrast
        adjustment to. If set to -1* all frames are adjusted. If frame number
        is too big campared to the number of frames in the current image, it
        will get clamped to the number available (last frame).
  chan: The channels the contrast adjustment should be made to. Choices are
        RGB*, R, G, B, and A. Lower-case also works.

--op brightness[brit,fram*,chan*]
  Adjusts brightness. Specify the brightness, whether to operate on all frames
  or a single frame, and which channel(s) to use.
  brit: Brightness value from 0.0 (black) to 1.0 (white). A value of 0.5*
        leaves the image unmodified.
  fram: Frame number. This is the 0-based frame number to apply the brightness
        adjustment to. If set to -1* all frames are adjusted. If frame number
        is too big campared to the number of frames in the current image, it
        will get clamped to the number available (last frame).
  chan: The channels the brightness adjustment should be made to. Choices are
        RGB*, R, G, B, and A. Lower-case also works.

--op quantize[algo,ncol,xact*,fsam*,dith*]
  Quantize the image to a reduced set of colours using various methods. Specify
  the algorithm, number of colours, and any optional parameters. Quantization
  is based on the colour (RGB) components. The alpha channel, if present, is
  preserved/unchanged.
  algo: The method/algorithm for quantization: fix, wu*, neu, spc.
        fix: Fixed/predefined palette used. Pure black and white are
             guaranteed to be present.
        wu*: The Xiaolin Wu algorithm. Fast and good quality.
        neu: NeuQuant algorithm. Learning neural-net. The original high-quality
             quantization method.
        spc: Scolorq algorithm. Spatial quantiation. Slow but good quality for
             low numbers of colours (< 32). Only algo to offer dithering.
  ncol: Number of colours that will be present in image afterwards. Must be
        between 2 and 256* (both inclusive).
  xact: Boolean exact. Default is true*. See below for valid boolean arguments.
        If exact is true and the number of existing colours is less or equal to
        the requested, then the image will look identical after processing. If
        exact is false, all pixels get run through the chosen algorithm.
  fsam: FilterSize or SampleFactor. Only applies to spatial and neu algorithms.
        For scolorq this is the filter-size and must be 1, 3*, or 5.
        For neu quant this is the sample-factor from 1* to 30. Smaller values
        are better quality -- more faithful representation of the original.
  dith: Dither amount. Only applies to scolorq. Values from 0.0 to 30.0.
        The default is 0.0* which means auto-determine the dither amount based
        on the image dimensions and number of colours. Otherwise, a value of
        0.1 results in essentially no dither, and at around 20.0 there is
        significant dithering.

--op channel[mode*,chan*,col*]
  Channel operations affect components of all pixels. The supported modes
  support setting channels, blending using alpha, spreading a channel, and
  writing intensity to channels.
  mode: The channel operation mode. One of:
        set:    Sets specified channels to corresponding component in the
                supplied colour value.
        blend*: Blends background colour (bg) into the specified RGB channels
                by using the pixel-alpha to modulate. The new pixel colour is
                alpha*src_comp + (1-alpha)*bg_comp. This applies to any
                combination of input RGB channels. The final alpha is left
                unmodified if A not specified in channels. If A is specified
                the alpha is set to the A component of the supplied bg colour.
        spread: Spreads a specific single channel into the RGB chanbels.
        intens: Computes pixel intensity and sets any combination of RGBA
                channels to that intensity.
  chan: Colour channels. For set and intensity modes the default is RGB*. For
        blend mode default is RGBA*. For spread mode the single-channel default
        is R. Channels are specified with any combination of the letters RGBA
        or rgba.
  col:  Colour. Only used if mode is blend or set. Either specify with a hex in
        form #RRGGBBAA or use one of the predefined colours: black*, white,
        grey, red, green, blue, yellow, cyan, magenta, or trans. You can also
        specify a single integer that gets used for all RGBA components. The
        default value is black* full alpha.
  As an example, the command --op channel will create an image with
  pre-multiplied alphas. The blended in background will be black and the alpha
  will be 255 for all pixels.

Supported filters: nearest box bilinear bicubic bicubic_catmullrom 
bicubic_mitchell bicubic_cardinal bicubic_bspline lanczos_narrow lanczos 
lanczos_wide none 
Supported edge modes: clamp wrap 
For boolean arguments you may use "true", "t", "yes", "y", "on", "enable",
"enabled", "1", "+", and strings that represent non-zero integers as true.
These are case-insensitive. False is the result otherwise.

OUTPUT IMAGES
-------------
The output files are generated based on the input files and chosen operations.
The type of the output images is specified with --outtype type. The short
version -o may also be used. If no outtype is specified the default is tga.
Supported output file types: tga png jpg gif webp qoi apng bmp tif 

The output filename matches the input filename except that the extension/type
may be different. Eg. Seascape.jpg would save as Seascape.tga if the outtype
was tga.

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

EXIT CODE
---------
The return error code is 0 for success and 1 for failure. For 0 to be returned
every specified image must be successfully loaded, processed, and saved. A
failure in any step for any image results in an error. By default processing
continues to the next image even on a failure. If the --earlyexit (-e) flag is
set, processing stops immediately on any failure. Either way, any failure
returns a non-zero exit code.
```

# CLI Design Notes

These are just thoughts on what could be implemented to make Tacent View usable in build pipelines or for patch processing of large numbers of files.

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
* channel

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
