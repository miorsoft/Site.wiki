# List of Modules&nbsp;&nbsp;&nbsp;v 0.3.2620  
13/11/2019 15:25:27  


## Categories
[IO](#IO)&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
[ColorSpace](#ColorSpace)&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
[Blend](#Blend)&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
[Resize](#Resize)&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
[Threshold](#Threshold)&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
[Blur](#Blur)&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
[Misc](#Misc)&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
[Art](#Art)&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
[Histogram](#Histogram)&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
[Contrast](#Contrast)&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
[Mapping](#Mapping)&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
[Math](#Math)&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
[Quantization](#Quantization)&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
[Uncategorized](#Uncategorized)&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;


## IO
| Module | Description |
| --- | --- |
| [INPUT](#INPUT) | The Loaded Picture. |
| [INPUT2](#INPUT2) | Secondary support Input picture. |
| [INPUTA](#INPUTA) | The Loaded Picture with Alpha Channel. |
| [OUTPUT](#OUTPUT) | The Output (saved as Jpg Picture). If you need Alpha channel use PNGOutA Module. |
| [PNGOUT](#PNGOUT) | Save as PNG WITHOUT Alpha Channel. |
| [PNGOUTA](#PNGOUTA) | Save as PNG with Alpha Channel. |




## ColorSpace
| Module | Description |
| --- | --- |
| [CHROMA](#CHROMA) | Chromaticity Space, No Intensity information. (Also called Normalized RGBs). |
| [CMYK2RGB](#CMYK2RGB) | Convert CMYK (Cyan, Magenta, Yellow, Black) colorspace to RGB. |
| [HCY2RGB](#HCY2RGB) | Convert HCY (hue-chroma-Luma) colorspace to RGB Color space. |
| [HSL2RGB](#HSL2RGB) | Convert HSL (Hue, Saturation, Luminance) to RGB colorspace with Standard HSL, quasimondo.com ,  'Darel Rex Finley HSP' algorithm HSV or HCL. |
| [LAB2RGB](#LAB2RGB) | Convert Lab colorspace to RGB Color space. |
| [LCH2RGB](#LCH2RGB) | Convert Cie Lch colorspace to RGB Color space. |
| [RGB2CMYK](#RGB2CMYK) | Convert RGB colorspace to CMYK (Cyan, Magenta, Yellow, Black). |
| [RGB2HCY](#RGB2HCY) | Convert RGB colorspace to HCY (hue-Chroma-Luma) Color space - For simplicity consider it as  HSL. |
| [RGB2HSL](#RGB2HSL) | Convert RGB colorspace to HSL (Hue, Saturation, Luminance) with Standard HSL, quasimondo.com , 'Darel Rex Finley HSP' algorithm HSV, or HCL. |
| [RGB2LAB](#RGB2LAB) | Convert RGB colorspace to Lab Color space. |
| [RGB2LCH](#RGB2LCH) | Convert RGB colorspace to Cie Lch Color space. |
| [RGB2XYZ](#RGB2XYZ) | Convert RGB colorspace to XYZ. |
| [RGB2YUV](#RGB2YUV) | Convert RGB colorspace to Y'UV  Y(Luma)UV (PAL), YCbCr or YIQ (NTSC). |
| [RGB2YXY](#RGB2YXY) | Convert RGB colorspace to Yxy. |
| [TECHNICOLOR](#TECHNICOLOR) | Simulate old 2-strip and 3-strip technicolor films. |
| [XYZ2RGB](#XYZ2RGB) | Convert XYZ colorspace to RGB. |
| [YUV2RGB](#YUV2RGB) | Convert Y'UV (PAL) , YCbCr or YIQ (NTSC) Colorspace to RGB. |
| [YXY2RGB](#YXY2RGB) | Convert Yxy colorspace to RGB. |




## Blend
| Module | Description |
| --- | --- |
| [BLEND](#BLEND) | Blend - Mix the first-channel with the 2nd-channel by an amount given by 3th Input. |
| [BLEND3](#BLEND3) | Blend 3 - Mix the 3-first-channels with the 2nd-3-channels by an amount given by 7th Input. |
| [CHROMAK](#CHROMAK) | Chromakey Blend (1st 3 inputs: Main Image, Last 3 Input: BackGround Image)  (The replacement is based on RGB-replace Hue). |
| [MIX2](#MIX2) | Mix 2 channels. |
| [MIX2W](#MIX2W) | Mix 2 inputs (1-2) by 2 weights (3-4). |
| [MIX2X3](#MIX2X3) | Mix 6 channels 2 by 2 same way as MIX2 (First 3 Inputs as RGB-1 and 2nd 3 Inputs as RGB-2). |
| [MIX3](#MIX3) | Mix 3 channels. |
| [MIX3W](#MIX3W) | Mix 3 inputs (1-2-3) by 3 weights (4-5-6). |




## Resize
| Module | Description |
| --- | --- |
| [CAIR](#CAIR) | Content Aware Image Resize.  Seam Carving algorithm (Experimental). |
| [CROP](#CROP) | Crop Image (Use Carefully, watch out 2D connections sizes). |
| [EXTENT](#EXTENT) | Extent Canvas. |
| [EXTENT3](#EXTENT3) | Enlarge Canvas. |
| [EXTENT4](#EXTENT4) | Enlarge Canvas. |
| [SIZE2X](#SIZE2X) | Resize Width and Height by 2X. |
| [SIZEHALF](#SIZEHALF) | Resize Width and Height by Half. |




## Threshold
| Module | Description |
| --- | --- |
| [LOCALOTSU](#LOCALOTSU) | Experimental Local Nobuyuki Otsu Multi-level Thresholding (Faster with Bigger Radius since Thresholds are interpolated). |
| [LOCALTHR](#LOCALTHR) | Local Threshold (Imocha Singh). |
| [OTSU](#OTSU) | Nobuyuki Otsu Multi-level Thresholding. |
| [SAUVOLA](#SAUVOLA) | Sauvola Thresholding (Global or Local). |
| [SOFTTHRSH](#SOFTTHRSH) | 'Cut' values between thresholds  ( Soft Thresholding ). |
| [SOFTTHRSH3](#SOFTTHRSH3) | 'Cut' values between thresholds  ( Soft Thresholding ) (3 Channels). |




## Blur
| Module | Description |
| --- | --- |
| [BILAOA](#BILAOA) | Orientation-Aligned Bilateral Filter  (WIP). |
| [BILAOAEX](#BILAOAEX) | Extended Orientation-Aligned Bilateral Filter  (WIP). |
| [BILATERAL](#BILATERAL) | Edge preserving smoothing filter. |
| [BLUR](#BLUR) | Gaussian/Box Blur. |
| [BLUR3](#BLUR3) | 3 Channels Gaussian/Box Blur. |
| [FASTEPS](#FASTEPS) | Fast Edge preserving Smoothing. IIR (Recursive). |
| [FASTEPS3](#FASTEPS3) | Fast Edge preserving Smoothing. IIR (Recursive). |
| [KUWAHARA](#KUWAHARA) | Non-linear smoothing filter that preserves edges. |
| [KUWANISO](#KUWANISO) | Anisotropic Kuwahara. |
| [MARCHINGS](#MARCHINGS) | Experimental Marching Squares. |
| [MEDIAN](#MEDIAN) | Median Filter. |
| [MEDIAN3](#MEDIAN3) | Median Filter on 3 channels. |
| [MTBLUR](#MTBLUR) | Motion BLUR (1 channel). |
| [MTBLUR3](#MTBLUR3) | Motion BLUR 3 channels. |
| [PAINT](#PAINT) | Set first 2  Input as Outputs of FLOW, and 3th as Source to 'paint' to. |
| [SHAPEBLUR](#SHAPEBLUR) | Blur using shapes like Circle Square Hexagon ecc. |
| [SHAPEBLUR3](#SHAPEBLUR3) | Blur using shapes like Circle Square Hexagon ecc on 3 channels. |
| [SNN](#SNN) | Symmetric Nearest Neighbour (Edge Preserving Smoothing). |
| [SNN3](#SNN3) | RGB Symmetric Nearest Neighbour (Edge Preserving Smoothing). |
| [SPINBLUR](#SPINBLUR) | Spin Blur. |
| [SPINBLUR3](#SPINBLUR3) | Spin Blur (3 channels). |
| [THRBLUR](#THRBLUR) | Threshold Gaussian Blur. |
| [THRBLUR3](#THRBLUR3) | Threshold Gaussian Blur, 3 channels. |
| [TILTSHIFT](#TILTSHIFT) | Fake Miniature - ToyEffect - Good with 'Panoramas' Pictures. |
| [VMOTIONBLUR](#VMOTIONBLUR) | Video Motion blur. Use only with videos frames. |
| [ZMBLUR](#ZMBLUR) | ZOOM BLUR (1 channel). |
| [ZMBLUR3](#ZMBLUR3) | ZOOM BLUR 3 channels. |




## Misc
| Module | Description |
| --- | --- |
| [DRAWTEXT](#DRAWTEXT) | Basic Text Drawer. |
| [FLOW](#FLOW) | Calc Gradient Flow - Outputs 1-Magnitude, 2-Angle (Range 0-1). |
| [HUE-HARM](#HUE-HARM) | HUE Harmonizer (Input 1 = HUE, Input 2 = Saturation). |
| [LENS](#LENS) | Camera Distorsion. |
| [MAGNIFIER](#MAGNIFIER) | Magnifier Glass. |
| [PLASTICWRAP](#PLASTICWRAP) | Plastic Wrap Effect. |
| [SKIN](#SKIN) | Skin tone adjust  (WIP). |
| [SPHERE](#SPHERE) | From flat picture to sphere (WIP). |
| [STRAIGHTEN](#STRAIGHTEN) | Auto Straighten ( Rotate along horizon ) WIP... |
| [VSPLIT](#VSPLIT) | Split Before and after (Useful for Videos). |




## Art
| Module | Description |
| --- | --- |
| [FRACTALIZE](#FRACTALIZE) | Experimental picture to fractal. |
| [MOSAIC](#MOSAIC) | WIP. |
| [NNART](#NNART) | Experimental Neural network reconstruction  (SLOW!). |
| [OILPAINT](#OILPAINT) | Oil Painting classic effect. |
| [OILPAINT3](#OILPAINT3) | Oil Painting classic effect (3Channels). |
| [PENCIL](#PENCIL) | Pencil Drawing    (Still Developing). |
| [PHOTOMOSAIC](#PHOTOMOSAIC) | WIP DO NOT USE !!!! Tile Photo Mosaic Artwork   (WIP). |
| [PIXELATE](#PIXELATE) | Pixelate. |
| [PUZZLE](#PUZZLE) | Jigsaw Puzzle. |
| [Q-BERTIFY](#Q-BERTIFY) | Q-Bert effect. |
| [STIPPLE2](#STIPPLE2) | Stipple effect. WIP. To use only with video frames. |
| [STIPPLING](#STIPPLING) | Stippling (static) based on Poisson disc distribution. |
| [STIPPLING2](#STIPPLING2) | Stippling (voronoi based). Very good !. |
| [VORONOI](#VORONOI) | Experimental Voronoi Tassellation. |
| [XCHORD](#XCHORD) | 'Chord Effect'. |
| [XFRACT](#XFRACT) | Do NOT Use WIP!!!. |
| [XMESH](#XMESH) | Creates a Mesh by selecting the most relevant points and drawing them according to proximity. |
| [XPAINTER](#XPAINTER) | Painter Effect. |
| [XPAINTER2](#XPAINTER2) | Painter Effect (2nd). |
| [XPENCIL](#XPENCIL) | Experimental Pencil. |
| [XPENCIL2](#XPENCIL2) | Artistic Pencil effect. |
| [XPOIS](#XPOIS) | Experimental Pois Art. |
| [XSCRIBBLE](#XSCRIBBLE) | 'Messy curves draw effect'. |
| [XSKETCH](#XSKETCH) | Sketch style Abstraction on RGB channels. |
| [XSTROKES](#XSTROKES) | Experimental Art-Draw Strokes. |
| [ZDEFORM](#ZDEFORM) | Experimental deformation. |
| [ZMOTION](#ZMOTION) | Experimental Motion. |




## Histogram
| Module | Description |
| --- | --- |
| [HISTOEQU](#HISTOEQU) | HISTOGRAM Equalization. (CLHE - Contrast Limited Histogram Equalization). |
| [HISTOMATCH](#HISTOMATCH) | Histogram Matching - Change Input1 to match Input2 Histogram. |
| [LOCALHE](#LOCALHE) | Local Histogram Equalization   (CLAHE - Contrast Limited Adaptive Histogram Equalization). |
| [LOCALHE3](#LOCALHE3) | 3 channels Local Histogram Equalization   (CLAHE - Contrast Limited Adaptive Histogram Equalization). |
| [LOCALHEII](#LOCALHEII) | Local Histogram Equalization[2]   (CLAHE - Contrast Limited Adaptive Histogram Equalization) for each pixel. |
| [STRETCH](#STRETCH) | Histogram Contrast Stretch. |
| [STRETCH3](#STRETCH3) | Histogram Contrast Stretch (3 channels). |




## Contrast
| Module | Description |
| --- | --- |
| [ACE](#ACE) | Adaptive Contrast Enhancement. |
| [ADVLC](#ADVLC) | Advanced Local Contrast (Still developing.. ). |
| [COLORCONTRAST](#COLORCONTRAST) | Color Contrast:   Make Lighter choosen hue and darker complementary hue (inspired by Luminar). |
| [LCN](#LCN) | (Local) Contrast Normalization  - Set Radius to 0 to do a Global Contrast Normalization. |
| [LCONTRAST](#LCONTRAST) | Set Radius. |
| [VRACE](#VRACE) | Variable Radius Adaptive Contrast Enhancement. |
| [VRCLAHE](#VRCLAHE) | Variable Radius CLAHE (a sort of Fake HDR) - Very slow, since for each pixel is done a Contrast Limited Histogram Equalization using its pixel neighbour window. |
| [VRLCN](#VRLCN) | Variable Radius Local Contrast Normalization (WIP). |




## Mapping
| Module | Description |
| --- | --- |
| [CUBICBEZIER](#CUBICBEZIER) | CubicBezier through 2 given points. |
| [CURVE](#CURVE) | Simple 5Points Spline Curve transformation (X at every 1/4). |
| [CURVE9](#CURVE9) | Simple 9Points Spline Curve transformation (X at every 1/8). |
| [GAMMA](#GAMMA) | Forward / Inverse Gamma Correction. |
| [GAMMA3](#GAMMA3) | RGB Forward / Inverse Gamma Correction. |
| [LOCALMAP](#LOCALMAP) | Local Map range using Input Min and Max range values mapped to New Min and New Max Values.   [0 - 100] = NORMALIZE     (Output not Clamped). |
| [LOCALNORM](#LOCALNORM) | Change Local mean and variance to defined values. |
| [MAP](#MAP) | Map range using Input Min-Max range values mapped to New Min and New Max Values.   [0 - 100] = NORMALIZE   (Output not Clamped). |
| [MAP3](#MAP3) | Map range using Input Min and Max range values mapped to New Min and New Max Values.    [0 - 100] = NORMALIZE    (Output not Clamped). |
| [NORMALIZE](#NORMALIZE) | Image Normalization: Change global mean and variance to defined values. |
| [NORMALIZE3](#NORMALIZE3) | Image Normalization: Change 3Channels global mean and variance to defined values. |
| [NRMLZDVEC](#NRMLZDVEC) | 'Vector' Normalization. |
| [TONEMAP](#TONEMAP) | Tone Mapping Single channel (Use ToneMap3 for all RGB channels). |
| [TONEMAP3](#TONEMAP3) | Tone Mapping (3 channels). |
| [WHITEBAL](#WHITEBAL) | WhiteBalance using Gray-World assumption. |




## Math
| Module | Description |
| --- | --- |
| [ABS](#ABS) | Absoulte Values. |
| [ABS3](#ABS3) | Absoulte Values (3 channels). |
| [ADD](#ADD) | Add a constant Value to Input. |
| [ADD3](#ADD3) | Add/Sub RGB Values  (it can be used even with other channels types). |
| [CLAMP](#CLAMP) | Clamp between 2 values. |
| [CLAMP01](#CLAMP01) | Clamp channel values between 0 and 1 - The Outputs of some modules can be outside of 0-1 range. |
| [CLAMP3](#CLAMP3) | Clamp between 2 values (3 Channels). |
| [COLORMATRIX](#COLORMATRIX) | Color Matrix. |
| [DCT](#DCT) | Pure Discrete Cosine Transform. |
| [EXP-LOG](#EXP-LOG) | Perform Exp() or Log() function. More precisely: EXP=(Exp(X)-1)/(Exp(1)-1), LOG=Log(X*(Exp(1)-1)+1). |
| [FORMULA](#FORMULA) | Formula - Custom Formula ... |
| [FORMULA2](#FORMULA2) | Formula2 - 2 inputs Custom Formula ... |
| [FORMULA3](#FORMULA3) | Formula3 - 3 inputs Custom Formula ... |
| [FORMURGB](#FORMURGB) | FormulaRGB - 3 inputs 3 Outputs Custom Formulas. |
| [GAIN](#GAIN) | Inigo Quilez Gain. |
| [GAIN3](#GAIN3) | Inigo Quilez Gain (3 Channels). |
| [IDCT](#IDCT) | Pure Inverse Discrete Cosine Transform. |
| [INVERT](#INVERT) | Invert a channel: Output = 1 - Input. |
| [INVERT3](#INVERT3) | Invert 3 channels: Output = 1 - Input. |
| [LOCALGAIN](#LOCALGAIN) | Local (Inigo Quilez) Gain. |
| [LOCALGAIN3](#LOCALGAIN3) | Local (Inigo Quilez) Gain   (3 Channels). |
| [MEAN](#MEAN) | Arithmetic Harmonic Contraharmonic and Geometric mean. |
| [MEAN3](#MEAN3) | Arithmetic Harmonic Contraharmonic and Geometric mean. |
| [MUL](#MUL) | multiply by a Value (base 0.5 means an X shift by -0.5). |
| [MUL3](#MUL3) | multiply 3 channels by a Value (base 0.5 means an X shift by -0.5). |
| [POW](#POW) | Standard Power. |
| [POW3](#POW3) | Standard Power on 3 Channels. |
| [POWEX](#POWEX) | high values decrease contrast, Low Values Increase Contrast - Special Kind of Power function (see PDF). |
| [POWEX3](#POWEX3) | high values decrease contrast, Low Values Increase Contrast - Special Kind of Power function (see PDF). |
| [SMOOTHMM](#SMOOTHMM) | Smooth Min/Max. |
| [SMOOTHSTP](#SMOOTHSTP) | Smooth Step (Threshold). |
| [STDDEV](#STDDEV) | Standard Deviation. |
| [STDDEV3](#STDDEV3) | Standard Deviation 3. |
| [VALUE](#VALUE) | A constant Value (No input, only 1 output). |
| [VALUE3](#VALUE3) | 3 constant Values (No input, only 3 outputs). |




## Quantization
| Module | Description |
| --- | --- |
| [K-MEAN1D](#K-MEAN1D) | Set N of Clusters. |
| [K-MEAN2D](#K-MEAN2D) | Set N of Clusters. |
| [K-MEAN3D](#K-MEAN3D) | Set N of Clusters. |
| [QUANTGNG3](#QUANTGNG3) | Growning Neural Gas Quantization. |
| [QUANTIZE](#QUANTIZE) | Simple quantization. |




## Uncategorized
| Module | Description |
| --- | --- |
| [8COLORS](#8COLORS) | Retro 8Colors style. |
| [AUS](#AUS) | developing/testing pourpose  WIP! DO NOT USE!. |
| [BCS](#BCS) | Brightness Contrast Saturation  (RGB). |
| [BORDERS](#BORDERS) | Darker Borders /  Vignetting. |
| [CANNYEDGE](#CANNYEDGE) | Canny Edge Detector (WIP). |
| [CARTMEV2](#CARTMEV2) | perform an Effect similar to LC (but separable) taken from an old program. |
| [CORNERS](#CORNERS) | SUSAN corners detection. |
| [DCT-BP](#DCT-BP) | EXPERIMENTAL Discrete Cosine Transform Band Pass. |
| [DCTEQU](#DCTEQU) | Discrete Cosine Transform Equalizer. |
| [DCTFX](#DCTFX) | EXPERIMENTAL Discrete Cosine Transform FX. |
| [DIFFUSION](#DIFFUSION) | Iso/Anisotropic Diffusion. |
| [DISPARITY](#DISPARITY) | Disparity Map WIP. |
| [DISTORTION](#DISTORTION) | DISTORT, a set of spatial Deform algorithm (Rotate Too). |
| [DITHERING](#DITHERING) | Error Diffusion Dithering. |
| [DOG](#DOG) | Difference of Gaussians  (R2=R*2). |
| [DOGBYF](#DOGBYF) | Flow based DoG (Difference of Gaussians). |
| [DROSTE](#DROSTE) | WIP! Effect of a picture recursively appearing within itself, in a place where a similar picture would realistically be expected to appear. |
| [EDGES](#EDGES) | Edges detector (Sobel Magnitude). |
| [EXPER1](#EXPER1) | DO NOT USE!!! WIP. |
| [FAKEHDR](#FAKEHDR) | HDR tone Mapping. VERY SLOW. Deprecated. Instead use 'tonemap' module. |
| [FAKEHDR2](#FAKEHDR2) | Fake HDR2 Experimental  DEPRECATED:  use 'tonemap' module instread. |
| [FAKEHDR3](#FAKEHDR3) | Fake Hdr Durand (Known as ToneMap Durand)  DEPRECATED:  use 'tonemap' module instread. |
| [FFTTEST](#FFTTEST) | EXPERIMENTAL fft Not Ready!. |
| [FLIP](#FLIP) | Horizontal Vertical & Both Flip/Mirror. |
| [FLIP3](#FLIP3) | Horizontal Vertical & Both Flip/Mirror. |
| [FLOW2](#FLOW2) | Calc Gradient Flow - Outputs 1-Magnitude, 2-Angle (Range 0-1). |
| [FLOWEX](#FLOWEX) | EXPERIMENTAL DO NOT USE ! Extended FLOW. |
| [GLASS](#GLASS) | Glass effect (1 Channel). |
| [GLASS3](#GLASS3) | Glass effect (3 Channels). |
| [GLOW](#GLOW) | Glow Effect [Look projects 'Glow Constructed...' ] (also colled specular Bloom). |
| [HALFTONE](#HALFTONE) | Halftone. |
| [HATCHING](#HATCHING) | Hatching-Stipple  - Still developing. |
| [HAZE](#HAZE) | Create Haze. |
| [HEATMAP](#HEATMAP) | Garyscale to HeatMap. |
| [HMAPD](#HMAPD) | Height Map Deform. Deform by Heightmap (4th input as heightmap). |
| [LCD-DISP](#LCD-DISP) | LCD Display Effect. |
| [MORPHO](#MORPHO) | Morphology. |
| [NOISE](#NOISE) | NOISE - Fractional Brownian Motion. |
| [NOISE2](#NOISE2) | Noise 2nd -  Generate Noise tweaking 3 layers parameter. |
| [NOISER](#NOISER) | Spatial Deform by Noise (Fractional Brownian Motion). |
| [OFFSET](#OFFSET) | Horizontal Vertical Offset. |
| [OFFSET3](#OFFSET3) | Horizontal vertical Offset. |
| [PALETTIZE](#PALETTIZE) | Single channel to RGB Palette using Cos functions. |
| [PYRAMIDD](#PYRAMIDD) | Pyramid Based Level-Details Enhancement / Reduction. |
| [PYRAMRGB](#PYRAMRGB) | Pyramid Based Level-Details Enhancement / Reduction. |
| [RAMP](#RAMP) | Gradient Ramp. |
| [RENDER](#RENDER) | Draw 2nd channel (Foreground) to the 1st Input (Background) at a given position and size. |
| [RENDER3](#RENDER3) | Draw 2nd triplet of inputs (Foreground) to the 1st triplet (Background) at a given position and size. |
| [RENDER3EX](#RENDER3EX) | Draw 2nd triplet of inputs (Foreground) to the 1st triplet (Background) at given 4 CORNERS position. |
| [RENDEREX](#RENDEREX) | Draw 2nd channel (Foreground) to the 1st Input (Background) at given 4 CORNERS position. |
| [RGBSCREEN](#RGBSCREEN) | RGB screen effect NOT Ready|. |
| [SATURATION](#SATURATION) | Adjust a color saturation separately in each color (R G B). |
| [SCRATCHES](#SCRATCHES) | Scratches. to Simulate old film. |
| [SEPIA](#SEPIA) | Sepia - Vintage. |
| [SEPIAGRAY](#SEPIAGRAY) | Sepia - Vintage Starting from GrayScale Image. |
| [SHIFT](#SHIFT) | 'Shift' left/right - Very useful to HUE shift. |
| [SHOCK](#SHOCK) | Shock filter ...  Still Developing. |
| [SKELETON](#SKELETON) | 'Skeletonize'. |
| [SOLARIZE](#SOLARIZE) | Classic Solarize effect (1 channel). |
| [SOLARIZE3](#SOLARIZE3) | Classic Solarize effect (3 channels). |
| [SORTING](#SORTING) | Pixel Sorting. |
| [SPLIT](#SPLIT) | Vertical/Horizontal Half Split (Useful for Stereo Images). |
| [SPLIT3](#SPLIT3) | Vertical/Horizontal Half Split (Useful for Stereo Images). |
| [STEREO](#STEREO) | Stereo Anaglyph. |
| [STIPPLE](#STIPPLE) | Stipple effect. Most for Videos. For static Stippling use 'Stippling' module. |
| [TEMPER](#TEMPER) | Temperature and tint. |
| [THINNING](#THINNING) | Zhang Suen Thinning (Usually it't better to apply Otsu thresholding before) [Similar to Skeleton-Module]. |
| [TILEFY](#TILEFY) | Create a texture repetition  DO NOT USE !!! (WRONG). |
| [TRACE](#TRACE) | Trace WIP - Still developing!. |
| [USM](#USM) | Unsharp Mask. |
| [VIBRANCE](#VIBRANCE) | Vibrance. |
| [VOPTICALFLOW](#VOPTICALFLOW) | Experimental Video frames optical flow (WIP). |
| [WATERMAP](#WATERMAP) | Water Height Map , to use as input for HMD (HeightMap Deformer). |


***
# IO
&nbsp;
### ![Image000](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/000.jpg)&nbsp;&nbsp;&nbsp;INPUT
-000-&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
*The Loaded Picture.*  
This is the Input Picture resized by current resize settings.  


Inputs: **0**  
Outputs: **3**&nbsp;&nbsp;&nbsp;[red ]&nbsp;&nbsp;&nbsp;[green ]&nbsp;&nbsp;&nbsp;[blue ]  


This is the main image.  
It is resized according to the "resize by" option.  
The outputs represent the RGB color values in the range from 0 to 1 in floating point notation (not from 0 to 255)  
You can think of each connection (and applies to all modules) as a 2D surface. Where the X and Y coordinates identify the pixel coordinates and the height at that position rapresent the quantity of the current channel.  
If you need to use the Alpha Channel instead of this module you can use [INPUTA](#INPUTA) , that is the sampe plus the Alpha channel.  

  
&nbsp;
### ![Image060](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/060.jpg)&nbsp;&nbsp;&nbsp;INPUT2
-060-&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
*Secondary support Input picture.*  
With this you can mix and include any ''secondary'' picture you want in image manipulation.
It will be resized to Main input picture size.  
&nbsp;&nbsp;&nbsp;__Parameters (1):__
* File Path&nbsp;&nbsp;&nbsp;- Default 0


Inputs: **0**  
Outputs: **4**&nbsp;&nbsp;&nbsp;[R]&nbsp;&nbsp;&nbsp;[G]&nbsp;&nbsp;&nbsp;[B]&nbsp;&nbsp;&nbsp;[Alpha]  
&nbsp;
### ![Image182](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/182.jpg)&nbsp;&nbsp;&nbsp;INPUTA
-182-&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
*The Loaded Picture with Alpha Channel.*  
This is the Input Picture resized by current resize settings.  


Inputs: **0**  
Outputs: **4**&nbsp;&nbsp;&nbsp;[red ]&nbsp;&nbsp;&nbsp;[green ]&nbsp;&nbsp;&nbsp;[blue ]&nbsp;&nbsp;&nbsp;[Alpha ]  
&nbsp;
### ![Image001](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/001.jpg)&nbsp;&nbsp;&nbsp;OUTPUT
-001-&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
*The Output (saved as Jpg Picture). If you need Alpha channel use PNGOutA Module.*  
This is the Output Picture result that will be saved in OUT folder in Jpg format.  If Alpha channel is needed instead of this Module use PNGOutA Module.  


Inputs: **3**&nbsp;&nbsp;&nbsp;[red ]&nbsp;&nbsp;&nbsp;[green ]&nbsp;&nbsp;&nbsp;[blue ]  
Outputs: **0**  
&nbsp;
### ![Image251](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/251.jpg)&nbsp;&nbsp;&nbsp;PNGOUT
-251-&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
*Save as PNG WITHOUT Alpha Channel.*  
This is the Output Picture result that will be saved in OUT folder in PNG format.  


Inputs: **3**&nbsp;&nbsp;&nbsp;[red ]&nbsp;&nbsp;&nbsp;[green ]&nbsp;&nbsp;&nbsp;[blue ]  
Outputs: **0**  
&nbsp;
### ![Image115](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/115.jpg)&nbsp;&nbsp;&nbsp;PNGOUTA
-115-&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
*Save as PNG with Alpha Channel.*  
This is the Output Picture result that will be saved in OUT folder in PNG format.  


Inputs: **4**&nbsp;&nbsp;&nbsp;[red ]&nbsp;&nbsp;&nbsp;[green ]&nbsp;&nbsp;&nbsp;[blue ]&nbsp;&nbsp;&nbsp;[Alpha ]  
Outputs: **0**  
***
# COLORSPACE
&nbsp;
### ![Image161](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/161.jpg)&nbsp;&nbsp;&nbsp;CHROMA
-161-&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
*Chromaticity Space, No Intensity information. (Also called Normalized RGBs).*  
.  


Inputs: **3**&nbsp;&nbsp;&nbsp;[R]&nbsp;&nbsp;&nbsp;[G]&nbsp;&nbsp;&nbsp;[B]  
Outputs: **3**&nbsp;&nbsp;&nbsp;[cR]&nbsp;&nbsp;&nbsp;[cG]&nbsp;&nbsp;&nbsp;[cB]  



![](https://latex.codecogs.com/png.latex?\large%20length={r+g+b}} )  
![](https://latex.codecogs.com/png.latex?\large%20r'=\frac{r}{length}=\frac{r}{r+g+b} ) 

This is very similar to the [NRMLZDVEC](#NRMLZDVEC) module. That sometimes is better
  
&nbsp;
### ![Image170](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/170.jpg)&nbsp;&nbsp;&nbsp;CMYK2RGB
-170-&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
*Convert CMYK (Cyan, Magenta, Yellow, Black) colorspace to RGB.*  
.  


Inputs: **4**&nbsp;&nbsp;&nbsp;[Cyan]&nbsp;&nbsp;&nbsp;[Magenta]&nbsp;&nbsp;&nbsp;[Yellow]&nbsp;&nbsp;&nbsp;[Black]  
Outputs: **3**&nbsp;&nbsp;&nbsp;[red]&nbsp;&nbsp;&nbsp;[green]&nbsp;&nbsp;&nbsp;[blue]  
&nbsp;
### ![Image026](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/026.jpg)&nbsp;&nbsp;&nbsp;HCY2RGB
-026-&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
*Convert HCY (hue-chroma-Luma) colorspace to RGB Color space.*  
The HCY colorspace is similar to HSL. http://www.chilliant.com/rgb2hsv.html    http://chilliant.blogspot.it/2012/08/rgbhcy-in-hlsl.html.  


Inputs: **3**&nbsp;&nbsp;&nbsp;[Hue]&nbsp;&nbsp;&nbsp;[Chroma/Saturation]&nbsp;&nbsp;&nbsp;[Y Luma]  
Outputs: **3**&nbsp;&nbsp;&nbsp;[red]&nbsp;&nbsp;&nbsp;[green]&nbsp;&nbsp;&nbsp;[blue]  
&nbsp;
### ![Image066](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/066.jpg)&nbsp;&nbsp;&nbsp;HSL2RGB
-066-&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
*Convert HSL (Hue, Saturation, Luminance) to RGB colorspace with Standard HSL, quasimondo.com ,  'Darel Rex Finley HSP' algorithm HSV or HCL.*  
.  
&nbsp;&nbsp;&nbsp;__Parameters (1):__
* Algorithm    :&nbsp;&nbsp;&nbsp;Default [Standard(HSL)]
  * Quasimondo
  * Standard(HSL)
  * HSP
  * HSV
  * HCL


Inputs: **3**&nbsp;&nbsp;&nbsp;[Hue]&nbsp;&nbsp;&nbsp;[Saturation]&nbsp;&nbsp;&nbsp;[Luma]  
Outputs: **3**&nbsp;&nbsp;&nbsp;[red]&nbsp;&nbsp;&nbsp;[green]&nbsp;&nbsp;&nbsp;[blue]  
&nbsp;
### ![Image003](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/003.jpg)&nbsp;&nbsp;&nbsp;LAB2RGB
-003-&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
*Convert Lab colorspace to RGB Color space.*  
This apply to standard (CIE)Lab colorspace the RGB Colorspace conversion.  


Inputs: **3**&nbsp;&nbsp;&nbsp;[L]&nbsp;&nbsp;&nbsp;[a]&nbsp;&nbsp;&nbsp;[b]  
Outputs: **3**&nbsp;&nbsp;&nbsp;[red ]&nbsp;&nbsp;&nbsp;[green ]&nbsp;&nbsp;&nbsp;[blue ]  
&nbsp;
### ![Image222](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/222.jpg)&nbsp;&nbsp;&nbsp;LCH2RGB
-222-&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
*Convert Cie Lch colorspace to RGB Color space.*  
.  


Inputs: **3**&nbsp;&nbsp;&nbsp;[L ]&nbsp;&nbsp;&nbsp;[c ]&nbsp;&nbsp;&nbsp;[H ]  
Outputs: **3**&nbsp;&nbsp;&nbsp;[red ]&nbsp;&nbsp;&nbsp;[green ]&nbsp;&nbsp;&nbsp;[blue ]  
&nbsp;
### ![Image169](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/169.jpg)&nbsp;&nbsp;&nbsp;RGB2CMYK
-169-&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
*Convert RGB colorspace to CMYK (Cyan, Magenta, Yellow, Black).*  
.  


Inputs: **3**&nbsp;&nbsp;&nbsp;[red]&nbsp;&nbsp;&nbsp;[green]&nbsp;&nbsp;&nbsp;[blue]  
Outputs: **4**&nbsp;&nbsp;&nbsp;[Cyan]&nbsp;&nbsp;&nbsp;[Magenta]&nbsp;&nbsp;&nbsp;[Yellow]&nbsp;&nbsp;&nbsp;[Black]  
&nbsp;
### ![Image025](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/025.jpg)&nbsp;&nbsp;&nbsp;RGB2HCY
-025-&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
*Convert RGB colorspace to HCY (hue-Chroma-Luma) Color space - For simplicity consider it as  HSL.*  
The HCY colorspace is similar to HSL. http://www.chilliant.com/rgb2hsv.html    http://chilliant.blogspot.it/2012/08/rgbhcy-in-hlsl.html.  


Inputs: **3**&nbsp;&nbsp;&nbsp;[red]&nbsp;&nbsp;&nbsp;[green]&nbsp;&nbsp;&nbsp;[blue]  
Outputs: **3**&nbsp;&nbsp;&nbsp;[Hue]&nbsp;&nbsp;&nbsp;[Chroma/Saturation]&nbsp;&nbsp;&nbsp;[Y Luma]  
&nbsp;
### ![Image065](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/065.jpg)&nbsp;&nbsp;&nbsp;RGB2HSL
-065-&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
*Convert RGB colorspace to HSL (Hue, Saturation, Luminance) with Standard HSL, quasimondo.com , 'Darel Rex Finley HSP' algorithm HSV, or HCL.*  
.  
&nbsp;&nbsp;&nbsp;__Parameters (1):__
* Algorithm    :&nbsp;&nbsp;&nbsp;Default [Standard(HSL)]
  * Quasimondo
  * Standard(HSL)
  * HSP
  * HSV
  * HCL


Inputs: **3**&nbsp;&nbsp;&nbsp;[red]&nbsp;&nbsp;&nbsp;[green]&nbsp;&nbsp;&nbsp;[blue]  
Outputs: **3**&nbsp;&nbsp;&nbsp;[Hue]&nbsp;&nbsp;&nbsp;[Saturation]&nbsp;&nbsp;&nbsp;[luminance]  
&nbsp;
### ![Image002](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/002.jpg)&nbsp;&nbsp;&nbsp;RGB2LAB
-002-&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
*Convert RGB colorspace to Lab Color space.*  
This apply to RGB colorspace the standard CieLab Colorspace conversion.  


Inputs: **3**&nbsp;&nbsp;&nbsp;[red ]&nbsp;&nbsp;&nbsp;[green ]&nbsp;&nbsp;&nbsp;[blue ]  
Outputs: **3**&nbsp;&nbsp;&nbsp;[L ]&nbsp;&nbsp;&nbsp;[a ]&nbsp;&nbsp;&nbsp;[b ]  
&nbsp;
### ![Image221](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/221.jpg)&nbsp;&nbsp;&nbsp;RGB2LCH
-221-&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
*Convert RGB colorspace to Cie Lch Color space.*  
.  


Inputs: **3**&nbsp;&nbsp;&nbsp;[red ]&nbsp;&nbsp;&nbsp;[green ]&nbsp;&nbsp;&nbsp;[blue ]  
Outputs: **3**&nbsp;&nbsp;&nbsp;[L ]&nbsp;&nbsp;&nbsp;[c ]&nbsp;&nbsp;&nbsp;[H ]  
&nbsp;
### ![Image090](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/090.jpg)&nbsp;&nbsp;&nbsp;RGB2XYZ
-090-&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
*Convert RGB colorspace to XYZ.*  
.  


Inputs: **3**&nbsp;&nbsp;&nbsp;[red]&nbsp;&nbsp;&nbsp;[green]&nbsp;&nbsp;&nbsp;[blue]  
Outputs: **3**&nbsp;&nbsp;&nbsp;[X]&nbsp;&nbsp;&nbsp;[Y]&nbsp;&nbsp;&nbsp;[Z]  
&nbsp;
### ![Image094](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/094.jpg)&nbsp;&nbsp;&nbsp;RGB2YUV
-094-&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
*Convert RGB colorspace to Y'UV  Y(Luma)UV (PAL), YCbCr or YIQ (NTSC).*  
Convert RGB to YCbCr,  YUV and YIQ colorspaces. 
YCbCr - Very similar to YUV. See Wikipedia.
YUV - Is the PAL/European Standard for color television broadcasting. See Wikipedia.
YIQ - Is the NTSC Standard for color television broadcasting. I -> Blu/Red. Q -> Green/Magenta.  
&nbsp;&nbsp;&nbsp;__Parameters (1):__
* ColorSpace     :&nbsp;&nbsp;&nbsp;Default [YUV]
  * YCbCr
  * YUV
  * YIQ


Inputs: **3**&nbsp;&nbsp;&nbsp;[red]&nbsp;&nbsp;&nbsp;[green]&nbsp;&nbsp;&nbsp;[blue]  
Outputs: **3**&nbsp;&nbsp;&nbsp;[Y,Y,Y]&nbsp;&nbsp;&nbsp;[Cb,U,I]&nbsp;&nbsp;&nbsp;[Cr,V,Q]  
&nbsp;
### ![Image152](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/152.jpg)&nbsp;&nbsp;&nbsp;RGB2YXY
-152-&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
*Convert RGB colorspace to Yxy.*  
.  
&nbsp;&nbsp;&nbsp;__Parameters (1):__
* ColorSpace     :&nbsp;&nbsp;&nbsp;Default [Yxy]
  * Yxy
  * Yu'v'


Inputs: **3**&nbsp;&nbsp;&nbsp;[red]&nbsp;&nbsp;&nbsp;[green]&nbsp;&nbsp;&nbsp;[blue]  
Outputs: **3**&nbsp;&nbsp;&nbsp;[Y]&nbsp;&nbsp;&nbsp;[X,u]&nbsp;&nbsp;&nbsp;[Y,v]  
&nbsp;
### ![Image204](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/204.jpg)&nbsp;&nbsp;&nbsp;TECHNICOLOR
-204-&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
*Simulate old 2-strip and 3-strip technicolor films.*  
.  
&nbsp;&nbsp;&nbsp;__Parameters (1):__
* Select Strip      :&nbsp;&nbsp;&nbsp;Default [2-Strip]
  * 2-Strip
  * 3-Strip


Inputs: **3**&nbsp;&nbsp;&nbsp;[R]&nbsp;&nbsp;&nbsp;[G]&nbsp;&nbsp;&nbsp;[B]  
Outputs: **3**&nbsp;&nbsp;&nbsp;[R]&nbsp;&nbsp;&nbsp;[G]&nbsp;&nbsp;&nbsp;[B]  
&nbsp;
### ![Image091](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/091.jpg)&nbsp;&nbsp;&nbsp;XYZ2RGB
-091-&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
*Convert XYZ colorspace to RGB.*  
.  


Inputs: **3**&nbsp;&nbsp;&nbsp;[X]&nbsp;&nbsp;&nbsp;[Y]&nbsp;&nbsp;&nbsp;[Z]  
Outputs: **3**&nbsp;&nbsp;&nbsp;[red]&nbsp;&nbsp;&nbsp;[green]&nbsp;&nbsp;&nbsp;[blue]  
&nbsp;
### ![Image095](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/095.jpg)&nbsp;&nbsp;&nbsp;YUV2RGB
-095-&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
*Convert Y'UV (PAL) , YCbCr or YIQ (NTSC) Colorspace to RGB.*  
Convert RGB to YCbCr,  YUV and YIQ colorspaces. 
YCbCr - Very similar to YUV. See Wikipedia.
YUV - Is the PAL/European Standard for color television broadcasting. See Wikipedia.
YIQ - Is the NTSC Standard for color television broadcasting. I -> Blu/Red. Q -> Green/Magenta.  
&nbsp;&nbsp;&nbsp;__Parameters (1):__
* ColorSpace     :&nbsp;&nbsp;&nbsp;Default [YUV]
  * YCbCr
  * YUV
  * YIQ


Inputs: **3**&nbsp;&nbsp;&nbsp;[Y,Y,Y]&nbsp;&nbsp;&nbsp;[Cb,U,I]&nbsp;&nbsp;&nbsp;[Cr,V,Q]  
Outputs: **3**&nbsp;&nbsp;&nbsp;[red]&nbsp;&nbsp;&nbsp;[green]&nbsp;&nbsp;&nbsp;[blue]  
&nbsp;
### ![Image153](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/153.jpg)&nbsp;&nbsp;&nbsp;YXY2RGB
-153-&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
*Convert Yxy colorspace to RGB.*  
.  
&nbsp;&nbsp;&nbsp;__Parameters (1):__
* ColorSpace     :&nbsp;&nbsp;&nbsp;Default [Yxy]
  * Yxy
  * Yu'v'


Inputs: **3**&nbsp;&nbsp;&nbsp;[Y]&nbsp;&nbsp;&nbsp;[X,u]&nbsp;&nbsp;&nbsp;[Y,v]  
Outputs: **3**&nbsp;&nbsp;&nbsp;[red]&nbsp;&nbsp;&nbsp;[green]&nbsp;&nbsp;&nbsp;[blue]  
***
# BLEND
&nbsp;
### ![Image127](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/127.jpg)&nbsp;&nbsp;&nbsp;BLEND
-127-&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
*Blend - Mix the first-channel with the 2nd-channel by an amount given by 3th Input.*  
Blend 2 Values using a 3th input-parameter.  Inputs: A,B,C . Output = A*(1-C)+B*C.  
&nbsp;&nbsp;&nbsp;__Parameters (1):__
* Power(0 or 100=Linear)&nbsp;&nbsp;&nbsp;(Integer)&nbsp;&nbsp;&nbsp;- Default 100


Inputs: **3**&nbsp;&nbsp;&nbsp;[In 1]&nbsp;&nbsp;&nbsp;[In 2]&nbsp;&nbsp;&nbsp;[BLEND]  
Outputs: **1**&nbsp;&nbsp;&nbsp;[Out]  
&nbsp;
### ![Image128](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/128.jpg)&nbsp;&nbsp;&nbsp;BLEND3
-128-&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
*Blend 3 - Mix the 3-first-channels with the 2nd-3-channels by an amount given by 7th Input.*  
7 Inputs: A1,A2,A3,B1,B2,B3,C . Output1 = A1*(1-C)+B1*C , Output2 = A2*(1-C)+B2*C ,Output3 = A3*(1-C)+B3*C.  
&nbsp;&nbsp;&nbsp;__Parameters (1):__
* Power (0 or 100=Linear)&nbsp;&nbsp;&nbsp;(Integer)&nbsp;&nbsp;&nbsp;- Default 100


Inputs: **7**&nbsp;&nbsp;&nbsp;[R 1]&nbsp;&nbsp;&nbsp;[G 1]&nbsp;&nbsp;&nbsp;[B 1]&nbsp;&nbsp;&nbsp;[R 2]&nbsp;&nbsp;&nbsp;[G 2]&nbsp;&nbsp;&nbsp;[B 2]&nbsp;&nbsp;&nbsp;[BLEND]  
Outputs: **3**&nbsp;&nbsp;&nbsp;[R]&nbsp;&nbsp;&nbsp;[G]&nbsp;&nbsp;&nbsp;[B]  
&nbsp;
### ![Image119](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/119.jpg)&nbsp;&nbsp;&nbsp;CHROMAK
-119-&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
*Chromakey Blend (1st 3 inputs: Main Image, Last 3 Input: BackGround Image)  (The replacement is based on RGB-replace Hue).*  
The replacement is based on RGB-replace Hue.  
&nbsp;&nbsp;&nbsp;__Parameters (6):__
* replace RED  &nbsp;&nbsp;&nbsp;(From 0 to 255)&nbsp;&nbsp;&nbsp;- Default 0
* replace GREEN  &nbsp;&nbsp;&nbsp;(From 0 to 255)&nbsp;&nbsp;&nbsp;- Default 0
* replace BLUE  &nbsp;&nbsp;&nbsp;(From 0 to 255)&nbsp;&nbsp;&nbsp;- Default 0
* Threshold&nbsp;&nbsp;&nbsp;(From 0 to 100)&nbsp;&nbsp;&nbsp;- Default 0
* Smoothing&nbsp;&nbsp;&nbsp;(From 1 to 100)&nbsp;&nbsp;&nbsp;- Default 1
* PNG Export&nbsp;&nbsp;&nbsp;(ON/OFF)&nbsp;&nbsp;&nbsp;- Default OFF


Inputs: **6**&nbsp;&nbsp;&nbsp;[R]&nbsp;&nbsp;&nbsp;[G]&nbsp;&nbsp;&nbsp;[B]&nbsp;&nbsp;&nbsp;[R2]&nbsp;&nbsp;&nbsp;[G2]&nbsp;&nbsp;&nbsp;[B2]  
Outputs: **3**&nbsp;&nbsp;&nbsp;[R]&nbsp;&nbsp;&nbsp;[G]&nbsp;&nbsp;&nbsp;[B]  
&nbsp;
### ![Image006](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/006.jpg)&nbsp;&nbsp;&nbsp;MIX2
-006-&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
*Mix 2 channels.*  
A wide mix/Blend function. .  
&nbsp;&nbsp;&nbsp;__Parameters (4):__
* Mix Mode:&nbsp;&nbsp;&nbsp;Default [Weighted SUM]
  * Weighted SUM
  * MUL
  * ADD
  * SUB
  * Lighten
  * Darken
  * Dissolve
  * Screen(Dodge)
  * Overlay
  * Hard Light
  * Soft Light (Cairo)
  * Color Dodge
  * Color Burn
  * Linear Dodge
  * Linear Burn
  * Linear Light
  * Pin Light
  * Abs Diff.
  * Exclusion
  * SmoothMin
  * SmoothMax
  * Abs Greater
  * Abs Smaller
  * Vivid Light
* <<A    -    B>>&nbsp;&nbsp;&nbsp;(From 0 to 100)&nbsp;&nbsp;&nbsp;- Default 50
* Swap Inputs&nbsp;&nbsp;&nbsp;(ON/OFF)&nbsp;&nbsp;&nbsp;- Default OFF
* Clamp 0-1&nbsp;&nbsp;&nbsp;(ON/OFF)&nbsp;&nbsp;&nbsp;- Default OFF


Inputs: **2**&nbsp;&nbsp;&nbsp;[A]&nbsp;&nbsp;&nbsp;[B]  
Outputs: **1**&nbsp;&nbsp;&nbsp;[out]  


You can see example of this blend modes by Expanding here:

<details>
<summary> (Expand/Collapse)

**See more ...**
</summary>


![IMAGE1](https://lh3.googleusercontent.com/kbczUcCk3FY9vvrv3NjJPPcEe76jY9euUajIJsm5qOMBgpHej-_fNotywPFKbAQV7FtDX3bbEdjn7tjUo2qlvsGpCi_1qCeLdGmIR7cBqUNfhdMwB_OIM6jpVBd8qzU0yGshtVIu6HbSVZhTF81UJ6ap7VVLT1yMAmh9gp3HnVYmhb79NRfhxPQ9ys7eOOUUPghStrXJrNmrrA1RhQ4HMeQxCRedeJU2GL1bhqX7g5uCzMbPk-5Sbwq-MgYxwjZXVWYCW08qHQfdImZbAYJXmMIG1C-UUU8kur-QX2XPVONmHha5TSEoRSDtARaI_GNJItAHOUSG2irt2aUbDRSeKWojYjYp13z6BmJzMB-uf8suOF7z9N6ztCoQRtVfjslTL1XkZdA03-1A9OolSoaqLh7QtAQJTu5bC16tlG8uL2dq_5yJ79KPIeiPP2dZU_pTQ0aJ_JThZAGfPVU0vPZGiZHP_yvxQpxa-4AyFpc8w94xuZbDsyLgKstV6JIz6S41zVWXcDOEYn6EnBJrrQV7aOqw7VdVWPOWCKpTP5Gy0yxzr9sycv0sw7bwWrpzVS9WzXxSXrd9_X1u2NM5Z3NStsEVTNsro0JHOz3-WHQhVTOGVDY_jstWJpIr9JugZFNCvvmuza5vhsDoP7gsIumEDiXK8xKY5Qly09kU1-7bgj98WJYhwU42e8U=s400-no)
![IMAGE2](https://lh3.googleusercontent.com/Xv1YOXTIcFLvb_xO3C34mNBKnaMZkMOFkjduVmvFA80hqT6-KXY3iv-zVSRjFlPkBUyXuoopgekFvi36XqAPB2BhwHDVAjr263eil0ccGYqFmam5Hqp9yP9MDKmUEisfJB3cBvVzYWsAfRTBfLjIx_KyAawg3QNX1UoqJXG5ytyT3dHZoHSvT45Bml8-BNusG9Rvcg4WtJM83IMg2JrgjqCrcxn3sKrARZIgjbZZ6dHIoHmlrfFG77-tugFdbCedwcVacM5Z7K3I0KvplPVqKgaAc857ZlaeAyOBo-51H4NlV5hQVztfzz70y0CDCqMFK0Cp2SD5b1qNVbQCCGBtVpyoNePfElwmkH-VnrxE3rRPgCRL4KoGPG77MSK329Io3rQeoYUpK22rKlwb2r3xdW2mtE4X2MbHIxt4obfO1FOe98q1K7G3IG4YjZTuK2YC9VYTXT0i7e57x3Zmww2xJgJPryC8N7drqrxh4Di7Ec_tJ2TSnDwJAlz6NpgwjSmNYMFGa8DBxyD0e-nSprVateEh6Rj7Gpayz0q_AYUcHfI9mQ2lWaxjcX-__nvtyyYRhIoa-aJptULjBLT8-QsaZ9YR4E46siswWGEOawh8-eH20dDfB1bChBss8H8lARKr7Xhxp9Kzs7IWC0Lun8q5f5Ds6GWJQi6ZL4WXuPIw0pMg-QyBbTtQgwI=s400-no)
![IMAGE3](https://lh3.googleusercontent.com/ORZGVN2eP3g7kiOiFUTSP2fPgvKT28jNzcqpfP_9ZbXtbMbDcVufVT7RQa95QrwdDfcW4q_mG3f_X6jCTh3bSKrsGHsIVcDSTSZUKK94w1GExIsuqRC_2kh0BdjS-liFuG-40vI3D2KopUumkWc2CRrkpXkQA4dMW8sMEyxEh3b-e5FDJG82kQYjc33KKVe7loT9GHGrc2sSUQejd67T1dJ_rAmsdBqIATsa_ulwhQLmk8YAASo8OL3o1ThQPVesQA45J2EaaLy7GIDAcZOWxzADvxz7B28oAR1BjtGgKUTHdITX5F5J-aOLMMHsGCIO_kDoN69wE2vRMOovU2vVE3o5psLFmNm5dj0Q-iUZO5VfEAaocs19PPnjkucKA3logKX8lCNDM5OB52VTxZ0i6WAJYF_4ovJwZ3rBOvcZ9RO84KX-nExyszRqnl_gdsmCj1t79eiL1dH6Pz3j2Uu1qKkoC_rO9jNx7N3rNfQNLNJCQ3u0LPOUxLdhtcHT5YdHIJb8MZjU2LUkXyTjkzLTH4Neu6rm3hKKzqqJJdsD55AjUDPz8MknUxbrzEtkuz08NOdGEN-zPMnQt-bx0GpYCxguAIDuCtTDD3nbe8UwZnp3bLnllR8Wnalti41D8IOcOOuaCTQw_0uXLgT9JKjwmbUSBZztWigNLGfxP77LGFpbETLAjdSjyWY=s400-no)
![IMAGE4](https://lh3.googleusercontent.com/6ULpeBtRlMjNd2kJKAmG3nT1AcpDu5omL9Tf_aBpeMXScjWFeXOJ6AQiSYgoBw6svqLpDev3BdOdIqcLiR-hUjhQUC_oRkLpY875PMrxUCHqFn5zlmYTdETnA7Y7UIUbtfXaxvPzAQBm83l1QIDlbcZqwPhkzVKNatQizyTvYlNIlgxB9G3JiaprVDNV5KkY3N5nMiEGefPUA2A7kZFNtFTnps5gjt8lzZ4gp7JiBhzwLCNC09wA5xw5qkj7sSS1CxLl7Ic5xzpWXMSaYdqoV3GdGzgjEXf8xB-UF-T9CyFYolkgee4RlZ1d_r0xQQML9CNxhWnc_aLrvW46p9iEhbtdaoxMD6GEOm6OXsSz1rWPBJrqvt0zHtMdNAtDHO5rZo0dA4L6M7kYqpcL76ej5smSl1CBc_Ok2v0tdkZP25_uAh-fH81XV1iW6wn85w6P2nuNlBnRGBXpK2avNacbslkj7j3k8wzbagdtYF8blVyUTKwweig9-nPtvgj9yrf3Id8a-sXWc_BL5ALMzzqv4ucL8eMhObGKN-gHo3PXC8OjXvnqol5kXnInkYYj7UC829KP-EJPNqhUcs6-jb4Exnuv0Dw6zt9BBeQ4TDj9LTKsu1j89NTj2KkfTPAEUZVBX7T99c7HQEZe5vzYg6HE_RVmrnXBAndIHVMfZ6VzWMqZbVal-DDc7Qs=s400-no)
![IMAGE5](https://lh3.googleusercontent.com/w7ZMHOt5aZLUTSWH_F5-jjChiE5l30AdvK2dYoXcC5CohVludzK3RrBenDUjilhmZpmTpxpkGGUPj4-jUB0BFAOVAfMYSbEWZRLBo1OzwmKAeQ9zzImoJBPpeiowJS_xEpGGT7iv71YE1R_bA2PRU_AqIgNNFA_qQoDSwqCx80Vk518Vca5RjS0aFVZkMiDIHvaToEPy_Br1xhGTljMB0sKnBrlSC6IJcbsU8WguZDLNfD185Iy1E6UIgCWaxgpz4G6qsMAGjP4YZdkPkr15gf9c6tABF9Y0hNlbnUJhg-4ym3j8Xw7BphXWVNqPQyjtqVzoTHVAUzdjmo1EOrCMSqvfa5x1iuiMAasa4vWfG0Cuu58s78dwdUwgKh6yXYrPi8Obld7yxjFeBCVO-tRgGQRLgmmj6_fhYgwBJYr4tLqA3-zUSJmU1E3a3Wfweg3N73XQsazc1f3tybV0lWE1j83IZjFBZqHflXaXoRe5IVe0WVEYjnxVi7U1hxFTWabPWxsa4l6hHnlwIHPdPnZu4YzsLUyVXIij9K7t0vLKEU2HokXbbiwGF8tswpOlJHzl125o3xjDltluiv59dq34SQA5ppF0bF5x5zFEHL788rjDSk82ihI-PShRz2t9KkYNK3aVu3UsfMeR1jYkDNvRN55mySK3UDoPrg9egRjb2whflx44tE5fCqI=s400-no)
![IMAGE6](https://lh3.googleusercontent.com/qPZIUNeZ1McFZ0L-iZMscJuI4dKz-bX2DC8UNUDhOEQARVtGDjSGfJFoBl7S8Zms_6gflQt8UNqPVxy9UPZtUkAIPdMYg3RbDqIocNpbpc3iG8-h7i69F79dFL1p966urjGyhP8M3RqVca4am1EoTxIJKcoxqXCWONT1N-ZTmZ6dlDDXKCxyAdzNmwRG5p7GPvKsQStvP14snf7_x9g10ctLn3pq25cJxaweodHOLxuHi4Q0Py-2bSth0_VAauCLsRQRxYtti1QC85GUCFZkg2bSGZTDUALTOReUjTXOf1iVJ63UtK7btUU0pKzsoyiJ1W8id7lEyUzpJb9IgbiDBNTUg8qCyrKI1xLexf4P_m2x1rKc1j9yIZko8fqcmwSOtBhMC61EFv3S95lLvXjQiSJoZ6MXo9eN5BZt96aE5SfLi2gd_StHU22BYYSk9yX2W8umQTe1ZO-HnEc42UbJxKggetW5Ij3fA4AiLQxhDFvV-CnjTvOi2c2EcsNeD0LEB37nkslT9oiurTqzWbiHlP6i3XTiJCL_qT5C-bLbVT0POJyMQgENYIGnS46FYaff4r3wt4RO-kIOu7p77ENz2L79yv2TselFuv1uhLdfyJiwbvk8UjV8nv_t-ZFLd7p-SgAbCG7SyyRnI4dofS0yZR4957Mrz-c2crN6hasj0fG0cetKlqjvn60=s400-no)
![IMAGE7](https://lh3.googleusercontent.com/oiJa7D-8J379KMwB3SbhPbjEgXor1qgzE0NHlRxkbPbObNK3TTY5zJa8VN5xMXd-anYH_OgXmsGbTJS5FSNTsWLZKlghxmTs_Jxyh439BCYDhhegvz-lQzdTFadCL3NQSNOkQ6A3scjjsF14b_Jhk6b5Rsje1vW1WvqVL0Bl2ErwQeR8ft5KSHph01V_cRNGaYSXVwLPyOVjxIEqP2s-lPooFu1EEU4qGx24m5uJxACh3vfWbdlf45v3zQlPcDJVOG4cIqbzahN-uSKAULGJ-d7deDmSoMDR9_zYebmxqjQVZ4l3FPGY4O3tW349AMnAvoXmHy6DSjy9DbHbv41y2EKf9mqjg4otgATM4cRCAQKC43W-xC2-h-y6hoZhEQEF-1M3UmqqW7ed0dhon6HWDzgJbSOg4FOUhELK6IwzHgaZ9xnBfsA2VKLYISpWVZLSk20fW9JSV_Z-fAPQr9-hDzihxw6TlHEK-a0KBY3LQaF7EZKuwTaJ0ETEhvJs7DEpnv3iZU_G4cXAmP6meZVj_bv02RY7qNCFdN7s2yjaO8Nh1iojdcy9DSjRAvuCs1y91oeiDzfAwAXRH3m_bJuaJzJKWWUUIIIcfmtUA-22ptDqmIFbdNFKPuLaw2bkyCkRitZCcSMxOGrSFLAyvwYjviTOevqTXu2ebUXEC9C7p7VR2CDiS8UEav8=s400-no)
![IMAGE8](https://lh3.googleusercontent.com/wPfrvekaGk0IKYV-KM2rKLhl6OqeMSpN0eUOlBoaBo_xGheSAWHTmZbI52Ez1pmTle-imjD3Dk7W0XhMYyOdjjsbuhLGVWSujXUTdhA4zFt0Siea7fatp9gyp8pxVWFkiTH1iU5fSQL2FrOZ3dOwY2jvL8JIexi9kMe-79Mlr49RZepwZSoyPBIs37Y6Phy8gjOJricNI82g3wWLRix3oWmu1mU404wDH9c5j_-CxjiJN-NDR0HZ0LqtGjiHqxpikwaTYD4LiVDskvDl8wAcm-hydXObPjoFapLCy05NfLGemrptND7UGulya6a6N9XhzNcXaYGDd3GugySxtCco3CRsnj6igLtSCfzUCzF6_V0lcgZKd0ffUDHx6NXhmFS9k0jySQZud-58wjs3V7j0GBMVBTWbFpxLqKItv69BNb5Sv1ViOU45EcEcfwL2q-uuIm2APMUCcR5iY-qwPZ2Aocy_zHLnRHLaJW8cJCtYsp7_ZUfXJtOiJFYiQ9M83hmkScoIkdsoMkKuvomTtxoPR-DwjS-rTvnKYhCn7PWpV9ipuwqYuZkBVrCv79QmKPmMO5_7GgmODvINWFuC2XxYHOWv2FVRo_g106oU5bZytxXPRwjZvuGYbi817REdp712XP3eORZjwmtmDVPiXEnPPKNimfxBvsLK8BuB3WfA39Ig3GWzGinLdAU=s400-no)
![IMAGE9](https://lh3.googleusercontent.com/wE8Z4fV3GWTJ1BXgaEXkN0Fzi8TTFOWBZsVMBASYzHLxPwRur4TNOe6eL0v2KgHoxvXosdCxzsert7ARkrtv5TKQlXnN8l2cHTqjnjN188ubItpCIEIsz20hlVPDzhjY-k5jMdQJeNLVJzgc0xkRzQLQmr6JwkZ3xqs6JbMFPEQ0utOBqm47pKuFocv2tXxWiAqjJOgE2MJ42-QYNo9HZtkfagk-kc4Vs0xEV5CqaPGgk4sdECxngwf3unbD4wgcuROEnP0ehDFmcrgZPSKw6ctCgHNfhs6VzABk07QOzNVhCjNaHrc0X6su5JQvEoEQs9yurLcZOB2rVS-RvXAtsTV5kcNTuNcMCu7duKFRuae8F2mEhQkttaqYpBAf18QBheeOJ-wfFUsf7EyCpH-R_1T1IrTbV-m2zfSth8Pvw8YoDDSzXAD4KVkmBIODMqfKz7lty4LnHrYzlx6BAoNt6X61atAkiiGLupTZa6u4B7SA8I1N9aMghk7rtwjyuFNbB_dfSJFDypXmErq9erFstUnXcwNjoL5wbNXkau-HE4RrUzRUDzQCs58qsG083YFlR_TRWnwVJRa0cr4SevwvMN3PaLVzgrofuGIOMiOu-TQc-RF3Ux-9z_9SWpjBd2yOfxgKNjlBSR4CkDaxHMY5MZsARiikfdvaQP73uIC3RaeFQny6jgt3kDk=s400-no)
![IMAGE10](https://lh3.googleusercontent.com/QjEW1DQmhXoS9k9rlkr_Sj3ERdvZzPfgTRnZboJuTwW7D2s9KqH5hLkrSO39eP4e09QKoG9qPqaY-zWcNL_Mj9KpgYpGWeFpwHWWzp__uIA7QZqNZ4iQuW5vS2rmpHlJA2mTNlcWTzsaESDRH7AKnlx-uBd5ZTXMyZd6iv02JlMBt2NEIRj8nvZw6DPj46myMxAv1IKdXn6dhmvUdiAe-HnanO1weODEp-wbuc1IRre4OqQA6NcP0nNcxrQCD5wMjeZEEtippNO9yMn2V_oSWcHL2i3svDXE8kokEMGl81_79x-UuVbpQ_Te-S-gpqy2ghNasB9X45gp8qaqGDgUtoZcLWeRTI84F1G6dTJS9jYOC9evXBqzfYgkua15Bw3ZUG9JhfWMr8mq5oerZJ31SbUJqYAAdXvM-pViLWmAy_7DnwN4-LxXknqRhVvDXmCeoOJAE9D8Nz-tiWg_NUzY4l69y6CLVluwvsFuo_3HV7pZ0JrScOcp0pzNoGBxI8ZW3-gvLQFve-fHQrxs53T6aJZP_oVfQi8a5dXvAnmDcSv_2xs-nFYlHilu-6mpwou2sBixggt8TRDxQzlwGts2JlWfL5EvQCmyipCxqheqiPF_oe8Q7qSksiJ1HOhMjNz57rk_2WPjqDQofwcXYimH1QISV-Gt0I48qe9O_uHH9jprzB7gmhhMkqg=s400-no)
![IMAGE11](https://lh3.googleusercontent.com/CsUHra7MZdfbIgDXjY-mCBdplzbFui-GvVOBZkXOIhKp1g-KZ-Zr2ojIXzhCnr7JqJdxdHR9VrY3hmuGcwIbMCXARwdgwmlzvjWK8_ovtcIfgyfS9oRNAirdehhdK2h-HM02i0a_yAMN2jHwbts83ESR_Xj9XDU9DuD-zMkd0rk76gxTvuLAyAaLoeOl1X-fy6ycb8VgLSJLxM8f4-QAlrD6oYDecVgY2BwFgKfq-N8siEW_NpU39hR57vu92rallaulXWqnRYa52ToF6SGa6MM3tbwQ4NzkbY3BgPwzS3hhDfSOaMccDLzr2dgwQ1W1ke7ExcMCjT7m5Rl9WU22he3eOiV5LfDYcpqm7F1ShniDXdTjVBPdwjZU-Iegg1XwB209x-mvsao6RZzPIkqMgv8-YYZDUSaE1H1MbVDSxXHctLvn6gTv5vIS33OXiNMr96wsPuj8j1iVmWtxLDLl9YDymZleDO2PZlCFA_h7IIEbP_ys9JeBCRr2DAV6-M3A13I_Cml__4TEdFBEWraKYv1g6g-0-_xkiSQcRNcV_sTMu0mvICOZdB2-qcPEsX0UyzPiWU9-NNtH9msKjxHvjhONtakQIcLfEMxtMpNYM4AsOHSLTTZ0emVrwv7LHHJLeRBq090WNQtmMq1HLExg_lGmP_0oTDuZCM7rsx9hF8CrTTWLMXQ1nZI=s400-no)
![IMAGE12](https://lh3.googleusercontent.com/rTRJZqXt0pIB9GSYGfWQuxkQbPdUVJApC1EKwON635cpVCass3moH6BvuHo1w5PH7zm_2D7Sx3ijRTQhNuvcppp4rV4qhAJAZnGvm662qQP6D_HtC4uCnlfmY7CP-tt0dg1e8W4xlBPVQkqv7dIq6UlK3f8arArj5QUS50lreBl9EnwmyONdqzVAjTLKOqXRYelQE1uLvkoA516UnStjco2c68Xlbr_VUt36Z-U88yIJrs1zq5_6zCkEma-f0GLnZKN6X6C7oV5QJgQwy_twru58NWGs0K6U5E31KNc59dbtu_BP7Rcqy1L3npsWWET4GnE8cb40_ZU_J5xsN7-Jk6jgRCzryIJ86VYZqvprY7g7DHTyCcLWbcBH0TVGnNFZvElKzy7l2_582HrxojzrQkIDyPZLWbVbc7KhxHQDEOB9XOCy4nq2mHHYtXKBSqC_ZARZyNYA5th7RIcIamA2fjbfGpJ4BSvpw30x4JyLiok1bIutzsGaVB0WLr927R39FAB8tIWdn6Qwjti277fiJtGu19fsxn4mpHqeVneVmWiE-bqwvZrvx71nMJkZuNsHv4JX3HJqUh56U9J-z_6PAgPupEHQ1hwM-SD_2jq_YFG9BPaTrMHaLwkwmJjMS7MkaEH3o_-Ohadbf4UKxidDpNGW89vs9npf9XwcEVUcmYxu-DXCaRll7gA=s400-no)
![IMAGE13](https://lh3.googleusercontent.com/3DMf514u-5BEC6qkLbwg-YLifttdgLe_zsiN9TkuCylmcs94qpGoJh3y0pabDztDDsFr07kDeYfKvZ0ME_Z-Pb4PTtOqBhIl3fIazHk5CHZXAIpliBkZtG7Uy2PxcuzEA9Tbx1HDhNkn2r7bERgNsEgdFOjMKM9AyDIGiQLPZxhmq6hxhoiLw3SixuFFVp30Sv6vBiJ3CBrGhbj3C_hmhzHlVEFQrb7GYJoMjgt3Wy8CoGw4FVBpibV1xJMu1hjJ-sA6-VPDbr50IaRwqFTwxxsRIg4aYZ5VDoueeHVNHWiZ79Hovsy9STzKOZ1qJadBB7vvkpsZcSR935BDOBI_TMFY2TKU-7EmahSCS2kOeBknv8HRjY36oqdvsGXXmhSj6Udso4wNZ5c-stm9NlEgdc_R_Gbt6i-iV-PxZC7klOVulSPnIxoU3Du-3t_c6s7HNc82jOWEgNfExU2_EXv_P4zkzq9K0EkN5wMVBkcmL05CuVurxG5MeAltqmAaWPtPL_9Zy_P35huQXlTveYaQUoJVZ3Ome0q24sr8icHm0LgFDI3Y1BrFuDz3aYnwCnSH3ElvV2hevAzy81hEFG0tM9uBqzqH6-UdZMnm3t_E1toxlVRj2RvOZ34PsjdVt_XQWSGKRDUhQx0QkvDFPLpII3HQqjmfcoqtr3SgDxpOZ_rIYGYw-Uo0JyY=s400-no)
![IMAGE14](https://lh3.googleusercontent.com/N1f9KG-HuQ95nRz5YwevTQBvmaPoild6Yc8AZgHSMObArRyqts-61WGlhXIUQSJlswHNb-2-fKZRUgmmUW_iu4B8aUW3_vpddo8t8wykP6q6FPz1gMVFG71RpowdpndENI06VEEOpCQ7oEgUNCIOfRXYfxUCyo-a5eYbH3injl4N99IaRygvBAokGW0p9zVAjyT6sXaZ3-HdQNR6PND05fsTWepCsQYhlXtu_8n66t2HF58HE5I8_ehir2GxZmG9xsu5Z4gsojDUnHoqrD42RjzyUCahufFDGsHKFVIg1ejduPs1l3w8MS8lScYa12ve3Fg2XmOvyZMM2QCz8ze6dpuN6JWUYWatHQz9QJYbwwfUYGqKg1RFII6ZtlNY6ouyNwYFL5ysd6bDRecm-WgzNYLv2lbIBdXKmjnYO7Q78iHSSQ6AVlzazKynsJxSJmINw69y7RIEI9hVgc8TklytPsKEyAKN0nwFUisCkUR3Wpx9qh4jmvTFySYUU6I9tl7-zcySie9T8dSziD2Vx__BtOmq2C6kxedlDSB9eb8yXWWLDaYWa7hZxEFpGmKK5RR2g-6D557gTc2_fFbxKMvHcTHH9MFdoA42wfVQ8SbSKAkWluirSSgzBfYpxeixMSbWAZd3VOLATv7OdnLMrFXvUhnJzbSzHDTgvOKF9RMcqfC58JLSSzBAIXA=s400-no)
![IMAGE15](https://lh3.googleusercontent.com/k5Up-_3itntD6tIcu5TpRnBkBxwAbuiRzb0054vxZMdl00pXBmLdpo5Hg0s34n8bxd3AlYLrgvOGdWrHdX8H_wCJ2A6gSXc9Bzi0SbMDSWTg2hnOy8h4x2_3cobsASrSE1F0xIbg15bX2tkmgTEWkDf3qIgm6uaN26Ieza3-AAkxcSOjofK7riKcOJh5UaRz3dlDyN_ZBC77qlnhblucWa2yvIO7Of85B5kRdq94geSOzYOO6Anqez8_H4PH5A5qO4ozqUf6O4giZuzkPtt2zJZIsKJeF8UMlRFAGchwS1EPWPoN7hRMUejLAvq35d3-FTqTgvq-J4rr_hZLCYQ76mzVPoAUlw90HD8NnzLWUUOtyFq6uTOgjj91Kx5VmtBAJ7EOUZw4ETNsZX9-yql5Lq6MmPm6UsJTrDvD91KR50jieMVYqNZ45MYwk0loqTkWvJ0vhGHPdmS67R6efcqAERjAJ4r6mDJhOsxatNfzr4ChqaANmzFt_rBaCcEi6-vaHyBNXvSLZnbiqrSlz4O9vv4qWjSS472_S0-uviY3fqEE46kRJlA_GmWq29uwzElUzXqckr0BNRr6MELNrWgADpFraSeG-kAMMpDIrXcdv0VN7WbopmCc9Sk_NyY6eaYKfkr76hlH8Idqw-ygovSrtpxReegXpThisC_ywsyGCktwOI-bQZPf30g=s400-no)
![IMAGE16](https://lh3.googleusercontent.com/AcAeCScvz9kexeBucfhBgJEyJT9tsCyMDoSDUqEGYySp-7PB-3BZMdXJ7qr1QS8aGyVjhSD03vQAXMQX4L7u2AMFhTNrlCAll9GRiXUrS4stL_8p1p-x3fG-XUCyGxiKZlX2eeaKqeNlNEaXYP0wsffDaL5aSJL0jygoswsyNRiVxQFntPaPLDDOUFW0NZJ1cI_v5mpugolDsym4aajUh0eypafbNLDIYJQX-4kelNKnRydRTiFYXOXWyndkPC3DxeGSB7duZ6OACrbj9sy4a_87KO9_9Lno8rdAs2RAT5jsuWmwzHKHSryVc_h21Rr-HbxFMHERPjI2dE_5JzUSVgpgGGGgziahEuI0ZAKzlph9vlqF7E9ZGhhNJSLkvtptJgGN_K2hogMHXLJDeBZEnNB93FyWqbGmoM8rRMMzcsOmajV5DWGjBd_8OaohnBs-EwfkH9YweiD2CaPhHAGPFo_YZNbjJOWZ4Ul9zN-2uFcv4_9oTwNQOI9cQzhVu22uasV1ExagTD550hRHe264f1zO8FNL2jWQYW54kA26cuQwApTayDMPEiI8gli1IL6l_V0y3zzCn_cgzkWXgzJP7qjy77tSu1QB8EbQ1H1XUuN8J2ZmDutOSKjHVf4yQ0ifqa9EpswlehDARdB4kw6wLusZVwCdn8YtJfWjxvTn3VWoaK9lXayqbsM=s400-no)
![IMAGE17](https://lh3.googleusercontent.com/JqFiUcfooMAF6azwd8zRIrTCdB61QQpC6VWWGs3OV_moQtPKvSJK13qaFK5kWRGTGC0FhD_xKEGFLyMKwuS3eHWZdsgjxSJY-3WEkCJ3XNuIK0jRq8oFXxBIRFmU18lQvIdJWmo2HsIhQ1OD5rpb4qpGau1GARWt2dKjgpSJ9kYkrlZG_10d-65VZUxx6rhhb1XEkNCW-8b14hqODJpm-c9-Jj4vKNfmQcBghonPM1KDwMl_DPdch2LvrNHuQYHIWGm3TfJAq8Rqq6JGK3p9dxzAksKmXnqMUOTLCznDgLjLZh2DPKs05VWY0-FawD1N6ydIuafZmyXmIJuDibFL0AcmsYc5wh8ZdyWT7WYpYswGUv43CpMuaJvWy9qhIzbPXXNDai4WySwXF_BH4OUcqr4QXA4XYxl0Xgv0D6pDaNjGaWyDRqMocqbHiyjqJomR1sm3hfMCUrHyElUDOTCtUUvRKp9TMsgXpj_rZhKHfJt2slkVvI9IOwQjBViREbc3f14-F5GXTOOqH5nE5kvxX22_SdNTAJryMbBck5r5V2EBavFW0EumpDuOgT48pVY80XVvey_RpRkRprSbORQoPg-VbZhIqKLdYYGc7W8wWC-tn0cZ7bre-cMnZha2jeB8WB7vXOH8EqTn4OR08jsmT6hXm5HNyMUeUP8GLgID6mVWJdY_nIRg_pA=s400-no)
![IMAGE18](https://lh3.googleusercontent.com/Q35VNhjWnZUfMsT-PwB5n8HuECVzAMIW540Wb-DnmBL7DxPQPJwiAiMumrbwZScabOSOg5dkywDSziHhjMKiqHbjezilVvH28qPtVYimAwJ1ZvNFQWDo7J3ufl7ZD58OvPRoEOrF1JOMiPRxD72NQuVvg6yx3-0RzCVqnM8aNSQwVFAmufBF2QpUlCS7AadZJ6WxwFRNzZjAbLWkBxgoTZah1dpKXd9J-mSOJnflB-yAzvArKW4-_bLD4-awuYWrjmjKOHzJweOUUavVr2vKp5k5gSTpoPGcFtWIgcYeA9ejk1hSHKxiynYjEzruZt0Pwy8GgXQjW4nof8yqT3-V9hvwgBAj4NUq2GXMKx95ssGm2jPdwFcnGOIjImKWufi2CC_kds8JjortCmpQCigtyOuMSN8E1WtA-OSDMcdmvgQxnbs4aBX02HBcN6a1tDb7qqC_d6y8aOA9VUx5GqFeD3tn8b31yqk43EU_5irHjW0aCHiVkkLQ4-6SJblp_AIOJphoCup7TEdIdtkaTdEBua1DJBt7mi7mD9CryTtjKtpNjL2SLuXGAVKSneTWkiIEecmRnCbM6G_kBp66xr7iCtND7g-y8DYshlNVq2z_nu6CFhIf0enU9Clb3dL8aOTYqs3xT5AbOxGaiFHYTqKe_oVf_dpQmQfMGpx2jE6mwmtJ3KxhKt-9Y5s=s400-no)
![IMAGE19](https://lh3.googleusercontent.com/_fF2i9jQ589c0_hlnUCAGgM3XmTPZlZYhKU9dkFZrP16huOc0Xx2JIOLPZAIJYp0t9BxwFLRE3fSl3pBU2zX3per_QSSZy47Ta7Bdlh0CEIipPMUGeRPnn_YnJWq9TH-wOHseVm4zED4npzp-gswT7Vl6kTaucab-SPGgsCAifrTeVgIR1v_FVm6k25pZwIbmTAZ_mC8f7p3SfDAALSXE91g9oXhw7plfHdm7lkukYf_VH48AgYXoWPODouYDbNuUa3uPa_Zi8UCCpXUSDp2FP1D0M9019mT-iSZwxrhMX2BVdNMq00vn9MObJV1Nh1NjLVdIKXXb0_yLnT_QfCsYPH_XxKFKADCzgEoESW5nzrqF_Xwpc083KnpTXDf16tMwGoHOQxeaY2oBakwFafNQjuqzskYVmHvKxH5LxLLqlqRzzv-XDYjvHmk0IOH9Xs0qEu7O8TC-fkMNliAhCiiqIj4h2NVmDs5IhJKeSpFvFscEyg4slXicxZGT5rGRkVXYsQ4QrJkP1-a1LYdqtEm4-EhGBNrNwAmZ8D2t3N9yDn3k4T91uqCUuhcAWuNicgLwo3d1GJOhS7hCGhnDpYfqz0qpQDF7Ta4NuMk-u4MmRDoy7ZU3SUyDsLfWq3YagHglFZfUjeYKfx9gvkijEF7eki5Ow02wPSKyVjAY3RNdxqYnMfG7e1L5HU=s400-no)
![IMAGE20](https://lh3.googleusercontent.com/jKsUglYAu9-IcQDtB0AshiNpYD1X4zF7n2NDJHP5uJ18eAsPntrsVHDNeQU90lfy0Tk2CdQk5YHkhipynVfOY-a1X_2y0b_TqJNK6wamsWZfDDMp2TFcRzE3-sXzHs-Dg2c2io0SyYWVj9L9drVjUoMrmm7w6hSWpHXRHpe3D7t38zxhYBrwHvfbgywvfEEBW0L5My9uB7tDfQvqF857L3cDYcNSFIl35XnIZN1YiIIqcV_wRhSCyLZYNq9kf0DSsMc6EhhiOCXfmC1ECytdkP3AS-Z8GY9Jo8ym8KVgMtF2VaTKuNGGBBx_52bR_eYga_pM-G4A5juXXmN5cLU6D4jFihOecFg5Hf8iHB1hCAGFR0mqcK2tElmGZU1NkBSfXyjCSyJECUttZtKYyL6orFJX-zmQOkX_Xf5NEsPELN27ANUuQNYq5x4ccOZ38j7YK-M8uimwSJOBFzGhfMFGd2afFip0YLkm7xltCktn_nWbjApEYW97zxxAZEcUUFU1H7qUWk5bwccpZgsImwcxz1DJju9HmVWUjzY6zkpLhJjLGJB7UoyxrBGPM-AOb4NrdxKlaNiknM9kynLG1TpLjL6txMadocpxXY1kxaija6WHS-BpEWXQgmw1yXzFnLJGnDzlDjuqPM49lGZu4qqdMA5iqryydNGOVeZt7qXWFYirQQ_RHPjy8RQ=s400-no)

</details>

  
&nbsp;
### ![Image218](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/218.jpg)&nbsp;&nbsp;&nbsp;MIX2W
-218-&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
*Mix 2 inputs (1-2) by 2 weights (3-4).*  
.  
&nbsp;&nbsp;&nbsp;__Parameters (1):__
* Weights mode      :&nbsp;&nbsp;&nbsp;Default [Standard]
  * Standard
  * Exp(Wi)-1
  * Wi^2
  * Wi^0.5


Inputs: **4**&nbsp;&nbsp;&nbsp;[i 1 ]&nbsp;&nbsp;&nbsp;[i 2 ]&nbsp;&nbsp;&nbsp;[w 1 ]&nbsp;&nbsp;&nbsp;[w 2 ]  
Outputs: **1**&nbsp;&nbsp;&nbsp;[Out]  
&nbsp;
### ![Image125](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/125.jpg)&nbsp;&nbsp;&nbsp;MIX2X3
-125-&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
*Mix 6 channels 2 by 2 same way as MIX2 (First 3 Inputs as RGB-1 and 2nd 3 Inputs as RGB-2).*  
A wide mix/Blend function. .  
&nbsp;&nbsp;&nbsp;__Parameters (4):__
* Mix Mode:&nbsp;&nbsp;&nbsp;Default [Weighted SUM]
  * Weighted SUM
  * MUL
  * ADD
  * SUB
  * Lighten
  * Darken
  * Dissolve
  * Screen(Dodge)
  * Overlay
  * Hard Light
  * Soft Light (Cairo)
  * Color Dodge
  * Color Burn
  * Linear Dodge
  * Linear Burn
  * Linear Light
  * Pin Light
  * Abs Diff.
  * Exclusion
  * SmoothMin
  * SmoothMax
  * Abs Greater
  * Abs Smaller
  * Vivid Light
* <<A    -    B>>&nbsp;&nbsp;&nbsp;(From 0 to 100)&nbsp;&nbsp;&nbsp;- Default 50
* Swap Inputs&nbsp;&nbsp;&nbsp;(ON/OFF)&nbsp;&nbsp;&nbsp;- Default OFF
* Clamp 0-1&nbsp;&nbsp;&nbsp;(ON/OFF)&nbsp;&nbsp;&nbsp;- Default OFF


Inputs: **6**&nbsp;&nbsp;&nbsp;[R1]&nbsp;&nbsp;&nbsp;[G1]&nbsp;&nbsp;&nbsp;[B1]&nbsp;&nbsp;&nbsp;[R2]&nbsp;&nbsp;&nbsp;[G2]&nbsp;&nbsp;&nbsp;[B2]  
Outputs: **3**&nbsp;&nbsp;&nbsp;[out1]&nbsp;&nbsp;&nbsp;[out2]&nbsp;&nbsp;&nbsp;[out3]  


For a detailed view of these blend modes look at [MIX2](#MIX2)  (They are the sames)
  
&nbsp;
### ![Image007](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/007.jpg)&nbsp;&nbsp;&nbsp;MIX3
-007-&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
*Mix 3 channels.*  
Mix 3 Channels by Weighted sum and several different ways.  
&nbsp;&nbsp;&nbsp;__Parameters (4):__
* Mix Mode:&nbsp;&nbsp;&nbsp;Default [Weighted SUM]
  * Weighted SUM
  * SUM
  * MIN
  * MAX
  * Gray Desat.
  * Gray BT.601
  * GrayBT.709=sRGB
  * Gray BT.2020
  * Abs Greater
  * Abs Smaller
  * Gray HSP
  * Gray PS like
* A&nbsp;&nbsp;&nbsp;(From 0 to 100)&nbsp;&nbsp;&nbsp;- Default 50
* B&nbsp;&nbsp;&nbsp;(From 0 to 100)&nbsp;&nbsp;&nbsp;- Default 50
* C&nbsp;&nbsp;&nbsp;(From 0 to 100)&nbsp;&nbsp;&nbsp;- Default 50


Inputs: **3**&nbsp;&nbsp;&nbsp;[A]&nbsp;&nbsp;&nbsp;[B]&nbsp;&nbsp;&nbsp;[C]  
Outputs: **1**&nbsp;&nbsp;&nbsp;[Out]  
&nbsp;
### ![Image205](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/205.jpg)&nbsp;&nbsp;&nbsp;MIX3W
-205-&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
*Mix 3 inputs (1-2-3) by 3 weights (4-5-6).*  
.  
&nbsp;&nbsp;&nbsp;__Parameters (1):__
* Weights mode      :&nbsp;&nbsp;&nbsp;Default [Standard]
  * Standard
  * Exp(Wi)-1
  * Wi^2
  * Wi^0.5


Inputs: **6**&nbsp;&nbsp;&nbsp;[i 1 ]&nbsp;&nbsp;&nbsp;[i 2 ]&nbsp;&nbsp;&nbsp;[i 3 ]&nbsp;&nbsp;&nbsp;[w 1 ]&nbsp;&nbsp;&nbsp;[w 2 ]&nbsp;&nbsp;&nbsp;[w 3 ]  
Outputs: **1**&nbsp;&nbsp;&nbsp;[Out]  
***
# RESIZE
&nbsp;
### ![Image194](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/194.jpg)&nbsp;&nbsp;&nbsp;CAIR
-194-&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
*Content Aware Image Resize.  Seam Carving algorithm (Experimental).*  
Seam Carving https://en.wikipedia.org/wiki/Seam_carving.  
&nbsp;&nbsp;&nbsp;__Parameters (1):__
* Horizontal %&nbsp;&nbsp;&nbsp;(From 50 to 99)&nbsp;&nbsp;&nbsp;- Default 80


Inputs: **3**&nbsp;&nbsp;&nbsp;[R]&nbsp;&nbsp;&nbsp;[G]&nbsp;&nbsp;&nbsp;[B]  
Outputs: **3**&nbsp;&nbsp;&nbsp;[R]&nbsp;&nbsp;&nbsp;[G]&nbsp;&nbsp;&nbsp;[B]  
&nbsp;
### ![Image195](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/195.jpg)&nbsp;&nbsp;&nbsp;CROP
-195-&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
*Crop Image (Use Carefully, watch out 2D connections sizes).*  
Use carefully, remember that the 2D size of connections must the same for Input/Output of Modules.  
&nbsp;&nbsp;&nbsp;__Parameters (5):__
* Choose Unit: ThousandthPart or Pixels unit      :&nbsp;&nbsp;&nbsp;Default [ThousandthPart]
  * ThousandthPart
  * Pixels
* TOP&nbsp;&nbsp;&nbsp;(Integer)&nbsp;&nbsp;&nbsp;- Default 0
* BOTTOM&nbsp;&nbsp;&nbsp;(Integer)&nbsp;&nbsp;&nbsp;- Default 0
* LEFT&nbsp;&nbsp;&nbsp;(Integer)&nbsp;&nbsp;&nbsp;- Default 0
* RIGHT&nbsp;&nbsp;&nbsp;(Integer)&nbsp;&nbsp;&nbsp;- Default 0


Inputs: **3**&nbsp;&nbsp;&nbsp;[R]&nbsp;&nbsp;&nbsp;[G]&nbsp;&nbsp;&nbsp;[B]  
Outputs: **3**&nbsp;&nbsp;&nbsp;[R]&nbsp;&nbsp;&nbsp;[G]&nbsp;&nbsp;&nbsp;[B]  
&nbsp;
### ![Image180](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/180.jpg)&nbsp;&nbsp;&nbsp;EXTENT
-180-&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
*Extent Canvas.*  
.  
&nbsp;&nbsp;&nbsp;__Parameters (5):__
* Choose Unit: ThousandthPart or Pixels unit      :&nbsp;&nbsp;&nbsp;Default [ThousandthPart]
  * ThousandthPart
  * Pixels
* TOP   &nbsp;&nbsp;&nbsp;(Integer)&nbsp;&nbsp;&nbsp;- Default 0
* BOTTOM   &nbsp;&nbsp;&nbsp;(Integer)&nbsp;&nbsp;&nbsp;- Default 0
* LEFT   &nbsp;&nbsp;&nbsp;(Integer)&nbsp;&nbsp;&nbsp;- Default 0
* RIGHT   &nbsp;&nbsp;&nbsp;(Integer)&nbsp;&nbsp;&nbsp;- Default 0


Inputs: **1**&nbsp;&nbsp;&nbsp;[In]  
Outputs: **1**&nbsp;&nbsp;&nbsp;[Out]  
&nbsp;
### ![Image179](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/179.jpg)&nbsp;&nbsp;&nbsp;EXTENT3
-179-&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
*Enlarge Canvas.*  
.  
&nbsp;&nbsp;&nbsp;__Parameters (5):__
* Choose Unit: ThousandthPart or Pixels unit      :&nbsp;&nbsp;&nbsp;Default [ThousandthPart]
  * ThousandthPart
  * Pixels
* TOP   &nbsp;&nbsp;&nbsp;(Integer)&nbsp;&nbsp;&nbsp;- Default 0
* BOTTOM   &nbsp;&nbsp;&nbsp;(Integer)&nbsp;&nbsp;&nbsp;- Default 0
* LEFT   &nbsp;&nbsp;&nbsp;(Integer)&nbsp;&nbsp;&nbsp;- Default 0
* RIGHT   &nbsp;&nbsp;&nbsp;(Integer)&nbsp;&nbsp;&nbsp;- Default 0


Inputs: **3**&nbsp;&nbsp;&nbsp;[R]&nbsp;&nbsp;&nbsp;[G]&nbsp;&nbsp;&nbsp;[B]  
Outputs: **3**&nbsp;&nbsp;&nbsp;[R]&nbsp;&nbsp;&nbsp;[G]&nbsp;&nbsp;&nbsp;[B]  
&nbsp;
### ![Image181](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/181.jpg)&nbsp;&nbsp;&nbsp;EXTENT4
-181-&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
*Enlarge Canvas.*  
.  
&nbsp;&nbsp;&nbsp;__Parameters (5):__
* Choose Unit: ThousandthPart or Pixels unit      :&nbsp;&nbsp;&nbsp;Default [ThousandthPart]
  * ThousandthPart
  * Pixels
* TOP   &nbsp;&nbsp;&nbsp;(Integer)&nbsp;&nbsp;&nbsp;- Default 0
* BOTTOM   &nbsp;&nbsp;&nbsp;(Integer)&nbsp;&nbsp;&nbsp;- Default 0
* LEFT   &nbsp;&nbsp;&nbsp;(Integer)&nbsp;&nbsp;&nbsp;- Default 0
* RIGHT   &nbsp;&nbsp;&nbsp;(Integer)&nbsp;&nbsp;&nbsp;- Default 0


Inputs: **4**&nbsp;&nbsp;&nbsp;[R]&nbsp;&nbsp;&nbsp;[G]&nbsp;&nbsp;&nbsp;[B]&nbsp;&nbsp;&nbsp;[A]  
Outputs: **4**&nbsp;&nbsp;&nbsp;[R]&nbsp;&nbsp;&nbsp;[G]&nbsp;&nbsp;&nbsp;[B]&nbsp;&nbsp;&nbsp;[a]  
&nbsp;
### ![Image054](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/054.jpg)&nbsp;&nbsp;&nbsp;SIZE2X
-054-&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
*Resize Width and Height by 2X.*  
Doubles width and height.  
&nbsp;&nbsp;&nbsp;__Parameters (1):__
* Kernel Mode    :&nbsp;&nbsp;&nbsp;Default [Light Blur (1) ]
  * Light Blur (1) 
  * No Blur (0.2) 
  * More Blur (1.5)
  * Cairo


Inputs: **1**&nbsp;&nbsp;&nbsp;[In]  
Outputs: **1**&nbsp;&nbsp;&nbsp;[Out]  
&nbsp;
### ![Image055](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/055.jpg)&nbsp;&nbsp;&nbsp;SIZEHALF
-055-&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
*Resize Width and Height by Half.*  
Halfs width and height.  
&nbsp;&nbsp;&nbsp;__Parameters (1):__
* Kernel Mode    :&nbsp;&nbsp;&nbsp;Default [Light Blur (1) ]
  * Light Blur (1) 
  * No Blur (0.2) 
  * More Blur (1.5)
  * Cairo


Inputs: **1**&nbsp;&nbsp;&nbsp;[In]  
Outputs: **1**&nbsp;&nbsp;&nbsp;[Out]  
***
# THRESHOLD
&nbsp;
### ![Image163](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/163.jpg)&nbsp;&nbsp;&nbsp;LOCALOTSU
-163-&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
*Experimental Local Nobuyuki Otsu Multi-level Thresholding (Faster with Bigger Radius since Thresholds are interpolated).*  
 .  
&nbsp;&nbsp;&nbsp;__Parameters (2):__
* N of Levels      :&nbsp;&nbsp;&nbsp;Default [2 Levels]
  * 2 Levels
  * 3 Levels
  * 4 L. SLOW!
  * 5 L. Very SLOW!
* Radius (Min=6) &nbsp;&nbsp;&nbsp;(Integer)&nbsp;&nbsp;&nbsp;- Default 6


Inputs: **1**&nbsp;&nbsp;&nbsp;[in]  
Outputs: **1**&nbsp;&nbsp;&nbsp;[out]  
&nbsp;
### ![Image162](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/162.jpg)&nbsp;&nbsp;&nbsp;LOCALTHR
-162-&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
*Local Threshold (Imocha Singh).*  
.  
&nbsp;&nbsp;&nbsp;__Parameters (2):__
* Radius&nbsp;&nbsp;&nbsp;(Integer)&nbsp;&nbsp;&nbsp;- Default 4
* K&nbsp;&nbsp;&nbsp;(From 0 to 100)&nbsp;&nbsp;&nbsp;- Default 67


Inputs: **1**&nbsp;&nbsp;&nbsp;[In]  
Outputs: **1**&nbsp;&nbsp;&nbsp;[Out]  
&nbsp;
### ![Image132](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/132.jpg)&nbsp;&nbsp;&nbsp;OTSU
-132-&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
*Nobuyuki Otsu Multi-level Thresholding.*  
 .  
&nbsp;&nbsp;&nbsp;__Parameters (1):__
* N of Levels      :&nbsp;&nbsp;&nbsp;Default [2 Levels]
  * 2 Levels
  * 3 Levels
  * 4 Levels
  * 5 Levels


Inputs: **1**&nbsp;&nbsp;&nbsp;[in]  
Outputs: **1**&nbsp;&nbsp;&nbsp;[out]  
&nbsp;
### ![Image189](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/189.jpg)&nbsp;&nbsp;&nbsp;SAUVOLA
-189-&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
*Sauvola Thresholding (Global or Local).*  
    .  
&nbsp;&nbsp;&nbsp;__Parameters (4):__
* Mode     :&nbsp;&nbsp;&nbsp;Default [Local]
  * Global
  * Local
* Radius&nbsp;&nbsp;&nbsp;(Integer)&nbsp;&nbsp;&nbsp;- Default 20
* K&nbsp;&nbsp;&nbsp;(From 1 to 100)&nbsp;&nbsp;&nbsp;- Default 50
* R&nbsp;&nbsp;&nbsp;(From 1 to 100)&nbsp;&nbsp;&nbsp;- Default 50


Inputs: **1**&nbsp;&nbsp;&nbsp;[Inp]  
Outputs: **1**&nbsp;&nbsp;&nbsp;[Out]  
&nbsp;
### ![Image176](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/176.jpg)&nbsp;&nbsp;&nbsp;SOFTTHRSH
-176-&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
*'Cut' values between thresholds  ( Soft Thresholding ).*  
Advanced Soft-Thresholding.  
&nbsp;&nbsp;&nbsp;__Parameters (4):__
* Width Trsh.(lambda)&nbsp;&nbsp;&nbsp;(From 1 to 1000)&nbsp;&nbsp;&nbsp;- Default 100
* (X)Center &nbsp;&nbsp;&nbsp;(From 0 to 1000)&nbsp;&nbsp;&nbsp;- Default 500
* Cut    :&nbsp;&nbsp;&nbsp;Default [Inside Thr.(def.)]
  * Inside Thr.(def.)
  * Outside Thr.
* Smooth &nbsp;&nbsp;&nbsp;(From 0 to 100)&nbsp;&nbsp;&nbsp;- Default 0


Inputs: **1**&nbsp;&nbsp;&nbsp;[in]  
Outputs: **1**&nbsp;&nbsp;&nbsp;[out]  
&nbsp;
### ![Image240](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/240.jpg)&nbsp;&nbsp;&nbsp;SOFTTHRSH3
-240-&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
*'Cut' values between thresholds  ( Soft Thresholding ) (3 Channels).*  
Advanced Soft-Thresholding (3 Channels).  
&nbsp;&nbsp;&nbsp;__Parameters (4):__
* Width Trsh.(lambda)&nbsp;&nbsp;&nbsp;(From 1 to 1000)&nbsp;&nbsp;&nbsp;- Default 100
* (X)Center &nbsp;&nbsp;&nbsp;(From 0 to 1000)&nbsp;&nbsp;&nbsp;- Default 500
* Cut    :&nbsp;&nbsp;&nbsp;Default [Inside Thr.(def.)]
  * Inside Thr.(def.)
  * Outside Thr.
* Smooth &nbsp;&nbsp;&nbsp;(From 0 to 100)&nbsp;&nbsp;&nbsp;- Default 0


Inputs: **3**&nbsp;&nbsp;&nbsp;[I1]&nbsp;&nbsp;&nbsp;[I2]&nbsp;&nbsp;&nbsp;[I3]  
Outputs: **3**&nbsp;&nbsp;&nbsp;[o1]&nbsp;&nbsp;&nbsp;[o2]&nbsp;&nbsp;&nbsp;[o3]  
***
# BLUR
&nbsp;
### ![Image096](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/096.jpg)&nbsp;&nbsp;&nbsp;BILAOA
-096-&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
*Orientation-Aligned Bilateral Filter  (WIP).*  
.  
&nbsp;&nbsp;&nbsp;__Parameters (6):__
* Radius&nbsp;&nbsp;&nbsp;(Integer)&nbsp;&nbsp;&nbsp;- Default 2
* Resistence&nbsp;&nbsp;&nbsp;(From 1 to 250)&nbsp;&nbsp;&nbsp;- Default 10
* Extra Iterations&nbsp;&nbsp;&nbsp;(Integer)&nbsp;&nbsp;&nbsp;- Default 0
* Tang Radius %&nbsp;&nbsp;&nbsp;(From 0 to 100)&nbsp;&nbsp;&nbsp;- Default 10
* Recompute Flow&nbsp;&nbsp;&nbsp;(ON/OFF)&nbsp;&nbsp;&nbsp;- Default OFF
* Interpolate&nbsp;&nbsp;&nbsp;(ON/OFF)&nbsp;&nbsp;&nbsp;- Default OFF


Inputs: **1**&nbsp;&nbsp;&nbsp;[in]  
Outputs: **1**&nbsp;&nbsp;&nbsp;[out]  
&nbsp;
### ![Image154](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/154.jpg)&nbsp;&nbsp;&nbsp;BILAOAEX
-154-&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
*Extended Orientation-Aligned Bilateral Filter  (WIP).*  
.  
&nbsp;&nbsp;&nbsp;__Parameters (8):__
* Radius&nbsp;&nbsp;&nbsp;(Integer)&nbsp;&nbsp;&nbsp;- Default 2
* Resistence&nbsp;&nbsp;&nbsp;(From 1 to 250)&nbsp;&nbsp;&nbsp;- Default 10
* Extra Iterations&nbsp;&nbsp;&nbsp;(Integer)&nbsp;&nbsp;&nbsp;- Default 0
* Tang Radius %&nbsp;&nbsp;&nbsp;(From 0 to 100)&nbsp;&nbsp;&nbsp;- Default 10
* Recompute Flow&nbsp;&nbsp;&nbsp;(ON/OFF)&nbsp;&nbsp;&nbsp;- Default OFF
* Interpolate&nbsp;&nbsp;&nbsp;(ON/OFF)&nbsp;&nbsp;&nbsp;- Default OFF
* Detail Weight&nbsp;&nbsp;&nbsp;(From 1 to 200)&nbsp;&nbsp;&nbsp;- Default 40
* Per-Level Bila&nbsp;&nbsp;&nbsp;(ON/OFF)&nbsp;&nbsp;&nbsp;- Default OFF


Inputs: **1**&nbsp;&nbsp;&nbsp;[in]  
Outputs: **1**&nbsp;&nbsp;&nbsp;[out]  
&nbsp;
### ![Image013](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/013.jpg)&nbsp;&nbsp;&nbsp;BILATERAL
-013-&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
*Edge preserving smoothing filter.*  
This apply the know edge preserving smoothing filter; Bilateral filter.
A lot of experimental optimizations. Try IIR (Recursize) it's the Faster. (It uses only Range and Extra iteration parameters). Availale also as standalone module as 'FastEPS'.  
&nbsp;&nbsp;&nbsp;__Parameters (4):__
* Radius&nbsp;&nbsp;&nbsp;(Integer)&nbsp;&nbsp;&nbsp;- Default 4
* Range&nbsp;&nbsp;&nbsp;(From 1 to 200)&nbsp;&nbsp;&nbsp;- Default 30
* Extra Iterations&nbsp;&nbsp;&nbsp;(Integer)&nbsp;&nbsp;&nbsp;- Default 0
* Select Approximation (Speed)     :&nbsp;&nbsp;&nbsp;Default [Exact (Slow)]
  * Exact (Slow)
  * Separable
  * PoissonDisk 6%R
  * PoissonDisk 8%R
  * PoissonDisk 10%R
  * PoissonDisk 12%R
  * PoissonDisk 15%R
  * Exper.Polynomial
  * Exper.manifolds
  * GRID
  * IIR recurs TEST


Inputs: **1**&nbsp;&nbsp;&nbsp;[Input]  
Outputs: **1**&nbsp;&nbsp;&nbsp;[Output]  
&nbsp;
### ![Image020](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/020.jpg)&nbsp;&nbsp;&nbsp;BLUR
-020-&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
*Gaussian/Box Blur.*  
Gaussian Blur. The Main parameter is the Radius. The gaussian shape is choosen in a manner so that pixels that have a distance of half radius from center will have half weight.  
&nbsp;&nbsp;&nbsp;__Parameters (3):__
* Radius&nbsp;&nbsp;&nbsp;(Integer)&nbsp;&nbsp;&nbsp;- Default 3
* R Cents&nbsp;&nbsp;&nbsp;(From 0 to 99)&nbsp;&nbsp;&nbsp;- Default 0
* Algorithm:&nbsp;&nbsp;&nbsp;Default [Fast (IIR)]
  * Gaussian
  * Box
  * Fast (IIR)
  * moving-average


Inputs: **1**&nbsp;&nbsp;&nbsp;[Input]  
Outputs: **1**&nbsp;&nbsp;&nbsp;[Output]  
&nbsp;
### ![Image140](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/140.jpg)&nbsp;&nbsp;&nbsp;BLUR3
-140-&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
*3 Channels Gaussian/Box Blur.*  
Gaussian Blur. The Main parameter is the Radius. The gaussian shape is choosen in a manner so that pixels that have a distance of half radius from center will have half weight.  
&nbsp;&nbsp;&nbsp;__Parameters (3):__
* Radius&nbsp;&nbsp;&nbsp;(Integer)&nbsp;&nbsp;&nbsp;- Default 4
* R Cents&nbsp;&nbsp;&nbsp;(From 0 to 99)&nbsp;&nbsp;&nbsp;- Default 0
* Algorithm:&nbsp;&nbsp;&nbsp;Default [Fast (IIR)]
  * Gaussian
  * Box
  * Fast (IIR)
  * moving-average


Inputs: **3**&nbsp;&nbsp;&nbsp;[R]&nbsp;&nbsp;&nbsp;[G]&nbsp;&nbsp;&nbsp;[B]  
Outputs: **3**&nbsp;&nbsp;&nbsp;[R]&nbsp;&nbsp;&nbsp;[G]&nbsp;&nbsp;&nbsp;[B]  
&nbsp;
### ![Image216](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/216.jpg)&nbsp;&nbsp;&nbsp;FASTEPS
-216-&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
*Fast Edge preserving Smoothing. IIR (Recursive).*  
Works better with some 'Extra iterations'.  Available on (standard) 'Bilateral' module too.  
&nbsp;&nbsp;&nbsp;__Parameters (4):__
* Edge Smooth&nbsp;&nbsp;&nbsp;(From 1 to 200)&nbsp;&nbsp;&nbsp;- Default 30
* Extra Iterations&nbsp;&nbsp;&nbsp;(Integer)&nbsp;&nbsp;&nbsp;- Default 0
* Passes      :&nbsp;&nbsp;&nbsp;Default [STD+Diagonals]
  * Standard
  * STD+Diagonals
* Range Diff. Mode   :&nbsp;&nbsp;&nbsp;Default [Linear]
  * Linear
  * Squared


Inputs: **1**&nbsp;&nbsp;&nbsp;[In]  
Outputs: **1**&nbsp;&nbsp;&nbsp;[Out]  
&nbsp;
### ![Image217](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/217.jpg)&nbsp;&nbsp;&nbsp;FASTEPS3
-217-&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
*Fast Edge preserving Smoothing. IIR (Recursive).*  
Works better with some 'Extra iterations'. .  
&nbsp;&nbsp;&nbsp;__Parameters (4):__
* Edge Smooth&nbsp;&nbsp;&nbsp;(From 1 to 200)&nbsp;&nbsp;&nbsp;- Default 30
* Extra Iterations&nbsp;&nbsp;&nbsp;(Integer)&nbsp;&nbsp;&nbsp;- Default 0
* Passes      :&nbsp;&nbsp;&nbsp;Default [STD+Diagonals]
  * Standard
  * STD+Diagonals
* Range Diff. Mode   :&nbsp;&nbsp;&nbsp;Default [Linear]
  * Linear
  * Squared


Inputs: **3**&nbsp;&nbsp;&nbsp;[R]&nbsp;&nbsp;&nbsp;[G]&nbsp;&nbsp;&nbsp;[B]  
Outputs: **3**&nbsp;&nbsp;&nbsp;[R]&nbsp;&nbsp;&nbsp;[G]&nbsp;&nbsp;&nbsp;[B]  
&nbsp;
### ![Image041](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/041.jpg)&nbsp;&nbsp;&nbsp;KUWAHARA
-041-&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
*Non-linear smoothing filter that preserves edges.*  
.  
&nbsp;&nbsp;&nbsp;__Parameters (2):__
* Radius&nbsp;&nbsp;&nbsp;(Integer)&nbsp;&nbsp;&nbsp;- Default 1
* Radius2 (<R1) &nbsp;&nbsp;&nbsp;(Integer)&nbsp;&nbsp;&nbsp;- Default 1


Inputs: **1**&nbsp;&nbsp;&nbsp;[In]  
Outputs: **1**&nbsp;&nbsp;&nbsp;[Out]  
&nbsp;
### ![Image043](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/043.jpg)&nbsp;&nbsp;&nbsp;KUWANISO
-043-&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
*Anisotropic Kuwahara.*  
.  
&nbsp;&nbsp;&nbsp;__Parameters (2):__
* Radius&nbsp;&nbsp;&nbsp;(Integer)&nbsp;&nbsp;&nbsp;- Default 1
* Extra Iterations&nbsp;&nbsp;&nbsp;(Integer)&nbsp;&nbsp;&nbsp;- Default 0


Inputs: **1**&nbsp;&nbsp;&nbsp;[In]  
Outputs: **1**&nbsp;&nbsp;&nbsp;[Out]  
&nbsp;
### ![Image234](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/234.jpg)&nbsp;&nbsp;&nbsp;MARCHINGS
-234-&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
*Experimental Marching Squares.*  
.  
&nbsp;&nbsp;&nbsp;__Parameters (2):__
* Size/Radius&nbsp;&nbsp;&nbsp;(Integer)&nbsp;&nbsp;&nbsp;- Default 20
* Use Box mean  &nbsp;&nbsp;&nbsp;(ON/OFF)&nbsp;&nbsp;&nbsp;- Default ON


Inputs: **1**&nbsp;&nbsp;&nbsp;[In]  
Outputs: **1**&nbsp;&nbsp;&nbsp;[Out]  
&nbsp;
### ![Image047](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/047.jpg)&nbsp;&nbsp;&nbsp;MEDIAN
-047-&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
*Median Filter.*  
.  
&nbsp;&nbsp;&nbsp;__Parameters (6):__
* Radius  &nbsp;&nbsp;&nbsp;(Integer)&nbsp;&nbsp;&nbsp;- Default 5
* No more used &nbsp;&nbsp;&nbsp;(Integer)&nbsp;&nbsp;&nbsp;- Default 1
* Circle Shaped&nbsp;&nbsp;&nbsp;(ON/OFF)&nbsp;&nbsp;&nbsp;- Default OFF
* Extra Iterations&nbsp;&nbsp;&nbsp;(Integer)&nbsp;&nbsp;&nbsp;- Default 0
* Threshold&nbsp;&nbsp;&nbsp;(From 2 to 100)&nbsp;&nbsp;&nbsp;- Default 50
* Precision:&nbsp;&nbsp;&nbsp;Default [Standard (255)]
  * Fast (128)
  * Standard (255)
  * Slow (320)


Inputs: **1**&nbsp;&nbsp;&nbsp;[In]  
Outputs: **1**&nbsp;&nbsp;&nbsp;[Out]  
&nbsp;
### ![Image235](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/235.jpg)&nbsp;&nbsp;&nbsp;MEDIAN3
-235-&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
*Median Filter on 3 channels.*  
.  
&nbsp;&nbsp;&nbsp;__Parameters (6):__
* Radius  &nbsp;&nbsp;&nbsp;(Integer)&nbsp;&nbsp;&nbsp;- Default 5
* No more used &nbsp;&nbsp;&nbsp;(Integer)&nbsp;&nbsp;&nbsp;- Default 1
* Circle Shaped&nbsp;&nbsp;&nbsp;(ON/OFF)&nbsp;&nbsp;&nbsp;- Default OFF
* Extra Iterations&nbsp;&nbsp;&nbsp;(Integer)&nbsp;&nbsp;&nbsp;- Default 0
* Threshold&nbsp;&nbsp;&nbsp;(From 2 to 100)&nbsp;&nbsp;&nbsp;- Default 50
* Precision:&nbsp;&nbsp;&nbsp;Default [Standard (255)]
  * Fast (128)
  * Standard (255)
  * Slow (320)


Inputs: **3**&nbsp;&nbsp;&nbsp;[1]&nbsp;&nbsp;&nbsp;[2]&nbsp;&nbsp;&nbsp;[3]  
Outputs: **3**&nbsp;&nbsp;&nbsp;[1]&nbsp;&nbsp;&nbsp;[2]&nbsp;&nbsp;&nbsp;[3]  
&nbsp;
### ![Image112](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/112.jpg)&nbsp;&nbsp;&nbsp;MTBLUR
-112-&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
*Motion BLUR (1 channel).*  
.  
&nbsp;&nbsp;&nbsp;__Parameters (2):__
* Angle&nbsp;&nbsp;&nbsp;(From -90 to 90)&nbsp;&nbsp;&nbsp;- Default 0
* Blur Amount&nbsp;&nbsp;&nbsp;(From 5 to 100)&nbsp;&nbsp;&nbsp;- Default 5


Inputs: **1**&nbsp;&nbsp;&nbsp;[Input]  
Outputs: **1**&nbsp;&nbsp;&nbsp;[Output]  
&nbsp;
### ![Image113](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/113.jpg)&nbsp;&nbsp;&nbsp;MTBLUR3
-113-&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
*Motion BLUR 3 channels.*  
.  
&nbsp;&nbsp;&nbsp;__Parameters (2):__
* Angle&nbsp;&nbsp;&nbsp;(From -90 to 90)&nbsp;&nbsp;&nbsp;- Default 0
* Blur Amount&nbsp;&nbsp;&nbsp;(From 5 to 100)&nbsp;&nbsp;&nbsp;- Default 5


Inputs: **3**&nbsp;&nbsp;&nbsp;[Input1]&nbsp;&nbsp;&nbsp;[Input2]&nbsp;&nbsp;&nbsp;[Input3]  
Outputs: **3**&nbsp;&nbsp;&nbsp;[Output1]&nbsp;&nbsp;&nbsp;[Output2]&nbsp;&nbsp;&nbsp;[Output3]  
&nbsp;
### ![Image011](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/011.jpg)&nbsp;&nbsp;&nbsp;PAINT
-011-&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
*Set first 2  Input as Outputs of FLOW, and 3th as Source to 'paint' to.*  
This must be used using the 2 output of FLOW Module and as 3rd input what we want to change
Pratically it ''Blurs'' along the pixel flow angle.
The ''Brush'' used is thin if pixels have an high magnitude, and trends to a disk if pixels have low magnitude (flat areas).  
&nbsp;&nbsp;&nbsp;__Parameters (3):__
* Brush Size&nbsp;&nbsp;&nbsp;(Integer)&nbsp;&nbsp;&nbsp;- Default 3
* Extra Iterations&nbsp;&nbsp;&nbsp;(Integer)&nbsp;&nbsp;&nbsp;- Default 0
* Smoothed&nbsp;&nbsp;&nbsp;(From 0 to 100)&nbsp;&nbsp;&nbsp;- Default 0


Inputs: **3**&nbsp;&nbsp;&nbsp;[Magnitude]&nbsp;&nbsp;&nbsp;[Angle]&nbsp;&nbsp;&nbsp;[Source Channel]  
Outputs: **1**&nbsp;&nbsp;&nbsp;[Result]  
&nbsp;
### ![Image231](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/231.jpg)&nbsp;&nbsp;&nbsp;SHAPEBLUR
-231-&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
*Blur using shapes like Circle Square Hexagon ecc.*  
.  
&nbsp;&nbsp;&nbsp;__Parameters (3):__
* Size/Radius&nbsp;&nbsp;&nbsp;(Integer)&nbsp;&nbsp;&nbsp;- Default 20
* Angle  &nbsp;&nbsp;&nbsp;(From 0 to 180)&nbsp;&nbsp;&nbsp;- Default 0
* Shape      :&nbsp;&nbsp;&nbsp;Default [Disk]
  * Disk
  * Triangle
  * Box
  * Pentagon
  * Hexagon
  * Line 2
  * Line 4
  * Line 8
  * Star
  * Moon
  * Heart
  * Eye


Inputs: **1**&nbsp;&nbsp;&nbsp;[In]  
Outputs: **1**&nbsp;&nbsp;&nbsp;[Out]  
&nbsp;
### ![Image232](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/232.jpg)&nbsp;&nbsp;&nbsp;SHAPEBLUR3
-232-&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
*Blur using shapes like Circle Square Hexagon ecc on 3 channels.*  
.  
&nbsp;&nbsp;&nbsp;__Parameters (3):__
* Size/Radius&nbsp;&nbsp;&nbsp;(Integer)&nbsp;&nbsp;&nbsp;- Default 20
* Angle  &nbsp;&nbsp;&nbsp;(From 0 to 180)&nbsp;&nbsp;&nbsp;- Default 0
* Shape      :&nbsp;&nbsp;&nbsp;Default [Disk]
  * Disk
  * Triangle
  * Box
  * Pentagon
  * Hexagon
  * Line 2
  * Line 4
  * Line 8
  * Star
  * Moon
  * Heart
  * Eye


Inputs: **3**&nbsp;&nbsp;&nbsp;[1]&nbsp;&nbsp;&nbsp;[2]&nbsp;&nbsp;&nbsp;[3]  
Outputs: **3**&nbsp;&nbsp;&nbsp;[1]&nbsp;&nbsp;&nbsp;[2]&nbsp;&nbsp;&nbsp;[3]  
&nbsp;
### ![Image067](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/067.jpg)&nbsp;&nbsp;&nbsp;SNN
-067-&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
*Symmetric Nearest Neighbour (Edge Preserving Smoothing).*  
.  
&nbsp;&nbsp;&nbsp;__Parameters (2):__
* Radius  &nbsp;&nbsp;&nbsp;(Integer)&nbsp;&nbsp;&nbsp;- Default 1
* Extra Iterations&nbsp;&nbsp;&nbsp;(Integer)&nbsp;&nbsp;&nbsp;- Default 0


Inputs: **1**&nbsp;&nbsp;&nbsp;[In]  
Outputs: **1**&nbsp;&nbsp;&nbsp;[Out]  
&nbsp;
### ![Image068](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/068.jpg)&nbsp;&nbsp;&nbsp;SNN3
-068-&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
*RGB Symmetric Nearest Neighbour (Edge Preserving Smoothing).*  
.  
&nbsp;&nbsp;&nbsp;__Parameters (2):__
* Radius  &nbsp;&nbsp;&nbsp;(Integer)&nbsp;&nbsp;&nbsp;- Default 1
* Extra Iterations&nbsp;&nbsp;&nbsp;(Integer)&nbsp;&nbsp;&nbsp;- Default 0


Inputs: **3**&nbsp;&nbsp;&nbsp;[R]&nbsp;&nbsp;&nbsp;[G]&nbsp;&nbsp;&nbsp;[B]  
Outputs: **3**&nbsp;&nbsp;&nbsp;[R]&nbsp;&nbsp;&nbsp;[G]&nbsp;&nbsp;&nbsp;[B]  
&nbsp;
### ![Image150](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/150.jpg)&nbsp;&nbsp;&nbsp;SPINBLUR
-150-&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
*Spin Blur.*  
.  
&nbsp;&nbsp;&nbsp;__Parameters (4):__
* Tenths of Angle&nbsp;&nbsp;&nbsp;(Integer)&nbsp;&nbsp;&nbsp;- Default 40
* Center X&nbsp;&nbsp;&nbsp;(From 0 to 1000)&nbsp;&nbsp;&nbsp;- Default 500
* Center Y&nbsp;&nbsp;&nbsp;(From 0 to 1000)&nbsp;&nbsp;&nbsp;- Default 500
* high Quality&nbsp;&nbsp;&nbsp;(ON/OFF)&nbsp;&nbsp;&nbsp;- Default OFF


Inputs: **1**&nbsp;&nbsp;&nbsp;[In]  
Outputs: **1**&nbsp;&nbsp;&nbsp;[Out]  
&nbsp;
### ![Image151](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/151.jpg)&nbsp;&nbsp;&nbsp;SPINBLUR3
-151-&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
*Spin Blur (3 channels).*  
.  
&nbsp;&nbsp;&nbsp;__Parameters (4):__
* Tenths of Angle&nbsp;&nbsp;&nbsp;(Integer)&nbsp;&nbsp;&nbsp;- Default 40
* Center X&nbsp;&nbsp;&nbsp;(From 0 to 1000)&nbsp;&nbsp;&nbsp;- Default 500
* Center Y&nbsp;&nbsp;&nbsp;(From 0 to 1000)&nbsp;&nbsp;&nbsp;- Default 500
* high Quality&nbsp;&nbsp;&nbsp;(ON/OFF)&nbsp;&nbsp;&nbsp;- Default OFF


Inputs: **3**&nbsp;&nbsp;&nbsp;[R]&nbsp;&nbsp;&nbsp;[G]&nbsp;&nbsp;&nbsp;[B]  
Outputs: **3**&nbsp;&nbsp;&nbsp;[R]&nbsp;&nbsp;&nbsp;[G]&nbsp;&nbsp;&nbsp;[B]  
&nbsp;
### ![Image107](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/107.jpg)&nbsp;&nbsp;&nbsp;THRBLUR
-107-&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
*Threshold Gaussian Blur.*  
.  
&nbsp;&nbsp;&nbsp;__Parameters (5):__
* Radius&nbsp;&nbsp;&nbsp;(Integer)&nbsp;&nbsp;&nbsp;- Default 2
* R Cents&nbsp;&nbsp;&nbsp;(From 0 to 99)&nbsp;&nbsp;&nbsp;- Default 0
* Threshold&nbsp;&nbsp;&nbsp;(From 1 to 999)&nbsp;&nbsp;&nbsp;- Default 1
* Extra Iterations&nbsp;&nbsp;&nbsp;(Integer)&nbsp;&nbsp;&nbsp;- Default 0
* Select Approximation (Speed)     :&nbsp;&nbsp;&nbsp;Default [Exact (Slow)]
  * Exact (Slow)
  * Separable
  * PoissonDisk 6%R
  * PoissonDisk 8%R
  * PoissonDisk 10%R
  * PoissonDisk 12%R
  * PoissonDisk 15%R


Inputs: **1**&nbsp;&nbsp;&nbsp;[Input]  
Outputs: **1**&nbsp;&nbsp;&nbsp;[Output]  
&nbsp;
### ![Image108](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/108.jpg)&nbsp;&nbsp;&nbsp;THRBLUR3
-108-&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
*Threshold Gaussian Blur, 3 channels.*  
.  
&nbsp;&nbsp;&nbsp;__Parameters (5):__
* Radius&nbsp;&nbsp;&nbsp;(Integer)&nbsp;&nbsp;&nbsp;- Default 2
* R Cents&nbsp;&nbsp;&nbsp;(From 0 to 99)&nbsp;&nbsp;&nbsp;- Default 0
* Threshold&nbsp;&nbsp;&nbsp;(From 1 to 999)&nbsp;&nbsp;&nbsp;- Default 1
* Extra Iterations&nbsp;&nbsp;&nbsp;(Integer)&nbsp;&nbsp;&nbsp;- Default 0
* Select Approximation (Speed)     :&nbsp;&nbsp;&nbsp;Default [Exact (Slow)]
  * Exact (Slow)
  * Separable
  * PoissonDisk 6%R
  * PoissonDisk 8%R
  * PoissonDisk 10%R
  * PoissonDisk 12%R
  * PoissonDisk 15%R


Inputs: **3**&nbsp;&nbsp;&nbsp;[Input1]&nbsp;&nbsp;&nbsp;[Input2]&nbsp;&nbsp;&nbsp;[Input3]  
Outputs: **3**&nbsp;&nbsp;&nbsp;[Output1]&nbsp;&nbsp;&nbsp;[Output2]&nbsp;&nbsp;&nbsp;[Output3]  
&nbsp;
### ![Image061](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/061.jpg)&nbsp;&nbsp;&nbsp;TILTSHIFT
-061-&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
*Fake Miniature - ToyEffect - Good with 'Panoramas' Pictures.*  
Classic Fake Miniature - ToyEffect .  
&nbsp;&nbsp;&nbsp;__Parameters (4):__
* Horizon&nbsp;&nbsp;&nbsp;(From 1 to 99)&nbsp;&nbsp;&nbsp;- Default 50
* Amount&nbsp;&nbsp;&nbsp;(From 1 to 200)&nbsp;&nbsp;&nbsp;- Default 100
* Saturation&nbsp;&nbsp;&nbsp;(From 0 to 100)&nbsp;&nbsp;&nbsp;- Default 25
* Shape    :&nbsp;&nbsp;&nbsp;Default [Horizontal]
  * Horizontal
  * Circle
  * Ellipse


Inputs: **3**&nbsp;&nbsp;&nbsp;[R]&nbsp;&nbsp;&nbsp;[G]&nbsp;&nbsp;&nbsp;[B]  
Outputs: **3**&nbsp;&nbsp;&nbsp;[R]&nbsp;&nbsp;&nbsp;[G]&nbsp;&nbsp;&nbsp;[B]  
&nbsp;
### ![Image201](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/201.jpg)&nbsp;&nbsp;&nbsp;VMOTIONBLUR
-201-&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
*Video Motion blur. Use only with videos frames.*  
 .  
&nbsp;&nbsp;&nbsp;__Parameters (1):__
* Motion &nbsp;&nbsp;&nbsp;(From 1 to 99)&nbsp;&nbsp;&nbsp;- Default 80


Inputs: **3**&nbsp;&nbsp;&nbsp;[R]&nbsp;&nbsp;&nbsp;[G]&nbsp;&nbsp;&nbsp;[B]  
Outputs: **3**&nbsp;&nbsp;&nbsp;[R]&nbsp;&nbsp;&nbsp;[G]&nbsp;&nbsp;&nbsp;[B]  
&nbsp;
### ![Image110](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/110.jpg)&nbsp;&nbsp;&nbsp;ZMBLUR
-110-&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
*ZOOM BLUR (1 channel).*  
.  
&nbsp;&nbsp;&nbsp;__Parameters (4):__
* Center X&nbsp;&nbsp;&nbsp;(From -200 to 200)&nbsp;&nbsp;&nbsp;- Default 0
* Center Y&nbsp;&nbsp;&nbsp;(From -200 to 200)&nbsp;&nbsp;&nbsp;- Default 0
* Blur Amount&nbsp;&nbsp;&nbsp;(From 1 to 100)&nbsp;&nbsp;&nbsp;- Default 1
* Progressive = Blur More far from center      :&nbsp;&nbsp;&nbsp;Default [Constant]
  * Constant
  * Progressive
  * Prog. Squared
  * Prog. Squared 2


Inputs: **1**&nbsp;&nbsp;&nbsp;[Input]  
Outputs: **1**&nbsp;&nbsp;&nbsp;[Output]  
&nbsp;
### ![Image111](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/111.jpg)&nbsp;&nbsp;&nbsp;ZMBLUR3
-111-&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
*ZOOM BLUR 3 channels.*  
.  
&nbsp;&nbsp;&nbsp;__Parameters (4):__
* Center X&nbsp;&nbsp;&nbsp;(From -200 to 200)&nbsp;&nbsp;&nbsp;- Default 0
* Center Y&nbsp;&nbsp;&nbsp;(From -200 to 200)&nbsp;&nbsp;&nbsp;- Default 0
* Blur Amount&nbsp;&nbsp;&nbsp;(From 1 to 100)&nbsp;&nbsp;&nbsp;- Default 1
* Progressive = Blur More far from center      :&nbsp;&nbsp;&nbsp;Default [Constant]
  * Constant
  * Progressive
  * Prog. Squared
  * Prog. Squared 2


Inputs: **3**&nbsp;&nbsp;&nbsp;[Input1]&nbsp;&nbsp;&nbsp;[Input2]&nbsp;&nbsp;&nbsp;[Input3]  
Outputs: **3**&nbsp;&nbsp;&nbsp;[Output1]&nbsp;&nbsp;&nbsp;[Output2]&nbsp;&nbsp;&nbsp;[Output3]  
***
# MISC
&nbsp;
### ![Image249](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/249.jpg)&nbsp;&nbsp;&nbsp;DRAWTEXT
-249-&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
*Basic Text Drawer.*  
 .  
&nbsp;&nbsp;&nbsp;__Parameters (10):__
* Text&nbsp;&nbsp;&nbsp;- Default 0
* Font :&nbsp;&nbsp;&nbsp;Default [Segoe UI]
  * Segoe UI
  * Segoe UI B
  * Courier New
  * Courier New B
  * Comic Sans
  * Comic Sans B
* Font Height &nbsp;&nbsp;&nbsp;(Integer)&nbsp;&nbsp;&nbsp;- Default 12
* color R&nbsp;&nbsp;&nbsp;(From 0 to 1000)&nbsp;&nbsp;&nbsp;- Default 500
* color G&nbsp;&nbsp;&nbsp;(From 0 to 1000)&nbsp;&nbsp;&nbsp;- Default 500
* color B&nbsp;&nbsp;&nbsp;(From 0 to 1000)&nbsp;&nbsp;&nbsp;- Default 500
* rect X&nbsp;&nbsp;&nbsp;(From 0 to 1000)&nbsp;&nbsp;&nbsp;- Default 250
* rect Y&nbsp;&nbsp;&nbsp;(From 0 to 1000)&nbsp;&nbsp;&nbsp;- Default 250
* rect Width&nbsp;&nbsp;&nbsp;(From 0 to 1000)&nbsp;&nbsp;&nbsp;- Default 250
* rect Height&nbsp;&nbsp;&nbsp;(From 0 to 1000)&nbsp;&nbsp;&nbsp;- Default 250


Inputs: **3**&nbsp;&nbsp;&nbsp;[R]&nbsp;&nbsp;&nbsp;[G]&nbsp;&nbsp;&nbsp;[B]  
Outputs: **3**&nbsp;&nbsp;&nbsp;[R]&nbsp;&nbsp;&nbsp;[G]&nbsp;&nbsp;&nbsp;[B]  
&nbsp;
### ![Image009](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/009.jpg)&nbsp;&nbsp;&nbsp;FLOW
-009-&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
*Calc Gradient Flow - Outputs 1-Magnitude, 2-Angle (Range 0-1).*  
This compute for the given input the Angle and Magnitude of the pixels Flow. .  
&nbsp;&nbsp;&nbsp;__Parameters (2):__
* Smooth&nbsp;&nbsp;&nbsp;(Integer)&nbsp;&nbsp;&nbsp;- Default 0
* Smooth Mode    :&nbsp;&nbsp;&nbsp;Default [Standard]
  * Standard
  * Advanced


Inputs: **1**&nbsp;&nbsp;&nbsp;[Input]  
Outputs: **2**&nbsp;&nbsp;&nbsp;[Magnitude]&nbsp;&nbsp;&nbsp;[Angle]  
&nbsp;
### ![Image027](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/027.jpg)&nbsp;&nbsp;&nbsp;HUE-HARM
-027-&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
*HUE Harmonizer (Input 1 = HUE, Input 2 = Saturation).*  
Harmonize HUE in several ways. (Input 1 = HUE, Input 2 = Saturation)
It creates a circular Histogram of Hue weighted by Saturation.
Then Finds the Scheme rotation that best match the histogram.
And changes the Hue according to Scheme angles.
(Works better with Quasimondo-HSL colorspace)
Auto: Auto select best scheme to apply.
.  
&nbsp;&nbsp;&nbsp;__Parameters (2):__
* Scheme      :&nbsp;&nbsp;&nbsp;Default [Auto (Scheme)]
  * Auto (Scheme)
  * [1]X 90 90 90 90
  * [2]X 120 60 120 60
  * [3]Y 90 135 135
  * [4]Y 120 120 120
  * [5]L 60 300
  * [6]L 90 270
  * [7]L 120 240
  * [8]L 138 222
  * [9]I 180 180
  * [10] Penta
  * [11] Hexa
* Interpolate&nbsp;&nbsp;&nbsp;(ON/OFF)&nbsp;&nbsp;&nbsp;- Default OFF


Inputs: **2**&nbsp;&nbsp;&nbsp;[HUE]&nbsp;&nbsp;&nbsp;[Saturation]  
Outputs: **1**&nbsp;&nbsp;&nbsp;[HUE]  
&nbsp;
### ![Image208](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/208.jpg)&nbsp;&nbsp;&nbsp;LENS
-208-&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
*Camera Distorsion.*  
.  
&nbsp;&nbsp;&nbsp;__Parameters (2):__
* Stength  &nbsp;&nbsp;&nbsp;(From -250 to 3000)&nbsp;&nbsp;&nbsp;- Default 150
* Quality mode      :&nbsp;&nbsp;&nbsp;Default [raw]
  * raw
  * bilinear


Inputs: **3**&nbsp;&nbsp;&nbsp;[R ]&nbsp;&nbsp;&nbsp;[G ]&nbsp;&nbsp;&nbsp;[B ]  
Outputs: **3**&nbsp;&nbsp;&nbsp;[R ]&nbsp;&nbsp;&nbsp;[G ]&nbsp;&nbsp;&nbsp;[B ]  
&nbsp;
### ![Image209](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/209.jpg)&nbsp;&nbsp;&nbsp;MAGNIFIER
-209-&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
*Magnifier Glass.*  
.  
&nbsp;&nbsp;&nbsp;__Parameters (4):__
* Size  &nbsp;&nbsp;&nbsp;(From 2 to 100)&nbsp;&nbsp;&nbsp;- Default 10
* Zoom Factor &nbsp;&nbsp;&nbsp;(From 100 to 1000)&nbsp;&nbsp;&nbsp;- Default 400
* Pos X  &nbsp;&nbsp;&nbsp;(From -1000 to 1000)&nbsp;&nbsp;&nbsp;- Default 0
* Pos Y&nbsp;&nbsp;&nbsp;(From -1000 to 1000)&nbsp;&nbsp;&nbsp;- Default 0


Inputs: **3**&nbsp;&nbsp;&nbsp;[R ]&nbsp;&nbsp;&nbsp;[G ]&nbsp;&nbsp;&nbsp;[B ]  
Outputs: **3**&nbsp;&nbsp;&nbsp;[R ]&nbsp;&nbsp;&nbsp;[G ]&nbsp;&nbsp;&nbsp;[B ]  
&nbsp;
### ![Image197](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/197.jpg)&nbsp;&nbsp;&nbsp;PLASTICWRAP
-197-&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
*Plastic Wrap Effect.*  
.  
&nbsp;&nbsp;&nbsp;__Parameters (5):__
* Light X&nbsp;&nbsp;&nbsp;(From -100 to 100)&nbsp;&nbsp;&nbsp;- Default 100
* Light Y&nbsp;&nbsp;&nbsp;(From -100 to 100)&nbsp;&nbsp;&nbsp;- Default -100
* Details &nbsp;&nbsp;&nbsp;(From 0 to 100)&nbsp;&nbsp;&nbsp;- Default 50
* Ref. Power&nbsp;&nbsp;&nbsp;(From 2 to 50)&nbsp;&nbsp;&nbsp;- Default 10
* Intensity &nbsp;&nbsp;&nbsp;(From 10 to 100)&nbsp;&nbsp;&nbsp;- Default 100


Inputs: **3**&nbsp;&nbsp;&nbsp;[R]&nbsp;&nbsp;&nbsp;[G]&nbsp;&nbsp;&nbsp;[B]  
Outputs: **3**&nbsp;&nbsp;&nbsp;[R]&nbsp;&nbsp;&nbsp;[G]&nbsp;&nbsp;&nbsp;[B]  
&nbsp;
### ![Image239](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/239.jpg)&nbsp;&nbsp;&nbsp;SKIN
-239-&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
*Skin tone adjust  (WIP).*  
 .  
&nbsp;&nbsp;&nbsp;__Parameters (5):__
* SkinAdjust&nbsp;&nbsp;&nbsp;(From -100 to 100)&nbsp;&nbsp;&nbsp;- Default 20
* MaxHueShift&nbsp;&nbsp;&nbsp;(From 0 to 100)&nbsp;&nbsp;&nbsp;- Default 25
* SkinHue&nbsp;&nbsp;&nbsp;(From 0 to 100)&nbsp;&nbsp;&nbsp;- Default 5
* SkinHueThreshold&nbsp;&nbsp;&nbsp;(From 0 to 100)&nbsp;&nbsp;&nbsp;- Default 40
* MaxSaturationShift&nbsp;&nbsp;&nbsp;(From 0 to 100)&nbsp;&nbsp;&nbsp;- Default 0


Inputs: **3**&nbsp;&nbsp;&nbsp;[R]&nbsp;&nbsp;&nbsp;[G]&nbsp;&nbsp;&nbsp;[B]  
Outputs: **3**&nbsp;&nbsp;&nbsp;[R]&nbsp;&nbsp;&nbsp;[G]&nbsp;&nbsp;&nbsp;[B]  
&nbsp;
### ![Image236](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/236.jpg)&nbsp;&nbsp;&nbsp;SPHERE
-236-&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
*From flat picture to sphere (WIP).*  
.  
&nbsp;&nbsp;&nbsp;__Parameters (6):__
* Rot X&nbsp;&nbsp;&nbsp;(From -180 to 180)&nbsp;&nbsp;&nbsp;- Default 0
* Rot Z&nbsp;&nbsp;&nbsp;(From -180 to 180)&nbsp;&nbsp;&nbsp;- Default 0
* Amplitude (X)&nbsp;&nbsp;&nbsp;(From 180 to 360)&nbsp;&nbsp;&nbsp;- Default 180
* BackGround:&nbsp;&nbsp;&nbsp;Default [Black]
  * Black
  * Blurred
* Hi Quality  &nbsp;&nbsp;&nbsp;(ON/OFF)&nbsp;&nbsp;&nbsp;- Default OFF
* Video Rot. Speed&nbsp;&nbsp;&nbsp;(From -200 to 200)&nbsp;&nbsp;&nbsp;- Default 0


Inputs: **3**&nbsp;&nbsp;&nbsp;[1]&nbsp;&nbsp;&nbsp;[2]&nbsp;&nbsp;&nbsp;[3]  
Outputs: **3**&nbsp;&nbsp;&nbsp;[1]&nbsp;&nbsp;&nbsp;[2]&nbsp;&nbsp;&nbsp;[3]  
&nbsp;
### ![Image244](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/244.jpg)&nbsp;&nbsp;&nbsp;STRAIGHTEN
-244-&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
*Auto Straighten ( Rotate along horizon ) WIP...*  
.  


Inputs: **3**&nbsp;&nbsp;&nbsp;[R]&nbsp;&nbsp;&nbsp;[G]&nbsp;&nbsp;&nbsp;[B]  
Outputs: **3**&nbsp;&nbsp;&nbsp;[R]&nbsp;&nbsp;&nbsp;[G]&nbsp;&nbsp;&nbsp;[B]  
&nbsp;
### ![Image226](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/226.jpg)&nbsp;&nbsp;&nbsp;VSPLIT
-226-&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
*Split Before and after (Useful for Videos).*  
.  
&nbsp;&nbsp;&nbsp;__Parameters (1):__
* &nbsp;&nbsp;&nbsp;(ON/OFF)&nbsp;&nbsp;&nbsp;- Default OFF


Inputs: **6**&nbsp;&nbsp;&nbsp;[R left]&nbsp;&nbsp;&nbsp;[G left]&nbsp;&nbsp;&nbsp;[B left]&nbsp;&nbsp;&nbsp;[R right]&nbsp;&nbsp;&nbsp;[G right]&nbsp;&nbsp;&nbsp;[B right]  
Outputs: **3**&nbsp;&nbsp;&nbsp;[red ]&nbsp;&nbsp;&nbsp;[green ]&nbsp;&nbsp;&nbsp;[blue ]  
***
# ART
&nbsp;
### ![Image211](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/211.jpg)&nbsp;&nbsp;&nbsp;FRACTALIZE
-211-&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
*Experimental picture to fractal.*  
.  
&nbsp;&nbsp;&nbsp;__Parameters (3):__
* Real&nbsp;&nbsp;&nbsp;(From -200 to 200)&nbsp;&nbsp;&nbsp;- Default -78
* Imm.&nbsp;&nbsp;&nbsp;(From -200 to 200)&nbsp;&nbsp;&nbsp;- Default -12
* Randomize &nbsp;&nbsp;&nbsp;(ON/OFF)&nbsp;&nbsp;&nbsp;- Default OFF


Inputs: **3**&nbsp;&nbsp;&nbsp;[R ]&nbsp;&nbsp;&nbsp;[G ]&nbsp;&nbsp;&nbsp;[B ]  
Outputs: **3**&nbsp;&nbsp;&nbsp;[R ]&nbsp;&nbsp;&nbsp;[G ]&nbsp;&nbsp;&nbsp;[B ]  
&nbsp;
### ![Image121](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/121.jpg)&nbsp;&nbsp;&nbsp;MOSAIC
-121-&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
*WIP.*  
.  
&nbsp;&nbsp;&nbsp;__Parameters (2):__
* Tile Size&nbsp;&nbsp;&nbsp;(From 7 to 50)&nbsp;&nbsp;&nbsp;- Default 9
* Voronoi&nbsp;&nbsp;&nbsp;(ON/OFF)&nbsp;&nbsp;&nbsp;- Default OFF


Inputs: **3**&nbsp;&nbsp;&nbsp;[R]&nbsp;&nbsp;&nbsp;[G]&nbsp;&nbsp;&nbsp;[B]  
Outputs: **3**&nbsp;&nbsp;&nbsp;[R]&nbsp;&nbsp;&nbsp;[G]&nbsp;&nbsp;&nbsp;[B]  
&nbsp;
### ![Image202](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/202.jpg)&nbsp;&nbsp;&nbsp;NNART
-202-&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
*Experimental Neural network reconstruction  (SLOW!).*  
 .  


Inputs: **3**&nbsp;&nbsp;&nbsp;[R]&nbsp;&nbsp;&nbsp;[G]&nbsp;&nbsp;&nbsp;[B]  
Outputs: **3**&nbsp;&nbsp;&nbsp;[R]&nbsp;&nbsp;&nbsp;[G]&nbsp;&nbsp;&nbsp;[B]  
&nbsp;
### ![Image159](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/159.jpg)&nbsp;&nbsp;&nbsp;OILPAINT
-159-&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
*Oil Painting classic effect.*  
.  
&nbsp;&nbsp;&nbsp;__Parameters (2):__
* Radius&nbsp;&nbsp;&nbsp;(Integer)&nbsp;&nbsp;&nbsp;- Default 4
* Fast Mode&nbsp;&nbsp;&nbsp;(ON/OFF)&nbsp;&nbsp;&nbsp;- Default ON


Inputs: **1**&nbsp;&nbsp;&nbsp;[In]  
Outputs: **1**&nbsp;&nbsp;&nbsp;[Out]  
&nbsp;
### ![Image160](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/160.jpg)&nbsp;&nbsp;&nbsp;OILPAINT3
-160-&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
*Oil Painting classic effect (3Channels).*  
.  
&nbsp;&nbsp;&nbsp;__Parameters (2):__
* Radius&nbsp;&nbsp;&nbsp;(Integer)&nbsp;&nbsp;&nbsp;- Default 4
* Fast Mode&nbsp;&nbsp;&nbsp;(ON/OFF)&nbsp;&nbsp;&nbsp;- Default ON


Inputs: **3**&nbsp;&nbsp;&nbsp;[R]&nbsp;&nbsp;&nbsp;[G]&nbsp;&nbsp;&nbsp;[B]  
Outputs: **3**&nbsp;&nbsp;&nbsp;[R]&nbsp;&nbsp;&nbsp;[G]&nbsp;&nbsp;&nbsp;[B]  
&nbsp;
### ![Image044](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/044.jpg)&nbsp;&nbsp;&nbsp;PENCIL
-044-&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
*Pencil Drawing    (Still Developing).*  
.  


Inputs: **1**&nbsp;&nbsp;&nbsp;[In]  
Outputs: **1**&nbsp;&nbsp;&nbsp;[Out]  
&nbsp;
### ![Image122](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/122.jpg)&nbsp;&nbsp;&nbsp;PHOTOMOSAIC
-122-&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
*WIP DO NOT USE !!!! Tile Photo Mosaic Artwork   (WIP).*  
.  
&nbsp;&nbsp;&nbsp;__Parameters (5):__
* Folder Path&nbsp;&nbsp;&nbsp;- Default 0
* Tile Size&nbsp;&nbsp;&nbsp;(From 8 to 40)&nbsp;&nbsp;&nbsp;- Default 8
*    :&nbsp;&nbsp;&nbsp;Default [As Source]
  * As Source
  * 4:3
  * 3:4
* Tile Placement mode   :&nbsp;&nbsp;&nbsp;Default [Standard]
  * Standard
  * Brick
  * Circle
* OutPut Size&nbsp;&nbsp;&nbsp;(From 200 to 5000)&nbsp;&nbsp;&nbsp;- Default 200


Inputs: **3**&nbsp;&nbsp;&nbsp;[R]&nbsp;&nbsp;&nbsp;[G]&nbsp;&nbsp;&nbsp;[B]  
Outputs: **3**&nbsp;&nbsp;&nbsp;[R]&nbsp;&nbsp;&nbsp;[G]&nbsp;&nbsp;&nbsp;[B]  
&nbsp;
### ![Image063](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/063.jpg)&nbsp;&nbsp;&nbsp;PIXELATE
-063-&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
*Pixelate.*  
Just a simple Pixelate filter (including gap).  
&nbsp;&nbsp;&nbsp;__Parameters (2):__
* Dot Size&nbsp;&nbsp;&nbsp;(From 1 to 32)&nbsp;&nbsp;&nbsp;- Default 8
* Gap Size&nbsp;&nbsp;&nbsp;(From 0 to 16)&nbsp;&nbsp;&nbsp;- Default 0


Inputs: **3**&nbsp;&nbsp;&nbsp;[R]&nbsp;&nbsp;&nbsp;[G]&nbsp;&nbsp;&nbsp;[B]  
Outputs: **3**&nbsp;&nbsp;&nbsp;[R]&nbsp;&nbsp;&nbsp;[G]&nbsp;&nbsp;&nbsp;[B]  
&nbsp;
### ![Image241](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/241.jpg)&nbsp;&nbsp;&nbsp;PUZZLE
-241-&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
*Jigsaw Puzzle.*  
Thanks to Olaf Schmidt.  
&nbsp;&nbsp;&nbsp;__Parameters (1):__
* N Pieces&nbsp;&nbsp;&nbsp;(Integer)&nbsp;&nbsp;&nbsp;- Default 6


Inputs: **3**&nbsp;&nbsp;&nbsp;[R]&nbsp;&nbsp;&nbsp;[G]&nbsp;&nbsp;&nbsp;[B]  
Outputs: **3**&nbsp;&nbsp;&nbsp;[R]&nbsp;&nbsp;&nbsp;[G]&nbsp;&nbsp;&nbsp;[B]  
&nbsp;
### ![Image223](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/223.jpg)&nbsp;&nbsp;&nbsp;Q-BERTIFY
-223-&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
*Q-Bert effect.*  
.  
&nbsp;&nbsp;&nbsp;__Parameters (2):__
* Block Size&nbsp;&nbsp;&nbsp;(From 5 to 50)&nbsp;&nbsp;&nbsp;- Default 20
* Just hexagons&nbsp;&nbsp;&nbsp;(ON/OFF)&nbsp;&nbsp;&nbsp;- Default OFF


Inputs: **3**&nbsp;&nbsp;&nbsp;[R ]&nbsp;&nbsp;&nbsp;[G ]&nbsp;&nbsp;&nbsp;[B ]  
Outputs: **3**&nbsp;&nbsp;&nbsp;[red ]&nbsp;&nbsp;&nbsp;[green ]&nbsp;&nbsp;&nbsp;[blue ]  
&nbsp;
### ![Image213](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/213.jpg)&nbsp;&nbsp;&nbsp;STIPPLE2
-213-&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
*Stipple effect. WIP. To use only with video frames.*  
.  


Inputs: **1**&nbsp;&nbsp;&nbsp;[In ]  
Outputs: **1**&nbsp;&nbsp;&nbsp;[Out ]  
&nbsp;
### ![Image210](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/210.jpg)&nbsp;&nbsp;&nbsp;STIPPLING
-210-&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
*Stippling (static) based on Poisson disc distribution.*  
.  
&nbsp;&nbsp;&nbsp;__Parameters (6):__
* Dot Size&nbsp;&nbsp;&nbsp;(From 25 to 100)&nbsp;&nbsp;&nbsp;- Default 25
* 'White' Distance&nbsp;&nbsp;&nbsp;(From 10 to 50)&nbsp;&nbsp;&nbsp;- Default 25
* Contrast&nbsp;&nbsp;&nbsp;(From 100 to 400)&nbsp;&nbsp;&nbsp;- Default 100
* 'White' Threshold&nbsp;&nbsp;&nbsp;(From 800 to 1000)&nbsp;&nbsp;&nbsp;- Default 1000
* Black background&nbsp;&nbsp;&nbsp;(ON/OFF)&nbsp;&nbsp;&nbsp;- Default OFF
* Display N Points&nbsp;&nbsp;&nbsp;(ON/OFF)&nbsp;&nbsp;&nbsp;- Default ON


Inputs: **1**&nbsp;&nbsp;&nbsp;[In ]  
Outputs: **1**&nbsp;&nbsp;&nbsp;[Out ]  
&nbsp;
### ![Image245](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/245.jpg)&nbsp;&nbsp;&nbsp;STIPPLING2
-245-&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
*Stippling (voronoi based). Very good !.*  
Basically this algorithm adds and removes points according to their density (Darkness) of area. Movement of the points is done by iterating the computation of the Voronoi diagram.  
&nbsp;&nbsp;&nbsp;__Parameters (2):__
* Dot Size&nbsp;&nbsp;&nbsp;(From 25 to 100)&nbsp;&nbsp;&nbsp;- Default 30
* Previous State&nbsp;&nbsp;&nbsp;(ON/OFF)&nbsp;&nbsp;&nbsp;- Default OFF


Inputs: **1**&nbsp;&nbsp;&nbsp;[In ]  
Outputs: **1**&nbsp;&nbsp;&nbsp;[Out ]  


<details open>
<summary> (Expand/Collapse)

**See more ...**
</summary>

Here you can see an example of the Effect.

![IMAGE](https://lh3.googleusercontent.com/zRxtHyNL17Px9D_OHVnyvwf_-ngDqCwPOKCv31QSEhbY02wj4EsEtOfHefi04d626ExoCR7lFQz1SwiQ4_XoulKjSs3r7AhFROVbJnzfGBp2K2OVz4ZItatHsEFQ-jKoCSD9SlL85dxAZr5AIlTxs66f2oknYfCfJvChGRUZlgY1v8y3d8HcFyJiOZxG8gOMhlg8g8oiH_W-KYh3elzX3Qn74jf7xX3yth1qNMKplJuqYMvnJBENNjxedCNlxMGjciH1xnxJznLgggr0MV3ozd2e5kzagRd7FU7z11xZ_-vtCX7_QC9t8lJoLk9cSgcPJEYeGcRJ-Rbu_tw4uZN62adXsbu_oHQmgvahACAvZbiheh0DZxLo25sTV8gzNO9Hbzu3H9luo4ionkibscJEX2yPYNoXm4GSd8qSOinJWjWL44EY_P_PgFgs87lQAAckuHWvEiVoEpkfu440mTAszqn1Vnly9peoaFZ4OM__bCGhVFjITf1Z4eDQlkeqtY3CiAspaG6uqiLaECmSOCERjn6H6frA0tQdMixXpLsxWiU86f_35LLDuEpFzWHIpYQEyco7QWIrvcV-MvZlm7t5gRv1nuAXkAq-7e-o6PG8PfARl39cqEg_g0BN1VrOi46KnCoYz36ctpjuY7OVzUeHmfJknI2ELowKKfb6KCH3PMj1UBbO3x-7LWo=w991-h656-no)

![IMAGE](https://lh3.googleusercontent.com/rECa8KyrEcNUAc04D1rsz9vzsqN5kojwM5kS3zbvr_CrbtLB_KKzZrbxQg2yxNH7O5unuWz3hHM4vDFzUUfrYaESe3v1xuNNLp_mN0d5FxW_4Ss4ANJ969azfaarQS5aUat51R-ndo2iV5kW_-wInvSbYfhkQorAk2wJQ-mrTa2tBVTPF6K812k6xfzYgyRjY7YA4nQN8z_mHStE1kH7xwiPZWibFOZ4lH58eD43583h7USwj4r07zv7WAvVIIBO0-a1xUD2ZHcAV3Mt5CgHdNIb0CHaN9hVxd8WpNP1FTgUviSTT-epn7rDvnheRCqHDDEV2GD_9dw_yITzILIr2GO_IoVQk57pOmK3MQH5IKmGecWohPb6kugNpIgysaLUf3ONfFkCx7CBFtAiS87qWT716KLTntB_2fZWaaJNKyUg17MpJbt9i34HSYx1-Y56rJspUSUh37Od8uBXOPRhmTncpZ9ht7YyTMYuVyxsLXN-98I4WgfXwgeekb8_3cNvU6zPAF86aC9P-wNd5JCvI2M4tmZBGPWCvf5f04r9z87C_2ZKSbIpsVkWc4JO4G8H_xBOwDvPS69QC-CHtROY76cWQDTuLh2o48MikZg7DEKgoVlI_0gWLEC7-NALFaZ9VMoPr4vcSn-wg_6ICwW8mb9U3ZxdKmzsZnVmUhoUnQDZ7L3Wh_3SQQs=w726-h656-no)

</details>

  
&nbsp;
### ![Image175](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/175.jpg)&nbsp;&nbsp;&nbsp;VORONOI
-175-&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
*Experimental Voronoi Tassellation.*  
 .  
&nbsp;&nbsp;&nbsp;__Parameters (1):__
* Density &nbsp;&nbsp;&nbsp;(From 25 to 1000)&nbsp;&nbsp;&nbsp;- Default 100


Inputs: **3**&nbsp;&nbsp;&nbsp;[R]&nbsp;&nbsp;&nbsp;[G]&nbsp;&nbsp;&nbsp;[B]  
Outputs: **3**&nbsp;&nbsp;&nbsp;[R]&nbsp;&nbsp;&nbsp;[G]&nbsp;&nbsp;&nbsp;[B]  
&nbsp;
### ![Image191](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/191.jpg)&nbsp;&nbsp;&nbsp;XCHORD
-191-&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
*'Chord Effect'.*  
Petros Vrellis Chord Effect   .  
&nbsp;&nbsp;&nbsp;__Parameters (7):__
* Passes Density&nbsp;&nbsp;&nbsp;(From 50 to 150)&nbsp;&nbsp;&nbsp;- Default 120
* N of Nails&nbsp;&nbsp;&nbsp;(From 180 to 540)&nbsp;&nbsp;&nbsp;- Default 360
* Precision     :&nbsp;&nbsp;&nbsp;Default [Medium]
  * Fast
  * Medium
  * Exact (Slow)
* Shape     :&nbsp;&nbsp;&nbsp;Default [Circle]
  * Circle
  * Ellipse
  * Rect
  * (4)Square
  * 5 Side
  * 6 Side
  * 7 Side
  * 8 Side
  * 9 Side
  * 10 Side
  * 11 Side
  * 12 Side
* Contrast&nbsp;&nbsp;&nbsp;(From 20 to 180)&nbsp;&nbsp;&nbsp;- Default 100
* String Thickness&nbsp;&nbsp;&nbsp;(From 10 to 150)&nbsp;&nbsp;&nbsp;- Default 12
* Output TXT&nbsp;&nbsp;&nbsp;(ON/OFF)&nbsp;&nbsp;&nbsp;- Default OFF


Inputs: **3**&nbsp;&nbsp;&nbsp;[R]&nbsp;&nbsp;&nbsp;[G]&nbsp;&nbsp;&nbsp;[B]  
Outputs: **1**&nbsp;&nbsp;&nbsp;[out]  
&nbsp;
### ![Image237](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/237.jpg)&nbsp;&nbsp;&nbsp;XFRACT
-237-&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
*Do NOT Use WIP!!!.*  
.  


Inputs: **3**&nbsp;&nbsp;&nbsp;[1]&nbsp;&nbsp;&nbsp;[2]&nbsp;&nbsp;&nbsp;[3]  
Outputs: **3**&nbsp;&nbsp;&nbsp;[1]&nbsp;&nbsp;&nbsp;[2]&nbsp;&nbsp;&nbsp;[3]  
&nbsp;
### ![Image100](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/100.jpg)&nbsp;&nbsp;&nbsp;XMESH
-100-&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
*Creates a Mesh by selecting the most relevant points and drawing them according to proximity.*  
.  
&nbsp;&nbsp;&nbsp;__Parameters (1):__
* N Points&nbsp;&nbsp;&nbsp;(From 1000 to 10000)&nbsp;&nbsp;&nbsp;- Default 1000


Inputs: **1**&nbsp;&nbsp;&nbsp;[in]  
Outputs: **1**&nbsp;&nbsp;&nbsp;[out]  
&nbsp;
### ![Image193](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/193.jpg)&nbsp;&nbsp;&nbsp;XPAINTER
-193-&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
*Painter Effect.*  
 .  
&nbsp;&nbsp;&nbsp;__Parameters (2):__
* Tool     :&nbsp;&nbsp;&nbsp;Default [Brush]
  * Brush
  * Felt-tip pen
* Opacity&nbsp;&nbsp;&nbsp;(From 10 to 100)&nbsp;&nbsp;&nbsp;- Default 55


Inputs: **3**&nbsp;&nbsp;&nbsp;[R]&nbsp;&nbsp;&nbsp;[G]&nbsp;&nbsp;&nbsp;[B]  
Outputs: **3**&nbsp;&nbsp;&nbsp;[R]&nbsp;&nbsp;&nbsp;[G]&nbsp;&nbsp;&nbsp;[B]  
&nbsp;
### ![Image238](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/238.jpg)&nbsp;&nbsp;&nbsp;XPAINTER2
-238-&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
*Painter Effect (2nd).*  
 .  
&nbsp;&nbsp;&nbsp;__Parameters (2):__
* Coarse Length&nbsp;&nbsp;&nbsp;(From 3 to 20)&nbsp;&nbsp;&nbsp;- Default 6
* Fine Length&nbsp;&nbsp;&nbsp;(From 6 to 20)&nbsp;&nbsp;&nbsp;- Default 10


Inputs: **3**&nbsp;&nbsp;&nbsp;[R]&nbsp;&nbsp;&nbsp;[G]&nbsp;&nbsp;&nbsp;[B]  
Outputs: **3**&nbsp;&nbsp;&nbsp;[R]&nbsp;&nbsp;&nbsp;[G]&nbsp;&nbsp;&nbsp;[B]  


<details open>
<summary> (Expand/Collapse)

**See more ...**
</summary>

Here you can see some images created using __xPAINTER2 00__ project.

![IMAGE](https://lh3.googleusercontent.com/kD5p0lMzcdtIa2AdTtZbXH9T42zl7p9TUV49HE4qyNo0lqImB7DsbnB7ZGQoy_bDJjKBp1zCvD5v7gTO6iRvAwFs51CLlRfZE3qM6jLmZVm3NAM2XJNG9lY7Fn9QuIn9B2u_tAh21xmDtV-ZrLHmv7ypq7GTfkH-xyu29UxKRCxpMnluCNvqJ7-9K-fneV6W-fSxuXQUsSxwKUmqylX551sQjl8L_Dw0HYxTsp0o5fX18YPXrr_eBLATVRdcfJErU_8nJPBIyZMcBrGWzkhe11V6eZ5J1f8dWgvcFeKGjjM1nBOc2-uP5jqzGKI5jjJU2Iq0n70icw0bUjys0OgeH2A65RrAgCnINDArgIS6XEsu3BzwNVFGdNC7nIvAu8ha05DT1MvE3Zz3sIEVeuDs0HTZpW0YUQtFq_se_wHJRrTtenf7ANE0Idmc1CbziOMgj0rb_zrtLjckxuwUuFkqGAarPk0TBgWxVCorVTwPuHeyKqgINPAOY9w2YuHBEvAZmTGriNRjIl8ZhCApkcg7C3s3uXqn9No82xfbMC1cBcAMunPIQr5p8RXnXb5XlSqcFsvOanO2Q9_j9-cvJxVIWhCuZVRf4p5O-toDtLpT_Z7fG4nhObKHh-uoWd_D_HIpj_F3LGBpO9buzD6NnllznTNVe_0vzn_OFQC9giaD4YB4DgT0hVAWwuA-Lsw-WRe5UxIouR4ric7Q7Nd4Q5-RjX_jvz6AZCuZlNi-65WisESd__6r=w1024-h579-no)

![IMAGE](https://lh3.googleusercontent.com/dpYYAxMACH9Zz6OvWwWJHMSWi5uwX3U6fdcCDU-KrcQ2ZNPcbOMt33G-WzIIz3gsLLbWkVQyG89Lg9lwQm2hEkhmnSnWtybvyRTm3ja4Qr1JnAM2Fz5wjpjlco8g24RlCMpAostrFZpYHWNR2BsPwG4pbo5whuwDVr0qv8l_EAYKYJ7cvpW9461tnhf2XUmk-vIe80ddDcKjDDIcatB46RHxxICWTqELbpuhGT-MRZ699oc3mJn_CIu3r2abmHB4u4mDLLD1hcnesOG-d9dBm9Y5jFkexW6710yk8Xrp8_Clut77Q5P9h0RkLvLDm-5PhMvQ833jFDAV_uX_F__Suw9WbeS5D6lKIPGICEjaTVDmiu_ZCdwIlSMoFLsh-bIWFeskQB1Rt0dW9kgMaPYcts0Mm0HmAbvSi3_fCMQFncDlc2wAshLYvorIEhZliAUqUnFTSTqZtYRoZhGIV7hMr2HLgOCxqmoSJsqjPDaczn03cvbslciUHaENZheSnOxscXajAU3ICi-NYD5HqlZcCIaGQC9OC-4Lgblj1xsDMBxw69iAf8015jpi1Ux1sKfiqdtqd5hTKJGdoBGLJPIw7YAogPnexRTjPsJjv9asHySXilJhFo9mtYocfJcGyaMk3ZvBi5QCLP-FimfQp9_lTemTix2XRmw0VUuoT_wL0YR_MLFrWgflozA=w549-h656-no)

</details>

  
&nbsp;
### ![Image104](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/104.jpg)&nbsp;&nbsp;&nbsp;XPENCIL
-104-&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
*Experimental Pencil.*  
.  


Inputs: **3**&nbsp;&nbsp;&nbsp;[red]&nbsp;&nbsp;&nbsp;[green]&nbsp;&nbsp;&nbsp;[blue]  
Outputs: **3**&nbsp;&nbsp;&nbsp;[red]&nbsp;&nbsp;&nbsp;[green]&nbsp;&nbsp;&nbsp;[blue]  
&nbsp;
### ![Image248](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/248.jpg)&nbsp;&nbsp;&nbsp;XPENCIL2
-248-&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
*Artistic Pencil effect.*  
 .  
&nbsp;&nbsp;&nbsp;__Parameters (2):__
* Edges&nbsp;&nbsp;&nbsp;(From 500 to 1000)&nbsp;&nbsp;&nbsp;- Default 900
* BackGround&nbsp;&nbsp;&nbsp;(From 0 to 1000)&nbsp;&nbsp;&nbsp;- Default 333


Inputs: **3**&nbsp;&nbsp;&nbsp;[R]&nbsp;&nbsp;&nbsp;[G]&nbsp;&nbsp;&nbsp;[B]  
Outputs: **3**&nbsp;&nbsp;&nbsp;[R]&nbsp;&nbsp;&nbsp;[G]&nbsp;&nbsp;&nbsp;[B]  
&nbsp;
### ![Image105](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/105.jpg)&nbsp;&nbsp;&nbsp;XPOIS
-105-&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
*Experimental Pois Art.*  
.  
&nbsp;&nbsp;&nbsp;__Parameters (3):__
* Max Radius   &nbsp;&nbsp;&nbsp;(From 20 to 99)&nbsp;&nbsp;&nbsp;- Default 20
* BackGround:&nbsp;&nbsp;&nbsp;Default [Gray]
  * Gray
  * White
  * Black
  * Source
* Fill Gaps:&nbsp;&nbsp;&nbsp;Default [Low x1]
  * Low x1
  * Medium x2
  * High x4
  * SuperHigh x8


Inputs: **3**&nbsp;&nbsp;&nbsp;[red]&nbsp;&nbsp;&nbsp;[green]&nbsp;&nbsp;&nbsp;[blue]  
Outputs: **3**&nbsp;&nbsp;&nbsp;[red]&nbsp;&nbsp;&nbsp;[green]&nbsp;&nbsp;&nbsp;[blue]  
&nbsp;
### ![Image192](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/192.jpg)&nbsp;&nbsp;&nbsp;XSCRIBBLE
-192-&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
*'Messy curves draw effect'.*  
.  
&nbsp;&nbsp;&nbsp;__Parameters (7):__
* Density&nbsp;&nbsp;&nbsp;(From 5 to 300)&nbsp;&nbsp;&nbsp;- Default 100
* Length&nbsp;&nbsp;&nbsp;(From 10 to 200)&nbsp;&nbsp;&nbsp;- Default 100
* 'Curveness'&nbsp;&nbsp;&nbsp;(From 10 to 400)&nbsp;&nbsp;&nbsp;- Default 100
* Noise&nbsp;&nbsp;&nbsp;(From 0 to 100)&nbsp;&nbsp;&nbsp;- Default 0
* Pressure&nbsp;&nbsp;&nbsp;(From 10 to 100)&nbsp;&nbsp;&nbsp;- Default 35
* Random seed&nbsp;&nbsp;&nbsp;(ON/OFF)&nbsp;&nbsp;&nbsp;- Default OFF
* Background     :&nbsp;&nbsp;&nbsp;Default [white]
  * white
  * black


Inputs: **1**&nbsp;&nbsp;&nbsp;[in]  
Outputs: **1**&nbsp;&nbsp;&nbsp;[out]  
&nbsp;
### ![Image077](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/077.jpg)&nbsp;&nbsp;&nbsp;XSKETCH
-077-&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
*Sketch style Abstraction on RGB channels.*  
.  
&nbsp;&nbsp;&nbsp;__Parameters (5):__
* Edge Darkness&nbsp;&nbsp;&nbsp;(From -100 to 100)&nbsp;&nbsp;&nbsp;- Default 0
* bkgrnd Darkness&nbsp;&nbsp;&nbsp;(From -100 to 100)&nbsp;&nbsp;&nbsp;- Default 0
* BackGround&nbsp;&nbsp;&nbsp;(ON/OFF)&nbsp;&nbsp;&nbsp;- Default OFF
* bkgrnd Angle&nbsp;&nbsp;&nbsp;(From 0 to 100)&nbsp;&nbsp;&nbsp;- Default 0
* BackGround Density     :&nbsp;&nbsp;&nbsp;Default [3-Sparse1]
  * 2-Normal
  * 3-Sparse1
  * 4-Sparse2
  * 1-Dense


Inputs: **3**&nbsp;&nbsp;&nbsp;[R]&nbsp;&nbsp;&nbsp;[G]&nbsp;&nbsp;&nbsp;[B]  
Outputs: **3**&nbsp;&nbsp;&nbsp;[R]&nbsp;&nbsp;&nbsp;[G]&nbsp;&nbsp;&nbsp;[B]  
&nbsp;
### ![Image101](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/101.jpg)&nbsp;&nbsp;&nbsp;XSTROKES
-101-&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
*Experimental Art-Draw Strokes.*  
.  
&nbsp;&nbsp;&nbsp;__Parameters (5):__
* Density   &nbsp;&nbsp;&nbsp;(From 20 to 1000)&nbsp;&nbsp;&nbsp;- Default 20
* 'Curvature'&nbsp;&nbsp;&nbsp;(From 20 to 500)&nbsp;&nbsp;&nbsp;- Default 20
* Pressure (Alpha)&nbsp;&nbsp;&nbsp;(From 10 to 100)&nbsp;&nbsp;&nbsp;- Default 10
* BackGround:&nbsp;&nbsp;&nbsp;Default [White]
  * White
  * Black
* PenSize&nbsp;&nbsp;&nbsp;(From 1 to 100)&nbsp;&nbsp;&nbsp;- Default 1


Inputs: **3**&nbsp;&nbsp;&nbsp;[red]&nbsp;&nbsp;&nbsp;[green]&nbsp;&nbsp;&nbsp;[blue]  
Outputs: **3**&nbsp;&nbsp;&nbsp;[red]&nbsp;&nbsp;&nbsp;[green]&nbsp;&nbsp;&nbsp;[blue]  
&nbsp;
### ![Image212](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/212.jpg)&nbsp;&nbsp;&nbsp;ZDEFORM
-212-&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
*Experimental deformation.*  
 .  
&nbsp;&nbsp;&nbsp;__Parameters (3):__
* pre-Blur&nbsp;&nbsp;&nbsp;(From 2 to 200)&nbsp;&nbsp;&nbsp;- Default 33
* Steps&nbsp;&nbsp;&nbsp;(From 1 to 50)&nbsp;&nbsp;&nbsp;- Default 20
* mode      :&nbsp;&nbsp;&nbsp;Default [+S-C]
  * +S-C
  * -S+C


Inputs: **3**&nbsp;&nbsp;&nbsp;[R]&nbsp;&nbsp;&nbsp;[G]&nbsp;&nbsp;&nbsp;[B]  
Outputs: **3**&nbsp;&nbsp;&nbsp;[R]&nbsp;&nbsp;&nbsp;[G]&nbsp;&nbsp;&nbsp;[B]  
&nbsp;
### ![Image215](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/215.jpg)&nbsp;&nbsp;&nbsp;ZMOTION
-215-&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
*Experimental Motion.*  
 .  


Inputs: **3**&nbsp;&nbsp;&nbsp;[R]&nbsp;&nbsp;&nbsp;[G]&nbsp;&nbsp;&nbsp;[B]  
Outputs: **3**&nbsp;&nbsp;&nbsp;[R]&nbsp;&nbsp;&nbsp;[G]&nbsp;&nbsp;&nbsp;[B]  
***
# HISTOGRAM
&nbsp;
### ![Image015](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/015.jpg)&nbsp;&nbsp;&nbsp;HISTOEQU
-015-&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
*HISTOGRAM Equalization. (CLHE - Contrast Limited Histogram Equalization).*  
Perform a Contrast Limited Histogram Equalization. Parameter Extremes Cut means how much (in 1/1000) of histogram low and high values to ignore.  
&nbsp;&nbsp;&nbsp;__Parameters (2):__
* Max Slope&nbsp;&nbsp;&nbsp;(From 0 to 100)&nbsp;&nbsp;&nbsp;- Default 25
* Extremes Cut&nbsp;&nbsp;&nbsp;(From 0 to 200)&nbsp;&nbsp;&nbsp;- Default 5


Inputs: **1**&nbsp;&nbsp;&nbsp;[Input]  
Outputs: **1**&nbsp;&nbsp;&nbsp;[Output]  
&nbsp;
### ![Image064](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/064.jpg)&nbsp;&nbsp;&nbsp;HISTOMATCH
-064-&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
*Histogram Matching - Change Input1 to match Input2 Histogram.*  
http://paulbourke.net/texture_colour/equalisation/.  


Inputs: **2**&nbsp;&nbsp;&nbsp;[Reference]&nbsp;&nbsp;&nbsp;[Target (Histogram)]  
Outputs: **1**&nbsp;&nbsp;&nbsp;[out]  
&nbsp;
### ![Image045](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/045.jpg)&nbsp;&nbsp;&nbsp;LOCALHE
-045-&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
*Local Histogram Equalization   (CLAHE - Contrast Limited Adaptive Histogram Equalization).*  
Perform Contrast Limited Histogram Equalization using only Pixels neigboorhood.  
&nbsp;&nbsp;&nbsp;__Parameters (6):__
* Radius  &nbsp;&nbsp;&nbsp;(Integer)&nbsp;&nbsp;&nbsp;- Default 1
* Step (<=R)&nbsp;&nbsp;&nbsp;(Integer)&nbsp;&nbsp;&nbsp;- Default 1
* Max Slope&nbsp;&nbsp;&nbsp;(From 0 to 200)&nbsp;&nbsp;&nbsp;- Default 10
* Blend %&nbsp;&nbsp;&nbsp;(From 0 to 100)&nbsp;&nbsp;&nbsp;- Default 10
* Circle Shaped&nbsp;&nbsp;&nbsp;(ON/OFF)&nbsp;&nbsp;&nbsp;- Default OFF
* Extremes Cut&nbsp;&nbsp;&nbsp;(From 0 to 200)&nbsp;&nbsp;&nbsp;- Default 5


Inputs: **1**&nbsp;&nbsp;&nbsp;[In]  
Outputs: **1**&nbsp;&nbsp;&nbsp;[Out]  
&nbsp;
### ![Image184](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/184.jpg)&nbsp;&nbsp;&nbsp;LOCALHE3
-184-&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
*3 channels Local Histogram Equalization   (CLAHE - Contrast Limited Adaptive Histogram Equalization).*  
Perform Contrast Limited Histogram Equalization using only Pixels neigboorhood.  
&nbsp;&nbsp;&nbsp;__Parameters (6):__
* Radius  &nbsp;&nbsp;&nbsp;(Integer)&nbsp;&nbsp;&nbsp;- Default 1
* Step (<=R)&nbsp;&nbsp;&nbsp;(Integer)&nbsp;&nbsp;&nbsp;- Default 1
* Max Slope&nbsp;&nbsp;&nbsp;(From 0 to 200)&nbsp;&nbsp;&nbsp;- Default 10
* Blend %&nbsp;&nbsp;&nbsp;(From 0 to 100)&nbsp;&nbsp;&nbsp;- Default 10
* Circle Shaped&nbsp;&nbsp;&nbsp;(ON/OFF)&nbsp;&nbsp;&nbsp;- Default OFF
* Extremes Cut&nbsp;&nbsp;&nbsp;(From 0 to 200)&nbsp;&nbsp;&nbsp;- Default 5


Inputs: **3**&nbsp;&nbsp;&nbsp;[R]&nbsp;&nbsp;&nbsp;[G]&nbsp;&nbsp;&nbsp;[B]  
Outputs: **3**&nbsp;&nbsp;&nbsp;[R]&nbsp;&nbsp;&nbsp;[G]&nbsp;&nbsp;&nbsp;[B]  
&nbsp;
### ![Image129](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/129.jpg)&nbsp;&nbsp;&nbsp;LOCALHEII
-129-&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
*Local Histogram Equalization[2]   (CLAHE - Contrast Limited Adaptive Histogram Equalization) for each pixel.*  
Perform Contrast Limited Histogram Equalization using only Pixels neigboorhood window for each pixel.  
&nbsp;&nbsp;&nbsp;__Parameters (3):__
* Radius  &nbsp;&nbsp;&nbsp;(Integer)&nbsp;&nbsp;&nbsp;- Default 1
* Clip Level&nbsp;&nbsp;&nbsp;(From 100 to 3000)&nbsp;&nbsp;&nbsp;- Default 1
* Blend %&nbsp;&nbsp;&nbsp;(From 0 to 100)&nbsp;&nbsp;&nbsp;- Default 0


Inputs: **1**&nbsp;&nbsp;&nbsp;[In]  
Outputs: **1**&nbsp;&nbsp;&nbsp;[Out]  
&nbsp;
### ![Image185](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/185.jpg)&nbsp;&nbsp;&nbsp;STRETCH
-185-&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
*Histogram Contrast Stretch.*  
.  
&nbsp;&nbsp;&nbsp;__Parameters (1):__
* Extremes Cut&nbsp;&nbsp;&nbsp;(From 0 to 200)&nbsp;&nbsp;&nbsp;- Default 5


Inputs: **1**&nbsp;&nbsp;&nbsp;[Inp ]  
Outputs: **1**&nbsp;&nbsp;&nbsp;[Out ]  
&nbsp;
### ![Image186](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/186.jpg)&nbsp;&nbsp;&nbsp;STRETCH3
-186-&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
*Histogram Contrast Stretch (3 channels).*  
.  
&nbsp;&nbsp;&nbsp;__Parameters (1):__
* Extremes Cut&nbsp;&nbsp;&nbsp;(From 0 to 200)&nbsp;&nbsp;&nbsp;- Default 5


Inputs: **3**&nbsp;&nbsp;&nbsp;[Inp1 ]&nbsp;&nbsp;&nbsp;[Inp2 ]&nbsp;&nbsp;&nbsp;[Inp3 ]  
Outputs: **3**&nbsp;&nbsp;&nbsp;[Out1 ]&nbsp;&nbsp;&nbsp;[Out2 ]&nbsp;&nbsp;&nbsp;[Out3 ]  
***
# CONTRAST
&nbsp;
### ![Image133](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/133.jpg)&nbsp;&nbsp;&nbsp;ACE
-133-&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
*Adaptive Contrast Enhancement.*  
Adaptive Contrast Enhancement (Advanced Version of LCN: Local Contrast Normalization)   .  
&nbsp;&nbsp;&nbsp;__Parameters (5):__
* Window Radius&nbsp;&nbsp;&nbsp;(Integer)&nbsp;&nbsp;&nbsp;- Default 10
* MIN Gain %&nbsp;&nbsp;&nbsp;(From 0 to 200)&nbsp;&nbsp;&nbsp;- Default 100
* MAX Gain %&nbsp;&nbsp;&nbsp;(From 100 to 1000)&nbsp;&nbsp;&nbsp;- Default 250
* Local Gain&nbsp;&nbsp;&nbsp;(From 0 to 500)&nbsp;&nbsp;&nbsp;- Default 100
* Source%&nbsp;&nbsp;&nbsp;(From 0 to 100)&nbsp;&nbsp;&nbsp;- Default 100


Inputs: **1**&nbsp;&nbsp;&nbsp;[In]  
Outputs: **1**&nbsp;&nbsp;&nbsp;[Out]  
&nbsp;
### ![Image021](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/021.jpg)&nbsp;&nbsp;&nbsp;ADVLC
-021-&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
*Advanced Local Contrast (Still developing.. ).*  
.  
&nbsp;&nbsp;&nbsp;__Parameters (3):__
* Radius&nbsp;&nbsp;&nbsp;(Integer)&nbsp;&nbsp;&nbsp;- Default 2
* Amount&nbsp;&nbsp;&nbsp;(From 1 to 800)&nbsp;&nbsp;&nbsp;- Default 150
* Limit&nbsp;&nbsp;&nbsp;(From 10 to 50)&nbsp;&nbsp;&nbsp;- Default 10


Inputs: **1**&nbsp;&nbsp;&nbsp;[Input]  
Outputs: **1**&nbsp;&nbsp;&nbsp;[Output]  
&nbsp;
### ![Image206](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/206.jpg)&nbsp;&nbsp;&nbsp;COLORCONTRAST
-206-&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
*Color Contrast:   Make Lighter choosen hue and darker complementary hue (inspired by Luminar).*  
.  
&nbsp;&nbsp;&nbsp;__Parameters (4):__
* Amount &nbsp;&nbsp;&nbsp;(From 0 to 1000)&nbsp;&nbsp;&nbsp;- Default 500
* Hue &nbsp;&nbsp;&nbsp;(From 0 to 1000)&nbsp;&nbsp;&nbsp;- Default 0
* Brightness &nbsp;&nbsp;&nbsp;(From -1000 to 1000)&nbsp;&nbsp;&nbsp;- Default 0
* Contrast &nbsp;&nbsp;&nbsp;(From -1000 to 1000)&nbsp;&nbsp;&nbsp;- Default 0


Inputs: **3**&nbsp;&nbsp;&nbsp;[R ]&nbsp;&nbsp;&nbsp;[G ]&nbsp;&nbsp;&nbsp;[B ]  
Outputs: **3**&nbsp;&nbsp;&nbsp;[R ]&nbsp;&nbsp;&nbsp;[G ]&nbsp;&nbsp;&nbsp;[B ]  
&nbsp;
### ![Image099](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/099.jpg)&nbsp;&nbsp;&nbsp;LCN
-099-&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
*(Local) Contrast Normalization  - Set Radius to 0 to do a Global Contrast Normalization.*  
.  
&nbsp;&nbsp;&nbsp;__Parameters (4):__
* Radius&nbsp;&nbsp;&nbsp;(From 0 to 100)&nbsp;&nbsp;&nbsp;- Default 1
* 'Source' vs Half&nbsp;&nbsp;&nbsp;(From 0 to 100)&nbsp;&nbsp;&nbsp;- Default 1
* Norm Strength&nbsp;&nbsp;&nbsp;(From 25 to 300)&nbsp;&nbsp;&nbsp;- Default 100
* SQR: Attenuate low constrast regions
Linear: Standard, enphasize low constrast regions         :&nbsp;&nbsp;&nbsp;Default [Linear]
  * Square Root
  * Linear


Inputs: **1**&nbsp;&nbsp;&nbsp;[in]  
Outputs: **1**&nbsp;&nbsp;&nbsp;[out]  
&nbsp;
### ![Image012](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/012.jpg)&nbsp;&nbsp;&nbsp;LCONTRAST
-012-&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
*Set Radius.*  
.  
&nbsp;&nbsp;&nbsp;__Parameters (1):__
* Radius&nbsp;&nbsp;&nbsp;(Integer)&nbsp;&nbsp;&nbsp;- Default 5


Inputs: **1**&nbsp;&nbsp;&nbsp;[Input]  
Outputs: **1**&nbsp;&nbsp;&nbsp;[Output]  
&nbsp;
### ![Image114](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/114.jpg)&nbsp;&nbsp;&nbsp;VRACE
-114-&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
*Variable Radius Adaptive Contrast Enhancement.*  
Variable Radius Adaptive Contrast Enhancement (Very similar to VRLCN: Variable Radius Local Contrast Normalization)   .  
&nbsp;&nbsp;&nbsp;__Parameters (6):__
* Max Radius&nbsp;&nbsp;&nbsp;(From 1 to 100)&nbsp;&nbsp;&nbsp;- Default 20
* MIN Gain %&nbsp;&nbsp;&nbsp;(From 0 to 200)&nbsp;&nbsp;&nbsp;- Default 100
* MAX Gain %&nbsp;&nbsp;&nbsp;(From 100 to 1000)&nbsp;&nbsp;&nbsp;- Default 250
* Local Gain&nbsp;&nbsp;&nbsp;(From 0 to 500)&nbsp;&nbsp;&nbsp;- Default 200
* Source%&nbsp;&nbsp;&nbsp;(From 0 to 100)&nbsp;&nbsp;&nbsp;- Default 100
* Radius Sensitivity&nbsp;&nbsp;&nbsp;(From -100 to 100)&nbsp;&nbsp;&nbsp;- Default 0


Inputs: **1**&nbsp;&nbsp;&nbsp;[In]  
Outputs: **1**&nbsp;&nbsp;&nbsp;[Out]  
&nbsp;
### ![Image032](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/032.jpg)&nbsp;&nbsp;&nbsp;VRCLAHE
-032-&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
*Variable Radius CLAHE (a sort of Fake HDR) - Very slow, since for each pixel is done a Contrast Limited Histogram Equalization using its pixel neighbour window.*  
This perform for each pixel a Contrast Limited Histogram Equalization using its pixel neighbour window.  The pixel Radius to use is choosen automatically  .  
&nbsp;&nbsp;&nbsp;__Parameters (2):__
* Max Contrast&nbsp;&nbsp;&nbsp;(From 20 to 100)&nbsp;&nbsp;&nbsp;- Default 20
* Max Radius&nbsp;&nbsp;&nbsp;(From 20 to 80)&nbsp;&nbsp;&nbsp;- Default 20


Inputs: **1**&nbsp;&nbsp;&nbsp;[In]  
Outputs: **1**&nbsp;&nbsp;&nbsp;[Out]  
&nbsp;
### ![Image093](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/093.jpg)&nbsp;&nbsp;&nbsp;VRLCN
-093-&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
*Variable Radius Local Contrast Normalization (WIP).*  
.  
&nbsp;&nbsp;&nbsp;__Parameters (5):__
* Max Radius&nbsp;&nbsp;&nbsp;(From 1 to 100)&nbsp;&nbsp;&nbsp;- Default 1
* 'Source' vs Half&nbsp;&nbsp;&nbsp;(From 0 to 100)&nbsp;&nbsp;&nbsp;- Default 1
* Norm Strength&nbsp;&nbsp;&nbsp;(From 50 to 300)&nbsp;&nbsp;&nbsp;- Default 100
* SQR: Attenuate low constrast regions
Linear: Standard, enphasize low constrast regions         :&nbsp;&nbsp;&nbsp;Default [Linear]
  * Square Root
  * Linear
* Radius Sensitivity&nbsp;&nbsp;&nbsp;(From -100 to 100)&nbsp;&nbsp;&nbsp;- Default 0


Inputs: **1**&nbsp;&nbsp;&nbsp;[in]  
Outputs: **1**&nbsp;&nbsp;&nbsp;[out]  
***
# MAPPING
&nbsp;
### ![Image183](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/183.jpg)&nbsp;&nbsp;&nbsp;CUBICBEZIER
-183-&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
*CubicBezier through 2 given points.*  
.  
&nbsp;&nbsp;&nbsp;__Parameters (4):__
* X1 / 100&nbsp;&nbsp;&nbsp;(Integer)&nbsp;&nbsp;&nbsp;- Default 25
* Y1 / 100&nbsp;&nbsp;&nbsp;(Integer)&nbsp;&nbsp;&nbsp;- Default 50
* X2 / 100&nbsp;&nbsp;&nbsp;(Integer)&nbsp;&nbsp;&nbsp;- Default 75
* Y2 / 100&nbsp;&nbsp;&nbsp;(Integer)&nbsp;&nbsp;&nbsp;- Default 50


Inputs: **1**&nbsp;&nbsp;&nbsp;[Inp ]  
Outputs: **1**&nbsp;&nbsp;&nbsp;[Out ]  
&nbsp;
### ![Image062](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/062.jpg)&nbsp;&nbsp;&nbsp;CURVE
-062-&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
*Simple 5Points Spline Curve transformation (X at every 1/4).*  
Map input according to a 5Points Spline Curve. The points X are fixed: 0, 0.25, 0.5, 0.75, 1. For each of them set the corrisponding output (Y).  
&nbsp;&nbsp;&nbsp;__Parameters (5):__
* 000&nbsp;&nbsp;&nbsp;(From 0 to 100)&nbsp;&nbsp;&nbsp;- Default 0
* 025&nbsp;&nbsp;&nbsp;(From 0 to 100)&nbsp;&nbsp;&nbsp;- Default 25
* 050&nbsp;&nbsp;&nbsp;(From 0 to 100)&nbsp;&nbsp;&nbsp;- Default 50
* 075&nbsp;&nbsp;&nbsp;(From 0 to 100)&nbsp;&nbsp;&nbsp;- Default 75
* 100&nbsp;&nbsp;&nbsp;(From 0 to 100)&nbsp;&nbsp;&nbsp;- Default 100


Inputs: **1**&nbsp;&nbsp;&nbsp;[In]  
Outputs: **1**&nbsp;&nbsp;&nbsp;[Out]  
&nbsp;
### ![Image144](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/144.jpg)&nbsp;&nbsp;&nbsp;CURVE9
-144-&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
*Simple 9Points Spline Curve transformation (X at every 1/8).*  
Map input according to a 9Points Spline Curve. The points X are fixed: 0, 0.125, 0.25, 0.375, 0.5, 0.625, 0.75, 0.875, 1. For each of them set the corrisponding output (Y).  
&nbsp;&nbsp;&nbsp;__Parameters (9):__
* 0/8 (000)&nbsp;&nbsp;&nbsp;(From 0 to 1000)&nbsp;&nbsp;&nbsp;- Default 0
* 1/8 (125)&nbsp;&nbsp;&nbsp;(From 0 to 1000)&nbsp;&nbsp;&nbsp;- Default 125
* 2/8 (250)&nbsp;&nbsp;&nbsp;(From 0 to 1000)&nbsp;&nbsp;&nbsp;- Default 250
* 3/8 (375)&nbsp;&nbsp;&nbsp;(From 0 to 1000)&nbsp;&nbsp;&nbsp;- Default 375
* 4/8 (500)&nbsp;&nbsp;&nbsp;(From 0 to 1000)&nbsp;&nbsp;&nbsp;- Default 500
* 5/8 (625)&nbsp;&nbsp;&nbsp;(From 0 to 1000)&nbsp;&nbsp;&nbsp;- Default 625
* 6/8 (750)&nbsp;&nbsp;&nbsp;(From 0 to 1000)&nbsp;&nbsp;&nbsp;- Default 750
* 7/8 (875)&nbsp;&nbsp;&nbsp;(From 0 to 1000)&nbsp;&nbsp;&nbsp;- Default 875
* 8/8 (1000)&nbsp;&nbsp;&nbsp;(From 0 to 1000)&nbsp;&nbsp;&nbsp;- Default 1000


Inputs: **1**&nbsp;&nbsp;&nbsp;[In]  
Outputs: **1**&nbsp;&nbsp;&nbsp;[Out]  
&nbsp;
### ![Image088](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/088.jpg)&nbsp;&nbsp;&nbsp;GAMMA
-088-&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
*Forward / Inverse Gamma Correction.*  
.  
&nbsp;&nbsp;&nbsp;__Parameters (1):__
* Correction     :&nbsp;&nbsp;&nbsp;Default [Inverse]
  * Forward
  * Inverse


Inputs: **1**&nbsp;&nbsp;&nbsp;[Input]  
Outputs: **1**&nbsp;&nbsp;&nbsp;[Output]  
&nbsp;
### ![Image089](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/089.jpg)&nbsp;&nbsp;&nbsp;GAMMA3
-089-&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
*RGB Forward / Inverse Gamma Correction.*  
.  
&nbsp;&nbsp;&nbsp;__Parameters (1):__
* Correction     :&nbsp;&nbsp;&nbsp;Default [Inverse]
  * Forward
  * Inverse


Inputs: **3**&nbsp;&nbsp;&nbsp;[inR]&nbsp;&nbsp;&nbsp;[inG]&nbsp;&nbsp;&nbsp;[inB]  
Outputs: **3**&nbsp;&nbsp;&nbsp;[outR]&nbsp;&nbsp;&nbsp;[outG]&nbsp;&nbsp;&nbsp;[outB]  
&nbsp;
### ![Image136](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/136.jpg)&nbsp;&nbsp;&nbsp;LOCALMAP
-136-&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
*Local Map range using Input Min and Max range values mapped to New Min and New Max Values.   [0 - 100] = NORMALIZE     (Output not Clamped).*  
Useful to 'Stretch': NewMin=0 NewMax=100, to raw Contrast: NewMin=-20 NewMax=120, to Invert: NewMin=100 NewMax=0  or other things... .  
&nbsp;&nbsp;&nbsp;__Parameters (4):__
* Window Radius&nbsp;&nbsp;&nbsp;(Integer)&nbsp;&nbsp;&nbsp;- Default 5
* New MIN&nbsp;&nbsp;&nbsp;(From -100 to 200)&nbsp;&nbsp;&nbsp;- Default 0
* New MAX&nbsp;&nbsp;&nbsp;(From -100 to 200)&nbsp;&nbsp;&nbsp;- Default 100
* Max Contrast&nbsp;&nbsp;&nbsp;(From 10 to 200)&nbsp;&nbsp;&nbsp;- Default 20


Inputs: **1**&nbsp;&nbsp;&nbsp;[In]  
Outputs: **1**&nbsp;&nbsp;&nbsp;[Out]  
&nbsp;
### ![Image167](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/167.jpg)&nbsp;&nbsp;&nbsp;LOCALNORM
-167-&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
*Change Local mean and variance to defined values.*  
 .  
&nbsp;&nbsp;&nbsp;__Parameters (6):__
* Radius &nbsp;&nbsp;&nbsp;(Integer)&nbsp;&nbsp;&nbsp;- Default 20
* New mean &nbsp;&nbsp;&nbsp;(From -1 to 1000)&nbsp;&nbsp;&nbsp;- Default 500
* New Variance &nbsp;&nbsp;&nbsp;(From 1 to 1000)&nbsp;&nbsp;&nbsp;- Default 100
* Limit &nbsp;&nbsp;&nbsp;(From 0 to 500)&nbsp;&nbsp;&nbsp;- Default 18
* Source &nbsp;&nbsp;&nbsp;(From 0 to 100)&nbsp;&nbsp;&nbsp;- Default 0
* Quality    :&nbsp;&nbsp;&nbsp;Default [medium]
  * medium
  * high
  * higher
  * low


Inputs: **1**&nbsp;&nbsp;&nbsp;[in]  
Outputs: **1**&nbsp;&nbsp;&nbsp;[out]  
&nbsp;
### ![Image135](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/135.jpg)&nbsp;&nbsp;&nbsp;MAP
-135-&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
*Map range using Input Min-Max range values mapped to New Min and New Max Values.   [0 - 100] = NORMALIZE   (Output not Clamped).*  
Useful to 'Stretch': NewMin=0 NewMax=100, to raw Contrast: NewMin=-20 NewMax=120, to Invert: NewMin=100 NewMax=0  or other things... .  
&nbsp;&nbsp;&nbsp;__Parameters (2):__
* New MIN&nbsp;&nbsp;&nbsp;(From -100 to 200)&nbsp;&nbsp;&nbsp;- Default 0
* New MAX&nbsp;&nbsp;&nbsp;(From -100 to 200)&nbsp;&nbsp;&nbsp;- Default 100


Inputs: **1**&nbsp;&nbsp;&nbsp;[In]  
Outputs: **1**&nbsp;&nbsp;&nbsp;[Out]  
&nbsp;
### ![Image139](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/139.jpg)&nbsp;&nbsp;&nbsp;MAP3
-139-&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
*Map range using Input Min and Max range values mapped to New Min and New Max Values.    [0 - 100] = NORMALIZE    (Output not Clamped).*  
Useful to 'Stretch': NewMin=0 NewMax=100, to raw Contrast: NewMin=-20 NewMax=120, to Invert: NewMin=100 NewMax=0  or other things... .  
&nbsp;&nbsp;&nbsp;__Parameters (2):__
* New MIN&nbsp;&nbsp;&nbsp;(From -100 to 200)&nbsp;&nbsp;&nbsp;- Default 0
* New MAX&nbsp;&nbsp;&nbsp;(From -100 to 200)&nbsp;&nbsp;&nbsp;- Default 100


Inputs: **3**&nbsp;&nbsp;&nbsp;[R]&nbsp;&nbsp;&nbsp;[G]&nbsp;&nbsp;&nbsp;[B]  
Outputs: **3**&nbsp;&nbsp;&nbsp;[R]&nbsp;&nbsp;&nbsp;[G]&nbsp;&nbsp;&nbsp;[B]  
&nbsp;
### ![Image165](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/165.jpg)&nbsp;&nbsp;&nbsp;NORMALIZE
-165-&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
*Image Normalization: Change global mean and variance to defined values.*  
 .  
&nbsp;&nbsp;&nbsp;__Parameters (4):__
* New mean &nbsp;&nbsp;&nbsp;(From -1 to 1000)&nbsp;&nbsp;&nbsp;- Default 500
* New Variance &nbsp;&nbsp;&nbsp;(From -1 to 1000)&nbsp;&nbsp;&nbsp;- Default 100
* Do Not Clamp &nbsp;&nbsp;&nbsp;(ON/OFF)&nbsp;&nbsp;&nbsp;- Default OFF
* Prop. Variance &nbsp;&nbsp;&nbsp;(ON/OFF)&nbsp;&nbsp;&nbsp;- Default OFF


Inputs: **1**&nbsp;&nbsp;&nbsp;[in]  
Outputs: **1**&nbsp;&nbsp;&nbsp;[out]  
&nbsp;
### ![Image166](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/166.jpg)&nbsp;&nbsp;&nbsp;NORMALIZE3
-166-&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
*Image Normalization: Change 3Channels global mean and variance to defined values.*  
 .  
&nbsp;&nbsp;&nbsp;__Parameters (4):__
* New mean &nbsp;&nbsp;&nbsp;(From -1 to 1000)&nbsp;&nbsp;&nbsp;- Default 500
* New Variance &nbsp;&nbsp;&nbsp;(From -1 to 1000)&nbsp;&nbsp;&nbsp;- Default 100
* Do Not Clamp &nbsp;&nbsp;&nbsp;(ON/OFF)&nbsp;&nbsp;&nbsp;- Default OFF
* Prop. Variance &nbsp;&nbsp;&nbsp;(ON/OFF)&nbsp;&nbsp;&nbsp;- Default OFF


Inputs: **3**&nbsp;&nbsp;&nbsp;[in1]&nbsp;&nbsp;&nbsp;[in2]&nbsp;&nbsp;&nbsp;[in3]  
Outputs: **3**&nbsp;&nbsp;&nbsp;[out1]&nbsp;&nbsp;&nbsp;[out2]&nbsp;&nbsp;&nbsp;[out3]  
&nbsp;
### ![Image250](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/250.jpg)&nbsp;&nbsp;&nbsp;NRMLZDVEC
-250-&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
*'Vector' Normalization.*  
Make input vector to have a length of 1 (with same direction).  .  
&nbsp;&nbsp;&nbsp;__Parameters (1):__
* Origin :&nbsp;&nbsp;&nbsp;Default [Origin 0]
  * Origin 0
  * Origin 0.5


Inputs: **3**&nbsp;&nbsp;&nbsp;[R]&nbsp;&nbsp;&nbsp;[G]&nbsp;&nbsp;&nbsp;[B]  
Outputs: **3**&nbsp;&nbsp;&nbsp;[R]&nbsp;&nbsp;&nbsp;[G]&nbsp;&nbsp;&nbsp;[B]  


As said this take the 3 inputs value and normalize them like a 3D Vector.
So each pixel 'vector' will be of length equal to 1.  

![](https://latex.codecogs.com/png.latex?\large%20length={\sqrt{r^2+g^2+b^2}} )  
![](https://latex.codecogs.com/png.latex?\large%20r'=\frac{r}{length}=\frac{r}{\sqrt{r^2+g^2+b^2}}  ) 

This is very similar to the [CHROMA](#CHROMA) module.


  
&nbsp;
### ![Image188](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/188.jpg)&nbsp;&nbsp;&nbsp;TONEMAP
-188-&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
*Tone Mapping Single channel (Use ToneMap3 for all RGB channels).*  
This reduces the global contrast and increases the local contrast    .  
&nbsp;&nbsp;&nbsp;__Parameters (4):__
* Blur&nbsp;&nbsp;&nbsp;(From 1 to 100)&nbsp;&nbsp;&nbsp;- Default 20
* Power&nbsp;&nbsp;&nbsp;(From 1 to 100)&nbsp;&nbsp;&nbsp;- Default 30
* Blur Mode     :&nbsp;&nbsp;&nbsp;Default [NoHalo(FastEPS)]
  * Standard
  * Threshold(0.5)
  * NoHalo(FastEPS)
* pre stretch&nbsp;&nbsp;&nbsp;(ON/OFF)&nbsp;&nbsp;&nbsp;- Default ON


Inputs: **1**&nbsp;&nbsp;&nbsp;[Inp]  
Outputs: **1**&nbsp;&nbsp;&nbsp;[Out]  
&nbsp;
### ![Image187](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/187.jpg)&nbsp;&nbsp;&nbsp;TONEMAP3
-187-&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
*Tone Mapping (3 channels).*  
This reduces the global contrast and increases the local contrast    .  
&nbsp;&nbsp;&nbsp;__Parameters (5):__
* Blur&nbsp;&nbsp;&nbsp;(From 1 to 100)&nbsp;&nbsp;&nbsp;- Default 20
* Power&nbsp;&nbsp;&nbsp;(From 1 to 100)&nbsp;&nbsp;&nbsp;- Default 30
* Blur Mode     :&nbsp;&nbsp;&nbsp;Default [NoHalo(FastEPS)]
  * Standard
  * Threshold(0.5)
  * NoHalo(FastEPS)
* Desaturation&nbsp;&nbsp;&nbsp;(From 0 to 100)&nbsp;&nbsp;&nbsp;- Default 0
* pre stretch&nbsp;&nbsp;&nbsp;(ON/OFF)&nbsp;&nbsp;&nbsp;- Default ON


Inputs: **3**&nbsp;&nbsp;&nbsp;[R]&nbsp;&nbsp;&nbsp;[G]&nbsp;&nbsp;&nbsp;[B]  
Outputs: **3**&nbsp;&nbsp;&nbsp;[R]&nbsp;&nbsp;&nbsp;[G]&nbsp;&nbsp;&nbsp;[B]  
&nbsp;
### ![Image246](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/246.jpg)&nbsp;&nbsp;&nbsp;WHITEBAL
-246-&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
*WhiteBalance using Gray-World assumption.*  
The Gray World Assumption is a white balance method that assumes that your scene, on average, is a neutral gray. 
So it Moves a and b of CieLab colorspace so that their averages stay at middle values (Gray).  


Inputs: **3**&nbsp;&nbsp;&nbsp;[R]&nbsp;&nbsp;&nbsp;[G]&nbsp;&nbsp;&nbsp;[B]  
Outputs: **3**&nbsp;&nbsp;&nbsp;[R]&nbsp;&nbsp;&nbsp;[G]&nbsp;&nbsp;&nbsp;[B]  
***
# MATH
&nbsp;
### ![Image219](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/219.jpg)&nbsp;&nbsp;&nbsp;ABS
-219-&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
*Absoulte Values.*  
.  


Inputs: **1**&nbsp;&nbsp;&nbsp;[In]  
Outputs: **1**&nbsp;&nbsp;&nbsp;[Out]  
&nbsp;
### ![Image233](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/233.jpg)&nbsp;&nbsp;&nbsp;ABS3
-233-&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
*Absoulte Values (3 channels).*  
.  


Inputs: **3**&nbsp;&nbsp;&nbsp;[1]&nbsp;&nbsp;&nbsp;[2]&nbsp;&nbsp;&nbsp;[3]  
Outputs: **3**&nbsp;&nbsp;&nbsp;[1]&nbsp;&nbsp;&nbsp;[2]&nbsp;&nbsp;&nbsp;[3]  
&nbsp;
### ![Image085](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/085.jpg)&nbsp;&nbsp;&nbsp;ADD
-085-&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
*Add a constant Value to Input.*  
.  
&nbsp;&nbsp;&nbsp;__Parameters (2):__
* value&nbsp;&nbsp;&nbsp;(From -100 to 100)&nbsp;&nbsp;&nbsp;- Default 0
* Do Clamp&nbsp;&nbsp;&nbsp;(ON/OFF)&nbsp;&nbsp;&nbsp;- Default OFF


Inputs: **1**&nbsp;&nbsp;&nbsp;[Input]  
Outputs: **1**&nbsp;&nbsp;&nbsp;[Output]  
&nbsp;
### ![Image029](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/029.jpg)&nbsp;&nbsp;&nbsp;ADD3
-029-&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
*Add/Sub RGB Values  (it can be used even with other channels types).*  
An easy way to tweak RGB(or 3 channels) by specifing values to add/subtract.  
&nbsp;&nbsp;&nbsp;__Parameters (4):__
* RED / Ch1&nbsp;&nbsp;&nbsp;(From -100 to 100)&nbsp;&nbsp;&nbsp;- Default 0
* GREEN / Ch2&nbsp;&nbsp;&nbsp;(From -100 to 100)&nbsp;&nbsp;&nbsp;- Default 0
* BLUE / Ch3&nbsp;&nbsp;&nbsp;(From -100 to 100)&nbsp;&nbsp;&nbsp;- Default 0
* Do Clamp&nbsp;&nbsp;&nbsp;(ON/OFF)&nbsp;&nbsp;&nbsp;- Default OFF


Inputs: **3**&nbsp;&nbsp;&nbsp;[red ]&nbsp;&nbsp;&nbsp;[green ]&nbsp;&nbsp;&nbsp;[blue ]  
Outputs: **3**&nbsp;&nbsp;&nbsp;[R ]&nbsp;&nbsp;&nbsp;[G ]&nbsp;&nbsp;&nbsp;[B ]  
&nbsp;
### ![Image214](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/214.jpg)&nbsp;&nbsp;&nbsp;CLAMP
-214-&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
*Clamp between 2 values.*  
.  
&nbsp;&nbsp;&nbsp;__Parameters (3):__
* value FROM      &nbsp;&nbsp;&nbsp;(Integer)&nbsp;&nbsp;&nbsp;- Default 0
* value TO      &nbsp;&nbsp;&nbsp;(Integer)&nbsp;&nbsp;&nbsp;- Default 1000
* Outside &nbsp;&nbsp;&nbsp;(From -1 to 1000)&nbsp;&nbsp;&nbsp;- Default -1


Inputs: **1**&nbsp;&nbsp;&nbsp;[In]  
Outputs: **1**&nbsp;&nbsp;&nbsp;[Out]  
&nbsp;
### ![Image052](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/052.jpg)&nbsp;&nbsp;&nbsp;CLAMP01
-052-&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
*Clamp channel values between 0 and 1 - The Outputs of some modules can be outside of 0-1 range.*  
.  


Inputs: **1**&nbsp;&nbsp;&nbsp;[In]  
Outputs: **1**&nbsp;&nbsp;&nbsp;[Out]  
&nbsp;
### ![Image220](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/220.jpg)&nbsp;&nbsp;&nbsp;CLAMP3
-220-&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
*Clamp between 2 values (3 Channels).*  
.  
&nbsp;&nbsp;&nbsp;__Parameters (3):__
* value FROM      &nbsp;&nbsp;&nbsp;(Integer)&nbsp;&nbsp;&nbsp;- Default 0
* value TO      &nbsp;&nbsp;&nbsp;(Integer)&nbsp;&nbsp;&nbsp;- Default 1000
* Outside &nbsp;&nbsp;&nbsp;(From -1 to 1000)&nbsp;&nbsp;&nbsp;- Default -1


Inputs: **3**&nbsp;&nbsp;&nbsp;[I1]&nbsp;&nbsp;&nbsp;[I2]&nbsp;&nbsp;&nbsp;[I3]  
Outputs: **3**&nbsp;&nbsp;&nbsp;[O1]&nbsp;&nbsp;&nbsp;[O2]&nbsp;&nbsp;&nbsp;[O3]  
&nbsp;
### ![Image168](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/168.jpg)&nbsp;&nbsp;&nbsp;COLORMATRIX
-168-&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
*Color Matrix.*  
 .  
&nbsp;&nbsp;&nbsp;__Parameters (10):__
* Red > Red &nbsp;&nbsp;&nbsp;(From 0 to 1000)&nbsp;&nbsp;&nbsp;- Default 1000
* Red > Green &nbsp;&nbsp;&nbsp;(From 0 to 1000)&nbsp;&nbsp;&nbsp;- Default 0
* Red > Blu &nbsp;&nbsp;&nbsp;(From 0 to 1000)&nbsp;&nbsp;&nbsp;- Default 0
* Green > Red &nbsp;&nbsp;&nbsp;(From 0 to 1000)&nbsp;&nbsp;&nbsp;- Default 0
* Green > Green &nbsp;&nbsp;&nbsp;(From 0 to 1000)&nbsp;&nbsp;&nbsp;- Default 1000
* Green > Blu &nbsp;&nbsp;&nbsp;(From 0 to 1000)&nbsp;&nbsp;&nbsp;- Default 0
* Blu > Red &nbsp;&nbsp;&nbsp;(From 0 to 1000)&nbsp;&nbsp;&nbsp;- Default 0
* Blu > Green &nbsp;&nbsp;&nbsp;(From 0 to 1000)&nbsp;&nbsp;&nbsp;- Default 0
* Blu > Blu &nbsp;&nbsp;&nbsp;(From 0 to 1000)&nbsp;&nbsp;&nbsp;- Default 1000
* Normalize :&nbsp;&nbsp;&nbsp;Default [None]
  * None
  * Input
  * Output
  * Both


Inputs: **3**&nbsp;&nbsp;&nbsp;[in1]&nbsp;&nbsp;&nbsp;[in2]&nbsp;&nbsp;&nbsp;[in3]  
Outputs: **3**&nbsp;&nbsp;&nbsp;[out1]&nbsp;&nbsp;&nbsp;[out2]&nbsp;&nbsp;&nbsp;[out3]  
&nbsp;
### ![Image224](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/224.jpg)&nbsp;&nbsp;&nbsp;DCT
-224-&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
*Pure Discrete Cosine Transform.*  
.  


Inputs: **1**&nbsp;&nbsp;&nbsp;[In]  
Outputs: **1**&nbsp;&nbsp;&nbsp;[Out]  
&nbsp;
### ![Image046](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/046.jpg)&nbsp;&nbsp;&nbsp;EXP-LOG
-046-&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
*Perform Exp() or Log() function. More precisely: EXP=(Exp(X)-1)/(Exp(1)-1), LOG=Log(X*(Exp(1)-1)+1).*  
.  
&nbsp;&nbsp;&nbsp;__Parameters (1):__
* Exp or Log   :&nbsp;&nbsp;&nbsp;Default [Exp]
  * Exp
  * Log


Inputs: **1**&nbsp;&nbsp;&nbsp;[X]  
Outputs: **1**&nbsp;&nbsp;&nbsp;[Y]  
&nbsp;
### ![Image076](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/076.jpg)&nbsp;&nbsp;&nbsp;FORMULA
-076-&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
*Formula - Custom Formula ...*  
.  
&nbsp;&nbsp;&nbsp;__Parameters (1):__
* Formula&nbsp;&nbsp;&nbsp;- Default 0


Inputs: **1**&nbsp;&nbsp;&nbsp;[X]  
Outputs: **1**&nbsp;&nbsp;&nbsp;[Out]  
&nbsp;
### ![Image079](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/079.jpg)&nbsp;&nbsp;&nbsp;FORMULA2
-079-&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
*Formula2 - 2 inputs Custom Formula ...*  
.  
&nbsp;&nbsp;&nbsp;__Parameters (1):__
* Formula&nbsp;&nbsp;&nbsp;- Default 0


Inputs: **2**&nbsp;&nbsp;&nbsp;[Inp1 [X] ]&nbsp;&nbsp;&nbsp;[Inp2 [X2] ]  
Outputs: **1**&nbsp;&nbsp;&nbsp;[Out]  
&nbsp;
### ![Image080](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/080.jpg)&nbsp;&nbsp;&nbsp;FORMULA3
-080-&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
*Formula3 - 3 inputs Custom Formula ...*  
.  
&nbsp;&nbsp;&nbsp;__Parameters (1):__
* Formula&nbsp;&nbsp;&nbsp;- Default 0


Inputs: **3**&nbsp;&nbsp;&nbsp;[Inp1 [X] ]&nbsp;&nbsp;&nbsp;[Inp2 [X2] ]&nbsp;&nbsp;&nbsp;[Inp3 [X3] ]  
Outputs: **1**&nbsp;&nbsp;&nbsp;[Out]  
&nbsp;
### ![Image203](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/203.jpg)&nbsp;&nbsp;&nbsp;FORMURGB
-203-&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
*FormulaRGB - 3 inputs 3 Outputs Custom Formulas.*  
.  
&nbsp;&nbsp;&nbsp;__Parameters (3):__
* Formula&nbsp;&nbsp;&nbsp;- Default 0
* Formula&nbsp;&nbsp;&nbsp;- Default 0
* Formula&nbsp;&nbsp;&nbsp;- Default 0


Inputs: **3**&nbsp;&nbsp;&nbsp;[Inp1 [R] ]&nbsp;&nbsp;&nbsp;[Inp2 [G] ]&nbsp;&nbsp;&nbsp;[Inp3 [B] ]  
Outputs: **3**&nbsp;&nbsp;&nbsp;[Out [R]]&nbsp;&nbsp;&nbsp;[Out [G]]&nbsp;&nbsp;&nbsp;[Out [B]]  
&nbsp;
### ![Image227](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/227.jpg)&nbsp;&nbsp;&nbsp;GAIN
-227-&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
*Inigo Quilez Gain.*  
Remapping the unit interval into the unit interval by expanding the sides and compressing the center.
 This was a common function in RSL tutorials (the Renderman Shading Language). k=1 is the identity curve, k<1 produces the classic gain() shape, and k>1 produces "s" shaped curces. The curves are symmetric (and inverse) for k=a and k=1/a.  
&nbsp;&nbsp;&nbsp;__Parameters (3):__
* Power&nbsp;&nbsp;&nbsp;(Integer)&nbsp;&nbsp;&nbsp;- Default 100
* pass through&nbsp;&nbsp;&nbsp;(From 1 to 99)&nbsp;&nbsp;&nbsp;- Default 50
* Through Mean&nbsp;&nbsp;&nbsp;(ON/OFF)&nbsp;&nbsp;&nbsp;- Default OFF


Inputs: **1**&nbsp;&nbsp;&nbsp;[In]  
Outputs: **1**&nbsp;&nbsp;&nbsp;[Out]  


This works so:  
_**k**_ is the power and _**h**_ is the center (pass through)

`if X < h`  
![](https://latex.codecogs.com/png.latex?\large%20y=h*\left(\frac{1}{h}*x\right)^k ) 

`if X >= h`  
![](https://latex.codecogs.com/png.latex?\large%20y=1-(1-h)*\left(\frac{1}{(1-h)}*(1-x)\right)^k) 

The function always pass through point x = y = h

You can play with the graph of this function here: https://www.desmos.com/calculator/paecaxbh4v  
&nbsp;
### ![Image228](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/228.jpg)&nbsp;&nbsp;&nbsp;GAIN3
-228-&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
*Inigo Quilez Gain (3 Channels).*  
Remapping the unit interval into the unit interval by expanding the sides and compressing the center.
 This was a common function in RSL tutorials (the Renderman Shading Language). k=1 is the identity curve, k<1 produces the classic gain() shape, and k>1 produces "s" shaped curces. The curves are symmetric (and inverse) for k=a and k=1/a.  
&nbsp;&nbsp;&nbsp;__Parameters (3):__
* Power&nbsp;&nbsp;&nbsp;(Integer)&nbsp;&nbsp;&nbsp;- Default 100
* pass through&nbsp;&nbsp;&nbsp;(From 1 to 99)&nbsp;&nbsp;&nbsp;- Default 50
* Through Mean&nbsp;&nbsp;&nbsp;(ON/OFF)&nbsp;&nbsp;&nbsp;- Default OFF


Inputs: **3**&nbsp;&nbsp;&nbsp;[1]&nbsp;&nbsp;&nbsp;[2]&nbsp;&nbsp;&nbsp;[3]  
Outputs: **3**&nbsp;&nbsp;&nbsp;[1]&nbsp;&nbsp;&nbsp;[2]&nbsp;&nbsp;&nbsp;[3]  


Works the same as [GAIN](#GAIN) but on 3 channels.  
  
&nbsp;
### ![Image225](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/225.jpg)&nbsp;&nbsp;&nbsp;IDCT
-225-&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
*Pure Inverse Discrete Cosine Transform.*  
.  


Inputs: **1**&nbsp;&nbsp;&nbsp;[In]  
Outputs: **1**&nbsp;&nbsp;&nbsp;[Out]  
&nbsp;
### ![Image008](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/008.jpg)&nbsp;&nbsp;&nbsp;INVERT
-008-&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
*Invert a channel: Output = 1 - Input.*  
Just invert the input.  (Output = 1 - input , Eg : out = 1 - 0.2 = 0.8 ).  
&nbsp;&nbsp;&nbsp;__Parameters (1):__
* ByPass&nbsp;&nbsp;&nbsp;(ON/OFF)&nbsp;&nbsp;&nbsp;- Default OFF


Inputs: **1**&nbsp;&nbsp;&nbsp;[Input]  
Outputs: **1**&nbsp;&nbsp;&nbsp;[Output]  
&nbsp;
### ![Image200](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/200.jpg)&nbsp;&nbsp;&nbsp;INVERT3
-200-&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
*Invert 3 channels: Output = 1 - Input.*  
Just invert the input.  (Output = 1 - input , Eg : out = 1 - 0.2 = 0.8 ).  
&nbsp;&nbsp;&nbsp;__Parameters (1):__
* ByPass&nbsp;&nbsp;&nbsp;(ON/OFF)&nbsp;&nbsp;&nbsp;- Default OFF


Inputs: **3**&nbsp;&nbsp;&nbsp;[R]&nbsp;&nbsp;&nbsp;[G]&nbsp;&nbsp;&nbsp;[B]  
Outputs: **3**&nbsp;&nbsp;&nbsp;[R]&nbsp;&nbsp;&nbsp;[G]&nbsp;&nbsp;&nbsp;[B]  
&nbsp;
### ![Image229](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/229.jpg)&nbsp;&nbsp;&nbsp;LOCALGAIN
-229-&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
*Local (Inigo Quilez) Gain.*  
.  
&nbsp;&nbsp;&nbsp;__Parameters (2):__
* Power&nbsp;&nbsp;&nbsp;(Integer)&nbsp;&nbsp;&nbsp;- Default 100
* Local Size&nbsp;&nbsp;&nbsp;(From 1 to 100)&nbsp;&nbsp;&nbsp;- Default 25


Inputs: **1**&nbsp;&nbsp;&nbsp;[In]  
Outputs: **1**&nbsp;&nbsp;&nbsp;[Out]  


Works the same as [GAIN](#GAIN) but 'locally'.
  
&nbsp;
### ![Image230](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/230.jpg)&nbsp;&nbsp;&nbsp;LOCALGAIN3
-230-&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
*Local (Inigo Quilez) Gain   (3 Channels).*  
.  
&nbsp;&nbsp;&nbsp;__Parameters (2):__
* Power&nbsp;&nbsp;&nbsp;(Integer)&nbsp;&nbsp;&nbsp;- Default 100
* Local Size&nbsp;&nbsp;&nbsp;(From 1 to 100)&nbsp;&nbsp;&nbsp;- Default 25


Inputs: **3**&nbsp;&nbsp;&nbsp;[1]&nbsp;&nbsp;&nbsp;[2]&nbsp;&nbsp;&nbsp;[3]  
Outputs: **3**&nbsp;&nbsp;&nbsp;[1]&nbsp;&nbsp;&nbsp;[2]&nbsp;&nbsp;&nbsp;[3]  


Works the same as [GAIN](#GAIN) but 'locally' on 3 channels.
  
&nbsp;
### ![Image198](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/198.jpg)&nbsp;&nbsp;&nbsp;MEAN
-198-&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
*Arithmetic Harmonic Contraharmonic and Geometric mean.*  
    .  
&nbsp;&nbsp;&nbsp;__Parameters (4):__
* Radius&nbsp;&nbsp;&nbsp;(Integer)&nbsp;&nbsp;&nbsp;- Default 5
* Select mode      :&nbsp;&nbsp;&nbsp;Default [Arithmetic]
  * Arithmetic
  * Harmonic
  * Geometric
  * Contraharmonic
  * AlphaTrimmed
* Round&nbsp;&nbsp;&nbsp;(ON/OFF)&nbsp;&nbsp;&nbsp;- Default OFF
* Alpha trim&nbsp;&nbsp;&nbsp;(From 1 to 48)&nbsp;&nbsp;&nbsp;- Default 20


Inputs: **1**&nbsp;&nbsp;&nbsp;[In]  
Outputs: **1**&nbsp;&nbsp;&nbsp;[Out]  
&nbsp;
### ![Image199](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/199.jpg)&nbsp;&nbsp;&nbsp;MEAN3
-199-&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
*Arithmetic Harmonic Contraharmonic and Geometric mean.*  
    .  
&nbsp;&nbsp;&nbsp;__Parameters (3):__
* Radius&nbsp;&nbsp;&nbsp;(Integer)&nbsp;&nbsp;&nbsp;- Default 5
* Select mode      :&nbsp;&nbsp;&nbsp;Default [Arithmetic]
  * Arithmetic
  * Harmonic
  * Geometric
  * Contraharmonic
* Round&nbsp;&nbsp;&nbsp;(ON/OFF)&nbsp;&nbsp;&nbsp;- Default OFF


Inputs: **3**&nbsp;&nbsp;&nbsp;[R]&nbsp;&nbsp;&nbsp;[G]&nbsp;&nbsp;&nbsp;[B]  
Outputs: **3**&nbsp;&nbsp;&nbsp;[R]&nbsp;&nbsp;&nbsp;[G]&nbsp;&nbsp;&nbsp;[B]  
&nbsp;
### ![Image005](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/005.jpg)&nbsp;&nbsp;&nbsp;MUL
-005-&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
*multiply by a Value (base 0.5 means an X shift by -0.5).*  
This simply multiply the input by a given value. The Value is expressed in % , so 200 means multiply by 2.  
&nbsp;&nbsp;&nbsp;__Parameters (2):__
* Value/100 &nbsp;&nbsp;&nbsp;(Integer)&nbsp;&nbsp;&nbsp;- Default 100
* Based 0.5&nbsp;&nbsp;&nbsp;(ON/OFF)&nbsp;&nbsp;&nbsp;- Default OFF


Inputs: **1**&nbsp;&nbsp;&nbsp;[X]  
Outputs: **1**&nbsp;&nbsp;&nbsp;[Y]  
&nbsp;
### ![Image145](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/145.jpg)&nbsp;&nbsp;&nbsp;MUL3
-145-&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
*multiply 3 channels by a Value (base 0.5 means an X shift by -0.5).*  
This simply multiply the 3 input by 3 given values. The Values are expressed in % , so 200 means multiply by 2.  
&nbsp;&nbsp;&nbsp;__Parameters (4):__
* Ch1 Mul by XXX% &nbsp;&nbsp;&nbsp;(Integer)&nbsp;&nbsp;&nbsp;- Default 100
* Ch2 Mul by XXX% &nbsp;&nbsp;&nbsp;(Integer)&nbsp;&nbsp;&nbsp;- Default 100
* Ch3 Mul by XXX% &nbsp;&nbsp;&nbsp;(Integer)&nbsp;&nbsp;&nbsp;- Default 100
* Based 0.5&nbsp;&nbsp;&nbsp;(ON/OFF)&nbsp;&nbsp;&nbsp;- Default OFF


Inputs: **3**&nbsp;&nbsp;&nbsp;[X1]&nbsp;&nbsp;&nbsp;[X2]&nbsp;&nbsp;&nbsp;[X3]  
Outputs: **3**&nbsp;&nbsp;&nbsp;[Y1]&nbsp;&nbsp;&nbsp;[Y2]&nbsp;&nbsp;&nbsp;[Y3]  
&nbsp;
### ![Image031](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/031.jpg)&nbsp;&nbsp;&nbsp;POW
-031-&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
*Standard Power.*  
Standard Power. It can be used for forward/inverse Gamma correction. Or, using it with Saturation channel, saturate/desaturate in a manner similar to other softwares known clarity filter.  
&nbsp;&nbsp;&nbsp;__Parameters (2):__
* Value/100 &nbsp;&nbsp;&nbsp;(Integer)&nbsp;&nbsp;&nbsp;- Default 100
* Negative Inputs&nbsp;&nbsp;&nbsp;(ON/OFF)&nbsp;&nbsp;&nbsp;- Default OFF


Inputs: **1**&nbsp;&nbsp;&nbsp;[In]  
Outputs: **1**&nbsp;&nbsp;&nbsp;[Out]  
&nbsp;
### ![Image146](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/146.jpg)&nbsp;&nbsp;&nbsp;POW3
-146-&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
*Standard Power on 3 Channels.*  
Standard Power. It can be used for forward/inverse Gamma correction. Or, using it with Saturation channel, saturate/desaturate in a manner similar to other softwares known clarity filter.  
&nbsp;&nbsp;&nbsp;__Parameters (2):__
* Value/100 &nbsp;&nbsp;&nbsp;(Integer)&nbsp;&nbsp;&nbsp;- Default 100
* Negative Inputs&nbsp;&nbsp;&nbsp;(ON/OFF)&nbsp;&nbsp;&nbsp;- Default OFF


Inputs: **3**&nbsp;&nbsp;&nbsp;[1]&nbsp;&nbsp;&nbsp;[2]&nbsp;&nbsp;&nbsp;[3]  
Outputs: **3**&nbsp;&nbsp;&nbsp;[1]&nbsp;&nbsp;&nbsp;[2]&nbsp;&nbsp;&nbsp;[3]  
&nbsp;
### ![Image004](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/004.jpg)&nbsp;&nbsp;&nbsp;POWEX
-004-&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
*high values decrease contrast, Low Values Increase Contrast - Special Kind of Power function (see PDF).*  
This special Kind of power work so: It divide the input in Above 0.5 or mean and Below 0.5 or mean.
Then each part is consider as in a range 0-1 and the Power applied to Lower Part is the Inverse of the Power applied to higher part.
It is very useful to Increase values above 0.5/mean and decrease the values below this value.
Look PDF for a graph of this function.  
&nbsp;&nbsp;&nbsp;__Parameters (2):__
* Based on Mean&nbsp;&nbsp;&nbsp;(ON/OFF)&nbsp;&nbsp;&nbsp;- Default OFF
* Value/100 &nbsp;&nbsp;&nbsp;(Integer)&nbsp;&nbsp;&nbsp;- Default 100


Inputs: **1**&nbsp;&nbsp;&nbsp;[X]  
Outputs: **1**&nbsp;&nbsp;&nbsp;[Y]  


You can play with the graph of this function here: https://www.desmos.com/calculator/tltqysz0aa  
&nbsp;
### ![Image171](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/171.jpg)&nbsp;&nbsp;&nbsp;POWEX3
-171-&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
*high values decrease contrast, Low Values Increase Contrast - Special Kind of Power function (see PDF).*  
This special Kind of power work so: It divide the input in Above 0.5 or mean and Below 0.5 or mean.
Then each part is consider as in a range 0-1 and the Power applied to Lower Part is the Inverse of the Power applied to higher part.
It is very useful to Increase values above 0.5/mean and decrease the values below this value.
Look PDF for a graph of this function.  
&nbsp;&nbsp;&nbsp;__Parameters (2):__
* Mean point:&nbsp;&nbsp;&nbsp;Default [Per channel means]
  * 0.5
  * Global Mean
  * Per channel means
* Value/100 &nbsp;&nbsp;&nbsp;(Integer)&nbsp;&nbsp;&nbsp;- Default 100


Inputs: **3**&nbsp;&nbsp;&nbsp;[1]&nbsp;&nbsp;&nbsp;[2]&nbsp;&nbsp;&nbsp;[3]  
Outputs: **3**&nbsp;&nbsp;&nbsp;[1]&nbsp;&nbsp;&nbsp;[2]&nbsp;&nbsp;&nbsp;[3]  


You can play with the graph of this function here: https://www.desmos.com/calculator/tltqysz0aa  
&nbsp;
### ![Image207](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/207.jpg)&nbsp;&nbsp;&nbsp;SMOOTHMM
-207-&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
*Smooth Min/Max.*  
.  
&nbsp;&nbsp;&nbsp;__Parameters (1):__
* min <-> max &nbsp;&nbsp;&nbsp;(From -200 to 200)&nbsp;&nbsp;&nbsp;- Default -10


Inputs: **2**&nbsp;&nbsp;&nbsp;[1 ]&nbsp;&nbsp;&nbsp;[2 ]  
Outputs: **1**&nbsp;&nbsp;&nbsp;[Out ]  
&nbsp;
### ![Image033](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/033.jpg)&nbsp;&nbsp;&nbsp;SMOOTHSTP
-033-&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
*Smooth Step (Threshold).*  
Perform smoothStep look  C/C++ example at https://en.wikipedia.org/wiki/Smoothstep.
(It can be used as threshold).  
&nbsp;&nbsp;&nbsp;__Parameters (2):__
* To&nbsp;&nbsp;&nbsp;(From 0 to 1000)&nbsp;&nbsp;&nbsp;- Default 750
* From&nbsp;&nbsp;&nbsp;(From 0 to 1000)&nbsp;&nbsp;&nbsp;- Default 250


Inputs: **1**&nbsp;&nbsp;&nbsp;[X]  
Outputs: **1**&nbsp;&nbsp;&nbsp;[Y]  
&nbsp;
### ![Image102](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/102.jpg)&nbsp;&nbsp;&nbsp;STDDEV
-102-&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
*Standard Deviation.*  
.  
&nbsp;&nbsp;&nbsp;__Parameters (3):__
*     &nbsp;&nbsp;&nbsp;(Integer)&nbsp;&nbsp;&nbsp;- Default 5
* Mul Factor   &nbsp;&nbsp;&nbsp;(From 10 to 100)&nbsp;&nbsp;&nbsp;- Default 1
* Output Invert&nbsp;&nbsp;&nbsp;(ON/OFF)&nbsp;&nbsp;&nbsp;- Default OFF


Inputs: **1**&nbsp;&nbsp;&nbsp;[In]  
Outputs: **1**&nbsp;&nbsp;&nbsp;[out]  
&nbsp;
### ![Image103](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/103.jpg)&nbsp;&nbsp;&nbsp;STDDEV3
-103-&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
*Standard Deviation 3.*  
.  
&nbsp;&nbsp;&nbsp;__Parameters (3):__
*     &nbsp;&nbsp;&nbsp;(Integer)&nbsp;&nbsp;&nbsp;- Default 5
* Mul Factor   &nbsp;&nbsp;&nbsp;(From 10 to 100)&nbsp;&nbsp;&nbsp;- Default 1
* Output Invert&nbsp;&nbsp;&nbsp;(ON/OFF)&nbsp;&nbsp;&nbsp;- Default OFF


Inputs: **3**&nbsp;&nbsp;&nbsp;[red]&nbsp;&nbsp;&nbsp;[green]&nbsp;&nbsp;&nbsp;[blue]  
Outputs: **3**&nbsp;&nbsp;&nbsp;[red]&nbsp;&nbsp;&nbsp;[green]&nbsp;&nbsp;&nbsp;[blue]  
&nbsp;
### ![Image010](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/010.jpg)&nbsp;&nbsp;&nbsp;VALUE
-010-&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
*A constant Value (No input, only 1 output).*  
Just a constant value (a flat surface).  
&nbsp;&nbsp;&nbsp;__Parameters (1):__
* Constant Value /100 &nbsp;&nbsp;&nbsp;(Integer)&nbsp;&nbsp;&nbsp;- Default 100


Inputs: **0**  
Outputs: **1**&nbsp;&nbsp;&nbsp;[Constant]  
&nbsp;
### ![Image126](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/126.jpg)&nbsp;&nbsp;&nbsp;VALUE3
-126-&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
*3 constant Values (No input, only 3 outputs).*  
Just 3 constant values (3 flat surfaces).  
&nbsp;&nbsp;&nbsp;__Parameters (5):__
* Constant Value /100 &nbsp;&nbsp;&nbsp;(Integer)&nbsp;&nbsp;&nbsp;- Default 100
* Constant Value /100 &nbsp;&nbsp;&nbsp;(Integer)&nbsp;&nbsp;&nbsp;- Default 100
* Constant Value /100 &nbsp;&nbsp;&nbsp;(Integer)&nbsp;&nbsp;&nbsp;- Default 100
* Use below List&nbsp;&nbsp;&nbsp;(ON/OFF)&nbsp;&nbsp;&nbsp;- Default OFF
* Color List      :&nbsp;&nbsp;&nbsp;Default [aliceblue]
  * aliceblue
  * antiquewhite
  * aqua
  * aquamarine
  * azure
  * beige
  * bisque
  * black
  * blanchedalmond
  * blue
  * blueviolet
  * brown
  * burlywood
  * cadetblue
  * chartreuse
  * chocolate
  * coral
  * cornflowerblue
  * cornsilk
  * crimson
  * cyan
  * darkblue
  * darkcyan
  * darkgoldenrod
  * darkgray
  * darkgreen
  * darkgrey
  * darkkhaki
  * darkmagenta
  * darkolivegreen
  * darkorange
  * darkorchid
  * darkred
  * darksalmon
  * darkseagreen
  * darkslateblue
  * darkslategray
  * darkslategrey
  * darkturquoise
  * darkviolet
  * deeppink
  * deepskyblue
  * dimgray
  * dimgrey
  * dodgerblue
  * firebrick
  * floralwhite
  * forestgreen
  * fuchsia
  * gainsboro
  * ghostwhite
  * gold
  * goldenrod
  * gray
  * green
  * greenyellow
  * grey
  * honeydew
  * hotpink
  * indianred
  * indigo
  * ivory
  * khaki
  * lavender
  * lavenderblush
  * lawngreen
  * lemonchiffon
  * lightblue
  * lightcoral
  * lightcyan
  * lightgoldenrodyellow
  * lightgray
  * lightgreen
  * lightgrey
  * lightpink
  * lightsalmon
  * lightseagreen
  * lightskyblue
  * lightslategray
  * lightslategrey
  * lightsteelblue
  * lightyellow
  * lime
  * limegreen
  * linen
  * magenta
  * maroon
  * mediumaquamarine
  * mediumblue
  * mediumorchid
  * mediumpurple
  * mediumseagreen
  * mediumslateblue
  * mediumspringgreen
  * mediumturquoise
  * mediumvioletred
  * midnightblue
  * mintcream
  * mistyrose
  * moccasin
  * navajowhite
  * navy
  * oldlace
  * olive
  * olivedrab
  * orange
  * orangered
  * orchid
  * palegoldenrod
  * palegreen
  * palevioletred
  * papayawhip
  * peachpuff
  * peru
  * pink
  * plum
  * powderblue
  * purple
  * red
  * rosybrown
  * royalblue
  * saddlebrown
  * salmon
  * sandybrown
  * seagreen
  * seashell
  * sienna
  * silver
  * skyblue
  * slateblue
  * slategray
  * slategrey
  * snow
  * springgreen
  * steelblue
  * tan
  * teal
  * thistle
  * tomato
  * turquoise
  * violet
  * wheat
  * white
  * whitesmoke
  * yellow
  * yellowgreen


Inputs: **0**  
Outputs: **3**&nbsp;&nbsp;&nbsp;[K 1]&nbsp;&nbsp;&nbsp;[K 2]&nbsp;&nbsp;&nbsp;[K 3]  
***
# QUANTIZATION
&nbsp;
### ![Image016](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/016.jpg)&nbsp;&nbsp;&nbsp;K-MEAN1D
-016-&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
*Set N of Clusters.*  
Perform a K-Mean clusterization. Initial clusters are choosen in a way (not random) to have always the same output.  
&nbsp;&nbsp;&nbsp;__Parameters (1):__
* Clusters&nbsp;&nbsp;&nbsp;(Integer)&nbsp;&nbsp;&nbsp;- Default 2


Inputs: **1**&nbsp;&nbsp;&nbsp;[Input]  
Outputs: **1**&nbsp;&nbsp;&nbsp;[Output]  
&nbsp;
### ![Image017](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/017.jpg)&nbsp;&nbsp;&nbsp;K-MEAN2D
-017-&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
*Set N of Clusters.*  
Perform a 2D K-Mean clusterization. Initial clusters are choosen in a way (not random) to have always the same output.  
&nbsp;&nbsp;&nbsp;__Parameters (1):__
* Clusters&nbsp;&nbsp;&nbsp;(Integer)&nbsp;&nbsp;&nbsp;- Default 2


Inputs: **2**&nbsp;&nbsp;&nbsp;[Input 1]&nbsp;&nbsp;&nbsp;[Input 2]  
Outputs: **2**&nbsp;&nbsp;&nbsp;[Output 1]&nbsp;&nbsp;&nbsp;[Output 2]  
&nbsp;
### ![Image018](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/018.jpg)&nbsp;&nbsp;&nbsp;K-MEAN3D
-018-&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
*Set N of Clusters.*  
Perform a 3D K-Mean clusterization. Initial clusters are choosen in a way (not random) to have always the same output.  
&nbsp;&nbsp;&nbsp;__Parameters (1):__
* Clusters&nbsp;&nbsp;&nbsp;(Integer)&nbsp;&nbsp;&nbsp;- Default 2


Inputs: **3**&nbsp;&nbsp;&nbsp;[Input 1]&nbsp;&nbsp;&nbsp;[Input 2]&nbsp;&nbsp;&nbsp;[Input 3]  
Outputs: **3**&nbsp;&nbsp;&nbsp;[Output 1]&nbsp;&nbsp;&nbsp;[Output 2]&nbsp;&nbsp;&nbsp;[Output 3]  
&nbsp;
### ![Image190](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/190.jpg)&nbsp;&nbsp;&nbsp;QUANTGNG3
-190-&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
*Growning Neural Gas Quantization.*  
.  
&nbsp;&nbsp;&nbsp;__Parameters (1):__
* Levels&nbsp;&nbsp;&nbsp;(Integer)&nbsp;&nbsp;&nbsp;- Default 2


Inputs: **3**&nbsp;&nbsp;&nbsp;[R]&nbsp;&nbsp;&nbsp;[G]&nbsp;&nbsp;&nbsp;[B]  
Outputs: **3**&nbsp;&nbsp;&nbsp;[R]&nbsp;&nbsp;&nbsp;[G]&nbsp;&nbsp;&nbsp;[B]  
&nbsp;
### ![Image078](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/078.jpg)&nbsp;&nbsp;&nbsp;QUANTIZE
-078-&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
*Simple quantization.*  
.  
&nbsp;&nbsp;&nbsp;__Parameters (2):__
* N of segments (min=2)&nbsp;&nbsp;&nbsp;(Integer)&nbsp;&nbsp;&nbsp;- Default 2
* Method     :&nbsp;&nbsp;&nbsp;Default [Histogram Based]
  * Uniform
  * Histogram Based


Inputs: **1**&nbsp;&nbsp;&nbsp;[In]  
Outputs: **1**&nbsp;&nbsp;&nbsp;[Out]  
***
# UNCATEGORIZED
&nbsp;
### ![Image059](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/059.jpg)&nbsp;&nbsp;&nbsp;8COLORS
-059-&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
*Retro 8Colors style.*  
.  
&nbsp;&nbsp;&nbsp;__Parameters (2):__
* Dot Size&nbsp;&nbsp;&nbsp;(From 1 to 32)&nbsp;&nbsp;&nbsp;- Default 50
* Gap Size&nbsp;&nbsp;&nbsp;(From 0 to 16)&nbsp;&nbsp;&nbsp;- Default 50


Inputs: **3**&nbsp;&nbsp;&nbsp;[R]&nbsp;&nbsp;&nbsp;[G]&nbsp;&nbsp;&nbsp;[B]  
Outputs: **3**&nbsp;&nbsp;&nbsp;[R]&nbsp;&nbsp;&nbsp;[G]&nbsp;&nbsp;&nbsp;[B]  
&nbsp;
### ![Image174](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/174.jpg)&nbsp;&nbsp;&nbsp;AUS
-174-&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
*developing/testing pourpose  WIP! DO NOT USE!.*  
WIP do not use!!! .  


Inputs: **1**&nbsp;&nbsp;&nbsp;[in]  
Outputs: **2**&nbsp;&nbsp;&nbsp;[out]&nbsp;&nbsp;&nbsp;[]  
&nbsp;
### ![Image081](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/081.jpg)&nbsp;&nbsp;&nbsp;BCS
-081-&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
*Brightness Contrast Saturation  (RGB).*  
.  
&nbsp;&nbsp;&nbsp;__Parameters (3):__
* Brightness&nbsp;&nbsp;&nbsp;(From -100 to 100)&nbsp;&nbsp;&nbsp;- Default 0
* Contrast&nbsp;&nbsp;&nbsp;(From -100 to 100)&nbsp;&nbsp;&nbsp;- Default 0
* Saturation&nbsp;&nbsp;&nbsp;(From -100 to 200)&nbsp;&nbsp;&nbsp;- Default 0


Inputs: **3**&nbsp;&nbsp;&nbsp;[R]&nbsp;&nbsp;&nbsp;[G]&nbsp;&nbsp;&nbsp;[B]  
Outputs: **3**&nbsp;&nbsp;&nbsp;[R]&nbsp;&nbsp;&nbsp;[G]&nbsp;&nbsp;&nbsp;[B]  
&nbsp;
### ![Image034](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/034.jpg)&nbsp;&nbsp;&nbsp;BORDERS
-034-&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
*Darker Borders /  Vignetting.*  
A nice kind of Borders/Vignetting. It can be smoothed and Black/White.  
&nbsp;&nbsp;&nbsp;__Parameters (3):__
* Inner&nbsp;&nbsp;&nbsp;(From 1 to 100)&nbsp;&nbsp;&nbsp;- Default 60
* Outer&nbsp;&nbsp;&nbsp;(From 1 to 100)&nbsp;&nbsp;&nbsp;- Default 80
* Choose type  :&nbsp;&nbsp;&nbsp;Default [White]
  * Black
  * White


Inputs: **1**&nbsp;&nbsp;&nbsp;[In]  
Outputs: **1**&nbsp;&nbsp;&nbsp;[Out]  
&nbsp;
### ![Image130](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/130.jpg)&nbsp;&nbsp;&nbsp;CANNYEDGE
-130-&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
*Canny Edge Detector (WIP).*  
Standard Canny Edge Detector .  
&nbsp;&nbsp;&nbsp;__Parameters (4):__
* Blur &nbsp;&nbsp;&nbsp;(From 0 to 1000)&nbsp;&nbsp;&nbsp;- Default 0
* LOW Threshold&nbsp;&nbsp;&nbsp;(From 0 to 1000)&nbsp;&nbsp;&nbsp;- Default 0
* high Threshold&nbsp;&nbsp;&nbsp;(From 0 to 1000)&nbsp;&nbsp;&nbsp;- Default 0
* Invert&nbsp;&nbsp;&nbsp;(ON/OFF)&nbsp;&nbsp;&nbsp;- Default OFF


Inputs: **1**&nbsp;&nbsp;&nbsp;[In]  
Outputs: **1**&nbsp;&nbsp;&nbsp;[Out]  
&nbsp;
### ![Image022](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/022.jpg)&nbsp;&nbsp;&nbsp;CARTMEV2
-022-&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
*perform an Effect similar to LC (but separable) taken from an old program.*  
An effect ported from CartoonizeMe V2.0 (by MiorSoft). Try to see the results.  
&nbsp;&nbsp;&nbsp;__Parameters (3):__
* Amount&nbsp;&nbsp;&nbsp;(From 0 to 500)&nbsp;&nbsp;&nbsp;- Default 100
* Extra Iterations &nbsp;&nbsp;&nbsp;(Integer)&nbsp;&nbsp;&nbsp;- Default 0
* + Bilateral &nbsp;&nbsp;&nbsp;(ON/OFF)&nbsp;&nbsp;&nbsp;- Default OFF


Inputs: **1**&nbsp;&nbsp;&nbsp;[Input]  
Outputs: **1**&nbsp;&nbsp;&nbsp;[Output]  
&nbsp;
### ![Image173](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/173.jpg)&nbsp;&nbsp;&nbsp;CORNERS
-173-&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
*SUSAN corners detection.*  
.  
&nbsp;&nbsp;&nbsp;__Parameters (2):__
* Algorithm:&nbsp;&nbsp;&nbsp;Default [SUSAN]
  * SUSAN
* Diff.Threshold &nbsp;&nbsp;&nbsp;(From 1 to 99)&nbsp;&nbsp;&nbsp;- Default 10


Inputs: **1**&nbsp;&nbsp;&nbsp;[in]  
Outputs: **1**&nbsp;&nbsp;&nbsp;[out]  
&nbsp;
### ![Image024](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/024.jpg)&nbsp;&nbsp;&nbsp;DCT-BP
-024-&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
*EXPERIMENTAL Discrete Cosine Transform Band Pass.*  
This is an interesting experimental  Discrete Cosine Transform Band Pass/cut. It can be used to extract only some ''Frequencies'' from the input.  
&nbsp;&nbsp;&nbsp;__Parameters (6):__
* Pass Band or Cut Band:&nbsp;&nbsp;&nbsp;Default [Pass]
  * Pass
  * Cut
* Peak&nbsp;&nbsp;&nbsp;(From 0 to 1000)&nbsp;&nbsp;&nbsp;- Default 500
* Low&nbsp;&nbsp;&nbsp;(From -1 to 1000)&nbsp;&nbsp;&nbsp;- Default 0
* High&nbsp;&nbsp;&nbsp;(From 0 to 1001)&nbsp;&nbsp;&nbsp;- Default 700
* Base Mode 

KEEP BASE = No overall luminance change 
NO BASE = Positve and negative output values 
HALF = Halftone Overall luminance value 
:&nbsp;&nbsp;&nbsp;Default [Keep Base]
  * Keep Base
  * No Base
  * 0.5 (Half)
* Amplify&nbsp;&nbsp;&nbsp;(From 100 to 400)&nbsp;&nbsp;&nbsp;- Default 200


Inputs: **1**&nbsp;&nbsp;&nbsp;[in]  
Outputs: **1**&nbsp;&nbsp;&nbsp;[out]  
&nbsp;
### ![Image164](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/164.jpg)&nbsp;&nbsp;&nbsp;DCTEQU
-164-&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
*Discrete Cosine Transform Equalizer.*  
 .  
&nbsp;&nbsp;&nbsp;__Parameters (10):__
* 0/8 (000)&nbsp;&nbsp;&nbsp;(From 0 to 2000)&nbsp;&nbsp;&nbsp;- Default 1000
* 1/8 (125)&nbsp;&nbsp;&nbsp;(From 0 to 2000)&nbsp;&nbsp;&nbsp;- Default 1000
* 2/8 (250)&nbsp;&nbsp;&nbsp;(From 0 to 2000)&nbsp;&nbsp;&nbsp;- Default 1000
* 3/8 (375)&nbsp;&nbsp;&nbsp;(From 0 to 2000)&nbsp;&nbsp;&nbsp;- Default 1000
* 4/8 (500)&nbsp;&nbsp;&nbsp;(From 0 to 2000)&nbsp;&nbsp;&nbsp;- Default 1000
* 5/8 (625)&nbsp;&nbsp;&nbsp;(From 0 to 2000)&nbsp;&nbsp;&nbsp;- Default 1000
* 6/8 (750)&nbsp;&nbsp;&nbsp;(From 0 to 2000)&nbsp;&nbsp;&nbsp;- Default 1000
* 7/8 (875)&nbsp;&nbsp;&nbsp;(From 0 to 2000)&nbsp;&nbsp;&nbsp;- Default 1000
* 8/8 (1000)&nbsp;&nbsp;&nbsp;(From 0 to 2000)&nbsp;&nbsp;&nbsp;- Default 1000
* Keep Base&nbsp;&nbsp;&nbsp;(ON/OFF)&nbsp;&nbsp;&nbsp;- Default ON


Inputs: **1**&nbsp;&nbsp;&nbsp;[In]  
Outputs: **1**&nbsp;&nbsp;&nbsp;[Out]  
&nbsp;
### ![Image082](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/082.jpg)&nbsp;&nbsp;&nbsp;DCTFX
-082-&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
*EXPERIMENTAL Discrete Cosine Transform FX.*  
.  
&nbsp;&nbsp;&nbsp;__Parameters (1):__
* Angle&nbsp;&nbsp;&nbsp;(From -25 to 25)&nbsp;&nbsp;&nbsp;- Default 0


Inputs: **1**&nbsp;&nbsp;&nbsp;[in]  
Outputs: **1**&nbsp;&nbsp;&nbsp;[out]  
&nbsp;
### ![Image097](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/097.jpg)&nbsp;&nbsp;&nbsp;DIFFUSION
-097-&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
*Iso/Anisotropic Diffusion.*  
.  
&nbsp;&nbsp;&nbsp;__Parameters (4):__
* Radius &nbsp;&nbsp;&nbsp;(Integer)&nbsp;&nbsp;&nbsp;- Default 1
* Resistence&nbsp;&nbsp;&nbsp;(From 1 to 500)&nbsp;&nbsp;&nbsp;- Default 1
* Extra Iterations&nbsp;&nbsp;&nbsp;(Integer)&nbsp;&nbsp;&nbsp;- Default 0
* Anisotropy Mode     :&nbsp;&nbsp;&nbsp;Default [Simplified]
  * None
  * Simplified
  * Advanced(E)
  * Advanced(B)


Inputs: **1**&nbsp;&nbsp;&nbsp;[in]  
Outputs: **1**&nbsp;&nbsp;&nbsp;[out]  
&nbsp;
### ![Image147](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/147.jpg)&nbsp;&nbsp;&nbsp;DISPARITY
-147-&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
*Disparity Map WIP.*  
.  
&nbsp;&nbsp;&nbsp;__Parameters (1):__
* Radius&nbsp;&nbsp;&nbsp;(Integer)&nbsp;&nbsp;&nbsp;- Default 4


Inputs: **2**&nbsp;&nbsp;&nbsp;[1]&nbsp;&nbsp;&nbsp;[2]  
Outputs: **1**&nbsp;&nbsp;&nbsp;[Out]  
&nbsp;
### ![Image035](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/035.jpg)&nbsp;&nbsp;&nbsp;DISTORTION
-035-&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
*DISTORT, a set of spatial Deform algorithm (Rotate Too).*  
Wide range of distortion functions. .  
&nbsp;&nbsp;&nbsp;__Parameters (5):__
* Deform Mode  (# = N of Parameters used)   :&nbsp;&nbsp;&nbsp;Default [FishEye]
  * Pinch
  * FishEye
  * Sin Radial
  * Radius to Power #
  * Sin Cartesian
  * Sqr Cartesian
  * ArcSin Cartesian
  * (1-ar^2) Cart.#
  * LENS #
  * Log # #
  * 3rd Ord.Poly.###
  * WideAngle #
  * Rotate #
  * Swirl1 #
  * Swirl2 #
* Param1&nbsp;&nbsp;&nbsp;(From 1 to 200)&nbsp;&nbsp;&nbsp;- Default 50
* Param2&nbsp;&nbsp;&nbsp;(From 1 to 100)&nbsp;&nbsp;&nbsp;- Default 50
* Param3&nbsp;&nbsp;&nbsp;(From 1 to 100)&nbsp;&nbsp;&nbsp;- Default 50
* Antialiased&nbsp;&nbsp;&nbsp;(ON/OFF)&nbsp;&nbsp;&nbsp;- Default OFF


Inputs: **1**&nbsp;&nbsp;&nbsp;[In]  
Outputs: **1**&nbsp;&nbsp;&nbsp;[Out]  
&nbsp;
### ![Image030](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/030.jpg)&nbsp;&nbsp;&nbsp;DITHERING
-030-&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
*Error Diffusion Dithering.*  
Error Diffusion Dithering.  
&nbsp;&nbsp;&nbsp;__Parameters (1):__
* Dither Algorithm:&nbsp;&nbsp;&nbsp;Default [jarvis]
  * floyd-steinberg
  * jarvis
  * stucki
  * atkinson
  * sierra
  * RobertoMior


Inputs: **1**&nbsp;&nbsp;&nbsp;[In]  
Outputs: **1**&nbsp;&nbsp;&nbsp;[Out]  
&nbsp;
### ![Image028](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/028.jpg)&nbsp;&nbsp;&nbsp;DOG
-028-&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
*Difference of Gaussians  (R2=R*2).*  
Perform the Difference of Gaussians. This is an approximation of the Laplacian of Gaussian. It detect Edges.  
&nbsp;&nbsp;&nbsp;__Parameters (6):__
* Radius&nbsp;&nbsp;&nbsp;(Integer)&nbsp;&nbsp;&nbsp;- Default 2
* multiply Output&nbsp;&nbsp;&nbsp;(From 100 to 5000)&nbsp;&nbsp;&nbsp;- Default 100
* Output Part:&nbsp;&nbsp;&nbsp;Default [Both (+0.5)]
  * Both (+0.5)
  * Positive
  * Negative
  * ABS
  * Both (+/-)
* R Cents&nbsp;&nbsp;&nbsp;(From 0 to 99)&nbsp;&nbsp;&nbsp;- Default 0
* Invert output&nbsp;&nbsp;&nbsp;(ON/OFF)&nbsp;&nbsp;&nbsp;- Default OFF
* R Ratio%&nbsp;&nbsp;&nbsp;(From 10 to 1000)&nbsp;&nbsp;&nbsp;- Default 200


Inputs: **1**&nbsp;&nbsp;&nbsp;[in]  
Outputs: **1**&nbsp;&nbsp;&nbsp;[out]  
&nbsp;
### ![Image036](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/036.jpg)&nbsp;&nbsp;&nbsp;DOGBYF
-036-&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
*Flow based DoG (Difference of Gaussians).*  
Flow Based Difference of gaussians. Similar to DoG, but more coherent with pixels flow angles. Also called 'Coherent Line Drawing'.  
&nbsp;&nbsp;&nbsp;__Parameters (6):__
* Radius&nbsp;&nbsp;&nbsp;(Integer)&nbsp;&nbsp;&nbsp;- Default 3
* R Cents&nbsp;&nbsp;&nbsp;(From 0 to 99)&nbsp;&nbsp;&nbsp;- Default 0
* Length Mul&nbsp;&nbsp;&nbsp;(From 100 to 999)&nbsp;&nbsp;&nbsp;- Default 100
* multiply Output&nbsp;&nbsp;&nbsp;(From 100 to 5000)&nbsp;&nbsp;&nbsp;- Default 300
* Output Part:&nbsp;&nbsp;&nbsp;Default [Both (+0.5)]
  * Both (+0.5)
  * Positive
  * Negative
  * ABS
  * Both (+/-)
* Invert output&nbsp;&nbsp;&nbsp;(ON/OFF)&nbsp;&nbsp;&nbsp;- Default OFF


Inputs: **1**&nbsp;&nbsp;&nbsp;[In]  
Outputs: **1**&nbsp;&nbsp;&nbsp;[Out]  
&nbsp;
### ![Image243](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/243.jpg)&nbsp;&nbsp;&nbsp;DROSTE
-243-&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
*WIP! Effect of a picture recursively appearing within itself, in a place where a similar picture would realistically be expected to appear.*  
.  
&nbsp;&nbsp;&nbsp;__Parameters (2):__
* Ratio %&nbsp;&nbsp;&nbsp;(From 110 to 1000)&nbsp;&nbsp;&nbsp;- Default 200
* Zero Angle&nbsp;&nbsp;&nbsp;(ON/OFF)&nbsp;&nbsp;&nbsp;- Default OFF


Inputs: **3**&nbsp;&nbsp;&nbsp;[R]&nbsp;&nbsp;&nbsp;[G]&nbsp;&nbsp;&nbsp;[B]  
Outputs: **3**&nbsp;&nbsp;&nbsp;[R]&nbsp;&nbsp;&nbsp;[G]&nbsp;&nbsp;&nbsp;[B]  
&nbsp;
### ![Image131](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/131.jpg)&nbsp;&nbsp;&nbsp;EDGES
-131-&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
*Edges detector (Sobel Magnitude).*  
Detect edges usging 5x5 sobel magnitude.  
&nbsp;&nbsp;&nbsp;__Parameters (3):__
* Blur &nbsp;&nbsp;&nbsp;(From 0 to 5000)&nbsp;&nbsp;&nbsp;- Default 0
* Invert&nbsp;&nbsp;&nbsp;(ON/OFF)&nbsp;&nbsp;&nbsp;- Default OFF
* Do Not Strecth&nbsp;&nbsp;&nbsp;(ON/OFF)&nbsp;&nbsp;&nbsp;- Default OFF


Inputs: **1**&nbsp;&nbsp;&nbsp;[In]  
Outputs: **1**&nbsp;&nbsp;&nbsp;[Out]  
&nbsp;
### ![Image092](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/092.jpg)&nbsp;&nbsp;&nbsp;EXPER1
-092-&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
*DO NOT USE!!! WIP.*  
.  


Inputs: **1**&nbsp;&nbsp;&nbsp;[in]  
Outputs: **3**&nbsp;&nbsp;&nbsp;[out]&nbsp;&nbsp;&nbsp;[]&nbsp;&nbsp;&nbsp;[]  
&nbsp;
### ![Image023](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/023.jpg)&nbsp;&nbsp;&nbsp;FAKEHDR
-023-&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
*HDR tone Mapping. VERY SLOW. Deprecated. Instead use 'tonemap' module.*  
This is a simple fake HDR. I suggest to use ''Incremental Radius'' Setting (Better quality and no need to use parameters Radius and Extra Iterations).  
&nbsp;&nbsp;&nbsp;__Parameters (6):__
* Radius&nbsp;&nbsp;&nbsp;(Integer)&nbsp;&nbsp;&nbsp;- Default 2
* Range&nbsp;&nbsp;&nbsp;(From 0 to 200)&nbsp;&nbsp;&nbsp;- Default 50
* Extra Iterations &nbsp;&nbsp;&nbsp;(Integer)&nbsp;&nbsp;&nbsp;- Default 0
* Amount&nbsp;&nbsp;&nbsp;(From 0 to 800)&nbsp;&nbsp;&nbsp;- Default 100
* Flatness&nbsp;&nbsp;&nbsp;(From 0 to 800)&nbsp;&nbsp;&nbsp;- Default 100
* Radius Mode
-Fixed: All params are used
-Incremental: Radius and Iterations are Unused  :&nbsp;&nbsp;&nbsp;Default [Fixed Radius]
  * Fixed Radius
  * Incremental Radius


Inputs: **1**&nbsp;&nbsp;&nbsp;[Input]  
Outputs: **1**&nbsp;&nbsp;&nbsp;[Output]  
&nbsp;
### ![Image098](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/098.jpg)&nbsp;&nbsp;&nbsp;FAKEHDR2
-098-&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
*Fake HDR2 Experimental  DEPRECATED:  use 'tonemap' module instread.*  
.  
&nbsp;&nbsp;&nbsp;__Parameters (3):__
* Max Radius&nbsp;&nbsp;&nbsp;(From 1 to 100)&nbsp;&nbsp;&nbsp;- Default 1
* Strength&nbsp;&nbsp;&nbsp;(From 1 to 100)&nbsp;&nbsp;&nbsp;- Default 1
* BASE&nbsp;&nbsp;&nbsp;(From 1 to 100)&nbsp;&nbsp;&nbsp;- Default 1


Inputs: **1**&nbsp;&nbsp;&nbsp;[in]  
Outputs: **1**&nbsp;&nbsp;&nbsp;[out]  
&nbsp;
### ![Image109](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/109.jpg)&nbsp;&nbsp;&nbsp;FAKEHDR3
-109-&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
*Fake Hdr Durand (Known as ToneMap Durand)  DEPRECATED:  use 'tonemap' module instread.*  
.  
&nbsp;&nbsp;&nbsp;__Parameters (2):__
* Strenght&nbsp;&nbsp;&nbsp;(From 1 to 100)&nbsp;&nbsp;&nbsp;- Default 10
* Base&nbsp;&nbsp;&nbsp;(From 0 to 100)&nbsp;&nbsp;&nbsp;- Default 50


Inputs: **1**&nbsp;&nbsp;&nbsp;[in]  
Outputs: **1**&nbsp;&nbsp;&nbsp;[out]  
&nbsp;
### ![Image106](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/106.jpg)&nbsp;&nbsp;&nbsp;FFTTEST
-106-&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
*EXPERIMENTAL fft Not Ready!.*  
.  
&nbsp;&nbsp;&nbsp;__Parameters (1):__
* Rad 2^...   &nbsp;&nbsp;&nbsp;(From 1 to 8)&nbsp;&nbsp;&nbsp;- Default 1


Inputs: **1**&nbsp;&nbsp;&nbsp;[in]  
Outputs: **1**&nbsp;&nbsp;&nbsp;[out]  
&nbsp;
### ![Image069](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/069.jpg)&nbsp;&nbsp;&nbsp;FLIP
-069-&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
*Horizontal Vertical & Both Flip/Mirror.*  
.  
&nbsp;&nbsp;&nbsp;__Parameters (1):__
* Flip Mode    :&nbsp;&nbsp;&nbsp;Default [Vertical]
  * Horizontal
  * Vertical
  * Both


Inputs: **1**&nbsp;&nbsp;&nbsp;[In]  
Outputs: **1**&nbsp;&nbsp;&nbsp;[Out]  
&nbsp;
### ![Image070](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/070.jpg)&nbsp;&nbsp;&nbsp;FLIP3
-070-&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
*Horizontal Vertical & Both Flip/Mirror.*  
.  
&nbsp;&nbsp;&nbsp;__Parameters (1):__
* Flip Mode    :&nbsp;&nbsp;&nbsp;Default [Vertical]
  * Horizontal
  * Vertical
  * Both


Inputs: **3**&nbsp;&nbsp;&nbsp;[1]&nbsp;&nbsp;&nbsp;[2]&nbsp;&nbsp;&nbsp;[3]  
Outputs: **3**&nbsp;&nbsp;&nbsp;[1]&nbsp;&nbsp;&nbsp;[2]&nbsp;&nbsp;&nbsp;[3]  
&nbsp;
### ![Image172](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/172.jpg)&nbsp;&nbsp;&nbsp;FLOW2
-172-&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
*Calc Gradient Flow - Outputs 1-Magnitude, 2-Angle (Range 0-1).*  
This compute for the given input the Angle and Magnitude of the pixels Flow. .  
&nbsp;&nbsp;&nbsp;__Parameters (1):__
* Smooth Kernel&nbsp;&nbsp;&nbsp;(Integer)&nbsp;&nbsp;&nbsp;- Default 5


Inputs: **1**&nbsp;&nbsp;&nbsp;[Input]  
Outputs: **2**&nbsp;&nbsp;&nbsp;[Magnitude]&nbsp;&nbsp;&nbsp;[Angle]  
&nbsp;
### ![Image196](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/196.jpg)&nbsp;&nbsp;&nbsp;FLOWEX
-196-&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
*EXPERIMENTAL DO NOT USE ! Extended FLOW.*  
.  


Inputs: **1**&nbsp;&nbsp;&nbsp;[in]  
Outputs: **4**&nbsp;&nbsp;&nbsp;[Mag]&nbsp;&nbsp;&nbsp;[Ang]&nbsp;&nbsp;&nbsp;[Dx]&nbsp;&nbsp;&nbsp;[Dy]  
&nbsp;
### ![Image072](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/072.jpg)&nbsp;&nbsp;&nbsp;GLASS
-072-&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
*Glass effect (1 Channel).*  
.  
&nbsp;&nbsp;&nbsp;__Parameters (3):__
* Size  &nbsp;&nbsp;&nbsp;(Integer)&nbsp;&nbsp;&nbsp;- Default 1
* Style     :&nbsp;&nbsp;&nbsp;Default [Diamond]
  * Square
  * Diamond
  * Diamond2
  * Diamond3
* Antialiased &nbsp;&nbsp;&nbsp;(ON/OFF)&nbsp;&nbsp;&nbsp;- Default OFF


Inputs: **1**&nbsp;&nbsp;&nbsp;[In]  
Outputs: **1**&nbsp;&nbsp;&nbsp;[Out]  
&nbsp;
### ![Image073](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/073.jpg)&nbsp;&nbsp;&nbsp;GLASS3
-073-&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
*Glass effect (3 Channels).*  
.  
&nbsp;&nbsp;&nbsp;__Parameters (3):__
* Size  &nbsp;&nbsp;&nbsp;(Integer)&nbsp;&nbsp;&nbsp;- Default 1
* Style     :&nbsp;&nbsp;&nbsp;Default [Diamond]
  * Square
  * Diamond
  * Diamond2
  * Diamond3
* Antialiased &nbsp;&nbsp;&nbsp;(ON/OFF)&nbsp;&nbsp;&nbsp;- Default OFF


Inputs: **3**&nbsp;&nbsp;&nbsp;[1]&nbsp;&nbsp;&nbsp;[2]&nbsp;&nbsp;&nbsp;[3]  
Outputs: **3**&nbsp;&nbsp;&nbsp;[1]&nbsp;&nbsp;&nbsp;[2]&nbsp;&nbsp;&nbsp;[3]  
&nbsp;
### ![Image048](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/048.jpg)&nbsp;&nbsp;&nbsp;GLOW
-048-&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
*Glow Effect [Look projects 'Glow Constructed...' ] (also colled specular Bloom).*  
.  
&nbsp;&nbsp;&nbsp;__Parameters (3):__
* Radius  &nbsp;&nbsp;&nbsp;(Integer)&nbsp;&nbsp;&nbsp;- Default 1
* Amount&nbsp;&nbsp;&nbsp;(From 25 to 200)&nbsp;&nbsp;&nbsp;- Default 25
* Threshold&nbsp;&nbsp;&nbsp;(From 50 to 100)&nbsp;&nbsp;&nbsp;- Default 0


Inputs: **1**&nbsp;&nbsp;&nbsp;[In]  
Outputs: **1**&nbsp;&nbsp;&nbsp;[Out]  
&nbsp;
### ![Image086](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/086.jpg)&nbsp;&nbsp;&nbsp;HALFTONE
-086-&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
*Halftone.*  
.  
&nbsp;&nbsp;&nbsp;__Parameters (3):__
* Size&nbsp;&nbsp;&nbsp;(From 30 to 150)&nbsp;&nbsp;&nbsp;- Default 0
* Dot Mode     :&nbsp;&nbsp;&nbsp;Default [White Rounded]
  * Black Rounded
  * White Rounded
  * Black Box
  * Box 2
  * Leaf
* Angle&nbsp;&nbsp;&nbsp;(From 0 to 180)&nbsp;&nbsp;&nbsp;- Default 0


Inputs: **1**&nbsp;&nbsp;&nbsp;[in]  
Outputs: **1**&nbsp;&nbsp;&nbsp;[out]  
&nbsp;
### ![Image053](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/053.jpg)&nbsp;&nbsp;&nbsp;HATCHING
-053-&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
*Hatching-Stipple  - Still developing.*  
.  
&nbsp;&nbsp;&nbsp;__Parameters (3):__
* Size &nbsp;&nbsp;&nbsp;(From 40 to 100)&nbsp;&nbsp;&nbsp;- Default 60
* Iterations &nbsp;&nbsp;&nbsp;(From 1 to 200)&nbsp;&nbsp;&nbsp;- Default 50
* Previous State&nbsp;&nbsp;&nbsp;(ON/OFF)&nbsp;&nbsp;&nbsp;- Default OFF


Inputs: **1**&nbsp;&nbsp;&nbsp;[In]  
Outputs: **1**&nbsp;&nbsp;&nbsp;[Out]  
&nbsp;
### ![Image120](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/120.jpg)&nbsp;&nbsp;&nbsp;HAZE
-120-&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
*Create Haze.*  
.  
&nbsp;&nbsp;&nbsp;__Parameters (5):__
*  RED  &nbsp;&nbsp;&nbsp;(From 0 to 255)&nbsp;&nbsp;&nbsp;- Default 0
*  GREEN  &nbsp;&nbsp;&nbsp;(From 0 to 255)&nbsp;&nbsp;&nbsp;- Default 0
*  BLUE  &nbsp;&nbsp;&nbsp;(From 0 to 255)&nbsp;&nbsp;&nbsp;- Default 0
* Slope&nbsp;&nbsp;&nbsp;(From -100 to 100)&nbsp;&nbsp;&nbsp;- Default 0
* Distance&nbsp;&nbsp;&nbsp;(From -100 to 100)&nbsp;&nbsp;&nbsp;- Default 0


Inputs: **3**&nbsp;&nbsp;&nbsp;[R]&nbsp;&nbsp;&nbsp;[G]&nbsp;&nbsp;&nbsp;[B]  
Outputs: **3**&nbsp;&nbsp;&nbsp;[R]&nbsp;&nbsp;&nbsp;[G]&nbsp;&nbsp;&nbsp;[B]  
&nbsp;
### ![Image158](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/158.jpg)&nbsp;&nbsp;&nbsp;HEATMAP
-158-&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
*Garyscale to HeatMap.*  
.  


Inputs: **1**&nbsp;&nbsp;&nbsp;[Gray]  
Outputs: **3**&nbsp;&nbsp;&nbsp;[R]&nbsp;&nbsp;&nbsp;[G]&nbsp;&nbsp;&nbsp;[B]  
&nbsp;
### ![Image074](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/074.jpg)&nbsp;&nbsp;&nbsp;HMAPD
-074-&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
*Height Map Deform. Deform by Heightmap (4th input as heightmap).*  
Look at HMD07Self.txt, HMD07Self2.txt Flow-projects.  
&nbsp;&nbsp;&nbsp;__Parameters (2):__
* Amount  &nbsp;&nbsp;&nbsp;(Integer)&nbsp;&nbsp;&nbsp;- Default 1
* Antialiased &nbsp;&nbsp;&nbsp;(ON/OFF)&nbsp;&nbsp;&nbsp;- Default OFF


Inputs: **4**&nbsp;&nbsp;&nbsp;[1]&nbsp;&nbsp;&nbsp;[2]&nbsp;&nbsp;&nbsp;[3]&nbsp;&nbsp;&nbsp;[HeightMap]  
Outputs: **3**&nbsp;&nbsp;&nbsp;[1]&nbsp;&nbsp;&nbsp;[2]&nbsp;&nbsp;&nbsp;[3]  
&nbsp;
### ![Image049](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/049.jpg)&nbsp;&nbsp;&nbsp;LCD-DISP
-049-&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
*LCD Display Effect.*  
Old calculator LCD display effect...  
&nbsp;&nbsp;&nbsp;__Parameters (2):__
* Dot Size (8)&nbsp;&nbsp;&nbsp;(Integer)&nbsp;&nbsp;&nbsp;- Default 8
* Threshold&nbsp;&nbsp;&nbsp;(From 0 to 100)&nbsp;&nbsp;&nbsp;- Default 50


Inputs: **3**&nbsp;&nbsp;&nbsp;[In]&nbsp;&nbsp;&nbsp;[]&nbsp;&nbsp;&nbsp;[]  
Outputs: **3**&nbsp;&nbsp;&nbsp;[Out]&nbsp;&nbsp;&nbsp;[]&nbsp;&nbsp;&nbsp;[]  
&nbsp;
### ![Image124](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/124.jpg)&nbsp;&nbsp;&nbsp;MORPHO
-124-&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
*Morphology.*  
.  
&nbsp;&nbsp;&nbsp;__Parameters (3):__
* Morphology operation    :&nbsp;&nbsp;&nbsp;Default [Erosion]
  * Erosion
  * Dilation
  * Opening
  * Closing
* Radius&nbsp;&nbsp;&nbsp;(From 0 to 25)&nbsp;&nbsp;&nbsp;- Default 0
* Extra Iterations&nbsp;&nbsp;&nbsp;(Integer)&nbsp;&nbsp;&nbsp;- Default 0


Inputs: **1**&nbsp;&nbsp;&nbsp;[in]  
Outputs: **1**&nbsp;&nbsp;&nbsp;[out]  
&nbsp;
### ![Image038](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/038.jpg)&nbsp;&nbsp;&nbsp;NOISE
-038-&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
*NOISE - Fractional Brownian Motion.*  
.  
&nbsp;&nbsp;&nbsp;__Parameters (1):__
* Frequency&nbsp;&nbsp;&nbsp;(From 5 to 3000)&nbsp;&nbsp;&nbsp;- Default 100


Inputs: **0**  
Outputs: **1**&nbsp;&nbsp;&nbsp;[Out]  
&nbsp;
### ![Image116](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/116.jpg)&nbsp;&nbsp;&nbsp;NOISE2
-116-&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
*Noise 2nd -  Generate Noise tweaking 3 layers parameter.*  
.  
&nbsp;&nbsp;&nbsp;__Parameters (8):__
* Frequency&nbsp;&nbsp;&nbsp;(From 0 to 99)&nbsp;&nbsp;&nbsp;- Default 85
* Amplitude&nbsp;&nbsp;&nbsp;(From 0 to 100)&nbsp;&nbsp;&nbsp;- Default 100
* Frequency&nbsp;&nbsp;&nbsp;(From 0 to 99)&nbsp;&nbsp;&nbsp;- Default 85
* Amplitude&nbsp;&nbsp;&nbsp;(From 0 to 100)&nbsp;&nbsp;&nbsp;- Default 50
* Frequency&nbsp;&nbsp;&nbsp;(From 0 to 99)&nbsp;&nbsp;&nbsp;- Default 90
* Amplitude&nbsp;&nbsp;&nbsp;(From 0 to 100)&nbsp;&nbsp;&nbsp;- Default 0
* Presence&nbsp;&nbsp;&nbsp;(From 1 to 100)&nbsp;&nbsp;&nbsp;- Default 100
* Reseed&nbsp;&nbsp;&nbsp;(ON/OFF)&nbsp;&nbsp;&nbsp;- Default OFF


Inputs: **0**  
Outputs: **1**&nbsp;&nbsp;&nbsp;[out]  
&nbsp;
### ![Image039](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/039.jpg)&nbsp;&nbsp;&nbsp;NOISER
-039-&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
*Spatial Deform by Noise (Fractional Brownian Motion).*  
.  
&nbsp;&nbsp;&nbsp;__Parameters (4):__
* X Frequency&nbsp;&nbsp;&nbsp;(From 5 to 100)&nbsp;&nbsp;&nbsp;- Default 100
* Y Frequency&nbsp;&nbsp;&nbsp;(From 5 to 100)&nbsp;&nbsp;&nbsp;- Default 100
* X Amount&nbsp;&nbsp;&nbsp;(From 0 to 100)&nbsp;&nbsp;&nbsp;- Default 10
* Y Amount&nbsp;&nbsp;&nbsp;(From 0 to 100)&nbsp;&nbsp;&nbsp;- Default 10


Inputs: **1**&nbsp;&nbsp;&nbsp;[In]  
Outputs: **1**&nbsp;&nbsp;&nbsp;[Out]  
&nbsp;
### ![Image083](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/083.jpg)&nbsp;&nbsp;&nbsp;OFFSET
-083-&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
*Horizontal Vertical Offset.*  
.  
&nbsp;&nbsp;&nbsp;__Parameters (3):__
* Offset Mode     :&nbsp;&nbsp;&nbsp;Default [Pixels]
  * Percentage
  * Pixels
* Horizontal&nbsp;&nbsp;&nbsp;(From -50 to 50)&nbsp;&nbsp;&nbsp;- Default 0
* Vertical&nbsp;&nbsp;&nbsp;(From -50 to 50)&nbsp;&nbsp;&nbsp;- Default 0


Inputs: **1**&nbsp;&nbsp;&nbsp;[in]  
Outputs: **1**&nbsp;&nbsp;&nbsp;[out]  
&nbsp;
### ![Image084](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/084.jpg)&nbsp;&nbsp;&nbsp;OFFSET3
-084-&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
*Horizontal vertical Offset.*  
.  
&nbsp;&nbsp;&nbsp;__Parameters (3):__
* Offset Mode     :&nbsp;&nbsp;&nbsp;Default [Pixels]
  * Percentage
  * Pixels
* Horizontal&nbsp;&nbsp;&nbsp;(From -50 to 50)&nbsp;&nbsp;&nbsp;- Default 0
* Vertical&nbsp;&nbsp;&nbsp;(From -50 to 50)&nbsp;&nbsp;&nbsp;- Default 0


Inputs: **3**&nbsp;&nbsp;&nbsp;[in1]&nbsp;&nbsp;&nbsp;[in2]&nbsp;&nbsp;&nbsp;[in3]  
Outputs: **3**&nbsp;&nbsp;&nbsp;[out1]&nbsp;&nbsp;&nbsp;[out2]&nbsp;&nbsp;&nbsp;[out3]  
&nbsp;
### ![Image177](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/177.jpg)&nbsp;&nbsp;&nbsp;PALETTIZE
-177-&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
*Single channel to RGB Palette using Cos functions.*  
 .  
&nbsp;&nbsp;&nbsp;__Parameters (10):__
* RED Amp. &nbsp;&nbsp;&nbsp;(From 0 to 100)&nbsp;&nbsp;&nbsp;- Default 50
* RED Freq. &nbsp;&nbsp;&nbsp;(From 0 to 400)&nbsp;&nbsp;&nbsp;- Default 100
* RED Phase &nbsp;&nbsp;&nbsp;(From -100 to 100)&nbsp;&nbsp;&nbsp;- Default 0
* GREEN Amp. &nbsp;&nbsp;&nbsp;(From 0 to 100)&nbsp;&nbsp;&nbsp;- Default 50
* GREEN Freq. &nbsp;&nbsp;&nbsp;(From 0 to 400)&nbsp;&nbsp;&nbsp;- Default 100
* GREEN Phase &nbsp;&nbsp;&nbsp;(From -100 to 100)&nbsp;&nbsp;&nbsp;- Default 0
* BLUE Amp. &nbsp;&nbsp;&nbsp;(From 0 to 100)&nbsp;&nbsp;&nbsp;- Default 50
* BLUE Freq. &nbsp;&nbsp;&nbsp;(From 0 to 400)&nbsp;&nbsp;&nbsp;- Default 100
* BLUE Phase &nbsp;&nbsp;&nbsp;(From -100 to 100)&nbsp;&nbsp;&nbsp;- Default 0
* Base Value      :&nbsp;&nbsp;&nbsp;Default [0.5]
  * 0.5
  * Zero


Inputs: **1**&nbsp;&nbsp;&nbsp;[in]  
Outputs: **3**&nbsp;&nbsp;&nbsp;[R]&nbsp;&nbsp;&nbsp;[G]&nbsp;&nbsp;&nbsp;[B]  
&nbsp;
### ![Image037](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/037.jpg)&nbsp;&nbsp;&nbsp;PYRAMIDD
-037-&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
*Pyramid Based Level-Details Enhancement / Reduction.*  
Decompose the image in Laplacian pyramid. It has 4 levels: Fine (/2)(/2)(/2), Medium (/2)(/2) , Coarse (/2) and Base (1).
So we can Increase/Decrease Details.  
&nbsp;&nbsp;&nbsp;__Parameters (5):__
* Fine&nbsp;&nbsp;&nbsp;(From 1 to 1000)&nbsp;&nbsp;&nbsp;- Default 100
* Medium&nbsp;&nbsp;&nbsp;(From 1 to 1000)&nbsp;&nbsp;&nbsp;- Default 100
* Coarse&nbsp;&nbsp;&nbsp;(From 1 to 1000)&nbsp;&nbsp;&nbsp;- Default 100
* BASE&nbsp;&nbsp;&nbsp;(From 0 to 100)&nbsp;&nbsp;&nbsp;- Default 50
* Threshold&nbsp;&nbsp;&nbsp;(From 0 to 100)&nbsp;&nbsp;&nbsp;- Default 50


Inputs: **1**&nbsp;&nbsp;&nbsp;[In]  
Outputs: **1**&nbsp;&nbsp;&nbsp;[Out]  
&nbsp;
### ![Image040](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/040.jpg)&nbsp;&nbsp;&nbsp;PYRAMRGB
-040-&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
*Pyramid Based Level-Details Enhancement / Reduction.*  
Like Pyramid but using 3 Channels.  
&nbsp;&nbsp;&nbsp;__Parameters (5):__
* Fine&nbsp;&nbsp;&nbsp;(From 1 to 1000)&nbsp;&nbsp;&nbsp;- Default 100
* Medium&nbsp;&nbsp;&nbsp;(From 1 to 1000)&nbsp;&nbsp;&nbsp;- Default 100
* Coarse&nbsp;&nbsp;&nbsp;(From 1 to 1000)&nbsp;&nbsp;&nbsp;- Default 100
* BASE&nbsp;&nbsp;&nbsp;(From 0 to 100)&nbsp;&nbsp;&nbsp;- Default 50
* Threshold&nbsp;&nbsp;&nbsp;(From 0 to 100)&nbsp;&nbsp;&nbsp;- Default 50


Inputs: **3**&nbsp;&nbsp;&nbsp;[R]&nbsp;&nbsp;&nbsp;[G]&nbsp;&nbsp;&nbsp;[B]  
Outputs: **3**&nbsp;&nbsp;&nbsp;[R]&nbsp;&nbsp;&nbsp;[G]&nbsp;&nbsp;&nbsp;[B]  
&nbsp;
### ![Image071](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/071.jpg)&nbsp;&nbsp;&nbsp;RAMP
-071-&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
*Gradient Ramp.*  
Wide range of Gradient functions.  
&nbsp;&nbsp;&nbsp;__Parameters (4):__
* Ranp Mode    :&nbsp;&nbsp;&nbsp;Default [Right-Left]
  * Left-Right
  * Right-Left
  * Up-Down
  * Down-Up
  * Cone Up
  * Cone Down
  * Pyramid Up
  * Pyramid Down
  * Auger Right
  *  Auger Left
* Repeat&nbsp;&nbsp;&nbsp;(Integer)&nbsp;&nbsp;&nbsp;- Default 1
* Repeat Mode    :&nbsp;&nbsp;&nbsp;Default [Countinous]
  * Standard
  * Countinous
* Shape Mode    :&nbsp;&nbsp;&nbsp;Default [Linear]
  * Linear
  * Sin90
  * Sin180
  * Cubic
  * Sqr
  * Pow2


Inputs: **0**  
Outputs: **1**&nbsp;&nbsp;&nbsp;[Out]  
&nbsp;
### ![Image138](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/138.jpg)&nbsp;&nbsp;&nbsp;RENDER
-138-&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
*Draw 2nd channel (Foreground) to the 1st Input (Background) at a given position and size.*  
.  
&nbsp;&nbsp;&nbsp;__Parameters (6):__
* Choose Unit: ThousandthPart or Pixels unit      :&nbsp;&nbsp;&nbsp;Default [ThousandthPart]
  * ThousandthPart
  * Pixels
* Dest. X   &nbsp;&nbsp;&nbsp;(Integer)&nbsp;&nbsp;&nbsp;- Default 0
* Dest. Y   &nbsp;&nbsp;&nbsp;(Integer)&nbsp;&nbsp;&nbsp;- Default 0
* Dest. Width   &nbsp;&nbsp;&nbsp;(Integer)&nbsp;&nbsp;&nbsp;- Default 0
* Dest. Height  &nbsp;&nbsp;&nbsp;(Integer)&nbsp;&nbsp;&nbsp;- Default 0
* Where to apply inversion      :&nbsp;&nbsp;&nbsp;Default [No Inversion]
  * No Inversion
  * Background
  * Foreground


Inputs: **2**&nbsp;&nbsp;&nbsp;[BKgrnd]&nbsp;&nbsp;&nbsp;[FRgrnd]  
Outputs: **1**&nbsp;&nbsp;&nbsp;[Out]  
&nbsp;
### ![Image137](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/137.jpg)&nbsp;&nbsp;&nbsp;RENDER3
-137-&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
*Draw 2nd triplet of inputs (Foreground) to the 1st triplet (Background) at a given position and size.*  
.  
&nbsp;&nbsp;&nbsp;__Parameters (6):__
* Choose Unit: ThousandthPart or Pixels unit      :&nbsp;&nbsp;&nbsp;Default [ThousandthPart]
  * ThousandthPart
  * Pixels
* Dest. X   &nbsp;&nbsp;&nbsp;(Integer)&nbsp;&nbsp;&nbsp;- Default 0
* Dest. Y   &nbsp;&nbsp;&nbsp;(Integer)&nbsp;&nbsp;&nbsp;- Default 0
* Dest. Width&nbsp;&nbsp;&nbsp;(Integer)&nbsp;&nbsp;&nbsp;- Default 0
* Dest. Height&nbsp;&nbsp;&nbsp;(Integer)&nbsp;&nbsp;&nbsp;- Default 0
* Where to apply inversion      :&nbsp;&nbsp;&nbsp;Default [No Inversion]
  * No Inversion
  * Background
  * Foreground


Inputs: **6**&nbsp;&nbsp;&nbsp;[BKgrnd red]&nbsp;&nbsp;&nbsp;[BKgrnd green]&nbsp;&nbsp;&nbsp;[BKgrnd blue]&nbsp;&nbsp;&nbsp;[FRgrnd red]&nbsp;&nbsp;&nbsp;[FRgrnd green]&nbsp;&nbsp;&nbsp;[FRgrnd blue]  
Outputs: **3**&nbsp;&nbsp;&nbsp;[red]&nbsp;&nbsp;&nbsp;[green]&nbsp;&nbsp;&nbsp;[blue]  
&nbsp;
### ![Image143](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/143.jpg)&nbsp;&nbsp;&nbsp;RENDER3EX
-143-&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
*Draw 2nd triplet of inputs (Foreground) to the 1st triplet (Background) at given 4 CORNERS position.*  
.  
&nbsp;&nbsp;&nbsp;__Parameters (10):__
* Choose Unit: ThousandthPart or Pixels unit      :&nbsp;&nbsp;&nbsp;Default [ThousandthPart]
  * ThousandthPart
  * Pixels
* Dest. X1   &nbsp;&nbsp;&nbsp;(Integer)&nbsp;&nbsp;&nbsp;- Default 250
* Dest. Y1   &nbsp;&nbsp;&nbsp;(Integer)&nbsp;&nbsp;&nbsp;- Default 250
* Dest. X2   &nbsp;&nbsp;&nbsp;(Integer)&nbsp;&nbsp;&nbsp;- Default 750
* Dest. Y2   &nbsp;&nbsp;&nbsp;(Integer)&nbsp;&nbsp;&nbsp;- Default 300
* Dest. X3   &nbsp;&nbsp;&nbsp;(Integer)&nbsp;&nbsp;&nbsp;- Default 750
* Dest. Y3   &nbsp;&nbsp;&nbsp;(Integer)&nbsp;&nbsp;&nbsp;- Default 700
* Dest. X4   &nbsp;&nbsp;&nbsp;(Integer)&nbsp;&nbsp;&nbsp;- Default 250
* Dest. Y4   &nbsp;&nbsp;&nbsp;(Integer)&nbsp;&nbsp;&nbsp;- Default 750
* Where to apply inversion      :&nbsp;&nbsp;&nbsp;Default [No Inversion]
  * No Inversion
  * Background
  * Foreground


Inputs: **6**&nbsp;&nbsp;&nbsp;[BKgrnd red]&nbsp;&nbsp;&nbsp;[BKgrnd green]&nbsp;&nbsp;&nbsp;[BKgrnd blue]&nbsp;&nbsp;&nbsp;[FRgrnd red]&nbsp;&nbsp;&nbsp;[FRgrnd green]&nbsp;&nbsp;&nbsp;[FRgrnd blue]  
Outputs: **3**&nbsp;&nbsp;&nbsp;[red]&nbsp;&nbsp;&nbsp;[green]&nbsp;&nbsp;&nbsp;[blue]  
&nbsp;
### ![Image142](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/142.jpg)&nbsp;&nbsp;&nbsp;RENDEREX
-142-&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
*Draw 2nd channel (Foreground) to the 1st Input (Background) at given 4 CORNERS position.*  
.  
&nbsp;&nbsp;&nbsp;__Parameters (10):__
* Choose Unit: ThousandthPart or Pixels unit      :&nbsp;&nbsp;&nbsp;Default [ThousandthPart]
  * ThousandthPart
  * Pixels
* Dest. X1   &nbsp;&nbsp;&nbsp;(Integer)&nbsp;&nbsp;&nbsp;- Default 250
* Dest. Y1   &nbsp;&nbsp;&nbsp;(Integer)&nbsp;&nbsp;&nbsp;- Default 250
* Dest. X2   &nbsp;&nbsp;&nbsp;(Integer)&nbsp;&nbsp;&nbsp;- Default 750
* Dest. Y2   &nbsp;&nbsp;&nbsp;(Integer)&nbsp;&nbsp;&nbsp;- Default 300
* Dest. X3   &nbsp;&nbsp;&nbsp;(Integer)&nbsp;&nbsp;&nbsp;- Default 750
* Dest. Y3   &nbsp;&nbsp;&nbsp;(Integer)&nbsp;&nbsp;&nbsp;- Default 700
* Dest. X4   &nbsp;&nbsp;&nbsp;(Integer)&nbsp;&nbsp;&nbsp;- Default 250
* Dest. Y4   &nbsp;&nbsp;&nbsp;(Integer)&nbsp;&nbsp;&nbsp;- Default 750
* Where to apply inversion      :&nbsp;&nbsp;&nbsp;Default [No Inversion]
  * No Inversion
  * Background
  * Foreground


Inputs: **2**&nbsp;&nbsp;&nbsp;[BKgrnd]&nbsp;&nbsp;&nbsp;[FRgrnd]  
Outputs: **1**&nbsp;&nbsp;&nbsp;[Out]  
&nbsp;
### ![Image050](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/050.jpg)&nbsp;&nbsp;&nbsp;RGBSCREEN
-050-&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
*RGB screen effect NOT Ready|.*  
A sort of RGB split... NOT READY!!!.  


Inputs: **3**&nbsp;&nbsp;&nbsp;[In]&nbsp;&nbsp;&nbsp;[]&nbsp;&nbsp;&nbsp;[]  
Outputs: **3**&nbsp;&nbsp;&nbsp;[Out]&nbsp;&nbsp;&nbsp;[]&nbsp;&nbsp;&nbsp;[]  
&nbsp;
### ![Image242](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/242.jpg)&nbsp;&nbsp;&nbsp;SATURATION
-242-&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
*Adjust a color saturation separately in each color (R G B).*  
.  
&nbsp;&nbsp;&nbsp;__Parameters (3):__
* Red %&nbsp;&nbsp;&nbsp;(From -200 to 200)&nbsp;&nbsp;&nbsp;- Default 100
* Green %&nbsp;&nbsp;&nbsp;(From -200 to 200)&nbsp;&nbsp;&nbsp;- Default 100
* Blu %&nbsp;&nbsp;&nbsp;(From -200 to 200)&nbsp;&nbsp;&nbsp;- Default 100


Inputs: **3**&nbsp;&nbsp;&nbsp;[R]&nbsp;&nbsp;&nbsp;[G]&nbsp;&nbsp;&nbsp;[B]  
Outputs: **3**&nbsp;&nbsp;&nbsp;[R]&nbsp;&nbsp;&nbsp;[G]&nbsp;&nbsp;&nbsp;[B]  
&nbsp;
### ![Image058](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/058.jpg)&nbsp;&nbsp;&nbsp;SCRATCHES
-058-&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
*Scratches. to Simulate old film.*  
.  
&nbsp;&nbsp;&nbsp;__Parameters (2):__
* Amount&nbsp;&nbsp;&nbsp;(From 1 to 100)&nbsp;&nbsp;&nbsp;- Default 0
* Density&nbsp;&nbsp;&nbsp;(From 50 to 1000)&nbsp;&nbsp;&nbsp;- Default 0


Inputs: **0**  
Outputs: **1**&nbsp;&nbsp;&nbsp;[Out]  
&nbsp;
### ![Image056](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/056.jpg)&nbsp;&nbsp;&nbsp;SEPIA
-056-&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
*Sepia - Vintage.*  
.  


Inputs: **3**&nbsp;&nbsp;&nbsp;[In]&nbsp;&nbsp;&nbsp;[]&nbsp;&nbsp;&nbsp;[]  
Outputs: **3**&nbsp;&nbsp;&nbsp;[Out]&nbsp;&nbsp;&nbsp;[]&nbsp;&nbsp;&nbsp;[]  
&nbsp;
### ![Image057](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/057.jpg)&nbsp;&nbsp;&nbsp;SEPIAGRAY
-057-&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
*Sepia - Vintage Starting from GrayScale Image.*  
.  
&nbsp;&nbsp;&nbsp;__Parameters (1):__
* Blend Mode    :&nbsp;&nbsp;&nbsp;Default [Overlay]
  * Standard
  * Overlay
  * Screen


Inputs: **1**&nbsp;&nbsp;&nbsp;[In]  
Outputs: **3**&nbsp;&nbsp;&nbsp;[Red Out]&nbsp;&nbsp;&nbsp;[Green Out]&nbsp;&nbsp;&nbsp;[Blue Out]  
&nbsp;
### ![Image042](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/042.jpg)&nbsp;&nbsp;&nbsp;SHIFT
-042-&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
*'Shift' left/right - Very useful to HUE shift.*  
Shift value to left or right (1/1000). Think about values placed into a wheel. EG shift 200 = 0.2 (Values results: 0.1 => 0.3, 0.5 => 0.7, 0.9 => 0.1).  
&nbsp;&nbsp;&nbsp;__Parameters (1):__
* Value&nbsp;&nbsp;&nbsp;(From -500 to 500)&nbsp;&nbsp;&nbsp;- Default 0


Inputs: **1**&nbsp;&nbsp;&nbsp;[In]  
Outputs: **1**&nbsp;&nbsp;&nbsp;[Out]  
&nbsp;
### ![Image014](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/014.jpg)&nbsp;&nbsp;&nbsp;SHOCK
-014-&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
*Shock filter ...  Still Developing.*  
.  
&nbsp;&nbsp;&nbsp;__Parameters (2):__
* Length&nbsp;&nbsp;&nbsp;(Integer)&nbsp;&nbsp;&nbsp;- Default 1
* Extra Iterations&nbsp;&nbsp;&nbsp;(Integer)&nbsp;&nbsp;&nbsp;- Default 0


Inputs: **1**&nbsp;&nbsp;&nbsp;[Input]  
Outputs: **1**&nbsp;&nbsp;&nbsp;[Output]  
&nbsp;
### ![Image123](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/123.jpg)&nbsp;&nbsp;&nbsp;SKELETON
-123-&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
*'Skeletonize'.*  
.  
&nbsp;&nbsp;&nbsp;__Parameters (1):__
* Threshold&nbsp;&nbsp;&nbsp;(From 1 to 99)&nbsp;&nbsp;&nbsp;- Default 1


Inputs: **1**&nbsp;&nbsp;&nbsp;[in]  
Outputs: **1**&nbsp;&nbsp;&nbsp;[out]  
&nbsp;
### ![Image156](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/156.jpg)&nbsp;&nbsp;&nbsp;SOLARIZE
-156-&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
*Classic Solarize effect (1 channel).*  
      .  
&nbsp;&nbsp;&nbsp;__Parameters (2):__
* Percentage&nbsp;&nbsp;&nbsp;(From 1 to 100)&nbsp;&nbsp;&nbsp;- Default 50
* Threshold&nbsp;&nbsp;&nbsp;(From 0 to 100)&nbsp;&nbsp;&nbsp;- Default 50


Inputs: **1**&nbsp;&nbsp;&nbsp;[In]  
Outputs: **1**&nbsp;&nbsp;&nbsp;[Out]  
&nbsp;
### ![Image157](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/157.jpg)&nbsp;&nbsp;&nbsp;SOLARIZE3
-157-&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
*Classic Solarize effect (3 channels).*  
.  
&nbsp;&nbsp;&nbsp;__Parameters (4):__
* Percentage&nbsp;&nbsp;&nbsp;(From 1 to 100)&nbsp;&nbsp;&nbsp;- Default 50
* T 1&nbsp;&nbsp;&nbsp;(From 0 to 100)&nbsp;&nbsp;&nbsp;- Default 50
* T 2&nbsp;&nbsp;&nbsp;(From 0 to 100)&nbsp;&nbsp;&nbsp;- Default 50
* T 3&nbsp;&nbsp;&nbsp;(From 1 to 100)&nbsp;&nbsp;&nbsp;- Default 50


Inputs: **3**&nbsp;&nbsp;&nbsp;[R]&nbsp;&nbsp;&nbsp;[G]&nbsp;&nbsp;&nbsp;[B]  
Outputs: **3**&nbsp;&nbsp;&nbsp;[R]&nbsp;&nbsp;&nbsp;[G]&nbsp;&nbsp;&nbsp;[B]  
&nbsp;
### ![Image155](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/155.jpg)&nbsp;&nbsp;&nbsp;SORTING
-155-&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
*Pixel Sorting.*  
.  
&nbsp;&nbsp;&nbsp;__Parameters (3):__
* Threshold&nbsp;&nbsp;&nbsp;(From 0 to 100)&nbsp;&nbsp;&nbsp;- Default 50
*      :&nbsp;&nbsp;&nbsp;Default [Up]
  * Up
  *  Down
* Each channel&nbsp;&nbsp;&nbsp;(ON/OFF)&nbsp;&nbsp;&nbsp;- Default OFF


Inputs: **3**&nbsp;&nbsp;&nbsp;[R]&nbsp;&nbsp;&nbsp;[G]&nbsp;&nbsp;&nbsp;[B]  
Outputs: **3**&nbsp;&nbsp;&nbsp;[R]&nbsp;&nbsp;&nbsp;[G]&nbsp;&nbsp;&nbsp;[B]  
&nbsp;
### ![Image148](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/148.jpg)&nbsp;&nbsp;&nbsp;SPLIT
-148-&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
*Vertical/Horizontal Half Split (Useful for Stereo Images).*  
.  
&nbsp;&nbsp;&nbsp;__Parameters (1):__
* Mode  :&nbsp;&nbsp;&nbsp;Default [Verical]
  * Verical
  * Horizontal


Inputs: **1**&nbsp;&nbsp;&nbsp;[1]  
Outputs: **2**&nbsp;&nbsp;&nbsp;[1st half]&nbsp;&nbsp;&nbsp;[2nd half]  
&nbsp;
### ![Image149](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/149.jpg)&nbsp;&nbsp;&nbsp;SPLIT3
-149-&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
*Vertical/Horizontal Half Split (Useful for Stereo Images).*  
.  
&nbsp;&nbsp;&nbsp;__Parameters (1):__
* Mode  :&nbsp;&nbsp;&nbsp;Default [Verical]
  * Verical
  * Horizontal


Inputs: **3**&nbsp;&nbsp;&nbsp;[R]&nbsp;&nbsp;&nbsp;[G]&nbsp;&nbsp;&nbsp;[B]  
Outputs: **6**&nbsp;&nbsp;&nbsp;[R1]&nbsp;&nbsp;&nbsp;[G1]&nbsp;&nbsp;&nbsp;[B1]&nbsp;&nbsp;&nbsp;[R2]&nbsp;&nbsp;&nbsp;[G2]&nbsp;&nbsp;&nbsp;[B2]  
&nbsp;
### ![Image134](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/134.jpg)&nbsp;&nbsp;&nbsp;STEREO
-134-&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
*Stereo Anaglyph.*  
Create 3D image visible with glasses with Red filter over Left eye and Cyan filter over Right.  .  
&nbsp;&nbsp;&nbsp;__Parameters (1):__
* Stereo Anaglyph Algorithm:      :&nbsp;&nbsp;&nbsp;Default [True]
  * True
  * Gray
  * Color
  * HalfColor
  * Optimized


Inputs: **6**&nbsp;&nbsp;&nbsp;[Left Red]&nbsp;&nbsp;&nbsp;[Left Green]&nbsp;&nbsp;&nbsp;[Left Blue]&nbsp;&nbsp;&nbsp;[Right Red]&nbsp;&nbsp;&nbsp;[Right Green]&nbsp;&nbsp;&nbsp;[Right Blue]  
Outputs: **3**&nbsp;&nbsp;&nbsp;[Red]&nbsp;&nbsp;&nbsp;[Green]&nbsp;&nbsp;&nbsp;[Blue]  
&nbsp;
### ![Image051](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/051.jpg)&nbsp;&nbsp;&nbsp;STIPPLE
-051-&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
*Stipple effect. Most for Videos. For static Stippling use 'Stippling' module.*  
.  
&nbsp;&nbsp;&nbsp;__Parameters (3):__
* Dot Size &nbsp;&nbsp;&nbsp;(From 40 to 100)&nbsp;&nbsp;&nbsp;- Default 60
* Iterations &nbsp;&nbsp;&nbsp;(From 1 to 200)&nbsp;&nbsp;&nbsp;- Default 50
* Previous State&nbsp;&nbsp;&nbsp;(ON/OFF)&nbsp;&nbsp;&nbsp;- Default OFF


Inputs: **1**&nbsp;&nbsp;&nbsp;[In]  
Outputs: **1**&nbsp;&nbsp;&nbsp;[Out]  
&nbsp;
### ![Image118](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/118.jpg)&nbsp;&nbsp;&nbsp;TEMPER
-118-&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
*Temperature and tint.*  
.  
&nbsp;&nbsp;&nbsp;__Parameters (2):__
* Temperature&nbsp;&nbsp;&nbsp;(From -1000 to 1000)&nbsp;&nbsp;&nbsp;- Default 0
* Tint&nbsp;&nbsp;&nbsp;(From -100 to 100)&nbsp;&nbsp;&nbsp;- Default 0


Inputs: **3**&nbsp;&nbsp;&nbsp;[R]&nbsp;&nbsp;&nbsp;[G]&nbsp;&nbsp;&nbsp;[B]  
Outputs: **3**&nbsp;&nbsp;&nbsp;[R]&nbsp;&nbsp;&nbsp;[G]&nbsp;&nbsp;&nbsp;[B]  
&nbsp;
### ![Image141](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/141.jpg)&nbsp;&nbsp;&nbsp;THINNING
-141-&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
*Zhang Suen Thinning (Usually it't better to apply Otsu thresholding before) [Similar to Skeleton-Module].*  
      .  
&nbsp;&nbsp;&nbsp;__Parameters (1):__
* Invert Input&nbsp;&nbsp;&nbsp;(ON/OFF)&nbsp;&nbsp;&nbsp;- Default OFF


Inputs: **1**&nbsp;&nbsp;&nbsp;[In]  
Outputs: **1**&nbsp;&nbsp;&nbsp;[Out]  
&nbsp;
### ![Image178](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/178.jpg)&nbsp;&nbsp;&nbsp;TILEFY
-178-&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
*Create a texture repetition  DO NOT USE !!! (WRONG).*  
Create a texture repetition    .  
&nbsp;&nbsp;&nbsp;__Parameters (1):__
* N Repeat&nbsp;&nbsp;&nbsp;(From 2 to 200)&nbsp;&nbsp;&nbsp;- Default 20


Inputs: **3**&nbsp;&nbsp;&nbsp;[R]&nbsp;&nbsp;&nbsp;[G]&nbsp;&nbsp;&nbsp;[B]  
Outputs: **3**&nbsp;&nbsp;&nbsp;[B]&nbsp;&nbsp;&nbsp;[]&nbsp;&nbsp;&nbsp;[]  
&nbsp;
### ![Image087](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/087.jpg)&nbsp;&nbsp;&nbsp;TRACE
-087-&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
*Trace WIP - Still developing!.*  
.  


Inputs: **1**&nbsp;&nbsp;&nbsp;[in]  
Outputs: **1**&nbsp;&nbsp;&nbsp;[out]  
&nbsp;
### ![Image019](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/019.jpg)&nbsp;&nbsp;&nbsp;USM
-019-&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
*Unsharp Mask.*  
The classic unsharp mask filter.  
&nbsp;&nbsp;&nbsp;__Parameters (3):__
* Radius&nbsp;&nbsp;&nbsp;(Integer)&nbsp;&nbsp;&nbsp;- Default 2
* Amount&nbsp;&nbsp;&nbsp;(From 1 to 300)&nbsp;&nbsp;&nbsp;- Default 150
* Threshold&nbsp;&nbsp;&nbsp;(From 0 to 100)&nbsp;&nbsp;&nbsp;- Default 0


Inputs: **1**&nbsp;&nbsp;&nbsp;[Input]  
Outputs: **1**&nbsp;&nbsp;&nbsp;[Output]  
&nbsp;
### ![Image117](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/117.jpg)&nbsp;&nbsp;&nbsp;VIBRANCE
-117-&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
*Vibrance.*  
.  
&nbsp;&nbsp;&nbsp;__Parameters (1):__
* Amount&nbsp;&nbsp;&nbsp;(From -500 to 500)&nbsp;&nbsp;&nbsp;- Default 0


Inputs: **3**&nbsp;&nbsp;&nbsp;[R]&nbsp;&nbsp;&nbsp;[G]&nbsp;&nbsp;&nbsp;[B]  
Outputs: **3**&nbsp;&nbsp;&nbsp;[R]&nbsp;&nbsp;&nbsp;[G]&nbsp;&nbsp;&nbsp;[B]  
&nbsp;
### ![Image247](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/247.jpg)&nbsp;&nbsp;&nbsp;VOPTICALFLOW
-247-&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
*Experimental Video frames optical flow (WIP).*  
.  


Inputs: **1**&nbsp;&nbsp;&nbsp;[In]  
Outputs: **3**&nbsp;&nbsp;&nbsp;[R]&nbsp;&nbsp;&nbsp;[G]&nbsp;&nbsp;&nbsp;[B]  
&nbsp;
### ![Image075](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/075.jpg)&nbsp;&nbsp;&nbsp;WATERMAP
-075-&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
*Water Height Map , to use as input for HMD (HeightMap Deformer).*  
.  
&nbsp;&nbsp;&nbsp;__Parameters (4):__
* Water Mode    :&nbsp;&nbsp;&nbsp;Default [Pool]
  * Pool
* Pre Iterations  &nbsp;&nbsp;&nbsp;(Integer)&nbsp;&nbsp;&nbsp;- Default 0
* Rain Density&nbsp;&nbsp;&nbsp;(Integer)&nbsp;&nbsp;&nbsp;- Default 1
* Speed(For Video Frames)&nbsp;&nbsp;&nbsp;(Integer)&nbsp;&nbsp;&nbsp;- Default 1


Inputs: **0**  
Outputs: **1**&nbsp;&nbsp;&nbsp;[Out]  
