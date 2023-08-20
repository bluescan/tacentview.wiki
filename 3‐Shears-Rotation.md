This is another rotation mode I'd like to support in _tacent View_. Not too much to see here other than a link to the very fast and simple method for performing image rotation. What's not mentioned in the page that I think is important is that colours are preserved. The current method of colour-presevring arbitrary rotation in _Tacent View_ involves _not_ using any fancy filters -- basically using simple nearest-neighbour for the rotation source pixel after rotation. The skew/shear method should give better results and be faster to boot. Great for pixel art.

[Data Genetics Rotation](http://www.datagenetics.com/blog/august32013/index.html)

I'm also saving this locally just in case it ever goes away on me ;) Everything below (both images and the italic text) is from Nick Berry / Data Genetics!

_The heart of this method is the expansion of the single 2D rotation matrix into a three different matrices:_

![image](https://github.com/bluescan/tacentview/assets/19311462/67b3e6ca-7ed0-4741-a24f-9e53cc45f358)

_There are some very interesting properties of these three matrices:_
_The three matrices are all shear matrices._
_The first and the last matrices are the same._
_The determinant of each matrix is 1.0 (each stage is conformal and keeps the area the same)._

_As the shear happens in just one plane at time, and each stage is conformal in area, no aliasing gaps appear in any stage._

_In times-past, when floating point and trig calculations were expensive, these properties were very important. Because only one plane was being modified at once, no additional memory was needed as the code could simple walk down the raster line making the changes it needed. Pretty cool._

_Let's see this is action:_

![image](https://github.com/bluescan/tacentview/assets/19311462/0bf47216-2903-41ad-82d1-1da3e6e5865e)

_In the first shear operation, raster columns are simply shifted up and down relative to each other. The shearing is symmetric around the center of the image. It's analogous to shearing a deck of playing cards._
_The second shear operation does a similar thing on the previous image, but this time does the shearing left to right._
_The final shear is the same as the first operation; this time applied to the intermediate image._
_No gaps! How elegant is that? We just rotated an image an arbitrary amount (smoothly) using three shear operations!_
