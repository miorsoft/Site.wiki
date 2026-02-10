# List of Modules&emsp;v 0.3.5203  
10/02/2026 00:35:40  
### For any kind of question feel free to write in the [FORUM](https://github.com/miorsoft/Site/discussions)  


## Categories
[IO](#io)&emsp;&emsp;&emsp;
[ColorSpace](#colorspace)&emsp;&emsp;&emsp;
[Blend](#blend)&emsp;&emsp;&emsp;
[Resize](#resize)&emsp;&emsp;&emsp;
[Threshold](#threshold)&emsp;&emsp;&emsp;
[Blur](#blur)&emsp;&emsp;&emsp;
[Misc](#misc)&emsp;&emsp;&emsp;
[Art](#art)&emsp;&emsp;&emsp;
[Histogram](#histogram)&emsp;&emsp;&emsp;
[Contrast](#contrast)&emsp;&emsp;&emsp;
[Mapping](#mapping)&emsp;&emsp;&emsp;
[Math](#math)&emsp;&emsp;&emsp;
[Quantization](#quantization)&emsp;&emsp;&emsp;
[Uncategorized](#uncategorized)&emsp;&emsp;&emsp;


## IO
| Module | Description |
| --- | --- |
| [INPUT](#input) | The Loaded Picture. |
| [INPUT2](#input2) | Secondary support Input picture. |
| [INPUTA](#inputa) | The Loaded Picture with Alpha Channel. |
| [OUTPUT](#output) | The Output (saved as Jpg Picture). If you need Alpha channel use PNGOutA Module. |
| [PNGOUT](#pngout) | Save as PNG WITHOUT Alpha Channel. |
| [PNGOUTA](#pngouta) | Save as PNG with Alpha Channel. |




## ColorSpace
| Module | Description |
| --- | --- |
| [CHROMA](#chroma) | Chromaticity Space, No Intensity information. (Also called Normalized RGBs). |
| [CMYK2RGB](#cmyk2rgb) | Convert CMYK (Cyan, Magenta, Yellow, Black) colorspace to RGB. |
| [HCY2RGB](#hcy2rgb) | Convert HCY (hue-chroma-Luma) colorspace to RGB Color space. |
| [HSL2RGB](#hsl2rgb) | Convert HSL (Hue, Saturation, Luminance) to RGB colorspace with Standard HSL, quasimondo.com ,  'Darel Rex Finley HSP' algorithm HSV, HCL or HSI. |
| [HSLUV2RGB](#hsluv2rgb) | WIP Do not Use! Convert HSLuv colorspace to RGBv. |
| [LAB2RGB](#lab2rgb) | Convert Lab colorspace to RGB Color space. |
| [LCH2RGB](#lch2rgb) | Convert Cie Lch colorspace to RGB Color space. |
| [RGB2CMYK](#rgb2cmyk) | Convert RGB colorspace to CMYK (Cyan, Magenta, Yellow, Black). |
| [RGB2HCY](#rgb2hcy) | Convert RGB colorspace to HCY (hue-Chroma-Luma) Color space - For simplicity consider it as  HSL. |
| [RGB2HSL](#rgb2hsl) | Convert RGB colorspace to HSL (Hue, Saturation, Luminance) with Standard HSL, quasimondo.com , 'Darel Rex Finley HSP' algorithm HSV, HCL or HSI. |
| [RGB2HSLUV](#rgb2hsluv) | WIP Do not Use!  Convert RGB colorspace to HSLuv. |
| [RGB2LAB](#rgb2lab) | Convert RGB colorspace to Lab Color space. |
| [RGB2LCH](#rgb2lch) | Convert RGB colorspace to Cie Lch Color space. |
| [RGB2XYZ](#rgb2xyz) | Convert RGB colorspace to XYZ and ryb. |
| [RGB2YUV](#rgb2yuv) | Convert RGB colorspace to Y'UV  Y(Luma)UV (PAL), YCbCr , YIQ (NTSC) or YCoCg. |
| [RGB2YXY](#rgb2yxy) | Convert RGB colorspace to Yxy. |
| [TECHNICOLOR](#technicolor) | Simulate old 2-strip and 3-strip technicolor films. |
| [XYZ2RGB](#xyz2rgb) | Convert XYZ and ryb colorspaces to RGB. |
| [YUV2RGB](#yuv2rgb) | Convert Y'UV (PAL) , YCbCr , YIQ (NTSC) or YCoCg to Colorspace to RGB. |
| [YXY2RGB](#yxy2rgb) | Convert Yxy colorspace to RGB. |




## Blend
| Module | Description |
| --- | --- |
| [BLEND](#blend) | Blend - Mix the first-channel with the 2nd-channel by an amount given by 3th Input. |
| [BLEND3](#blend3) | Blend 3 - Mix the 3-first-channels with the 2nd-3-channels by an amount given by 7th Input. |
| [CHROMAK](#chromak) | Chromakey Blend (1st 3 inputs: Main Image, Last 3 Input: BackGround Image)  (The replacement is based on RGB-replace Hue). |
| [MIX2](#mix2) | Mix 2 channels. |
| [MIX2W](#mix2w) | Mix 2 inputs (1-2) by 2 weights (3-4). |
| [MIX2X3](#mix2x3) | Mix 6 channels 2 by 2 same way as MIX2 (First 3 Inputs as RGB-1 and 2nd 3 Inputs as RGB-2). |
| [MIX3](#mix3) | Mix 3 channels. |
| [MIX3W](#mix3w) | Mix 3 inputs (1-2-3) by 3 weights (4-5-6). |
| [MIX4](#mix4) | Mix 4 Channels by Weighted sum and several different ways. |




## Resize
| Module | Description |
| --- | --- |
| [CAIR](#cair) | Content Aware Image Resize.  Seam Carving algorithm (Experimental). |
| [CROP](#crop) | Crop Image (Use Carefully, watch out 2D connections sizes). |
| [EXTENT](#extent) | Extent Canvas. |
| [EXTENT3](#extent3) | Enlarge Canvas. |
| [EXTENT4](#extent4) | Enlarge Canvas. |
| [SIZE2X](#size2x) | Resize Width and Height by 2X. |
| [SIZE2X_3](#size2x_3) | Resize Width and Height by 2X (3 Channels). |
| [SIZEHALF](#sizehalf) | Resize Width and Height by Half. |
| [SIZEHALF3](#sizehalf3) | Resize Width and Height by Half (3 Channels). |
| [ZOOMPANROT](#zoompanrot) | ZOOM, Pan and Rotate the input. |




## Threshold
| Module | Description |
| --- | --- |
| [LOCALOTSU](#localotsu) | Experimental Local Nobuyuki Otsu Multi-level Thresholding (Faster with Bigger Radius since Thresholds are interpolated). |
| [LOCALTHR](#localthr) | Local Threshold (Imocha Singh). |
| [SAUVOLA](#sauvola) | Sauvola Thresholding (Global or Local). |
| [SOFTTHRSH](#softthrsh) | 'Cut' values between thresholds  ( Soft Thresholding ). |
| [SOFTTHRSH3](#softthrsh3) | 'Cut' values between thresholds  ( Soft Thresholding ) (3 Channels). |




## Blur
| Module | Description |
| --- | --- |
| [BILAOA](#bilaoa) | Orientation-Aligned Bilateral Filter. |
| [BILAOA3](#bilaoa3) | Orientation-Aligned Bilateral Filter  (3 channels). |
| [BILAOAEX](#bilaoaex) | Extended Orientation-Aligned Bilateral Filter  (WIP). |
| [BILATERAL](#bilateral) | Edge preserving smoothing filter. |
| [BLUR](#blur) | Gaussian/Box Blur. |
| [BLUR3](#blur3) | 3 Channels Gaussian/Box Blur. |
| [FASTEPS](#fasteps) | Fast Edge preserving Smoothing. IIR (Recursive). |
| [FASTEPS3](#fasteps3) | Fast Edge preserving Smoothing. IIR (Recursive). |
| [FLOWPAINT](#flowpaint) | Compute 'Edge Tangent Flow' (ETF) and 'Paint' along direction. |
| [FLOWPAINT3](#flowpaint3) | Compute 'Edge Tangent Flow' (ETF) and 'Paint' along direction. |
| [KUWAHARA](#kuwahara) | Non-linear smoothing filter that preserves edges. |
| [KUWAHARA3](#kuwahara3) | Non-linear smoothing filter that preserves edges (3 channels). |
| [KUWANISO](#kuwaniso) | Anisotropic Kuwahara (WIP). |
| [MARCHINGS](#marchings) | Experimental Marching Squares. |
| [MEAN-VAR](#mean-var) | Compute mean and variance using Disk kernel. |
| [MEANSHIFT](#meanshift) | MeanShift. Edge Preserve Smoothing. Use this instead of ThrBlur. |
| [MEANSHIFT3](#meanshift3) | MeanShift. Edge Preserve Smoothing. Use this instead of ThrBlur3. |
| [MEDIAN](#median) | Median Filter. |
| [MEDIAN3](#median3) | Median Filter on 3 channels. |
| [MTBLUR](#mtblur) | Motion BLUR (1 channel). |
| [MTBLUR3](#mtblur3) | Motion BLUR 3 channels. |
| [PAINT](#paint) | Set first 2  Input as Outputs of FLOW, and 3th as Source to 'paint' to. |
| [SHAPEBLUR](#shapeblur) | Blur using shapes like Circle Square Hexagon ecc. |
| [SHAPEBLUR3](#shapeblur3) | Blur using shapes like Circle Square Hexagon ecc on 3 channels. |
| [SNN](#snn) | Symmetric Nearest Neighbour (Edge Preserving Smoothing). |
| [SNN3](#snn3) | RGB Symmetric Nearest Neighbour (Edge Preserving Smoothing). |
| [SPINBLUR](#spinblur) | Spin Blur. |
| [SPINBLUR3](#spinblur3) | Spin Blur (3 channels). |
| [THRBLUR](#thrblur) | Threshold Gaussian Blur. |
| [THRBLUR3](#thrblur3) | Threshold Gaussian Blur, 3 channels. |
| [TILTSHIFT](#tiltshift) | Fake Miniature - ToyEffect - Good with 'Panoramas' Pictures. |
| [VMOTIONBLUR](#vmotionblur) | Video Motion blur. Use only with videos frames. |
| [ZMBLUR](#zmblur) | ZOOM BLUR (1 channel). |
| [ZMBLUR3](#zmblur3) | ZOOM BLUR 3 channels. |




## Misc
| Module | Description |
| --- | --- |
| [DRAWTEXT](#drawtext) | Basic Text Drawer. |
| [FLOW](#flow) | Calc Gradient Flow - Outputs 1-Magnitude, 2-Angle (Range 0-1). |
| [HUE-HARM](#hue-harm) | HUE Harmonizer (Input 1 = HUE, Input 2 = Saturation). |
| [LENS](#lens) | Camera Distorsion. |
| [MAGNIFIER](#magnifier) | Magnifier Glass. |
| [NEWNODETEST3](#newnodetest3) | www. |
| [PLASTICWRAP](#plasticwrap) | Plastic Wrap Effect. |
| [SKIN](#skin) | Skin tone adjust  (WIP). |
| [SPHERE](#sphere) | From flat picture to sphere (WIP). |
| [STRAIGHTEN](#straighten) | Auto Straighten ( Rotate along horizon ) WIP... |
| [TINYPLANET](#tinyplanet) | Tiny Planet effect. |
| [VSPLIT](#vsplit) | Split Before and after (Useful for Videos). |




## Art
| Module | Description |
| --- | --- |
| [CARTOONIZE](#cartoonize) | Miorsoft CartoonizeMe V2 Effect. |
| [DICES](#dices) | Dices effect. |
| [FRACTALIZE](#fractalize) | Experimental picture to fractal. |
| [MOSAIC](#mosaic) | Mosaic Effect. |
| [NNART](#nnart) | Experimental Neural network reconstruction  (SLOW!). |
| [OILPAINT](#oilpaint) | Oil Painting classic effect. |
| [OILPAINT3](#oilpaint3) | Oil Painting classic effect (3Channels). |
| [PENCIL](#pencil) | Pencil Drawing    (Still Developing). |
| [PHOTOMOSAIC](#photomosaic) | WIP DO NOT USE !!!! Tile Photo Mosaic Artwork   (WIP). |
| [PIXELATE](#pixelate) | Pixelate. |
| [POINTILLISM](#pointillism) | Simple pointillism effect. |
| [PUZZLE](#puzzle) | Jigsaw Puzzle. |
| [Q-BERTIFY](#q-bertify) | Q-Bert effect. |
| [SANDART](#sandart) | Experimental SandArt. Find Edges and fill. VERY VERY SLOW! (WIP). |
| [STIPPLE2](#stipple2) | Stipple effect. WIP. To use only with video frames. |
| [STIPPLING](#stippling) | Stippling (static) based on Poisson disc distribution. Module 'Stipple2' gives better output. |
| [STIPPLING2](#stippling2) | Stippling (voronoi based). Very good !. |
| [VORONOI](#voronoi) | Experimental Voronoi Tassellation. |
| [XBIRO](#xbiro) | Aristic Biro. |
| [XDROPS](#xdrops) | Fluid Drops Marbling Effect Art. |
| [XFRACT](#xfract) | Do NOT Use WIP!!!. |
| [XMESH](#xmesh) | Creates a Mesh by selecting the most relevant points and drawing them according to proximity. |
| [XPAINTER](#xpainter) | Painter Effect. |
| [XPAINTER2](#xpainter2) | Painter Effect (2nd). |
| [XPAINTER3](#xpainter3) | Painter Effect (3rd). |
| [XPENCIL](#xpencil) | Experimental Pencil. |
| [XPENCIL2](#xpencil2) | Artistic Pencil effect. |
| [XPOIS](#xpois) | Experimental Pois Art. |
| [XSCRIBBLE](#xscribble) | 'Messy curves draw effect'. |
| [XSKETCH](#xsketch) | Sketch style Abstraction on RGB channels. |
| [XSTRINGART](#xstringart) | 'StringArt Effect'. |
| [XSTRINGARTEX](#xstringartex) | WIP (Do Not use) 'Color StringArt Effect'. |
| [XSTROKES](#xstrokes) | Experimental Art-Draw Strokes. |
| [XTRIANG](#xtriang) | TESTING. |
| [ZDEFORM](#zdeform) | Experimental deformation. |
| [ZMOTION](#zmotion) | Experimental Motion. |




## Histogram
| Module | Description |
| --- | --- |
| [HISTOEQU](#histoequ) | HISTOGRAM Equalization. (CLHE - Contrast Limited Histogram Equalization). |
| [HISTOMATCH](#histomatch) | Histogram Matching - Change Input1 to match Input2 Histogram. |
| [LOCALHE](#localhe) | Local Histogram Equalization   (CLAHE - Contrast Limited Adaptive Histogram Equalization). |
| [LOCALHE3](#localhe3) | 3 channels Local Histogram Equalization   (CLAHE - Contrast Limited Adaptive Histogram Equalization). |
| [LOCALHEII](#localheii) | Local Histogram Equalization[2]   (CLAHE - Contrast Limited Adaptive Histogram Equalization) for each pixel. |
| [STRETCH](#stretch) | Histogram Contrast Stretch. |
| [STRETCH3](#stretch3) | Histogram Contrast Stretch (3 channels). |




## Contrast
| Module | Description |
| --- | --- |
| [ACE](#ace) | Adaptive Contrast Enhancement. |
| [ADVLC](#advlc) | Advanced Local Contrast (Still developing.. ). |
| [BCS](#bcs) | Brightness Contrast Saturation  (RGB). |
| [COLORCONTRAST](#colorcontrast) | Color Contrast:   Make Lighter choosen hue and darker complementary hue (inspired by Luminar). |
| [FAKEHDR2](#fakehdr2) | Fake HDR: Adaptive Tone Mapping Algorithm.      Make a low dynamic range(LDR) image looks high dynamic range(HDR). |
| [LCN](#lcn) | (Local) Contrast Normalization  - Set Radius to 0 to do a Global Contrast Normalization. |
| [LCONTRAST](#lcontrast) | Set Radius. |
| [NEWNODETEST](#newnodetest) | NEW Sobel 2026. |
| [NEWNODETEST2](#newnodetest2) | Testing... Do no use  WIP. |
| [VRACE](#vrace) | Variable Radius Adaptive Contrast Enhancement. |
| [VRCLAHE](#vrclahe) | Variable Radius CLAHE (a sort of Fake HDR) - Very slow, since for each pixel is done a Contrast Limited Histogram Equalization using its pixel neighbour window. |
| [VRLC](#vrlc) | Variable Radius Local Contrast. |
| [VRLC3](#vrlc3) | Variable Radius Local Contrast (3 Channels). |
| [VRLCN](#vrlcn) | Variable Radius Local Contrast Normalization (WIP). |




## Mapping
| Module | Description |
| --- | --- |
| [BACKLIGHTREPAIR](#backlightrepair) | Corrects extremely low or non-uniform lighting. |
| [CUBICBEZIER](#cubicbezier) | CubicBezier through 2 given points. |
| [CURVE](#curve) | Simple 5Points Spline Curve transformation (X at every 1/4). |
| [CURVE9](#curve9) | Simple 9Points Spline Curve transformation (X at every 1/8). |
| [GAMMA](#gamma) | Forward / Inverse Gamma Correction. |
| [GAMMA3](#gamma3) | RGB Forward / Inverse Gamma Correction. |
| [HEATMAP](#heatmap) | Garyscale to HeatMap. |
| [LOCALMAP](#localmap) | Local Map range using Input Min and Max range values mapped to New Min and New Max Values.   [0 - 100] = NORMALIZE     (Output not Clamped). |
| [LOCALNORM](#localnorm) | Change Local mean and variance to defined values. |
| [MAP](#map) | Map range using Input Min-Max range values mapped to New Min and New Max Values.   [0 - 100] = NORMALIZE   (Output not Clamped). |
| [MAP3](#map3) | Map range using Input Min and Max range values mapped to New Min and New Max Values.    [0 - 100] = NORMALIZE    (Output not Clamped). |
| [NORMALIZE](#normalize) | Image Normalization: Change global mean and variance to defined values. |
| [NORMALIZE3](#normalize3) | Image Normalization: Change 3Channels global mean and variance to defined values. |
| [NRMLZDVEC](#nrmlzdvec) | 'Vector' Normalization. |
| [SMH](#smh) | Shadows Midtones and Highlights single channel. |
| [SMH3](#smh3) | Shadows Midtones and Highlights RGB. |
| [TONEMAP](#tonemap) | Tone Mapping Single channel (Use ToneMap3 for all RGB channels). |
| [TONEMAP3](#tonemap3) | Tone Mapping (3 channels). |
| [WHITEBAL](#whitebal) | WhiteBalance using Gray-World assumption. |




## Math
| Module | Description |
| --- | --- |
| [ABS](#abs) | Absoulte Values. |
| [ABS3](#abs3) | Absoulte Values (3 channels). |
| [ADD](#add) | Add a constant Value to Input. |
| [ADD3](#add3) | Add/Sub RGB Values  (it can be used even with other channels types). |
| [CLAMP](#clamp) | Clamp between 2 values. |
| [CLAMP01](#clamp01) | Clamp channel values between 0 and 1 - The Outputs of some modules can be outside of 0-1 range. |
| [CLAMP3](#clamp3) | Clamp between 2 values (3 Channels). |
| [COLORMATRIX](#colormatrix) | Color Matrix. |
| [DCT](#dct) | Pure Discrete Cosine Transform. |
| [EXP-LOG](#exp-log) | Perform Exp() or Log() function. More precisely: EXP=(Exp(X)-1)/(Exp(1)-1), LOG=Log(X*(Exp(1)-1)+1). |
| [FALLOFF](#falloff) | Similar to Power but with a nicer curve.  Can have S shape like PowerEX and Gain. (to be used as Contrast). |
| [FALLOFF3](#falloff3) | Similar to Power but with a nicer curve.  Can have S shape like PowerEX and Gain. (to be used as Contrast). |
| [FORMULA](#formula) | Formula - Custom Formula ... |
| [FORMULA2](#formula2) | Formula2 - 2 inputs Custom Formula ... |
| [FORMULA3](#formula3) | Formula3 - 3 inputs Custom Formula ... |
| [FORMURGB](#formurgb) | FormulaRGB - 3 inputs 3 Outputs Custom Formulas. |
| [GAIN](#gain) | Inigo Quilez Gain. |
| [GAIN3](#gain3) | Inigo Quilez Gain (3 Channels). |
| [IDCT](#idct) | Pure Inverse Discrete Cosine Transform. |
| [INVERT](#invert) | Invert a channel: Output = 1 - Input. |
| [INVERT3](#invert3) | Invert 3 channels: Output = 1 - Input. |
| [LOCALGAIN](#localgain) | Local (Inigo Quilez) Gain. |
| [LOCALGAIN3](#localgain3) | Local (Inigo Quilez) Gain   (3 Channels). |
| [MEAN](#mean) | Arithmetic Harmonic Contraharmonic and Geometric mean. |
| [MEAN3](#mean3) | Arithmetic Harmonic Contraharmonic and Geometric mean. |
| [MUL](#mul) | multiply by a Value. |
| [MUL3](#mul3) | multiply 3 channels by a Value. |
| [POW](#pow) | Standard Power. |
| [POW3](#pow3) | Standard Power on 3 Channels. |
| [POWEX](#powex) | high values decrease contrast, Low Values Increase Contrast - Special Kind of Power function (see PDF). |
| [POWEX3](#powex3) | high values decrease contrast, Low Values Increase Contrast - Special Kind of Power function (see PDF). |
| [SCRIPT11](#script11) | Custom VB6 Script (1 Channel). |
| [SCRIPT33](#script33) | Custom VB6 Script (3 Channel). |
| [SMOOTHMM](#smoothmm) | Smooth Min/Max. |
| [SMOOTHSTP](#smoothstp) | Smooth Step (Threshold). |
| [STDDEV](#stddev) | Standard Deviation. |
| [STDDEV3](#stddev3) | Standard Deviation 3. |
| [VALUE](#value) | A constant Value (No input, only 1 output). |
| [VALUE3](#value3) | 3 constant Values (No input, only 3 outputs). |




## Quantization
| Module | Description |
| --- | --- |
| [K-MEAN1D](#k-mean1d) | Set N of Clusters. |
| [K-MEAN2D](#k-mean2d) | Set N of Clusters. |
| [K-MEAN3D](#k-mean3d) | Set N of Clusters. |
| [OTSU](#otsu) | Nobuyuki Otsu Multi-level Thresholding. |
| [QUANTGNG3](#quantgng3) | Growning Neural Gas Quantization (Also available in Quantize3 Module). |
| [QUANTIZE](#quantize) | Simple quantization. |
| [QUANTIZE3](#quantize3) | Quantization of 3 channels. |




## Uncategorized
| Module | Description |
| --- | --- |
| [8COLORS](#8colors) | Retro 8Colors style. |
| [CANNYEDGE](#cannyedge) | Canny Edge Detector (WIP). |
| [CORNERS](#corners) | SUSAN corners detection. |
| [DCT-BP](#dct-bp) | EXPERIMENTAL Discrete Cosine Transform Band Pass. |
| [DCTEQU](#dctequ) | Discrete Cosine Transform Equalizer. |
| [DCTFX](#dctfx) | EXPERIMENTAL Discrete Cosine Transform FX. |
| [DIFFUSION](#diffusion) | Iso/Anisotropic Diffusion. |
| [DISPARITY](#disparity) | Disparity Map WIP. |
| [DISTORTION](#distortion) | DISTORT, a set of spatial Deform algorithm (Rotate Too). |
| [DITHERING](#dithering) | Error Diffusion Dithering. |
| [DOG](#dog) | Difference of Gaussians  (R2=R*2). |
| [DOGBYF](#dogbyf) | Flow based DoG (Difference of Gaussians). |
| [DROSTE](#droste) | WIP! Effect of a picture recursively appearing within itself, in a place where a similar picture would realistically be expected to appear. |
| [DXTESTNODE](#dxtestnode) | Test of effect performed via DX HLSL Shader. (GPU). |
| [EDGES](#edges) | Edges detector (Sobel Magnitude). |
| [EXPER1](#exper1) | DO NOT USE!!! WIP. |
| [FAKEHDR](#fakehdr) | HDR tone Mapping. VERY SLOW!!! Deprecated!. Instead use 'tonemap' or 'FakeHDR2' modules. |
| [FAKEHDR3](#fakehdr3) | Fake Hdr Durand (Known as ToneMap Durand)  DEPRECATED:  use 'tonemap' module instread. |
| [FFTTEST](#ffttest) | EXPERIMENTAL fft Not Ready!. |
| [FLATSPACE](#flatspace) | Experimental 3D to plane/sphere PCA. |
| [FLIP](#flip) | Horizontal Vertical & Both Flip/Mirror. |
| [FLIP3](#flip3) | Horizontal Vertical & Both Flip/Mirror. |
| [FLOW2](#flow2) | Calc Gradient Flow - Outputs 1-Magnitude, 2-Angle (Range 0-1). |
| [FLOWEX](#flowex) | EXPERIMENTAL DO NOT USE ! Extended FLOW. |
| [GLASS](#glass) | Glass effect (1 Channel). |
| [GLASS3](#glass3) | Glass effect (3 Channels). |
| [GLOW](#glow) | Glow Effect [Look projects 'Glow Constructed...' ] (also colled specular Bloom). |
| [HALFTONE](#halftone) | Halftone. |
| [HATCHING](#hatching) | Hatching-Stipple  - Still developing. |
| [HAZE](#haze) | Create Haze. |
| [HMAPD](#hmapd) | Height Map Deform. Deform by Heightmap (4th input as heightmap). |
| [LCD-DISP](#lcd-disp) | LCD Display Effect. |
| [MORPHO](#morpho) | Morphology. |
| [NOISE](#noise) | NOISE - Fractional Brownian Motion. |
| [NOISE2](#noise2) | Noise 2nd -  Generate Noise tweaking 3 layers parameter. |
| [NOISER](#noiser) | Spatial Deform by Noise (Fractional Brownian Motion). |
| [OFFSET](#offset) | Horizontal Vertical Offset. |
| [OFFSET3](#offset3) | Horizontal vertical Offset. |
| [PALETTIZE](#palettize) | Single channel to RGB Palette using Cos functions. |
| [PYRAMIDD](#pyramidd) | Pyramid Based Level-Details Enhancement / Reduction. |
| [PYRAMRGB](#pyramrgb) | Pyramid Based Level-Details Enhancement / Reduction. |
| [RAMP](#ramp) | Gradient Ramp. |
| [RENDER](#render) | Draw 2nd channel (Foreground) to the 1st Input (Background) at a given position and size. |
| [RENDER3](#render3) | Draw 2nd triplet of inputs (Foreground) to the 1st triplet (Background) at a given position and size. |
| [RENDER3EX](#render3ex) | Draw 2nd triplet of inputs (Foreground) to the 1st triplet (Background) at given 4 CORNERS position. |
| [RENDEREX](#renderex) | Draw 2nd channel (Foreground) to the 1st Input (Background) at given 4 CORNERS position. |
| [RGBSCREEN](#rgbscreen) | RGB screen effect NOT Ready|. |
| [SATURATION](#saturation) | Adjust a color saturation separately in each color (R G B). |
| [SCRATCHES](#scratches) | Scratches. to Simulate old film. |
| [SEPIA](#sepia) | Sepia - Vintage. |
| [SEPIAGRAY](#sepiagray) | Sepia - Vintage Starting from GrayScale Image. |
| [SHIFT](#shift) | 'Shift' left/right - Very useful to HUE shift. |
| [SHOCK](#shock) | Shock filter ...  Still Developing. |
| [SKELETON](#skeleton) | 'Skeletonize'. |
| [SOLARIZE](#solarize) | Classic Solarize effect (1 channel). |
| [SOLARIZE3](#solarize3) | Classic Solarize effect (3 channels). |
| [SORTING](#sorting) | Pixel Sorting. |
| [SPLIT](#split) | Vertical/Horizontal Half Split (Useful for Stereo Images). |
| [SPLIT3](#split3) | Vertical/Horizontal Half Split (Useful for Stereo Images). |
| [STEREO](#stereo) | Stereo Anaglyph. |
| [STIPPLE](#stipple) | Stipple effect. Most for Videos. For static Stippling use 'STIPPLE2' module. |
| [TEMPER](#temper) | Temperature and tint. |
| [THINNING](#thinning) | Zhang Suen Thinning (Usually it'S better to apply Otsu thresholding before) [Similar to Skeleton-Module]. |
| [TILEFY](#tilefy) | Create a texture repetition  DO NOT USE !!! (WRONG). |
| [TRACE](#trace) | Trace WIP - Still developing!. |
| [USM](#usm) | Unsharp Mask. |
| [VIBRANCE](#vibrance) | Vibrance. |
| [VIGNETTE](#vignette) | Darker Borders /  Vignetting (1 Channel). |
| [VIGNETTE3](#vignette3) | Darker Borders /  Vignetting (3 Channels). |
| [VOPTICALFLOW](#vopticalflow) | Experimental Video frames optical flow (WIP). |
| [WATERMAP](#watermap) | Water Height Map , to use as input for HMD (HeightMap Deformer). |


***
# IO
&nbsp;
### ![Image000](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/000.jpg)&emsp;INPUT
-000-&emsp;&emsp;
*The Loaded Picture.*  
This is the Input Picture resized by current resize settings.  
  


Inputs: **0**&emsp;&emsp;&emsp;
Outputs: **3**&emsp;[red ]&emsp;[green ]&emsp;[blue ]  


This is the main image.  
It is resized according to the "resize by" option.  
The outputs represent the RGB color values in the range from 0 to 1 in floating point notation (not from 0 to 255)  
You can think of each connection (and applies to all modules) as a 2D surface. Where the X and Y coordinates identify the pixel coordinates and the height at that position rapresent the quantity of the current channel.  
If you need to use the Alpha Channel instead of this module you can use [INPUTA](#INPUTA) , that is the sampe plus the Alpha channel.  

  
&nbsp;
### ![Image060](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/060.jpg)&emsp;INPUT2
-060-&emsp;&emsp;
*Secondary support Input picture.*  
With this you can mix and include any ''secondary'' picture you want in image manipulation.
It will be resized to Main input picture size.  
  
&emsp;__Parameters (1):__
* File Path&emsp;Default 0


Inputs: **0**&emsp;&emsp;&emsp;
Outputs: **4**&emsp;[R]&emsp;[G]&emsp;[B]&emsp;[Alpha]  
&nbsp;
### ![Image182](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/182.jpg)&emsp;INPUTA
-182-&emsp;&emsp;
*The Loaded Picture with Alpha Channel.*  
This is the Input Picture resized by current resize settings.  
  


Inputs: **0**&emsp;&emsp;&emsp;
Outputs: **4**&emsp;[red ]&emsp;[green ]&emsp;[blue ]&emsp;[Alpha ]  
&nbsp;
### ![Image001](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/001.jpg)&emsp;OUTPUT
-001-&emsp;&emsp;
*The Output (saved as Jpg Picture). If you need Alpha channel use PNGOutA Module.*  
This is the Output Picture result that will be saved in OUT folder in Jpg format.  If Alpha channel is needed instead of this Module use PNGOutA Module.  
  


Inputs: **3**&emsp;[red ]&emsp;[green ]&emsp;[blue ]&emsp;&emsp;&emsp;
Outputs: **0**  
&nbsp;
### ![Image251](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/251.jpg)&emsp;PNGOUT
-251-&emsp;&emsp;
*Save as PNG WITHOUT Alpha Channel.*  
This is the Output Picture result that will be saved in OUT folder in PNG format.  
  


Inputs: **3**&emsp;[red ]&emsp;[green ]&emsp;[blue ]&emsp;&emsp;&emsp;
Outputs: **0**  
&nbsp;
### ![Image115](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/115.jpg)&emsp;PNGOUTA
-115-&emsp;&emsp;
*Save as PNG with Alpha Channel.*  
This is the Output Picture result that will be saved in OUT folder in PNG format.  
  


Inputs: **4**&emsp;[red ]&emsp;[green ]&emsp;[blue ]&emsp;[Alpha ]&emsp;&emsp;&emsp;
Outputs: **0**  
***
# COLORSPACE
&nbsp;
### ![Image161](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/161.jpg)&emsp;CHROMA
-161-&emsp;&emsp;
*Chromaticity Space, No Intensity information. (Also called Normalized RGBs).*  
  


Inputs: **3**&emsp;[R]&emsp;[G]&emsp;[B]&emsp;&emsp;&emsp;
Outputs: **3**&emsp;[cR]&emsp;[cG]&emsp;[cB]  



![](https://latex.codecogs.com/png.latex?\large%20length={r+g+b}} )  
![](https://latex.codecogs.com/png.latex?\large%20r'=\frac{r}{length}=\frac{r}{r+g+b} ) 

This is very similar to the [NRMLZDVEC](#NRMLZDVEC) module. That sometimes is better
  
&nbsp;
### ![Image170](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/170.jpg)&emsp;CMYK2RGB
-170-&emsp;&emsp;
*Convert CMYK (Cyan, Magenta, Yellow, Black) colorspace to RGB.*  
  


Inputs: **4**&emsp;[Cyan]&emsp;[Magenta]&emsp;[Yellow]&emsp;[Black]&emsp;&emsp;&emsp;
Outputs: **3**&emsp;[red]&emsp;[green]&emsp;[blue]  
&nbsp;
### ![Image026](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/026.jpg)&emsp;HCY2RGB
-026-&emsp;&emsp;
*Convert HCY (hue-chroma-Luma) colorspace to RGB Color space.*  
The HCY colorspace is similar to HSL. http://www.chilliant.com/rgb2hsv.html    http://chilliant.blogspot.it/2012/08/rgbhcy-in-hlsl.html.  
  


Inputs: **3**&emsp;[Hue]&emsp;[Chroma/Saturation]&emsp;[Y Luma]&emsp;&emsp;&emsp;
Outputs: **3**&emsp;[red]&emsp;[green]&emsp;[blue]  
&nbsp;
### ![Image066](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/066.jpg)&emsp;HSL2RGB
-066-&emsp;&emsp;
*Convert HSL (Hue, Saturation, Luminance) to RGB colorspace with Standard HSL, quasimondo.com ,  'Darel Rex Finley HSP' algorithm HSV, HCL or HSI.*  
  
&emsp;__Parameters (1):__
* Algorithm    :&emsp;Default [HSL Standard]
  * HSL Quasimondo
  * HSL Standard
  * HSP
  * HSV
  * HCL
  * HSI
  * HSL miorsoft


Inputs: **3**&emsp;[Hue]&emsp;[Saturation]&emsp;[Luma]&emsp;&emsp;&emsp;
Outputs: **3**&emsp;[red]&emsp;[green]&emsp;[blue]  
&nbsp;
### ![Image277](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/277.jpg)&emsp;HSLUV2RGB
-277-&emsp;&emsp;
*WIP Do not Use! Convert HSLuv colorspace to RGBv.*  
  


Inputs: **3**&emsp;[H]&emsp;[S]&emsp;[L]&emsp;&emsp;&emsp;
Outputs: **3**&emsp;[red]&emsp;[green]&emsp;[blue]  
&nbsp;
### ![Image003](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/003.jpg)&emsp;LAB2RGB
-003-&emsp;&emsp;
*Convert Lab colorspace to RGB Color space.*  
This apply to standard (CIE)Lab / OKLab colorspace the RGB Colorspace conversion.  
  
&emsp;__Parameters (1):__
* ColorSpace    :&emsp;Default [CIE Lab]
  * CIE Lab
  * OK Lab


Inputs: **3**&emsp;[L]&emsp;[a]&emsp;[b]&emsp;&emsp;&emsp;
Outputs: **3**&emsp;[red ]&emsp;[green ]&emsp;[blue ]  
&nbsp;
### ![Image222](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/222.jpg)&emsp;LCH2RGB
-222-&emsp;&emsp;
*Convert Cie Lch colorspace to RGB Color space.*  
  


Inputs: **3**&emsp;[L ]&emsp;[c ]&emsp;[H ]&emsp;&emsp;&emsp;
Outputs: **3**&emsp;[red ]&emsp;[green ]&emsp;[blue ]  
&nbsp;
### ![Image169](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/169.jpg)&emsp;RGB2CMYK
-169-&emsp;&emsp;
*Convert RGB colorspace to CMYK (Cyan, Magenta, Yellow, Black).*  
  


Inputs: **3**&emsp;[red]&emsp;[green]&emsp;[blue]&emsp;&emsp;&emsp;
Outputs: **4**&emsp;[Cyan]&emsp;[Magenta]&emsp;[Yellow]&emsp;[Black]  
&nbsp;
### ![Image025](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/025.jpg)&emsp;RGB2HCY
-025-&emsp;&emsp;
*Convert RGB colorspace to HCY (hue-Chroma-Luma) Color space - For simplicity consider it as  HSL.*  
The HCY colorspace is similar to HSL. http://www.chilliant.com/rgb2hsv.html    http://chilliant.blogspot.it/2012/08/rgbhcy-in-hlsl.html.  
  


Inputs: **3**&emsp;[red]&emsp;[green]&emsp;[blue]&emsp;&emsp;&emsp;
Outputs: **3**&emsp;[Hue]&emsp;[Chroma/Saturation]&emsp;[Y Luma]  
&nbsp;
### ![Image065](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/065.jpg)&emsp;RGB2HSL
-065-&emsp;&emsp;
*Convert RGB colorspace to HSL (Hue, Saturation, Luminance) with Standard HSL, quasimondo.com , 'Darel Rex Finley HSP' algorithm HSV, HCL or HSI.*  
  
&emsp;__Parameters (1):__
* Algorithm    :&emsp;Default [HSL Standard]
  * HSL Quasimondo
  * HSL Standard
  * HSP
  * HSV
  * HCL
  * HSI
  * HSL miorsoft


Inputs: **3**&emsp;[red]&emsp;[green]&emsp;[blue]&emsp;&emsp;&emsp;
Outputs: **3**&emsp;[Hue]&emsp;[Saturation]&emsp;[luminance]  
&nbsp;
### ![Image276](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/276.jpg)&emsp;RGB2HSLUV
-276-&emsp;&emsp;
*WIP Do not Use!  Convert RGB colorspace to HSLuv.*  
  


Inputs: **3**&emsp;[red]&emsp;[green]&emsp;[blue]&emsp;&emsp;&emsp;
Outputs: **3**&emsp;[H]&emsp;[S]&emsp;[L]  
&nbsp;
### ![Image002](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/002.jpg)&emsp;RGB2LAB
-002-&emsp;&emsp;
*Convert RGB colorspace to Lab Color space.*  
This apply to RGB colorspace the standard CieLab / OKLab Colorspace conversion.  
  
&emsp;__Parameters (1):__
* ColorSpace    :&emsp;Default [CIE Lab]
  * CIE Lab
  * OK Lab


Inputs: **3**&emsp;[red ]&emsp;[green ]&emsp;[blue ]&emsp;&emsp;&emsp;
Outputs: **3**&emsp;[L ]&emsp;[a ]&emsp;[b ]  
&nbsp;
### ![Image221](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/221.jpg)&emsp;RGB2LCH
-221-&emsp;&emsp;
*Convert RGB colorspace to Cie Lch Color space.*  
  


Inputs: **3**&emsp;[red ]&emsp;[green ]&emsp;[blue ]&emsp;&emsp;&emsp;
Outputs: **3**&emsp;[L ]&emsp;[c ]&emsp;[H ]  
&nbsp;
### ![Image090](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/090.jpg)&emsp;RGB2XYZ
-090-&emsp;&emsp;
*Convert RGB colorspace to XYZ and ryb.*  
  
&emsp;__Parameters (1):__
* Colorspace    :&emsp;Default [RGB>XYZ]
  * RGB>XYZ
  * RGB>ryb


Inputs: **3**&emsp;[red]&emsp;[green]&emsp;[blue]&emsp;&emsp;&emsp;
Outputs: **3**&emsp;[X,r]&emsp;[Y,y]&emsp;[Z,b]  
&nbsp;
### ![Image094](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/094.jpg)&emsp;RGB2YUV
-094-&emsp;&emsp;
*Convert RGB colorspace to Y'UV  Y(Luma)UV (PAL), YCbCr , YIQ (NTSC) or YCoCg.*  
Convert RGB to YCbCr,  YUV , YIQ and YCoCg colorspaces. 
YCbCr - Very similar to YUV. See Wikipedia.
YUV - Is the PAL/European Standard for color television broadcasting. See Wikipedia.
YIQ - Is the NTSC Standard for color television broadcasting. I -> Blu/Red. Q -> Green/Magenta.
YCoCg -  Luminance , chrominance Orange and Green (normalized 0-1).  
  
&emsp;__Parameters (1):__
* ColorSpace     :&emsp;Default [YUV]
  * YCbCr
  * YUV
  * YIQ
  * YCoCg


Inputs: **3**&emsp;[red]&emsp;[green]&emsp;[blue]&emsp;&emsp;&emsp;
Outputs: **3**&emsp;[Y,Y,Y]&emsp;[Cb,U,I,Co]&emsp;[Cr,V,Q,Cg]  
&nbsp;
### ![Image152](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/152.jpg)&emsp;RGB2YXY
-152-&emsp;&emsp;
*Convert RGB colorspace to Yxy.*  
  
&emsp;__Parameters (1):__
* ColorSpace     :&emsp;Default [Yxy]
  * Yxy
  * Yu'v'


Inputs: **3**&emsp;[red]&emsp;[green]&emsp;[blue]&emsp;&emsp;&emsp;
Outputs: **3**&emsp;[Y]&emsp;[X,u]&emsp;[Y,v]  
&nbsp;
### ![Image204](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/204.jpg)&emsp;TECHNICOLOR
-204-&emsp;&emsp;
*Simulate old 2-strip and 3-strip technicolor films.*  
  
&emsp;__Parameters (1):__
* Select Strip      :&emsp;Default [2-Strip]
  * 2-Strip
  * 3-Strip


Inputs: **3**&emsp;[R]&emsp;[G]&emsp;[B]&emsp;&emsp;&emsp;
Outputs: **3**&emsp;[R]&emsp;[G]&emsp;[B]  
&nbsp;
### ![Image091](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/091.jpg)&emsp;XYZ2RGB
-091-&emsp;&emsp;
*Convert XYZ and ryb colorspaces to RGB.*  
  
&emsp;__Parameters (1):__
* Colorspace    :&emsp;Default [XYZ>RGB]
  * XYZ>RGB
  * ryb>RGB


Inputs: **3**&emsp;[X,r]&emsp;[Y,y]&emsp;[Z,b]&emsp;&emsp;&emsp;
Outputs: **3**&emsp;[red]&emsp;[green]&emsp;[blue]  
&nbsp;
### ![Image095](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/095.jpg)&emsp;YUV2RGB
-095-&emsp;&emsp;
*Convert Y'UV (PAL) , YCbCr , YIQ (NTSC) or YCoCg to Colorspace to RGB.*  
Convert from YCbCr,  YUV , YIQ  and YCoCg colorspaces to RGB. 
YCbCr - Very similar to YUV. See Wikipedia.
YUV - Is the PAL/European Standard for color television broadcasting. See Wikipedia.
YIQ - Is the NTSC Standard for color television broadcasting. I -> Blu/Red. Q -> Green/Magenta.
YCoCg -  Luminance , chrominance Orange and Green (normalized 0-1).  
  
&emsp;__Parameters (1):__
* ColorSpace     :&emsp;Default [YUV]
  * YCbCr
  * YUV
  * YIQ
  * YCoCg


Inputs: **3**&emsp;[Y,Y,Y]&emsp;[Cb,U,I,Co]&emsp;[Cr,V,Q,Cg]&emsp;&emsp;&emsp;
Outputs: **3**&emsp;[red]&emsp;[green]&emsp;[blue]  
&nbsp;
### ![Image153](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/153.jpg)&emsp;YXY2RGB
-153-&emsp;&emsp;
*Convert Yxy colorspace to RGB.*  
  
&emsp;__Parameters (1):__
* ColorSpace     :&emsp;Default [Yxy]
  * Yxy
  * Yu'v'


Inputs: **3**&emsp;[Y]&emsp;[X,u]&emsp;[Y,v]&emsp;&emsp;&emsp;
Outputs: **3**&emsp;[red]&emsp;[green]&emsp;[blue]  
***
# BLEND
&nbsp;
### ![Image127](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/127.jpg)&emsp;BLEND
-127-&emsp;&emsp;
*Blend - Mix the first-channel with the 2nd-channel by an amount given by 3th Input.*  
Blend 2 Values using a 3th input-parameter.  Inputs: A,B,C . Output = A*(1-C)+B*C.  
  
&emsp;__Parameters (1):__
* Power(0 or 100=Linear)&emsp;(Integer)&emsp;Default 100


Inputs: **3**&emsp;[In 1]&emsp;[In 2]&emsp;[BLEND]&emsp;&emsp;&emsp;
Outputs: **1**&emsp;[Out]  
&nbsp;
### ![Image128](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/128.jpg)&emsp;BLEND3
-128-&emsp;&emsp;
*Blend 3 - Mix the 3-first-channels with the 2nd-3-channels by an amount given by 7th Input.*  
7 Inputs: A1,A2,A3,B1,B2,B3,C . Output1 = A1*(1-C)+B1*C , Output2 = A2*(1-C)+B2*C ,Output3 = A3*(1-C)+B3*C.  
  
&emsp;__Parameters (1):__
* Power (0 or 100=Linear)&emsp;(Integer)&emsp;Default 100


Inputs: **7**&emsp;[R 1]&emsp;[G 1]&emsp;[B 1]&emsp;[R 2]&emsp;[G 2]&emsp;[B 2]&emsp;[BLEND]&emsp;&emsp;&emsp;
Outputs: **3**&emsp;[R]&emsp;[G]&emsp;[B]  
&nbsp;
### ![Image119](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/119.jpg)&emsp;CHROMAK
-119-&emsp;&emsp;
*Chromakey Blend (1st 3 inputs: Main Image, Last 3 Input: BackGround Image)  (The replacement is based on RGB-replace Hue).*  
The replacement is based on RGB-replace Hue.  
  
&emsp;__Parameters (6):__
* replace RED  &emsp;(From 0 to 255)&emsp;Default 0
* replace GREEN  &emsp;(From 0 to 255)&emsp;Default 0
* replace BLUE  &emsp;(From 0 to 255)&emsp;Default 0
* Threshold&emsp;(From 0 to 100)&emsp;Default 0
* Smoothing&emsp;(From 1 to 100)&emsp;Default 1
* PNG Export&emsp;(ON/OFF)&emsp;Default OFF


Inputs: **6**&emsp;[R]&emsp;[G]&emsp;[B]&emsp;[R2]&emsp;[G2]&emsp;[B2]&emsp;&emsp;&emsp;
Outputs: **3**&emsp;[R]&emsp;[G]&emsp;[B]  
&nbsp;
### ![Image006](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/006.jpg)&emsp;MIX2
-006-&emsp;&emsp;
*Mix 2 channels.*  
A wide mix/Blend function. .  
  
&emsp;__Parameters (4):__
* Mix Mode:&emsp;Default [Weighted SUM]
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
* <<A    -    B>>&emsp;(From 0 to 100)&emsp;Default 50
* Swap Inputs&emsp;(ON/OFF)&emsp;Default OFF
* Clamp 0-1&emsp;(ON/OFF)&emsp;Default OFF


Inputs: **2**&emsp;[A]&emsp;[B]&emsp;&emsp;&emsp;
Outputs: **1**&emsp;[out]  


You can see example of this blend modes by Expanding here:

<details>
<summary> (Expand/Collapse)

**See more ...**
</summary>


![IMAGE1](https://lh3.googleusercontent.com/aHMh7pApCWPX8LVhHnnY77MXpV5IkLDmUWxBq4v7Q2N3CM7CG7M1kLsTvTG1WOs0eKgWiVEIHrUVcyoWn7ZlC5LqROSt-8sTlHUaqh_eRI3cxut6bhaCDT7WAex8eEHB-VcfJ__fc9g4uHRZfhSpLzVIp9QG2KRhKI4w5F0r0rPX5_q_xuHks01hKZl7euT_MdbrCaetxb-mTHUSdPTdjfLgRcTNNvVSrEz967-pvMr97GlPUtT4QTydAOHykBl5vxosH1cYefvHuJPJamFY1i6TnxqebUClDqpBFe3ZH8zoziCJBmX5b_vc_TOG5GCdHyQwDdW3C0NTIpP8ZlBtkRuO1MCuzI2KgFaJatUOP6tg-Km2y2Qzje8QcoL0mOJsRUHVYa0S31ZPXbv-O9ZyrHUsWedwxK1s5gNUneuA-PDAV26D13bne6Ssxr5YI7hTdkaBSkhUlKLM_gW7jpzqwhyLJvBHljNyh9Q4Cnbliejkvj_vb1G8abgtkYJQAPN7oiM4HAIv17vNW7RKKlkozgrfmpq68NKLElODrX1JS5SPQcf5zJN46MzeYyuboOwgZNytUaMsSHItChlAvZQCCsUira_erPSHkSwCPiX2eBtQHSxOGVpd1Y_Dj4g-u4JZ3h14w7-QnfFo7e_-rXrdOgsfSZMwuAX7u90J-3cWQzrQiDlA7FIAyhQGPh_Fpi3RDKTreuaE_AakAZAZOpx6WxGYcs73oeBhMRcHpjdfmNMWm8Gk=s400-no)
![IMAGE2](https://lh3.googleusercontent.com/6vbPQibKPpkATRz2kGimEMf3lI89kGWONh2sAJjG_QaakRDxH4ft89fpBxqh7EH1j8VZ7E0axjOeuMW0pFWHooc5ZPaErKo7JmTxIrXeVxRAb6ErW9AfOn0RIbRGW1uG3FMx29GtaCagwJBGcc5GbiYLXe0JP2qTXT9p3gorO-6TSL_9ZYMqgy2sJ1EJghfmUJ6cmrbKGxnv29vNwpu2664EIxAI6o3IWSGDIDqKDlAbqhijXaXfoi2-634c4a8GGX0x_OsVpyYUKIlz0Dq9qxiIR4T_TOiMl26M_HyqexmezTlSKzkOI3cDtTuwrjjjsOqXNI3osFYhSL1y9uqdIOZYIYgt5oTeyJTvmHfMkJlzQMGWG3AXKorAX107serfNLzWW2zBid5RucrZilr2kCwU1SONOLy7NbmXdqZ5GuQ84pyLAnVZc945wMZKsj8LkfRO70sndlTl8wpHC2EaR2Kav2AiR43dRl_cu6GtYQwdj2YMPy9813G6DC0iVqCEbpNVDZg6RkX4t2BhMIlLjLTqExlubY8K-3HmnJOAj3PS14XqmvR24z93O4_dGsjprJm3BJpl7AU8Bud8_8T6gDjkNZcdKmy8rbF2YLDfVtSvnNNy0DMfEqPhHpPNbxo8gJg5QI-Okt6V9i0v3iuAB526AOlNt-7SBNDrfeTB549vJNTGs8CrMekGGPaacGSmXfMzGNcbboixD957wJ0K3Oq3Om0a8YErIc4vh_3U8q1nG74k=s400-no)
![IMAGE3](https://lh3.googleusercontent.com/nHwIFGIkomXH0RDB5feA4SKWFNXicfgOoWppfRB-GfOJZEVjuhpQirzE3upEVvMKOHyM3mE3hcQs83jBiMN61YSFP9lH5e_rJ4NuzoiwFF_EWCotNZ7SyxtXPAmYFkTploWRCQDh0jUdH8xIlHYA1sz3hnv8DBq6G4gg2uIcred3b4zaJKxOIyGha1RxFCnHesd64a-XSZ2lWT-rIB6VSaG7T3GIGMyzAbpG52Te4GzZbZKHt0HGFPAVszTEVDsxJj9qjp-X2zF-_V0BvXHjpTWHW-wLLcDKECRpBylsG8TEWOkdvLCfVCz7xRfKm3UT-ghz-NPkt5F47Po30R6X2b3kFVYt6Y45pJS_rUMmkv8ysWFaOI8EoTqdN_R0jsDwlCvON2VX63sai9yZ_eIn4sYqHWCLmyK-BYBgPpZ0M9YlYHSRXuhleq_XUSin-XREcVQkf5YLXWp7FoxZXmpX0x8Nxk0cySGZoUoQEl3Hsquwct_FxLhhW-oij0Ovwhyt-Py1fxBtzfEj9ShSW7AdnyxRoGHDQNuTmb-KJPoe6-K8ghXj25HU_HRaH5lgbdUjCdNuMCfnf482qLoOhxgI_HgGyZuzCGZ9IIRA-GczFPmq1f-cYS5xz1GJILCInt4IF6gXwIH93GK0XgFDuJYlzMv_AHpTT-rmqH5GR6q-tik0tXhTXyAcSRun6jWpmC417UthK5ZP9quxvW-IBa4WGRaI5YeNe6Pj_G1odccjljyHccgm=s400-no)
![IMAGE4](https://lh3.googleusercontent.com/K_SS1HpyriCBUhBBy8oZQWMP76Sugny6KmFgzb-nzzUrFL3U7Fo9ZAEqhRgCPNspd_mBQumXTX_mAiEjs3b1BAYElRgC0ka3kCjpkGo83r-sZDu6xuh7HVzwhZKQBWna9cRDCcKZwigRoFHGOQN_H4TuDze_tZsAVwnAa5oYZCHRx7tUPC-Dab3CuqQouzbz2xZUL9Sf2PAfk3oTiT4tqkfiJALvpnrF4dXgrmttacZK1-3zbpHF5lzitJzV0ouovHjoN8EsIx7gmZlwoCbpQD1cZ5z-Q6AsRvcXRTkeOs14KaLyEoWIJ25Kx6fzhOBNCKSjK6H61sWjXddpFBAI2xlskCGMihzod6rOc5cvbq4tfHG__IuKYpCpkn1FCJ2alTOqM1S7W_rGJYLlcgpcaGrj7Kg8fMvaOxUzQFSkkQas0jtp72XkkDkN6yPK3galXU1PuDoB0GCicuZwFcYLQmjtlcAHaitDMA3nD0AJdXSqlXdsJBqVgWFvTKN2HjlMdqBzwMpfHJVFJccQLMhbRkeVsXrxoedqLpeb2Jl99Qr8j83TYwAaoBe8fMUXvC_mKRfgssBiLDS-E4_DrEu1JoECmVQsUa6Sg7jfnOT-Quplob2h1IV34NqmY3SJokxswf1SMU-qR_1NMOPzWnlR41W--C23iLzcbg4cgnnCvgpt5576PvAkdsU6Q8rpC1mkbwi-El47PoobcXaHc23SIkKNYj2WOgfvKwvP5zpuHhApREuA=s400-no)
![IMAGE5](https://lh3.googleusercontent.com/-8Qpn_VjCT3r7hvxJFh82SU0cMUCkmPCZ3RpSmCvgIefGkBocHl5lWl6Eo3P0iWixtCI0n7wV0WU5okF069HVQ7OU4dNungl-30HOnPVBePeHRZm7SZ-WN_UL7mcFhrc3Od8lHaFQ2VLsO2vHQBfkZlNtoRWSCNNAKmx7arfPtV3jDCOhm2teImu9-hSPj-UUKXwUiOo-RyW5aotAg16k95O6551ooIEG-HsyF90t4dDyD9xRDs7VBMOkoDvP6tsvrlNP4KFBtTAOyllXazmG2eFpSZhEwYbcdbGDFMAifnTrfM56xixxxN0MYys3Jl9eIWtJ7ezDY9_9n-12EQeAK7Q0zWwCGXKKssV5TFvx2lww5o61xHRAxYLNsYeJTI3WkCVye35kOHhKukiiGz6KbdBF16ygMyhPCaqj_LJ9h7chEaGxRHnfgcZwlOUbjoFK1hNrA9od87KdIV1mvrX0KS_Atjednub0OO2C13hObNXFDej70FHoC7UezubbzBQ_lb274XtTUR6PqqS72JBh7KOrk0irhESf9DO3cd1mbRDm2QR4Hxgq3VGnsKLorVeU_PA-0ceuYmJ855EXK5bT6m98SxisLlT3XzcxkWnAiO2ph5JSADcAU04UR88vhp21WnDnPb9LVdHX4CtTSoj6AXz74rHCx6QECBeB1JXd6piEJ_j1eGWYcsWz6jRyLq1KdLdFQ6fLNrzMpCNdZtVhZFSoTuz_-6M6qCb5275XND2_2XA=s400-no)
![IMAGE6](https://lh3.googleusercontent.com/mpAF3Iam_u6W_7eo6KG0lJWK3AIuYm8HkDLNhSOfd9-tKz36kLXmN6BKCCnFk02NOTGwykePYX0ao9FoNMyzOJSTZGpYhK1CthwgoXUmW9mDZVI6rGUK3F94jPL-boNsxngOrwbqMUDpsF42ej4hKBzyWvF69TzoyUKpqQiZ9R3Wp5HVlMTzOGrhTR52hYJH1pDsxHAV1SxohV6GngXA--sBQ6FZ2B38bM-mxBksxZftX40kteISzjWXwL6M_WAVQJDa-THwj6EqTohJCKMovrt753wIVTFxWXCwd3Thyi451uWnO8XhpkUPF04R8W1rxOwRVu1s4YRhHew1gt564lyLW-dROKJGpa2EYl1PRUoook7BJ1F2a_q_TJ0R09G3f_Z9_FXlASTyHM0zLwUvadc0nn42u0Ffi9PobMIBeopiUFKt46AFf9asJzcuRMAW5fylm3m1kce_ZkqYeHDQVv4vgcucNI-UIgdk7_Klvi_SxpJGnDb9asKjmxgLL8Vt0ypiK-5EvE4lpP2eBAmCWDvsKOOFICJzp_JHsekPKOjY222g1UgJlWSvo1ihbVmfhIjh4po9UDRTywDHsRdm0T5W43kMvz9EGOY1N1oHRmNlZOxehQ8DX4X1hhUCdnxwvAgOGLtizLskjJtHzGaNcaoCeMcuJ-nOJ36Zh9I0iFf58Qeh5gzIdzZkKW6MfXiNeg9bBjNkb6LdrTVQC9TXdFTw0CQ5-Px0N4LMgRcTyErktpJb=s400-no)
![IMAGE7](https://lh3.googleusercontent.com/yiBuhfvpcX6icMX0dudeyNhzBtJhMTc-JkU_NSEalWlSrDi_RodJvXsjasnl7qPuEchJEblYD38VXNdaAJKn_Eh2wwWYME9Xt7nVSc2IPHBVQH_-vYYjk_taC-h0MRKOEz-8dCQGR2EtioGRfN9zVSuDITMUGR3trGDDcXAF-CvROfgMs5CJVuCYKuKnfdMawS0pjA2eC8OHXGFmCpSba0PEW6WiMTJ_MedLl_UmJlXnvYtx3UqGt2EkK4wD9u7IzQZgiOiftAtD725FBUYC_XzhFALbuqj9TWos6KdM98s1P8rqJR5V15JryIBcBQiBf2mM_Mk6lkqHjOHkROJYKg6C99xjEKgYIvBqBDMYHV1AKCUx1DfjXHjYBg_RpH8rzLgrq2nIW9HBkQ9bLExq06qY2qoo6g-MadAeDnBvltDADJmLpb1m90mIDtWD3HVEBt4ISBX0A_fsp0XOkb2THTDhjql1CAfVuDYWsB2Wy8IwLgJ8-A0GFyx2V3JI5Uda3aBX2S1vuHEMLj-J0ZLlh9TYKGAQPB3jL5d4-zLddFS8eYaLHa3zgpUgCM_HswqCx-rLst37JnIqf0gcUngYsqJfIEbuYor97d8jfhXG_WmRj6qF7WJNZNoUQ5PvH-RwxG5XE3AwSYHAKGps78Rx2bAjeO0siA-xN7BTJZB_FdMZjIc0xB7t_YDPMZDZI_GM3c_hdGmO9fsOgqajGIQGnMm5KPSwPkOHhL3DSlsphGKYaZpU=s400-no)
![IMAGE8](https://lh3.googleusercontent.com/kTJLxWB5bAh2p1lgRZLTY8E_xA0Fn3kxWz1iYvAKfuXYiuAhGzNzQk17VjaypGWTt4mHpN2iCNnQIzTCCjiL1fihYzKFcDTK7E6ZQAzE9prnmkI4XluvwwX4NZAm3t42HcRhbSz1NRLJK0p4ldY22oKhgZJP7B_r1MQYZuFIpdQsD9YdagKk_zMwQsLrW829fJN5BXq_pIluCrXw6r6JuuIMsi3G4UXFx_a7V7ft9aM4S0RbGid7rSh0VliMujBTNgb4c0eed9fjGhG_jWzNoqPEoLgsnT2cx9LKJ_5VsLXFn5blLWyQeBET0LK5nIbZaTr2Ha3SBlCkSeYFjX1HzzCZrS-_Z_-7xAKnf_ojZh6ylM-eMsRHLMc4MKvJ0nNOg1XMLjhtMozC6qCMcnZsyZ38ILazzy8BHQoPR5hhP8ATpmTa_dCXdZbpTXl4AOJPK6CLTV8GOR8Av5LqaAw8oCgkDXZ2BK346tCF5HC1a34vmW9CKJ9et-I7vP8JduWSi7o2dD9s2gk2UADTRqLWX9qnZVRsaXkpLhDfYJVs_le4n2chtKRoINqZl3jwzBLikShMtboSEuTWak9UW1UrVmQGUjQt5CAdc82W-xG-VbSbopcdpAUYdYcjWbi_sfF11A1qu8TF0mH2bonGQMl3oypc3VbMOmoJL2inqXdqEu4NWHH2CV7bikZeSICBdY_vUpbMxR8zbHm3PWn0yQo1ACIv39NAvDfaXKlQ3HleGX9Grnsb=s400-no)
![IMAGE9](https://lh3.googleusercontent.com/qdELIR4jsFOCIz8EYb_MZ-MSsPnP-RxT0FppHR9BhZX6N0edTycU8jTkgRreMpJpq1naZ2jNw2GNBCvJfrk2AUv9UVB4fBj8HkKaYXE7PK_U5DfP1aAA-C-6bbjuMgAb8G07bJB_Yy3-B-gqiQRS8ioJnU6pBb4e4rdN4_fu12AMHLhGue6izRftwnFXDxmw0atVSApbjoriGMxL57HUo7mkQU9JWKL62hE8eGZEGV32LoWjqcUOLOAKlMDxOA1cQqrT1XmafhpLhZ0MPyUunVa88uGo9GKfUsmZfVzhLevPvC8Q4pyci0xWc8RxFgZ7yKlZvZ_AzcrpcTWXAfaDYSc0JUoGh3bd4-RItugw4oDLNSZaBmhkuMRGYOw0vvrx59wBaoeR_1NNOrX5G9v54l_Z7hRDXNKSfITq5Jy66eCZoLMc8Bcrfj2J3iNHET03IaqGe0vpzhlmJRP1zatxfKC9PUuSqPT9zjRpP3PyMOVs9fLkH2QQLuyNIWP5IbBfcclLyu_hk4N9JRhc0Vbbuup1g13quIshVNX5HHDipfl-r5bzmaC5II-lyNlJvaY79o_srJ2xfa2qu_se5gYcsHAQgguuFBj9YxWUXQpuU5U-O32vbOtkvAw5D-qV8kaH26KpUJZeACWUk37edUzT4Gi-TJtZNDllXcnX6eJWP9hT8SfyQgb8ZMOzqTwtMy6Q9waX3eayMq57Ii4EaayEZCsy0OwNy4_s2cAhchBsNhg7QgCs=s400-no)
![IMAGE10](https://lh3.googleusercontent.com/D18-tW0dB66rmZ6QJYxfriME90yCKWBrKBrzKxsNd0maffUAuyBRbh8vxsXbijsPkV81nga0KZxi99sdshg9kdI7k2T4nXJzMoWK_j1XARMNeW6xlA2ugYfr1zeU6nrfKIk-90i2RwUS8-KE0QoG8WQ1UTK30v_yAfmuXF-7j8qt3d7r_0-cdsqZfovdNaLKud-loWX0ianSL9kC0t-2kuwp96HeuaGObg5-K0G-Tivr2AZGMkSO-9fUfLC1RE_jcUwm-V1LgSZVPj-i-Z3uk6piMQajiC1SjdPM_NpP5PYGEveEsmNWWpxl1H-T0f-T5uR0Wp3ynzwunMDNhNPzGGSA5XBdYYVgViCVq2Np4CSwSG7hVMVExBz2O9_1UQTcMYaMTWjNEDLK4bH2nI0TYTX9a1ujHVjZF5rSvgkssCQ-ingr9RINnhoGF6pibNch-D-JAvcakP0CGrbPeh7yG8kCJwax3XJ71Yjgy6CPC6GesL8ywDpsBe2ypHUPfZuZfWMOJiq3D7RuNkzAvBcWl-7Hpk5WkO21jxOTl1aNMfUvs--kyvnvmB84dsd6hR4PpZdnY5KBmgIRLAlmzOKY_FRlYsn299C0QOjJhhkoq-bKkId6aymdCHhn7_WMI6MC9YyL1b_8qG-zslqTNGlYaHOQz6aaramSG3FENQvE3FKumCdurr9ZQRLsNgdczrUmD57_JUyn0UUAUR4_Um6RPnD4vYqbEkhgYFVmyzGRTihR8Z9U=s400-no)
![IMAGE11](https://lh3.googleusercontent.com/5R2Wi_gxFozRCHAtIkcz5-iqzZDTi9Q8KoS5EJGVprtKCqshN6ks3XAAuJktgipaqol9DcCcv_rmo6q8TkC-x1zVPjmjg2uhry0so0N-ZRXuwt3eCXQKMfunlCYfIxkm0G0M_92EJj9m9wuTU_qAN1TQRMX0TBKLOPaOunpBjWMaZcOPfVmoUj0pRLIvvU2qYxCmc5DGAZ14hSfInECqBAaXWkpvUCl4wSaOgJlKc8BzoK4mS1xNaga4-Cu0GozG7HdNmOXZPoeBk4CnKoG0KaeJwD5hX6sJxGyIwBe3rEV0imWnTcBnrvJCYBXdbuihltpnHL4lSbjzIRRuI4mY9zzOEBHcJw6xbCg8zQUlUUBoG5FOzl0HZ2ZOvurGHhNWhHmVMsdPFy2kzbOKY-5caOxu1--56lGLTI8ky32O-6Khh66W2ZcuT6yJ32YVzcLb8p-kEeKAAIVPaqvKlSk4-qyFBTF2HIF1u04puNaT_DvLKf1blQuZnJUlMJ1HJHxlzOV97kEMUy8E6er2Ireka61BCHMWRBchy1sJdslbcvdOXofsjJpd2IypRQWdw2wOCkhQk0YmqNHTmlroYl6yWcIEfGFzQ5-m49IwQ2bu-yZqMpfP6VVikixdGwM_Y7MNqB8l1lBpQmA_Q4SyM1FqS4VZyCLpWV6sxZC8MJLiPEDLylyIoIhEmNZG2UcNxmG1hUrEl8Ab_ZRGNTgoZuTijnqS4jS59hmS-qOvdFFTjvrFdvBG=s400-no)
![IMAGE12](https://lh3.googleusercontent.com/rALyWE0nRonqsM2mfoWZFqVmHXsXSHMLwzD4iNURFWofzH8N49LMzy6b2i-lD7jmP__Bqgob7q9HJ8okNt3pCb5q9BNKkQcihxWRmwdQr_1IZaWrZl6CC7U16qBbA92Gy-Ov9b_8S294liKUVqGNtqZqbJufMb3Woll8ulF2LKZHGJ-tPm8JvpasbjBIzrVuKmvAfEfDvil_ugya0gDxAKHniZXYBZ-eK9WO3eJh9MKklPrwC_8sBg8CTmqqcCK_qHyJ5fA43eVL3pZnTeQvABefXEOyytblEfLuZMhVEXCTHRiyqacbGFQr-JG4wzaltEG2kTmMdGMPRIzWDCoIl6aS1_rKo0g01EFxfoHBIUlEkyaiCUOg_e3xtHI8UBueF9l5_2xWKkp1LuKCqzeSedNqiJNiGHODxaRbWmX07HeELqhFqGVVA45ry9kjwSRYVAWBaGJmhiRnov7Nl5hnuCVTeAljxshT_0a5nBvrTXXPRLv0woRAi5HFaN2-cTL-IctShZGElVTbHQpYtkSUcH3NV8IdmG8AlYFz6cXyP7N3R2NhcTT5gNTnDd1SicQwnifFt3B6u5ShqZdCGIYLElFHB20a8769kmeK3ycMZl5KjCqvqGYYiSkm1GaM71vEHK3Z7YIzqrKyrGPPP67sw_I5PJ4AagySREEwaI59kWJfpj6EtVJsyRoIr8_xbhKVBl7rU81mzERvnrfh7-JCYOfnDmxDWmTW9Lwg_WUq7ap78vtm=s400-no)
![IMAGE13](https://lh3.googleusercontent.com/OLVvXsqmWFqqmAfXgATtV4Y3CsBRxr5IpipSlxjxcj_L1ZyF7_boR0BSRDrCq13BzPt75sz2kVhJaCypFNPFe5yG6OekaYlj-AWkB2x91avLweFmtUL4GkIqxhttkEL-r_FUzaFuUUe9eGobL2kOnH7PNBGL5ROul3vCC65s5ps5C_i-c0njIAbYczL8d0yeFV2ND5ugzi4Xk83ODBy4iYo-cfq7hisb9_CA7XVt8z1bhRWq8l2dn3cu6a3VjZ-BElGxHqPV2qKAYzE6CNPMxyITtyeepaxIutZjUNj9SNRwvkEujnKogxG9dOpugDezrfooexkeK6Fsx-T6_pScaAlZ5il4fgs5fCJBCK4Yh40Nzq3BOPoTB1o4NWgTR-F3XlOlPdqIyQyNO2rZWKaaQm-lq0564Dd7ISdAYN_FVZyt_jTzHrxRkoejRmT9YjsgJjpCHqUw_MO07yN0zcrjfnPtG43BwV_BmBD73NkzF5164gKrbz_hSfTqgpFi3_17owqI5H7HxI2VoClQ8RaCkHVSG6mYHijFQRXpTspgGaG4wPJ07yaYBOry6xqd3jwzQwy5jzMgCAr81aB4qRuzTkMYEUMHyCd7fYi6c2Hg3_XqypGuShbDpZo7CwJmzggs2mrPqTtQ0iJNjKrafrGx2NVNm6TP6WrM3fkK8oPW6eHyz027bt3cFIi_hj6B181P6DMOnE_AZDqgbVrEVIxieeo2kFLGSkc-OKze7lQn0YPhJUo9=s400-no)
![IMAGE14](https://lh3.googleusercontent.com/zMU4Q08D1bqZJXLMkWj2Sr6ORAlXPMeTRNe__Aea1eF2hApWDqmYJGHNRRXzgkER9PtZILxjgiue4yCpaD2yO7np8YG7zKAhjYy6GGNYod4OjBLL9DMk48wn125zalZvWZbr6-OpklcOMNqG_-Ars1qHNcI7yu-U_FCeanCjvnbcKOPygSJZmhlFDRtAIZ6HOgZ7sGG81qgvc_QWsZY9lOaYKUTOiNCv4AkfF-3ZEfViBGuSsT2MFtpBBxoWlL7wcDn4MNKi77jCRhvoBqlJtOUGAiEIJ9ndL34dQgJ6aZaLBkzTcZUpgLRubFbrBOB8DK_ZVMvfpDGxBgmnqKmXXdGySe-Pu-ogxzyNB9vQTgZGb0x0iBImi-Q4d8r6LBveDAyajNjx7ZI0dZNWGkpttoRij3m3RSrxskv9NmEEpnXwuQ8OjWl5mCKaSUdOBB3Fk-Pi4Q5HnBKszSrtTg6d8u9xlow9hDXGHKUfFvF_C4NsNuhL4ydrmQepktt6LNIH7cSLm5hWIo8QwFx6X8EHrAIhiJQde-g7ZcVHGZ3DjA_Cks_CbjWW5rfJgFCO75JJpJ-ias8I05MpZQ5fZm9uLoNBBcbCuhHkZJFRKkQBgKcwmD6LCqwRCZ41I87qyppqo9ofe_s85baX59L2bKkKplp4K63h0EcxrQGEaNZaftku-1dkRQH0P5uz4ttV6b6RP85p1vBSnnapyL_79JzF6wGNuip9FjLThOMJHJHyROyn3WPx=s400-no)
![IMAGE15](https://lh3.googleusercontent.com/rpco1c54Bj1G54jCIYL-ONImnMOEWZf9dtkUIlDQ5ZlcC2f3bzcJnYmiQWR8Tu0poTVtZnclvSRTvTKKMh1c_dEhfkHeaW2DBHuZa_nszy3z8o2WTsMQGEdr6PwhOuPzNjxPhiqfSwkSlaWNNyiRN3GSL6dONYOqxC3ATj1gYzSMApSFpDrsRzTMVTHb_x1MXIVlEIAd-XLP9NbpyY5dSxMtkDxA_xMTQdPgf-xX52Hdsozc2DVhCLhe0uMfflTX16wUjcduNDoJH9NmXe1uWniDe989mXx9GMXHrh-ysmuHYcTpoSj8SgmGi7nXDoPANfrYoQXwPmQLXY8srbjVRwZIEvhmIaBZgzdYGNOH8ERJq4I4QLi7xO5g6kuIMSkd7tafdWuMXrc-2sJG-DZiBXVMA6XrkG6cbzp7It4pYGKtFG_CEtBoJj9vx7J_sloSbC7SE3OPxxwRBs7oNg_ncwNIZkMo8q8pjWVsYKCXxcHBVe0c76s1fwUkBqkwvAxgtyZrpGsWe3ZQ7gzVX89xB21IowP4pGG6lh6X-imOFIKQjbB7dQ5OVUvqrUlUAEiZJRfVA4Ni9-NwtMw3ZqDM745a1eQplTwgB1lqk0rjk5FlHhZrNt9U4SUSar7qprw7_lB69VyrrsWtRjkJ6mcKrHE3ZBOT4TZHzBJAZPWqIxQ5uKtABVSv95bcxCqall-tlIUJge6bNCL_vhurHbhdbJqyYFqcJAb2yl6e-YAJGdQEz32v=s400-no)
![IMAGE16](https://lh3.googleusercontent.com/s_w_lhAPKlh_3zPyNSUC6m5GC3iB9ol8X805B1pBAsaG3clnWXa3uUpLKFzaEX5T93ZwIuBAuRr_IYBD6UI4OchDtbNY1dI77j2TXgOFe_aZKr75TN39IhuU89NM_qhdkP7VsRfW4w641-7DDsfbL6fs5ND5OppA1b-0kyKEyXXCoW15xU3ZU9dHoPxl3tD-9AMD7ZEs5a3yFXzX7OvTGkrhUINaSNvFXg4dg4v8wbZ1AFrHa7U7j3hOrqRcWjU0lm3x4JLMrpZoYvJ3a5Lua5NoQwj9TpWWgQNIZX0IPIY_O60IbAPQ4MFHVTkjmnoUNpof_i2PujR0PV3aOF4dSLB5icOE-R1Krk1bRDXHCsa5ZxwZrII2SRtBlLYoP9y8Hb6cpWCwzMulW4GS2TQWbBCLEffSMt8Mtl7eRqUuDtNDLRVriANEnnNnK-uPOBik60fOpq9gz3PZTYG2b2A1avU555NU6VXBEg23F6y-AnxjLVR7zIYyfqOnKRVbLyXSm3IQgzKkpBA8Spazwm73hHjRXi6oSeMMQVBRpHS8CZgzhg-QQQhRSO_NOQR0SLy4Lwq1BWNgqLobBibjzDtQFskka-4Lc_kUVrJJMXToW8IEYIjhr-zt6_zYMZ8pY84pklnq3Qwy2KJgpCWs1R6WC8wBe9jegOpJ09QNjauHGFiXOLe4pa8HLLdjBU_vu4nuBYF2CpK_IElMTN2b9kb-uAAqi31rcsN-GfinEAf2ZRfwjJ-p=s400-no)
![IMAGE17](https://lh3.googleusercontent.com/t8frWwSzKw79m1P6gkRt9vBcJISKcv_D1JfgG34M1PWPy869O_w1OfS6UaE6MMqvH0I0Ux8K3bvnUtp4G5yeWCf_Z6BP8SBhIRfIJsZP4wLm36iGrtZne3_-f0RkOP6NiVdPyrw1uyFdcFshOiNDXudiuK53DfmbgoHZlmhaXKEG70XpKkXCf_61oruktOglPdYMRpzaFC5y57lY6pkVO77iZmbsFNPg4azymn3Udoq48DzXhFo9p9FEzq59qZyo_OBrL8iId4nO0QLkiBNQW1X19xI0frEUdVBt2zeDM_aLiVMYNuHAZZ1SJbTilS8L4WYf-vYalYOwLCx8_Zk1rqpV3W5qEK29htLBIQi4ubTxAdcQg5-UZNpG1O5DUXHo6_n8HyCs29uKHEiXnt61mWVGwwFt5Yyiw9N9r-dakMD-1OG6u7khkbjgaQx1tax57dpWzlJSTvFz-F0SGt4dgt0YIZhhHpIgdxv9s7olcctRCeiAdiMLEnvtSXHl3Gn0X2hosKlPIwEjsnkuYE663xEVENxrCiylgIFDmf4H3z_x1HVzB3GtByxoYCiAz0dctkWD_DEDmkq8OUEGM1_6YhoxeHU5O6Kg2YkMUnGwqjPYxbKH-N90GCDtP1KjPSX4Bk6OrprhPZhaJM9kE6KDpSOVr35UFjkgt8uINKf6tnuzC3_IiBnVXzLP1SIJEXavX7bxi65CYgayMuS85e4Y2fmm0fd8Q1oxlM7WR0BVfhyvV58C=s400-no)
![IMAGE18](https://lh3.googleusercontent.com/gDebLxaZuVHE9PydWSsHOVxnND-09cGAfmRHtW9wkMpBCZpe71cfZboR27d9mbVlKNvLtaYIUdeW4CZmweSTYY3JFWeI8v0LX8DPIZDRpndBVuLRm5gQuifnK0Pa82ZeqUtFmtf-j2HBnZgGdlShzm_lmuzGHCxSgV7L3FkkkdYBjojXgrR4tb0k8FYKSmNctSSRXTb-pxKxLRlkSz2NplJwO3K52FSq8xcUnTyaLhXD4Z3VoGav4Ht_kTFRq8a4hxqj34r0Lrpzj3Bq8XKuybfDm8AhbV9sj550DwoxkwbNXZZxKsS8uurVc7YVmAcJxf7n7BifUGB7AXjCqyOTnxurhiJ6Xo4IyLXPU4WeLx1uLvXqL5xnpu84ca0Km5jz3TNKbB_hODRPg4VNZx6ImNkfydBtz34P9K4jvpcSsjtJ2-4YaO7nsTnTuop-GKWAP9GHpHPhYsEqLdXSxVwsxd2C2-WDhDAFzCserAVskqY4teW-ulyjZADyjdvHjw7UJEvoRsQVecfcYvVneakkhR2CXZgJJ9vv1fVhWt5hWqU1yfiYLeHruLPNhThEiYcMKsBMPW0ROSAKt8kaWG3cee9QOlvi8nIiJLVLOp-8neyP9s1JNNsHdN0q5iAtlVtXx4KiMurv1FVSr0oAp6dK7uG2bolapGPeZR5jMiihQWPf2kPisVmb60z2rB8I5P0Rq5Kac6Q4rGb0YugqoIMxIQuwqUTCNvczYNJJvOXLPzSgJU5H=s400-no)
![IMAGE19](https://lh3.googleusercontent.com/JhbWjHR21epjx4GFlJF-XpjonubDYky37KmA5ImJ6Ra_6DRGWW4MmLxWBjhbZt7bPckeyA2YLFxvmOMWfIypicdbYk-RJ7Wvs4jHEGn3VFAR5MsjhRhfrCY8kFavwlWJdT_JULCRzZwxHPN1OKDZWUzQrPCJA-DTMi6rHcRIpFvKhZADOyvMT-aOeUEVqAvkVdwfxQ4SIKswOMI3prWFzkCE_-7FUggUmQOxRXB82_ReDPgFTOgOMX8a8S3QrnCmPdlbFQuOWOzr4DlqDS0BgcmIkLjhaN3n_NUDecms_EEO-HG5D6qieIYHKgbJKmmd6XZkmKDYmOlQgO2javpXlzbx8fi6gGZ1nA0vnjY5nMJkJ5zVuXGT4XIAjMrZvmKYvkobHL3xVLzMQTL83_ij8cmkdfXKCU47U0suBZlbHrBYM1zLiWqWRh8QZBaKixXU3Yp6fYNb-qb9W9QB17m5L6goXFlISh2POBOes7rNMt6h873v6NwqsbrVrPP-iHYbhXcV1tKaqxXB4cXyMU1xqegAEdOVQ1QOeCodAQ1j-SlHxIi127nK0WuInToNIVgpYBRymBqCKhUyRCrde-qWjMYnn9RtY9jQrwDaRImDpqhIRe54Okw_CqW5UApLpWyTaHwESkHZQNVBPsrwQ2nTH_cnsfsDeX6Ja_LqxlI2LdXUmnbSaLrhZPJ1XNe4aokmySecTaFJFmz6ro1v4Vri5QcuQESfoDKFEj4o1ETwR6tgQVKE=s400-no)
![IMAGE20](https://lh3.googleusercontent.com/tCSBdMU5NSQngFkg8bCnP1izK1ceshpClaQCmjtKH2J_pl02j2aTKFNkNoN37_r1OXAzrbHs-wXMJo-bQyPhAchs27y4zlHxrL-KtUWWaT1Wi1eZzXqGem-xd2QJDhOjEmDlAYNk8oO-2AxuAvhf7VlXdIor2pArN6mRbLahhGlGgdrb_UexW_p6lSqpJN99PpLWTK3dSB7DRuPXcJ6m1nvztpYvK0Q0WTlhGp7V9Ynw7LLub78SF9KoX4BciHPOXfkOg--E7eT0T9D58S9Vw_z1kVRF8kRPAkdm7rmVd-TE1dglEcfS4JB5EbIDIkWMpAQMrtfXy9CUcYwZHOBK2OabE_T5bRSKRFgFxlQm3RtgoPoK35X4U8YWdlMbmJNquV62yQEuX58DZL6lJKv6-LSafrV4Ws-76mR-q4pAnCOajVTBKuR5oFI1n7lAOM__qlSbVAZbakXRdzs-TxESzyt0WUgkDBty_f1pKKg9RDriOW1Tq0XOLjisaZtInseWx5UC_lwc6HvESEJ_aiR143__Oy0kPgAHEs5HIuUsh_oMomZ3Hxjrx5YXUQiJHMXhHNKzM1LtWJwUumfDsUzOzOJPEEyK43MpIyhkkEhWqhxdKeYuViLvi8X7bJDJ8npK9N7AGTX5qPRs3IpWxUtO-POMlK-REppYJO_7wNxaof2cqUV7tBUQIeF019tWCC5AtqYtkRNXDgSS1coIjP0KFrmPx7E64msEpqP768lESuoESIgy=s400-no)

</details>

  
&nbsp;
### ![Image218](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/218.jpg)&emsp;MIX2W
-218-&emsp;&emsp;
*Mix 2 inputs (1-2) by 2 weights (3-4).*  
  
&emsp;__Parameters (1):__
* Weights mode      :&emsp;Default [Standard]
  * Standard
  * Exp(Wi)-1
  * Wi^2
  * Wi^0.5


Inputs: **4**&emsp;[i 1 ]&emsp;[i 2 ]&emsp;[w 1 ]&emsp;[w 2 ]&emsp;&emsp;&emsp;
Outputs: **1**&emsp;[Out]  
&nbsp;
### ![Image125](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/125.jpg)&emsp;MIX2X3
-125-&emsp;&emsp;
*Mix 6 channels 2 by 2 same way as MIX2 (First 3 Inputs as RGB-1 and 2nd 3 Inputs as RGB-2).*  
A wide mix/Blend function. .  
  
&emsp;__Parameters (4):__
* Mix Mode:&emsp;Default [Weighted SUM]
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
* <<A    -    B>>&emsp;(From 0 to 100)&emsp;Default 50
* Swap Inputs&emsp;(ON/OFF)&emsp;Default OFF
* Clamp 0-1&emsp;(ON/OFF)&emsp;Default OFF


Inputs: **6**&emsp;[R1]&emsp;[G1]&emsp;[B1]&emsp;[R2]&emsp;[G2]&emsp;[B2]&emsp;&emsp;&emsp;
Outputs: **3**&emsp;[out1]&emsp;[out2]&emsp;[out3]  


For a detailed view of these blend modes look at [MIX2](#MIX2)  (They are the sames)
  
&nbsp;
### ![Image007](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/007.jpg)&emsp;MIX3
-007-&emsp;&emsp;
*Mix 3 channels.*  
Mix 3 Channels by Weighted sum and several different ways.  
  
&emsp;__Parameters (4):__
* Mix Mode:&emsp;Default [Weighted SUM]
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
  * Global Mean
  * Glb Gary BT601
  * SmoothAbsGreater
* A&emsp;(From 0 to 100)&emsp;Default 50
* B&emsp;(From 0 to 100)&emsp;Default 50
* C&emsp;(From 0 to 100)&emsp;Default 50


Inputs: **3**&emsp;[A]&emsp;[B]&emsp;[C]&emsp;&emsp;&emsp;
Outputs: **1**&emsp;[Out]  
&nbsp;
### ![Image205](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/205.jpg)&emsp;MIX3W
-205-&emsp;&emsp;
*Mix 3 inputs (1-2-3) by 3 weights (4-5-6).*  
  
&emsp;__Parameters (1):__
* Weights mode      :&emsp;Default [Standard]
  * Standard
  * Exp(Wi)-1
  * Wi^2
  * Wi^0.5


Inputs: **6**&emsp;[i 1 ]&emsp;[i 2 ]&emsp;[i 3 ]&emsp;[w 1 ]&emsp;[w 2 ]&emsp;[w 3 ]&emsp;&emsp;&emsp;
Outputs: **1**&emsp;[Out]  
&nbsp;
### ![Image267](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/267.jpg)&emsp;MIX4
-267-&emsp;&emsp;
*Mix 4 Channels by Weighted sum and several different ways.*  
  
&emsp;__Parameters (5):__
* Mix Mode:&emsp;Default [Weighted SUM]
  * Weighted SUM
  * SUM
  * MIN
  * MAX
  * Abs Greater
  * Abs Smaller
* A&emsp;(From 0 to 100)&emsp;Default 50
* B&emsp;(From 0 to 100)&emsp;Default 50
* C&emsp;(From 0 to 100)&emsp;Default 50
* D&emsp;(From 0 to 100)&emsp;Default 50


Inputs: **4**&emsp;[A]&emsp;[B]&emsp;[C]&emsp;[D]&emsp;&emsp;&emsp;
Outputs: **1**&emsp;[Out]  
***
# RESIZE
&nbsp;
### ![Image194](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/194.jpg)&emsp;CAIR
-194-&emsp;&emsp;
*Content Aware Image Resize.  Seam Carving algorithm (Experimental).*  
Seam Carving https://en.wikipedia.org/wiki/Seam_carving.  
  
&emsp;__Parameters (1):__
* Horizontal %&emsp;(From 50 to 99)&emsp;Default 80


Inputs: **3**&emsp;[R]&emsp;[G]&emsp;[B]&emsp;&emsp;&emsp;
Outputs: **3**&emsp;[R]&emsp;[G]&emsp;[B]  
&nbsp;
### ![Image195](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/195.jpg)&emsp;CROP
-195-&emsp;&emsp;
*Crop Image (Use Carefully, watch out 2D connections sizes).*  
Use carefully, remember that the 2D size of connections must the same for Input/Output of Modules.  
  
&emsp;__Parameters (6):__
* Choose Unit: ThousandthPart or Pixels unit      :&emsp;Default [ThousandthPart]
  * ThousandthPart
  * Pixels
* TOP&emsp;(Integer)&emsp;Default 0
* BOTTOM&emsp;(Integer)&emsp;Default 0
* LEFT&emsp;(Integer)&emsp;Default 0
* RIGHT&emsp;(Integer)&emsp;Default 0
* Auto SQUARE&emsp;(ON/OFF)&emsp;Default OFF


Inputs: **3**&emsp;[R]&emsp;[G]&emsp;[B]&emsp;&emsp;&emsp;
Outputs: **3**&emsp;[R]&emsp;[G]&emsp;[B]  
&nbsp;
### ![Image180](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/180.jpg)&emsp;EXTENT
-180-&emsp;&emsp;
*Extent Canvas.*  
  
&emsp;__Parameters (5):__
* Choose Unit: ThousandthPart or Pixels unit      :&emsp;Default [ThousandthPart]
  * ThousandthPart
  * Pixels
* TOP   &emsp;(Integer)&emsp;Default 0
* BOTTOM   &emsp;(Integer)&emsp;Default 0
* LEFT   &emsp;(Integer)&emsp;Default 0
* RIGHT   &emsp;(Integer)&emsp;Default 0


Inputs: **1**&emsp;[In]&emsp;&emsp;&emsp;
Outputs: **1**&emsp;[Out]  
&nbsp;
### ![Image179](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/179.jpg)&emsp;EXTENT3
-179-&emsp;&emsp;
*Enlarge Canvas.*  
  
&emsp;__Parameters (5):__
* Choose Unit: ThousandthPart or Pixels unit      :&emsp;Default [ThousandthPart]
  * ThousandthPart
  * Pixels
* TOP   &emsp;(Integer)&emsp;Default 0
* BOTTOM   &emsp;(Integer)&emsp;Default 0
* LEFT   &emsp;(Integer)&emsp;Default 0
* RIGHT   &emsp;(Integer)&emsp;Default 0


Inputs: **3**&emsp;[R]&emsp;[G]&emsp;[B]&emsp;&emsp;&emsp;
Outputs: **3**&emsp;[R]&emsp;[G]&emsp;[B]  
&nbsp;
### ![Image181](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/181.jpg)&emsp;EXTENT4
-181-&emsp;&emsp;
*Enlarge Canvas.*  
  
&emsp;__Parameters (5):__
* Choose Unit: ThousandthPart or Pixels unit      :&emsp;Default [ThousandthPart]
  * ThousandthPart
  * Pixels
* TOP   &emsp;(Integer)&emsp;Default 0
* BOTTOM   &emsp;(Integer)&emsp;Default 0
* LEFT   &emsp;(Integer)&emsp;Default 0
* RIGHT   &emsp;(Integer)&emsp;Default 0


Inputs: **4**&emsp;[R]&emsp;[G]&emsp;[B]&emsp;[A]&emsp;&emsp;&emsp;
Outputs: **4**&emsp;[R]&emsp;[G]&emsp;[B]&emsp;[a]  
&nbsp;
### ![Image054](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/054.jpg)&emsp;SIZE2X
-054-&emsp;&emsp;
*Resize Width and Height by 2X.*  
Doubles width and height.  
  
&emsp;__Parameters (2):__
* Kernel Mode    :&emsp;Default [1331 OK]
  * deprecated(1)
  * deprecated(2)
  * deprecated(3)
  * deprecated(4)
  * 1331 OK
* Repeat (Works only with 1331):&emsp;Default [Repeat 1 time]
  * Repeat 1 time
  * Repeat 2 times
  * Repeat 3 Times


Inputs: **1**&emsp;[In]&emsp;&emsp;&emsp;
Outputs: **1**&emsp;[Out]  
&nbsp;
### ![Image269](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/269.jpg)&emsp;SIZE2X_3
-269-&emsp;&emsp;
*Resize Width and Height by 2X (3 Channels).*  
Doubles width and height.  
  
&emsp;__Parameters (2):__
* Kernel Mode    :&emsp;Default [1331 OK]
  * deprecated(1)
  * deprecated(2)
  * deprecated(3)
  * deprecated(4)
  * 1331 OK
* Repeat (Works only with 1331):&emsp;Default [Repeat 1 time]
  * Repeat 1 time
  * Repeat 2 times
  * Repeat 3 Times


Inputs: **3**&emsp;[In]&emsp;[]&emsp;[]&emsp;&emsp;&emsp;
Outputs: **3**&emsp;[Out]&emsp;[]&emsp;[]  
&nbsp;
### ![Image055](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/055.jpg)&emsp;SIZEHALF
-055-&emsp;&emsp;
*Resize Width and Height by Half.*  
Halfs width and height.  
  
&emsp;__Parameters (2):__
* Kernel Mode    :&emsp;Default [1331 OK]
  * deprecated(1)
  * deprecated(2)
  * deprecated(3)
  * deprecated(4)
  * 1331 OK
* Repeat (Works only with 1331):&emsp;Default [Repeat 1 time]
  * Repeat 1 time
  * Repeat 2 times
  * Repeat 3 Times


Inputs: **1**&emsp;[In]&emsp;&emsp;&emsp;
Outputs: **1**&emsp;[Out]  
&nbsp;
### ![Image270](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/270.jpg)&emsp;SIZEHALF3
-270-&emsp;&emsp;
*Resize Width and Height by Half (3 Channels).*  
Halfs width and height.  
  
&emsp;__Parameters (2):__
* Kernel Mode    :&emsp;Default [1331 OK]
  * deprecated(1)
  * deprecated(2)
  * deprecated(3)
  * deprecated(4)
  * 1331 OK
* Repeat (Works only with 1331):&emsp;Default [Repeat 1 time]
  * Repeat 1 time
  * Repeat 2 times
  * Repeat 3 Times


Inputs: **3**&emsp;[In]&emsp;[]&emsp;[]&emsp;&emsp;&emsp;
Outputs: **3**&emsp;[Out]&emsp;[]&emsp;[]  
&nbsp;
### ![Image262](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/262.jpg)&emsp;ZOOMPANROT
-262-&emsp;&emsp;
*ZOOM, Pan and Rotate the input.*  
Simple ZOOM, Pan and rotate for 3 channels
After Version 0.3.5015 (24-Apr-2025) incompatible with previous versions.  
  
&emsp;__Parameters (4):__
* Pan X %&emsp;(From -200 to 200)&emsp;Default 0
* Pan Y %&emsp;(From -200 to 200)&emsp;Default 0
* ZOOM %&emsp;(From 25 to 200)&emsp;Default 100
* Rotate&emsp;(From -180 to 180)&emsp;Default 0


Inputs: **3**&emsp;[red]&emsp;[green]&emsp;[blue]&emsp;&emsp;&emsp;
Outputs: **3**&emsp;[red]&emsp;[green]&emsp;[blue]  
***
# THRESHOLD
&nbsp;
### ![Image163](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/163.jpg)&emsp;LOCALOTSU
-163-&emsp;&emsp;
*Experimental Local Nobuyuki Otsu Multi-level Thresholding (Faster with Bigger Radius since Thresholds are interpolated).*  
  
&emsp;__Parameters (2):__
* N of Levels      :&emsp;Default [2 Levels]
  * 2 Levels
  * 3 Levels
  * 4 L. SLOW!
  * 5 L. Very SLOW!
* Radius (Min=6) &emsp;(Integer)&emsp;Default 6


Inputs: **1**&emsp;[in]&emsp;&emsp;&emsp;
Outputs: **1**&emsp;[out]  
&nbsp;
### ![Image162](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/162.jpg)&emsp;LOCALTHR
-162-&emsp;&emsp;
*Local Threshold (Imocha Singh).*  
  
&emsp;__Parameters (2):__
* Radius&emsp;(Integer)&emsp;Default 4
* K&emsp;(From 0 to 100)&emsp;Default 67


Inputs: **1**&emsp;[In]&emsp;&emsp;&emsp;
Outputs: **1**&emsp;[Out]  
&nbsp;
### ![Image189](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/189.jpg)&emsp;SAUVOLA
-189-&emsp;&emsp;
*Sauvola Thresholding (Global or Local).*  
    .  
  
&emsp;__Parameters (4):__
* Mode     :&emsp;Default [Local]
  * Global
  * Local
* Radius&emsp;(Integer)&emsp;Default 20
* K&emsp;(From 1 to 100)&emsp;Default 50
* R&emsp;(From 1 to 100)&emsp;Default 50


Inputs: **1**&emsp;[Inp]&emsp;&emsp;&emsp;
Outputs: **1**&emsp;[Out]  
&nbsp;
### ![Image176](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/176.jpg)&emsp;SOFTTHRSH
-176-&emsp;&emsp;
*'Cut' values between thresholds  ( Soft Thresholding ).*  
Advanced Soft-Thresholding.  
  
&emsp;__Parameters (4):__
* Width Trsh.(lambda)&emsp;(From 1 to 1000)&emsp;Default 100
* (X)Center &emsp;(From 0 to 1000)&emsp;Default 500
* Cut / algo    :&emsp;Default [Inside Thr.(def.)]
  * Inside Thr.(def.)
  * Outside Thr.
  * IntegralSmoothStep
* Smooth &emsp;(From 0 to 100)&emsp;Default 0


Inputs: **1**&emsp;[in]&emsp;&emsp;&emsp;
Outputs: **1**&emsp;[out]  


This effect performs the soft threshold.
It is generally used with a center equal to 0.
But in our case the default is 0.5.
It suppresses low values in the neighborhood (determined by a threshold) of the central value.
Values not included in the "center minus threshold and center plus threshold" range are brought closer to the central value by an amount equal to the threshold value.  
&nbsp;
### ![Image240](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/240.jpg)&emsp;SOFTTHRSH3
-240-&emsp;&emsp;
*'Cut' values between thresholds  ( Soft Thresholding ) (3 Channels).*  
Advanced Soft-Thresholding (3 Channels).  
  
&emsp;__Parameters (4):__
* Width Trsh.(lambda)&emsp;(From 1 to 1000)&emsp;Default 100
* (X)Center &emsp;(From 0 to 1000)&emsp;Default 500
* Cut / algo    :&emsp;Default [Inside Thr.(def.)]
  * Inside Thr.(def.)
  * Outside Thr.
  * IntegralSmoothStep
* Smooth &emsp;(From 0 to 100)&emsp;Default 0


Inputs: **3**&emsp;[I1]&emsp;[I2]&emsp;[I3]&emsp;&emsp;&emsp;
Outputs: **3**&emsp;[o1]&emsp;[o2]&emsp;[o3]  
***
# BLUR
&nbsp;
### ![Image096](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/096.jpg)&emsp;BILAOA
-096-&emsp;&emsp;
*Orientation-Aligned Bilateral Filter.*  
This is quite slow. You can use FlowPaint instead. (A bit different but Faster).  
  
&emsp;__Parameters (6):__
* Radius&emsp;(Integer)&emsp;Default 4
* Resistence&emsp;(From 1 to 250)&emsp;Default 1
* Extra Iterations&emsp;(Integer)&emsp;Default 1
* Tang Radius %&emsp;(From 0 to 100)&emsp;Default 0
* Recompute Flow&emsp;(ON/OFF)&emsp;Default ON
* Interpolate&emsp;(ON/OFF)&emsp;Default OFF


Inputs: **1**&emsp;[in]&emsp;&emsp;&emsp;
Outputs: **1**&emsp;[out]  
&nbsp;
### ![Image253](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/253.jpg)&emsp;BILAOA3
-253-&emsp;&emsp;
*Orientation-Aligned Bilateral Filter  (3 channels).*  
The same as BilaOA but on 3 Channels. The orientation is based on the computed Gray.     This is quite slow. You can use FlowPaint3 instead. (A bit different but Faster).  
  
&emsp;__Parameters (6):__
* Length &emsp;(Integer)&emsp;Default 4
* Resistence&emsp;(From 1 to 250)&emsp;Default 1
* Extra Iterations&emsp;(Integer)&emsp;Default 1
* Tang Radius %&emsp;(From 0 to 100)&emsp;Default 0
* Recompute Flow&emsp;(ON/OFF)&emsp;Default ON
* Interpolate&emsp;(ON/OFF)&emsp;Default OFF


Inputs: **3**&emsp;[R]&emsp;[G]&emsp;[B]&emsp;&emsp;&emsp;
Outputs: **3**&emsp;[R]&emsp;[G]&emsp;[B]  
&nbsp;
### ![Image154](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/154.jpg)&emsp;BILAOAEX
-154-&emsp;&emsp;
*Extended Orientation-Aligned Bilateral Filter  (WIP).*  
  
&emsp;__Parameters (8):__
* Radius&emsp;(Integer)&emsp;Default 4
* Resistence&emsp;(From 1 to 250)&emsp;Default 1
* Extra Iterations&emsp;(Integer)&emsp;Default 0
* Tang Radius %&emsp;(From 0 to 100)&emsp;Default 10
* Recompute Flow&emsp;(ON/OFF)&emsp;Default ON
* Interpolate&emsp;(ON/OFF)&emsp;Default OFF
* Detail Weight&emsp;(From 1 to 200)&emsp;Default 40
* Per-Level Bila&emsp;(ON/OFF)&emsp;Default OFF


Inputs: **1**&emsp;[in]&emsp;&emsp;&emsp;
Outputs: **1**&emsp;[out]  
&nbsp;
### ![Image013](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/013.jpg)&emsp;BILATERAL
-013-&emsp;&emsp;
*Edge preserving smoothing filter.*  
This apply the know edge preserving smoothing filter; Bilateral filter.
A lot of experimental optimizations. Try IIR (Recursize) it'S the Faster. (It uses only Range and Extra iteration parameters). Availale also as standalone module as 'FastEPS'.  
  
&emsp;__Parameters (4):__
* Radius&emsp;(Integer)&emsp;Default 4
* Range&emsp;(From 1 to 200)&emsp;Default 30
* Extra Iterations&emsp;(Integer)&emsp;Default 0
* Select Approximation (Speed)     :&emsp;Default [Exact (Slow)]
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


Inputs: **1**&emsp;[Input]&emsp;&emsp;&emsp;
Outputs: **1**&emsp;[Output]  
&nbsp;
### ![Image020](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/020.jpg)&emsp;BLUR
-020-&emsp;&emsp;
*Gaussian/Box Blur.*  
Gaussian Blur. The Main parameter is the Radius. The gaussian shape is choosen in a manner so that pixels that have a distance of half radius from center will have half weight.  
  
&emsp;__Parameters (5):__
* Radius&emsp;(Integer)&emsp;Default 3
* R Cents&emsp;(From 0 to 99)&emsp;Default 0
* Algorithm:&emsp;Default [Fast (IIR)]
  * Gaussian
  * Box
  * Fast (IIR)
  * moving-average
* Scaled Radius &emsp;(ON/OFF)&emsp;Default OFF
* Gamma correction &emsp;(ON/OFF)&emsp;Default OFF


Inputs: **1**&emsp;[Input]&emsp;&emsp;&emsp;
Outputs: **1**&emsp;[Output]  
&nbsp;
### ![Image140](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/140.jpg)&emsp;BLUR3
-140-&emsp;&emsp;
*3 Channels Gaussian/Box Blur.*  
Gaussian Blur. The Main parameter is the Radius. The gaussian shape is choosen in a manner so that pixels that have a distance of half radius from center will have half weight.  
  
&emsp;__Parameters (5):__
* Radius&emsp;(Integer)&emsp;Default 4
* R Cents&emsp;(From 0 to 99)&emsp;Default 0
* Algorithm:&emsp;Default [Fast (IIR)]
  * Gaussian
  * Box
  * Fast (IIR)
  * moving-average
* Scaled Radius &emsp;(ON/OFF)&emsp;Default OFF
* Gamma correction &emsp;(ON/OFF)&emsp;Default OFF


Inputs: **3**&emsp;[R]&emsp;[G]&emsp;[B]&emsp;&emsp;&emsp;
Outputs: **3**&emsp;[R]&emsp;[G]&emsp;[B]  
&nbsp;
### ![Image216](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/216.jpg)&emsp;FASTEPS
-216-&emsp;&emsp;
*Fast Edge preserving Smoothing. IIR (Recursive).*  
Works better with some 'Extra iterations'.  Available on (standard) 'Bilateral' module too.  
  
&emsp;__Parameters (4):__
* Edge Smooth&emsp;(From 1 to 200)&emsp;Default 30
* Extra Iterations&emsp;(Integer)&emsp;Default 0
* Passes      :&emsp;Default [STD+Diagonals]
  * Standard
  * STD+Diagonals
* Range Diff. Mode   :&emsp;Default [Linear]
  * Linear
  * Squared
  * Gaussian(24)
  * SmoothStep


Inputs: **1**&emsp;[In]&emsp;&emsp;&emsp;
Outputs: **1**&emsp;[Out]  
&nbsp;
### ![Image217](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/217.jpg)&emsp;FASTEPS3
-217-&emsp;&emsp;
*Fast Edge preserving Smoothing. IIR (Recursive).*  
Works better with some 'Extra iterations'. .  
  
&emsp;__Parameters (4):__
* Edge Smooth&emsp;(From 1 to 200)&emsp;Default 30
* Extra Iterations&emsp;(Integer)&emsp;Default 0
* Passes      :&emsp;Default [STD+Diagonals]
  * Standard
  * STD+Diagonals
* Range Diff. Mode   :&emsp;Default [Linear]
  * Linear
  * Squared
  * Gaussian(24)
  * SmoothStep


Inputs: **3**&emsp;[R]&emsp;[G]&emsp;[B]&emsp;&emsp;&emsp;
Outputs: **3**&emsp;[R]&emsp;[G]&emsp;[B]  
&nbsp;
### ![Image174](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/174.jpg)&emsp;FLOWPAINT
-174-&emsp;&emsp;
*Compute 'Edge Tangent Flow' (ETF) and 'Paint' along direction.*  
Similar to BilaOA (Orientation-Aligned Bilateral Filter) but Faster.  
  
&emsp;__Parameters (6):__
* Lengh &emsp;(Integer)&emsp;Default 6
* Flow Smooth&emsp;(From 1 to 10)&emsp;Default 4
* Extra Iterations&emsp;(Integer)&emsp;Default 1
* Recompute Flow&emsp;(ON/OFF)&emsp;Default ON
* Algorithm    :&emsp;Default [Default:Smoothed]
  * Default:Smoothed
  * ' Spiky '
* Line Kernel Mode (for Default Algorithm)    :&emsp;Default [Gaussian]
  * Gaussian
  * DOT
  * Gaussian * DOT


Inputs: **1**&emsp;[in]&emsp;&emsp;&emsp;
Outputs: **1**&emsp;[out]  
&nbsp;
### ![Image257](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/257.jpg)&emsp;FLOWPAINT3
-257-&emsp;&emsp;
*Compute 'Edge Tangent Flow' (ETF) and 'Paint' along direction.*  
Similar to BilaOA3 (Orientation-Aligned Bilateral Filter) but Faster.  
  
&emsp;__Parameters (6):__
* Length&emsp;(Integer)&emsp;Default 6
* Flow Smooth&emsp;(From 1 to 10)&emsp;Default 4
* Extra Iterations&emsp;(Integer)&emsp;Default 1
* Recompute Flow&emsp;(ON/OFF)&emsp;Default ON
* Algorithm    :&emsp;Default [Default:Smoothed]
  * Default:Smoothed
  * ' Spiky '
* Line Kernel Mode (for Default Algorithm)    :&emsp;Default [Gaussian]
  * Gaussian
  * DOT
  * Gaussian * DOT


Inputs: **3**&emsp;[R]&emsp;[G]&emsp;[B]&emsp;&emsp;&emsp;
Outputs: **3**&emsp;[R]&emsp;[G]&emsp;[B]  
&nbsp;
### ![Image041](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/041.jpg)&emsp;KUWAHARA
-041-&emsp;&emsp;
*Non-linear smoothing filter that preserves edges.*  
  
&emsp;__Parameters (3):__
* Radius&emsp;(Integer)&emsp;Default 5
* Radius2 (<R1) &emsp;(Integer)&emsp;Default 0
* Mode   :&emsp;Default [Standard]
  * Standard
  * 4 Sectors
  * 8 Sectors
  * 12 Sectors
  * 16 Sectors


Inputs: **1**&emsp;[In]&emsp;&emsp;&emsp;
Outputs: **1**&emsp;[Out]  


Here you can find an explantion of this filter: https://en.wikipedia.org/wiki/Kuwahara_filter  
Moreover, to the main algorithm that use 4 squared subregions, it has been added the use of a number of Circular (subregions) Sectors.
  
&nbsp;
### ![Image252](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/252.jpg)&emsp;KUWAHARA3
-252-&emsp;&emsp;
*Non-linear smoothing filter that preserves edges (3 channels).*  
  
&emsp;__Parameters (3):__
* Radius&emsp;(Integer)&emsp;Default 5
* Radius2 (<R1) &emsp;(Integer)&emsp;Default 0
* Mode   :&emsp;Default [Standard]
  * Standard
  * 4 Sectors
  * 8 Sectors
  * 12 Sectors
  * 16 Sectors


Inputs: **3**&emsp;[R]&emsp;[G]&emsp;[B]&emsp;&emsp;&emsp;
Outputs: **3**&emsp;[R]&emsp;[G]&emsp;[B]  
&nbsp;
### ![Image043](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/043.jpg)&emsp;KUWANISO
-043-&emsp;&emsp;
*Anisotropic Kuwahara (WIP).*  
It uses 8 sectors with edge-flow angle orientation.  
  
&emsp;__Parameters (1):__
* Radius&emsp;(Integer)&emsp;Default 1


Inputs: **1**&emsp;[In]&emsp;&emsp;&emsp;
Outputs: **1**&emsp;[Out]  


It works very similar to the [standard Kuwahara filter](#KUWAHARA)
The difference is that it works anisotropically, that is, so that the orientation of the central pixel is also taken into account.
Practically, the 8 sectors of a circle are rotated according to the edge tangent flow.
However, at the moment this algorithm is not working properly.  
&nbsp;
### ![Image234](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/234.jpg)&emsp;MARCHINGS
-234-&emsp;&emsp;
*Experimental Marching Squares.*  
  
&emsp;__Parameters (3):__
* Size/Radius&emsp;(Integer)&emsp;Default 20
* Use Box mean  &emsp;(ON/OFF)&emsp;Default ON
* Precise  &emsp;(ON/OFF)&emsp;Default OFF


Inputs: **1**&emsp;[In]&emsp;&emsp;&emsp;
Outputs: **1**&emsp;[Out]  
&nbsp;
### ![Image279](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/279.jpg)&emsp;MEAN-VAR
-279-&emsp;&emsp;
*Compute mean and variance using Disk kernel.*  
  
&emsp;__Parameters (3):__
* Radius Mean&emsp;(Integer)&emsp;Default 5
* Radius Variance&emsp;(Integer)&emsp;Default 5
* Var. Map to 0-1&emsp;(ON/OFF)&emsp;Default ON


Inputs: **1**&emsp;[In]&emsp;&emsp;&emsp;
Outputs: **2**&emsp;[mean]&emsp;[Variance]  
&nbsp;
### ![Image282](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/282.jpg)&emsp;MEANSHIFT
-282-&emsp;&emsp;
*MeanShift. Edge Preserve Smoothing. Use this instead of ThrBlur.*  
Since 3/2022 is better to use this instead of ThrBlur. Very much faster.  
  
&emsp;__Parameters (4):__
* Radius&emsp;(Integer)&emsp;Default 12
* Threshold&emsp;(From 1 to 500)&emsp;Default 100
* Extra Iterations&emsp;(Integer)&emsp;Default 0
* Scaled Radius &emsp;(ON/OFF)&emsp;Default OFF


Inputs: **1**&emsp;[In]&emsp;&emsp;&emsp;
Outputs: **1**&emsp;[Out]  
&nbsp;
### ![Image281](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/281.jpg)&emsp;MEANSHIFT3
-281-&emsp;&emsp;
*MeanShift. Edge Preserve Smoothing. Use this instead of ThrBlur3.*  
Since 3/2022 is better to use this instead of ThrBlur3. Very much faster.  
  
&emsp;__Parameters (4):__
* Radius&emsp;(Integer)&emsp;Default 12
* Threshold&emsp;(From 1 to 500)&emsp;Default 100
* Extra Iterations&emsp;(Integer)&emsp;Default 0
* Scaled Radius &emsp;(ON/OFF)&emsp;Default OFF


Inputs: **3**&emsp;[R]&emsp;[G]&emsp;[B]&emsp;&emsp;&emsp;
Outputs: **3**&emsp;[R]&emsp;[G]&emsp;[B]  
&nbsp;
### ![Image047](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/047.jpg)&emsp;MEDIAN
-047-&emsp;&emsp;
*Median Filter.*  
  
&emsp;__Parameters (6):__
* Radius  &emsp;(Integer)&emsp;Default 5
* No more used &emsp;(Integer)&emsp;Default 1
* Circle Shaped&emsp;(ON/OFF)&emsp;Default OFF
* Extra Iterations&emsp;(Integer)&emsp;Default 0
* Threshold&emsp;(From 2 to 100)&emsp;Default 50
* Precision:&emsp;Default [Standard (255)]
  * Fast (128)
  * Standard (255)
  * Slow (512)


Inputs: **1**&emsp;[In]&emsp;&emsp;&emsp;
Outputs: **1**&emsp;[Out]  
&nbsp;
### ![Image235](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/235.jpg)&emsp;MEDIAN3
-235-&emsp;&emsp;
*Median Filter on 3 channels.*  
  
&emsp;__Parameters (6):__
* Radius  &emsp;(Integer)&emsp;Default 5
* No more used &emsp;(Integer)&emsp;Default 1
* Circle Shaped&emsp;(ON/OFF)&emsp;Default OFF
* Extra Iterations&emsp;(Integer)&emsp;Default 0
* Threshold&emsp;(From 2 to 100)&emsp;Default 50
* Precision:&emsp;Default [Standard (255)]
  * Fast (128)
  * Standard (255)
  * Slow (512)


Inputs: **3**&emsp;[1]&emsp;[2]&emsp;[3]&emsp;&emsp;&emsp;
Outputs: **3**&emsp;[1]&emsp;[2]&emsp;[3]  
&nbsp;
### ![Image112](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/112.jpg)&emsp;MTBLUR
-112-&emsp;&emsp;
*Motion BLUR (1 channel).*  
  
&emsp;__Parameters (2):__
* Angle&emsp;(From -90 to 90)&emsp;Default 0
* Blur Amount&emsp;(From 5 to 100)&emsp;Default 5


Inputs: **1**&emsp;[Input]&emsp;&emsp;&emsp;
Outputs: **1**&emsp;[Output]  
&nbsp;
### ![Image113](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/113.jpg)&emsp;MTBLUR3
-113-&emsp;&emsp;
*Motion BLUR 3 channels.*  
  
&emsp;__Parameters (2):__
* Angle&emsp;(From -90 to 90)&emsp;Default 0
* Blur Amount&emsp;(From 5 to 100)&emsp;Default 5


Inputs: **3**&emsp;[Input1]&emsp;[Input2]&emsp;[Input3]&emsp;&emsp;&emsp;
Outputs: **3**&emsp;[Output1]&emsp;[Output2]&emsp;[Output3]  
&nbsp;
### ![Image011](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/011.jpg)&emsp;PAINT
-011-&emsp;&emsp;
*Set first 2  Input as Outputs of FLOW, and 3th as Source to 'paint' to.*  
This must be used using the 2 output of FLOW Module and as 3rd input what we want to change
Pratically it ''Blurs'' along the pixel flow angle.
The ''Brush'' used is thin if pixels have an high magnitude, and trends to a disk if pixels have low magnitude (flat areas).  
  
&emsp;__Parameters (3):__
* Brush Size&emsp;(Integer)&emsp;Default 3
* Extra Iterations&emsp;(Integer)&emsp;Default 0
* Smoothed&emsp;(From 0 to 100)&emsp;Default 0


Inputs: **3**&emsp;[Magnitude]&emsp;[Angle]&emsp;[Source Channel]&emsp;&emsp;&emsp;
Outputs: **1**&emsp;[Result]  
&nbsp;
### ![Image231](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/231.jpg)&emsp;SHAPEBLUR
-231-&emsp;&emsp;
*Blur using shapes like Circle Square Hexagon ecc.*  
  
&emsp;__Parameters (3):__
* Size/Radius&emsp;(Integer)&emsp;Default 20
* Angle  &emsp;(From 0 to 180)&emsp;Default 0
* Shape      :&emsp;Default [Disk]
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


Inputs: **1**&emsp;[In]&emsp;&emsp;&emsp;
Outputs: **1**&emsp;[Out]  
&nbsp;
### ![Image232](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/232.jpg)&emsp;SHAPEBLUR3
-232-&emsp;&emsp;
*Blur using shapes like Circle Square Hexagon ecc on 3 channels.*  
  
&emsp;__Parameters (3):__
* Size/Radius&emsp;(Integer)&emsp;Default 20
* Angle  &emsp;(From 0 to 180)&emsp;Default 0
* Shape      :&emsp;Default [Disk]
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


Inputs: **3**&emsp;[1]&emsp;[2]&emsp;[3]&emsp;&emsp;&emsp;
Outputs: **3**&emsp;[1]&emsp;[2]&emsp;[3]  
&nbsp;
### ![Image067](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/067.jpg)&emsp;SNN
-067-&emsp;&emsp;
*Symmetric Nearest Neighbour (Edge Preserving Smoothing).*  
  
&emsp;__Parameters (2):__
* Radius  &emsp;(Integer)&emsp;Default 1
* Extra Iterations&emsp;(Integer)&emsp;Default 0


Inputs: **1**&emsp;[In]&emsp;&emsp;&emsp;
Outputs: **1**&emsp;[Out]  
&nbsp;
### ![Image068](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/068.jpg)&emsp;SNN3
-068-&emsp;&emsp;
*RGB Symmetric Nearest Neighbour (Edge Preserving Smoothing).*  
  
&emsp;__Parameters (2):__
* Radius  &emsp;(Integer)&emsp;Default 1
* Extra Iterations&emsp;(Integer)&emsp;Default 0


Inputs: **3**&emsp;[R]&emsp;[G]&emsp;[B]&emsp;&emsp;&emsp;
Outputs: **3**&emsp;[R]&emsp;[G]&emsp;[B]  
&nbsp;
### ![Image150](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/150.jpg)&emsp;SPINBLUR
-150-&emsp;&emsp;
*Spin Blur.*  
  
&emsp;__Parameters (4):__
* Tenths of Angle&emsp;(Integer)&emsp;Default 40
* Center X&emsp;(From 0 to 1000)&emsp;Default 500
* Center Y&emsp;(From 0 to 1000)&emsp;Default 500
* high Quality&emsp;(ON/OFF)&emsp;Default OFF


Inputs: **1**&emsp;[In]&emsp;&emsp;&emsp;
Outputs: **1**&emsp;[Out]  
&nbsp;
### ![Image151](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/151.jpg)&emsp;SPINBLUR3
-151-&emsp;&emsp;
*Spin Blur (3 channels).*  
  
&emsp;__Parameters (4):__
* Tenths of Angle&emsp;(Integer)&emsp;Default 40
* Center X&emsp;(From 0 to 1000)&emsp;Default 500
* Center Y&emsp;(From 0 to 1000)&emsp;Default 500
* high Quality&emsp;(ON/OFF)&emsp;Default OFF


Inputs: **3**&emsp;[R]&emsp;[G]&emsp;[B]&emsp;&emsp;&emsp;
Outputs: **3**&emsp;[R]&emsp;[G]&emsp;[B]  
&nbsp;
### ![Image107](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/107.jpg)&emsp;THRBLUR
-107-&emsp;&emsp;
*Threshold Gaussian Blur.*  
* Since 3/2022 is better to use MeanShift module. It'S very much faster.  
  
&emsp;__Parameters (5):__
* Radius&emsp;(Integer)&emsp;Default 2
* R Cents&emsp;(From 0 to 99)&emsp;Default 0
* Threshold&emsp;(From 1 to 999)&emsp;Default 1
* Extra Iterations&emsp;(Integer)&emsp;Default 0
* Select Approximation (Speed)     :&emsp;Default [Exact (Slow)]
  * Exact (Slow)
  * Separable
  * PoissonDisk 6%R
  * PoissonDisk 8%R
  * PoissonDisk 10%R
  * PoissonDisk 12%R
  * PoissonDisk 15%R


Inputs: **1**&emsp;[Input]&emsp;&emsp;&emsp;
Outputs: **1**&emsp;[Output]  
&nbsp;
### ![Image108](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/108.jpg)&emsp;THRBLUR3
-108-&emsp;&emsp;
*Threshold Gaussian Blur, 3 channels.*  
* Since 3/2022 is better to use MeanShift3 module. It'S very much faster.  
  
&emsp;__Parameters (5):__
* Radius&emsp;(Integer)&emsp;Default 2
* R Cents&emsp;(From 0 to 99)&emsp;Default 0
* Threshold&emsp;(From 1 to 999)&emsp;Default 1
* Extra Iterations&emsp;(Integer)&emsp;Default 0
* Select Approximation (Speed)     :&emsp;Default [Exact (Slow)]
  * Exact (Slow)
  * Separable
  * PoissonDisk 6%R
  * PoissonDisk 8%R
  * PoissonDisk 10%R
  * PoissonDisk 12%R
  * PoissonDisk 15%R


Inputs: **3**&emsp;[Input1]&emsp;[Input2]&emsp;[Input3]&emsp;&emsp;&emsp;
Outputs: **3**&emsp;[Output1]&emsp;[Output2]&emsp;[Output3]  
&nbsp;
### ![Image061](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/061.jpg)&emsp;TILTSHIFT
-061-&emsp;&emsp;
*Fake Miniature - ToyEffect - Good with 'Panoramas' Pictures.*  
Classic Fake Miniature - ToyEffect .  
  
&emsp;__Parameters (4):__
* Horizon&emsp;(From 1 to 99)&emsp;Default 50
* Amount&emsp;(From 1 to 200)&emsp;Default 100
* Saturation&emsp;(From 0 to 100)&emsp;Default 25
* Shape    :&emsp;Default [Horizontal]
  * Horizontal
  * Circle (Gaussian)
  * Ellipse
  * Circle (Flat)


Inputs: **3**&emsp;[R]&emsp;[G]&emsp;[B]&emsp;&emsp;&emsp;
Outputs: **3**&emsp;[R]&emsp;[G]&emsp;[B]  
&nbsp;
### ![Image201](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/201.jpg)&emsp;VMOTIONBLUR
-201-&emsp;&emsp;
*Video Motion blur. Use only with videos frames.*  
  
&emsp;__Parameters (1):__
* Motion &emsp;(From 1 to 99)&emsp;Default 80


Inputs: **3**&emsp;[R]&emsp;[G]&emsp;[B]&emsp;&emsp;&emsp;
Outputs: **3**&emsp;[R]&emsp;[G]&emsp;[B]  
&nbsp;
### ![Image110](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/110.jpg)&emsp;ZMBLUR
-110-&emsp;&emsp;
*ZOOM BLUR (1 channel).*  
  
&emsp;__Parameters (4):__
* Center X&emsp;(From -200 to 200)&emsp;Default 0
* Center Y&emsp;(From -200 to 200)&emsp;Default 0
* Blur Amount&emsp;(From 1 to 100)&emsp;Default 1
* Progressive = Blur More far from center      :&emsp;Default [Constant]
  * Constant
  * Progressive
  * Prog. Squared
  * Prog. Squared 2


Inputs: **1**&emsp;[Input]&emsp;&emsp;&emsp;
Outputs: **1**&emsp;[Output]  
&nbsp;
### ![Image111](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/111.jpg)&emsp;ZMBLUR3
-111-&emsp;&emsp;
*ZOOM BLUR 3 channels.*  
  
&emsp;__Parameters (4):__
* Center X&emsp;(From -200 to 200)&emsp;Default 0
* Center Y&emsp;(From -200 to 200)&emsp;Default 0
* Blur Amount&emsp;(From 1 to 100)&emsp;Default 1
* Progressive = Blur More far from center      :&emsp;Default [Constant]
  * Constant
  * Progressive
  * Prog. Squared
  * Prog. Squared 2


Inputs: **3**&emsp;[Input1]&emsp;[Input2]&emsp;[Input3]&emsp;&emsp;&emsp;
Outputs: **3**&emsp;[Output1]&emsp;[Output2]&emsp;[Output3]  
***
# MISC
&nbsp;
### ![Image249](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/249.jpg)&emsp;DRAWTEXT
-249-&emsp;&emsp;
*Basic Text Drawer.*  
  
&emsp;__Parameters (10):__
* Text&emsp;Default 0
* Font :&emsp;Default [Segoe UI]
  * Segoe UI
  * Segoe UI B
  * Courier New
  * Courier New B
  * Comic Sans
  * Comic Sans B
* Font Height &emsp;(Integer)&emsp;Default 12
* color R&emsp;(From 0 to 1000)&emsp;Default 500
* color G&emsp;(From 0 to 1000)&emsp;Default 500
* color B&emsp;(From 0 to 1000)&emsp;Default 500
* rect X&emsp;(From 0 to 1000)&emsp;Default 250
* rect Y&emsp;(From 0 to 1000)&emsp;Default 250
* rect Width&emsp;(From 0 to 1000)&emsp;Default 250
* rect Height&emsp;(From 0 to 1000)&emsp;Default 250


Inputs: **3**&emsp;[R]&emsp;[G]&emsp;[B]&emsp;&emsp;&emsp;
Outputs: **3**&emsp;[R]&emsp;[G]&emsp;[B]  
&nbsp;
### ![Image009](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/009.jpg)&emsp;FLOW
-009-&emsp;&emsp;
*Calc Gradient Flow - Outputs 1-Magnitude, 2-Angle (Range 0-1).*  
This compute for the given input the Angle and Magnitude of the pixels Flow. .  
  
&emsp;__Parameters (2):__
* Smooth&emsp;(Integer)&emsp;Default 0
* Smooth Mode    :&emsp;Default [Standard]
  * Standard
  * Advanced


Inputs: **1**&emsp;[Input]&emsp;&emsp;&emsp;
Outputs: **2**&emsp;[Magnitude]&emsp;[Angle]  
&nbsp;
### ![Image027](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/027.jpg)&emsp;HUE-HARM
-027-&emsp;&emsp;
*HUE Harmonizer (Input 1 = HUE, Input 2 = Saturation).*  
Harmonize HUE in several ways. (Input 1 = HUE, Input 2 = Saturation)
It creates a circular Histogram of Hue weighted by Saturation.
Then Finds the Scheme rotation that best match the histogram.
And changes the Hue according to Scheme angles.
(Works better with Quasimondo-HSL colorspace)
Auto: Auto select best scheme to apply.
.  
  
&emsp;__Parameters (2):__
* Scheme      :&emsp;Default [Auto (Scheme)]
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
* Interpolate&emsp;(ON/OFF)&emsp;Default OFF


Inputs: **2**&emsp;[HUE]&emsp;[Saturation]&emsp;&emsp;&emsp;
Outputs: **1**&emsp;[HUE]  
&nbsp;
### ![Image208](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/208.jpg)&emsp;LENS
-208-&emsp;&emsp;
*Camera Distorsion.*  
  
&emsp;__Parameters (2):__
* Stength  &emsp;(From -250 to 3000)&emsp;Default 150
* Quality mode      :&emsp;Default [raw]
  * raw
  * bilinear


Inputs: **3**&emsp;[R ]&emsp;[G ]&emsp;[B ]&emsp;&emsp;&emsp;
Outputs: **3**&emsp;[R ]&emsp;[G ]&emsp;[B ]  
&nbsp;
### ![Image209](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/209.jpg)&emsp;MAGNIFIER
-209-&emsp;&emsp;
*Magnifier Glass.*  
  
&emsp;__Parameters (4):__
* Size  &emsp;(From 2 to 100)&emsp;Default 10
* Zoom Factor &emsp;(From 100 to 1000)&emsp;Default 400
* Pos X  &emsp;(From -1000 to 1000)&emsp;Default 0
* Pos Y&emsp;(From -1000 to 1000)&emsp;Default 0


Inputs: **3**&emsp;[R ]&emsp;[G ]&emsp;[B ]&emsp;&emsp;&emsp;
Outputs: **3**&emsp;[R ]&emsp;[G ]&emsp;[B ]  
&nbsp;
### ![Image288](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/288.jpg)&emsp;NEWNODETEST3
-288-&emsp;&emsp;
*www.*  
  
&emsp;__Parameters (2):__
* Radius &emsp;(From 5 to 120)&emsp;Default 20
* Ierarions &emsp;(From 5 to 1000)&emsp;Default 200


Inputs: **3**&emsp;[In]&emsp;[]&emsp;[]&emsp;&emsp;&emsp;
Outputs: **3**&emsp;[Out]&emsp;[]&emsp;[]  
&nbsp;
### ![Image197](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/197.jpg)&emsp;PLASTICWRAP
-197-&emsp;&emsp;
*Plastic Wrap Effect.*  
  
&emsp;__Parameters (5):__
* Light X&emsp;(From -100 to 100)&emsp;Default 100
* Light Y&emsp;(From -100 to 100)&emsp;Default -100
* Details &emsp;(From 0 to 100)&emsp;Default 50
* Ref. Power&emsp;(From 2 to 50)&emsp;Default 10
* Intensity &emsp;(From 10 to 100)&emsp;Default 100


Inputs: **3**&emsp;[R]&emsp;[G]&emsp;[B]&emsp;&emsp;&emsp;
Outputs: **3**&emsp;[R]&emsp;[G]&emsp;[B]  
&nbsp;
### ![Image239](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/239.jpg)&emsp;SKIN
-239-&emsp;&emsp;
*Skin tone adjust  (WIP).*  
  
&emsp;__Parameters (5):__
* SkinAdjust&emsp;(From -100 to 100)&emsp;Default 20
* MaxHueShift&emsp;(From 0 to 100)&emsp;Default 25
* SkinHue&emsp;(From 0 to 100)&emsp;Default 5
* SkinHueThreshold&emsp;(From 0 to 100)&emsp;Default 40
* MaxSaturationShift&emsp;(From 0 to 100)&emsp;Default 0


Inputs: **3**&emsp;[R]&emsp;[G]&emsp;[B]&emsp;&emsp;&emsp;
Outputs: **3**&emsp;[R]&emsp;[G]&emsp;[B]  
&nbsp;
### ![Image236](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/236.jpg)&emsp;SPHERE
-236-&emsp;&emsp;
*From flat picture to sphere (WIP).*  
  
&emsp;__Parameters (6):__
* Rot X&emsp;(From -180 to 180)&emsp;Default 0
* Rot Z&emsp;(From -180 to 180)&emsp;Default 0
* Amplitude (X)&emsp;(From 180 to 360)&emsp;Default 180
* BackGround:&emsp;Default [Black]
  * Black
  * Blurred
* Hi Quality  &emsp;(ON/OFF)&emsp;Default OFF
* Video Rot. Speed&emsp;(From -200 to 200)&emsp;Default 0


Inputs: **3**&emsp;[1]&emsp;[2]&emsp;[3]&emsp;&emsp;&emsp;
Outputs: **3**&emsp;[1]&emsp;[2]&emsp;[3]  
&nbsp;
### ![Image244](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/244.jpg)&emsp;STRAIGHTEN
-244-&emsp;&emsp;
*Auto Straighten ( Rotate along horizon ) WIP...*  
  


Inputs: **3**&emsp;[R]&emsp;[G]&emsp;[B]&emsp;&emsp;&emsp;
Outputs: **3**&emsp;[R]&emsp;[G]&emsp;[B]  
&nbsp;
### ![Image256](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/256.jpg)&emsp;TINYPLANET
-256-&emsp;&emsp;
*Tiny Planet effect.*  
  
&emsp;__Parameters (9):__
* Mode   :&emsp;Default [Full Circle]
  * Full Circle
  * Half Circle
* Planet Size&emsp;(From 50 to 200)&emsp;Default 100
* Center X&emsp;(From -100 to 100)&emsp;Default 0
* Center Y&emsp;(From -100 to 100)&emsp;Default 0
* Sky Repeat &emsp;(ON/OFF)&emsp;Default OFF
* Inverse&emsp;(ON/OFF)&emsp;Default OFF
* Falloff&emsp;(From -200 to 200)&emsp;Default 0
* Overlap ends&emsp;(From 0 to 100)&emsp;Default 0
* Antialias &emsp;(ON/OFF)&emsp;Default OFF


Inputs: **3**&emsp;[R]&emsp;[G]&emsp;[B]&emsp;&emsp;&emsp;
Outputs: **3**&emsp;[R]&emsp;[G]&emsp;[B]  


<details open>
<summary> (Expand/Collapse)

**See more ...**
</summary>

Here you can see some images created using TinyPlanet Module.

![IMAGE](https://lh3.googleusercontent.com/JxYKZouO5Dx58RMXZdVVEmIIRXm1Gb3V6Kcz5D3pAluV0fPU-sPLiEv5sAskalQHlsF2kgpPvTbQM2GzyxgDON14_ukRrQtIRFUpp4KFpYk4s8-mmRRPpY1FJE439M0TA_HfGyft36PQQH7qdX0hpMgpsmppZpiHKTgTsCVwsSXeU4coS7C-TpIoQ4LYVNQkMd41mGTm5fmtrprrxHfNA2kIm4t4UCNWyNIu1VoIruvc8MHPWXjnF3QdeuGLGosSuOAmXHqbWzEMsAQDGu9HB4aYydUJkd4ge_SyD2c8DY7xAqR2CzZQH5hh4KcMpEOslhiDKMD_U298ncpIH4KeIrfZ0cClAnZW3kXHauJf9o2ZnYugFL-XeyGpRSMqrXsdnx1OJrf58BC34z0SR-p13Zw0wm59tb69mDqsuq_qlTl5szPT0XXaDd9F72NbS28slKdMT1pUSpk5vqOpRmiLmL2rLHx-5q-khn9EWmDI4yeBA7TempOPfy6b8IEXgZDhKe-WbnrAEvvUxBNl7_CpPDJy1taWLZ1HYaS1_3TBzbcZr3nShLlappmkm3eHkJc_raimNnn_e3bwJGqieOagNVHuFPLa6rA2EO4j2MLW-lKhslf-EWYEwAF2iiT4Xzr49V7LUWI3nO9wVOAOoFiRJCJyPTRaV5-XIjnejMzKdtdiNvIPr2HzmUY=w781-h661-no)

![IMAGE](https://lh3.googleusercontent.com/Bd2BF27d9iQXX3wVIBMKvAtoUE7pjlRClAsw_fzSq-Wg56olVbzINezyzhq3X6G0QxWdmoytk2G97PKsIylFsaKEBufb7JsRyZpD9q1PDyoRbx9iLTM9opKYgXeKDrNVpifdPPCXroWSoJSt2e9lhCoc57xuQ8MDhZnxgLF2gBbFiqhupH7x4npux1D7PZSneZl4dUQuxRt796AcZat3QrC9VqYBqxudAcvVqJHyr0Ed52-uhqS7br-eXwPZn4B3NS3KGczSJQhcvTn89LQ-a_tjX48lM08Dg_NCaCLhDzlJPVEfjVtbHkGr3CNCu52id5ZDguFVboRnf3k56rXYDYQPO2BQ2iOq3BVHs3x5YcZ5jfpX72191ETVcwMRNcrBzyTfLLlIf5khDfSrcipvBwc7Vq0X6TZHSXS5L5uFHI0zFKB7jzikuMJbu2pd-u1HcIiiUkKQzkrsIgAh_DlRNaEt0nxnTrmmNlDvq6zqHJLlCiZABqiewZSEcfSuX9-b6BnE-2clP75M3gxBD8JCtZvIhAWTT3qe2XEoZWkrX2dRz5QuzfCRdF0YA_bCTT-Pcx8QSTuHVGoA-PLKOIk0WzZKHw6HK9iG5lscWSX9sOmRE3n1reMDZapFxrtnVO24dtceR3CfhYnu38O3hpzNiLR4zjFw33TdTGAuUwOhxE-NdbmV8vyt8ts=w652-h661-no)

</details>

  
&nbsp;
### ![Image226](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/226.jpg)&emsp;VSPLIT
-226-&emsp;&emsp;
*Split Before and after (Useful for Videos).*  
  
&emsp;__Parameters (1):__
* &emsp;(ON/OFF)&emsp;Default OFF


Inputs: **6**&emsp;[R left]&emsp;[G left]&emsp;[B left]&emsp;[R right]&emsp;[G right]&emsp;[B right]&emsp;&emsp;&emsp;
Outputs: **3**&emsp;[red ]&emsp;[green ]&emsp;[blue ]  
***
# ART
&nbsp;
### ![Image265](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/265.jpg)&emsp;CARTOONIZE
-265-&emsp;&emsp;
*Miorsoft CartoonizeMe V2 Effect.*  
Effect like Miorsoft CartoonizeMe V2 ( https://miorsoft.github.io/Site/CartoonizeMe/index.html ).  
  
&emsp;__Parameters (1):__
* Iterations     :&emsp;Default [2 Iter]
  * 1 Iter
  * 2 Iter
  * 3 Iter
  * 4 Iter
  * 5 Iter


Inputs: **3**&emsp;[R]&emsp;[G]&emsp;[B]&emsp;&emsp;&emsp;
Outputs: **3**&emsp;[R]&emsp;[G]&emsp;[B]  
&nbsp;
### ![Image272](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/272.jpg)&emsp;DICES
-272-&emsp;&emsp;
*Dices effect.*  
Convert image to grayscale and quantize it to 6 levels. Each one is drawn as a Dice.
In 'OUT' folder an info file named Dices.txt is created.  
  
&emsp;__Parameters (3):__
* Dice Size&emsp;(Integer)&emsp;Default 24
* B or W:&emsp;Default [Black]
  * White
  * Black
* Quantizer     :&emsp;Default [OTSU]
  * Histogram Based
  * OTSU
  * GNG


Inputs: **3**&emsp;[R]&emsp;[G]&emsp;[B]&emsp;&emsp;&emsp;
Outputs: **1**&emsp;[Out]  
&nbsp;
### ![Image211](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/211.jpg)&emsp;FRACTALIZE
-211-&emsp;&emsp;
*Experimental picture to fractal.*  
  
&emsp;__Parameters (3):__
* Real&emsp;(From -200 to 200)&emsp;Default -78
* Imm.&emsp;(From -200 to 200)&emsp;Default -12
* Randomize &emsp;(ON/OFF)&emsp;Default OFF


Inputs: **3**&emsp;[R ]&emsp;[G ]&emsp;[B ]&emsp;&emsp;&emsp;
Outputs: **3**&emsp;[R ]&emsp;[G ]&emsp;[B ]  
&nbsp;
### ![Image121](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/121.jpg)&emsp;MOSAIC
-121-&emsp;&emsp;
*Mosaic Effect.*  
  
&emsp;__Parameters (3):__
* Algorithm  :&emsp;Default [V 0.3.3600]
  * V 0.3.1600
  * V 0.3.3600
* Tile Size&emsp;(From 7 to 50)&emsp;Default 9
* Voronoi&emsp;(ON/OFF)&emsp;Default ON


Inputs: **3**&emsp;[R]&emsp;[G]&emsp;[B]&emsp;&emsp;&emsp;
Outputs: **3**&emsp;[R]&emsp;[G]&emsp;[B]  
&nbsp;
### ![Image202](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/202.jpg)&emsp;NNART
-202-&emsp;&emsp;
*Experimental Neural network reconstruction  (SLOW!).*  
  
&emsp;__Parameters (1):__
* View Progress&emsp;(ON/OFF)&emsp;Default OFF


Inputs: **3**&emsp;[R]&emsp;[G]&emsp;[B]&emsp;&emsp;&emsp;
Outputs: **3**&emsp;[R]&emsp;[G]&emsp;[B]  
&nbsp;
### ![Image159](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/159.jpg)&emsp;OILPAINT
-159-&emsp;&emsp;
*Oil Painting classic effect.*  
  
&emsp;__Parameters (2):__
* Radius&emsp;(Integer)&emsp;Default 4
* Fast Mode&emsp;(ON/OFF)&emsp;Default ON


Inputs: **1**&emsp;[In]&emsp;&emsp;&emsp;
Outputs: **1**&emsp;[Out]  
&nbsp;
### ![Image160](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/160.jpg)&emsp;OILPAINT3
-160-&emsp;&emsp;
*Oil Painting classic effect (3Channels).*  
  
&emsp;__Parameters (2):__
* Radius&emsp;(Integer)&emsp;Default 4
* Fast Mode&emsp;(ON/OFF)&emsp;Default ON


Inputs: **3**&emsp;[R]&emsp;[G]&emsp;[B]&emsp;&emsp;&emsp;
Outputs: **3**&emsp;[R]&emsp;[G]&emsp;[B]  
&nbsp;
### ![Image044](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/044.jpg)&emsp;PENCIL
-044-&emsp;&emsp;
*Pencil Drawing    (Still Developing).*  
  


Inputs: **1**&emsp;[In]&emsp;&emsp;&emsp;
Outputs: **1**&emsp;[Out]  
&nbsp;
### ![Image122](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/122.jpg)&emsp;PHOTOMOSAIC
-122-&emsp;&emsp;
*WIP DO NOT USE !!!! Tile Photo Mosaic Artwork   (WIP).*  
  
&emsp;__Parameters (5):__
* Folder Path&emsp;Default 0
* Tile Size&emsp;(From 8 to 40)&emsp;Default 8
*    :&emsp;Default [As Source]
  * As Source
  * 4:3
  * 3:4
* Tile Placement mode   :&emsp;Default [Standard]
  * Standard
  * Brick
  * Circle
* OutPut Size&emsp;(From 200 to 5000)&emsp;Default 200


Inputs: **3**&emsp;[R]&emsp;[G]&emsp;[B]&emsp;&emsp;&emsp;
Outputs: **3**&emsp;[R]&emsp;[G]&emsp;[B]  
&nbsp;
### ![Image063](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/063.jpg)&emsp;PIXELATE
-063-&emsp;&emsp;
*Pixelate.*  
Just a simple Pixelate filter (including gap).  
  
&emsp;__Parameters (2):__
* Dot Size&emsp;(From 1 to 32)&emsp;Default 8
* Gap Size&emsp;(From 0 to 16)&emsp;Default 0


Inputs: **3**&emsp;[R]&emsp;[G]&emsp;[B]&emsp;&emsp;&emsp;
Outputs: **3**&emsp;[R]&emsp;[G]&emsp;[B]  
&nbsp;
### ![Image278](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/278.jpg)&emsp;POINTILLISM
-278-&emsp;&emsp;
*Simple pointillism effect.*  
If you need a more advanced algorithm use 'Stippling2' module.  
  
&emsp;__Parameters (10):__
* Spacing&emsp;(From 5 to 100)&emsp;Default 20
* Radius&emsp;(From 2 to 100)&emsp;Default 15
* BCKGRND White&emsp;(From 0 to 100)&emsp;Default 50
* Light&emsp;(From 0 to 100)&emsp;Default 50
* Flatness&emsp;(From 25 to 500)&emsp;Default 100
* Light X&emsp;(From -100 to 100)&emsp;Default -40
* Light Y&emsp;(From -100 to 100)&emsp;Default -40
* Shiness&emsp;(From 0 to 100)&emsp;Default 25
* Color  :&emsp;Default [Surface]
  * central Pixel
  * Surface
* Sunflower&emsp;(ON/OFF)&emsp;Default OFF


Inputs: **3**&emsp;[R]&emsp;[G]&emsp;[B]&emsp;&emsp;&emsp;
Outputs: **3**&emsp;[R]&emsp;[G]&emsp;[B]  
&nbsp;
### ![Image241](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/241.jpg)&emsp;PUZZLE
-241-&emsp;&emsp;
*Jigsaw Puzzle.*  
Thanks to Olaf Schmidt.  
  
&emsp;__Parameters (1):__
* N Pieces&emsp;(Integer)&emsp;Default 6


Inputs: **3**&emsp;[R]&emsp;[G]&emsp;[B]&emsp;&emsp;&emsp;
Outputs: **3**&emsp;[R]&emsp;[G]&emsp;[B]  
&nbsp;
### ![Image223](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/223.jpg)&emsp;Q-BERTIFY
-223-&emsp;&emsp;
*Q-Bert effect.*  
  
&emsp;__Parameters (2):__
* Block Size&emsp;(From 5 to 50)&emsp;Default 20
* Just hexagons&emsp;(ON/OFF)&emsp;Default OFF


Inputs: **3**&emsp;[R ]&emsp;[G ]&emsp;[B ]&emsp;&emsp;&emsp;
Outputs: **3**&emsp;[red ]&emsp;[green ]&emsp;[blue ]  
&nbsp;
### ![Image271](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/271.jpg)&emsp;SANDART
-271-&emsp;&emsp;
*Experimental SandArt. Find Edges and fill. VERY VERY SLOW! (WIP).*  
To test the first time select as output 'SIMPLIFIED'.
So you can see the edges.
Then set ouput as 'FULL' and run. 
It will take very long. Number of iteration affects quality and speed.
.  
  
&emsp;__Parameters (6):__
* Output :&emsp;Default [SIMPLIFIED]
  * FULL
  * SIMPLIFIED
  * JUST CANNY
* Blur &emsp;(From 0 to 1000)&emsp;Default 450
* LOW Threshold&emsp;(From 0 to 1000)&emsp;Default 50
* high Threshold&emsp;(From 0 to 1000)&emsp;Default 100
* Polygon Simplify&emsp;(From 5 to 100)&emsp;Default 20
* Iterations&emsp;(Integer)&emsp;Default 10


Inputs: **3**&emsp;[In]&emsp;[]&emsp;[]&emsp;&emsp;&emsp;
Outputs: **3**&emsp;[Out]&emsp;[]&emsp;[]  
&nbsp;
### ![Image213](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/213.jpg)&emsp;STIPPLE2
-213-&emsp;&emsp;
*Stipple effect. WIP. To use only with video frames.*  
  


Inputs: **1**&emsp;[In ]&emsp;&emsp;&emsp;
Outputs: **1**&emsp;[Out ]  
&nbsp;
### ![Image210](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/210.jpg)&emsp;STIPPLING
-210-&emsp;&emsp;
*Stippling (static) based on Poisson disc distribution. Module 'Stipple2' gives better output.*  
  
&emsp;__Parameters (6):__
* Dot Size&emsp;(From 25 to 100)&emsp;Default 25
* 'White' Distance&emsp;(From 10 to 50)&emsp;Default 25
* Contrast&emsp;(From 100 to 400)&emsp;Default 100
* 'White' Threshold&emsp;(From 800 to 1000)&emsp;Default 1000
* Black background&emsp;(ON/OFF)&emsp;Default OFF
* Display N Points&emsp;(ON/OFF)&emsp;Default ON


Inputs: **1**&emsp;[In ]&emsp;&emsp;&emsp;
Outputs: **1**&emsp;[Out ]  
&nbsp;
### ![Image245](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/245.jpg)&emsp;STIPPLING2
-245-&emsp;&emsp;
*Stippling (voronoi based). Very good !.*  
Basically this algorithm adds and removes points according to their density (Darkness) of area. Movement of the points is done by iterating the computation of the Voronoi diagram.
 You can adjust gamma connecting module 'Gamma' 'Pow' or other mapping ones before this module.".  
  
&emsp;__Parameters (8):__
* Dot Size&emsp;(From 30 to 100)&emsp;Default 30
* Previous State&emsp;(ON/OFF)&emsp;Default OFF
* dot type :&emsp;Default [Fixed Radii]
  * Variable Radii
  * Fixed Radii
* Quality :&emsp;Default [[1.5] Medium]
  * [1.0] Basic (Faster)
  * [1.5] Medium
  * [2.0] High
* Density Adjust&emsp;(From 50 to 200)&emsp;Default 100
* Gamma Correction&emsp;(From 50 to 200)&emsp;Default 100
* Export as:&emsp;Default [No Export]
  * No Export
  * SVG
  * TXT
* Show Steps&emsp;(ON/OFF)&emsp;Default OFF


Inputs: **1**&emsp;[In ]&emsp;&emsp;&emsp;
Outputs: **1**&emsp;[Out ]  


<details open>
<summary> (Expand/Collapse)

**See more ...**
</summary>

Here you can see an example of the Effect.

![IMAGE](https://lh3.googleusercontent.com/1VeeQ7WyhXNSOAL8UWnp3IhoftEXXSHzUcsjrvI8VqbVAZ0MAOSTgZwhnAr0U7SEOkzO2V8juL0wee2mZUmIsdbcUH2-VY147LYkBzdiYufFVSPn6ORiKierUxRvJLz32KA72_uiFjkzlVLeCATHFyFpvhXKGvZp4k_LpT8Ts7aLzTLuHaK67t8UrVBCdwSYQcBQSXERKwcMC8RDUzd76gHyNHuHU98UfpMeiBIOnidgyyydeu3mbQL2FUrkZgzaJqX-Ivbbj_r-6XqtzWAZAgZJgM1fmOMeUnItcuK2Lp_VcFpXgC39nIBu7v_o89b45Ixs1y5FFGWvPep4NhSufAlVILNhK8g0kfoXK7cdmGBCqyOYVAVFOtiaZzmH4XJp8LAZHfvUtGr4aF7BD5pxEmMsg83HReuCjUGs23ZZlV65UDP1fV7yFkGjCkW4UpMYEpoZnnwe5PxmVYPaLfqaJMiKG6gePoqkm3MmFicg2qdvvZJfb9Q78_dnVICBXWDdvQR_k6URZ76b7-BjYFHTyaFhvBt-H7jfNJ9XwVu1rCQiJJtUnF7H6JI7hH38SMz0-j4aQCCv8qkV0sfIwRV6IXeDEPbGBygGsxfglgZJj4Um0AVFTWZTYaPuay0D-smBf4TqYSqNmUpJZpdVnAtcX4f71_aUsMWtbM_eYsSMXaRA-j4o1Kufyqh5u3_tJYLBfRmZUKIVCkhgMVkItPwwi2mrfObIE-nTVWbCG-izRhTfBvSj=w991-h656-no)

![IMAGE](https://lh3.googleusercontent.com/1cwFuJz8Mb0-if6zFG6kQEYv2c7X7itfTFnP62GtyQHJqq2qru9s5VCUMsOshv7OpfIIqlFlftNKMz6tXGWHc0Ow0SDVDw99kq-67nPseYnIsmlX9O1KlB5lLpQc-5hTxoXN09u3zXDYKuQMD_DiGx7ipu8uikg1Fh895T9dTq7UNIZ6jOlMn4WrHY7MH6iTJN2p5B4V-T5W1HOAVRaIV78jdtCo5-QiYkdUYP6Nsg2oyah58ja3s2TiZxD35C7XnvNdhkJLp2FYOhH0bBd4na1oQ_pvOknWOdjzh3XEqVn1vFlX778RGpvYRfziuUvxqnKX384cnvM8zYeaddLTBVQizCdYT5fdespOfy32Uk95hYK7LTv5_GkEie_vc8DXcXJ1Nob39uQMd8C3pvWGpk2Y7ocofzeEeXHgd4vQwM5usDSeUnaLCn9KGTk9uNiMMJGQQ3kcfSP7lAKOvKTpcwvnnkW4ROLc97fx9iiDC9PYNC0fwlL29bxTYro4JU9bxezMfrWHW-U4YHBUBZfcaiAF_NoMOY8p_Iv34zawfpO8veW5M7Pc4A4wu5zhlyUk9BrKayVieNfuLsTk-z20ZZ4uqOWaOJg7W3or9PtFu_OEvCCPITJ9fvBf4FDej_CdrcL6q2awunpCVHWCU_f7-wxlVTTNzlYnnYplmOK2zGsPOp5sQyz8fCNhvAEN-tQZy0Hzppm6B4eZR2IPPL7fDS1c8wNIhNGVAuwStcv4ISvv6AzF=w726-h656-no)

</details>

  
&nbsp;
### ![Image175](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/175.jpg)&emsp;VORONOI
-175-&emsp;&emsp;
*Experimental Voronoi Tassellation.*  
  
&emsp;__Parameters (2):__
* Density &emsp;(From 25 to 1000)&emsp;Default 100
* Triangulate&emsp;(ON/OFF)&emsp;Default OFF


Inputs: **3**&emsp;[R]&emsp;[G]&emsp;[B]&emsp;&emsp;&emsp;
Outputs: **3**&emsp;[R]&emsp;[G]&emsp;[B]  
&nbsp;
### ![Image261](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/261.jpg)&emsp;XBIRO
-261-&emsp;&emsp;
*Aristic Biro.*  
  


Inputs: **1**&emsp;[In]&emsp;&emsp;&emsp;
Outputs: **1**&emsp;[Out]  
&nbsp;
### ![Image286](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/286.jpg)&emsp;XDROPS
-286-&emsp;&emsp;
*Fluid Drops Marbling Effect Art.*  
This effect is still Work In Progress (It Could be modified in succesive Verion) .  
  
&emsp;__Parameters (2):__
* Mode  :&emsp;Default [2nd]
  * 1st
  * 2nd
  * Experimental (1)
* Aspect  :&emsp;Default [Flat]
  * Flat
  * 3D


Inputs: **3**&emsp;[R]&emsp;[G]&emsp;[B]&emsp;&emsp;&emsp;
Outputs: **3**&emsp;[R]&emsp;[G]&emsp;[B]  
&nbsp;
### ![Image237](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/237.jpg)&emsp;XFRACT
-237-&emsp;&emsp;
*Do NOT Use WIP!!!.*  
  


Inputs: **3**&emsp;[1]&emsp;[2]&emsp;[3]&emsp;&emsp;&emsp;
Outputs: **3**&emsp;[1]&emsp;[2]&emsp;[3]  
&nbsp;
### ![Image100](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/100.jpg)&emsp;XMESH
-100-&emsp;&emsp;
*Creates a Mesh by selecting the most relevant points and drawing them according to proximity.*  
  
&emsp;__Parameters (1):__
* N Points&emsp;(From 1000 to 10000)&emsp;Default 1000


Inputs: **1**&emsp;[in]&emsp;&emsp;&emsp;
Outputs: **1**&emsp;[out]  
&nbsp;
### ![Image193](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/193.jpg)&emsp;XPAINTER
-193-&emsp;&emsp;
*Painter Effect.*  
  
&emsp;__Parameters (2):__
* Tool     :&emsp;Default [Brush]
  * Brush
  * Felt-tip pen
* Opacity&emsp;(From 10 to 100)&emsp;Default 55


Inputs: **3**&emsp;[R]&emsp;[G]&emsp;[B]&emsp;&emsp;&emsp;
Outputs: **3**&emsp;[R]&emsp;[G]&emsp;[B]  
&nbsp;
### ![Image238](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/238.jpg)&emsp;XPAINTER2
-238-&emsp;&emsp;
*Painter Effect (2nd).*  
  
&emsp;__Parameters (2):__
* Coarse Length&emsp;(From 3 to 20)&emsp;Default 6
* Fine Length&emsp;(From 6 to 20)&emsp;Default 10


Inputs: **3**&emsp;[R]&emsp;[G]&emsp;[B]&emsp;&emsp;&emsp;
Outputs: **3**&emsp;[R]&emsp;[G]&emsp;[B]  


<details open>
<summary> (Expand/Collapse)

**See more ...**
</summary>

Here you can see some images created using __xPAINTER2 00__ project.

![IMAGE](https://lh3.googleusercontent.com/kD5p0lMzcdtIa2AdTtZbXH9T42zl7p9TUV49HE4qyNo0lqImB7DsbnB7ZGQoy_bDJjKBp1zCvD5v7gTO6iRvAwFs51CLlRfZE3qM6jLmZVm3NAM2XJNG9lY7Fn9QuIn9B2u_tAh21xmDtV-ZrLHmv7ypq7GTfkH-xyu29UxKRCxpMnluCNvqJ7-9K-fneV6W-fSxuXQUsSxwKUmqylX551sQjl8L_Dw0HYxTsp0o5fX18YPXrr_eBLATVRdcfJErU_8nJPBIyZMcBrGWzkhe11V6eZ5J1f8dWgvcFeKGjjM1nBOc2-uP5jqzGKI5jjJU2Iq0n70icw0bUjys0OgeH2A65RrAgCnINDArgIS6XEsu3BzwNVFGdNC7nIvAu8ha05DT1MvE3Zz3sIEVeuDs0HTZpW0YUQtFq_se_wHJRrTtenf7ANE0Idmc1CbziOMgj0rb_zrtLjckxuwUuFkqGAarPk0TBgWxVCorVTwPuHeyKqgINPAOY9w2YuHBEvAZmTGriNRjIl8ZhCApkcg7C3s3uXqn9No82xfbMC1cBcAMunPIQr5p8RXnXb5XlSqcFsvOanO2Q9_j9-cvJxVIWhCuZVRf4p5O-toDtLpT_Z7fG4nhObKHh-uoWd_D_HIpj_F3LGBpO9buzD6NnllznTNVe_0vzn_OFQC9giaD4YB4DgT0hVAWwuA-Lsw-WRe5UxIouR4ric7Q7Nd4Q5-RjX_jvz6AZCuZlNi-65WisESd__6r=w1024-h579-no)

![IMAGE](https://lh3.googleusercontent.com/ptTFPRzSHlUKgi2_GMTVTU9QrRG21u_vAabFbJi_LkvOFpVMR1X9NOPHvhkG6QOUc2_afVVws1jCZKTaulSqgl5dgcSwXjv6d9jhnPSHigdDmAmrYkyupSD8fkqCDpwhgpaNL-qny5XN6PVNxexZzreHC5ActsRyI9Zyf18CKhZrdOi1M_4_FuBBbsjpiD8LzaE0-dy-oDBi4h2Wt2wrPTFTMP-V7D-SfDuDgQQTf2n-4tkSE9BGyGXusdfJHIgOv54ZEBIVEg7X57lW0ofIlGCQaz1xCexWlaGaMrdW3mrwtee8cmWLKK9C3SgO47B0L7QVPBDc5SpgHYbaGJ0EEtGhKmiwZnys49OqFlgJCVkmEIO6iyVC_SFVcLZMHgsdQTYidKgb6YjlnQqHrvp3rni2m6RtoBWo4SLlZ-Kx5ojOg6YfunUlI6jTuFU_UiZ0pMfkiAhHr7WxQ0hJBHhDHzmmqHNChf_CZC8Tw2SYuPFDTn61jhfbO2NOIoi1SM3BuPI_WuvRggIJf4kW5MLLO-0WTZQ3JS4K9mybJ3GQVe5E8-NsVsa7DmV011YkIcm1RxwuZ6ZFFht-7fleBcWls7wgVIpbV03c18EgeQp2HVrtHUrHWGtDddfZ7wUILSs-zUDR4tPX4808zzodlb151BQ_s4QFYSs6isyXYjIharGcbY7PMMyvndwoSOcokkxhsCOmuxrqH_Eyu-IbXD0A5rRuCPzfJ2a3oZqv1Je37T8LosvU=w549-h656-no)

</details>

  
&nbsp;
### ![Image285](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/285.jpg)&emsp;XPAINTER3
-285-&emsp;&emsp;
*Painter Effect (3rd).*  
Painter Art.  
  
&emsp;__Parameters (9):__
* Brush Type & Strokes start position  :&emsp;Default [BRISTLY DoG]
  * SOLID    variance
  * SOLID    DoG
  * BRISTLY variance
  * BRISTLY DoG
* ColorSpace  :&emsp;Default [0 RYB(miorsoft)]
  * RGB
  * CMY
  * 0 RYB(miorsoft)
  * 1 RYB basic
  * 2 RYB lighten
  * 3 RYB OK
  * 4 RYB Trained1
  * 5 RYB Trained2
  * 6 RYB (Equations)
  * 7 RYB NN run
* Strokes 'Density'&emsp;(From 50 to 200)&emsp;Default 100
* Strokes Opacity&emsp;(From 20 to 100)&emsp;Default 70
* Strokes Border Opacity&emsp;(From 20 to 100)&emsp;Default 50
* Max Curvature&emsp;(From 5 to 40)&emsp;Default 15
* Color Randomness&emsp;(From 0 to 50)&emsp;Default 10
* Emboss&emsp;(From 0 to 200)&emsp;Default 100
* Display/Preview :&emsp;Default [Nothing]
  * Nothing
  * Levels
  * Strokes (Slow)


Inputs: **3**&emsp;[R]&emsp;[G]&emsp;[B]&emsp;&emsp;&emsp;
Outputs: **3**&emsp;[R]&emsp;[G]&emsp;[B]  


This is the third version of the painter effect.
It is more advanced than the others and has many settings available.
Let's take a look at them.
The first option is to select the type of brush which can be "solid" or "bristly", in addition you can choose the technique of the starting point of the strokes which can be based on Variance or "Difference of Gaussian blur" (DoG)[Difference of Gaussian].

The second option allows us to choose the color space to operate with.
If the normal RGB color space allows us to obtain hues equal to those in the source image, the RYB (red, yellow,blue) color space gives more interesting results in the gradients between brushstrokes.
For example, if there is a border defined by yellow and blue in the source image, using the RYB color space will cause the brushstrokes to fade and some green will be visible between these two colors.  As actually happens by blending yellow and blue.
The RYB color space currently has no unique conversion, so various types of conversion have been implemented. Most are based on Trilinear Interpolation while one (formula) is based on some equations.
Choose the one you like best based on your taste.

Then we have Stroke Density which basically defines the number of strokes.
Then we work in the opacity setting with Strokes Opacity and Strokes Border Opacity.
The first option determines the opacity of the strokes whether they are SOLID or BRISTLY.
The second works only if the brush is "SOLID" and determines the opacity of the outer part of the strokes.

Succeeding in the options we have "Max curvature," which determines how much a single brushstroke can curve, and "Color Randomness," which randomly "shifts" the starting colors of the brushstrokes.

Finally we have the "Emboss" option that adds an amount of relief to the final result (as if the brush strokes had a thickness highlighted by light).

This effect gives very pleasing results.
A certain (perhaps unique?) way by which to get better results would be to implement a full simulation where the color is simulated as a Fluid.
If you have suggestions please write to: r e e x r e @ g m a i l . c o m

Some Examples here:https://www.vbforums.com/showthread.php?792225-Program-Testers&p=5628092&viewfull=1#post5628092  
&nbsp;
### ![Image104](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/104.jpg)&emsp;XPENCIL
-104-&emsp;&emsp;
*Experimental Pencil.*  
  


Inputs: **3**&emsp;[red]&emsp;[green]&emsp;[blue]&emsp;&emsp;&emsp;
Outputs: **3**&emsp;[red]&emsp;[green]&emsp;[blue]  
&nbsp;
### ![Image248](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/248.jpg)&emsp;XPENCIL2
-248-&emsp;&emsp;
*Artistic Pencil effect.*  
  
&emsp;__Parameters (3):__
* Edges&emsp;(From 500 to 1000)&emsp;Default 900
* BackGround&emsp;(From 0 to 1000)&emsp;Default 333
* BG Mode   :&emsp;Default [Algo 1]
  * Algo 1
  * Algo 2


Inputs: **3**&emsp;[R]&emsp;[G]&emsp;[B]&emsp;&emsp;&emsp;
Outputs: **3**&emsp;[R]&emsp;[G]&emsp;[B]  
&nbsp;
### ![Image105](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/105.jpg)&emsp;XPOIS
-105-&emsp;&emsp;
*Experimental Pois Art.*  
  
&emsp;__Parameters (3):__
* Max Radius   &emsp;(From 20 to 99)&emsp;Default 20
* BackGround:&emsp;Default [Gray]
  * Gray
  * White
  * Black
  * Source
* Fill Gaps:&emsp;Default [Low x1]
  * Low x1
  * Medium x2
  * High x4
  * SuperHigh x8


Inputs: **3**&emsp;[red]&emsp;[green]&emsp;[blue]&emsp;&emsp;&emsp;
Outputs: **3**&emsp;[red]&emsp;[green]&emsp;[blue]  
&nbsp;
### ![Image192](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/192.jpg)&emsp;XSCRIBBLE
-192-&emsp;&emsp;
*'Messy curves draw effect'.*  
  
&emsp;__Parameters (7):__
* Density&emsp;(From 5 to 300)&emsp;Default 100
* Length&emsp;(From 10 to 200)&emsp;Default 100
* 'Curveness'&emsp;(From 10 to 400)&emsp;Default 100
* Noise&emsp;(From 0 to 100)&emsp;Default 0
* Pressure&emsp;(From 10 to 100)&emsp;Default 35
* Random seed&emsp;(ON/OFF)&emsp;Default OFF
* Background     :&emsp;Default [white]
  * white
  * black


Inputs: **1**&emsp;[in]&emsp;&emsp;&emsp;
Outputs: **1**&emsp;[out]  
&nbsp;
### ![Image077](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/077.jpg)&emsp;XSKETCH
-077-&emsp;&emsp;
*Sketch style Abstraction on RGB channels.*  
  
&emsp;__Parameters (5):__
* Edge Darkness&emsp;(From -100 to 100)&emsp;Default 0
* bkgrnd Darkness&emsp;(From -100 to 100)&emsp;Default 0
* BackGround&emsp;(ON/OFF)&emsp;Default OFF
* bkgrnd Angle&emsp;(From 0 to 100)&emsp;Default 0
* BackGround Density     :&emsp;Default [3-Sparse1]
  * 2-Normal
  * 3-Sparse1
  * 4-Sparse2
  * 1-Dense


Inputs: **3**&emsp;[R]&emsp;[G]&emsp;[B]&emsp;&emsp;&emsp;
Outputs: **3**&emsp;[R]&emsp;[G]&emsp;[B]  
&nbsp;
### ![Image191](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/191.jpg)&emsp;XSTRINGART
-191-&emsp;&emsp;
*'StringArt Effect'.*  
Petros Vrellis StringArt Effect   .  
  
&emsp;__Parameters (7):__
* Passes Density&emsp;(From 50 to 250)&emsp;Default 100
* N of Nails&emsp;(From 50 to 720)&emsp;Default 360
* Precision     :&emsp;Default [Medium]
  * Fast
  * Medium
  * Exact (Slow)
* Shape     :&emsp;Default [Circle]
  * Circle
  * Ellipse
  * Rectangle
  * (4)Square
  * 5 Side
  * 6 Side
  * 7 Side
  * 8 Side
  * 9 Side
  * 10 Side
  * 11 Side
  * 12 Side
  * X 2circles
  * X Grid
  * X Random
  * X Spiral
  * X Edges
* Contrast&emsp;(From 20 to 180)&emsp;Default 100
* String Thickness&emsp;(From 5 to 150)&emsp;Default 12
* Output TXT&emsp;(ON/OFF)&emsp;Default OFF


Inputs: **3**&emsp;[R]&emsp;[G]&emsp;[B]&emsp;&emsp;&emsp;
Outputs: **1**&emsp;[out]  
&nbsp;
### ![Image260](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/260.jpg)&emsp;XSTRINGARTEX
-260-&emsp;&emsp;
*WIP (Do Not use) 'Color StringArt Effect'.*  
Color Petros Vrellis StringArt Effect   .  
  
&emsp;__Parameters (7):__
* Passes Density&emsp;(From 50 to 150)&emsp;Default 120
* N of Nails&emsp;(From 180 to 540)&emsp;Default 360
* Precision     :&emsp;Default [Medium]
  * Fast
  * Medium
  * Exact (Slow)
* Shape     :&emsp;Default [Circle]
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
* Contrast&emsp;(From 20 to 180)&emsp;Default 100
* String Thickness&emsp;(From 10 to 150)&emsp;Default 12
* Output TXT&emsp;(ON/OFF)&emsp;Default OFF


Inputs: **3**&emsp;[R]&emsp;[G]&emsp;[B]&emsp;&emsp;&emsp;
Outputs: **3**&emsp;[1]&emsp;[2]&emsp;[3]  
&nbsp;
### ![Image101](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/101.jpg)&emsp;XSTROKES
-101-&emsp;&emsp;
*Experimental Art-Draw Strokes.*  
  
&emsp;__Parameters (5):__
* Density   &emsp;(From 20 to 1000)&emsp;Default 20
* 'Curvature'&emsp;(From 20 to 500)&emsp;Default 20
* Pressure (Alpha)&emsp;(From 10 to 100)&emsp;Default 10
* BackGround:&emsp;Default [White]
  * White
  * Black
* PenSize&emsp;(From 1 to 100)&emsp;Default 1


Inputs: **3**&emsp;[red]&emsp;[green]&emsp;[blue]&emsp;&emsp;&emsp;
Outputs: **3**&emsp;[red]&emsp;[green]&emsp;[blue]  
&nbsp;
### ![Image284](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/284.jpg)&emsp;XTRIANG
-284-&emsp;&emsp;
*TESTING.*  
TESTING.  
  
&emsp;__Parameters (5):__
* Output :&emsp;Default [SIMPLIFIED]
  * FULL
  * SIMPLIFIED
  * JUST CANNY
* Blur &emsp;(From 0 to 1000)&emsp;Default 450
* LOW Threshold&emsp;(From 0 to 1000)&emsp;Default 50
* high Threshold&emsp;(From 0 to 1000)&emsp;Default 100
* Polygon Simplify&emsp;(From 5 to 100)&emsp;Default 20


Inputs: **3**&emsp;[R]&emsp;[G]&emsp;[B]&emsp;&emsp;&emsp;
Outputs: **3**&emsp;[R]&emsp;[G]&emsp;[B]  
&nbsp;
### ![Image212](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/212.jpg)&emsp;ZDEFORM
-212-&emsp;&emsp;
*Experimental deformation.*  
  
&emsp;__Parameters (3):__
* pre-Blur&emsp;(From 2 to 200)&emsp;Default 33
* Steps&emsp;(From 1 to 50)&emsp;Default 20
* mode      :&emsp;Default [+S-C]
  * +S-C
  * -S+C


Inputs: **3**&emsp;[R]&emsp;[G]&emsp;[B]&emsp;&emsp;&emsp;
Outputs: **3**&emsp;[R]&emsp;[G]&emsp;[B]  
&nbsp;
### ![Image215](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/215.jpg)&emsp;ZMOTION
-215-&emsp;&emsp;
*Experimental Motion.*  
  
&emsp;__Parameters (5):__
* Density  &emsp;(From 4 to 32)&emsp;Default 16
* FlowSmooth  &emsp;(From 10 to 60)&emsp;Default 20
* Max Life  &emsp;(From 40 to 160)&emsp;Default 80
* Spread  &emsp;(From 0 to 20)&emsp;Default 10
* &emsp;(ON/OFF)&emsp;Default OFF


Inputs: **3**&emsp;[R]&emsp;[G]&emsp;[B]&emsp;&emsp;&emsp;
Outputs: **3**&emsp;[R]&emsp;[G]&emsp;[B]  
***
# HISTOGRAM
&nbsp;
### ![Image015](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/015.jpg)&emsp;HISTOEQU
-015-&emsp;&emsp;
*HISTOGRAM Equalization. (CLHE - Contrast Limited Histogram Equalization).*  
Perform a Contrast Limited Histogram Equalization. Parameter Extremes Cut means how much (in 1/1000) of histogram low and high values to ignore.  
  
&emsp;__Parameters (2):__
* Max Slope&emsp;(From 0 to 100)&emsp;Default 25
* Extremes Cut&emsp;(From 0 to 200)&emsp;Default 5


Inputs: **1**&emsp;[Input]&emsp;&emsp;&emsp;
Outputs: **1**&emsp;[Output]  
&nbsp;
### ![Image064](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/064.jpg)&emsp;HISTOMATCH
-064-&emsp;&emsp;
*Histogram Matching - Change Input1 to match Input2 Histogram.*  
http://paulbourke.net/texture_colour/equalisation/.  
  


Inputs: **2**&emsp;[Reference]&emsp;[Target (Histogram)]&emsp;&emsp;&emsp;
Outputs: **1**&emsp;[out]  
&nbsp;
### ![Image045](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/045.jpg)&emsp;LOCALHE
-045-&emsp;&emsp;
*Local Histogram Equalization   (CLAHE - Contrast Limited Adaptive Histogram Equalization).*  
Perform Contrast Limited Histogram Equalization using only Pixels neigboorhood.  
  
&emsp;__Parameters (6):__
* Radius  &emsp;(Integer)&emsp;Default 1
* Step (<=R)&emsp;(Integer)&emsp;Default 1
* Max Slope&emsp;(From 0 to 200)&emsp;Default 10
* Blend %&emsp;(From 0 to 100)&emsp;Default 10
* Circle Shaped&emsp;(ON/OFF)&emsp;Default OFF
* Extremes Cut&emsp;(From 0 to 200)&emsp;Default 5


Inputs: **1**&emsp;[In]&emsp;&emsp;&emsp;
Outputs: **1**&emsp;[Out]  
&nbsp;
### ![Image184](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/184.jpg)&emsp;LOCALHE3
-184-&emsp;&emsp;
*3 channels Local Histogram Equalization   (CLAHE - Contrast Limited Adaptive Histogram Equalization).*  
Perform Contrast Limited Histogram Equalization using only Pixels neigboorhood.  
  
&emsp;__Parameters (6):__
* Radius  &emsp;(Integer)&emsp;Default 1
* Step (<=R)&emsp;(Integer)&emsp;Default 1
* Max Slope&emsp;(From 0 to 200)&emsp;Default 10
* Blend %&emsp;(From 0 to 100)&emsp;Default 10
* Circle Shaped&emsp;(ON/OFF)&emsp;Default OFF
* Extremes Cut&emsp;(From 0 to 200)&emsp;Default 5


Inputs: **3**&emsp;[R]&emsp;[G]&emsp;[B]&emsp;&emsp;&emsp;
Outputs: **3**&emsp;[R]&emsp;[G]&emsp;[B]  
&nbsp;
### ![Image129](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/129.jpg)&emsp;LOCALHEII
-129-&emsp;&emsp;
*Local Histogram Equalization[2]   (CLAHE - Contrast Limited Adaptive Histogram Equalization) for each pixel.*  
Perform Contrast Limited Histogram Equalization using only Pixels neigboorhood window for each pixel.  
  
&emsp;__Parameters (3):__
* Radius  &emsp;(Integer)&emsp;Default 1
* Clip Level&emsp;(From 100 to 3000)&emsp;Default 1
* Blend %&emsp;(From 0 to 100)&emsp;Default 0


Inputs: **1**&emsp;[In]&emsp;&emsp;&emsp;
Outputs: **1**&emsp;[Out]  
&nbsp;
### ![Image185](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/185.jpg)&emsp;STRETCH
-185-&emsp;&emsp;
*Histogram Contrast Stretch.*  
  
&emsp;__Parameters (1):__
* Extremes Cut&emsp;(From 0 to 200)&emsp;Default 5


Inputs: **1**&emsp;[Inp ]&emsp;&emsp;&emsp;
Outputs: **1**&emsp;[Out ]  
&nbsp;
### ![Image186](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/186.jpg)&emsp;STRETCH3
-186-&emsp;&emsp;
*Histogram Contrast Stretch (3 channels).*  
  
&emsp;__Parameters (1):__
* Extremes Cut&emsp;(From 0 to 200)&emsp;Default 5


Inputs: **3**&emsp;[Inp1 ]&emsp;[Inp2 ]&emsp;[Inp3 ]&emsp;&emsp;&emsp;
Outputs: **3**&emsp;[Out1 ]&emsp;[Out2 ]&emsp;[Out3 ]  
***
# CONTRAST
&nbsp;
### ![Image133](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/133.jpg)&emsp;ACE
-133-&emsp;&emsp;
*Adaptive Contrast Enhancement.*  
Adaptive Contrast Enhancement (Advanced Version of LCN: Local Contrast Normalization)   .  
  
&emsp;__Parameters (5):__
* Window Radius&emsp;(Integer)&emsp;Default 10
* MIN Gain %&emsp;(From 0 to 200)&emsp;Default 100
* MAX Gain %&emsp;(From 100 to 1000)&emsp;Default 250
* Local Gain&emsp;(From 0 to 500)&emsp;Default 100
* Source%&emsp;(From 0 to 100)&emsp;Default 100


Inputs: **1**&emsp;[In]&emsp;&emsp;&emsp;
Outputs: **1**&emsp;[Out]  
&nbsp;
### ![Image021](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/021.jpg)&emsp;ADVLC
-021-&emsp;&emsp;
*Advanced Local Contrast (Still developing.. ).*  
  
&emsp;__Parameters (3):__
* Radius&emsp;(Integer)&emsp;Default 2
* Amount&emsp;(From 1 to 800)&emsp;Default 150
* Limit&emsp;(From 10 to 50)&emsp;Default 10


Inputs: **1**&emsp;[Input]&emsp;&emsp;&emsp;
Outputs: **1**&emsp;[Output]  
&nbsp;
### ![Image081](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/081.jpg)&emsp;BCS
-081-&emsp;&emsp;
*Brightness Contrast Saturation  (RGB).*  
  
&emsp;__Parameters (3):__
* Brightness&emsp;(From -100 to 100)&emsp;Default 0
* Contrast&emsp;(From -100 to 100)&emsp;Default 0
* Saturation&emsp;(From -100 to 200)&emsp;Default 0


Inputs: **3**&emsp;[R]&emsp;[G]&emsp;[B]&emsp;&emsp;&emsp;
Outputs: **3**&emsp;[R]&emsp;[G]&emsp;[B]  
&nbsp;
### ![Image206](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/206.jpg)&emsp;COLORCONTRAST
-206-&emsp;&emsp;
*Color Contrast:   Make Lighter choosen hue and darker complementary hue (inspired by Luminar).*  
  
&emsp;__Parameters (4):__
* Amount &emsp;(From 0 to 1000)&emsp;Default 500
* Hue &emsp;(From 0 to 1000)&emsp;Default 0
* Brightness &emsp;(From -1000 to 1000)&emsp;Default 0
* Contrast &emsp;(From -1000 to 1000)&emsp;Default 0


Inputs: **3**&emsp;[R ]&emsp;[G ]&emsp;[B ]&emsp;&emsp;&emsp;
Outputs: **3**&emsp;[R ]&emsp;[G ]&emsp;[B ]  
&nbsp;
### ![Image098](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/098.jpg)&emsp;FAKEHDR2
-098-&emsp;&emsp;
*Fake HDR: Adaptive Tone Mapping Algorithm.      Make a low dynamic range(LDR) image looks high dynamic range(HDR).*  
Quite Fast Algorithm. Effect Similar to 'ToneMap' module.  
  
&emsp;__Parameters (3):__
* Coarseness&emsp;(From 5 to 100)&emsp;Default 40
* Strength&emsp;(From 100 to 1000)&emsp;Default 100
* What to Enhance&emsp;(From 0 to 100)&emsp;Default 50


Inputs: **1**&emsp;[In]&emsp;&emsp;&emsp;
Outputs: **1**&emsp;[Out]  
&nbsp;
### ![Image099](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/099.jpg)&emsp;LCN
-099-&emsp;&emsp;
*(Local) Contrast Normalization  - Set Radius to 0 to do a Global Contrast Normalization.*  
  
&emsp;__Parameters (4):__
* Radius&emsp;(From 0 to 100)&emsp;Default 1
* 'Source' vs Half&emsp;(From 0 to 100)&emsp;Default 1
* Norm Strength&emsp;(From 25 to 300)&emsp;Default 100
* SQR: Attenuate low constrast regions
Linear: Standard, enphasize low constrast regions         :&emsp;Default [Linear]
  * Square Root
  * Linear


Inputs: **1**&emsp;[in]&emsp;&emsp;&emsp;
Outputs: **1**&emsp;[out]  
&nbsp;
### ![Image012](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/012.jpg)&emsp;LCONTRAST
-012-&emsp;&emsp;
*Set Radius.*  
Deprecated : Use VRLC instead. .  
  
&emsp;__Parameters (1):__
* Radius&emsp;(Integer)&emsp;Default 5


Inputs: **1**&emsp;[Input]&emsp;&emsp;&emsp;
Outputs: **1**&emsp;[Output]  
&nbsp;
### ![Image268](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/268.jpg)&emsp;NEWNODETEST
-268-&emsp;&emsp;
*NEW Sobel 2026.*  
  
&emsp;__Parameters (2):__
* Radius&emsp;(Integer)&emsp;Default 5
* Smooth iter&emsp;(From 0 to 100)&emsp;Default 0


Inputs: **1**&emsp;[In]&emsp;&emsp;&emsp;
Outputs: **1**&emsp;[Out]  
&nbsp;
### ![Image280](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/280.jpg)&emsp;NEWNODETEST2
-280-&emsp;&emsp;
*Testing... Do no use  WIP.*  
  
&emsp;__Parameters (2):__
* Strength&emsp;(From 25 to 200)&emsp;Default 65
* Iterations&emsp;(From 4 to 8)&emsp;Default 4


Inputs: **1**&emsp;[In]&emsp;&emsp;&emsp;
Outputs: **1**&emsp;[Out]  
&nbsp;
### ![Image114](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/114.jpg)&emsp;VRACE
-114-&emsp;&emsp;
*Variable Radius Adaptive Contrast Enhancement.*  
Variable Radius Adaptive Contrast Enhancement (Very similar to VRLCN: Variable Radius Local Contrast Normalization)   .  
  
&emsp;__Parameters (6):__
* Max Radius&emsp;(From 1 to 100)&emsp;Default 20
* MIN Gain %&emsp;(From 0 to 200)&emsp;Default 100
* MAX Gain %&emsp;(From 100 to 1000)&emsp;Default 250
* Local Gain&emsp;(From 0 to 500)&emsp;Default 200
* Source%&emsp;(From 0 to 100)&emsp;Default 50
* Radius Sensitivity&emsp;(From -100 to 100)&emsp;Default 0


Inputs: **1**&emsp;[In]&emsp;&emsp;&emsp;
Outputs: **1**&emsp;[Out]  
&nbsp;
### ![Image032](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/032.jpg)&emsp;VRCLAHE
-032-&emsp;&emsp;
*Variable Radius CLAHE (a sort of Fake HDR) - Very slow, since for each pixel is done a Contrast Limited Histogram Equalization using its pixel neighbour window.*  
This perform for each pixel a Contrast Limited Histogram Equalization using its pixel neighbour window.  The pixel Radius to use is choosen automatically  .  
  
&emsp;__Parameters (2):__
* Max Contrast&emsp;(From 20 to 100)&emsp;Default 20
* Max Radius&emsp;(From 20 to 80)&emsp;Default 20


Inputs: **1**&emsp;[In]&emsp;&emsp;&emsp;
Outputs: **1**&emsp;[Out]  
&nbsp;
### ![Image022](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/022.jpg)&emsp;VRLC
-022-&emsp;&emsp;
*Variable Radius Local Contrast.*  
Very Good Local Contrast. Can be used for a sorf of FakeHDR.  
  
&emsp;__Parameters (7):__
* Max Radius&emsp;(Integer)&emsp;Default 80
* Stength&emsp;(From 1 to 400)&emsp;Default 100
* Hi-Low Boost&emsp;(From 0 to 100)&emsp;Default 0
* Coarseness&emsp;(From 18 to 100)&emsp;Default 60
* 0.5 Based&emsp;(From 0 to 100)&emsp;Default 0
* % R Increment&emsp;(From 101 to 130)&emsp;Default 120
* Kernel     :&emsp;Default [Flat (Faster)]
  * Flat (Faster)
  * Gaussian


Inputs: **1**&emsp;[In]&emsp;&emsp;&emsp;
Outputs: **1**&emsp;[Out]  
&nbsp;
### ![Image266](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/266.jpg)&emsp;VRLC3
-266-&emsp;&emsp;
*Variable Radius Local Contrast (3 Channels).*  
Very Good Local Contrast. Can be used for a sorf of FakeHDR.  
  
&emsp;__Parameters (7):__
* Max Radius&emsp;(Integer)&emsp;Default 80
* Stength&emsp;(From 1 to 400)&emsp;Default 100
* Hi-Low Boost&emsp;(From 0 to 100)&emsp;Default 0
* Coarseness&emsp;(From 18 to 100)&emsp;Default 60
* 0.5 Based&emsp;(From 0 to 100)&emsp;Default 0
* % R Increment&emsp;(From 101 to 130)&emsp;Default 120
* Kernel     :&emsp;Default [Flat (Faster)]
  * Flat (Faster)
  * Gaussian


Inputs: **3**&emsp;[R]&emsp;[G]&emsp;[B]&emsp;&emsp;&emsp;
Outputs: **3**&emsp;[R]&emsp;[G]&emsp;[B]  
&nbsp;
### ![Image093](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/093.jpg)&emsp;VRLCN
-093-&emsp;&emsp;
*Variable Radius Local Contrast Normalization (WIP).*  
  
&emsp;__Parameters (5):__
* Max Radius&emsp;(From 1 to 100)&emsp;Default 1
* 'Source' vs Half&emsp;(From 0 to 100)&emsp;Default 1
* Norm Strength&emsp;(From 50 to 300)&emsp;Default 100
* SQR: Attenuate low constrast regions
Linear: Standard, enphasize low constrast regions         :&emsp;Default [Linear]
  * Square Root
  * Linear
* Radius Sensitivity&emsp;(From -100 to 100)&emsp;Default 0


Inputs: **1**&emsp;[in]&emsp;&emsp;&emsp;
Outputs: **1**&emsp;[out]  
***
# MAPPING
&nbsp;
### ![Image287](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/287.jpg)&emsp;BACKLIGHTREPAIR
-287-&emsp;&emsp;
*Corrects extremely low or non-uniform lighting.*  
Adaptive and integrated neighborhood-dependent approach for nonlinear enhancement of color images   .  
  
&emsp;__Parameters (2):__
* Low Level&emsp;(From 0 to 256)&emsp;Default 20
* High Level&emsp;(From 0 to 256)&emsp;Default 75


Inputs: **3**&emsp;[R]&emsp;[G]&emsp;[B]&emsp;&emsp;&emsp;
Outputs: **3**&emsp;[R]&emsp;[G]&emsp;[B]  
&nbsp;
### ![Image183](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/183.jpg)&emsp;CUBICBEZIER
-183-&emsp;&emsp;
*CubicBezier through 2 given points.*  
  
&emsp;__Parameters (4):__
* X1 / 100&emsp;(Integer)&emsp;Default 25
* Y1 / 100&emsp;(Integer)&emsp;Default 50
* X2 / 100&emsp;(Integer)&emsp;Default 75
* Y2 / 100&emsp;(Integer)&emsp;Default 50


Inputs: **1**&emsp;[Inp ]&emsp;&emsp;&emsp;
Outputs: **1**&emsp;[Out ]  
&nbsp;
### ![Image062](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/062.jpg)&emsp;CURVE
-062-&emsp;&emsp;
*Simple 5Points Spline Curve transformation (X at every 1/4).*  
Map input according to a 5Points Spline Curve. The points X are fixed: 0, 0.25, 0.5, 0.75, 1. For each of them set the corrisponding output (Y).  
  
&emsp;__Parameters (5):__
* 000&emsp;(From 0 to 100)&emsp;Default 0
* 025&emsp;(From 0 to 100)&emsp;Default 25
* 050&emsp;(From 0 to 100)&emsp;Default 50
* 075&emsp;(From 0 to 100)&emsp;Default 75
* 100&emsp;(From 0 to 100)&emsp;Default 100


Inputs: **1**&emsp;[In]&emsp;&emsp;&emsp;
Outputs: **1**&emsp;[Out]  
&nbsp;
### ![Image144](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/144.jpg)&emsp;CURVE9
-144-&emsp;&emsp;
*Simple 9Points Spline Curve transformation (X at every 1/8).*  
Map input according to a 9Points Spline Curve. The points X are fixed: 0, 0.125, 0.25, 0.375, 0.5, 0.625, 0.75, 0.875, 1. For each of them set the corrisponding output (Y).  
  
&emsp;__Parameters (9):__
* 0/8 (000)&emsp;(From 0 to 1000)&emsp;Default 0
* 1/8 (125)&emsp;(From 0 to 1000)&emsp;Default 125
* 2/8 (250)&emsp;(From 0 to 1000)&emsp;Default 250
* 3/8 (375)&emsp;(From 0 to 1000)&emsp;Default 375
* 4/8 (500)&emsp;(From 0 to 1000)&emsp;Default 500
* 5/8 (625)&emsp;(From 0 to 1000)&emsp;Default 625
* 6/8 (750)&emsp;(From 0 to 1000)&emsp;Default 750
* 7/8 (875)&emsp;(From 0 to 1000)&emsp;Default 875
* 8/8 (1000)&emsp;(From 0 to 1000)&emsp;Default 1000


Inputs: **1**&emsp;[In]&emsp;&emsp;&emsp;
Outputs: **1**&emsp;[Out]  
&nbsp;
### ![Image088](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/088.jpg)&emsp;GAMMA
-088-&emsp;&emsp;
*Forward / Inverse Gamma Correction.*  
  
&emsp;__Parameters (1):__
* Correction     :&emsp;Default [Inverse]
  * Forward
  * Inverse


Inputs: **1**&emsp;[Input]&emsp;&emsp;&emsp;
Outputs: **1**&emsp;[Output]  
&nbsp;
### ![Image089](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/089.jpg)&emsp;GAMMA3
-089-&emsp;&emsp;
*RGB Forward / Inverse Gamma Correction.*  
  
&emsp;__Parameters (1):__
* Correction     :&emsp;Default [Inverse]
  * Forward
  * Inverse


Inputs: **3**&emsp;[inR]&emsp;[inG]&emsp;[inB]&emsp;&emsp;&emsp;
Outputs: **3**&emsp;[outR]&emsp;[outG]&emsp;[outB]  
&nbsp;
### ![Image158](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/158.jpg)&emsp;HEATMAP
-158-&emsp;&emsp;
*Garyscale to HeatMap.*  
  


Inputs: **1**&emsp;[Gray]&emsp;&emsp;&emsp;
Outputs: **3**&emsp;[R]&emsp;[G]&emsp;[B]  
&nbsp;
### ![Image136](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/136.jpg)&emsp;LOCALMAP
-136-&emsp;&emsp;
*Local Map range using Input Min and Max range values mapped to New Min and New Max Values.   [0 - 100] = NORMALIZE     (Output not Clamped).*  
Useful to 'Stretch': NewMin=0 NewMax=100, to raw Contrast: NewMin=-20 NewMax=120, to Invert: NewMin=100 NewMax=0  or other things... .  
  
&emsp;__Parameters (5):__
* Window Radius&emsp;(Integer)&emsp;Default 5
* New MIN&emsp;(From -100 to 200)&emsp;Default 0
* New MAX&emsp;(From -100 to 200)&emsp;Default 100
* Max Contrast&emsp;(From 10 to 500)&emsp;Default 20
* Source Presence&emsp;(From 0 to 100)&emsp;Default 0


Inputs: **1**&emsp;[In]&emsp;&emsp;&emsp;
Outputs: **1**&emsp;[Out]  
&nbsp;
### ![Image167](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/167.jpg)&emsp;LOCALNORM
-167-&emsp;&emsp;
*Change Local mean and variance to defined values.*  
  
&emsp;__Parameters (6):__
* Radius &emsp;(Integer)&emsp;Default 20
* New mean &emsp;(From -1 to 1000)&emsp;Default 500
* New Variance &emsp;(From 1 to 1000)&emsp;Default 100
* Limit &emsp;(From 0 to 500)&emsp;Default 18
* Source &emsp;(From 0 to 100)&emsp;Default 0
* Quality    :&emsp;Default [medium]
  * medium
  * high
  * higher
  * low


Inputs: **1**&emsp;[in]&emsp;&emsp;&emsp;
Outputs: **1**&emsp;[out]  
&nbsp;
### ![Image135](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/135.jpg)&emsp;MAP
-135-&emsp;&emsp;
*Map range using Input Min-Max range values mapped to New Min and New Max Values.   [0 - 100] = NORMALIZE   (Output not Clamped).*  
Useful to 'Stretch': NewMin=0 NewMax=100, to raw Contrast: NewMin=-20 NewMax=120, to Invert: NewMin=100 NewMax=0  or other things... .  
  
&emsp;__Parameters (2):__
* New MIN&emsp;(From -100 to 200)&emsp;Default 0
* New MAX&emsp;(From -100 to 200)&emsp;Default 100


Inputs: **1**&emsp;[In]&emsp;&emsp;&emsp;
Outputs: **1**&emsp;[Out]  
&nbsp;
### ![Image139](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/139.jpg)&emsp;MAP3
-139-&emsp;&emsp;
*Map range using Input Min and Max range values mapped to New Min and New Max Values.    [0 - 100] = NORMALIZE    (Output not Clamped).*  
Useful to 'Stretch': NewMin=0 NewMax=100, to raw Contrast: NewMin=-20 NewMax=120, to Invert: NewMin=100 NewMax=0  or other things... .  
  
&emsp;__Parameters (3):__
* New MIN&emsp;(From -100 to 200)&emsp;Default 0
* New MAX&emsp;(From -100 to 200)&emsp;Default 100
* Global MinMax &emsp;(ON/OFF)&emsp;Default ON


Inputs: **3**&emsp;[R]&emsp;[G]&emsp;[B]&emsp;&emsp;&emsp;
Outputs: **3**&emsp;[R]&emsp;[G]&emsp;[B]  
&nbsp;
### ![Image165](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/165.jpg)&emsp;NORMALIZE
-165-&emsp;&emsp;
*Image Normalization: Change global mean and variance to defined values.*  
  
&emsp;__Parameters (4):__
* New mean &emsp;(From -1 to 1000)&emsp;Default 500
* New Variance &emsp;(From -1 to 1000)&emsp;Default 100
* Do Not Clamp &emsp;(ON/OFF)&emsp;Default OFF
* Prop. Variance &emsp;(ON/OFF)&emsp;Default OFF


Inputs: **1**&emsp;[in]&emsp;&emsp;&emsp;
Outputs: **1**&emsp;[out]  
&nbsp;
### ![Image166](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/166.jpg)&emsp;NORMALIZE3
-166-&emsp;&emsp;
*Image Normalization: Change 3Channels global mean and variance to defined values.*  
  
&emsp;__Parameters (4):__
* New mean &emsp;(From -1 to 1000)&emsp;Default 500
* New Variance &emsp;(From -1 to 1000)&emsp;Default 100
* Do Not Clamp &emsp;(ON/OFF)&emsp;Default OFF
* Prop. Variance &emsp;(ON/OFF)&emsp;Default OFF


Inputs: **3**&emsp;[in1]&emsp;[in2]&emsp;[in3]&emsp;&emsp;&emsp;
Outputs: **3**&emsp;[out1]&emsp;[out2]&emsp;[out3]  
&nbsp;
### ![Image250](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/250.jpg)&emsp;NRMLZDVEC
-250-&emsp;&emsp;
*'Vector' Normalization.*  
Make input vector to have a length of 1 (with same direction).  .  
  
&emsp;__Parameters (2):__
* Origin :&emsp;Default [Origin 0 0 0]
  * Origin 0 0 0
  * Origin 0.5 0.5 0.5
* Low values Desatur.&emsp;(From 0 to 100)&emsp;Default 5


Inputs: **3**&emsp;[R]&emsp;[G]&emsp;[B]&emsp;&emsp;&emsp;
Outputs: **3**&emsp;[R]&emsp;[G]&emsp;[B]  


As said this take the 3 inputs value and normalize them like a 3D Vector.
So each pixel 'vector' will be of length equal to 1.  

![](https://latex.codecogs.com/png.latex?\large%20length={\sqrt{r^2+g^2+b^2}} )  
![](https://latex.codecogs.com/png.latex?\large%20r'=\frac{r}{length}=\frac{r}{\sqrt{r^2+g^2+b^2}}  ) 

This is very similar to the [CHROMA](#CHROMA) module.


  
&nbsp;
### ![Image263](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/263.jpg)&emsp;SMH
-263-&emsp;&emsp;
*Shadows Midtones and Highlights single channel.*  
Single channel Shadows Midtones and Highlights Tweak.  
  
&emsp;__Parameters (3):__
* Shadows &emsp;(From -100 to 100)&emsp;Default 0
* Midtones &emsp;(From -100 to 100)&emsp;Default 0
* Highlights&emsp;(From -100 to 100)&emsp;Default 0


Inputs: **1**&emsp;[In]&emsp;&emsp;&emsp;
Outputs: **1**&emsp;[Out]  
&nbsp;
### ![Image264](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/264.jpg)&emsp;SMH3
-264-&emsp;&emsp;
*Shadows Midtones and Highlights RGB.*  
Shadows Midtones and Highlights Tweak.  
  
&emsp;__Parameters (4):__
* Shadows &emsp;(From -100 to 100)&emsp;Default 0
* Midtones &emsp;(From -100 to 100)&emsp;Default 0
* Highlights&emsp;(From -100 to 100)&emsp;Default 0
* Lum. Preserve&emsp;(ON/OFF)&emsp;Default OFF


Inputs: **3**&emsp;[R]&emsp;[G]&emsp;[B]&emsp;&emsp;&emsp;
Outputs: **3**&emsp;[R]&emsp;[G]&emsp;[B]  
&nbsp;
### ![Image188](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/188.jpg)&emsp;TONEMAP
-188-&emsp;&emsp;
*Tone Mapping Single channel (Use ToneMap3 for all RGB channels).*  
LDR Tonemapping. This reduces the global contrast and increases the local contrast    .  
  
&emsp;__Parameters (4):__
* Blur&emsp;(From 1 to 100)&emsp;Default 20
* Weight&emsp;(From 1 to 100)&emsp;Default 30
* Blur Mode     :&emsp;Default [NoHalo(FastEPS)]
  * Standard
  * Threshold(0.5)
  * NoHalo(FastEPS)
* pre stretch&emsp;(ON/OFF)&emsp;Default OFF


Inputs: **1**&emsp;[Inp]&emsp;&emsp;&emsp;
Outputs: **1**&emsp;[Out]  
&nbsp;
### ![Image187](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/187.jpg)&emsp;TONEMAP3
-187-&emsp;&emsp;
*Tone Mapping (3 channels).*  
LDR Tonemapping. This reduces the global contrast and increases the local contrast    .  
  
&emsp;__Parameters (5):__
* Blur&emsp;(From 1 to 100)&emsp;Default 20
* Weight&emsp;(From 1 to 100)&emsp;Default 30
* Blur Mode     :&emsp;Default [NoHalo(FastEPS)]
  * Standard
  * Threshold(0.5)
  * NoHalo(FastEPS)
* Desaturation&emsp;(From 0 to 100)&emsp;Default 0
* pre stretch&emsp;(ON/OFF)&emsp;Default OFF


Inputs: **3**&emsp;[R]&emsp;[G]&emsp;[B]&emsp;&emsp;&emsp;
Outputs: **3**&emsp;[R]&emsp;[G]&emsp;[B]  
&nbsp;
### ![Image246](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/246.jpg)&emsp;WHITEBAL
-246-&emsp;&emsp;
*WhiteBalance using Gray-World assumption.*  
The Gray World Assumption is a white balance method that assumes that your scene, on average, is a neutral gray. 
So it Moves a and b of CieLab colorspace so that their averages stay at middle values (Gray).  
  


Inputs: **3**&emsp;[R]&emsp;[G]&emsp;[B]&emsp;&emsp;&emsp;
Outputs: **3**&emsp;[R]&emsp;[G]&emsp;[B]  
***
# MATH
&nbsp;
### ![Image219](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/219.jpg)&emsp;ABS
-219-&emsp;&emsp;
*Absoulte Values.*  
  


Inputs: **1**&emsp;[In]&emsp;&emsp;&emsp;
Outputs: **1**&emsp;[Out]  
&nbsp;
### ![Image233](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/233.jpg)&emsp;ABS3
-233-&emsp;&emsp;
*Absoulte Values (3 channels).*  
  


Inputs: **3**&emsp;[1]&emsp;[2]&emsp;[3]&emsp;&emsp;&emsp;
Outputs: **3**&emsp;[1]&emsp;[2]&emsp;[3]  
&nbsp;
### ![Image085](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/085.jpg)&emsp;ADD
-085-&emsp;&emsp;
*Add a constant Value to Input.*  
  
&emsp;__Parameters (2):__
* value&emsp;(From -100 to 100)&emsp;Default 0
* Do Clamp 0-1&emsp;(ON/OFF)&emsp;Default OFF


Inputs: **1**&emsp;[Input]&emsp;&emsp;&emsp;
Outputs: **1**&emsp;[Output]  
&nbsp;
### ![Image029](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/029.jpg)&emsp;ADD3
-029-&emsp;&emsp;
*Add/Sub RGB Values  (it can be used even with other channels types).*  
An easy way to tweak RGB(or 3 channels) by specifing values to add/subtract.  
  
&emsp;__Parameters (4):__
* RED / Ch1&emsp;(From -100 to 100)&emsp;Default 0
* GREEN / Ch2&emsp;(From -100 to 100)&emsp;Default 0
* BLUE / Ch3&emsp;(From -100 to 100)&emsp;Default 0
* Do Clamp 0-1&emsp;(ON/OFF)&emsp;Default OFF


Inputs: **3**&emsp;[red ]&emsp;[green ]&emsp;[blue ]&emsp;&emsp;&emsp;
Outputs: **3**&emsp;[R ]&emsp;[G ]&emsp;[B ]  
&nbsp;
### ![Image214](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/214.jpg)&emsp;CLAMP
-214-&emsp;&emsp;
*Clamp between 2 values.*  
  
&emsp;__Parameters (3):__
* value FROM      &emsp;(Integer)&emsp;Default 0
* value TO      &emsp;(Integer)&emsp;Default 1000
* Outside &emsp;(From -1 to 1000)&emsp;Default -1


Inputs: **1**&emsp;[In]&emsp;&emsp;&emsp;
Outputs: **1**&emsp;[Out]  
&nbsp;
### ![Image052](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/052.jpg)&emsp;CLAMP01
-052-&emsp;&emsp;
*Clamp channel values between 0 and 1 - The Outputs of some modules can be outside of 0-1 range.*  
  


Inputs: **1**&emsp;[In]&emsp;&emsp;&emsp;
Outputs: **1**&emsp;[Out]  
&nbsp;
### ![Image220](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/220.jpg)&emsp;CLAMP3
-220-&emsp;&emsp;
*Clamp between 2 values (3 Channels).*  
  
&emsp;__Parameters (3):__
* value FROM      &emsp;(Integer)&emsp;Default 0
* value TO      &emsp;(Integer)&emsp;Default 1000
* Outside &emsp;(From -1 to 1000)&emsp;Default -1


Inputs: **3**&emsp;[I1]&emsp;[I2]&emsp;[I3]&emsp;&emsp;&emsp;
Outputs: **3**&emsp;[O1]&emsp;[O2]&emsp;[O3]  
&nbsp;
### ![Image168](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/168.jpg)&emsp;COLORMATRIX
-168-&emsp;&emsp;
*Color Matrix.*  
  
&emsp;__Parameters (10):__
* Red > Red &emsp;(From 0 to 1000)&emsp;Default 1000
* Red > Green &emsp;(From 0 to 1000)&emsp;Default 0
* Red > Blu &emsp;(From 0 to 1000)&emsp;Default 0
* Green > Red &emsp;(From 0 to 1000)&emsp;Default 0
* Green > Green &emsp;(From 0 to 1000)&emsp;Default 1000
* Green > Blu &emsp;(From 0 to 1000)&emsp;Default 0
* Blu > Red &emsp;(From 0 to 1000)&emsp;Default 0
* Blu > Green &emsp;(From 0 to 1000)&emsp;Default 0
* Blu > Blu &emsp;(From 0 to 1000)&emsp;Default 1000
* Normalize :&emsp;Default [None]
  * None
  * Input
  * Output
  * Both


Inputs: **3**&emsp;[in1]&emsp;[in2]&emsp;[in3]&emsp;&emsp;&emsp;
Outputs: **3**&emsp;[out1]&emsp;[out2]&emsp;[out3]  
&nbsp;
### ![Image224](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/224.jpg)&emsp;DCT
-224-&emsp;&emsp;
*Pure Discrete Cosine Transform.*  
  


Inputs: **1**&emsp;[In]&emsp;&emsp;&emsp;
Outputs: **1**&emsp;[Out]  
&nbsp;
### ![Image046](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/046.jpg)&emsp;EXP-LOG
-046-&emsp;&emsp;
*Perform Exp() or Log() function. More precisely: EXP=(Exp(X)-1)/(Exp(1)-1), LOG=Log(X*(Exp(1)-1)+1).*  
  
&emsp;__Parameters (1):__
* Exp or Log   :&emsp;Default [Exp]
  * Exp
  * Log


Inputs: **1**&emsp;[X]&emsp;&emsp;&emsp;
Outputs: **1**&emsp;[Y]  
&nbsp;
### ![Image254](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/254.jpg)&emsp;FALLOFF
-254-&emsp;&emsp;
*Similar to Power but with a nicer curve.  Can have S shape like PowerEX and Gain. (to be used as Contrast).*  
Falloff  y= x / ( (2^-k-1) * (1-x) + 1 ) .  
  
&emsp;__Parameters (5):__
* Power&emsp;(From -500 to 500)&emsp;Default 0
* ' S '  Shaped&emsp;(ON/OFF)&emsp;Default OFF
* pass through&emsp;(From 1 to 99)&emsp;Default 50
* Through Mean&emsp;(ON/OFF)&emsp;Default OFF
* 0-1 Input Clamp&emsp;(ON/OFF)&emsp;Default OFF


Inputs: **1**&emsp;[in]&emsp;&emsp;&emsp;
Outputs: **1**&emsp;[out]  


![](https://latex.codecogs.com/png.latex?\large%20y=\frac{x}{(2^{-k}-1)*(1-x)+1} ) 

[Graph](https://www.desmos.com/calculator/uwf8p3fght)  
&nbsp;
### ![Image255](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/255.jpg)&emsp;FALLOFF3
-255-&emsp;&emsp;
*Similar to Power but with a nicer curve.  Can have S shape like PowerEX and Gain. (to be used as Contrast).*  
Falloff  y= x / ( (2^-k-1) * (1-x) + 1 ) .  
  
&emsp;__Parameters (5):__
* Power&emsp;(From -500 to 500)&emsp;Default 0
* ' S '  Shaped&emsp;(ON/OFF)&emsp;Default OFF
* pass through&emsp;(From 1 to 99)&emsp;Default 50
* Through Mean&emsp;(ON/OFF)&emsp;Default OFF
* 0-1 Input Clamp&emsp;(ON/OFF)&emsp;Default OFF


Inputs: **3**&emsp;[R]&emsp;[G]&emsp;[B]&emsp;&emsp;&emsp;
Outputs: **3**&emsp;[R]&emsp;[G]&emsp;[B]  
&nbsp;
### ![Image076](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/076.jpg)&emsp;FORMULA
-076-&emsp;&emsp;
*Formula - Custom Formula ...*  
  
&emsp;__Parameters (1):__
* Formula&emsp;Default 0


Inputs: **1**&emsp;[X]&emsp;&emsp;&emsp;
Outputs: **1**&emsp;[Out]  
&nbsp;
### ![Image079](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/079.jpg)&emsp;FORMULA2
-079-&emsp;&emsp;
*Formula2 - 2 inputs Custom Formula ...*  
  
&emsp;__Parameters (1):__
* Formula&emsp;Default 0


Inputs: **2**&emsp;[Inp1 [X] ]&emsp;[Inp2 [X2] ]&emsp;&emsp;&emsp;
Outputs: **1**&emsp;[Out]  
&nbsp;
### ![Image080](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/080.jpg)&emsp;FORMULA3
-080-&emsp;&emsp;
*Formula3 - 3 inputs Custom Formula ...*  
  
&emsp;__Parameters (1):__
* Formula&emsp;Default 0


Inputs: **3**&emsp;[Inp1 [X] ]&emsp;[Inp2 [X2] ]&emsp;[Inp3 [X3] ]&emsp;&emsp;&emsp;
Outputs: **1**&emsp;[Out]  
&nbsp;
### ![Image203](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/203.jpg)&emsp;FORMURGB
-203-&emsp;&emsp;
*FormulaRGB - 3 inputs 3 Outputs Custom Formulas.*  
  
&emsp;__Parameters (3):__
* Formula&emsp;Default 0
* Formula&emsp;Default 0
* Formula&emsp;Default 0


Inputs: **3**&emsp;[Inp1 [R] ]&emsp;[Inp2 [G] ]&emsp;[Inp3 [B] ]&emsp;&emsp;&emsp;
Outputs: **3**&emsp;[Out [R]]&emsp;[Out [G]]&emsp;[Out [B]]  
&nbsp;
### ![Image227](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/227.jpg)&emsp;GAIN
-227-&emsp;&emsp;
*Inigo Quilez Gain.*  
Similar to PowEX.  Remapping the unit interval into the unit interval by expanding the sides and compressing the center.
 This was a common function in RSL tutorials (the Renderman Shading Language). k=1 is the identity curve, k<1 produces the classic gain() shape, and k>1 produces "S" shaped curces. The curves are symmetric (and inverse) for k=a and k=1/a.  
  
&emsp;__Parameters (3):__
* Power&emsp;(Integer)&emsp;Default 100
* pass through&emsp;(From 1 to 99)&emsp;Default 50
* Through Mean&emsp;(ON/OFF)&emsp;Default OFF


Inputs: **1**&emsp;[In]&emsp;&emsp;&emsp;
Outputs: **1**&emsp;[Out]  


This works so:  
_**k**_ is the power and _**h**_ is the center (pass through)

`if X < h`  
![](https://latex.codecogs.com/png.latex?\large%20y=h*\left(\frac{1}{h}*x\right)^k ) 

`if X >= h`  
![](https://latex.codecogs.com/png.latex?\large%20y=1-(1-h)*\left(\frac{1}{(1-h)}*(1-x)\right)^k) 

The function always pass through point x = y = h

You can play with the graph of this function here: https://www.desmos.com/calculator/paecaxbh4v  
&nbsp;
### ![Image228](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/228.jpg)&emsp;GAIN3
-228-&emsp;&emsp;
*Inigo Quilez Gain (3 Channels).*  
Remapping the unit interval into the unit interval by expanding the sides and compressing the center.
 This was a common function in RSL tutorials (the Renderman Shading Language). k=1 is the identity curve, k<1 produces the classic gain() shape, and k>1 produces "S" shaped curces. The curves are symmetric (and inverse) for k=a and k=1/a.  
  
&emsp;__Parameters (3):__
* Power&emsp;(Integer)&emsp;Default 100
* pass through&emsp;(From 1 to 99)&emsp;Default 50
* Through Mean&emsp;(ON/OFF)&emsp;Default OFF


Inputs: **3**&emsp;[1]&emsp;[2]&emsp;[3]&emsp;&emsp;&emsp;
Outputs: **3**&emsp;[1]&emsp;[2]&emsp;[3]  


Works the same as [GAIN](#GAIN) but on 3 channels.  
  
&nbsp;
### ![Image225](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/225.jpg)&emsp;IDCT
-225-&emsp;&emsp;
*Pure Inverse Discrete Cosine Transform.*  
  


Inputs: **1**&emsp;[In]&emsp;&emsp;&emsp;
Outputs: **1**&emsp;[Out]  
&nbsp;
### ![Image008](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/008.jpg)&emsp;INVERT
-008-&emsp;&emsp;
*Invert a channel: Output = 1 - Input.*  
Just invert the input.  (Output = 1 - input , Eg : out = 1 - 0.2 = 0.8 ).  
  
&emsp;__Parameters (1):__
* ByPass&emsp;(ON/OFF)&emsp;Default OFF


Inputs: **1**&emsp;[Input]&emsp;&emsp;&emsp;
Outputs: **1**&emsp;[Output]  
&nbsp;
### ![Image200](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/200.jpg)&emsp;INVERT3
-200-&emsp;&emsp;
*Invert 3 channels: Output = 1 - Input.*  
Just invert the input.  (Output = 1 - input , Eg : out = 1 - 0.2 = 0.8 ).  
  
&emsp;__Parameters (1):__
* ByPass&emsp;(ON/OFF)&emsp;Default OFF


Inputs: **3**&emsp;[R]&emsp;[G]&emsp;[B]&emsp;&emsp;&emsp;
Outputs: **3**&emsp;[R]&emsp;[G]&emsp;[B]  
&nbsp;
### ![Image229](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/229.jpg)&emsp;LOCALGAIN
-229-&emsp;&emsp;
*Local (Inigo Quilez) Gain.*  
  
&emsp;__Parameters (2):__
* Power&emsp;(Integer)&emsp;Default 100
* Local Size&emsp;(From 1 to 100)&emsp;Default 25


Inputs: **1**&emsp;[In]&emsp;&emsp;&emsp;
Outputs: **1**&emsp;[Out]  


Works the same as [GAIN](#GAIN) but 'locally'.
  
&nbsp;
### ![Image230](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/230.jpg)&emsp;LOCALGAIN3
-230-&emsp;&emsp;
*Local (Inigo Quilez) Gain   (3 Channels).*  
  
&emsp;__Parameters (2):__
* Power&emsp;(Integer)&emsp;Default 100
* Local Size&emsp;(From 1 to 100)&emsp;Default 25


Inputs: **3**&emsp;[1]&emsp;[2]&emsp;[3]&emsp;&emsp;&emsp;
Outputs: **3**&emsp;[1]&emsp;[2]&emsp;[3]  


Works the same as [GAIN](#GAIN) but 'locally' on 3 channels.
  
&nbsp;
### ![Image198](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/198.jpg)&emsp;MEAN
-198-&emsp;&emsp;
*Arithmetic Harmonic Contraharmonic and Geometric mean.*  
    .  
  
&emsp;__Parameters (4):__
* Radius&emsp;(Integer)&emsp;Default 5
* Select mode      :&emsp;Default [Arithmetic]
  * Arithmetic
  * Harmonic
  * Geometric
  * Contraharmonic
  * AlphaTrimmed
* Round&emsp;(ON/OFF)&emsp;Default OFF
* Alpha trim&emsp;(From 1 to 48)&emsp;Default 20


Inputs: **1**&emsp;[In]&emsp;&emsp;&emsp;
Outputs: **1**&emsp;[Out]  
&nbsp;
### ![Image199](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/199.jpg)&emsp;MEAN3
-199-&emsp;&emsp;
*Arithmetic Harmonic Contraharmonic and Geometric mean.*  
    .  
  
&emsp;__Parameters (3):__
* Radius&emsp;(Integer)&emsp;Default 5
* Select mode      :&emsp;Default [Arithmetic]
  * Arithmetic
  * Harmonic
  * Geometric
  * Contraharmonic
* Round&emsp;(ON/OFF)&emsp;Default OFF


Inputs: **3**&emsp;[R]&emsp;[G]&emsp;[B]&emsp;&emsp;&emsp;
Outputs: **3**&emsp;[R]&emsp;[G]&emsp;[B]  
&nbsp;
### ![Image005](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/005.jpg)&emsp;MUL
-005-&emsp;&emsp;
*multiply by a Value.*  
This simply multiply the input by a given value. The Value is expressed in % , so 200 means multiply by 2.  
  
&emsp;__Parameters (2):__
* Value/100 &emsp;(Integer)&emsp;Default 100
* Origin shift by BASE;  Y = (X-BASE) * MUL + BASE    :&emsp;Default [0 Based (default)]
  * 0 Based (default)
  * 0.5 Based
  * Mean Based


Inputs: **1**&emsp;[X]&emsp;&emsp;&emsp;
Outputs: **1**&emsp;[Y]  
&nbsp;
### ![Image145](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/145.jpg)&emsp;MUL3
-145-&emsp;&emsp;
*multiply 3 channels by a Value.*  
This simply multiply the 3 input by 3 given values. The Values are expressed in % , so 200 means multiply by 2.  
  
&emsp;__Parameters (4):__
* Ch1 Mul by % &emsp;(Integer)&emsp;Default 100
* Ch2 Mul by % &emsp;(Integer)&emsp;Default 100
* Ch3 Mul by % &emsp;(Integer)&emsp;Default 100
* Origin shift by BASE;  Y = (X-BASE) * MUL + BASE    :&emsp;Default [0 Based (default)]
  * 0 Based (default)
  * 0.5 Based
  * Mean Based


Inputs: **3**&emsp;[X1]&emsp;[X2]&emsp;[X3]&emsp;&emsp;&emsp;
Outputs: **3**&emsp;[Y1]&emsp;[Y2]&emsp;[Y3]  
&nbsp;
### ![Image031](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/031.jpg)&emsp;POW
-031-&emsp;&emsp;
*Standard Power.*  
Standard Power. It can be used for forward/inverse Gamma correction. Or, using it with Saturation channel, saturate/desaturate in a manner similar to other softwares known clarity filter.  
  
&emsp;__Parameters (2):__
* Value/100 &emsp;(Integer)&emsp;Default 100
* Negative Inputs&emsp;(ON/OFF)&emsp;Default OFF


Inputs: **1**&emsp;[In]&emsp;&emsp;&emsp;
Outputs: **1**&emsp;[Out]  
&nbsp;
### ![Image146](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/146.jpg)&emsp;POW3
-146-&emsp;&emsp;
*Standard Power on 3 Channels.*  
Standard Power. It can be used for forward/inverse Gamma correction. Or, using it with Saturation channel, saturate/desaturate in a manner similar to other softwares known clarity filter.  
  
&emsp;__Parameters (2):__
* Value/100 &emsp;(Integer)&emsp;Default 100
* Negative Inputs&emsp;(ON/OFF)&emsp;Default OFF


Inputs: **3**&emsp;[1]&emsp;[2]&emsp;[3]&emsp;&emsp;&emsp;
Outputs: **3**&emsp;[1]&emsp;[2]&emsp;[3]  
&nbsp;
### ![Image004](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/004.jpg)&emsp;POWEX
-004-&emsp;&emsp;
*high values decrease contrast, Low Values Increase Contrast - Special Kind of Power function (see PDF).*  
This special Kind of power work so: It divide the input in Above 0.5 or mean and Below 0.5 or mean.
Then each part is consider as in a range 0-1 and the Power applied to Lower Part is the Inverse of the Power applied to higher part.
It is very useful to Increase values above 0.5/mean and decrease the values below this value.
Look PDF for a graph of this function.  
  
&emsp;__Parameters (2):__
* Based on Mean&emsp;(ON/OFF)&emsp;Default OFF
* Value/100 &emsp;(Integer)&emsp;Default 100


Inputs: **1**&emsp;[X]&emsp;&emsp;&emsp;
Outputs: **1**&emsp;[Y]  


You can play with the graph of this function here: https://www.desmos.com/calculator/tltqysz0aa  
&nbsp;
### ![Image171](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/171.jpg)&emsp;POWEX3
-171-&emsp;&emsp;
*high values decrease contrast, Low Values Increase Contrast - Special Kind of Power function (see PDF).*  
This special Kind of power work so: It divide the input in Above 0.5 or mean and Below 0.5 or mean.
Then each part is consider as in a range 0-1 and the Power applied to Lower Part is the Inverse of the Power applied to higher part.
It is very useful to Increase values above 0.5/mean and decrease the values below this value.
Look PDF for a graph of this function.  
  
&emsp;__Parameters (2):__
* Mean point:&emsp;Default [Per channel means]
  * 0.5
  * Global Mean
  * Per channel means
* Value/100 &emsp;(Integer)&emsp;Default 100


Inputs: **3**&emsp;[1]&emsp;[2]&emsp;[3]&emsp;&emsp;&emsp;
Outputs: **3**&emsp;[1]&emsp;[2]&emsp;[3]  


You can play with the graph of this function here: https://www.desmos.com/calculator/tltqysz0aa  
&nbsp;
### ![Image258](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/258.jpg)&emsp;SCRIPT11
-258-&emsp;&emsp;
*Custom VB6 Script (1 Channel).*  
Here you can perform full custom effect using VB6 Script using 1 input and 1 output channel.  
  
&emsp;__Parameters (6):__
* Text&emsp;Default 0
* Param 1&emsp;(From -1000 to 1000)&emsp;Default 0
* Param 2&emsp;(From -1000 to 1000)&emsp;Default 0
* Param 3&emsp;(From -1000 to 1000)&emsp;Default 0
* Param 4&emsp;(From -1000 to 1000)&emsp;Default 0
* Param 5&emsp;(From -1000 to 1000)&emsp;Default 0


Inputs: **1**&emsp;[In]&emsp;&emsp;&emsp;
Outputs: **1**&emsp;[out]  
&nbsp;
### ![Image259](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/259.jpg)&emsp;SCRIPT33
-259-&emsp;&emsp;
*Custom VB6 Script (3 Channel).*  
Here you can perform full custom effect using VB6 Script using 3 input and 3 output channels.
You can use it even for only 1 output since outputs can be disconnected.  
  
&emsp;__Parameters (6):__
* Text&emsp;Default 0
* Param 1&emsp;(From -1000 to 1000)&emsp;Default 0
* Param 2&emsp;(From -1000 to 1000)&emsp;Default 0
* Param 3&emsp;(From -1000 to 1000)&emsp;Default 0
* Param 4&emsp;(From -1000 to 1000)&emsp;Default 0
* Param 5&emsp;(From -1000 to 1000)&emsp;Default 0


Inputs: **3**&emsp;[C1]&emsp;[C2]&emsp;[C3]&emsp;&emsp;&emsp;
Outputs: **3**&emsp;[C1]&emsp;[C2]&emsp;[C3]  
&nbsp;
### ![Image207](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/207.jpg)&emsp;SMOOTHMM
-207-&emsp;&emsp;
*Smooth Min/Max.*  
Cubic polynomial Smooth Min(Max) function.  
  
&emsp;__Parameters (1):__
* min <-> max &emsp;(From -200 to 200)&emsp;Default -10


Inputs: **2**&emsp;[1 ]&emsp;[2 ]&emsp;&emsp;&emsp;
Outputs: **1**&emsp;[Out ]  
&nbsp;
### ![Image033](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/033.jpg)&emsp;SMOOTHSTP
-033-&emsp;&emsp;
*Smooth Step (Threshold).*  
Perform smoothStep look  C/C++ example at https://en.wikipedia.org/wiki/Smoothstep.
(It can be used as threshold).  
  
&emsp;__Parameters (2):__
* To&emsp;(From 0 to 1000)&emsp;Default 750
* From&emsp;(From 0 to 1000)&emsp;Default 250


Inputs: **1**&emsp;[X]&emsp;&emsp;&emsp;
Outputs: **1**&emsp;[Y]  
&nbsp;
### ![Image102](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/102.jpg)&emsp;STDDEV
-102-&emsp;&emsp;
*Standard Deviation.*  
  
&emsp;__Parameters (5):__
* Radius&emsp;(Integer)&emsp;Default 5
* Mul Factor   &emsp;(From 10 to 100)&emsp;Default 1
* Output Invert&emsp;(ON/OFF)&emsp;Default OFF
* Scaled Radius &emsp;(ON/OFF)&emsp;Default OFF
* Circle Shaped &emsp;(ON/OFF)&emsp;Default OFF


Inputs: **1**&emsp;[In]&emsp;&emsp;&emsp;
Outputs: **1**&emsp;[out]  
&nbsp;
### ![Image103](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/103.jpg)&emsp;STDDEV3
-103-&emsp;&emsp;
*Standard Deviation 3.*  
  
&emsp;__Parameters (3):__
* Radius&emsp;(Integer)&emsp;Default 5
* Mul Factor   &emsp;(From 10 to 100)&emsp;Default 1
* Output Invert&emsp;(ON/OFF)&emsp;Default OFF


Inputs: **3**&emsp;[red]&emsp;[green]&emsp;[blue]&emsp;&emsp;&emsp;
Outputs: **3**&emsp;[red]&emsp;[green]&emsp;[blue]  
&nbsp;
### ![Image010](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/010.jpg)&emsp;VALUE
-010-&emsp;&emsp;
*A constant Value (No input, only 1 output).*  
Just a constant value (a flat surface).  
  
&emsp;__Parameters (1):__
* Constant Value /100 &emsp;(Integer)&emsp;Default 100


Inputs: **0**&emsp;&emsp;&emsp;
Outputs: **1**&emsp;[Constant]  
&nbsp;
### ![Image126](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/126.jpg)&emsp;VALUE3
-126-&emsp;&emsp;
*3 constant Values (No input, only 3 outputs).*  
Just 3 constant values (3 flat surfaces).  
  
&emsp;__Parameters (5):__
* Constant Value /100 &emsp;(Integer)&emsp;Default 100
* Constant Value /100 &emsp;(Integer)&emsp;Default 100
* Constant Value /100 &emsp;(Integer)&emsp;Default 100
* Use below List&emsp;(ON/OFF)&emsp;Default OFF
* Color List      :&emsp;Default [aliceblue]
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


Inputs: **0**&emsp;&emsp;&emsp;
Outputs: **3**&emsp;[K 1]&emsp;[K 2]&emsp;[K 3]  
***
# QUANTIZATION
&nbsp;
### ![Image016](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/016.jpg)&emsp;K-MEAN1D
-016-&emsp;&emsp;
*Set N of Clusters.*  
Perform a K-Mean clusterization. Initial clusters are choosen in a way (not random) to have always the same output.  
  
&emsp;__Parameters (1):__
* Clusters&emsp;(Integer)&emsp;Default 2


Inputs: **1**&emsp;[Input]&emsp;&emsp;&emsp;
Outputs: **1**&emsp;[Output]  
&nbsp;
### ![Image017](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/017.jpg)&emsp;K-MEAN2D
-017-&emsp;&emsp;
*Set N of Clusters.*  
Perform a 2D K-Mean clusterization. Initial clusters are choosen in a way (not random) to have always the same output.  
  
&emsp;__Parameters (1):__
* Clusters&emsp;(Integer)&emsp;Default 2


Inputs: **2**&emsp;[Input 1]&emsp;[Input 2]&emsp;&emsp;&emsp;
Outputs: **2**&emsp;[Output 1]&emsp;[Output 2]  
&nbsp;
### ![Image018](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/018.jpg)&emsp;K-MEAN3D
-018-&emsp;&emsp;
*Set N of Clusters.*  
Perform a 3D K-Mean clusterization. Initial clusters are choosen in a way (not random) to have always the same output.  
  
&emsp;__Parameters (1):__
* Clusters&emsp;(Integer)&emsp;Default 2


Inputs: **3**&emsp;[Input 1]&emsp;[Input 2]&emsp;[Input 3]&emsp;&emsp;&emsp;
Outputs: **3**&emsp;[Output 1]&emsp;[Output 2]&emsp;[Output 3]  
&nbsp;
### ![Image132](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/132.jpg)&emsp;OTSU
-132-&emsp;&emsp;
*Nobuyuki Otsu Multi-level Thresholding.*  
  
&emsp;__Parameters (1):__
* N of Levels      :&emsp;Default [2 Levels]
  * 2 Levels
  * 3 Levels
  * 4 Levels
  * 5 Levels (Slow)
  * 6 Levels (Slow)


Inputs: **1**&emsp;[in]&emsp;&emsp;&emsp;
Outputs: **1**&emsp;[out]  
&nbsp;
### ![Image190](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/190.jpg)&emsp;QUANTGNG3
-190-&emsp;&emsp;
*Growning Neural Gas Quantization (Also available in Quantize3 Module).*  
  
&emsp;__Parameters (1):__
* Levels&emsp;(Integer)&emsp;Default 8


Inputs: **3**&emsp;[R]&emsp;[G]&emsp;[B]&emsp;&emsp;&emsp;
Outputs: **3**&emsp;[R]&emsp;[G]&emsp;[B]  
&nbsp;
### ![Image078](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/078.jpg)&emsp;QUANTIZE
-078-&emsp;&emsp;
*Simple quantization.*  
  
&emsp;__Parameters (2):__
* N of segments (min=2)&emsp;(Integer)&emsp;Default 2
* Method     :&emsp;Default [Histogram Based]
  * Uniform
  * Histogram Based
  * U Soft Sin
  * U Soft Stair 1
  * U Soft Stair 2
  * U Soft Stair 4
  * GNG
  * U GNG
  * NeuQuant
  * OCTREE


Inputs: **1**&emsp;[In]&emsp;&emsp;&emsp;
Outputs: **1**&emsp;[Out]  
&nbsp;
### ![Image283](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/283.jpg)&emsp;QUANTIZE3
-283-&emsp;&emsp;
*Quantization of 3 channels.*  
NeuQuant,GNG and KMean quantization algorithms.  
  
&emsp;__Parameters (3):__
* N of segments (min=2)&emsp;(Integer)&emsp;Default 8
* Algorithm  :&emsp;Default [NeuQuant]
  * NeuQuant
  * GNG
  * KMean
* Blend Palette     :&emsp;Default [-]
  * -
  * Blend


Inputs: **3**&emsp;[R]&emsp;[G]&emsp;[B]&emsp;&emsp;&emsp;
Outputs: **3**&emsp;[R]&emsp;[G]&emsp;[B]  
***
# UNCATEGORIZED
&nbsp;
### ![Image059](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/059.jpg)&emsp;8COLORS
-059-&emsp;&emsp;
*Retro 8Colors style.*  
  
&emsp;__Parameters (2):__
* Dot Size&emsp;(From 1 to 32)&emsp;Default 50
* Gap Size&emsp;(From 0 to 16)&emsp;Default 50


Inputs: **3**&emsp;[R]&emsp;[G]&emsp;[B]&emsp;&emsp;&emsp;
Outputs: **3**&emsp;[R]&emsp;[G]&emsp;[B]  
&nbsp;
### ![Image130](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/130.jpg)&emsp;CANNYEDGE
-130-&emsp;&emsp;
*Canny Edge Detector (WIP).*  
Standard Canny Edge Detector .  
  
&emsp;__Parameters (5):__
* Blur &emsp;(From 0 to 1000)&emsp;Default 0
* LOW Threshold&emsp;(From 0 to 1000)&emsp;Default 0
* high Threshold&emsp;(From 0 to 1000)&emsp;Default 0
* Invert&emsp;(ON/OFF)&emsp;Default OFF
* Thinning&emsp;(ON/OFF)&emsp;Default OFF


Inputs: **1**&emsp;[In]&emsp;&emsp;&emsp;
Outputs: **1**&emsp;[Out]  
&nbsp;
### ![Image173](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/173.jpg)&emsp;CORNERS
-173-&emsp;&emsp;
*SUSAN corners detection.*  
  
&emsp;__Parameters (2):__
* Algorithm:&emsp;Default [SUSAN]
  * SUSAN
* Diff.Threshold &emsp;(From 1 to 99)&emsp;Default 10


Inputs: **1**&emsp;[in]&emsp;&emsp;&emsp;
Outputs: **1**&emsp;[out]  
&nbsp;
### ![Image024](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/024.jpg)&emsp;DCT-BP
-024-&emsp;&emsp;
*EXPERIMENTAL Discrete Cosine Transform Band Pass.*  
This is an interesting experimental  Discrete Cosine Transform Band Pass/cut. It can be used to extract only some ''Frequencies'' from the input.  
  
&emsp;__Parameters (6):__
* Pass Band or Cut Band:&emsp;Default [Pass]
  * Pass
  * Cut
* Peak&emsp;(From 0 to 1000)&emsp;Default 500
* Low&emsp;(From -1 to 1000)&emsp;Default 0
* High&emsp;(From 0 to 1001)&emsp;Default 700
* Base Mode 

KEEP BASE = No overall luminance change 
NO BASE = Positve and negative output values 
HALF = Halftone Overall luminance value 
:&emsp;Default [Keep Base]
  * Keep Base
  * No Base
  * 0.5 (Half)
* Amplify&emsp;(From 100 to 400)&emsp;Default 200


Inputs: **1**&emsp;[in]&emsp;&emsp;&emsp;
Outputs: **1**&emsp;[out]  
&nbsp;
### ![Image164](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/164.jpg)&emsp;DCTEQU
-164-&emsp;&emsp;
*Discrete Cosine Transform Equalizer.*  
  
&emsp;__Parameters (10):__
* 0/8 (000)&emsp;(From 0 to 2000)&emsp;Default 1000
* 1/8 (125)&emsp;(From 0 to 2000)&emsp;Default 1000
* 2/8 (250)&emsp;(From 0 to 2000)&emsp;Default 1000
* 3/8 (375)&emsp;(From 0 to 2000)&emsp;Default 1000
* 4/8 (500)&emsp;(From 0 to 2000)&emsp;Default 1000
* 5/8 (625)&emsp;(From 0 to 2000)&emsp;Default 1000
* 6/8 (750)&emsp;(From 0 to 2000)&emsp;Default 1000
* 7/8 (875)&emsp;(From 0 to 2000)&emsp;Default 1000
* 8/8 (1000)&emsp;(From 0 to 2000)&emsp;Default 1000
* Keep Base&emsp;(ON/OFF)&emsp;Default ON


Inputs: **1**&emsp;[In]&emsp;&emsp;&emsp;
Outputs: **1**&emsp;[Out]  
&nbsp;
### ![Image082](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/082.jpg)&emsp;DCTFX
-082-&emsp;&emsp;
*EXPERIMENTAL Discrete Cosine Transform FX.*  
  
&emsp;__Parameters (1):__
* Angle&emsp;(From -25 to 25)&emsp;Default 0


Inputs: **1**&emsp;[in]&emsp;&emsp;&emsp;
Outputs: **1**&emsp;[out]  
&nbsp;
### ![Image097](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/097.jpg)&emsp;DIFFUSION
-097-&emsp;&emsp;
*Iso/Anisotropic Diffusion.*  
  
&emsp;__Parameters (4):__
* Radius &emsp;(Integer)&emsp;Default 1
* Resistence&emsp;(From 1 to 500)&emsp;Default 1
* Extra Iterations&emsp;(Integer)&emsp;Default 0
* Anisotropy Mode     :&emsp;Default [Simplified]
  * None
  * Simplified
  * Advanced(E)
  * Advanced(B)


Inputs: **1**&emsp;[in]&emsp;&emsp;&emsp;
Outputs: **1**&emsp;[out]  
&nbsp;
### ![Image147](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/147.jpg)&emsp;DISPARITY
-147-&emsp;&emsp;
*Disparity Map WIP.*  
  
&emsp;__Parameters (1):__
* Radius&emsp;(Integer)&emsp;Default 4


Inputs: **2**&emsp;[1]&emsp;[2]&emsp;&emsp;&emsp;
Outputs: **1**&emsp;[Out]  
&nbsp;
### ![Image035](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/035.jpg)&emsp;DISTORTION
-035-&emsp;&emsp;
*DISTORT, a set of spatial Deform algorithm (Rotate Too).*  
Wide range of distortion functions. .  
  
&emsp;__Parameters (5):__
* Deform Mode  (# = N of Parameters used)   :&emsp;Default [FishEye]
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
* Param1&emsp;(From 1 to 200)&emsp;Default 50
* Param2&emsp;(From 1 to 100)&emsp;Default 50
* Param3&emsp;(From 1 to 100)&emsp;Default 50
* Antialiased&emsp;(ON/OFF)&emsp;Default OFF


Inputs: **1**&emsp;[In]&emsp;&emsp;&emsp;
Outputs: **1**&emsp;[Out]  
&nbsp;
### ![Image030](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/030.jpg)&emsp;DITHERING
-030-&emsp;&emsp;
*Error Diffusion Dithering.*  
Error Diffusion Dithering.  
  
&emsp;__Parameters (1):__
* Dither Algorithm:&emsp;Default [jarvis]
  * floyd-steinberg
  * jarvis
  * stucki
  * atkinson
  * sierra
  * RobertoMior


Inputs: **1**&emsp;[In]&emsp;&emsp;&emsp;
Outputs: **1**&emsp;[Out]  
&nbsp;
### ![Image028](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/028.jpg)&emsp;DOG
-028-&emsp;&emsp;
*Difference of Gaussians  (R2=R*2).*  
Perform the Difference of Gaussians. This is an approximation of the Laplacian of Gaussian. It detect Edges.  
  
&emsp;__Parameters (6):__
* Radius&emsp;(Integer)&emsp;Default 2
* multiply Output&emsp;(From 100 to 5000)&emsp;Default 100
* Output Part:&emsp;Default [Both (+0.5)]
  * Both (+0.5)
  * Positive
  * Negative
  * ABS
  * Both (+/-)
* R Cents&emsp;(From 0 to 99)&emsp;Default 0
* Invert output&emsp;(ON/OFF)&emsp;Default OFF
* R Ratio%&emsp;(From 110 to 1000)&emsp;Default 200


Inputs: **1**&emsp;[in]&emsp;&emsp;&emsp;
Outputs: **1**&emsp;[out]  
&nbsp;
### ![Image036](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/036.jpg)&emsp;DOGBYF
-036-&emsp;&emsp;
*Flow based DoG (Difference of Gaussians).*  
Flow Based Difference of gaussians. Similar to DoG, but more coherent with pixels flow angles. Also called 'Coherent Line Drawing'.  
  
&emsp;__Parameters (6):__
* Radius&emsp;(Integer)&emsp;Default 3
* R Cents&emsp;(From 0 to 99)&emsp;Default 0
* Length Mul&emsp;(From 100 to 999)&emsp;Default 100
* multiply Output&emsp;(From 100 to 5000)&emsp;Default 300
* Output Part:&emsp;Default [Both (+0.5)]
  * Both (+0.5)
  * Positive
  * Negative
  * ABS
  * Both (+/-)
* Invert output&emsp;(ON/OFF)&emsp;Default OFF


Inputs: **1**&emsp;[In]&emsp;&emsp;&emsp;
Outputs: **1**&emsp;[Out]  
&nbsp;
### ![Image243](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/243.jpg)&emsp;DROSTE
-243-&emsp;&emsp;
*WIP! Effect of a picture recursively appearing within itself, in a place where a similar picture would realistically be expected to appear.*  
  
&emsp;__Parameters (2):__
* Ratio %&emsp;(From 110 to 1000)&emsp;Default 200
* Zero Angle&emsp;(ON/OFF)&emsp;Default OFF


Inputs: **3**&emsp;[R]&emsp;[G]&emsp;[B]&emsp;&emsp;&emsp;
Outputs: **3**&emsp;[R]&emsp;[G]&emsp;[B]  
&nbsp;
### ![Image273](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/273.jpg)&emsp;DXTESTNODE
-273-&emsp;&emsp;
*Test of effect performed via DX HLSL Shader. (GPU).*  
  
&emsp;__Parameters (2):__
* Smooth&emsp;(From 0 to 175)&emsp;Default 25
* Extra Iterations&emsp;(Integer)&emsp;Default 0


Inputs: **3**&emsp;[R]&emsp;[G]&emsp;[B]&emsp;&emsp;&emsp;
Outputs: **3**&emsp;[R]&emsp;[G]&emsp;[B]  
&nbsp;
### ![Image131](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/131.jpg)&emsp;EDGES
-131-&emsp;&emsp;
*Edges detector (Sobel Magnitude).*  
Detect edges usging 5x5 sobel magnitude.  
  
&emsp;__Parameters (3):__
* Blur &emsp;(From 0 to 5000)&emsp;Default 0
* Invert&emsp;(ON/OFF)&emsp;Default OFF
* Do Not Strecth&emsp;(ON/OFF)&emsp;Default OFF


Inputs: **1**&emsp;[In]&emsp;&emsp;&emsp;
Outputs: **1**&emsp;[Out]  
&nbsp;
### ![Image092](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/092.jpg)&emsp;EXPER1
-092-&emsp;&emsp;
*DO NOT USE!!! WIP.*  
  


Inputs: **1**&emsp;[in]&emsp;&emsp;&emsp;
Outputs: **3**&emsp;[out]&emsp;[]&emsp;[]  
&nbsp;
### ![Image023](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/023.jpg)&emsp;FAKEHDR
-023-&emsp;&emsp;
*HDR tone Mapping. VERY SLOW!!! Deprecated!. Instead use 'tonemap' or 'FakeHDR2' modules.*  
This is a simple fake HDR. I suggest to use ''Incremental Radius'' Setting (Better quality and no need to use parameters Radius and Extra Iterations).  
  
&emsp;__Parameters (6):__
* Radius&emsp;(Integer)&emsp;Default 2
* Range&emsp;(From 0 to 200)&emsp;Default 50
* Extra Iterations &emsp;(Integer)&emsp;Default 0
* Amount&emsp;(From 0 to 800)&emsp;Default 100
* Flatness&emsp;(From 0 to 800)&emsp;Default 100
* Radius Mode
-Fixed: All params are used
-Incremental: Radius and Iterations are Unused  :&emsp;Default [Fixed Radius]
  * Fixed Radius
  * Incremental Radius


Inputs: **1**&emsp;[Input]&emsp;&emsp;&emsp;
Outputs: **1**&emsp;[Output]  
&nbsp;
### ![Image109](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/109.jpg)&emsp;FAKEHDR3
-109-&emsp;&emsp;
*Fake Hdr Durand (Known as ToneMap Durand)  DEPRECATED:  use 'tonemap' module instread.*  
  
&emsp;__Parameters (2):__
* Strenght&emsp;(From 1 to 100)&emsp;Default 10
* Base&emsp;(From 0 to 100)&emsp;Default 50


Inputs: **1**&emsp;[in]&emsp;&emsp;&emsp;
Outputs: **1**&emsp;[out]  
&nbsp;
### ![Image106](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/106.jpg)&emsp;FFTTEST
-106-&emsp;&emsp;
*EXPERIMENTAL fft Not Ready!.*  
  
&emsp;__Parameters (1):__
* Direction :&emsp;Default [Forward]
  * Forward
  * Inverse


Inputs: **1**&emsp;[in]&emsp;&emsp;&emsp;
Outputs: **1**&emsp;[Real Out]  
&nbsp;
### ![Image275](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/275.jpg)&emsp;FLATSPACE
-275-&emsp;&emsp;
*Experimental 3D to plane/sphere PCA.*  
Simplify RGB pixels cloud to a PLANE or Sphere. (Principal component analysis).  
  
&emsp;__Parameters (2):__
* Component Type  :&emsp;Default [Sphere]
  * Plane
  * Sphere
* 'flatness'&emsp;(From -400 to 100)&emsp;Default 100


Inputs: **3**&emsp;[R]&emsp;[G]&emsp;[B]&emsp;&emsp;&emsp;
Outputs: **3**&emsp;[R]&emsp;[G]&emsp;[B]  


Sort of Principal Component Analysis.
Reduces the color space from 3 dimensions to an oriented plane or sphere.
Find the oriented plane (or sphere) that best fits the RGB pixel values cloud.
The 3D (RGB) values are projected onto the (best fitting) plane/sphere.
The parameter indicates the "projection amount". When this is negative it means that the pixels are moved away from the plane sphere surface.  
&nbsp;
### ![Image069](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/069.jpg)&emsp;FLIP
-069-&emsp;&emsp;
*Horizontal Vertical & Both Flip/Mirror.*  
  
&emsp;__Parameters (1):__
* Flip Mode    :&emsp;Default [Vertical]
  * Horizontal
  * Vertical
  * Both


Inputs: **1**&emsp;[In]&emsp;&emsp;&emsp;
Outputs: **1**&emsp;[Out]  
&nbsp;
### ![Image070](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/070.jpg)&emsp;FLIP3
-070-&emsp;&emsp;
*Horizontal Vertical & Both Flip/Mirror.*  
  
&emsp;__Parameters (1):__
* Flip Mode    :&emsp;Default [Vertical]
  * Horizontal
  * Vertical
  * Both


Inputs: **3**&emsp;[1]&emsp;[2]&emsp;[3]&emsp;&emsp;&emsp;
Outputs: **3**&emsp;[1]&emsp;[2]&emsp;[3]  
&nbsp;
### ![Image172](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/172.jpg)&emsp;FLOW2
-172-&emsp;&emsp;
*Calc Gradient Flow - Outputs 1-Magnitude, 2-Angle (Range 0-1).*  
This compute for the given input the Angle and Magnitude of the pixels Flow. .  
  
&emsp;__Parameters (1):__
* Smooth Kernel&emsp;(Integer)&emsp;Default 5


Inputs: **1**&emsp;[Input]&emsp;&emsp;&emsp;
Outputs: **2**&emsp;[Magnitude]&emsp;[Angle]  
&nbsp;
### ![Image196](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/196.jpg)&emsp;FLOWEX
-196-&emsp;&emsp;
*EXPERIMENTAL DO NOT USE ! Extended FLOW.*  
  


Inputs: **1**&emsp;[in]&emsp;&emsp;&emsp;
Outputs: **4**&emsp;[Mag]&emsp;[Ang]&emsp;[Dx]&emsp;[Dy]  
&nbsp;
### ![Image072](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/072.jpg)&emsp;GLASS
-072-&emsp;&emsp;
*Glass effect (1 Channel).*  
  
&emsp;__Parameters (3):__
* Size  &emsp;(Integer)&emsp;Default 1
* Style     :&emsp;Default [Diamond]
  * Square
  * Diamond
  * Diamond2
  * Diamond3
* Antialiased &emsp;(ON/OFF)&emsp;Default OFF


Inputs: **1**&emsp;[In]&emsp;&emsp;&emsp;
Outputs: **1**&emsp;[Out]  
&nbsp;
### ![Image073](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/073.jpg)&emsp;GLASS3
-073-&emsp;&emsp;
*Glass effect (3 Channels).*  
  
&emsp;__Parameters (3):__
* Size  &emsp;(Integer)&emsp;Default 1
* Style     :&emsp;Default [Diamond]
  * Square
  * Diamond
  * Diamond2
  * Diamond3
* Antialiased &emsp;(ON/OFF)&emsp;Default OFF


Inputs: **3**&emsp;[1]&emsp;[2]&emsp;[3]&emsp;&emsp;&emsp;
Outputs: **3**&emsp;[1]&emsp;[2]&emsp;[3]  
&nbsp;
### ![Image048](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/048.jpg)&emsp;GLOW
-048-&emsp;&emsp;
*Glow Effect [Look projects 'Glow Constructed...' ] (also colled specular Bloom).*  
  
&emsp;__Parameters (3):__
* Radius  &emsp;(Integer)&emsp;Default 1
* Amount&emsp;(From 25 to 200)&emsp;Default 25
* Threshold&emsp;(From 50 to 100)&emsp;Default 0


Inputs: **1**&emsp;[In]&emsp;&emsp;&emsp;
Outputs: **1**&emsp;[Out]  
&nbsp;
### ![Image086](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/086.jpg)&emsp;HALFTONE
-086-&emsp;&emsp;
*Halftone.*  
  
&emsp;__Parameters (3):__
* Size&emsp;(From 30 to 150)&emsp;Default 0
* Dot Mode     :&emsp;Default [White Rounded]
  * Black Rounded
  * White Rounded
  * Black Box
  * Box 2
  * Leaf
* Angle&emsp;(From 0 to 180)&emsp;Default 0


Inputs: **1**&emsp;[in]&emsp;&emsp;&emsp;
Outputs: **1**&emsp;[out]  
&nbsp;
### ![Image053](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/053.jpg)&emsp;HATCHING
-053-&emsp;&emsp;
*Hatching-Stipple  - Still developing.*  
  
&emsp;__Parameters (3):__
* Size &emsp;(From 40 to 100)&emsp;Default 60
* Iterations &emsp;(From 1 to 200)&emsp;Default 50
* Previous State&emsp;(ON/OFF)&emsp;Default OFF


Inputs: **1**&emsp;[In]&emsp;&emsp;&emsp;
Outputs: **1**&emsp;[Out]  
&nbsp;
### ![Image120](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/120.jpg)&emsp;HAZE
-120-&emsp;&emsp;
*Create Haze.*  
  
&emsp;__Parameters (5):__
*  RED  &emsp;(From 0 to 255)&emsp;Default 0
*  GREEN  &emsp;(From 0 to 255)&emsp;Default 0
*  BLUE  &emsp;(From 0 to 255)&emsp;Default 0
* Slope&emsp;(From -100 to 100)&emsp;Default 0
* Distance&emsp;(From -100 to 100)&emsp;Default 0


Inputs: **3**&emsp;[R]&emsp;[G]&emsp;[B]&emsp;&emsp;&emsp;
Outputs: **3**&emsp;[R]&emsp;[G]&emsp;[B]  
&nbsp;
### ![Image074](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/074.jpg)&emsp;HMAPD
-074-&emsp;&emsp;
*Height Map Deform. Deform by Heightmap (4th input as heightmap).*  
Look at HMD07Self.txt, HMD07Self2.txt Flow-projects.  
  
&emsp;__Parameters (2):__
* Amount  &emsp;(Integer)&emsp;Default 1
* Antialiased &emsp;(ON/OFF)&emsp;Default OFF


Inputs: **4**&emsp;[1]&emsp;[2]&emsp;[3]&emsp;[HeightMap]&emsp;&emsp;&emsp;
Outputs: **3**&emsp;[1]&emsp;[2]&emsp;[3]  
&nbsp;
### ![Image049](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/049.jpg)&emsp;LCD-DISP
-049-&emsp;&emsp;
*LCD Display Effect.*  
Old calculator LCD display effect...  
  
&emsp;__Parameters (2):__
* Dot Size (8)&emsp;(Integer)&emsp;Default 8
* Threshold&emsp;(From 0 to 100)&emsp;Default 50


Inputs: **3**&emsp;[In]&emsp;[]&emsp;[]&emsp;&emsp;&emsp;
Outputs: **3**&emsp;[Out]&emsp;[]&emsp;[]  
&nbsp;
### ![Image124](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/124.jpg)&emsp;MORPHO
-124-&emsp;&emsp;
*Morphology.*  
  
&emsp;__Parameters (3):__
* Morphology operation    :&emsp;Default [Erosion]
  * Erosion
  * Dilation
  * Opening
  * Closing
* Radius&emsp;(From 0 to 25)&emsp;Default 0
* Extra Iterations&emsp;(Integer)&emsp;Default 0


Inputs: **1**&emsp;[in]&emsp;&emsp;&emsp;
Outputs: **1**&emsp;[out]  
&nbsp;
### ![Image038](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/038.jpg)&emsp;NOISE
-038-&emsp;&emsp;
*NOISE - Fractional Brownian Motion.*  
  
&emsp;__Parameters (1):__
* Frequency&emsp;(From 5 to 3000)&emsp;Default 100


Inputs: **0**&emsp;&emsp;&emsp;
Outputs: **1**&emsp;[Out]  
&nbsp;
### ![Image116](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/116.jpg)&emsp;NOISE2
-116-&emsp;&emsp;
*Noise 2nd -  Generate Noise tweaking 3 layers parameter.*  
  
&emsp;__Parameters (8):__
* Frequency&emsp;(From 0 to 99)&emsp;Default 85
* Amplitude&emsp;(From 0 to 100)&emsp;Default 100
* Frequency&emsp;(From 0 to 99)&emsp;Default 85
* Amplitude&emsp;(From 0 to 100)&emsp;Default 50
* Frequency&emsp;(From 0 to 99)&emsp;Default 90
* Amplitude&emsp;(From 0 to 100)&emsp;Default 0
* Presence&emsp;(From 1 to 100)&emsp;Default 100
* Reseed&emsp;(ON/OFF)&emsp;Default OFF


Inputs: **0**&emsp;&emsp;&emsp;
Outputs: **1**&emsp;[out]  
&nbsp;
### ![Image039](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/039.jpg)&emsp;NOISER
-039-&emsp;&emsp;
*Spatial Deform by Noise (Fractional Brownian Motion).*  
  
&emsp;__Parameters (4):__
* X Frequency&emsp;(From 5 to 100)&emsp;Default 100
* Y Frequency&emsp;(From 5 to 100)&emsp;Default 100
* X Amount&emsp;(From 0 to 100)&emsp;Default 10
* Y Amount&emsp;(From 0 to 100)&emsp;Default 10


Inputs: **1**&emsp;[In]&emsp;&emsp;&emsp;
Outputs: **1**&emsp;[Out]  
&nbsp;
### ![Image083](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/083.jpg)&emsp;OFFSET
-083-&emsp;&emsp;
*Horizontal Vertical Offset.*  
  
&emsp;__Parameters (3):__
* Offset Mode     :&emsp;Default [Pixels]
  * Percentage
  * Pixels
* Horizontal&emsp;(From -50 to 50)&emsp;Default 0
* Vertical&emsp;(From -50 to 50)&emsp;Default 0


Inputs: **1**&emsp;[in]&emsp;&emsp;&emsp;
Outputs: **1**&emsp;[out]  
&nbsp;
### ![Image084](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/084.jpg)&emsp;OFFSET3
-084-&emsp;&emsp;
*Horizontal vertical Offset.*  
  
&emsp;__Parameters (3):__
* Offset Mode     :&emsp;Default [Pixels]
  * Percentage
  * Pixels
* Horizontal&emsp;(From -50 to 50)&emsp;Default 0
* Vertical&emsp;(From -50 to 50)&emsp;Default 0


Inputs: **3**&emsp;[in1]&emsp;[in2]&emsp;[in3]&emsp;&emsp;&emsp;
Outputs: **3**&emsp;[out1]&emsp;[out2]&emsp;[out3]  
&nbsp;
### ![Image177](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/177.jpg)&emsp;PALETTIZE
-177-&emsp;&emsp;
*Single channel to RGB Palette using Cos functions.*  
  
&emsp;__Parameters (10):__
* RED Amp. &emsp;(From 0 to 100)&emsp;Default 50
* RED Freq. &emsp;(From 0 to 400)&emsp;Default 100
* RED Phase &emsp;(From -100 to 100)&emsp;Default 0
* GREEN Amp. &emsp;(From 0 to 100)&emsp;Default 50
* GREEN Freq. &emsp;(From 0 to 400)&emsp;Default 100
* GREEN Phase &emsp;(From -100 to 100)&emsp;Default 0
* BLUE Amp. &emsp;(From 0 to 100)&emsp;Default 50
* BLUE Freq. &emsp;(From 0 to 400)&emsp;Default 100
* BLUE Phase &emsp;(From -100 to 100)&emsp;Default 0
* Base Value      :&emsp;Default [0.5]
  * 0.5
  * Zero


Inputs: **1**&emsp;[in]&emsp;&emsp;&emsp;
Outputs: **3**&emsp;[R]&emsp;[G]&emsp;[B]  
&nbsp;
### ![Image037](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/037.jpg)&emsp;PYRAMIDD
-037-&emsp;&emsp;
*Pyramid Based Level-Details Enhancement / Reduction.*  
Decompose the image in Laplacian pyramid. It has 4 levels: Fine (/2)(/2)(/2), Medium (/2)(/2) , Coarse (/2) and Base (1).
So we can Increase/Decrease Details.  
  
&emsp;__Parameters (5):__
* Fine&emsp;(From 1 to 1000)&emsp;Default 100
* Medium&emsp;(From 1 to 1000)&emsp;Default 100
* Coarse&emsp;(From 1 to 1000)&emsp;Default 100
* BASE&emsp;(From 0 to 100)&emsp;Default 50
* Threshold&emsp;(From 0 to 100)&emsp;Default 50


Inputs: **1**&emsp;[In]&emsp;&emsp;&emsp;
Outputs: **1**&emsp;[Out]  
&nbsp;
### ![Image040](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/040.jpg)&emsp;PYRAMRGB
-040-&emsp;&emsp;
*Pyramid Based Level-Details Enhancement / Reduction.*  
Like Pyramid but using 3 Channels.  
  
&emsp;__Parameters (5):__
* Fine&emsp;(From 1 to 1000)&emsp;Default 100
* Medium&emsp;(From 1 to 1000)&emsp;Default 100
* Coarse&emsp;(From 1 to 1000)&emsp;Default 100
* BASE&emsp;(From 0 to 100)&emsp;Default 50
* Threshold&emsp;(From 0 to 100)&emsp;Default 50


Inputs: **3**&emsp;[R]&emsp;[G]&emsp;[B]&emsp;&emsp;&emsp;
Outputs: **3**&emsp;[R]&emsp;[G]&emsp;[B]  
&nbsp;
### ![Image071](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/071.jpg)&emsp;RAMP
-071-&emsp;&emsp;
*Gradient Ramp.*  
Wide range of Gradient functions.  
  
&emsp;__Parameters (4):__
* Ranp Mode    :&emsp;Default [Right-Left]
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
* Repeat&emsp;(Integer)&emsp;Default 1
* Repeat Mode    :&emsp;Default [Countinous]
  * Standard
  * Countinous
* Shape Mode    :&emsp;Default [Linear]
  * Linear
  * Sin90
  * Sin180
  * Cubic
  * Sqr
  * Pow2


Inputs: **0**&emsp;&emsp;&emsp;
Outputs: **1**&emsp;[Out]  
&nbsp;
### ![Image138](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/138.jpg)&emsp;RENDER
-138-&emsp;&emsp;
*Draw 2nd channel (Foreground) to the 1st Input (Background) at a given position and size.*  
  
&emsp;__Parameters (6):__
* Choose Unit: ThousandthPart or Pixels unit      :&emsp;Default [ThousandthPart]
  * ThousandthPart
  * Pixels
* Dest. X   &emsp;(Integer)&emsp;Default 0
* Dest. Y   &emsp;(Integer)&emsp;Default 0
* Dest. Width   &emsp;(Integer)&emsp;Default 0
* Dest. Height  &emsp;(Integer)&emsp;Default 0
* Where to apply inversion      :&emsp;Default [No Inversion]
  * No Inversion
  * Background
  * Foreground


Inputs: **2**&emsp;[BKgrnd]&emsp;[FRgrnd]&emsp;&emsp;&emsp;
Outputs: **1**&emsp;[Out]  
&nbsp;
### ![Image137](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/137.jpg)&emsp;RENDER3
-137-&emsp;&emsp;
*Draw 2nd triplet of inputs (Foreground) to the 1st triplet (Background) at a given position and size.*  
  
&emsp;__Parameters (6):__
* Choose Unit: ThousandthPart or Pixels unit      :&emsp;Default [ThousandthPart]
  * ThousandthPart
  * Pixels
* Dest. X   &emsp;(Integer)&emsp;Default 0
* Dest. Y   &emsp;(Integer)&emsp;Default 0
* Dest. Width&emsp;(Integer)&emsp;Default 0
* Dest. Height&emsp;(Integer)&emsp;Default 0
* Where to apply inversion      :&emsp;Default [No Inversion]
  * No Inversion
  * Background
  * Foreground


Inputs: **6**&emsp;[BKgrnd red]&emsp;[BKgrnd green]&emsp;[BKgrnd blue]&emsp;[FRgrnd red]&emsp;[FRgrnd green]&emsp;[FRgrnd blue]&emsp;&emsp;&emsp;
Outputs: **3**&emsp;[red]&emsp;[green]&emsp;[blue]  
&nbsp;
### ![Image143](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/143.jpg)&emsp;RENDER3EX
-143-&emsp;&emsp;
*Draw 2nd triplet of inputs (Foreground) to the 1st triplet (Background) at given 4 CORNERS position.*  
  
&emsp;__Parameters (10):__
* Choose Unit: ThousandthPart or Pixels unit      :&emsp;Default [ThousandthPart]
  * ThousandthPart
  * Pixels
* Dest. X1   &emsp;(Integer)&emsp;Default 250
* Dest. Y1   &emsp;(Integer)&emsp;Default 250
* Dest. X2   &emsp;(Integer)&emsp;Default 750
* Dest. Y2   &emsp;(Integer)&emsp;Default 300
* Dest. X3   &emsp;(Integer)&emsp;Default 750
* Dest. Y3   &emsp;(Integer)&emsp;Default 700
* Dest. X4   &emsp;(Integer)&emsp;Default 250
* Dest. Y4   &emsp;(Integer)&emsp;Default 750
* Where to apply inversion      :&emsp;Default [No Inversion]
  * No Inversion
  * Background
  * Foreground


Inputs: **6**&emsp;[BKgrnd red]&emsp;[BKgrnd green]&emsp;[BKgrnd blue]&emsp;[FRgrnd red]&emsp;[FRgrnd green]&emsp;[FRgrnd blue]&emsp;&emsp;&emsp;
Outputs: **3**&emsp;[red]&emsp;[green]&emsp;[blue]  
&nbsp;
### ![Image142](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/142.jpg)&emsp;RENDEREX
-142-&emsp;&emsp;
*Draw 2nd channel (Foreground) to the 1st Input (Background) at given 4 CORNERS position.*  
  
&emsp;__Parameters (10):__
* Choose Unit: ThousandthPart or Pixels unit      :&emsp;Default [ThousandthPart]
  * ThousandthPart
  * Pixels
* Dest. X1   &emsp;(Integer)&emsp;Default 250
* Dest. Y1   &emsp;(Integer)&emsp;Default 250
* Dest. X2   &emsp;(Integer)&emsp;Default 750
* Dest. Y2   &emsp;(Integer)&emsp;Default 300
* Dest. X3   &emsp;(Integer)&emsp;Default 750
* Dest. Y3   &emsp;(Integer)&emsp;Default 700
* Dest. X4   &emsp;(Integer)&emsp;Default 250
* Dest. Y4   &emsp;(Integer)&emsp;Default 750
* Where to apply inversion      :&emsp;Default [No Inversion]
  * No Inversion
  * Background
  * Foreground


Inputs: **2**&emsp;[BKgrnd]&emsp;[FRgrnd]&emsp;&emsp;&emsp;
Outputs: **1**&emsp;[Out]  
&nbsp;
### ![Image050](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/050.jpg)&emsp;RGBSCREEN
-050-&emsp;&emsp;
*RGB screen effect NOT Ready|.*  
A sort of RGB split... NOT READY!!!.  
  


Inputs: **3**&emsp;[In]&emsp;[]&emsp;[]&emsp;&emsp;&emsp;
Outputs: **3**&emsp;[Out]&emsp;[]&emsp;[]  
&nbsp;
### ![Image242](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/242.jpg)&emsp;SATURATION
-242-&emsp;&emsp;
*Adjust a color saturation separately in each color (R G B).*  
  
&emsp;__Parameters (3):__
* Red %&emsp;(From -200 to 200)&emsp;Default 100
* Green %&emsp;(From -200 to 200)&emsp;Default 100
* Blu %&emsp;(From -200 to 200)&emsp;Default 100


Inputs: **3**&emsp;[R]&emsp;[G]&emsp;[B]&emsp;&emsp;&emsp;
Outputs: **3**&emsp;[R]&emsp;[G]&emsp;[B]  
&nbsp;
### ![Image058](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/058.jpg)&emsp;SCRATCHES
-058-&emsp;&emsp;
*Scratches. to Simulate old film.*  
  
&emsp;__Parameters (2):__
* Amount&emsp;(From 1 to 100)&emsp;Default 0
* Density&emsp;(From 50 to 1000)&emsp;Default 0


Inputs: **0**&emsp;&emsp;&emsp;
Outputs: **1**&emsp;[Out]  
&nbsp;
### ![Image056](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/056.jpg)&emsp;SEPIA
-056-&emsp;&emsp;
*Sepia - Vintage.*  
  


Inputs: **3**&emsp;[In]&emsp;[]&emsp;[]&emsp;&emsp;&emsp;
Outputs: **3**&emsp;[Out]&emsp;[]&emsp;[]  
&nbsp;
### ![Image057](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/057.jpg)&emsp;SEPIAGRAY
-057-&emsp;&emsp;
*Sepia - Vintage Starting from GrayScale Image.*  
  
&emsp;__Parameters (1):__
* Blend Mode    :&emsp;Default [Overlay]
  * Standard
  * Overlay
  * Screen


Inputs: **1**&emsp;[In]&emsp;&emsp;&emsp;
Outputs: **3**&emsp;[Red Out]&emsp;[Green Out]&emsp;[Blue Out]  
&nbsp;
### ![Image042](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/042.jpg)&emsp;SHIFT
-042-&emsp;&emsp;
*'Shift' left/right - Very useful to HUE shift.*  
Shift value to left or right (1/1000). Think about values placed into a wheel. EG shift 200 = 0.2 (Values results: 0.1 => 0.3, 0.5 => 0.7, 0.9 => 0.1).  
  
&emsp;__Parameters (1):__
* Value&emsp;(From -500 to 500)&emsp;Default 0


Inputs: **1**&emsp;[In]&emsp;&emsp;&emsp;
Outputs: **1**&emsp;[Out]  
&nbsp;
### ![Image014](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/014.jpg)&emsp;SHOCK
-014-&emsp;&emsp;
*Shock filter ...  Still Developing.*  
  
&emsp;__Parameters (2):__
* Length&emsp;(Integer)&emsp;Default 1
* Extra Iterations&emsp;(Integer)&emsp;Default 0


Inputs: **1**&emsp;[Input]&emsp;&emsp;&emsp;
Outputs: **1**&emsp;[Output]  
&nbsp;
### ![Image123](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/123.jpg)&emsp;SKELETON
-123-&emsp;&emsp;
*'Skeletonize'.*  
  
&emsp;__Parameters (1):__
* Threshold&emsp;(From 1 to 99)&emsp;Default 1


Inputs: **1**&emsp;[in]&emsp;&emsp;&emsp;
Outputs: **1**&emsp;[out]  
&nbsp;
### ![Image156](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/156.jpg)&emsp;SOLARIZE
-156-&emsp;&emsp;
*Classic Solarize effect (1 channel).*  
      .  
  
&emsp;__Parameters (2):__
* Percentage&emsp;(From 1 to 100)&emsp;Default 50
* Threshold&emsp;(From 0 to 100)&emsp;Default 50


Inputs: **1**&emsp;[In]&emsp;&emsp;&emsp;
Outputs: **1**&emsp;[Out]  
&nbsp;
### ![Image157](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/157.jpg)&emsp;SOLARIZE3
-157-&emsp;&emsp;
*Classic Solarize effect (3 channels).*  
  
&emsp;__Parameters (4):__
* Percentage&emsp;(From 1 to 100)&emsp;Default 50
* T 1&emsp;(From 0 to 100)&emsp;Default 50
* T 2&emsp;(From 0 to 100)&emsp;Default 50
* T 3&emsp;(From 1 to 100)&emsp;Default 50


Inputs: **3**&emsp;[R]&emsp;[G]&emsp;[B]&emsp;&emsp;&emsp;
Outputs: **3**&emsp;[R]&emsp;[G]&emsp;[B]  
&nbsp;
### ![Image155](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/155.jpg)&emsp;SORTING
-155-&emsp;&emsp;
*Pixel Sorting.*  
  
&emsp;__Parameters (3):__
* Threshold&emsp;(From 0 to 100)&emsp;Default 50
*      :&emsp;Default [Up]
  * Up
  *  Down
* Each channel&emsp;(ON/OFF)&emsp;Default OFF


Inputs: **3**&emsp;[R]&emsp;[G]&emsp;[B]&emsp;&emsp;&emsp;
Outputs: **3**&emsp;[R]&emsp;[G]&emsp;[B]  
&nbsp;
### ![Image148](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/148.jpg)&emsp;SPLIT
-148-&emsp;&emsp;
*Vertical/Horizontal Half Split (Useful for Stereo Images).*  
  
&emsp;__Parameters (1):__
* Mode  :&emsp;Default [Verical]
  * Verical
  * Horizontal


Inputs: **1**&emsp;[1]&emsp;&emsp;&emsp;
Outputs: **2**&emsp;[1st half]&emsp;[2nd half]  
&nbsp;
### ![Image149](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/149.jpg)&emsp;SPLIT3
-149-&emsp;&emsp;
*Vertical/Horizontal Half Split (Useful for Stereo Images).*  
  
&emsp;__Parameters (1):__
* Mode  :&emsp;Default [Verical]
  * Verical
  * Horizontal


Inputs: **3**&emsp;[R]&emsp;[G]&emsp;[B]&emsp;&emsp;&emsp;
Outputs: **6**&emsp;[R1]&emsp;[G1]&emsp;[B1]&emsp;[R2]&emsp;[G2]&emsp;[B2]  
&nbsp;
### ![Image134](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/134.jpg)&emsp;STEREO
-134-&emsp;&emsp;
*Stereo Anaglyph.*  
Create 3D image visible with glasses with Red filter over Left eye and Cyan filter over Right.  .  
  
&emsp;__Parameters (1):__
* Stereo Anaglyph Algorithm:      :&emsp;Default [True]
  * True
  * Gray
  * Color
  * HalfColor
  * Optimized


Inputs: **6**&emsp;[Left Red]&emsp;[Left Green]&emsp;[Left Blue]&emsp;[Right Red]&emsp;[Right Green]&emsp;[Right Blue]&emsp;&emsp;&emsp;
Outputs: **3**&emsp;[Red]&emsp;[Green]&emsp;[Blue]  
&nbsp;
### ![Image051](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/051.jpg)&emsp;STIPPLE
-051-&emsp;&emsp;
*Stipple effect. Most for Videos. For static Stippling use 'STIPPLE2' module.*  
  
&emsp;__Parameters (3):__
* Dot Size &emsp;(From 40 to 100)&emsp;Default 60
* Iterations &emsp;(From 1 to 200)&emsp;Default 50
* Previous State&emsp;(ON/OFF)&emsp;Default OFF


Inputs: **1**&emsp;[In]&emsp;&emsp;&emsp;
Outputs: **1**&emsp;[Out]  
&nbsp;
### ![Image118](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/118.jpg)&emsp;TEMPER
-118-&emsp;&emsp;
*Temperature and tint.*  
  
&emsp;__Parameters (2):__
* Temperature&emsp;(From -1000 to 1000)&emsp;Default 0
* Tint&emsp;(From -100 to 100)&emsp;Default 0


Inputs: **3**&emsp;[R]&emsp;[G]&emsp;[B]&emsp;&emsp;&emsp;
Outputs: **3**&emsp;[R]&emsp;[G]&emsp;[B]  
&nbsp;
### ![Image141](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/141.jpg)&emsp;THINNING
-141-&emsp;&emsp;
*Zhang Suen Thinning (Usually it'S better to apply Otsu thresholding before) [Similar to Skeleton-Module].*  
      .  
  
&emsp;__Parameters (1):__
* Invert Input&emsp;(ON/OFF)&emsp;Default OFF


Inputs: **1**&emsp;[In]&emsp;&emsp;&emsp;
Outputs: **1**&emsp;[Out]  
&nbsp;
### ![Image178](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/178.jpg)&emsp;TILEFY
-178-&emsp;&emsp;
*Create a texture repetition  DO NOT USE !!! (WRONG).*  
Create a texture repetition    .  
  
&emsp;__Parameters (1):__
* N Repeat&emsp;(From 2 to 200)&emsp;Default 20


Inputs: **3**&emsp;[R]&emsp;[G]&emsp;[B]&emsp;&emsp;&emsp;
Outputs: **3**&emsp;[B]&emsp;[]&emsp;[]  
&nbsp;
### ![Image087](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/087.jpg)&emsp;TRACE
-087-&emsp;&emsp;
*Trace WIP - Still developing!.*  
  


Inputs: **1**&emsp;[in]&emsp;&emsp;&emsp;
Outputs: **1**&emsp;[out]  
&nbsp;
### ![Image019](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/019.jpg)&emsp;USM
-019-&emsp;&emsp;
*Unsharp Mask.*  
The classic unsharp mask filter.  
  
&emsp;__Parameters (3):__
* Radius&emsp;(Integer)&emsp;Default 2
* Amount&emsp;(From 1 to 300)&emsp;Default 150
* Threshold&emsp;(From 0 to 100)&emsp;Default 0


Inputs: **1**&emsp;[Input]&emsp;&emsp;&emsp;
Outputs: **1**&emsp;[Output]  
&nbsp;
### ![Image117](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/117.jpg)&emsp;VIBRANCE
-117-&emsp;&emsp;
*Vibrance.*  
  
&emsp;__Parameters (1):__
* Amount&emsp;(From -500 to 500)&emsp;Default 0


Inputs: **3**&emsp;[R]&emsp;[G]&emsp;[B]&emsp;&emsp;&emsp;
Outputs: **3**&emsp;[R]&emsp;[G]&emsp;[B]  
&nbsp;
### ![Image034](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/034.jpg)&emsp;VIGNETTE
-034-&emsp;&emsp;
*Darker Borders /  Vignetting (1 Channel).*  
A nice kind of Borders/Vignetting. It can be smoothed and Black/White.  
  
&emsp;__Parameters (3):__
* Inner&emsp;(From 1 to 100)&emsp;Default 60
* Outer&emsp;(From 1 to 200)&emsp;Default 80
* Choose type  :&emsp;Default [White]
  * Black
  * White


Inputs: **1**&emsp;[In]&emsp;&emsp;&emsp;
Outputs: **1**&emsp;[Out]  
&nbsp;
### ![Image274](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/274.jpg)&emsp;VIGNETTE3
-274-&emsp;&emsp;
*Darker Borders /  Vignetting (3 Channels).*  
A nice kind of Borders/Vignetting. It can be smoothed and Black/White.  
  
&emsp;__Parameters (3):__
* Inner&emsp;(From 1 to 100)&emsp;Default 60
* Outer&emsp;(From 1 to 200)&emsp;Default 80
* Choose type  :&emsp;Default [White]
  * Black
  * White


Inputs: **3**&emsp;[R]&emsp;[G]&emsp;[B]&emsp;&emsp;&emsp;
Outputs: **3**&emsp;[R]&emsp;[G]&emsp;[B]  
&nbsp;
### ![Image247](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/247.jpg)&emsp;VOPTICALFLOW
-247-&emsp;&emsp;
*Experimental Video frames optical flow (WIP).*  
  


Inputs: **1**&emsp;[In]&emsp;&emsp;&emsp;
Outputs: **3**&emsp;[R]&emsp;[G]&emsp;[B]  
&nbsp;
### ![Image075](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/075.jpg)&emsp;WATERMAP
-075-&emsp;&emsp;
*Water Height Map , to use as input for HMD (HeightMap Deformer).*  
  
&emsp;__Parameters (4):__
* Water Mode    :&emsp;Default [Pool]
  * Pool
* Pre Iterations  &emsp;(Integer)&emsp;Default 0
* Rain Density&emsp;(Integer)&emsp;Default 1
* Speed(For Video Frames)&emsp;(Integer)&emsp;Default 1


Inputs: **0**&emsp;&emsp;&emsp;
Outputs: **1**&emsp;[Out]  
