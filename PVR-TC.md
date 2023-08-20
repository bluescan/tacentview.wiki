_Tacent View_ does not (yet) support Imagination Technologies' PVR textures. I'd like this to change for a number of reasons.

I'm not particularly familiar with this format, but it seems like the specification is now public. I've included a pdf below just in case the _official_ link ever changes.

[PVR_File_Format_Specification](https://github.com/bluescan/tacentview/files/12389098/PVR_File_Format_Specification.pdf)

[Official Home](https://imagination-technologies-cloudfront-assets.s3.eu-west-1.amazonaws.com/website-files/documents/PVR+File+Format.Specification.pdf)

There are a few things I really like about this format.
* It's simple and well-documented.
* It has been modernized to include the ASTC formats.
* It specifies coordinate systems in a clean way.
* It supports user-meta-data in a clean way.
* It allows only specific sides of a cube map to be stored.
* **And the important one**, it separates what the format for the data is from what the data in the format is.

This last one is important in my opinion because the current plethora of pixel formats as specified by and Vulcan and DirectX is, well, a bit of a mess. It all happened when it became obvious that colour-space information as well as different data representations were needed. For example, look at the DGXI pixel formats for the BGR8 pixel format:
```
DXGIFMT_B8G8R8A8_TYPELESS
DXGIFMT_B8G8R8A8_UNORM_SRGB
DXGIFMT_B8G8R8X8_TYPELESS
DXGIFMT_B8G8R8X8_UNORM_SRGB
```
We now have 4x as many formats as needed and yet they're all 4 components of 8 bits each. In the _Tacent_ library I also didn't like this and kept the formats clean. Satellite information is where the colour-space (what the data is) and the representation (how the data is to be interpreted) should be stored. Essentially there are 3 concepts here:
1) What the data is (colour-space/colour-profile. e.g. sRBG, linear, etc).
2) How the data is represented (e.g. UNORM, SIGNED/UNSIGNED, FLOAT etc).
3) How the data is encoded (pixel format).
These should be kept separate to avoid confusion and the necessity for boiler-plate code that has to separate this information from the large number of traditional pixel formats. This is what the PVR-spec does. In particular the
