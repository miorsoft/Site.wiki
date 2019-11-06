# List of Nodes
Ver. 0.3.2578  
06/11/2019 16:14:35  


## IO
[INPUT](#INPUT)&nbsp;&nbsp;&nbsp;- The Loaded Picture.  
[INPUT2](#INPUT2)&nbsp;&nbsp;&nbsp;- Secondary support Input picture.  
[INPUTA](#INPUTA)&nbsp;&nbsp;&nbsp;- The Loaded Picture with Alpha Channel.  
[OUTPUT](#OUTPUT)&nbsp;&nbsp;&nbsp;- The Output (saved as Jpg Picture). If you need Alpha channel use PNGout Module.  
[PNGOUT](#PNGOUT)&nbsp;&nbsp;&nbsp;- Save as PNG.  




## ColorSpace
[CHROMA](#CHROMA)&nbsp;&nbsp;&nbsp;- Chromaticity Space, No Intensity information. (Also called Normalized RGBs).  
[CMYK2RGB](#CMYK2RGB)&nbsp;&nbsp;&nbsp;- Convert CMYK (Cyan, Magenta, Yellow, Black) colorspace to RGB.  
[HCY2RGB](#HCY2RGB)&nbsp;&nbsp;&nbsp;- Convert HCY (hue-chroma-Luma) colorspace to RGB Color space.  
[HSL2RGB](#HSL2RGB)&nbsp;&nbsp;&nbsp;- Convert HSL (Hue, Saturation, Luminance) to RGB colorspace with Standard HSL, quasimondo.com ,  'Darel Rex Finley HSP' algorithm HSV or HCL.  
[LAB2RGB](#LAB2RGB)&nbsp;&nbsp;&nbsp;- Convert Lab colorspace to RGB Color space.  
[LCH2RGB](#LCH2RGB)&nbsp;&nbsp;&nbsp;- Convert Cie Lch colorspace to RGB Color space.  
[RGB2CMYK](#RGB2CMYK)&nbsp;&nbsp;&nbsp;- Convert RGB colorspace to CMYK (Cyan, Magenta, Yellow, Black).  
[RGB2HCY](#RGB2HCY)&nbsp;&nbsp;&nbsp;- Convert RGB colorspace to HCY (hue-Chroma-Luma) Color space - For simplicity consider it as  HSL.  
[RGB2HSL](#RGB2HSL)&nbsp;&nbsp;&nbsp;- Convert RGB colorspace to HSL (Hue, Saturation, Luminance) with Standard HSL, quasimondo.com , 'Darel Rex Finley HSP' algorithm HSV, or HCL.  
[RGB2LAB](#RGB2LAB)&nbsp;&nbsp;&nbsp;- Convert RGB colorspace to Lab Color space.  
[RGB2LCH](#RGB2LCH)&nbsp;&nbsp;&nbsp;- Convert RGB colorspace to Cie Lch Color space.  
[RGB2XYZ](#RGB2XYZ)&nbsp;&nbsp;&nbsp;- Convert RGB colorspace to XYZ.  
[RGB2YUV](#RGB2YUV)&nbsp;&nbsp;&nbsp;- Convert RGB colorspace to Y'UV  Y(Luma)UV (PAL), YCbCr or YIQ (NTSC).  
[RGB2YXY](#RGB2YXY)&nbsp;&nbsp;&nbsp;- Convert RGB colorspace to Yxy.  
[TECHNICOLOR](#TECHNICOLOR)&nbsp;&nbsp;&nbsp;- Simulate old 2-strip and 3-strip technicolor films.  
[XYZ2RGB](#XYZ2RGB)&nbsp;&nbsp;&nbsp;- Convert XYZ colorspace to RGB.  
[YUV2RGB](#YUV2RGB)&nbsp;&nbsp;&nbsp;- Convert Y'UV (PAL) , YCbCr or YIQ (NTSC) Colorspace to RGB.  
[YXY2RGB](#YXY2RGB)&nbsp;&nbsp;&nbsp;- Convert Yxy colorspace to RGB.  




## Blend
[BLEND](#BLEND)&nbsp;&nbsp;&nbsp;- Blend - Mix the first-channel with the 2nd-channel by an amount given by 3th Input.  
[BLEND3](#BLEND3)&nbsp;&nbsp;&nbsp;- Blend 3 - Mix the 3-first-channels with the 2nd-3-channels by an amount given by 7th Input.  
[MIX2](#MIX2)&nbsp;&nbsp;&nbsp;- Mix 2 channels.  
[MIX2W](#MIX2W)&nbsp;&nbsp;&nbsp;- Mix 2 inputs (1-2) by 2 weights (3-4).  
[MIX2X3](#MIX2X3)&nbsp;&nbsp;&nbsp;- Mix 6 channels 2 by 2 same way as MIX2 (First 3 Inputs as RGB-1 and 2nd 3 Inputs as RGB-2).  
[MIX3](#MIX3)&nbsp;&nbsp;&nbsp;- Mix 3 channels.  
[MIX3W](#MIX3W)&nbsp;&nbsp;&nbsp;- Mix 3 inputs (1-2-3) by 3 weights (4-5-6).  




## Resize
[CAIR](#CAIR)&nbsp;&nbsp;&nbsp;- Content Aware Image Resize.  Seam Carving algorithm (Experimental).  
[CROP](#CROP)&nbsp;&nbsp;&nbsp;- Crop Image (Use Carefully, watch out 2D connections sizes).  
[EXTENT](#EXTENT)&nbsp;&nbsp;&nbsp;- Extent Canvas.  
[EXTENT3](#EXTENT3)&nbsp;&nbsp;&nbsp;- Enlarge Canvas.  
[EXTENT4](#EXTENT4)&nbsp;&nbsp;&nbsp;- Enlarge Canvas.  
[SIZE2X](#SIZE2X)&nbsp;&nbsp;&nbsp;- Resize Width and Height by 2X.  
[SIZEHALF](#SIZEHALF)&nbsp;&nbsp;&nbsp;- Resize Width and Height by Half.  




## Threshold
[LOCALOTSU](#LOCALOTSU)&nbsp;&nbsp;&nbsp;- Experimental Local Nobuyuki Otsu Multi-level Thresholding (Faster with Bigger Radius since Thresholds are interpolated).  
[LOCALTHR](#LOCALTHR)&nbsp;&nbsp;&nbsp;- Local Threshold (Imocha Singh).  
[OTSU](#OTSU)&nbsp;&nbsp;&nbsp;- Nobuyuki Otsu Multi-level Thresholding.  
[SAUVOLA](#SAUVOLA)&nbsp;&nbsp;&nbsp;- Sauvola Thresholding (Global or Local).  
[SOFTTHRSH](#SOFTTHRSH)&nbsp;&nbsp;&nbsp;- 'Cut' values between thresholds  ( Soft Thresholding ).  
[SOFTTHRSH3](#SOFTTHRSH3)&nbsp;&nbsp;&nbsp;- 'Cut' values between thresholds  ( Soft Thresholding ) (3 Channels).  




## Blur
[BILAOA](#BILAOA)&nbsp;&nbsp;&nbsp;- Orientation-Aligned Bilateral Filter  (WIP).  
[BILAOAEX](#BILAOAEX)&nbsp;&nbsp;&nbsp;- Extended Orientation-Aligned Bilateral Filter  (WIP).  
[BILATERAL](#BILATERAL)&nbsp;&nbsp;&nbsp;- Edge preserving smoothing filter.  
[BLUR](#BLUR)&nbsp;&nbsp;&nbsp;- Gaussian/Box Blur.  
[BLUR3](#BLUR3)&nbsp;&nbsp;&nbsp;- 3 Channels Gaussian/Box Blur.  
[FASTEPS](#FASTEPS)&nbsp;&nbsp;&nbsp;- Fast Edge preserving Smoothing. IIR (Recursive).  
[FASTEPS3](#FASTEPS3)&nbsp;&nbsp;&nbsp;- Fast Edge preserving Smoothing. IIR (Recursive).  
[KUWAHARA](#KUWAHARA)&nbsp;&nbsp;&nbsp;- Non-linear smoothing filter that preserves edges.  
[KUWANISO](#KUWANISO)&nbsp;&nbsp;&nbsp;- Anisotropic Kuwahara.  
[MARCHINGS](#MARCHINGS)&nbsp;&nbsp;&nbsp;- Experimental Marching Squares.  
[MEDIAN](#MEDIAN)&nbsp;&nbsp;&nbsp;- Median Filter.  
[MEDIAN3](#MEDIAN3)&nbsp;&nbsp;&nbsp;- Median Filter on 3 channels.  
[MTBLUR](#MTBLUR)&nbsp;&nbsp;&nbsp;- Motion BLUR (1 channel).  
[MTBLUR3](#MTBLUR3)&nbsp;&nbsp;&nbsp;- Motion BLUR 3 channels.  
[PAINT](#PAINT)&nbsp;&nbsp;&nbsp;- Set first 2  Input as Outputs of FLOW, and 3th as Source to 'paint' to.  
[SHAPEBLUR](#SHAPEBLUR)&nbsp;&nbsp;&nbsp;- Blur using shapes like Circle Square Hexagon ecc.  
[SHAPEBLUR3](#SHAPEBLUR3)&nbsp;&nbsp;&nbsp;- Blur using shapes like Circle Square Hexagon ecc on 3 channels.  
[SNN](#SNN)&nbsp;&nbsp;&nbsp;- Symmetric Nearest Neighbour (Edge Preserving Smoothing).  
[SNN3](#SNN3)&nbsp;&nbsp;&nbsp;- RGB Symmetric Nearest Neighbour (Edge Preserving Smoothing).  
[SPINBLUR](#SPINBLUR)&nbsp;&nbsp;&nbsp;- Spin Blur.  
[SPINBLUR3](#SPINBLUR3)&nbsp;&nbsp;&nbsp;- Spin Blur (3 channels).  
[THRBLUR](#THRBLUR)&nbsp;&nbsp;&nbsp;- Threshold Gaussian Blur.  
[THRBLUR3](#THRBLUR3)&nbsp;&nbsp;&nbsp;- Threshold Gaussian Blur, 3 channels.  
[TILTSHIFT](#TILTSHIFT)&nbsp;&nbsp;&nbsp;- Fake Miniature - ToyEffect - Good with 'Panoramas' Pictures.  
[VMOTIONBLUR](#VMOTIONBLUR)&nbsp;&nbsp;&nbsp;- Video Motion blur. Use only with videos frames.  
[ZMBLUR](#ZMBLUR)&nbsp;&nbsp;&nbsp;- ZOOM BLUR (1 channel).  
[ZMBLUR3](#ZMBLUR3)&nbsp;&nbsp;&nbsp;- ZOOM BLUR 3 channels.  




## Misc
[DRAWTEXT](#DRAWTEXT)&nbsp;&nbsp;&nbsp;- Basic Text Drawer.  
[FLOW](#FLOW)&nbsp;&nbsp;&nbsp;- Calc Gradient Flow - Outputs 1-Magnitude, 2-Angle (Range 0-1).  
[HUE-HARM](#HUE-HARM)&nbsp;&nbsp;&nbsp;- HUE Harmonizer (Input 1 = HUE, Input 2 = Saturation).  
[LENS](#LENS)&nbsp;&nbsp;&nbsp;- Camera Distorsion.  
[MAGNIFIER](#MAGNIFIER)&nbsp;&nbsp;&nbsp;- Magnifier Glass.  
[PLASTICWRAP](#PLASTICWRAP)&nbsp;&nbsp;&nbsp;- Plastic Wrap Effect.  
[SKIN](#SKIN)&nbsp;&nbsp;&nbsp;- Skin tone adjust  (WIP).  
[SPHERE](#SPHERE)&nbsp;&nbsp;&nbsp;- From flat picture to sphere (WIP).  
[STRAIGHTEN](#STRAIGHTEN)&nbsp;&nbsp;&nbsp;- Auto Straighten ( Rotate along horizon ) WIP...  
[VSPLIT](#VSPLIT)&nbsp;&nbsp;&nbsp;- Split Before and after (Useful for Videos).  




## Art
[FRACTALIZE](#FRACTALIZE)&nbsp;&nbsp;&nbsp;- Experimental picture to fractal.  
[MOSAIC](#MOSAIC)&nbsp;&nbsp;&nbsp;- WIP.  
[NNART](#NNART)&nbsp;&nbsp;&nbsp;- Experimental Neural network reconstruction  (SLOW!).  
[OILPAINT](#OILPAINT)&nbsp;&nbsp;&nbsp;- Oil Painting classic effect.  
[OILPAINT3](#OILPAINT3)&nbsp;&nbsp;&nbsp;- Oil Painting classic effect (3Channels).  
[PENCIL](#PENCIL)&nbsp;&nbsp;&nbsp;- Pencil Drawing    (Still Developing).  
[PHOTOMOSAIC](#PHOTOMOSAIC)&nbsp;&nbsp;&nbsp;- WIP DO NOT USE !!!! Tile Photo Mosaic Artwork   (WIP).  
[PIXELATE](#PIXELATE)&nbsp;&nbsp;&nbsp;- Pixelate.  
[PUZZLE](#PUZZLE)&nbsp;&nbsp;&nbsp;- Jigsaw Puzzle.  
[Q-BERTIFY](#Q-BERTIFY)&nbsp;&nbsp;&nbsp;- Q-Bert effect.  
[SKETCH](#SKETCH)&nbsp;&nbsp;&nbsp;- Sketch style Abstraction on RGB channels.  
[STIPPLE2](#STIPPLE2)&nbsp;&nbsp;&nbsp;- Stipple effect. WIP. To use only with video frames.  
[STIPPLING](#STIPPLING)&nbsp;&nbsp;&nbsp;- Stippling (static) based on Poisson disc distribution.  
[STIPPLING2](#STIPPLING2)&nbsp;&nbsp;&nbsp;- Stippling (voronoi based). Very good !.  
[VORONOI](#VORONOI)&nbsp;&nbsp;&nbsp;- Experimental Voronoi Tassellation.  
[XCHORD](#XCHORD)&nbsp;&nbsp;&nbsp;- 'Chord Effect'.  
[XFRACT](#XFRACT)&nbsp;&nbsp;&nbsp;- Do NOT Use WIP!!!.  
[XMESH](#XMESH)&nbsp;&nbsp;&nbsp;- Creates a Mesh by selecting the most relevant points and drawing them according to proximity.  
[XPAINTER](#XPAINTER)&nbsp;&nbsp;&nbsp;- Painter Effect.  
[XPAINTER2](#XPAINTER2)&nbsp;&nbsp;&nbsp;- Painter Effect (2nd).  
[XPENCIL](#XPENCIL)&nbsp;&nbsp;&nbsp;- Experimental Pencil.  
[XPENCIL2](#XPENCIL2)&nbsp;&nbsp;&nbsp;- Artistic Pencil effect.  
[XPOIS](#XPOIS)&nbsp;&nbsp;&nbsp;- Experimental Pois Art.  
[XSCRIBBLE](#XSCRIBBLE)&nbsp;&nbsp;&nbsp;- 'Messy curves draw effect'.  
[XSTROKES](#XSTROKES)&nbsp;&nbsp;&nbsp;- Experimental Art-Draw Strokes.  
[ZDEFORM](#ZDEFORM)&nbsp;&nbsp;&nbsp;- Experimental deformation.  
[ZMOTION](#ZMOTION)&nbsp;&nbsp;&nbsp;- Experimental Motion.  




## Histogram
[HISTOEQU.](#HISTOEQU.)&nbsp;&nbsp;&nbsp;- HISTOGRAM Equalization. (CLHE - Contrast Limited Histogram Equalization).  
[HISTOMATCH](#HISTOMATCH)&nbsp;&nbsp;&nbsp;- Histogram Matching - Change Input1 to match Input2 Histogram.  
[LOCALHE](#LOCALHE)&nbsp;&nbsp;&nbsp;- Local Histogram Equalization   (CLAHE - Contrast Limited Adaptive Histogram Equalization).  
[LOCALHE3](#LOCALHE3)&nbsp;&nbsp;&nbsp;- 3 channels Local Histogram Equalization   (CLAHE - Contrast Limited Adaptive Histogram Equalization).  
[LOCALHEII](#LOCALHEII)&nbsp;&nbsp;&nbsp;- Local Histogram Equalization[2]   (CLAHE - Contrast Limited Adaptive Histogram Equalization) for each pixel.  
[STRETCH](#STRETCH)&nbsp;&nbsp;&nbsp;- Histogram Contrast Stretch.  
[STRETCH3](#STRETCH3)&nbsp;&nbsp;&nbsp;- Histogram Contrast Stretch (3 channels).  




## Contrast
[ACE](#ACE)&nbsp;&nbsp;&nbsp;- Adaptive Contrast Enhancement.  
[ADV.LC](#ADV.LC)&nbsp;&nbsp;&nbsp;- Advanced Local Contrast (Still developing.. ).  
[COLORCONTRAST](#COLORCONTRAST)&nbsp;&nbsp;&nbsp;- Color Contrast:   Make Lighter choosen hue and darker complementary hue (inspired by Luminar).  
[LCN](#LCN)&nbsp;&nbsp;&nbsp;- (Local) Contrast Normalization  - Set Radius to 0 to do a Global Contrast Normalization.  
[LCONTRAST](#LCONTRAST)&nbsp;&nbsp;&nbsp;- Set Radius.  
[VRACE](#VRACE)&nbsp;&nbsp;&nbsp;- Variable Radius Adaptive Contrast Enhancement.  
[VRCLAHE](#VRCLAHE)&nbsp;&nbsp;&nbsp;- Variable Radius CLAHE (a sort of Fake HDR) - Very slow, since for each pixel is done a Contrast Limited Histogram Equalization using its pixel neighbour window.  
[VRLCN](#VRLCN)&nbsp;&nbsp;&nbsp;- Variable Radius Local Contrast Normalization (WIP).  




## Mapping
[CUBICBEZIER](#CUBICBEZIER)&nbsp;&nbsp;&nbsp;- CubicBezier through 2 given points.  
[CURVE](#CURVE)&nbsp;&nbsp;&nbsp;- Simple 5Points Spline Curve transformation (X at every 1/4).  
[CURVE9](#CURVE9)&nbsp;&nbsp;&nbsp;- Simple 9Points Spline Curve transformation (X at every 1/8).  
[GAMMA](#GAMMA)&nbsp;&nbsp;&nbsp;- Forward / Inverse Gamma Correction.  
[GAMMA3](#GAMMA3)&nbsp;&nbsp;&nbsp;- RGB Forward / Inverse Gamma Correction.  
[LOCALMAP](#LOCALMAP)&nbsp;&nbsp;&nbsp;- Local Map range using Input Min and Max range values mapped to New Min and New Max Values.   [0 - 100] = NORMALIZE     (Output not Clamped).  
[LOCALNORM](#LOCALNORM)&nbsp;&nbsp;&nbsp;- Change Local mean and variance to defined values.  
[MAP](#MAP)&nbsp;&nbsp;&nbsp;- Map range using Input Min-Max range values mapped to New Min and New Max Values.   [0 - 100] = NORMALIZE   (Output not Clamped).  
[MAP3](#MAP3)&nbsp;&nbsp;&nbsp;- Map range using Input Min and Max range values mapped to New Min and New Max Values.    [0 - 100] = NORMALIZE    (Output not Clamped).  
[NORMALIZE](#NORMALIZE)&nbsp;&nbsp;&nbsp;- Image Normalization: Change global mean and variance to defined values.  
[NORMALIZE3](#NORMALIZE3)&nbsp;&nbsp;&nbsp;- Image Normalization: Change 3Channels global mean and variance to defined values.  
[NRMLZD.VEC](#NRMLZD.VEC)&nbsp;&nbsp;&nbsp;- 'Vector' Normalization.  
[TONEMAP](#TONEMAP)&nbsp;&nbsp;&nbsp;- Tone Mapping Single channel (Use ToneMap3 for all RGB channels).  
[TONEMAP3](#TONEMAP3)&nbsp;&nbsp;&nbsp;- Tone Mapping (3 channels).  
[WHITEBAL.](#WHITEBAL.)&nbsp;&nbsp;&nbsp;- WhiteBalance using Gray-World assumption.  




## Math
[ABS](#ABS)&nbsp;&nbsp;&nbsp;- Absoulte Values.  
[ABS3](#ABS3)&nbsp;&nbsp;&nbsp;- Absoulte Values (3 channels).  
[ADD](#ADD)&nbsp;&nbsp;&nbsp;- Add a constant Value to Input.  
[ADD3](#ADD3)&nbsp;&nbsp;&nbsp;- Add/Sub RGB Values  (it can be used even with other channels types).  
[CLAMP](#CLAMP)&nbsp;&nbsp;&nbsp;- Clamp between 2 values.  
[CLAMP01](#CLAMP01)&nbsp;&nbsp;&nbsp;- Clamp channel values between 0 and 1 - The Outputs of some modules can be outside of 0-1 range.  
[CLAMP3](#CLAMP3)&nbsp;&nbsp;&nbsp;- Clamp between 2 values (3 Channels).  
[COLORMATRIX](#COLORMATRIX)&nbsp;&nbsp;&nbsp;- Color Matrix.  
[DCT](#DCT)&nbsp;&nbsp;&nbsp;- Pure Discrete Cosine Transform.  
[EXP-LOG](#EXP-LOG)&nbsp;&nbsp;&nbsp;- Perform Exp() or Log() function. More precisely: EXP=(Exp(X)-1)/(Exp(1)-1), LOG=Log(X*(Exp(1)-1)+1).  
[FORMULA](#FORMULA)&nbsp;&nbsp;&nbsp;- Formula - Custom Formula ...  
[FORMULA2](#FORMULA2)&nbsp;&nbsp;&nbsp;- Formula2 - 2 inputs Custom Formula ...  
[FORMULA3](#FORMULA3)&nbsp;&nbsp;&nbsp;- Formula3 - 3 inputs Custom Formula ...  
[FORMURGB](#FORMURGB)&nbsp;&nbsp;&nbsp;- FormulaRGB - 3 inputs 3 Outputs Custom Formulas.  
[GAIN](#GAIN)&nbsp;&nbsp;&nbsp;- Inigo Quilez Gain.  
[GAIN3](#GAIN3)&nbsp;&nbsp;&nbsp;- Inigo Quilez Gain (3 Channels).  
[IDCT](#IDCT)&nbsp;&nbsp;&nbsp;- Pure Inverse Discrete Cosine Transform.  
[INVERT](#INVERT)&nbsp;&nbsp;&nbsp;- Invert a channel: Output = 1 - Input.  
[INVERT3](#INVERT3)&nbsp;&nbsp;&nbsp;- Invert 3 channels: Output = 1 - Input.  
[LOCALGAIN](#LOCALGAIN)&nbsp;&nbsp;&nbsp;- Local (Inigo Quilez) Gain.  
[LOCALGAIN3](#LOCALGAIN3)&nbsp;&nbsp;&nbsp;- Local (Inigo Quilez) Gain   (3 Channels).  
[MEAN](#MEAN)&nbsp;&nbsp;&nbsp;- Arithmetic Harmonic Contraharmonic and Geometric mean.  
[MEAN3](#MEAN3)&nbsp;&nbsp;&nbsp;- Arithmetic Harmonic Contraharmonic and Geometric mean.  
[MUL](#MUL)&nbsp;&nbsp;&nbsp;- multiply by a Value (base 0.5 means an X shift by -0.5).  
[MUL3](#MUL3)&nbsp;&nbsp;&nbsp;- multiply 3 channels by a Value (base 0.5 means an X shift by -0.5).  
[POW](#POW)&nbsp;&nbsp;&nbsp;- Standard Power.  
[POW3](#POW3)&nbsp;&nbsp;&nbsp;- Standard Power on 3 Channels.  
[POWEX](#POWEX)&nbsp;&nbsp;&nbsp;- high values decrease contrast, Low Values Increase Contrast - Special Kind of Power function (see PDF).  
[POWEX3](#POWEX3)&nbsp;&nbsp;&nbsp;- high values decrease contrast, Low Values Increase Contrast - Special Kind of Power function (see PDF).  
[SMOOTHMM](#SMOOTHMM)&nbsp;&nbsp;&nbsp;- Smooth Min/Max.  
[SMOOTHSTP](#SMOOTHSTP)&nbsp;&nbsp;&nbsp;- Smooth Step (Threshold).  
[STDDEV](#STDDEV)&nbsp;&nbsp;&nbsp;- Standard Deviation.  
[STDDEV3](#STDDEV3)&nbsp;&nbsp;&nbsp;- Standard Deviation 3.  
[VALUE](#VALUE)&nbsp;&nbsp;&nbsp;- A constant Value (No input, only 1 output).  
[VALUE3](#VALUE3)&nbsp;&nbsp;&nbsp;- 3 constant Values (No input, only 3 outputs).  




## Quantize
[K-MEAN1D](#K-MEAN1D)&nbsp;&nbsp;&nbsp;- Set N of Clusters.  
[K-MEAN2D](#K-MEAN2D)&nbsp;&nbsp;&nbsp;- Set N of Clusters.  
[K-MEAN3D](#K-MEAN3D)&nbsp;&nbsp;&nbsp;- Set N of Clusters.  
[QUANTGNG3](#QUANTGNG3)&nbsp;&nbsp;&nbsp;- Growning Neural Gas Quantization.  
[QUANTIZE](#QUANTIZE)&nbsp;&nbsp;&nbsp;- Simple quantization.  




## Uncategorized
[8COLORS](#8COLORS)&nbsp;&nbsp;&nbsp;- Retro 8Colors style.  
[AUS](#AUS)&nbsp;&nbsp;&nbsp;- developing/testing pourpose  WIP! DO NOT USE!.  
[BCS](#BCS)&nbsp;&nbsp;&nbsp;- Brightness Contrast Saturation  (RGB).  
[BORDERS](#BORDERS)&nbsp;&nbsp;&nbsp;- Darker Borders /  Vignetting.  
[CANNYEDGE](#CANNYEDGE)&nbsp;&nbsp;&nbsp;- Canny Edge Detector (WIP).  
[CARTMEV2](#CARTMEV2)&nbsp;&nbsp;&nbsp;- perform an Effect similar to LC (but separable) taken from an old program.  
[CHROMAK](#CHROMAK)&nbsp;&nbsp;&nbsp;- Chromakey Blend (1st 3 inputs: Main Image, Last 3 Input: BackGround Image)  (The replacement is based on RGB-replace Hue).  
[CORNERS](#CORNERS)&nbsp;&nbsp;&nbsp;- SUSAN corners detection.  
[DCT-BP](#DCT-BP)&nbsp;&nbsp;&nbsp;- EXPERIMENTAL Discrete Cosine Transform Band Pass.  
[DCTEQU](#DCTEQU)&nbsp;&nbsp;&nbsp;- Discrete Cosine Transform Equalizer.  
[DCTFX](#DCTFX)&nbsp;&nbsp;&nbsp;- EXPERIMENTAL Discrete Cosine Transform FX.  
[DIFFUSION](#DIFFUSION)&nbsp;&nbsp;&nbsp;- Iso/Anisotropic Diffusion.  
[DISPARITY](#DISPARITY)&nbsp;&nbsp;&nbsp;- Disparity Map WIP.  
[DISTORTION](#DISTORTION)&nbsp;&nbsp;&nbsp;- DISTORT, a set of spatial Deform algorithm (Rotate Too).  
[DITHERING](#DITHERING)&nbsp;&nbsp;&nbsp;- Error Diffusion Dithering.  
[DOG](#DOG)&nbsp;&nbsp;&nbsp;- Difference of Gaussians  (R2=R*2).  
[DOGBYF](#DOGBYF)&nbsp;&nbsp;&nbsp;- Flow based DoG (Difference of Gaussians).  
[DROSTE](#DROSTE)&nbsp;&nbsp;&nbsp;- WIP! Effect of a picture recursively appearing within itself, in a place where a similar picture would realistically be expected to appear.  
[EDGES](#EDGES)&nbsp;&nbsp;&nbsp;- Edges detector (Sobel Magnitude).  
[EXPER1](#EXPER1)&nbsp;&nbsp;&nbsp;- DO NOT USE!!! WIP.  
[FAKEHDR](#FAKEHDR)&nbsp;&nbsp;&nbsp;- HDR tone Mapping. VERY SLOW. Deprecated. Instead use 'tonemap' module.  
[FAKEHDR2](#FAKEHDR2)&nbsp;&nbsp;&nbsp;- Fake HDR2 Experimental  DEPRECATED:  use 'tonemap' module instread.  
[FAKEHDR3](#FAKEHDR3)&nbsp;&nbsp;&nbsp;- Fake Hdr Durand (Known as ToneMap Durand)  DEPRECATED:  use 'tonemap' module instread.  
[FFTTEST](#FFTTEST)&nbsp;&nbsp;&nbsp;- EXPERIMENTAL fft Not Ready!.  
[FLIP](#FLIP)&nbsp;&nbsp;&nbsp;- Horizontal Vertical & Both Flip/Mirror.  
[FLIP3](#FLIP3)&nbsp;&nbsp;&nbsp;- Horizontal Vertical & Both Flip/Mirror.  
[FLOW2](#FLOW2)&nbsp;&nbsp;&nbsp;- Calc Gradient Flow - Outputs 1-Magnitude, 2-Angle (Range 0-1).  
[FLOWEX](#FLOWEX)&nbsp;&nbsp;&nbsp;- EXPERIMENTAL DO NOT USE ! Extended FLOW.  
[GLASS](#GLASS)&nbsp;&nbsp;&nbsp;- Glass effect (1 Channel).  
[GLASS3](#GLASS3)&nbsp;&nbsp;&nbsp;- Glass effect (3 Channels).  
[GLOW](#GLOW)&nbsp;&nbsp;&nbsp;- Glow Effect [Look projects 'Glow Constructed...' ] (also colled specular Bloom).  
[HALFTONE](#HALFTONE)&nbsp;&nbsp;&nbsp;- Halftone.  
[HATCHING](#HATCHING)&nbsp;&nbsp;&nbsp;- Hatching-Stipple  - Still developing.  
[HAZE](#HAZE)&nbsp;&nbsp;&nbsp;- Create Haze.  
[HEATMAP](#HEATMAP)&nbsp;&nbsp;&nbsp;- Garyscale to HeatMap.  
[HMAPD](#HMAPD)&nbsp;&nbsp;&nbsp;- Height Map Deform. Deform by Heightmap (4th input as heightmap).  
[LCD-DISP.](#LCD-DISP.)&nbsp;&nbsp;&nbsp;- LCD Display Effect.  
[MORPHO](#MORPHO)&nbsp;&nbsp;&nbsp;- Morphology.  
[NOISE](#NOISE)&nbsp;&nbsp;&nbsp;- NOISE - Fractional Brownian Motion.  
[NOISE2](#NOISE2)&nbsp;&nbsp;&nbsp;- Noise 2nd -  Generate Noise tweaking 3 layers parameter.  
[NOISER](#NOISER)&nbsp;&nbsp;&nbsp;- Spatial Deform by Noise (Fractional Brownian Motion).  
[OFFSET](#OFFSET)&nbsp;&nbsp;&nbsp;- Horizontal Vertical Offset.  
[OFFSET3](#OFFSET3)&nbsp;&nbsp;&nbsp;- Horizontal vertical Offset.  
[PALETTIZE](#PALETTIZE)&nbsp;&nbsp;&nbsp;- Single channel to RGB Palette using Cos functions.  
[PYRAMIDD](#PYRAMIDD)&nbsp;&nbsp;&nbsp;- Pyramid Based Level-Details Enhancement / Reduction.  
[PYRAMRGB](#PYRAMRGB)&nbsp;&nbsp;&nbsp;- Pyramid Based Level-Details Enhancement / Reduction.  
[RAMP](#RAMP)&nbsp;&nbsp;&nbsp;- Gradient Ramp.  
[RENDER](#RENDER)&nbsp;&nbsp;&nbsp;- Draw 2nd channel (Foreground) to the 1st Input (Background) at a given position and size.  
[RENDER3](#RENDER3)&nbsp;&nbsp;&nbsp;- Draw 2nd triplet of inputs (Foreground) to the 1st triplet (Background) at a given position and size.  
[RENDER3EX](#RENDER3EX)&nbsp;&nbsp;&nbsp;- Draw 2nd triplet of inputs (Foreground) to the 1st triplet (Background) at given 4 CORNERS position.  
[RENDEREX](#RENDEREX)&nbsp;&nbsp;&nbsp;- Draw 2nd channel (Foreground) to the 1st Input (Background) at given 4 CORNERS position.  
[RGBSCREEN](#RGBSCREEN)&nbsp;&nbsp;&nbsp;- RGB screen effect NOT Ready|.  
[SATURATION](#SATURATION)&nbsp;&nbsp;&nbsp;- Adjust a color saturation separately in each color (R G B).  
[SCRATCHES](#SCRATCHES)&nbsp;&nbsp;&nbsp;- Scratches. to Simulate old film.  
[SEPIA](#SEPIA)&nbsp;&nbsp;&nbsp;- Sepia - Vintage.  
[SEPIAGRAY](#SEPIAGRAY)&nbsp;&nbsp;&nbsp;- Sepia - Vintage Starting from GrayScale Image.  
[SHIFT](#SHIFT)&nbsp;&nbsp;&nbsp;- 'Shift' left/right - Very useful to HUE shift.  
[SHOCK](#SHOCK)&nbsp;&nbsp;&nbsp;- Shock filter ...  Still Developing.  
[SKELETON](#SKELETON)&nbsp;&nbsp;&nbsp;- 'Skeletonize'.  
[SOLARIZE](#SOLARIZE)&nbsp;&nbsp;&nbsp;- Classic Solarize effect (1 channel).  
[SOLARIZE3](#SOLARIZE3)&nbsp;&nbsp;&nbsp;- Classic Solarize effect (3 channels).  
[SORTING](#SORTING)&nbsp;&nbsp;&nbsp;- Pixel Sorting.  
[SPLIT](#SPLIT)&nbsp;&nbsp;&nbsp;- Vertical/Horizontal Half Split (Useful for Stereo Images).  
[SPLIT3](#SPLIT3)&nbsp;&nbsp;&nbsp;- Vertical/Horizontal Half Split (Useful for Stereo Images).  
[STEREO](#STEREO)&nbsp;&nbsp;&nbsp;- Stereo Anaglyph.  
[STIPPLE](#STIPPLE)&nbsp;&nbsp;&nbsp;- Stipple effect. Most for Videos. For static Stippling use 'Stippling' module.  
[TEMPER.](#TEMPER.)&nbsp;&nbsp;&nbsp;- Temperature and tint.  
[THINNING](#THINNING)&nbsp;&nbsp;&nbsp;- Zhang Suen Thinning (Usually it't better to apply Otsu thresholding before) [Similar to Skeleton-Module].  
[TILEFY](#TILEFY)&nbsp;&nbsp;&nbsp;- Create a texture repetition  DO NOT USE !!! (WRONG).  
[TRACE](#TRACE)&nbsp;&nbsp;&nbsp;- Trace WIP - Still developing!.  
[USM](#USM)&nbsp;&nbsp;&nbsp;- Unsharp Mask.  
[VIBRANCE](#VIBRANCE)&nbsp;&nbsp;&nbsp;- Vibrance.  
[VOPTICALFLOW](#VOPTICALFLOW)&nbsp;&nbsp;&nbsp;- Experimental Video frames optical flow (WIP).  
[WATERMAP](#WATERMAP)&nbsp;&nbsp;&nbsp;- Water Height Map , to use as input for HMD (HeightMap Deformer).  


&nbsp;
### ![Image](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/000.jpg)&nbsp;&nbsp;&nbsp;INPUT
*The Loaded Picture.*  
This is the Input Picture resized by current resize settings.  


Inputs: **0**  
Outputs: **3**&nbsp;&nbsp;&nbsp;red &nbsp;&nbsp;&nbsp;green &nbsp;&nbsp;&nbsp;blue   
&nbsp;
### ![Image](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/060.jpg)&nbsp;&nbsp;&nbsp;INPUT2
*Secondary support Input picture.*  
With this you can mix and include any ''secondary'' picture you want in image manipulation.
It will be resized to Main input picture size.  
&nbsp;&nbsp;&nbsp;__Parameters (1):__
* File Path&nbsp;&nbsp;&nbsp;Default 0


Inputs: **0**  
Outputs: **4**&nbsp;&nbsp;&nbsp;R&nbsp;&nbsp;&nbsp;G&nbsp;&nbsp;&nbsp;B&nbsp;&nbsp;&nbsp;Alpha  
&nbsp;
### ![Image](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/182.jpg)&nbsp;&nbsp;&nbsp;INPUTA
*The Loaded Picture with Alpha Channel.*  
This is the Input Picture resized by current resize settings.  


Inputs: **0**  
Outputs: **4**&nbsp;&nbsp;&nbsp;red &nbsp;&nbsp;&nbsp;green &nbsp;&nbsp;&nbsp;blue &nbsp;&nbsp;&nbsp;Alpha   
&nbsp;
### ![Image](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/001.jpg)&nbsp;&nbsp;&nbsp;OUTPUT
*The Output (saved as Jpg Picture). If you need Alpha channel use PNGout Module.*  
This is the Output Picture result that will be saved in OUT folder in Jpg format.  If Alpha channel is needed instead of this Module use PNGout Module.  


Inputs: **3**&nbsp;&nbsp;&nbsp;red &nbsp;&nbsp;&nbsp;green &nbsp;&nbsp;&nbsp;blue   
Outputs: **0**  
&nbsp;
### ![Image](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/115.jpg)&nbsp;&nbsp;&nbsp;PNGOUT
*Save as PNG.*  
This is the Output Picture result that will be saved in OUT folder in PNG format.  


Inputs: **4**&nbsp;&nbsp;&nbsp;red &nbsp;&nbsp;&nbsp;green &nbsp;&nbsp;&nbsp;blue &nbsp;&nbsp;&nbsp;Alpha   
Outputs: **0**  
&nbsp;
### ![Image](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/161.jpg)&nbsp;&nbsp;&nbsp;CHROMA
*Chromaticity Space, No Intensity information. (Also called Normalized RGBs).*  
.  


Inputs: **3**&nbsp;&nbsp;&nbsp;R&nbsp;&nbsp;&nbsp;G&nbsp;&nbsp;&nbsp;B  
Outputs: **3**&nbsp;&nbsp;&nbsp;cR&nbsp;&nbsp;&nbsp;cG&nbsp;&nbsp;&nbsp;cB  
&nbsp;
### ![Image](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/170.jpg)&nbsp;&nbsp;&nbsp;CMYK2RGB
*Convert CMYK (Cyan, Magenta, Yellow, Black) colorspace to RGB.*  
.  


Inputs: **4**&nbsp;&nbsp;&nbsp;Cyan&nbsp;&nbsp;&nbsp;Magenta&nbsp;&nbsp;&nbsp;Yellow&nbsp;&nbsp;&nbsp;Black  
Outputs: **3**&nbsp;&nbsp;&nbsp;red&nbsp;&nbsp;&nbsp;green&nbsp;&nbsp;&nbsp;blue  
&nbsp;
### ![Image](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/026.jpg)&nbsp;&nbsp;&nbsp;HCY2RGB
*Convert HCY (hue-chroma-Luma) colorspace to RGB Color space.*  
The HCY colorspace is similar to HSL. http://www.chilliant.com/rgb2hsv.html    http://chilliant.blogspot.it/2012/08/rgbhcy-in-hlsl.html.  


Inputs: **3**&nbsp;&nbsp;&nbsp;Hue&nbsp;&nbsp;&nbsp;Chroma/Saturation&nbsp;&nbsp;&nbsp;Y Luma  
Outputs: **3**&nbsp;&nbsp;&nbsp;red&nbsp;&nbsp;&nbsp;green&nbsp;&nbsp;&nbsp;blue  
&nbsp;
### ![Image](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/066.jpg)&nbsp;&nbsp;&nbsp;HSL2RGB
*Convert HSL (Hue, Saturation, Luminance) to RGB colorspace with Standard HSL, quasimondo.com ,  'Darel Rex Finley HSP' algorithm HSV or HCL.*  
.  
&nbsp;&nbsp;&nbsp;__Parameters (1):__
* Algorithm    :&nbsp;&nbsp;&nbsp;Default 1
  * Quasimondo
  * Standard(HSL)
  * HSP
  * HSV
  * HCL


Inputs: **3**&nbsp;&nbsp;&nbsp;Hue&nbsp;&nbsp;&nbsp;Saturation&nbsp;&nbsp;&nbsp;Luma  
Outputs: **3**&nbsp;&nbsp;&nbsp;red&nbsp;&nbsp;&nbsp;green&nbsp;&nbsp;&nbsp;blue  
&nbsp;
### ![Image](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/003.jpg)&nbsp;&nbsp;&nbsp;LAB2RGB
*Convert Lab colorspace to RGB Color space.*  
This apply to standard (CIE)Lab colorspace the RGB Colorspace conversion.  


Inputs: **3**&nbsp;&nbsp;&nbsp;L&nbsp;&nbsp;&nbsp;a&nbsp;&nbsp;&nbsp;b  
Outputs: **3**&nbsp;&nbsp;&nbsp;red &nbsp;&nbsp;&nbsp;green &nbsp;&nbsp;&nbsp;blue   
&nbsp;
### ![Image](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/222.jpg)&nbsp;&nbsp;&nbsp;LCH2RGB
*Convert Cie Lch colorspace to RGB Color space.*  
.  


Inputs: **3**&nbsp;&nbsp;&nbsp;L &nbsp;&nbsp;&nbsp;c &nbsp;&nbsp;&nbsp;H   
Outputs: **3**&nbsp;&nbsp;&nbsp;red &nbsp;&nbsp;&nbsp;green &nbsp;&nbsp;&nbsp;blue   
&nbsp;
### ![Image](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/169.jpg)&nbsp;&nbsp;&nbsp;RGB2CMYK
*Convert RGB colorspace to CMYK (Cyan, Magenta, Yellow, Black).*  
.  


Inputs: **3**&nbsp;&nbsp;&nbsp;red&nbsp;&nbsp;&nbsp;green&nbsp;&nbsp;&nbsp;blue  
Outputs: **4**&nbsp;&nbsp;&nbsp;Cyan&nbsp;&nbsp;&nbsp;Magenta&nbsp;&nbsp;&nbsp;Yellow&nbsp;&nbsp;&nbsp;Black  
&nbsp;
### ![Image](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/025.jpg)&nbsp;&nbsp;&nbsp;RGB2HCY
*Convert RGB colorspace to HCY (hue-Chroma-Luma) Color space - For simplicity consider it as  HSL.*  
The HCY colorspace is similar to HSL. http://www.chilliant.com/rgb2hsv.html    http://chilliant.blogspot.it/2012/08/rgbhcy-in-hlsl.html.  


Inputs: **3**&nbsp;&nbsp;&nbsp;red&nbsp;&nbsp;&nbsp;green&nbsp;&nbsp;&nbsp;blue  
Outputs: **3**&nbsp;&nbsp;&nbsp;Hue&nbsp;&nbsp;&nbsp;Chroma/Saturation&nbsp;&nbsp;&nbsp;Y Luma  
&nbsp;
### ![Image](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/065.jpg)&nbsp;&nbsp;&nbsp;RGB2HSL
*Convert RGB colorspace to HSL (Hue, Saturation, Luminance) with Standard HSL, quasimondo.com , 'Darel Rex Finley HSP' algorithm HSV, or HCL.*  
.  
&nbsp;&nbsp;&nbsp;__Parameters (1):__
* Algorithm    :&nbsp;&nbsp;&nbsp;Default 1
  * Quasimondo
  * Standard(HSL)
  * HSP
  * HSV
  * HCL


Inputs: **3**&nbsp;&nbsp;&nbsp;red&nbsp;&nbsp;&nbsp;green&nbsp;&nbsp;&nbsp;blue  
Outputs: **3**&nbsp;&nbsp;&nbsp;Hue&nbsp;&nbsp;&nbsp;Saturation&nbsp;&nbsp;&nbsp;luminance  
&nbsp;
### ![Image](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/002.jpg)&nbsp;&nbsp;&nbsp;RGB2LAB
*Convert RGB colorspace to Lab Color space.*  
This apply to RGB colorspace the standard CieLab Colorspace conversion.  


Inputs: **3**&nbsp;&nbsp;&nbsp;red &nbsp;&nbsp;&nbsp;green &nbsp;&nbsp;&nbsp;blue   
Outputs: **3**&nbsp;&nbsp;&nbsp;L &nbsp;&nbsp;&nbsp;a &nbsp;&nbsp;&nbsp;b   
&nbsp;
### ![Image](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/221.jpg)&nbsp;&nbsp;&nbsp;RGB2LCH
*Convert RGB colorspace to Cie Lch Color space.*  
.  


Inputs: **3**&nbsp;&nbsp;&nbsp;red &nbsp;&nbsp;&nbsp;green &nbsp;&nbsp;&nbsp;blue   
Outputs: **3**&nbsp;&nbsp;&nbsp;L &nbsp;&nbsp;&nbsp;c &nbsp;&nbsp;&nbsp;H   
&nbsp;
### ![Image](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/090.jpg)&nbsp;&nbsp;&nbsp;RGB2XYZ
*Convert RGB colorspace to XYZ.*  
.  


Inputs: **3**&nbsp;&nbsp;&nbsp;red&nbsp;&nbsp;&nbsp;green&nbsp;&nbsp;&nbsp;blue  
Outputs: **3**&nbsp;&nbsp;&nbsp;X&nbsp;&nbsp;&nbsp;Y&nbsp;&nbsp;&nbsp;Z  
&nbsp;
### ![Image](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/094.jpg)&nbsp;&nbsp;&nbsp;RGB2YUV
*Convert RGB colorspace to Y'UV  Y(Luma)UV (PAL), YCbCr or YIQ (NTSC).*  
Convert RGB to YCbCr,  YUV and YIQ colorspaces. 
YCbCr - Very similar to YUV. See Wikipedia.
YUV - Is the PAL/European Standard for color television broadcasting. See Wikipedia.
YIQ - Is the NTSC Standard for color television broadcasting. I -> Blu/Red. Q -> Green/Magenta.  
&nbsp;&nbsp;&nbsp;__Parameters (1):__
* ColorSpace     :&nbsp;&nbsp;&nbsp;Default 1
  * YCbCr
  * YUV
  * YIQ


Inputs: **3**&nbsp;&nbsp;&nbsp;red&nbsp;&nbsp;&nbsp;green&nbsp;&nbsp;&nbsp;blue  
Outputs: **3**&nbsp;&nbsp;&nbsp;Y,Y,Y&nbsp;&nbsp;&nbsp;Cb,U,I&nbsp;&nbsp;&nbsp;Cr,V,Q  
&nbsp;
### ![Image](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/152.jpg)&nbsp;&nbsp;&nbsp;RGB2YXY
*Convert RGB colorspace to Yxy.*  
.  
&nbsp;&nbsp;&nbsp;__Parameters (1):__
* ColorSpace     :&nbsp;&nbsp;&nbsp;Default 0
  * Yxy
  * Yu'v'


Inputs: **3**&nbsp;&nbsp;&nbsp;red&nbsp;&nbsp;&nbsp;green&nbsp;&nbsp;&nbsp;blue  
Outputs: **3**&nbsp;&nbsp;&nbsp;Y&nbsp;&nbsp;&nbsp;X,u&nbsp;&nbsp;&nbsp;Y,v  
&nbsp;
### ![Image](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/204.jpg)&nbsp;&nbsp;&nbsp;TECHNICOLOR
*Simulate old 2-strip and 3-strip technicolor films.*  
.  
&nbsp;&nbsp;&nbsp;__Parameters (1):__
* Select Strip      :&nbsp;&nbsp;&nbsp;Default 0
  * 2-Strip
  * 3-Strip


Inputs: **3**&nbsp;&nbsp;&nbsp;[R] &nbsp;&nbsp;&nbsp;[G] &nbsp;&nbsp;&nbsp;[B]   
Outputs: **3**&nbsp;&nbsp;&nbsp;[R]&nbsp;&nbsp;&nbsp;[G]&nbsp;&nbsp;&nbsp;[B]  
&nbsp;
### ![Image](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/091.jpg)&nbsp;&nbsp;&nbsp;XYZ2RGB
*Convert XYZ colorspace to RGB.*  
.  


Inputs: **3**&nbsp;&nbsp;&nbsp;X&nbsp;&nbsp;&nbsp;Y&nbsp;&nbsp;&nbsp;Z  
Outputs: **3**&nbsp;&nbsp;&nbsp;red&nbsp;&nbsp;&nbsp;green&nbsp;&nbsp;&nbsp;blue  
&nbsp;
### ![Image](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/095.jpg)&nbsp;&nbsp;&nbsp;YUV2RGB
*Convert Y'UV (PAL) , YCbCr or YIQ (NTSC) Colorspace to RGB.*  
Convert RGB to YCbCr,  YUV and YIQ colorspaces. 
YCbCr - Very similar to YUV. See Wikipedia.
YUV - Is the PAL/European Standard for color television broadcasting. See Wikipedia.
YIQ - Is the NTSC Standard for color television broadcasting. I -> Blu/Red. Q -> Green/Magenta.  
&nbsp;&nbsp;&nbsp;__Parameters (1):__
* ColorSpace     :&nbsp;&nbsp;&nbsp;Default 1
  * YCbCr
  * YUV
  * YIQ


Inputs: **3**&nbsp;&nbsp;&nbsp;Y,Y,Y&nbsp;&nbsp;&nbsp;Cb,U,I&nbsp;&nbsp;&nbsp;Cr,V,Q  
Outputs: **3**&nbsp;&nbsp;&nbsp;red&nbsp;&nbsp;&nbsp;green&nbsp;&nbsp;&nbsp;blue  
&nbsp;
### ![Image](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/153.jpg)&nbsp;&nbsp;&nbsp;YXY2RGB
*Convert Yxy colorspace to RGB.*  
.  
&nbsp;&nbsp;&nbsp;__Parameters (1):__
* ColorSpace     :&nbsp;&nbsp;&nbsp;Default 0
  * Yxy
  * Yu'v'


Inputs: **3**&nbsp;&nbsp;&nbsp;Y&nbsp;&nbsp;&nbsp;X,u&nbsp;&nbsp;&nbsp;Y,v  
Outputs: **3**&nbsp;&nbsp;&nbsp;red&nbsp;&nbsp;&nbsp;green&nbsp;&nbsp;&nbsp;blue  
&nbsp;
### ![Image](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/127.jpg)&nbsp;&nbsp;&nbsp;BLEND
*Blend - Mix the first-channel with the 2nd-channel by an amount given by 3th Input.*  
Blend 2 Values using a 3th input-parameter.  Inputs: A,B,C . Output = A*(1-C)+B*C.  
&nbsp;&nbsp;&nbsp;__Parameters (1):__
* Power(0 or 100=Linear) -	Integer&nbsp;&nbsp;&nbsp;Default 100


Inputs: **3**&nbsp;&nbsp;&nbsp;In 1&nbsp;&nbsp;&nbsp;In 2&nbsp;&nbsp;&nbsp;BLEND  
Outputs: **1**&nbsp;&nbsp;&nbsp;Out  
&nbsp;
### ![Image](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/128.jpg)&nbsp;&nbsp;&nbsp;BLEND3
*Blend 3 - Mix the 3-first-channels with the 2nd-3-channels by an amount given by 7th Input.*  
7 Inputs: A1,A2,A3,B1,B2,B3,C . Output1 = A1*(1-C)+B1*C , Output2 = A2*(1-C)+B2*C ,Output3 = A3*(1-C)+B3*C.  
&nbsp;&nbsp;&nbsp;__Parameters (1):__
* Power (0 or 100=Linear) -	Integer&nbsp;&nbsp;&nbsp;Default 100


Inputs: **7**&nbsp;&nbsp;&nbsp;R 1&nbsp;&nbsp;&nbsp;G 1&nbsp;&nbsp;&nbsp;B 1&nbsp;&nbsp;&nbsp;R 2&nbsp;&nbsp;&nbsp;G 2&nbsp;&nbsp;&nbsp;B 2&nbsp;&nbsp;&nbsp;BLEND  
Outputs: **3**&nbsp;&nbsp;&nbsp;R&nbsp;&nbsp;&nbsp;G&nbsp;&nbsp;&nbsp;B  
&nbsp;
### ![Image](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/006.jpg)&nbsp;&nbsp;&nbsp;MIX2
*Mix 2 channels.*  
A wide mix/Blend function. .  
&nbsp;&nbsp;&nbsp;__Parameters (4):__
* Mix Mode:&nbsp;&nbsp;&nbsp;Default 0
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
* <<A    -    B>> -	From 0 to 100&nbsp;&nbsp;&nbsp;Default 50
* Swap Inputs -	ON/OFF&nbsp;&nbsp;&nbsp;Default 0
* Clamp 0-1 -	ON/OFF&nbsp;&nbsp;&nbsp;Default 0


Inputs: **2**&nbsp;&nbsp;&nbsp;A&nbsp;&nbsp;&nbsp;B  
Outputs: **1**&nbsp;&nbsp;&nbsp;out  
&nbsp;
### ![Image](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/218.jpg)&nbsp;&nbsp;&nbsp;MIX2W
*Mix 2 inputs (1-2) by 2 weights (3-4).*  
.  
&nbsp;&nbsp;&nbsp;__Parameters (1):__
* Weights mode      :&nbsp;&nbsp;&nbsp;Default 0
  * Standard
  * Exp(Wi)-1
  * Wi^2
  * Wi^0.5


Inputs: **4**&nbsp;&nbsp;&nbsp;i 1 &nbsp;&nbsp;&nbsp;i 2 &nbsp;&nbsp;&nbsp;w 1 &nbsp;&nbsp;&nbsp;w 2   
Outputs: **1**&nbsp;&nbsp;&nbsp;Out  
&nbsp;
### ![Image](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/125.jpg)&nbsp;&nbsp;&nbsp;MIX2X3
*Mix 6 channels 2 by 2 same way as MIX2 (First 3 Inputs as RGB-1 and 2nd 3 Inputs as RGB-2).*  
A wide mix/Blend function. .  
&nbsp;&nbsp;&nbsp;__Parameters (4):__
* Mix Mode:&nbsp;&nbsp;&nbsp;Default 0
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
* <<A    -    B>> -	From 0 to 100&nbsp;&nbsp;&nbsp;Default 50
* Swap Inputs -	ON/OFF&nbsp;&nbsp;&nbsp;Default 0
* Clamp 0-1 -	ON/OFF&nbsp;&nbsp;&nbsp;Default 0


Inputs: **6**&nbsp;&nbsp;&nbsp;R1&nbsp;&nbsp;&nbsp;G1&nbsp;&nbsp;&nbsp;B1&nbsp;&nbsp;&nbsp;R2&nbsp;&nbsp;&nbsp;G2&nbsp;&nbsp;&nbsp;B2  
Outputs: **3**&nbsp;&nbsp;&nbsp;out1&nbsp;&nbsp;&nbsp;out2&nbsp;&nbsp;&nbsp;out3  
&nbsp;
### ![Image](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/007.jpg)&nbsp;&nbsp;&nbsp;MIX3
*Mix 3 channels.*  
Mix 3 Channels by Weighted sum and several different ways.  
&nbsp;&nbsp;&nbsp;__Parameters (4):__
* Mix Mode:&nbsp;&nbsp;&nbsp;Default 0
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
* A -	From 0 to 100&nbsp;&nbsp;&nbsp;Default 50
* B -	From 0 to 100&nbsp;&nbsp;&nbsp;Default 50
* C -	From 0 to 100&nbsp;&nbsp;&nbsp;Default 50


Inputs: **3**&nbsp;&nbsp;&nbsp;A&nbsp;&nbsp;&nbsp;B&nbsp;&nbsp;&nbsp;C  
Outputs: **1**&nbsp;&nbsp;&nbsp;Out  
&nbsp;
### ![Image](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/205.jpg)&nbsp;&nbsp;&nbsp;MIX3W
*Mix 3 inputs (1-2-3) by 3 weights (4-5-6).*  
.  
&nbsp;&nbsp;&nbsp;__Parameters (1):__
* Weights mode      :&nbsp;&nbsp;&nbsp;Default 0
  * Standard
  * Exp(Wi)-1
  * Wi^2
  * Wi^0.5


Inputs: **6**&nbsp;&nbsp;&nbsp;i 1 &nbsp;&nbsp;&nbsp;i 2 &nbsp;&nbsp;&nbsp;i 3 &nbsp;&nbsp;&nbsp;w 1 &nbsp;&nbsp;&nbsp;w 2 &nbsp;&nbsp;&nbsp;w 3   
Outputs: **1**&nbsp;&nbsp;&nbsp;Out  
&nbsp;
### ![Image](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/194.jpg)&nbsp;&nbsp;&nbsp;CAIR
*Content Aware Image Resize.  Seam Carving algorithm (Experimental).*  
Seam Carving https://en.wikipedia.org/wiki/Seam_carving.  
&nbsp;&nbsp;&nbsp;__Parameters (1):__
* Horizontal % -	From 50 to 99&nbsp;&nbsp;&nbsp;Default 80


Inputs: **3**&nbsp;&nbsp;&nbsp;R&nbsp;&nbsp;&nbsp;G&nbsp;&nbsp;&nbsp;B  
Outputs: **3**&nbsp;&nbsp;&nbsp;R&nbsp;&nbsp;&nbsp;G&nbsp;&nbsp;&nbsp;B  
&nbsp;
### ![Image](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/195.jpg)&nbsp;&nbsp;&nbsp;CROP
*Crop Image (Use Carefully, watch out 2D connections sizes).*  
Use carefully, remember that the 2D size of connections must the same for Input/Output of Modules.  
&nbsp;&nbsp;&nbsp;__Parameters (5):__
* Choose Unit: ThousandthPart or Pixels unit      :&nbsp;&nbsp;&nbsp;Default 0
  * ThousandthPart
  * Pixels
* TOP -	Integer&nbsp;&nbsp;&nbsp;Default 0
* BOTTOM -	Integer&nbsp;&nbsp;&nbsp;Default 0
* LEFT -	Integer&nbsp;&nbsp;&nbsp;Default 0
* RIGHT -	Integer&nbsp;&nbsp;&nbsp;Default 0


Inputs: **3**&nbsp;&nbsp;&nbsp;R&nbsp;&nbsp;&nbsp;G&nbsp;&nbsp;&nbsp;B  
Outputs: **3**&nbsp;&nbsp;&nbsp;R&nbsp;&nbsp;&nbsp;G&nbsp;&nbsp;&nbsp;B  
&nbsp;
### ![Image](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/180.jpg)&nbsp;&nbsp;&nbsp;EXTENT
*Extent Canvas.*  
.  
&nbsp;&nbsp;&nbsp;__Parameters (5):__
* Choose Unit: ThousandthPart or Pixels unit      :&nbsp;&nbsp;&nbsp;Default 0
  * ThousandthPart
  * Pixels
* TOP    -	Integer&nbsp;&nbsp;&nbsp;Default 0
* BOTTOM    -	Integer&nbsp;&nbsp;&nbsp;Default 0
* LEFT    -	Integer&nbsp;&nbsp;&nbsp;Default 0
* RIGHT    -	Integer&nbsp;&nbsp;&nbsp;Default 0


Inputs: **1**&nbsp;&nbsp;&nbsp;In  
Outputs: **1**&nbsp;&nbsp;&nbsp;Out  
&nbsp;
### ![Image](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/179.jpg)&nbsp;&nbsp;&nbsp;EXTENT3
*Enlarge Canvas.*  
.  
&nbsp;&nbsp;&nbsp;__Parameters (5):__
* Choose Unit: ThousandthPart or Pixels unit      :&nbsp;&nbsp;&nbsp;Default 0
  * ThousandthPart
  * Pixels
* TOP    -	Integer&nbsp;&nbsp;&nbsp;Default 0
* BOTTOM    -	Integer&nbsp;&nbsp;&nbsp;Default 0
* LEFT    -	Integer&nbsp;&nbsp;&nbsp;Default 0
* RIGHT    -	Integer&nbsp;&nbsp;&nbsp;Default 0


Inputs: **3**&nbsp;&nbsp;&nbsp;R&nbsp;&nbsp;&nbsp;G&nbsp;&nbsp;&nbsp;B  
Outputs: **3**&nbsp;&nbsp;&nbsp;R&nbsp;&nbsp;&nbsp;G&nbsp;&nbsp;&nbsp;B  
&nbsp;
### ![Image](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/181.jpg)&nbsp;&nbsp;&nbsp;EXTENT4
*Enlarge Canvas.*  
.  
&nbsp;&nbsp;&nbsp;__Parameters (5):__
* Choose Unit: ThousandthPart or Pixels unit      :&nbsp;&nbsp;&nbsp;Default 0
  * ThousandthPart
  * Pixels
* TOP    -	Integer&nbsp;&nbsp;&nbsp;Default 0
* BOTTOM    -	Integer&nbsp;&nbsp;&nbsp;Default 0
* LEFT    -	Integer&nbsp;&nbsp;&nbsp;Default 0
* RIGHT    -	Integer&nbsp;&nbsp;&nbsp;Default 0


Inputs: **4**&nbsp;&nbsp;&nbsp;R&nbsp;&nbsp;&nbsp;G&nbsp;&nbsp;&nbsp;B&nbsp;&nbsp;&nbsp;A  
Outputs: **4**&nbsp;&nbsp;&nbsp;R&nbsp;&nbsp;&nbsp;G&nbsp;&nbsp;&nbsp;B&nbsp;&nbsp;&nbsp;a  
&nbsp;
### ![Image](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/054.jpg)&nbsp;&nbsp;&nbsp;SIZE2X
*Resize Width and Height by 2X.*  
Doubles width and height.  
&nbsp;&nbsp;&nbsp;__Parameters (1):__
* Kernel Mode    :&nbsp;&nbsp;&nbsp;Default 0
  * Light Blur (1) 
  * No Blur (0.2) 
  * More Blur (1.5)
  * Cairo


Inputs: **1**&nbsp;&nbsp;&nbsp;In  
Outputs: **1**&nbsp;&nbsp;&nbsp;Out  
&nbsp;
### ![Image](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/055.jpg)&nbsp;&nbsp;&nbsp;SIZEHALF
*Resize Width and Height by Half.*  
Halfs width and height.  
&nbsp;&nbsp;&nbsp;__Parameters (1):__
* Kernel Mode    :&nbsp;&nbsp;&nbsp;Default 0
  * Light Blur (1) 
  * No Blur (0.2) 
  * More Blur (1.5)
  * Cairo


Inputs: **1**&nbsp;&nbsp;&nbsp;In  
Outputs: **1**&nbsp;&nbsp;&nbsp;Out  
&nbsp;
### ![Image](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/163.jpg)&nbsp;&nbsp;&nbsp;LOCALOTSU
*Experimental Local Nobuyuki Otsu Multi-level Thresholding (Faster with Bigger Radius since Thresholds are interpolated).*  
 .  
&nbsp;&nbsp;&nbsp;__Parameters (2):__
* N of Levels      :&nbsp;&nbsp;&nbsp;Default 0
  * 2 Levels
  * 3 Levels
  * 4 L. SLOW!
  * 5 L. Very SLOW!
* Radius (Min=6)  -	Integer&nbsp;&nbsp;&nbsp;Default 6


Inputs: **1**&nbsp;&nbsp;&nbsp;in  
Outputs: **1**&nbsp;&nbsp;&nbsp;out  
&nbsp;
### ![Image](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/162.jpg)&nbsp;&nbsp;&nbsp;LOCALTHR
*Local Threshold (Imocha Singh).*  
.  
&nbsp;&nbsp;&nbsp;__Parameters (2):__
* Radius -	Integer&nbsp;&nbsp;&nbsp;Default 4
* K -	From 0 to 100&nbsp;&nbsp;&nbsp;Default 67


Inputs: **1**&nbsp;&nbsp;&nbsp;In  
Outputs: **1**&nbsp;&nbsp;&nbsp;Out  
&nbsp;
### ![Image](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/132.jpg)&nbsp;&nbsp;&nbsp;OTSU
*Nobuyuki Otsu Multi-level Thresholding.*  
 .  
&nbsp;&nbsp;&nbsp;__Parameters (1):__
* N of Levels      :&nbsp;&nbsp;&nbsp;Default 0
  * 2 Levels
  * 3 Levels
  * 4 Levels
  * 5 Levels


Inputs: **1**&nbsp;&nbsp;&nbsp;in  
Outputs: **1**&nbsp;&nbsp;&nbsp;out  
&nbsp;
### ![Image](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/189.jpg)&nbsp;&nbsp;&nbsp;SAUVOLA
*Sauvola Thresholding (Global or Local).*  
    .  
&nbsp;&nbsp;&nbsp;__Parameters (4):__
* Mode     :&nbsp;&nbsp;&nbsp;Default 1
  * Global
  * Local
* Radius -	Integer&nbsp;&nbsp;&nbsp;Default 20
* K -	From 1 to 100&nbsp;&nbsp;&nbsp;Default 50
* R -	From 1 to 100&nbsp;&nbsp;&nbsp;Default 50


Inputs: **1**&nbsp;&nbsp;&nbsp;Inp  
Outputs: **1**&nbsp;&nbsp;&nbsp;Out  
&nbsp;
### ![Image](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/176.jpg)&nbsp;&nbsp;&nbsp;SOFTTHRSH
*'Cut' values between thresholds  ( Soft Thresholding ).*  
Advanced Soft-Thresholding.  
&nbsp;&nbsp;&nbsp;__Parameters (4):__
* Width Trsh.(lambda) -	From 1 to 1000&nbsp;&nbsp;&nbsp;Default 100
* (X)Center  -	From 0 to 1000&nbsp;&nbsp;&nbsp;Default 500
* Cut    :&nbsp;&nbsp;&nbsp;Default 0
  * Inside Thr.(def.)
  * Outside Thr.
* Smooth  -	From 0 to 100&nbsp;&nbsp;&nbsp;Default 0


Inputs: **1**&nbsp;&nbsp;&nbsp;in  
Outputs: **1**&nbsp;&nbsp;&nbsp;out  
&nbsp;
### ![Image](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/240.jpg)&nbsp;&nbsp;&nbsp;SOFTTHRSH3
*'Cut' values between thresholds  ( Soft Thresholding ) (3 Channels).*  
Advanced Soft-Thresholding (3 Channels).  
&nbsp;&nbsp;&nbsp;__Parameters (4):__
* Width Trsh.(lambda) -	From 1 to 1000&nbsp;&nbsp;&nbsp;Default 100
* (X)Center  -	From 0 to 1000&nbsp;&nbsp;&nbsp;Default 500
* Cut    :&nbsp;&nbsp;&nbsp;Default 0
  * Inside Thr.(def.)
  * Outside Thr.
* Smooth  -	From 0 to 100&nbsp;&nbsp;&nbsp;Default 0


Inputs: **3**&nbsp;&nbsp;&nbsp;I1&nbsp;&nbsp;&nbsp;I2&nbsp;&nbsp;&nbsp;I3  
Outputs: **3**&nbsp;&nbsp;&nbsp;o1&nbsp;&nbsp;&nbsp;o2&nbsp;&nbsp;&nbsp;o3  
&nbsp;
### ![Image](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/096.jpg)&nbsp;&nbsp;&nbsp;BILAOA
*Orientation-Aligned Bilateral Filter  (WIP).*  
.  
&nbsp;&nbsp;&nbsp;__Parameters (6):__
* Radius -	Integer&nbsp;&nbsp;&nbsp;Default 2
* Resistence -	From 1 to 250&nbsp;&nbsp;&nbsp;Default 10
* Extra Iterations -	Integer&nbsp;&nbsp;&nbsp;Default 0
* Tang Radius % -	From 0 to 100&nbsp;&nbsp;&nbsp;Default 10
* Recompute Flow -	ON/OFF&nbsp;&nbsp;&nbsp;Default 0
* Interpolate -	ON/OFF&nbsp;&nbsp;&nbsp;Default 0


Inputs: **1**&nbsp;&nbsp;&nbsp;in  
Outputs: **1**&nbsp;&nbsp;&nbsp;out  
&nbsp;
### ![Image](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/154.jpg)&nbsp;&nbsp;&nbsp;BILAOAEX
*Extended Orientation-Aligned Bilateral Filter  (WIP).*  
.  
&nbsp;&nbsp;&nbsp;__Parameters (8):__
* Radius -	Integer&nbsp;&nbsp;&nbsp;Default 2
* Resistence -	From 1 to 250&nbsp;&nbsp;&nbsp;Default 10
* Extra Iterations -	Integer&nbsp;&nbsp;&nbsp;Default 0
* Tang Radius % -	From 0 to 100&nbsp;&nbsp;&nbsp;Default 10
* Recompute Flow -	ON/OFF&nbsp;&nbsp;&nbsp;Default 0
* Interpolate -	ON/OFF&nbsp;&nbsp;&nbsp;Default 0
* Detail Weight -	From 1 to 200&nbsp;&nbsp;&nbsp;Default 40
* Per-Level Bila -	ON/OFF&nbsp;&nbsp;&nbsp;Default 0


Inputs: **1**&nbsp;&nbsp;&nbsp;in  
Outputs: **1**&nbsp;&nbsp;&nbsp;out  
&nbsp;
### ![Image](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/013.jpg)&nbsp;&nbsp;&nbsp;BILATERAL
*Edge preserving smoothing filter.*  
This apply the know edge preserving smoothing filter; Bilateral filter.
A lot of experimental optimizations. Try IIR (Recursize) it's the Faster. (It uses only Range and Extra iteration parameters). Availale also as standalone module as 'FastEPS'.  
&nbsp;&nbsp;&nbsp;__Parameters (4):__
* Radius -	Integer&nbsp;&nbsp;&nbsp;Default 4
* Range -	From 1 to 200&nbsp;&nbsp;&nbsp;Default 30
* Extra Iterations -	Integer&nbsp;&nbsp;&nbsp;Default 0
* Select Approximation (Speed)     :&nbsp;&nbsp;&nbsp;Default 0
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


Inputs: **1**&nbsp;&nbsp;&nbsp;Input  
Outputs: **1**&nbsp;&nbsp;&nbsp;Output  
&nbsp;
### ![Image](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/020.jpg)&nbsp;&nbsp;&nbsp;BLUR
*Gaussian/Box Blur.*  
Gaussian Blur. The Main parameter is the Radius. The gaussian shape is choosen in a manner so that pixels that have a distance of half radius from center will have half weight.  
&nbsp;&nbsp;&nbsp;__Parameters (3):__
* Radius -	Integer&nbsp;&nbsp;&nbsp;Default 3
* R Cents -	From 0 to 99&nbsp;&nbsp;&nbsp;Default 0
* Algorithm:&nbsp;&nbsp;&nbsp;Default 2
  * Gaussian
  * Box
  * Fast (IIR)
  * moving-average


Inputs: **1**&nbsp;&nbsp;&nbsp;Input  
Outputs: **1**&nbsp;&nbsp;&nbsp;Output  
&nbsp;
### ![Image](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/140.jpg)&nbsp;&nbsp;&nbsp;BLUR3
*3 Channels Gaussian/Box Blur.*  
Gaussian Blur. The Main parameter is the Radius. The gaussian shape is choosen in a manner so that pixels that have a distance of half radius from center will have half weight.  
&nbsp;&nbsp;&nbsp;__Parameters (3):__
* Radius -	Integer&nbsp;&nbsp;&nbsp;Default 4
* R Cents -	From 0 to 99&nbsp;&nbsp;&nbsp;Default 0
* Algorithm:&nbsp;&nbsp;&nbsp;Default 2
  * Gaussian
  * Box
  * Fast (IIR)
  * moving-average


Inputs: **3**&nbsp;&nbsp;&nbsp;R&nbsp;&nbsp;&nbsp;G&nbsp;&nbsp;&nbsp;B  
Outputs: **3**&nbsp;&nbsp;&nbsp;R&nbsp;&nbsp;&nbsp;G&nbsp;&nbsp;&nbsp;B  
&nbsp;
### ![Image](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/216.jpg)&nbsp;&nbsp;&nbsp;FASTEPS
*Fast Edge preserving Smoothing. IIR (Recursive).*  
Works better with some 'Extra iterations'.  Available on (standard) 'Bilateral' module too.  
&nbsp;&nbsp;&nbsp;__Parameters (4):__
* Edge Smooth -	From 1 to 200&nbsp;&nbsp;&nbsp;Default 30
* Extra Iterations -	Integer&nbsp;&nbsp;&nbsp;Default 0
* Passes      :&nbsp;&nbsp;&nbsp;Default 1
  * Standard
  * STD+Diagonals
* Range Diff. Mode   :&nbsp;&nbsp;&nbsp;Default 0
  * Linear
  * Squared


Inputs: **1**&nbsp;&nbsp;&nbsp;In  
Outputs: **1**&nbsp;&nbsp;&nbsp;Out  
&nbsp;
### ![Image](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/217.jpg)&nbsp;&nbsp;&nbsp;FASTEPS3
*Fast Edge preserving Smoothing. IIR (Recursive).*  
Works better with some 'Extra iterations'. .  
&nbsp;&nbsp;&nbsp;__Parameters (4):__
* Edge Smooth -	From 1 to 200&nbsp;&nbsp;&nbsp;Default 30
* Extra Iterations -	Integer&nbsp;&nbsp;&nbsp;Default 0
* Passes      :&nbsp;&nbsp;&nbsp;Default 1
  * Standard
  * STD+Diagonals
* Range Diff. Mode   :&nbsp;&nbsp;&nbsp;Default 0
  * Linear
  * Squared


Inputs: **3**&nbsp;&nbsp;&nbsp;R&nbsp;&nbsp;&nbsp;G&nbsp;&nbsp;&nbsp;B  
Outputs: **3**&nbsp;&nbsp;&nbsp;R&nbsp;&nbsp;&nbsp;G&nbsp;&nbsp;&nbsp;B  
&nbsp;
### ![Image](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/041.jpg)&nbsp;&nbsp;&nbsp;KUWAHARA
*Non-linear smoothing filter that preserves edges.*  
.  
&nbsp;&nbsp;&nbsp;__Parameters (2):__
* Radius -	Integer&nbsp;&nbsp;&nbsp;Default 1
* Radius2 (<R1)  -	Integer&nbsp;&nbsp;&nbsp;Default 1


Inputs: **1**&nbsp;&nbsp;&nbsp;In  
Outputs: **1**&nbsp;&nbsp;&nbsp;Out  
&nbsp;
### ![Image](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/043.jpg)&nbsp;&nbsp;&nbsp;KUWANISO
*Anisotropic Kuwahara.*  
.  
&nbsp;&nbsp;&nbsp;__Parameters (2):__
* Radius -	Integer&nbsp;&nbsp;&nbsp;Default 1
* Extra Iterations -	Integer&nbsp;&nbsp;&nbsp;Default 0


Inputs: **1**&nbsp;&nbsp;&nbsp;In  
Outputs: **1**&nbsp;&nbsp;&nbsp;Out  
&nbsp;
### ![Image](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/234.jpg)&nbsp;&nbsp;&nbsp;MARCHINGS
*Experimental Marching Squares.*  
.  
&nbsp;&nbsp;&nbsp;__Parameters (2):__
* Size/Radius -	Integer&nbsp;&nbsp;&nbsp;Default 20
* Use Box mean   -	ON/OFF&nbsp;&nbsp;&nbsp;Default 1


Inputs: **1**&nbsp;&nbsp;&nbsp;In  
Outputs: **1**&nbsp;&nbsp;&nbsp;Out  
&nbsp;
### ![Image](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/047.jpg)&nbsp;&nbsp;&nbsp;MEDIAN
*Median Filter.*  
.  
&nbsp;&nbsp;&nbsp;__Parameters (6):__
* Radius   -	Integer&nbsp;&nbsp;&nbsp;Default 5
* No more used  -	Integer&nbsp;&nbsp;&nbsp;Default 1
* Circle Shaped -	ON/OFF&nbsp;&nbsp;&nbsp;Default 0
* Extra Iterations -	Integer&nbsp;&nbsp;&nbsp;Default 0
* Threshold -	From 2 to 100&nbsp;&nbsp;&nbsp;Default 50
* Precision:&nbsp;&nbsp;&nbsp;Default 1
  * Fast (128)
  * Standard (255)
  * Slow (320)


Inputs: **1**&nbsp;&nbsp;&nbsp;In  
Outputs: **1**&nbsp;&nbsp;&nbsp;Out  
&nbsp;
### ![Image](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/235.jpg)&nbsp;&nbsp;&nbsp;MEDIAN3
*Median Filter on 3 channels.*  
.  
&nbsp;&nbsp;&nbsp;__Parameters (6):__
* Radius   -	Integer&nbsp;&nbsp;&nbsp;Default 5
* No more used  -	Integer&nbsp;&nbsp;&nbsp;Default 1
* Circle Shaped -	ON/OFF&nbsp;&nbsp;&nbsp;Default 0
* Extra Iterations -	Integer&nbsp;&nbsp;&nbsp;Default 0
* Threshold -	From 2 to 100&nbsp;&nbsp;&nbsp;Default 50
* Precision:&nbsp;&nbsp;&nbsp;Default 1
  * Fast (128)
  * Standard (255)
  * Slow (320)


Inputs: **3**&nbsp;&nbsp;&nbsp;1&nbsp;&nbsp;&nbsp;2&nbsp;&nbsp;&nbsp;3  
Outputs: **3**&nbsp;&nbsp;&nbsp;1&nbsp;&nbsp;&nbsp;2&nbsp;&nbsp;&nbsp;3  
&nbsp;
### ![Image](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/112.jpg)&nbsp;&nbsp;&nbsp;MTBLUR
*Motion BLUR (1 channel).*  
.  
&nbsp;&nbsp;&nbsp;__Parameters (2):__
* Angle -	From -90 to 90&nbsp;&nbsp;&nbsp;Default 0
* Blur Amount -	From 5 to 100&nbsp;&nbsp;&nbsp;Default 5


Inputs: **1**&nbsp;&nbsp;&nbsp;Input  
Outputs: **1**&nbsp;&nbsp;&nbsp;Output  
&nbsp;
### ![Image](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/113.jpg)&nbsp;&nbsp;&nbsp;MTBLUR3
*Motion BLUR 3 channels.*  
.  
&nbsp;&nbsp;&nbsp;__Parameters (2):__
* Angle -	From -90 to 90&nbsp;&nbsp;&nbsp;Default 0
* Blur Amount -	From 5 to 100&nbsp;&nbsp;&nbsp;Default 5


Inputs: **3**&nbsp;&nbsp;&nbsp;Input1&nbsp;&nbsp;&nbsp;Input2&nbsp;&nbsp;&nbsp;Input3  
Outputs: **3**&nbsp;&nbsp;&nbsp;Output1&nbsp;&nbsp;&nbsp;Output2&nbsp;&nbsp;&nbsp;Output3  
&nbsp;
### ![Image](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/011.jpg)&nbsp;&nbsp;&nbsp;PAINT
*Set first 2  Input as Outputs of FLOW, and 3th as Source to 'paint' to.*  
This must be used using the 2 output of FLOW Module and as 3rd input what we want to change
Pratically it ''Blurs'' along the pixel flow angle.
The ''Brush'' used is thin if pixels have an high magnitude, and trends to a disk if pixels have low magnitude (flat areas).  
&nbsp;&nbsp;&nbsp;__Parameters (3):__
* Brush Size -	Integer&nbsp;&nbsp;&nbsp;Default 3
* Extra Iterations -	Integer&nbsp;&nbsp;&nbsp;Default 0
* Smoothed -	From 0 to 100&nbsp;&nbsp;&nbsp;Default 0


Inputs: **3**&nbsp;&nbsp;&nbsp;Magnitude&nbsp;&nbsp;&nbsp;Angle&nbsp;&nbsp;&nbsp;Source Channel  
Outputs: **1**&nbsp;&nbsp;&nbsp;Result  
&nbsp;
### ![Image](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/231.jpg)&nbsp;&nbsp;&nbsp;SHAPEBLUR
*Blur using shapes like Circle Square Hexagon ecc.*  
.  
&nbsp;&nbsp;&nbsp;__Parameters (3):__
* Size/Radius -	Integer&nbsp;&nbsp;&nbsp;Default 20
* Angle   -	From 0 to 180&nbsp;&nbsp;&nbsp;Default 0
* Shape      :&nbsp;&nbsp;&nbsp;Default 0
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


Inputs: **1**&nbsp;&nbsp;&nbsp;In  
Outputs: **1**&nbsp;&nbsp;&nbsp;Out  
&nbsp;
### ![Image](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/232.jpg)&nbsp;&nbsp;&nbsp;SHAPEBLUR3
*Blur using shapes like Circle Square Hexagon ecc on 3 channels.*  
.  
&nbsp;&nbsp;&nbsp;__Parameters (3):__
* Size/Radius -	Integer&nbsp;&nbsp;&nbsp;Default 20
* Angle   -	From 0 to 180&nbsp;&nbsp;&nbsp;Default 0
* Shape      :&nbsp;&nbsp;&nbsp;Default 0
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


Inputs: **3**&nbsp;&nbsp;&nbsp;1&nbsp;&nbsp;&nbsp;2&nbsp;&nbsp;&nbsp;3  
Outputs: **3**&nbsp;&nbsp;&nbsp;1&nbsp;&nbsp;&nbsp;2&nbsp;&nbsp;&nbsp;3  
&nbsp;
### ![Image](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/067.jpg)&nbsp;&nbsp;&nbsp;SNN
*Symmetric Nearest Neighbour (Edge Preserving Smoothing).*  
.  
&nbsp;&nbsp;&nbsp;__Parameters (2):__
* Radius   -	Integer&nbsp;&nbsp;&nbsp;Default 1
* Extra Iterations -	Integer&nbsp;&nbsp;&nbsp;Default 0


Inputs: **1**&nbsp;&nbsp;&nbsp;In  
Outputs: **1**&nbsp;&nbsp;&nbsp;Out  
&nbsp;
### ![Image](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/068.jpg)&nbsp;&nbsp;&nbsp;SNN3
*RGB Symmetric Nearest Neighbour (Edge Preserving Smoothing).*  
.  
&nbsp;&nbsp;&nbsp;__Parameters (2):__
* Radius   -	Integer&nbsp;&nbsp;&nbsp;Default 1
* Extra Iterations -	Integer&nbsp;&nbsp;&nbsp;Default 0


Inputs: **3**&nbsp;&nbsp;&nbsp;R&nbsp;&nbsp;&nbsp;G&nbsp;&nbsp;&nbsp;B  
Outputs: **3**&nbsp;&nbsp;&nbsp;R&nbsp;&nbsp;&nbsp;G&nbsp;&nbsp;&nbsp;B  
&nbsp;
### ![Image](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/150.jpg)&nbsp;&nbsp;&nbsp;SPINBLUR
*Spin Blur.*  
.  
&nbsp;&nbsp;&nbsp;__Parameters (4):__
* Tenths of Angle -	Integer&nbsp;&nbsp;&nbsp;Default 40
* Center X -	From 0 to 1000&nbsp;&nbsp;&nbsp;Default 500
* Center Y -	From 0 to 1000&nbsp;&nbsp;&nbsp;Default 500
* high Quality -	ON/OFF&nbsp;&nbsp;&nbsp;Default 0


Inputs: **1**&nbsp;&nbsp;&nbsp;In  
Outputs: **1**&nbsp;&nbsp;&nbsp;Out  
&nbsp;
### ![Image](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/151.jpg)&nbsp;&nbsp;&nbsp;SPINBLUR3
*Spin Blur (3 channels).*  
.  
&nbsp;&nbsp;&nbsp;__Parameters (4):__
* Tenths of Angle -	Integer&nbsp;&nbsp;&nbsp;Default 40
* Center X -	From 0 to 1000&nbsp;&nbsp;&nbsp;Default 500
* Center Y -	From 0 to 1000&nbsp;&nbsp;&nbsp;Default 500
* high Quality -	ON/OFF&nbsp;&nbsp;&nbsp;Default 0


Inputs: **3**&nbsp;&nbsp;&nbsp;R&nbsp;&nbsp;&nbsp;G&nbsp;&nbsp;&nbsp;B  
Outputs: **3**&nbsp;&nbsp;&nbsp;R&nbsp;&nbsp;&nbsp;G&nbsp;&nbsp;&nbsp;B  
&nbsp;
### ![Image](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/107.jpg)&nbsp;&nbsp;&nbsp;THRBLUR
*Threshold Gaussian Blur.*  
.  
&nbsp;&nbsp;&nbsp;__Parameters (5):__
* Radius -	Integer&nbsp;&nbsp;&nbsp;Default 2
* R Cents -	From 0 to 99&nbsp;&nbsp;&nbsp;Default 0
* Threshold -	From 1 to 999&nbsp;&nbsp;&nbsp;Default 1
* Extra Iterations -	Integer&nbsp;&nbsp;&nbsp;Default 0
* Select Approximation (Speed)     :&nbsp;&nbsp;&nbsp;Default 0
  * Exact (Slow)
  * Separable
  * PoissonDisk 6%R
  * PoissonDisk 8%R
  * PoissonDisk 10%R
  * PoissonDisk 12%R
  * PoissonDisk 15%R


Inputs: **1**&nbsp;&nbsp;&nbsp;Input  
Outputs: **1**&nbsp;&nbsp;&nbsp;Output  
&nbsp;
### ![Image](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/108.jpg)&nbsp;&nbsp;&nbsp;THRBLUR3
*Threshold Gaussian Blur, 3 channels.*  
.  
&nbsp;&nbsp;&nbsp;__Parameters (5):__
* Radius -	Integer&nbsp;&nbsp;&nbsp;Default 2
* R Cents -	From 0 to 99&nbsp;&nbsp;&nbsp;Default 0
* Threshold -	From 1 to 999&nbsp;&nbsp;&nbsp;Default 1
* Extra Iterations -	Integer&nbsp;&nbsp;&nbsp;Default 0
* Select Approximation (Speed)     :&nbsp;&nbsp;&nbsp;Default 0
  * Exact (Slow)
  * Separable
  * PoissonDisk 6%R
  * PoissonDisk 8%R
  * PoissonDisk 10%R
  * PoissonDisk 12%R
  * PoissonDisk 15%R


Inputs: **3**&nbsp;&nbsp;&nbsp;Input1&nbsp;&nbsp;&nbsp;Input2&nbsp;&nbsp;&nbsp;Input3  
Outputs: **3**&nbsp;&nbsp;&nbsp;Output1&nbsp;&nbsp;&nbsp;Output2&nbsp;&nbsp;&nbsp;Output3  
&nbsp;
### ![Image](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/061.jpg)&nbsp;&nbsp;&nbsp;TILTSHIFT
*Fake Miniature - ToyEffect - Good with 'Panoramas' Pictures.*  
Classic Fake Miniature - ToyEffect .  
&nbsp;&nbsp;&nbsp;__Parameters (4):__
* Horizon -	From 1 to 99&nbsp;&nbsp;&nbsp;Default 50
* Amount -	From 1 to 200&nbsp;&nbsp;&nbsp;Default 100
* Saturation -	From 0 to 100&nbsp;&nbsp;&nbsp;Default 25
* Shape    :&nbsp;&nbsp;&nbsp;Default 0
  * Horizontal
  * Circle
  * Ellipse


Inputs: **3**&nbsp;&nbsp;&nbsp;R&nbsp;&nbsp;&nbsp;G&nbsp;&nbsp;&nbsp;B  
Outputs: **3**&nbsp;&nbsp;&nbsp;R&nbsp;&nbsp;&nbsp;G&nbsp;&nbsp;&nbsp;B  
&nbsp;
### ![Image](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/201.jpg)&nbsp;&nbsp;&nbsp;VMOTIONBLUR
*Video Motion blur. Use only with videos frames.*  
 .  
&nbsp;&nbsp;&nbsp;__Parameters (1):__
* Motion  -	From 1 to 99&nbsp;&nbsp;&nbsp;Default 80


Inputs: **3**&nbsp;&nbsp;&nbsp;R&nbsp;&nbsp;&nbsp;G&nbsp;&nbsp;&nbsp;B  
Outputs: **3**&nbsp;&nbsp;&nbsp;R&nbsp;&nbsp;&nbsp;G&nbsp;&nbsp;&nbsp;B  
&nbsp;
### ![Image](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/110.jpg)&nbsp;&nbsp;&nbsp;ZMBLUR
*ZOOM BLUR (1 channel).*  
.  
&nbsp;&nbsp;&nbsp;__Parameters (4):__
* Center X -	From -200 to 200&nbsp;&nbsp;&nbsp;Default 0
* Center Y -	From -200 to 200&nbsp;&nbsp;&nbsp;Default 0
* Blur Amount -	From 1 to 100&nbsp;&nbsp;&nbsp;Default 1
* Progressive = Blur More far from center      :&nbsp;&nbsp;&nbsp;Default 0
  * Constant
  * Progressive
  * Prog. Squared
  * Prog. Squared 2


Inputs: **1**&nbsp;&nbsp;&nbsp;Input  
Outputs: **1**&nbsp;&nbsp;&nbsp;Output  
&nbsp;
### ![Image](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/111.jpg)&nbsp;&nbsp;&nbsp;ZMBLUR3
*ZOOM BLUR 3 channels.*  
.  
&nbsp;&nbsp;&nbsp;__Parameters (4):__
* Center X -	From -200 to 200&nbsp;&nbsp;&nbsp;Default 0
* Center Y -	From -200 to 200&nbsp;&nbsp;&nbsp;Default 0
* Blur Amount -	From 1 to 100&nbsp;&nbsp;&nbsp;Default 1
* Progressive = Blur More far from center      :&nbsp;&nbsp;&nbsp;Default 0
  * Constant
  * Progressive
  * Prog. Squared
  * Prog. Squared 2


Inputs: **3**&nbsp;&nbsp;&nbsp;Input1&nbsp;&nbsp;&nbsp;Input2&nbsp;&nbsp;&nbsp;Input3  
Outputs: **3**&nbsp;&nbsp;&nbsp;Output1&nbsp;&nbsp;&nbsp;Output2&nbsp;&nbsp;&nbsp;Output3  
&nbsp;
### ![Image](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/249.jpg)&nbsp;&nbsp;&nbsp;DRAWTEXT
*Basic Text Drawer.*  
 .  
&nbsp;&nbsp;&nbsp;__Parameters (10):__
* 	Text&nbsp;&nbsp;&nbsp;Default 0
* Font :&nbsp;&nbsp;&nbsp;Default 0
  * Segoe UI
  * Segoe UI B
  * Courier New
  * Courier New B
  * Comic Sans
  * Comic Sans B
* Font Height  -	Integer&nbsp;&nbsp;&nbsp;Default 12
* color R -	From 0 to 1000&nbsp;&nbsp;&nbsp;Default 500
* color G -	From 0 to 1000&nbsp;&nbsp;&nbsp;Default 500
* color B -	From 0 to 1000&nbsp;&nbsp;&nbsp;Default 500
* rect X -	From 0 to 1000&nbsp;&nbsp;&nbsp;Default 250
* rect Y -	From 0 to 1000&nbsp;&nbsp;&nbsp;Default 250
* rect Width -	From 0 to 1000&nbsp;&nbsp;&nbsp;Default 250
* rect Height -	From 0 to 1000&nbsp;&nbsp;&nbsp;Default 250


Inputs: **3**&nbsp;&nbsp;&nbsp;R&nbsp;&nbsp;&nbsp;G&nbsp;&nbsp;&nbsp;B  
Outputs: **3**&nbsp;&nbsp;&nbsp;R&nbsp;&nbsp;&nbsp;G&nbsp;&nbsp;&nbsp;B  
&nbsp;
### ![Image](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/009.jpg)&nbsp;&nbsp;&nbsp;FLOW
*Calc Gradient Flow - Outputs 1-Magnitude, 2-Angle (Range 0-1).*  
This compute for the given input the Angle and Magnitude of the pixels Flow. .  
&nbsp;&nbsp;&nbsp;__Parameters (2):__
* Smooth -	Integer&nbsp;&nbsp;&nbsp;Default 0
* Smooth Mode    :&nbsp;&nbsp;&nbsp;Default 0
  * Standard
  * Advanced


Inputs: **1**&nbsp;&nbsp;&nbsp;Input  
Outputs: **2**&nbsp;&nbsp;&nbsp;Magnitude&nbsp;&nbsp;&nbsp;Angle  
&nbsp;
### ![Image](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/027.jpg)&nbsp;&nbsp;&nbsp;HUE-HARM
*HUE Harmonizer (Input 1 = HUE, Input 2 = Saturation).*  
Harmonize HUE in several ways. (Input 1 = HUE, Input 2 = Saturation)
It creates a circular Histogram of Hue weighted by Saturation.
Then Finds the Scheme rotation that best match the histogram.
And changes the Hue according to Scheme angles.
(Works better with Quasimondo-HSL colorspace)
Auto: Auto select best scheme to apply.
.  
&nbsp;&nbsp;&nbsp;__Parameters (2):__
* Scheme      :&nbsp;&nbsp;&nbsp;Default 0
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
* Interpolate -	ON/OFF&nbsp;&nbsp;&nbsp;Default 0


Inputs: **2**&nbsp;&nbsp;&nbsp;HUE&nbsp;&nbsp;&nbsp;Saturation  
Outputs: **1**&nbsp;&nbsp;&nbsp;HUE  
&nbsp;
### ![Image](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/208.jpg)&nbsp;&nbsp;&nbsp;LENS
*Camera Distorsion.*  
.  
&nbsp;&nbsp;&nbsp;__Parameters (2):__
* Stength   -	From -250 to 3000&nbsp;&nbsp;&nbsp;Default 150
* Quality mode      :&nbsp;&nbsp;&nbsp;Default 0
  * raw
  * bilinear


Inputs: **3**&nbsp;&nbsp;&nbsp;R &nbsp;&nbsp;&nbsp;G &nbsp;&nbsp;&nbsp;B   
Outputs: **3**&nbsp;&nbsp;&nbsp;R &nbsp;&nbsp;&nbsp;G &nbsp;&nbsp;&nbsp;B   
&nbsp;
### ![Image](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/209.jpg)&nbsp;&nbsp;&nbsp;MAGNIFIER
*Magnifier Glass.*  
.  
&nbsp;&nbsp;&nbsp;__Parameters (4):__
* Size   -	From 2 to 100&nbsp;&nbsp;&nbsp;Default 10
* Zoom Factor  -	From 100 to 1000&nbsp;&nbsp;&nbsp;Default 400
* Pos X   -	From -1000 to 1000&nbsp;&nbsp;&nbsp;Default 0
* Pos Y -	From -1000 to 1000&nbsp;&nbsp;&nbsp;Default 0


Inputs: **3**&nbsp;&nbsp;&nbsp;R &nbsp;&nbsp;&nbsp;G &nbsp;&nbsp;&nbsp;B   
Outputs: **3**&nbsp;&nbsp;&nbsp;R &nbsp;&nbsp;&nbsp;G &nbsp;&nbsp;&nbsp;B   
&nbsp;
### ![Image](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/197.jpg)&nbsp;&nbsp;&nbsp;PLASTICWRAP
*Plastic Wrap Effect.*  
.  
&nbsp;&nbsp;&nbsp;__Parameters (5):__
* Light X -	From -100 to 100&nbsp;&nbsp;&nbsp;Default 100
* Light Y -	From -100 to 100&nbsp;&nbsp;&nbsp;Default -100
* Details  -	From 0 to 100&nbsp;&nbsp;&nbsp;Default 50
* Ref. Power -	From 2 to 50&nbsp;&nbsp;&nbsp;Default 10
* Intensity  -	From 10 to 100&nbsp;&nbsp;&nbsp;Default 100


Inputs: **3**&nbsp;&nbsp;&nbsp;R&nbsp;&nbsp;&nbsp;G&nbsp;&nbsp;&nbsp;B  
Outputs: **3**&nbsp;&nbsp;&nbsp;R&nbsp;&nbsp;&nbsp;G&nbsp;&nbsp;&nbsp;B  
&nbsp;
### ![Image](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/239.jpg)&nbsp;&nbsp;&nbsp;SKIN
*Skin tone adjust  (WIP).*  
 .  
&nbsp;&nbsp;&nbsp;__Parameters (5):__
* SkinAdjust -	From -100 to 100&nbsp;&nbsp;&nbsp;Default 20
* MaxHueShift -	From 0 to 100&nbsp;&nbsp;&nbsp;Default 25
* SkinHue -	From 0 to 100&nbsp;&nbsp;&nbsp;Default 5
* SkinHueThreshold -	From 0 to 100&nbsp;&nbsp;&nbsp;Default 40
* MaxSaturationShift -	From 0 to 100&nbsp;&nbsp;&nbsp;Default 0


Inputs: **3**&nbsp;&nbsp;&nbsp;R&nbsp;&nbsp;&nbsp;G&nbsp;&nbsp;&nbsp;B  
Outputs: **3**&nbsp;&nbsp;&nbsp;R&nbsp;&nbsp;&nbsp;G&nbsp;&nbsp;&nbsp;B  
&nbsp;
### ![Image](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/236.jpg)&nbsp;&nbsp;&nbsp;SPHERE
*From flat picture to sphere (WIP).*  
.  
&nbsp;&nbsp;&nbsp;__Parameters (6):__
* Rot X -	From -180 to 180&nbsp;&nbsp;&nbsp;Default 0
* Rot Z -	From -180 to 180&nbsp;&nbsp;&nbsp;Default 0
* Amplitude (X) -	From 180 to 360&nbsp;&nbsp;&nbsp;Default 180
* BackGround:&nbsp;&nbsp;&nbsp;Default 0
  * Black
  * Blurred
* Hi Quality   -	ON/OFF&nbsp;&nbsp;&nbsp;Default 0
* Video Rot. Speed -	From -200 to 200&nbsp;&nbsp;&nbsp;Default 0


Inputs: **3**&nbsp;&nbsp;&nbsp;1&nbsp;&nbsp;&nbsp;2&nbsp;&nbsp;&nbsp;3  
Outputs: **3**&nbsp;&nbsp;&nbsp;1&nbsp;&nbsp;&nbsp;2&nbsp;&nbsp;&nbsp;3  
&nbsp;
### ![Image](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/244.jpg)&nbsp;&nbsp;&nbsp;STRAIGHTEN
*Auto Straighten ( Rotate along horizon ) WIP...*  
.  


Inputs: **3**&nbsp;&nbsp;&nbsp;R&nbsp;&nbsp;&nbsp;G&nbsp;&nbsp;&nbsp;B  
Outputs: **3**&nbsp;&nbsp;&nbsp;R&nbsp;&nbsp;&nbsp;G&nbsp;&nbsp;&nbsp;B  
&nbsp;
### ![Image](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/226.jpg)&nbsp;&nbsp;&nbsp;VSPLIT
*Split Before and after (Useful for Videos).*  
.  
&nbsp;&nbsp;&nbsp;__Parameters (1):__
*  -	ON/OFF&nbsp;&nbsp;&nbsp;Default 0


Inputs: **6**&nbsp;&nbsp;&nbsp;R left&nbsp;&nbsp;&nbsp;G left&nbsp;&nbsp;&nbsp;B left&nbsp;&nbsp;&nbsp;R right&nbsp;&nbsp;&nbsp;G right&nbsp;&nbsp;&nbsp;B right  
Outputs: **3**&nbsp;&nbsp;&nbsp;red &nbsp;&nbsp;&nbsp;green &nbsp;&nbsp;&nbsp;blue   
&nbsp;
### ![Image](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/211.jpg)&nbsp;&nbsp;&nbsp;FRACTALIZE
*Experimental picture to fractal.*  
.  
&nbsp;&nbsp;&nbsp;__Parameters (3):__
* Real -	From -200 to 200&nbsp;&nbsp;&nbsp;Default -78
* Imm. -	From -200 to 200&nbsp;&nbsp;&nbsp;Default -12
* Randomize  -	ON/OFF&nbsp;&nbsp;&nbsp;Default 0


Inputs: **3**&nbsp;&nbsp;&nbsp;R &nbsp;&nbsp;&nbsp;G &nbsp;&nbsp;&nbsp;B   
Outputs: **3**&nbsp;&nbsp;&nbsp;R &nbsp;&nbsp;&nbsp;G &nbsp;&nbsp;&nbsp;B   
&nbsp;
### ![Image](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/121.jpg)&nbsp;&nbsp;&nbsp;MOSAIC
*WIP.*  
.  
&nbsp;&nbsp;&nbsp;__Parameters (2):__
* Tile Size -	From 7 to 50&nbsp;&nbsp;&nbsp;Default 9
* Voronoi -	ON/OFF&nbsp;&nbsp;&nbsp;Default 0


Inputs: **3**&nbsp;&nbsp;&nbsp;R&nbsp;&nbsp;&nbsp;G&nbsp;&nbsp;&nbsp;B  
Outputs: **3**&nbsp;&nbsp;&nbsp;R&nbsp;&nbsp;&nbsp;G&nbsp;&nbsp;&nbsp;B  
&nbsp;
### ![Image](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/202.jpg)&nbsp;&nbsp;&nbsp;NNART
*Experimental Neural network reconstruction  (SLOW!).*  
 .  


Inputs: **3**&nbsp;&nbsp;&nbsp;R&nbsp;&nbsp;&nbsp;G&nbsp;&nbsp;&nbsp;B  
Outputs: **3**&nbsp;&nbsp;&nbsp;R&nbsp;&nbsp;&nbsp;G&nbsp;&nbsp;&nbsp;B  
&nbsp;
### ![Image](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/159.jpg)&nbsp;&nbsp;&nbsp;OILPAINT
*Oil Painting classic effect.*  
.  
&nbsp;&nbsp;&nbsp;__Parameters (2):__
* Radius -	Integer&nbsp;&nbsp;&nbsp;Default 4
* Fast Mode -	ON/OFF&nbsp;&nbsp;&nbsp;Default -1


Inputs: **1**&nbsp;&nbsp;&nbsp;In  
Outputs: **1**&nbsp;&nbsp;&nbsp;Out  
&nbsp;
### ![Image](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/160.jpg)&nbsp;&nbsp;&nbsp;OILPAINT3
*Oil Painting classic effect (3Channels).*  
.  
&nbsp;&nbsp;&nbsp;__Parameters (2):__
* Radius -	Integer&nbsp;&nbsp;&nbsp;Default 4
* Fast Mode -	ON/OFF&nbsp;&nbsp;&nbsp;Default -1


Inputs: **3**&nbsp;&nbsp;&nbsp;R&nbsp;&nbsp;&nbsp;G&nbsp;&nbsp;&nbsp;B  
Outputs: **3**&nbsp;&nbsp;&nbsp;R&nbsp;&nbsp;&nbsp;G&nbsp;&nbsp;&nbsp;B  
&nbsp;
### ![Image](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/044.jpg)&nbsp;&nbsp;&nbsp;PENCIL
*Pencil Drawing    (Still Developing).*  
.  


Inputs: **1**&nbsp;&nbsp;&nbsp;In  
Outputs: **1**&nbsp;&nbsp;&nbsp;Out  
&nbsp;
### ![Image](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/122.jpg)&nbsp;&nbsp;&nbsp;PHOTOMOSAIC
*WIP DO NOT USE !!!! Tile Photo Mosaic Artwork   (WIP).*  
.  
&nbsp;&nbsp;&nbsp;__Parameters (5):__
* Folder Path&nbsp;&nbsp;&nbsp;Default 0
* Tile Size -	From 8 to 40&nbsp;&nbsp;&nbsp;Default 8
*    :&nbsp;&nbsp;&nbsp;Default 0
  * As Source
  * 4:3
  * 3:4
* Tile Placement mode   :&nbsp;&nbsp;&nbsp;Default 0
  * Standard
  * Brick
  * Circle
* OutPut Size -	From 200 to 5000&nbsp;&nbsp;&nbsp;Default 200


Inputs: **3**&nbsp;&nbsp;&nbsp;R&nbsp;&nbsp;&nbsp;G&nbsp;&nbsp;&nbsp;B  
Outputs: **3**&nbsp;&nbsp;&nbsp;R&nbsp;&nbsp;&nbsp;G&nbsp;&nbsp;&nbsp;B  
&nbsp;
### ![Image](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/063.jpg)&nbsp;&nbsp;&nbsp;PIXELATE
*Pixelate.*  
Just a simple Pixelate filter (including gap).  
&nbsp;&nbsp;&nbsp;__Parameters (2):__
* Dot Size -	From 1 to 32&nbsp;&nbsp;&nbsp;Default 8
* Gap Size -	From 0 to 16&nbsp;&nbsp;&nbsp;Default 0


Inputs: **3**&nbsp;&nbsp;&nbsp;R&nbsp;&nbsp;&nbsp;G&nbsp;&nbsp;&nbsp;B  
Outputs: **3**&nbsp;&nbsp;&nbsp;R&nbsp;&nbsp;&nbsp;G&nbsp;&nbsp;&nbsp;B  
&nbsp;
### ![Image](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/241.jpg)&nbsp;&nbsp;&nbsp;PUZZLE
*Jigsaw Puzzle.*  
Thanks to Olaf Schmidt.  
&nbsp;&nbsp;&nbsp;__Parameters (1):__
* N Pieces -	Integer&nbsp;&nbsp;&nbsp;Default 6


Inputs: **3**&nbsp;&nbsp;&nbsp;R&nbsp;&nbsp;&nbsp;G&nbsp;&nbsp;&nbsp;B  
Outputs: **3**&nbsp;&nbsp;&nbsp;R&nbsp;&nbsp;&nbsp;G&nbsp;&nbsp;&nbsp;B  
&nbsp;
### ![Image](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/223.jpg)&nbsp;&nbsp;&nbsp;Q-BERTIFY
*Q-Bert effect.*  
.  
&nbsp;&nbsp;&nbsp;__Parameters (2):__
* Block Size -	From 5 to 50&nbsp;&nbsp;&nbsp;Default 20
* Just hexagons -	ON/OFF&nbsp;&nbsp;&nbsp;Default 0


Inputs: **3**&nbsp;&nbsp;&nbsp;R &nbsp;&nbsp;&nbsp;G &nbsp;&nbsp;&nbsp;B   
Outputs: **3**&nbsp;&nbsp;&nbsp;red &nbsp;&nbsp;&nbsp;green &nbsp;&nbsp;&nbsp;blue   
&nbsp;
### ![Image](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/077.jpg)&nbsp;&nbsp;&nbsp;SKETCH
*Sketch style Abstraction on RGB channels.*  
.  
&nbsp;&nbsp;&nbsp;__Parameters (5):__
* Edge Darkness -	From -100 to 100&nbsp;&nbsp;&nbsp;Default 0
* bkgrnd Darkness -	From -100 to 100&nbsp;&nbsp;&nbsp;Default 0
* BackGround -	ON/OFF&nbsp;&nbsp;&nbsp;Default 0
* bkgrnd Angle -	From 0 to 100&nbsp;&nbsp;&nbsp;Default 0
* BackGround Density     :&nbsp;&nbsp;&nbsp;Default 1
  * 2-Normal
  * 3-Sparse1
  * 4-Sparse2
  * 1-Dense


Inputs: **3**&nbsp;&nbsp;&nbsp;R&nbsp;&nbsp;&nbsp;G&nbsp;&nbsp;&nbsp;B  
Outputs: **3**&nbsp;&nbsp;&nbsp;R&nbsp;&nbsp;&nbsp;G&nbsp;&nbsp;&nbsp;B  
&nbsp;
### ![Image](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/213.jpg)&nbsp;&nbsp;&nbsp;STIPPLE2
*Stipple effect. WIP. To use only with video frames.*  
.  


Inputs: **1**&nbsp;&nbsp;&nbsp;In   
Outputs: **1**&nbsp;&nbsp;&nbsp;Out   
&nbsp;
### ![Image](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/210.jpg)&nbsp;&nbsp;&nbsp;STIPPLING
*Stippling (static) based on Poisson disc distribution.*  
.  
&nbsp;&nbsp;&nbsp;__Parameters (6):__
* Dot Size -	From 25 to 100&nbsp;&nbsp;&nbsp;Default 25
* 'White' Distance -	From 10 to 50&nbsp;&nbsp;&nbsp;Default 25
* Contrast -	From 100 to 400&nbsp;&nbsp;&nbsp;Default 100
* 'White' Threshold -	From 800 to 1000&nbsp;&nbsp;&nbsp;Default 1000
* Black background -	ON/OFF&nbsp;&nbsp;&nbsp;Default 0
* Display N Points -	ON/OFF&nbsp;&nbsp;&nbsp;Default -1


Inputs: **1**&nbsp;&nbsp;&nbsp;In   
Outputs: **1**&nbsp;&nbsp;&nbsp;Out   
&nbsp;
### ![Image](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/245.jpg)&nbsp;&nbsp;&nbsp;STIPPLING2
*Stippling (voronoi based). Very good !.*  
Basically this algorithm adds and removes points according to their density (Darkness) of area. Movement of the points is done by iterating the computation of the Voronoi diagram.  
&nbsp;&nbsp;&nbsp;__Parameters (2):__
* Dot Size -	From 25 to 100&nbsp;&nbsp;&nbsp;Default 30
* Previous State -	ON/OFF&nbsp;&nbsp;&nbsp;Default 0


Inputs: **1**&nbsp;&nbsp;&nbsp;In   
Outputs: **1**&nbsp;&nbsp;&nbsp;Out   
&nbsp;
### ![Image](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/175.jpg)&nbsp;&nbsp;&nbsp;VORONOI
*Experimental Voronoi Tassellation.*  
 .  
&nbsp;&nbsp;&nbsp;__Parameters (1):__
* Density  -	From 25 to 1000&nbsp;&nbsp;&nbsp;Default 100


Inputs: **3**&nbsp;&nbsp;&nbsp;R&nbsp;&nbsp;&nbsp;G&nbsp;&nbsp;&nbsp;B  
Outputs: **3**&nbsp;&nbsp;&nbsp;R&nbsp;&nbsp;&nbsp;G&nbsp;&nbsp;&nbsp;B  
&nbsp;
### ![Image](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/191.jpg)&nbsp;&nbsp;&nbsp;XCHORD
*'Chord Effect'.*  
Petros Vrellis Chord Effect   .  
&nbsp;&nbsp;&nbsp;__Parameters (7):__
* Passes Density -	From 50 to 150&nbsp;&nbsp;&nbsp;Default 120
* N of Nails -	From 180 to 540&nbsp;&nbsp;&nbsp;Default 360
* Precision     :&nbsp;&nbsp;&nbsp;Default 1
  * Fast
  * Medium
  * Exact (Slow)
* Shape     :&nbsp;&nbsp;&nbsp;Default 0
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
* Contrast -	From 20 to 180&nbsp;&nbsp;&nbsp;Default 100
* String Thickness -	From 10 to 150&nbsp;&nbsp;&nbsp;Default 12
* Output TXT -	ON/OFF&nbsp;&nbsp;&nbsp;Default 0


Inputs: **3**&nbsp;&nbsp;&nbsp;R&nbsp;&nbsp;&nbsp;G&nbsp;&nbsp;&nbsp;B  
Outputs: **1**&nbsp;&nbsp;&nbsp;out  
&nbsp;
### ![Image](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/237.jpg)&nbsp;&nbsp;&nbsp;XFRACT
*Do NOT Use WIP!!!.*  
.  


Inputs: **3**&nbsp;&nbsp;&nbsp;1&nbsp;&nbsp;&nbsp;2&nbsp;&nbsp;&nbsp;3  
Outputs: **3**&nbsp;&nbsp;&nbsp;1&nbsp;&nbsp;&nbsp;2&nbsp;&nbsp;&nbsp;3  
&nbsp;
### ![Image](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/100.jpg)&nbsp;&nbsp;&nbsp;XMESH
*Creates a Mesh by selecting the most relevant points and drawing them according to proximity.*  
.  
&nbsp;&nbsp;&nbsp;__Parameters (1):__
* N Points -	From 1000 to 10000&nbsp;&nbsp;&nbsp;Default 1000


Inputs: **1**&nbsp;&nbsp;&nbsp;in  
Outputs: **1**&nbsp;&nbsp;&nbsp;out  
&nbsp;
### ![Image](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/193.jpg)&nbsp;&nbsp;&nbsp;XPAINTER
*Painter Effect.*  
 .  
&nbsp;&nbsp;&nbsp;__Parameters (2):__
* Tool     :&nbsp;&nbsp;&nbsp;Default 0
  * Brush
  * Felt-tip pen
* Opacity -	From 10 to 100&nbsp;&nbsp;&nbsp;Default 55


Inputs: **3**&nbsp;&nbsp;&nbsp;R&nbsp;&nbsp;&nbsp;G&nbsp;&nbsp;&nbsp;B  
Outputs: **3**&nbsp;&nbsp;&nbsp;R&nbsp;&nbsp;&nbsp;G&nbsp;&nbsp;&nbsp;B  
&nbsp;
### ![Image](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/238.jpg)&nbsp;&nbsp;&nbsp;XPAINTER2
*Painter Effect (2nd).*  
 .  
&nbsp;&nbsp;&nbsp;__Parameters (2):__
* Coarse Length -	From 3 to 20&nbsp;&nbsp;&nbsp;Default 6
* Fine Length -	From 6 to 20&nbsp;&nbsp;&nbsp;Default 10


Inputs: **3**&nbsp;&nbsp;&nbsp;R&nbsp;&nbsp;&nbsp;G&nbsp;&nbsp;&nbsp;B  
Outputs: **3**&nbsp;&nbsp;&nbsp;R&nbsp;&nbsp;&nbsp;G&nbsp;&nbsp;&nbsp;B  
&nbsp;
### ![Image](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/104.jpg)&nbsp;&nbsp;&nbsp;XPENCIL
*Experimental Pencil.*  
.  


Inputs: **3**&nbsp;&nbsp;&nbsp;red&nbsp;&nbsp;&nbsp;green&nbsp;&nbsp;&nbsp;blue  
Outputs: **3**&nbsp;&nbsp;&nbsp;red&nbsp;&nbsp;&nbsp;green&nbsp;&nbsp;&nbsp;blue  
&nbsp;
### ![Image](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/248.jpg)&nbsp;&nbsp;&nbsp;XPENCIL2
*Artistic Pencil effect.*  
 .  
&nbsp;&nbsp;&nbsp;__Parameters (2):__
* Edges -	From 500 to 1000&nbsp;&nbsp;&nbsp;Default 900
* BackGround -	From 0 to 1000&nbsp;&nbsp;&nbsp;Default 333


Inputs: **3**&nbsp;&nbsp;&nbsp;R&nbsp;&nbsp;&nbsp;G&nbsp;&nbsp;&nbsp;B  
Outputs: **3**&nbsp;&nbsp;&nbsp;R&nbsp;&nbsp;&nbsp;G&nbsp;&nbsp;&nbsp;B  
&nbsp;
### ![Image](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/105.jpg)&nbsp;&nbsp;&nbsp;XPOIS
*Experimental Pois Art.*  
.  
&nbsp;&nbsp;&nbsp;__Parameters (3):__
* Max Radius    -	From 20 to 99&nbsp;&nbsp;&nbsp;Default 20
* BackGround:&nbsp;&nbsp;&nbsp;Default 0
  * Gray
  * White
  * Black
  * Source
* Fill Gaps:&nbsp;&nbsp;&nbsp;Default 0
  * Low x1
  * Medium x2
  * High x4
  * SuperHigh x8


Inputs: **3**&nbsp;&nbsp;&nbsp;red&nbsp;&nbsp;&nbsp;green&nbsp;&nbsp;&nbsp;blue  
Outputs: **3**&nbsp;&nbsp;&nbsp;red&nbsp;&nbsp;&nbsp;green&nbsp;&nbsp;&nbsp;blue  
&nbsp;
### ![Image](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/192.jpg)&nbsp;&nbsp;&nbsp;XSCRIBBLE
*'Messy curves draw effect'.*  
.  
&nbsp;&nbsp;&nbsp;__Parameters (7):__
* Density -	From 5 to 300&nbsp;&nbsp;&nbsp;Default 100
* Length -	From 10 to 200&nbsp;&nbsp;&nbsp;Default 100
* 'Curveness' -	From 10 to 400&nbsp;&nbsp;&nbsp;Default 100
* Noise -	From 0 to 100&nbsp;&nbsp;&nbsp;Default 0
* Pressure -	From 10 to 100&nbsp;&nbsp;&nbsp;Default 35
* Random seed -	ON/OFF&nbsp;&nbsp;&nbsp;Default 0
* Background     :&nbsp;&nbsp;&nbsp;Default 0
  * white
  * black


Inputs: **1**&nbsp;&nbsp;&nbsp;in  
Outputs: **1**&nbsp;&nbsp;&nbsp;out  
&nbsp;
### ![Image](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/101.jpg)&nbsp;&nbsp;&nbsp;XSTROKES
*Experimental Art-Draw Strokes.*  
.  
&nbsp;&nbsp;&nbsp;__Parameters (5):__
* Density    -	From 20 to 1000&nbsp;&nbsp;&nbsp;Default 20
* 'Curvature' -	From 20 to 500&nbsp;&nbsp;&nbsp;Default 20
* Pressure (Alpha) -	From 10 to 100&nbsp;&nbsp;&nbsp;Default 10
* BackGround:&nbsp;&nbsp;&nbsp;Default 0
  * White
  * Black
* PenSize -	From 1 to 100&nbsp;&nbsp;&nbsp;Default 1


Inputs: **3**&nbsp;&nbsp;&nbsp;red&nbsp;&nbsp;&nbsp;green&nbsp;&nbsp;&nbsp;blue  
Outputs: **3**&nbsp;&nbsp;&nbsp;red&nbsp;&nbsp;&nbsp;green&nbsp;&nbsp;&nbsp;blue  
&nbsp;
### ![Image](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/212.jpg)&nbsp;&nbsp;&nbsp;ZDEFORM
*Experimental deformation.*  
 .  
&nbsp;&nbsp;&nbsp;__Parameters (3):__
* pre-Blur -	From 2 to 200&nbsp;&nbsp;&nbsp;Default 33
* Steps -	From 1 to 50&nbsp;&nbsp;&nbsp;Default 20
* mode      :&nbsp;&nbsp;&nbsp;Default 0
  * +S-C
  * -S+C


Inputs: **3**&nbsp;&nbsp;&nbsp;R&nbsp;&nbsp;&nbsp;G&nbsp;&nbsp;&nbsp;B  
Outputs: **3**&nbsp;&nbsp;&nbsp;R&nbsp;&nbsp;&nbsp;G&nbsp;&nbsp;&nbsp;B  
&nbsp;
### ![Image](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/215.jpg)&nbsp;&nbsp;&nbsp;ZMOTION
*Experimental Motion.*  
 .  


Inputs: **3**&nbsp;&nbsp;&nbsp;R&nbsp;&nbsp;&nbsp;G&nbsp;&nbsp;&nbsp;B  
Outputs: **3**&nbsp;&nbsp;&nbsp;R&nbsp;&nbsp;&nbsp;G&nbsp;&nbsp;&nbsp;B  
&nbsp;
### ![Image](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/015.jpg)&nbsp;&nbsp;&nbsp;HISTOEQU.
*HISTOGRAM Equalization. (CLHE - Contrast Limited Histogram Equalization).*  
Perform a Contrast Limited Histogram Equalization. Parameter Extremes Cut means how much (in 1/1000) of histogram low and high values to ignore.  
&nbsp;&nbsp;&nbsp;__Parameters (2):__
* Max Slope -	From 0 to 100&nbsp;&nbsp;&nbsp;Default 25
* Extremes Cut -	From 0 to 200&nbsp;&nbsp;&nbsp;Default 5


Inputs: **1**&nbsp;&nbsp;&nbsp;Input  
Outputs: **1**&nbsp;&nbsp;&nbsp;Output  
&nbsp;
### ![Image](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/064.jpg)&nbsp;&nbsp;&nbsp;HISTOMATCH
*Histogram Matching - Change Input1 to match Input2 Histogram.*  
http://paulbourke.net/texture_colour/equalisation/.  


Inputs: **2**&nbsp;&nbsp;&nbsp;Reference&nbsp;&nbsp;&nbsp;Target (Histogram)  
Outputs: **1**&nbsp;&nbsp;&nbsp;out  
&nbsp;
### ![Image](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/045.jpg)&nbsp;&nbsp;&nbsp;LOCALHE
*Local Histogram Equalization   (CLAHE - Contrast Limited Adaptive Histogram Equalization).*  
Perform Contrast Limited Histogram Equalization using only Pixels neigboorhood.  
&nbsp;&nbsp;&nbsp;__Parameters (6):__
* Radius   -	Integer&nbsp;&nbsp;&nbsp;Default 1
* Step (<=R) -	Integer&nbsp;&nbsp;&nbsp;Default 1
* Max Slope -	From 0 to 200&nbsp;&nbsp;&nbsp;Default 10
* Blend % -	From 0 to 100&nbsp;&nbsp;&nbsp;Default 10
* Circle Shaped -	ON/OFF&nbsp;&nbsp;&nbsp;Default 0
* Extremes Cut -	From 0 to 200&nbsp;&nbsp;&nbsp;Default 5


Inputs: **1**&nbsp;&nbsp;&nbsp;In  
Outputs: **1**&nbsp;&nbsp;&nbsp;Out  
&nbsp;
### ![Image](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/184.jpg)&nbsp;&nbsp;&nbsp;LOCALHE3
*3 channels Local Histogram Equalization   (CLAHE - Contrast Limited Adaptive Histogram Equalization).*  
Perform Contrast Limited Histogram Equalization using only Pixels neigboorhood.  
&nbsp;&nbsp;&nbsp;__Parameters (6):__
* Radius   -	Integer&nbsp;&nbsp;&nbsp;Default 1
* Step (<=R) -	Integer&nbsp;&nbsp;&nbsp;Default 1
* Max Slope -	From 0 to 200&nbsp;&nbsp;&nbsp;Default 10
* Blend % -	From 0 to 100&nbsp;&nbsp;&nbsp;Default 10
* Circle Shaped -	ON/OFF&nbsp;&nbsp;&nbsp;Default 0
* Extremes Cut -	From 0 to 200&nbsp;&nbsp;&nbsp;Default 5


Inputs: **3**&nbsp;&nbsp;&nbsp;R&nbsp;&nbsp;&nbsp;G&nbsp;&nbsp;&nbsp;B  
Outputs: **3**&nbsp;&nbsp;&nbsp;R&nbsp;&nbsp;&nbsp;G&nbsp;&nbsp;&nbsp;B  
&nbsp;
### ![Image](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/129.jpg)&nbsp;&nbsp;&nbsp;LOCALHEII
*Local Histogram Equalization[2]   (CLAHE - Contrast Limited Adaptive Histogram Equalization) for each pixel.*  
Perform Contrast Limited Histogram Equalization using only Pixels neigboorhood window for each pixel.  
&nbsp;&nbsp;&nbsp;__Parameters (3):__
* Radius   -	Integer&nbsp;&nbsp;&nbsp;Default 1
* Clip Level -	From 100 to 3000&nbsp;&nbsp;&nbsp;Default 1
* Blend % -	From 0 to 100&nbsp;&nbsp;&nbsp;Default 0


Inputs: **1**&nbsp;&nbsp;&nbsp;In  
Outputs: **1**&nbsp;&nbsp;&nbsp;Out  
&nbsp;
### ![Image](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/185.jpg)&nbsp;&nbsp;&nbsp;STRETCH
*Histogram Contrast Stretch.*  
.  
&nbsp;&nbsp;&nbsp;__Parameters (1):__
* Extremes Cut -	From 0 to 200&nbsp;&nbsp;&nbsp;Default 5


Inputs: **1**&nbsp;&nbsp;&nbsp;Inp   
Outputs: **1**&nbsp;&nbsp;&nbsp;Out   
&nbsp;
### ![Image](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/186.jpg)&nbsp;&nbsp;&nbsp;STRETCH3
*Histogram Contrast Stretch (3 channels).*  
.  
&nbsp;&nbsp;&nbsp;__Parameters (1):__
* Extremes Cut -	From 0 to 200&nbsp;&nbsp;&nbsp;Default 5


Inputs: **3**&nbsp;&nbsp;&nbsp;Inp1 &nbsp;&nbsp;&nbsp;Inp2 &nbsp;&nbsp;&nbsp;Inp3   
Outputs: **3**&nbsp;&nbsp;&nbsp;Out1 &nbsp;&nbsp;&nbsp;Out2 &nbsp;&nbsp;&nbsp;Out3   
&nbsp;
### ![Image](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/133.jpg)&nbsp;&nbsp;&nbsp;ACE
*Adaptive Contrast Enhancement.*  
Adaptive Contrast Enhancement (Advanced Version of LCN: Local Contrast Normalization)   .  
&nbsp;&nbsp;&nbsp;__Parameters (5):__
* Window Radius -	Integer&nbsp;&nbsp;&nbsp;Default 10
* MIN Gain % -	From 0 to 200&nbsp;&nbsp;&nbsp;Default 100
* MAX Gain % -	From 100 to 1000&nbsp;&nbsp;&nbsp;Default 250
* Local Gain -	From 0 to 500&nbsp;&nbsp;&nbsp;Default 100
* Source% -	From 0 to 100&nbsp;&nbsp;&nbsp;Default 100


Inputs: **1**&nbsp;&nbsp;&nbsp;In  
Outputs: **1**&nbsp;&nbsp;&nbsp;Out  
&nbsp;
### ![Image](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/021.jpg)&nbsp;&nbsp;&nbsp;ADV.LC
*Advanced Local Contrast (Still developing.. ).*  
.  
&nbsp;&nbsp;&nbsp;__Parameters (3):__
* Radius -	Integer&nbsp;&nbsp;&nbsp;Default 2
* Amount -	From 1 to 800&nbsp;&nbsp;&nbsp;Default 150
* Limit -	From 10 to 50&nbsp;&nbsp;&nbsp;Default 10


Inputs: **1**&nbsp;&nbsp;&nbsp;Input  
Outputs: **1**&nbsp;&nbsp;&nbsp;Output  
&nbsp;
### ![Image](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/206.jpg)&nbsp;&nbsp;&nbsp;COLORCONTRAST
*Color Contrast:   Make Lighter choosen hue and darker complementary hue (inspired by Luminar).*  
.  
&nbsp;&nbsp;&nbsp;__Parameters (4):__
* Amount  -	From 0 to 1000&nbsp;&nbsp;&nbsp;Default 500
* Hue  -	From 0 to 1000&nbsp;&nbsp;&nbsp;Default 0
* Brightness  -	From -1000 to 1000&nbsp;&nbsp;&nbsp;Default 0
* Contrast  -	From -1000 to 1000&nbsp;&nbsp;&nbsp;Default 0


Inputs: **3**&nbsp;&nbsp;&nbsp;R &nbsp;&nbsp;&nbsp;G &nbsp;&nbsp;&nbsp;B   
Outputs: **3**&nbsp;&nbsp;&nbsp;R &nbsp;&nbsp;&nbsp;G &nbsp;&nbsp;&nbsp;B   
&nbsp;
### ![Image](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/099.jpg)&nbsp;&nbsp;&nbsp;LCN
*(Local) Contrast Normalization  - Set Radius to 0 to do a Global Contrast Normalization.*  
.  
&nbsp;&nbsp;&nbsp;__Parameters (4):__
* Radius -	From 0 to 100&nbsp;&nbsp;&nbsp;Default 1
* 'Source' vs Half -	From 0 to 100&nbsp;&nbsp;&nbsp;Default 1
* Norm Strength -	From 25 to 300&nbsp;&nbsp;&nbsp;Default 100
* SQR: Attenuate low constrast regions
Linear: Standard, enphasize low constrast regions         :&nbsp;&nbsp;&nbsp;Default 1
  * Square Root
  * Linear


Inputs: **1**&nbsp;&nbsp;&nbsp;in  
Outputs: **1**&nbsp;&nbsp;&nbsp;out  
&nbsp;
### ![Image](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/012.jpg)&nbsp;&nbsp;&nbsp;LCONTRAST
*Set Radius.*  
.  
&nbsp;&nbsp;&nbsp;__Parameters (1):__
* Radius -	Integer&nbsp;&nbsp;&nbsp;Default 5


Inputs: **1**&nbsp;&nbsp;&nbsp;Input  
Outputs: **1**&nbsp;&nbsp;&nbsp;Output  
&nbsp;
### ![Image](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/114.jpg)&nbsp;&nbsp;&nbsp;VRACE
*Variable Radius Adaptive Contrast Enhancement.*  
Variable Radius Adaptive Contrast Enhancement (Very similar to VRLCN: Variable Radius Local Contrast Normalization)   .  
&nbsp;&nbsp;&nbsp;__Parameters (6):__
* Max Radius -	From 1 to 100&nbsp;&nbsp;&nbsp;Default 20
* MIN Gain % -	From 0 to 200&nbsp;&nbsp;&nbsp;Default 100
* MAX Gain % -	From 100 to 1000&nbsp;&nbsp;&nbsp;Default 250
* Local Gain -	From 0 to 500&nbsp;&nbsp;&nbsp;Default 200
* Source% -	From 0 to 100&nbsp;&nbsp;&nbsp;Default 100
* Radius Sensitivity -	From -100 to 100&nbsp;&nbsp;&nbsp;Default 0


Inputs: **1**&nbsp;&nbsp;&nbsp;In  
Outputs: **1**&nbsp;&nbsp;&nbsp;Out  
&nbsp;
### ![Image](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/032.jpg)&nbsp;&nbsp;&nbsp;VRCLAHE
*Variable Radius CLAHE (a sort of Fake HDR) - Very slow, since for each pixel is done a Contrast Limited Histogram Equalization using its pixel neighbour window.*  
This perform for each pixel a Contrast Limited Histogram Equalization using its pixel neighbour window.  The pixel Radius to use is choosen automatically  .  
&nbsp;&nbsp;&nbsp;__Parameters (2):__
* Max Contrast -	From 20 to 100&nbsp;&nbsp;&nbsp;Default 20
* Max Radius -	From 20 to 80&nbsp;&nbsp;&nbsp;Default 20


Inputs: **1**&nbsp;&nbsp;&nbsp;In  
Outputs: **1**&nbsp;&nbsp;&nbsp;Out  
&nbsp;
### ![Image](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/093.jpg)&nbsp;&nbsp;&nbsp;VRLCN
*Variable Radius Local Contrast Normalization (WIP).*  
.  
&nbsp;&nbsp;&nbsp;__Parameters (5):__
* Max Radius -	From 1 to 100&nbsp;&nbsp;&nbsp;Default 1
* 'Source' vs Half -	From 0 to 100&nbsp;&nbsp;&nbsp;Default 1
* Norm Strength -	From 50 to 300&nbsp;&nbsp;&nbsp;Default 100
* SQR: Attenuate low constrast regions
Linear: Standard, enphasize low constrast regions         :&nbsp;&nbsp;&nbsp;Default 1
  * Square Root
  * Linear
* Radius Sensitivity -	From -100 to 100&nbsp;&nbsp;&nbsp;Default 0


Inputs: **1**&nbsp;&nbsp;&nbsp;in  
Outputs: **1**&nbsp;&nbsp;&nbsp;out  
&nbsp;
### ![Image](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/183.jpg)&nbsp;&nbsp;&nbsp;CUBICBEZIER
*CubicBezier through 2 given points.*  
.  
&nbsp;&nbsp;&nbsp;__Parameters (4):__
* X1 / 100 -	Integer&nbsp;&nbsp;&nbsp;Default 25
* Y1 / 100 -	Integer&nbsp;&nbsp;&nbsp;Default 50
* X2 / 100 -	Integer&nbsp;&nbsp;&nbsp;Default 75
* Y2 / 100 -	Integer&nbsp;&nbsp;&nbsp;Default 50


Inputs: **1**&nbsp;&nbsp;&nbsp;Inp   
Outputs: **1**&nbsp;&nbsp;&nbsp;Out   
&nbsp;
### ![Image](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/062.jpg)&nbsp;&nbsp;&nbsp;CURVE
*Simple 5Points Spline Curve transformation (X at every 1/4).*  
Map input according to a 5Points Spline Curve. The points X are fixed: 0, 0.25, 0.5, 0.75, 1. For each of them set the corrisponding output (Y).  
&nbsp;&nbsp;&nbsp;__Parameters (5):__
* 000 -	From 0 to 100&nbsp;&nbsp;&nbsp;Default 0
* 025 -	From 0 to 100&nbsp;&nbsp;&nbsp;Default 25
* 050 -	From 0 to 100&nbsp;&nbsp;&nbsp;Default 50
* 075 -	From 0 to 100&nbsp;&nbsp;&nbsp;Default 75
* 100 -	From 0 to 100&nbsp;&nbsp;&nbsp;Default 100


Inputs: **1**&nbsp;&nbsp;&nbsp;In  
Outputs: **1**&nbsp;&nbsp;&nbsp;Out  
&nbsp;
### ![Image](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/144.jpg)&nbsp;&nbsp;&nbsp;CURVE9
*Simple 9Points Spline Curve transformation (X at every 1/8).*  
Map input according to a 9Points Spline Curve. The points X are fixed: 0, 0.125, 0.25, 0.375, 0.5, 0.625, 0.75, 0.875, 1. For each of them set the corrisponding output (Y).  
&nbsp;&nbsp;&nbsp;__Parameters (9):__
* 0/8 (000) -	From 0 to 1000&nbsp;&nbsp;&nbsp;Default 0
* 1/8 (125) -	From 0 to 1000&nbsp;&nbsp;&nbsp;Default 125
* 2/8 (250) -	From 0 to 1000&nbsp;&nbsp;&nbsp;Default 250
* 3/8 (375) -	From 0 to 1000&nbsp;&nbsp;&nbsp;Default 375
* 4/8 (500) -	From 0 to 1000&nbsp;&nbsp;&nbsp;Default 500
* 5/8 (625) -	From 0 to 1000&nbsp;&nbsp;&nbsp;Default 625
* 6/8 (750) -	From 0 to 1000&nbsp;&nbsp;&nbsp;Default 750
* 7/8 (875) -	From 0 to 1000&nbsp;&nbsp;&nbsp;Default 875
* 8/8 (1000) -	From 0 to 1000&nbsp;&nbsp;&nbsp;Default 1000


Inputs: **1**&nbsp;&nbsp;&nbsp;In  
Outputs: **1**&nbsp;&nbsp;&nbsp;Out  
&nbsp;
### ![Image](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/088.jpg)&nbsp;&nbsp;&nbsp;GAMMA
*Forward / Inverse Gamma Correction.*  
.  
&nbsp;&nbsp;&nbsp;__Parameters (1):__
* Correction     :&nbsp;&nbsp;&nbsp;Default 1
  * Forward
  * Inverse


Inputs: **1**&nbsp;&nbsp;&nbsp;Input  
Outputs: **1**&nbsp;&nbsp;&nbsp;Output  
&nbsp;
### ![Image](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/089.jpg)&nbsp;&nbsp;&nbsp;GAMMA3
*RGB Forward / Inverse Gamma Correction.*  
.  
&nbsp;&nbsp;&nbsp;__Parameters (1):__
* Correction     :&nbsp;&nbsp;&nbsp;Default 1
  * Forward
  * Inverse


Inputs: **3**&nbsp;&nbsp;&nbsp;inR&nbsp;&nbsp;&nbsp;inG&nbsp;&nbsp;&nbsp;inB  
Outputs: **3**&nbsp;&nbsp;&nbsp;outR&nbsp;&nbsp;&nbsp;outG&nbsp;&nbsp;&nbsp;outB  
&nbsp;
### ![Image](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/136.jpg)&nbsp;&nbsp;&nbsp;LOCALMAP
*Local Map range using Input Min and Max range values mapped to New Min and New Max Values.   [0 - 100] = NORMALIZE     (Output not Clamped).*  
Useful to 'Stretch': NewMin=0 NewMax=100, to raw Contrast: NewMin=-20 NewMax=120, to Invert: NewMin=100 NewMax=0  or other things... .  
&nbsp;&nbsp;&nbsp;__Parameters (4):__
* Window Radius -	Integer&nbsp;&nbsp;&nbsp;Default 5
* New MIN -	From -100 to 200&nbsp;&nbsp;&nbsp;Default 0
* New MAX -	From -100 to 200&nbsp;&nbsp;&nbsp;Default 100
* Max Contrast -	From 10 to 200&nbsp;&nbsp;&nbsp;Default 20


Inputs: **1**&nbsp;&nbsp;&nbsp;In  
Outputs: **1**&nbsp;&nbsp;&nbsp;Out  
&nbsp;
### ![Image](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/167.jpg)&nbsp;&nbsp;&nbsp;LOCALNORM
*Change Local mean and variance to defined values.*  
 .  
&nbsp;&nbsp;&nbsp;__Parameters (6):__
* Radius  -	Integer&nbsp;&nbsp;&nbsp;Default 20
* New mean  -	From -1 to 1000&nbsp;&nbsp;&nbsp;Default 500
* New Variance  -	From 1 to 1000&nbsp;&nbsp;&nbsp;Default 100
* Limit  -	From 0 to 500&nbsp;&nbsp;&nbsp;Default 18
* Source  -	From 0 to 100&nbsp;&nbsp;&nbsp;Default 0
* Quality    :&nbsp;&nbsp;&nbsp;Default 0
  * medium
  * high
  * higher
  * low


Inputs: **1**&nbsp;&nbsp;&nbsp;in  
Outputs: **1**&nbsp;&nbsp;&nbsp;out  
&nbsp;
### ![Image](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/135.jpg)&nbsp;&nbsp;&nbsp;MAP
*Map range using Input Min-Max range values mapped to New Min and New Max Values.   [0 - 100] = NORMALIZE   (Output not Clamped).*  
Useful to 'Stretch': NewMin=0 NewMax=100, to raw Contrast: NewMin=-20 NewMax=120, to Invert: NewMin=100 NewMax=0  or other things... .  
&nbsp;&nbsp;&nbsp;__Parameters (2):__
* New MIN -	From -100 to 200&nbsp;&nbsp;&nbsp;Default 0
* New MAX -	From -100 to 200&nbsp;&nbsp;&nbsp;Default 100


Inputs: **1**&nbsp;&nbsp;&nbsp;In  
Outputs: **1**&nbsp;&nbsp;&nbsp;Out  
&nbsp;
### ![Image](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/139.jpg)&nbsp;&nbsp;&nbsp;MAP3
*Map range using Input Min and Max range values mapped to New Min and New Max Values.    [0 - 100] = NORMALIZE    (Output not Clamped).*  
Useful to 'Stretch': NewMin=0 NewMax=100, to raw Contrast: NewMin=-20 NewMax=120, to Invert: NewMin=100 NewMax=0  or other things... .  
&nbsp;&nbsp;&nbsp;__Parameters (2):__
* New MIN -	From -100 to 200&nbsp;&nbsp;&nbsp;Default 0
* New MAX -	From -100 to 200&nbsp;&nbsp;&nbsp;Default 100


Inputs: **3**&nbsp;&nbsp;&nbsp;R&nbsp;&nbsp;&nbsp;G&nbsp;&nbsp;&nbsp;B  
Outputs: **3**&nbsp;&nbsp;&nbsp;R&nbsp;&nbsp;&nbsp;G&nbsp;&nbsp;&nbsp;B  
&nbsp;
### ![Image](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/165.jpg)&nbsp;&nbsp;&nbsp;NORMALIZE
*Image Normalization: Change global mean and variance to defined values.*  
 .  
&nbsp;&nbsp;&nbsp;__Parameters (4):__
* New mean  -	From -1 to 1000&nbsp;&nbsp;&nbsp;Default 500
* New Variance  -	From -1 to 1000&nbsp;&nbsp;&nbsp;Default 100
* Do Not Clamp  -	ON/OFF&nbsp;&nbsp;&nbsp;Default 0
* Prop. Variance  -	ON/OFF&nbsp;&nbsp;&nbsp;Default 0


Inputs: **1**&nbsp;&nbsp;&nbsp;in  
Outputs: **1**&nbsp;&nbsp;&nbsp;out  
&nbsp;
### ![Image](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/166.jpg)&nbsp;&nbsp;&nbsp;NORMALIZE3
*Image Normalization: Change 3Channels global mean and variance to defined values.*  
 .  
&nbsp;&nbsp;&nbsp;__Parameters (4):__
* New mean  -	From -1 to 1000&nbsp;&nbsp;&nbsp;Default 500
* New Variance  -	From -1 to 1000&nbsp;&nbsp;&nbsp;Default 100
* Do Not Clamp  -	ON/OFF&nbsp;&nbsp;&nbsp;Default 0
* Prop. Variance  -	ON/OFF&nbsp;&nbsp;&nbsp;Default 0


Inputs: **3**&nbsp;&nbsp;&nbsp;in1&nbsp;&nbsp;&nbsp;in2&nbsp;&nbsp;&nbsp;in3  
Outputs: **3**&nbsp;&nbsp;&nbsp;out1&nbsp;&nbsp;&nbsp;out2&nbsp;&nbsp;&nbsp;out3  
&nbsp;
### ![Image](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/250.jpg)&nbsp;&nbsp;&nbsp;NRMLZD.VEC
*'Vector' Normalization.*  
Make input vector to have a length of 1 (with same direction).  .  
&nbsp;&nbsp;&nbsp;__Parameters (1):__
* Origin :&nbsp;&nbsp;&nbsp;Default 0
  * Origin 0
  * Origin 0.5


Inputs: **3**&nbsp;&nbsp;&nbsp;R&nbsp;&nbsp;&nbsp;G&nbsp;&nbsp;&nbsp;B  
Outputs: **3**&nbsp;&nbsp;&nbsp;R&nbsp;&nbsp;&nbsp;G&nbsp;&nbsp;&nbsp;B  
&nbsp;
### ![Image](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/188.jpg)&nbsp;&nbsp;&nbsp;TONEMAP
*Tone Mapping Single channel (Use ToneMap3 for all RGB channels).*  
This reduces the global contrast and increases the local contrast    .  
&nbsp;&nbsp;&nbsp;__Parameters (4):__
* Blur -	From 1 to 100&nbsp;&nbsp;&nbsp;Default 20
* Power -	From 1 to 100&nbsp;&nbsp;&nbsp;Default 30
* Blur Mode     :&nbsp;&nbsp;&nbsp;Default 2
  * Standard
  * Threshold(0.5)
  * NoHalo(FastEPS)
* pre stretch -	ON/OFF&nbsp;&nbsp;&nbsp;Default -1


Inputs: **1**&nbsp;&nbsp;&nbsp;Inp  
Outputs: **1**&nbsp;&nbsp;&nbsp;Out  
&nbsp;
### ![Image](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/187.jpg)&nbsp;&nbsp;&nbsp;TONEMAP3
*Tone Mapping (3 channels).*  
This reduces the global contrast and increases the local contrast    .  
&nbsp;&nbsp;&nbsp;__Parameters (5):__
* Blur -	From 1 to 100&nbsp;&nbsp;&nbsp;Default 20
* Power -	From 1 to 100&nbsp;&nbsp;&nbsp;Default 30
* Blur Mode     :&nbsp;&nbsp;&nbsp;Default 2
  * Standard
  * Threshold(0.5)
  * NoHalo(FastEPS)
* Desaturation -	From 0 to 100&nbsp;&nbsp;&nbsp;Default 0
* pre stretch -	ON/OFF&nbsp;&nbsp;&nbsp;Default -1


Inputs: **3**&nbsp;&nbsp;&nbsp;R&nbsp;&nbsp;&nbsp;G&nbsp;&nbsp;&nbsp;B  
Outputs: **3**&nbsp;&nbsp;&nbsp;R&nbsp;&nbsp;&nbsp;G&nbsp;&nbsp;&nbsp;B  
&nbsp;
### ![Image](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/246.jpg)&nbsp;&nbsp;&nbsp;WHITEBAL.
*WhiteBalance using Gray-World assumption.*  
The Gray World Assumption is a white balance method that assumes that your scene, on average, is a neutral gray. 
So it Moves a and b of CieLab colorspace so that their averages stay at middle values (Gray).  


Inputs: **3**&nbsp;&nbsp;&nbsp;R&nbsp;&nbsp;&nbsp;G&nbsp;&nbsp;&nbsp;B  
Outputs: **3**&nbsp;&nbsp;&nbsp;R&nbsp;&nbsp;&nbsp;G&nbsp;&nbsp;&nbsp;B  
&nbsp;
### ![Image](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/219.jpg)&nbsp;&nbsp;&nbsp;ABS
*Absoulte Values.*  
.  


Inputs: **1**&nbsp;&nbsp;&nbsp;In  
Outputs: **1**&nbsp;&nbsp;&nbsp;Out  
&nbsp;
### ![Image](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/233.jpg)&nbsp;&nbsp;&nbsp;ABS3
*Absoulte Values (3 channels).*  
.  


Inputs: **3**&nbsp;&nbsp;&nbsp;1&nbsp;&nbsp;&nbsp;2&nbsp;&nbsp;&nbsp;3  
Outputs: **3**&nbsp;&nbsp;&nbsp;1&nbsp;&nbsp;&nbsp;2&nbsp;&nbsp;&nbsp;3  
&nbsp;
### ![Image](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/085.jpg)&nbsp;&nbsp;&nbsp;ADD
*Add a constant Value to Input.*  
.  
&nbsp;&nbsp;&nbsp;__Parameters (2):__
* value -	From -100 to 100&nbsp;&nbsp;&nbsp;Default 0
* Do Clamp -	ON/OFF&nbsp;&nbsp;&nbsp;Default 0


Inputs: **1**&nbsp;&nbsp;&nbsp;Input  
Outputs: **1**&nbsp;&nbsp;&nbsp;Output  
&nbsp;
### ![Image](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/029.jpg)&nbsp;&nbsp;&nbsp;ADD3
*Add/Sub RGB Values  (it can be used even with other channels types).*  
An easy way to tweak RGB(or 3 channels) by specifing values to add/subtract.  
&nbsp;&nbsp;&nbsp;__Parameters (4):__
* RED / Ch1 -	From -100 to 100&nbsp;&nbsp;&nbsp;Default 0
* GREEN / Ch2 -	From -100 to 100&nbsp;&nbsp;&nbsp;Default 0
* BLUE / Ch3 -	From -100 to 100&nbsp;&nbsp;&nbsp;Default 0
* Do Clamp -	ON/OFF&nbsp;&nbsp;&nbsp;Default 0


Inputs: **3**&nbsp;&nbsp;&nbsp;red &nbsp;&nbsp;&nbsp;green &nbsp;&nbsp;&nbsp;blue   
Outputs: **3**&nbsp;&nbsp;&nbsp;R &nbsp;&nbsp;&nbsp;G &nbsp;&nbsp;&nbsp;B   
&nbsp;
### ![Image](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/214.jpg)&nbsp;&nbsp;&nbsp;CLAMP
*Clamp between 2 values.*  
.  
&nbsp;&nbsp;&nbsp;__Parameters (3):__
* value FROM       -	Integer&nbsp;&nbsp;&nbsp;Default 0
* value TO       -	Integer&nbsp;&nbsp;&nbsp;Default 1000
* Outside  -	From -1 to 1000&nbsp;&nbsp;&nbsp;Default -1


Inputs: **1**&nbsp;&nbsp;&nbsp;In  
Outputs: **1**&nbsp;&nbsp;&nbsp;Out  
&nbsp;
### ![Image](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/052.jpg)&nbsp;&nbsp;&nbsp;CLAMP01
*Clamp channel values between 0 and 1 - The Outputs of some modules can be outside of 0-1 range.*  
.  


Inputs: **1**&nbsp;&nbsp;&nbsp;In  
Outputs: **1**&nbsp;&nbsp;&nbsp;Out  
&nbsp;
### ![Image](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/220.jpg)&nbsp;&nbsp;&nbsp;CLAMP3
*Clamp between 2 values (3 Channels).*  
.  
&nbsp;&nbsp;&nbsp;__Parameters (3):__
* value FROM       -	Integer&nbsp;&nbsp;&nbsp;Default 0
* value TO       -	Integer&nbsp;&nbsp;&nbsp;Default 1000
* Outside  -	From -1 to 1000&nbsp;&nbsp;&nbsp;Default -1


Inputs: **3**&nbsp;&nbsp;&nbsp;I1&nbsp;&nbsp;&nbsp;I2&nbsp;&nbsp;&nbsp;I3  
Outputs: **3**&nbsp;&nbsp;&nbsp;O1&nbsp;&nbsp;&nbsp;O2&nbsp;&nbsp;&nbsp;O3  
&nbsp;
### ![Image](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/168.jpg)&nbsp;&nbsp;&nbsp;COLORMATRIX
*Color Matrix.*  
 .  
&nbsp;&nbsp;&nbsp;__Parameters (10):__
* Red > Red  -	From 0 to 1000&nbsp;&nbsp;&nbsp;Default 1000
* Red > Green  -	From 0 to 1000&nbsp;&nbsp;&nbsp;Default 0
* Red > Blu  -	From 0 to 1000&nbsp;&nbsp;&nbsp;Default 0
* Green > Red  -	From 0 to 1000&nbsp;&nbsp;&nbsp;Default 0
* Green > Green  -	From 0 to 1000&nbsp;&nbsp;&nbsp;Default 1000
* Green > Blu  -	From 0 to 1000&nbsp;&nbsp;&nbsp;Default 0
* Blu > Red  -	From 0 to 1000&nbsp;&nbsp;&nbsp;Default 0
* Blu > Green  -	From 0 to 1000&nbsp;&nbsp;&nbsp;Default 0
* Blu > Blu  -	From 0 to 1000&nbsp;&nbsp;&nbsp;Default 1000
* Normalize :&nbsp;&nbsp;&nbsp;Default 0
  * None
  * Input
  * Output
  * Both


Inputs: **3**&nbsp;&nbsp;&nbsp;in1&nbsp;&nbsp;&nbsp;in2&nbsp;&nbsp;&nbsp;in3  
Outputs: **3**&nbsp;&nbsp;&nbsp;out1&nbsp;&nbsp;&nbsp;out2&nbsp;&nbsp;&nbsp;out3  
&nbsp;
### ![Image](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/224.jpg)&nbsp;&nbsp;&nbsp;DCT
*Pure Discrete Cosine Transform.*  
.  


Inputs: **1**&nbsp;&nbsp;&nbsp;In  
Outputs: **1**&nbsp;&nbsp;&nbsp;Out  
&nbsp;
### ![Image](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/046.jpg)&nbsp;&nbsp;&nbsp;EXP-LOG
*Perform Exp() or Log() function. More precisely: EXP=(Exp(X)-1)/(Exp(1)-1), LOG=Log(X*(Exp(1)-1)+1).*  
.  
&nbsp;&nbsp;&nbsp;__Parameters (1):__
* Exp or Log   :&nbsp;&nbsp;&nbsp;Default 0
  * Exp
  * Log


Inputs: **1**&nbsp;&nbsp;&nbsp;X  
Outputs: **1**&nbsp;&nbsp;&nbsp;Y  
&nbsp;
### ![Image](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/076.jpg)&nbsp;&nbsp;&nbsp;FORMULA
*Formula - Custom Formula ...*  
.  
&nbsp;&nbsp;&nbsp;__Parameters (1):__
* Formula&nbsp;&nbsp;&nbsp;Default 0


Inputs: **1**&nbsp;&nbsp;&nbsp;X  
Outputs: **1**&nbsp;&nbsp;&nbsp;Out  
&nbsp;
### ![Image](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/079.jpg)&nbsp;&nbsp;&nbsp;FORMULA2
*Formula2 - 2 inputs Custom Formula ...*  
.  
&nbsp;&nbsp;&nbsp;__Parameters (1):__
* Formula&nbsp;&nbsp;&nbsp;Default 0


Inputs: **2**&nbsp;&nbsp;&nbsp;Inp1 [X] &nbsp;&nbsp;&nbsp;Inp2 [X2]   
Outputs: **1**&nbsp;&nbsp;&nbsp;Out  
&nbsp;
### ![Image](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/080.jpg)&nbsp;&nbsp;&nbsp;FORMULA3
*Formula3 - 3 inputs Custom Formula ...*  
.  
&nbsp;&nbsp;&nbsp;__Parameters (1):__
* Formula&nbsp;&nbsp;&nbsp;Default 0


Inputs: **3**&nbsp;&nbsp;&nbsp;Inp1 [X] &nbsp;&nbsp;&nbsp;Inp2 [X2] &nbsp;&nbsp;&nbsp;Inp3 [X3]   
Outputs: **1**&nbsp;&nbsp;&nbsp;Out  
&nbsp;
### ![Image](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/203.jpg)&nbsp;&nbsp;&nbsp;FORMURGB
*FormulaRGB - 3 inputs 3 Outputs Custom Formulas.*  
.  
&nbsp;&nbsp;&nbsp;__Parameters (3):__
* Formula&nbsp;&nbsp;&nbsp;Default 0
* Formula&nbsp;&nbsp;&nbsp;Default 0
* Formula&nbsp;&nbsp;&nbsp;Default 0


Inputs: **3**&nbsp;&nbsp;&nbsp;Inp1 [R] &nbsp;&nbsp;&nbsp;Inp2 [G] &nbsp;&nbsp;&nbsp;Inp3 [B]   
Outputs: **3**&nbsp;&nbsp;&nbsp;Out [R]&nbsp;&nbsp;&nbsp;Out [G]&nbsp;&nbsp;&nbsp;Out [B]  
&nbsp;
### ![Image](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/227.jpg)&nbsp;&nbsp;&nbsp;GAIN
*Inigo Quilez Gain.*  
Remapping the unit interval into the unit interval by expanding the sides and compressing the center.
 This was a common function in RSL tutorials (the Renderman Shading Language). k=1 is the identity curve, k<1 produces the classic gain() shape, and k>1 produces "s" shaped curces. The curves are symmetric (and inverse) for k=a and k=1/a.  
&nbsp;&nbsp;&nbsp;__Parameters (3):__
* Power -	Integer&nbsp;&nbsp;&nbsp;Default 100
* pass through -	From 1 to 99&nbsp;&nbsp;&nbsp;Default 50
* Through Mean -	ON/OFF&nbsp;&nbsp;&nbsp;Default 0


Inputs: **1**&nbsp;&nbsp;&nbsp;In  
Outputs: **1**&nbsp;&nbsp;&nbsp;Out  
&nbsp;
### ![Image](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/228.jpg)&nbsp;&nbsp;&nbsp;GAIN3
*Inigo Quilez Gain (3 Channels).*  
Remapping the unit interval into the unit interval by expanding the sides and compressing the center.
 This was a common function in RSL tutorials (the Renderman Shading Language). k=1 is the identity curve, k<1 produces the classic gain() shape, and k>1 produces "s" shaped curces. The curves are symmetric (and inverse) for k=a and k=1/a.  
&nbsp;&nbsp;&nbsp;__Parameters (3):__
* Power -	Integer&nbsp;&nbsp;&nbsp;Default 100
* pass through -	From 1 to 99&nbsp;&nbsp;&nbsp;Default 50
* Through Mean -	ON/OFF&nbsp;&nbsp;&nbsp;Default 0


Inputs: **3**&nbsp;&nbsp;&nbsp;1&nbsp;&nbsp;&nbsp;2&nbsp;&nbsp;&nbsp;3  
Outputs: **3**&nbsp;&nbsp;&nbsp;1&nbsp;&nbsp;&nbsp;2&nbsp;&nbsp;&nbsp;3  
&nbsp;
### ![Image](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/225.jpg)&nbsp;&nbsp;&nbsp;IDCT
*Pure Inverse Discrete Cosine Transform.*  
.  


Inputs: **1**&nbsp;&nbsp;&nbsp;In  
Outputs: **1**&nbsp;&nbsp;&nbsp;Out  
&nbsp;
### ![Image](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/008.jpg)&nbsp;&nbsp;&nbsp;INVERT
*Invert a channel: Output = 1 - Input.*  
Just invert the input.  (Output = 1 - input , Eg : out = 1 - 0.2 = 0.8 ).  
&nbsp;&nbsp;&nbsp;__Parameters (1):__
* ByPass -	ON/OFF&nbsp;&nbsp;&nbsp;Default 0


Inputs: **1**&nbsp;&nbsp;&nbsp;Input  
Outputs: **1**&nbsp;&nbsp;&nbsp;Output  
&nbsp;
### ![Image](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/200.jpg)&nbsp;&nbsp;&nbsp;INVERT3
*Invert 3 channels: Output = 1 - Input.*  
Just invert the input.  (Output = 1 - input , Eg : out = 1 - 0.2 = 0.8 ).  
&nbsp;&nbsp;&nbsp;__Parameters (1):__
* ByPass -	ON/OFF&nbsp;&nbsp;&nbsp;Default 0


Inputs: **3**&nbsp;&nbsp;&nbsp;R&nbsp;&nbsp;&nbsp;G&nbsp;&nbsp;&nbsp;B  
Outputs: **3**&nbsp;&nbsp;&nbsp;R&nbsp;&nbsp;&nbsp;G&nbsp;&nbsp;&nbsp;B  
&nbsp;
### ![Image](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/229.jpg)&nbsp;&nbsp;&nbsp;LOCALGAIN
*Local (Inigo Quilez) Gain.*  
.  
&nbsp;&nbsp;&nbsp;__Parameters (2):__
* Power -	Integer&nbsp;&nbsp;&nbsp;Default 100
* Local Size -	From 1 to 100&nbsp;&nbsp;&nbsp;Default 25


Inputs: **1**&nbsp;&nbsp;&nbsp;In  
Outputs: **1**&nbsp;&nbsp;&nbsp;Out  
&nbsp;
### ![Image](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/230.jpg)&nbsp;&nbsp;&nbsp;LOCALGAIN3
*Local (Inigo Quilez) Gain   (3 Channels).*  
.  
&nbsp;&nbsp;&nbsp;__Parameters (2):__
* Power -	Integer&nbsp;&nbsp;&nbsp;Default 100
* Local Size -	From 1 to 100&nbsp;&nbsp;&nbsp;Default 25


Inputs: **3**&nbsp;&nbsp;&nbsp;1&nbsp;&nbsp;&nbsp;2&nbsp;&nbsp;&nbsp;3  
Outputs: **3**&nbsp;&nbsp;&nbsp;1&nbsp;&nbsp;&nbsp;2&nbsp;&nbsp;&nbsp;3  
&nbsp;
### ![Image](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/198.jpg)&nbsp;&nbsp;&nbsp;MEAN
*Arithmetic Harmonic Contraharmonic and Geometric mean.*  
    .  
&nbsp;&nbsp;&nbsp;__Parameters (4):__
* Radius -	Integer&nbsp;&nbsp;&nbsp;Default 5
* Select mode      :&nbsp;&nbsp;&nbsp;Default 0
  * Arithmetic
  * Harmonic
  * Geometric
  * Contraharmonic
  * AlphaTrimmed
* Round -	ON/OFF&nbsp;&nbsp;&nbsp;Default 0
* Alpha trim -	From 1 to 48&nbsp;&nbsp;&nbsp;Default 20


Inputs: **1**&nbsp;&nbsp;&nbsp;In  
Outputs: **1**&nbsp;&nbsp;&nbsp;Out  
&nbsp;
### ![Image](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/199.jpg)&nbsp;&nbsp;&nbsp;MEAN3
*Arithmetic Harmonic Contraharmonic and Geometric mean.*  
    .  
&nbsp;&nbsp;&nbsp;__Parameters (3):__
* Radius -	Integer&nbsp;&nbsp;&nbsp;Default 5
* Select mode      :&nbsp;&nbsp;&nbsp;Default 0
  * Arithmetic
  * Harmonic
  * Geometric
  * Contraharmonic
* Round -	ON/OFF&nbsp;&nbsp;&nbsp;Default 0


Inputs: **3**&nbsp;&nbsp;&nbsp;R&nbsp;&nbsp;&nbsp;G&nbsp;&nbsp;&nbsp;B  
Outputs: **3**&nbsp;&nbsp;&nbsp;R&nbsp;&nbsp;&nbsp;G&nbsp;&nbsp;&nbsp;B  
&nbsp;
### ![Image](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/005.jpg)&nbsp;&nbsp;&nbsp;MUL
*multiply by a Value (base 0.5 means an X shift by -0.5).*  
This simply multiply the input by a given value. The Value is expressed in % , so 200 means multiply by 2.  
&nbsp;&nbsp;&nbsp;__Parameters (2):__
* Value/100  -	Integer&nbsp;&nbsp;&nbsp;Default 100
* Based 0.5 -	ON/OFF&nbsp;&nbsp;&nbsp;Default 0


Inputs: **1**&nbsp;&nbsp;&nbsp;X  
Outputs: **1**&nbsp;&nbsp;&nbsp;Y  
&nbsp;
### ![Image](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/145.jpg)&nbsp;&nbsp;&nbsp;MUL3
*multiply 3 channels by a Value (base 0.5 means an X shift by -0.5).*  
This simply multiply the 3 input by 3 given values. The Values are expressed in % , so 200 means multiply by 2.  
&nbsp;&nbsp;&nbsp;__Parameters (4):__
* Ch1 Mul by XXX%  -	Integer&nbsp;&nbsp;&nbsp;Default 100
* Ch2 Mul by XXX%  -	Integer&nbsp;&nbsp;&nbsp;Default 100
* Ch3 Mul by XXX%  -	Integer&nbsp;&nbsp;&nbsp;Default 100
* Based 0.5 -	ON/OFF&nbsp;&nbsp;&nbsp;Default 0


Inputs: **3**&nbsp;&nbsp;&nbsp;X1&nbsp;&nbsp;&nbsp;X2&nbsp;&nbsp;&nbsp;X3  
Outputs: **3**&nbsp;&nbsp;&nbsp;Y1&nbsp;&nbsp;&nbsp;Y2&nbsp;&nbsp;&nbsp;Y3  
&nbsp;
### ![Image](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/031.jpg)&nbsp;&nbsp;&nbsp;POW
*Standard Power.*  
Standard Power. It can be used for forward/inverse Gamma correction. Or, using it with Saturation channel, saturate/desaturate in a manner similar to other softwares known clarity filter.  
&nbsp;&nbsp;&nbsp;__Parameters (2):__
* Value/100  -	Integer&nbsp;&nbsp;&nbsp;Default 100
* Negative Inputs -	ON/OFF&nbsp;&nbsp;&nbsp;Default 0


Inputs: **1**&nbsp;&nbsp;&nbsp;In  
Outputs: **1**&nbsp;&nbsp;&nbsp;Out  
&nbsp;
### ![Image](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/146.jpg)&nbsp;&nbsp;&nbsp;POW3
*Standard Power on 3 Channels.*  
Standard Power. It can be used for forward/inverse Gamma correction. Or, using it with Saturation channel, saturate/desaturate in a manner similar to other softwares known clarity filter.  
&nbsp;&nbsp;&nbsp;__Parameters (2):__
* Value/100  -	Integer&nbsp;&nbsp;&nbsp;Default 100
* Negative Inputs -	ON/OFF&nbsp;&nbsp;&nbsp;Default 0


Inputs: **3**&nbsp;&nbsp;&nbsp;1&nbsp;&nbsp;&nbsp;2&nbsp;&nbsp;&nbsp;3  
Outputs: **3**&nbsp;&nbsp;&nbsp;1&nbsp;&nbsp;&nbsp;2&nbsp;&nbsp;&nbsp;3  
&nbsp;
### ![Image](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/004.jpg)&nbsp;&nbsp;&nbsp;POWEX
*high values decrease contrast, Low Values Increase Contrast - Special Kind of Power function (see PDF).*  
This special Kind of power work so: It divide the input in Above 0.5 or mean and Below 0.5 or mean.
Then each part is consider as in a range 0-1 and the Power applied to Lower Part is the Inverse of the Power applied to higher part.
It is very useful to Increase values above 0.5/mean and decrease the values below this value.
Look PDF for a graph of this function.  
&nbsp;&nbsp;&nbsp;__Parameters (2):__
* Based on Mean -	ON/OFF&nbsp;&nbsp;&nbsp;Default 0
* Value/100  -	Integer&nbsp;&nbsp;&nbsp;Default 100


Inputs: **1**&nbsp;&nbsp;&nbsp;X  
Outputs: **1**&nbsp;&nbsp;&nbsp;Y  
&nbsp;
### ![Image](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/171.jpg)&nbsp;&nbsp;&nbsp;POWEX3
*high values decrease contrast, Low Values Increase Contrast - Special Kind of Power function (see PDF).*  
This special Kind of power work so: It divide the input in Above 0.5 or mean and Below 0.5 or mean.
Then each part is consider as in a range 0-1 and the Power applied to Lower Part is the Inverse of the Power applied to higher part.
It is very useful to Increase values above 0.5/mean and decrease the values below this value.
Look PDF for a graph of this function.  
&nbsp;&nbsp;&nbsp;__Parameters (2):__
* Mean point:&nbsp;&nbsp;&nbsp;Default 2
  * 0.5
  * Global Mean
  * Per channel means
* Value/100  -	Integer&nbsp;&nbsp;&nbsp;Default 100


Inputs: **3**&nbsp;&nbsp;&nbsp;1&nbsp;&nbsp;&nbsp;2&nbsp;&nbsp;&nbsp;3  
Outputs: **3**&nbsp;&nbsp;&nbsp;1&nbsp;&nbsp;&nbsp;2&nbsp;&nbsp;&nbsp;3  
&nbsp;
### ![Image](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/207.jpg)&nbsp;&nbsp;&nbsp;SMOOTHMM
*Smooth Min/Max.*  
.  
&nbsp;&nbsp;&nbsp;__Parameters (1):__
* min <-> max  -	From -200 to 200&nbsp;&nbsp;&nbsp;Default -10


Inputs: **2**&nbsp;&nbsp;&nbsp;1 &nbsp;&nbsp;&nbsp;2   
Outputs: **1**&nbsp;&nbsp;&nbsp;Out   
&nbsp;
### ![Image](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/033.jpg)&nbsp;&nbsp;&nbsp;SMOOTHSTP
*Smooth Step (Threshold).*  
Perform smoothStep look  C/C++ example at https://en.wikipedia.org/wiki/Smoothstep.
(It can be used as threshold).  
&nbsp;&nbsp;&nbsp;__Parameters (2):__
* To -	From 0 to 1000&nbsp;&nbsp;&nbsp;Default 750
* From -	From 0 to 1000&nbsp;&nbsp;&nbsp;Default 250


Inputs: **1**&nbsp;&nbsp;&nbsp;X  
Outputs: **1**&nbsp;&nbsp;&nbsp;Y  
&nbsp;
### ![Image](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/102.jpg)&nbsp;&nbsp;&nbsp;STDDEV
*Standard Deviation.*  
.  
&nbsp;&nbsp;&nbsp;__Parameters (3):__
*      -	Integer&nbsp;&nbsp;&nbsp;Default 5
* Mul Factor    -	From 10 to 100&nbsp;&nbsp;&nbsp;Default 1
* Output Invert -	ON/OFF&nbsp;&nbsp;&nbsp;Default 0


Inputs: **1**&nbsp;&nbsp;&nbsp;In  
Outputs: **1**&nbsp;&nbsp;&nbsp;out  
&nbsp;
### ![Image](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/103.jpg)&nbsp;&nbsp;&nbsp;STDDEV3
*Standard Deviation 3.*  
.  
&nbsp;&nbsp;&nbsp;__Parameters (3):__
*      -	Integer&nbsp;&nbsp;&nbsp;Default 5
* Mul Factor    -	From 10 to 100&nbsp;&nbsp;&nbsp;Default 1
* Output Invert -	ON/OFF&nbsp;&nbsp;&nbsp;Default 0


Inputs: **3**&nbsp;&nbsp;&nbsp;red&nbsp;&nbsp;&nbsp;green&nbsp;&nbsp;&nbsp;blue  
Outputs: **3**&nbsp;&nbsp;&nbsp;red&nbsp;&nbsp;&nbsp;green&nbsp;&nbsp;&nbsp;blue  
&nbsp;
### ![Image](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/010.jpg)&nbsp;&nbsp;&nbsp;VALUE
*A constant Value (No input, only 1 output).*  
Just a constant value (a flat surface).  
&nbsp;&nbsp;&nbsp;__Parameters (1):__
* Constant Value /100  -	Integer&nbsp;&nbsp;&nbsp;Default 100


Inputs: **0**  
Outputs: **1**&nbsp;&nbsp;&nbsp;Constant  
&nbsp;
### ![Image](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/126.jpg)&nbsp;&nbsp;&nbsp;VALUE3
*3 constant Values (No input, only 3 outputs).*  
Just 3 constant values (3 flat surfaces).  
&nbsp;&nbsp;&nbsp;__Parameters (5):__
* Constant Value /100  -	Integer&nbsp;&nbsp;&nbsp;Default 100
* Constant Value /100  -	Integer&nbsp;&nbsp;&nbsp;Default 100
* Constant Value /100  -	Integer&nbsp;&nbsp;&nbsp;Default 100
* Use below List -	ON/OFF&nbsp;&nbsp;&nbsp;Default 0
* Color List      :&nbsp;&nbsp;&nbsp;Default 0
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
Outputs: **3**&nbsp;&nbsp;&nbsp;K 1&nbsp;&nbsp;&nbsp;K 2&nbsp;&nbsp;&nbsp;K 3  
&nbsp;
### ![Image](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/016.jpg)&nbsp;&nbsp;&nbsp;K-MEAN1D
*Set N of Clusters.*  
Perform a K-Mean clusterization. Initial clusters are choosen in a way (not random) to have always the same output.  
&nbsp;&nbsp;&nbsp;__Parameters (1):__
* Clusters -	Integer&nbsp;&nbsp;&nbsp;Default 2


Inputs: **1**&nbsp;&nbsp;&nbsp;Input  
Outputs: **1**&nbsp;&nbsp;&nbsp;Output  
&nbsp;
### ![Image](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/017.jpg)&nbsp;&nbsp;&nbsp;K-MEAN2D
*Set N of Clusters.*  
Perform a 2D K-Mean clusterization. Initial clusters are choosen in a way (not random) to have always the same output.  
&nbsp;&nbsp;&nbsp;__Parameters (1):__
* Clusters -	Integer&nbsp;&nbsp;&nbsp;Default 2


Inputs: **2**&nbsp;&nbsp;&nbsp;Input 1&nbsp;&nbsp;&nbsp;Input 2  
Outputs: **2**&nbsp;&nbsp;&nbsp;Output 1&nbsp;&nbsp;&nbsp;Output 2  
&nbsp;
### ![Image](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/018.jpg)&nbsp;&nbsp;&nbsp;K-MEAN3D
*Set N of Clusters.*  
Perform a 3D K-Mean clusterization. Initial clusters are choosen in a way (not random) to have always the same output.  
&nbsp;&nbsp;&nbsp;__Parameters (1):__
* Clusters -	Integer&nbsp;&nbsp;&nbsp;Default 2


Inputs: **3**&nbsp;&nbsp;&nbsp;Input 1&nbsp;&nbsp;&nbsp;Input 2&nbsp;&nbsp;&nbsp;Input 3  
Outputs: **3**&nbsp;&nbsp;&nbsp;Output 1&nbsp;&nbsp;&nbsp;Output 2&nbsp;&nbsp;&nbsp;Output 3  
&nbsp;
### ![Image](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/190.jpg)&nbsp;&nbsp;&nbsp;QUANTGNG3
*Growning Neural Gas Quantization.*  
.  
&nbsp;&nbsp;&nbsp;__Parameters (1):__
* Levels -	Integer&nbsp;&nbsp;&nbsp;Default 2


Inputs: **3**&nbsp;&nbsp;&nbsp;R&nbsp;&nbsp;&nbsp;G&nbsp;&nbsp;&nbsp;B  
Outputs: **3**&nbsp;&nbsp;&nbsp;R&nbsp;&nbsp;&nbsp;G&nbsp;&nbsp;&nbsp;B  
&nbsp;
### ![Image](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/078.jpg)&nbsp;&nbsp;&nbsp;QUANTIZE
*Simple quantization.*  
.  
&nbsp;&nbsp;&nbsp;__Parameters (2):__
* N of segments (min=2) -	Integer&nbsp;&nbsp;&nbsp;Default 2
* Method     :&nbsp;&nbsp;&nbsp;Default 1
  * Uniform
  * Histogram Based


Inputs: **1**&nbsp;&nbsp;&nbsp;In  
Outputs: **1**&nbsp;&nbsp;&nbsp;Out  
&nbsp;
### ![Image](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/059.jpg)&nbsp;&nbsp;&nbsp;8COLORS
*Retro 8Colors style.*  
.  
&nbsp;&nbsp;&nbsp;__Parameters (2):__
* Dot Size -	From 1 to 32&nbsp;&nbsp;&nbsp;Default 50
* Gap Size -	From 0 to 16&nbsp;&nbsp;&nbsp;Default 50


Inputs: **3**&nbsp;&nbsp;&nbsp;R&nbsp;&nbsp;&nbsp;G&nbsp;&nbsp;&nbsp;B  
Outputs: **3**&nbsp;&nbsp;&nbsp;R&nbsp;&nbsp;&nbsp;G&nbsp;&nbsp;&nbsp;B  
&nbsp;
### ![Image](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/174.jpg)&nbsp;&nbsp;&nbsp;AUS
*developing/testing pourpose  WIP! DO NOT USE!.*  
WIP do not use!!! .  


Inputs: **3**&nbsp;&nbsp;&nbsp;in&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;  
Outputs: **1**&nbsp;&nbsp;&nbsp;out  
&nbsp;
### ![Image](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/081.jpg)&nbsp;&nbsp;&nbsp;BCS
*Brightness Contrast Saturation  (RGB).*  
.  
&nbsp;&nbsp;&nbsp;__Parameters (3):__
* Brightness -	From -100 to 100&nbsp;&nbsp;&nbsp;Default 0
* Contrast -	From -100 to 100&nbsp;&nbsp;&nbsp;Default 0
* Saturation -	From -100 to 200&nbsp;&nbsp;&nbsp;Default 0


Inputs: **3**&nbsp;&nbsp;&nbsp;R&nbsp;&nbsp;&nbsp;G&nbsp;&nbsp;&nbsp;B  
Outputs: **3**&nbsp;&nbsp;&nbsp;R&nbsp;&nbsp;&nbsp;G&nbsp;&nbsp;&nbsp;B  
&nbsp;
### ![Image](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/034.jpg)&nbsp;&nbsp;&nbsp;BORDERS
*Darker Borders /  Vignetting.*  
A nice kind of Borders/Vignetting. It can be smoothed and Black/White.  
&nbsp;&nbsp;&nbsp;__Parameters (3):__
* Inner -	From 1 to 100&nbsp;&nbsp;&nbsp;Default 60
* Outer -	From 1 to 100&nbsp;&nbsp;&nbsp;Default 80
* Choose type  :&nbsp;&nbsp;&nbsp;Default 1
  * Black
  * White


Inputs: **1**&nbsp;&nbsp;&nbsp;In  
Outputs: **1**&nbsp;&nbsp;&nbsp;Out  
&nbsp;
### ![Image](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/130.jpg)&nbsp;&nbsp;&nbsp;CANNYEDGE
*Canny Edge Detector (WIP).*  
Standard Canny Edge Detector .  
&nbsp;&nbsp;&nbsp;__Parameters (4):__
* Blur  -	From 0 to 1000&nbsp;&nbsp;&nbsp;Default 0
* LOW Threshold -	From 0 to 1000&nbsp;&nbsp;&nbsp;Default 0
* high Threshold -	From 0 to 1000&nbsp;&nbsp;&nbsp;Default 0
* Invert -	ON/OFF&nbsp;&nbsp;&nbsp;Default 0


Inputs: **1**&nbsp;&nbsp;&nbsp;In  
Outputs: **1**&nbsp;&nbsp;&nbsp;Out  
&nbsp;
### ![Image](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/022.jpg)&nbsp;&nbsp;&nbsp;CARTMEV2
*perform an Effect similar to LC (but separable) taken from an old program.*  
An effect ported from CartoonizeMe V2.0 (by MiorSoft). Try to see the results.  
&nbsp;&nbsp;&nbsp;__Parameters (3):__
* Amount -	From 0 to 500&nbsp;&nbsp;&nbsp;Default 100
* Extra Iterations  -	Integer&nbsp;&nbsp;&nbsp;Default 0
* + Bilateral  -	ON/OFF&nbsp;&nbsp;&nbsp;Default 0


Inputs: **1**&nbsp;&nbsp;&nbsp;Input  
Outputs: **1**&nbsp;&nbsp;&nbsp;Output  
&nbsp;
### ![Image](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/119.jpg)&nbsp;&nbsp;&nbsp;CHROMAK
*Chromakey Blend (1st 3 inputs: Main Image, Last 3 Input: BackGround Image)  (The replacement is based on RGB-replace Hue).*  
The replacement is based on RGB-replace Hue.  
&nbsp;&nbsp;&nbsp;__Parameters (6):__
* replace RED   -	From 0 to 255&nbsp;&nbsp;&nbsp;Default 0
* replace GREEN   -	From 0 to 255&nbsp;&nbsp;&nbsp;Default 0
* replace BLUE   -	From 0 to 255&nbsp;&nbsp;&nbsp;Default 0
* Threshold -	From 0 to 100&nbsp;&nbsp;&nbsp;Default 0
* Smoothing -	From 1 to 100&nbsp;&nbsp;&nbsp;Default 1
* PNG Export -	ON/OFF&nbsp;&nbsp;&nbsp;Default 0


Inputs: **6**&nbsp;&nbsp;&nbsp;R&nbsp;&nbsp;&nbsp;G&nbsp;&nbsp;&nbsp;B&nbsp;&nbsp;&nbsp;R2&nbsp;&nbsp;&nbsp;G2&nbsp;&nbsp;&nbsp;B2  
Outputs: **3**&nbsp;&nbsp;&nbsp;R&nbsp;&nbsp;&nbsp;G&nbsp;&nbsp;&nbsp;B  
&nbsp;
### ![Image](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/173.jpg)&nbsp;&nbsp;&nbsp;CORNERS
*SUSAN corners detection.*  
.  
&nbsp;&nbsp;&nbsp;__Parameters (2):__
* Algorithm:&nbsp;&nbsp;&nbsp;Default 0
  * SUSAN
* Diff.Threshold  -	From 1 to 99&nbsp;&nbsp;&nbsp;Default 10


Inputs: **1**&nbsp;&nbsp;&nbsp;in  
Outputs: **1**&nbsp;&nbsp;&nbsp;out  
&nbsp;
### ![Image](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/024.jpg)&nbsp;&nbsp;&nbsp;DCT-BP
*EXPERIMENTAL Discrete Cosine Transform Band Pass.*  
This is an interesting experimental  Discrete Cosine Transform Band Pass/cut. It can be used to extract only some ''Frequencies'' from the input.  
&nbsp;&nbsp;&nbsp;__Parameters (6):__
* Pass Band or Cut Band:&nbsp;&nbsp;&nbsp;Default 0
  * Pass
  * Cut
* Peak -	From 0 to 1000&nbsp;&nbsp;&nbsp;Default 500
* Low -	From -1 to 1000&nbsp;&nbsp;&nbsp;Default 0
* High -	From 0 to 1001&nbsp;&nbsp;&nbsp;Default 700
* Base Mode 

KEEP BASE = No overall luminance change 
NO BASE = Positve and negative output values 
HALF = Halftone Overall luminance value 
:&nbsp;&nbsp;&nbsp;Default 0
  * Keep Base
  * No Base
  * 0.5 (Half)
* Amplify -	From 100 to 400&nbsp;&nbsp;&nbsp;Default 200


Inputs: **1**&nbsp;&nbsp;&nbsp;in  
Outputs: **1**&nbsp;&nbsp;&nbsp;out  
&nbsp;
### ![Image](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/164.jpg)&nbsp;&nbsp;&nbsp;DCTEQU
*Discrete Cosine Transform Equalizer.*  
 .  
&nbsp;&nbsp;&nbsp;__Parameters (10):__
* 0/8 (000) -	From 0 to 2000&nbsp;&nbsp;&nbsp;Default 1000
* 1/8 (125) -	From 0 to 2000&nbsp;&nbsp;&nbsp;Default 1000
* 2/8 (250) -	From 0 to 2000&nbsp;&nbsp;&nbsp;Default 1000
* 3/8 (375) -	From 0 to 2000&nbsp;&nbsp;&nbsp;Default 1000
* 4/8 (500) -	From 0 to 2000&nbsp;&nbsp;&nbsp;Default 1000
* 5/8 (625) -	From 0 to 2000&nbsp;&nbsp;&nbsp;Default 1000
* 6/8 (750) -	From 0 to 2000&nbsp;&nbsp;&nbsp;Default 1000
* 7/8 (875) -	From 0 to 2000&nbsp;&nbsp;&nbsp;Default 1000
* 8/8 (1000) -	From 0 to 2000&nbsp;&nbsp;&nbsp;Default 1000
* Keep Base -	ON/OFF&nbsp;&nbsp;&nbsp;Default -1


Inputs: **1**&nbsp;&nbsp;&nbsp;In  
Outputs: **1**&nbsp;&nbsp;&nbsp;Out  
&nbsp;
### ![Image](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/082.jpg)&nbsp;&nbsp;&nbsp;DCTFX
*EXPERIMENTAL Discrete Cosine Transform FX.*  
.  
&nbsp;&nbsp;&nbsp;__Parameters (1):__
* Angle -	From -25 to 25&nbsp;&nbsp;&nbsp;Default 0


Inputs: **1**&nbsp;&nbsp;&nbsp;in  
Outputs: **1**&nbsp;&nbsp;&nbsp;out  
&nbsp;
### ![Image](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/097.jpg)&nbsp;&nbsp;&nbsp;DIFFUSION
*Iso/Anisotropic Diffusion.*  
.  
&nbsp;&nbsp;&nbsp;__Parameters (4):__
* Radius  -	Integer&nbsp;&nbsp;&nbsp;Default 1
* Resistence -	From 1 to 500&nbsp;&nbsp;&nbsp;Default 1
* Extra Iterations -	Integer&nbsp;&nbsp;&nbsp;Default 0
* Anisotropy Mode     :&nbsp;&nbsp;&nbsp;Default 1
  * None
  * Simplified
  * Advanced(E)
  * Advanced(B)


Inputs: **1**&nbsp;&nbsp;&nbsp;in  
Outputs: **1**&nbsp;&nbsp;&nbsp;out  
&nbsp;
### ![Image](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/147.jpg)&nbsp;&nbsp;&nbsp;DISPARITY
*Disparity Map WIP.*  
.  
&nbsp;&nbsp;&nbsp;__Parameters (1):__
* Radius -	Integer&nbsp;&nbsp;&nbsp;Default 4


Inputs: **2**&nbsp;&nbsp;&nbsp;1&nbsp;&nbsp;&nbsp;2  
Outputs: **1**&nbsp;&nbsp;&nbsp;Out  
&nbsp;
### ![Image](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/035.jpg)&nbsp;&nbsp;&nbsp;DISTORTION
*DISTORT, a set of spatial Deform algorithm (Rotate Too).*  
Wide range of distortion functions. .  
&nbsp;&nbsp;&nbsp;__Parameters (5):__
* Deform Mode  (# = N of Parameters used)   :&nbsp;&nbsp;&nbsp;Default 1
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
* Param1 -	From 1 to 200&nbsp;&nbsp;&nbsp;Default 50
* Param2 -	From 1 to 100&nbsp;&nbsp;&nbsp;Default 50
* Param3 -	From 1 to 100&nbsp;&nbsp;&nbsp;Default 50
* Antialiased -	ON/OFF&nbsp;&nbsp;&nbsp;Default 0


Inputs: **1**&nbsp;&nbsp;&nbsp;In  
Outputs: **1**&nbsp;&nbsp;&nbsp;Out  
&nbsp;
### ![Image](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/030.jpg)&nbsp;&nbsp;&nbsp;DITHERING
*Error Diffusion Dithering.*  
Error Diffusion Dithering.  
&nbsp;&nbsp;&nbsp;__Parameters (1):__
* Dither Algorithm:&nbsp;&nbsp;&nbsp;Default 1
  * floyd-steinberg
  * jarvis
  * stucki
  * atkinson
  * sierra
  * RobertoMior


Inputs: **1**&nbsp;&nbsp;&nbsp;In  
Outputs: **1**&nbsp;&nbsp;&nbsp;Out  
&nbsp;
### ![Image](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/028.jpg)&nbsp;&nbsp;&nbsp;DOG
*Difference of Gaussians  (R2=R*2).*  
Perform the Difference of Gaussians. This is an approximation of the Laplacian of Gaussian. It detect Edges.  
&nbsp;&nbsp;&nbsp;__Parameters (6):__
* Radius -	Integer&nbsp;&nbsp;&nbsp;Default 2
* multiply Output -	From 100 to 5000&nbsp;&nbsp;&nbsp;Default 100
* Output Part:&nbsp;&nbsp;&nbsp;Default 0
  * Both (+0.5)
  * Positive
  * Negative
  * ABS
  * Both (+/-)
* R Cents -	From 0 to 99&nbsp;&nbsp;&nbsp;Default 0
* Invert output -	ON/OFF&nbsp;&nbsp;&nbsp;Default 0
* R Ratio% -	From 10 to 1000&nbsp;&nbsp;&nbsp;Default 200


Inputs: **1**&nbsp;&nbsp;&nbsp;in  
Outputs: **1**&nbsp;&nbsp;&nbsp;out  
&nbsp;
### ![Image](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/036.jpg)&nbsp;&nbsp;&nbsp;DOGBYF
*Flow based DoG (Difference of Gaussians).*  
Flow Based Difference of gaussians. Similar to DoG, but more coherent with pixels flow angles. Also called 'Coherent Line Drawing'.  
&nbsp;&nbsp;&nbsp;__Parameters (6):__
* Radius -	Integer&nbsp;&nbsp;&nbsp;Default 3
* R Cents -	From 0 to 99&nbsp;&nbsp;&nbsp;Default 0
* Length Mul -	From 100 to 999&nbsp;&nbsp;&nbsp;Default 100
* multiply Output -	From 100 to 5000&nbsp;&nbsp;&nbsp;Default 300
* Output Part:&nbsp;&nbsp;&nbsp;Default 0
  * Both (+0.5)
  * Positive
  * Negative
  * ABS
  * Both (+/-)
* Invert output -	ON/OFF&nbsp;&nbsp;&nbsp;Default 0


Inputs: **1**&nbsp;&nbsp;&nbsp;In  
Outputs: **1**&nbsp;&nbsp;&nbsp;Out  
&nbsp;
### ![Image](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/243.jpg)&nbsp;&nbsp;&nbsp;DROSTE
*WIP! Effect of a picture recursively appearing within itself, in a place where a similar picture would realistically be expected to appear.*  
.  
&nbsp;&nbsp;&nbsp;__Parameters (2):__
* Ratio % -	From 110 to 1000&nbsp;&nbsp;&nbsp;Default 200
* Zero Angle -	ON/OFF&nbsp;&nbsp;&nbsp;Default 0


Inputs: **3**&nbsp;&nbsp;&nbsp;R&nbsp;&nbsp;&nbsp;G&nbsp;&nbsp;&nbsp;B  
Outputs: **3**&nbsp;&nbsp;&nbsp;R&nbsp;&nbsp;&nbsp;G&nbsp;&nbsp;&nbsp;B  
&nbsp;
### ![Image](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/131.jpg)&nbsp;&nbsp;&nbsp;EDGES
*Edges detector (Sobel Magnitude).*  
Detect edges usging 5x5 sobel magnitude.  
&nbsp;&nbsp;&nbsp;__Parameters (3):__
* Blur  -	From 0 to 5000&nbsp;&nbsp;&nbsp;Default 0
* Invert -	ON/OFF&nbsp;&nbsp;&nbsp;Default 0
* Do Not Strecth -	ON/OFF&nbsp;&nbsp;&nbsp;Default 0


Inputs: **1**&nbsp;&nbsp;&nbsp;In  
Outputs: **1**&nbsp;&nbsp;&nbsp;Out  
&nbsp;
### ![Image](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/092.jpg)&nbsp;&nbsp;&nbsp;EXPER1
*DO NOT USE!!! WIP.*  
.  


Inputs: **1**&nbsp;&nbsp;&nbsp;in  
Outputs: **3**&nbsp;&nbsp;&nbsp;out&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;  
&nbsp;
### ![Image](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/023.jpg)&nbsp;&nbsp;&nbsp;FAKEHDR
*HDR tone Mapping. VERY SLOW. Deprecated. Instead use 'tonemap' module.*  
This is a simple fake HDR. I suggest to use ''Incremental Radius'' Setting (Better quality and no need to use parameters Radius and Extra Iterations).  
&nbsp;&nbsp;&nbsp;__Parameters (6):__
* Radius -	Integer&nbsp;&nbsp;&nbsp;Default 2
* Range -	From 0 to 200&nbsp;&nbsp;&nbsp;Default 50
* Extra Iterations  -	Integer&nbsp;&nbsp;&nbsp;Default 0
* Amount -	From 0 to 800&nbsp;&nbsp;&nbsp;Default 100
* Flatness -	From 0 to 800&nbsp;&nbsp;&nbsp;Default 100
* Radius Mode
-Fixed: All params are used
-Incremental: Radius and Iterations are Unused  :&nbsp;&nbsp;&nbsp;Default 0
  * Fixed Radius
  * Incremental Radius


Inputs: **1**&nbsp;&nbsp;&nbsp;Input  
Outputs: **1**&nbsp;&nbsp;&nbsp;Output  
&nbsp;
### ![Image](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/098.jpg)&nbsp;&nbsp;&nbsp;FAKEHDR2
*Fake HDR2 Experimental  DEPRECATED:  use 'tonemap' module instread.*  
.  
&nbsp;&nbsp;&nbsp;__Parameters (3):__
* Max Radius -	From 1 to 100&nbsp;&nbsp;&nbsp;Default 1
* Strength -	From 1 to 100&nbsp;&nbsp;&nbsp;Default 1
* BASE -	From 1 to 100&nbsp;&nbsp;&nbsp;Default 1


Inputs: **1**&nbsp;&nbsp;&nbsp;in  
Outputs: **1**&nbsp;&nbsp;&nbsp;out  
&nbsp;
### ![Image](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/109.jpg)&nbsp;&nbsp;&nbsp;FAKEHDR3
*Fake Hdr Durand (Known as ToneMap Durand)  DEPRECATED:  use 'tonemap' module instread.*  
.  
&nbsp;&nbsp;&nbsp;__Parameters (2):__
* Strenght -	From 1 to 100&nbsp;&nbsp;&nbsp;Default 10
* Base -	From 0 to 100&nbsp;&nbsp;&nbsp;Default 50


Inputs: **1**&nbsp;&nbsp;&nbsp;in  
Outputs: **1**&nbsp;&nbsp;&nbsp;out  
&nbsp;
### ![Image](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/106.jpg)&nbsp;&nbsp;&nbsp;FFTTEST
*EXPERIMENTAL fft Not Ready!.*  
.  
&nbsp;&nbsp;&nbsp;__Parameters (1):__
* Rad 2^...    -	From 1 to 8&nbsp;&nbsp;&nbsp;Default 1


Inputs: **1**&nbsp;&nbsp;&nbsp;in  
Outputs: **1**&nbsp;&nbsp;&nbsp;out  
&nbsp;
### ![Image](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/069.jpg)&nbsp;&nbsp;&nbsp;FLIP
*Horizontal Vertical & Both Flip/Mirror.*  
.  
&nbsp;&nbsp;&nbsp;__Parameters (1):__
* Flip Mode    :&nbsp;&nbsp;&nbsp;Default 1
  * Horizontal
  * Vertical
  * Both


Inputs: **1**&nbsp;&nbsp;&nbsp;In  
Outputs: **1**&nbsp;&nbsp;&nbsp;Out  
&nbsp;
### ![Image](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/070.jpg)&nbsp;&nbsp;&nbsp;FLIP3
*Horizontal Vertical & Both Flip/Mirror.*  
.  
&nbsp;&nbsp;&nbsp;__Parameters (1):__
* Flip Mode    :&nbsp;&nbsp;&nbsp;Default 1
  * Horizontal
  * Vertical
  * Both


Inputs: **3**&nbsp;&nbsp;&nbsp;1&nbsp;&nbsp;&nbsp;2&nbsp;&nbsp;&nbsp;3  
Outputs: **3**&nbsp;&nbsp;&nbsp;1&nbsp;&nbsp;&nbsp;2&nbsp;&nbsp;&nbsp;3  
&nbsp;
### ![Image](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/172.jpg)&nbsp;&nbsp;&nbsp;FLOW2
*Calc Gradient Flow - Outputs 1-Magnitude, 2-Angle (Range 0-1).*  
This compute for the given input the Angle and Magnitude of the pixels Flow. .  
&nbsp;&nbsp;&nbsp;__Parameters (1):__
* Smooth Kernel -	Integer&nbsp;&nbsp;&nbsp;Default 5


Inputs: **1**&nbsp;&nbsp;&nbsp;Input  
Outputs: **2**&nbsp;&nbsp;&nbsp;Magnitude&nbsp;&nbsp;&nbsp;Angle  
&nbsp;
### ![Image](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/196.jpg)&nbsp;&nbsp;&nbsp;FLOWEX
*EXPERIMENTAL DO NOT USE ! Extended FLOW.*  
.  


Inputs: **1**&nbsp;&nbsp;&nbsp;in  
Outputs: **4**&nbsp;&nbsp;&nbsp;Mag&nbsp;&nbsp;&nbsp;Ang&nbsp;&nbsp;&nbsp;Dx&nbsp;&nbsp;&nbsp;Dy  
&nbsp;
### ![Image](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/072.jpg)&nbsp;&nbsp;&nbsp;GLASS
*Glass effect (1 Channel).*  
.  
&nbsp;&nbsp;&nbsp;__Parameters (3):__
* Size   -	Integer&nbsp;&nbsp;&nbsp;Default 1
* Style     :&nbsp;&nbsp;&nbsp;Default 1
  * Square
  * Diamond
  * Diamond2
  * Diamond3
* Antialiased  -	ON/OFF&nbsp;&nbsp;&nbsp;Default 0


Inputs: **1**&nbsp;&nbsp;&nbsp;In  
Outputs: **1**&nbsp;&nbsp;&nbsp;Out  
&nbsp;
### ![Image](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/073.jpg)&nbsp;&nbsp;&nbsp;GLASS3
*Glass effect (3 Channels).*  
.  
&nbsp;&nbsp;&nbsp;__Parameters (3):__
* Size   -	Integer&nbsp;&nbsp;&nbsp;Default 1
* Style     :&nbsp;&nbsp;&nbsp;Default 1
  * Square
  * Diamond
  * Diamond2
  * Diamond3
* Antialiased  -	ON/OFF&nbsp;&nbsp;&nbsp;Default 0


Inputs: **3**&nbsp;&nbsp;&nbsp;1&nbsp;&nbsp;&nbsp;2&nbsp;&nbsp;&nbsp;3  
Outputs: **3**&nbsp;&nbsp;&nbsp;1&nbsp;&nbsp;&nbsp;2&nbsp;&nbsp;&nbsp;3  
&nbsp;
### ![Image](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/048.jpg)&nbsp;&nbsp;&nbsp;GLOW
*Glow Effect [Look projects 'Glow Constructed...' ] (also colled specular Bloom).*  
.  
&nbsp;&nbsp;&nbsp;__Parameters (3):__
* Radius   -	Integer&nbsp;&nbsp;&nbsp;Default 1
* Amount -	From 25 to 200&nbsp;&nbsp;&nbsp;Default 25
* Threshold -	From 50 to 100&nbsp;&nbsp;&nbsp;Default 0


Inputs: **1**&nbsp;&nbsp;&nbsp;In  
Outputs: **1**&nbsp;&nbsp;&nbsp;Out  
&nbsp;
### ![Image](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/086.jpg)&nbsp;&nbsp;&nbsp;HALFTONE
*Halftone.*  
.  
&nbsp;&nbsp;&nbsp;__Parameters (3):__
* Size -	From 30 to 150&nbsp;&nbsp;&nbsp;Default 0
* Dot Mode     :&nbsp;&nbsp;&nbsp;Default 1
  * Black Rounded
  * White Rounded
  * Black Box
  * Box 2
  * Leaf
* Angle -	From 0 to 180&nbsp;&nbsp;&nbsp;Default 0


Inputs: **1**&nbsp;&nbsp;&nbsp;in  
Outputs: **1**&nbsp;&nbsp;&nbsp;out  
&nbsp;
### ![Image](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/053.jpg)&nbsp;&nbsp;&nbsp;HATCHING
*Hatching-Stipple  - Still developing.*  
.  
&nbsp;&nbsp;&nbsp;__Parameters (3):__
* Size  -	From 40 to 100&nbsp;&nbsp;&nbsp;Default 60
* Iterations  -	From 1 to 200&nbsp;&nbsp;&nbsp;Default 50
* Previous State -	ON/OFF&nbsp;&nbsp;&nbsp;Default 0


Inputs: **1**&nbsp;&nbsp;&nbsp;In  
Outputs: **1**&nbsp;&nbsp;&nbsp;Out  
&nbsp;
### ![Image](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/120.jpg)&nbsp;&nbsp;&nbsp;HAZE
*Create Haze.*  
.  
&nbsp;&nbsp;&nbsp;__Parameters (5):__
*  RED   -	From 0 to 255&nbsp;&nbsp;&nbsp;Default 0
*  GREEN   -	From 0 to 255&nbsp;&nbsp;&nbsp;Default 0
*  BLUE   -	From 0 to 255&nbsp;&nbsp;&nbsp;Default 0
* Slope -	From -100 to 100&nbsp;&nbsp;&nbsp;Default 0
* Distance -	From -100 to 100&nbsp;&nbsp;&nbsp;Default 0


Inputs: **3**&nbsp;&nbsp;&nbsp;R&nbsp;&nbsp;&nbsp;G&nbsp;&nbsp;&nbsp;B  
Outputs: **3**&nbsp;&nbsp;&nbsp;R&nbsp;&nbsp;&nbsp;G&nbsp;&nbsp;&nbsp;B  
&nbsp;
### ![Image](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/158.jpg)&nbsp;&nbsp;&nbsp;HEATMAP
*Garyscale to HeatMap.*  
.  


Inputs: **1**&nbsp;&nbsp;&nbsp;Gray  
Outputs: **3**&nbsp;&nbsp;&nbsp;R&nbsp;&nbsp;&nbsp;G&nbsp;&nbsp;&nbsp;B  
&nbsp;
### ![Image](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/074.jpg)&nbsp;&nbsp;&nbsp;HMAPD
*Height Map Deform. Deform by Heightmap (4th input as heightmap).*  
Look at HMD07Self.txt, HMD07Self2.txt Flow-projects.  
&nbsp;&nbsp;&nbsp;__Parameters (2):__
* Amount   -	Integer&nbsp;&nbsp;&nbsp;Default 1
* Antialiased  -	ON/OFF&nbsp;&nbsp;&nbsp;Default 0


Inputs: **4**&nbsp;&nbsp;&nbsp;1&nbsp;&nbsp;&nbsp;2&nbsp;&nbsp;&nbsp;3&nbsp;&nbsp;&nbsp;HeightMap  
Outputs: **3**&nbsp;&nbsp;&nbsp;1&nbsp;&nbsp;&nbsp;2&nbsp;&nbsp;&nbsp;3  
&nbsp;
### ![Image](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/049.jpg)&nbsp;&nbsp;&nbsp;LCD-DISP.
*LCD Display Effect.*  
Old calculator LCD display effect...  
&nbsp;&nbsp;&nbsp;__Parameters (2):__
* Dot Size (8) -	Integer&nbsp;&nbsp;&nbsp;Default 8
* Threshold -	From 0 to 100&nbsp;&nbsp;&nbsp;Default 50


Inputs: **3**&nbsp;&nbsp;&nbsp;In&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;  
Outputs: **3**&nbsp;&nbsp;&nbsp;Out&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;  
&nbsp;
### ![Image](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/124.jpg)&nbsp;&nbsp;&nbsp;MORPHO
*Morphology.*  
.  
&nbsp;&nbsp;&nbsp;__Parameters (3):__
* Morphology operation    :&nbsp;&nbsp;&nbsp;Default 0
  * Erosion
  * Dilation
  * Opening
  * Closing
* Radius -	From 0 to 25&nbsp;&nbsp;&nbsp;Default 0
* Extra Iterations -	Integer&nbsp;&nbsp;&nbsp;Default 0


Inputs: **1**&nbsp;&nbsp;&nbsp;in  
Outputs: **1**&nbsp;&nbsp;&nbsp;out  
&nbsp;
### ![Image](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/038.jpg)&nbsp;&nbsp;&nbsp;NOISE
*NOISE - Fractional Brownian Motion.*  
.  
&nbsp;&nbsp;&nbsp;__Parameters (1):__
* Frequency -	From 5 to 3000&nbsp;&nbsp;&nbsp;Default 100


Inputs: **0**  
Outputs: **1**&nbsp;&nbsp;&nbsp;Out  
&nbsp;
### ![Image](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/116.jpg)&nbsp;&nbsp;&nbsp;NOISE2
*Noise 2nd -  Generate Noise tweaking 3 layers parameter.*  
.  
&nbsp;&nbsp;&nbsp;__Parameters (8):__
* Frequency -	From 0 to 99&nbsp;&nbsp;&nbsp;Default 85
* Amplitude -	From 0 to 100&nbsp;&nbsp;&nbsp;Default 100
* Frequency -	From 0 to 99&nbsp;&nbsp;&nbsp;Default 85
* Amplitude -	From 0 to 100&nbsp;&nbsp;&nbsp;Default 50
* Frequency -	From 0 to 99&nbsp;&nbsp;&nbsp;Default 90
* Amplitude -	From 0 to 100&nbsp;&nbsp;&nbsp;Default 0
* Presence -	From 1 to 100&nbsp;&nbsp;&nbsp;Default 100
* Reseed -	ON/OFF&nbsp;&nbsp;&nbsp;Default 0


Inputs: **0**  
Outputs: **1**&nbsp;&nbsp;&nbsp;out  
&nbsp;
### ![Image](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/039.jpg)&nbsp;&nbsp;&nbsp;NOISER
*Spatial Deform by Noise (Fractional Brownian Motion).*  
.  
&nbsp;&nbsp;&nbsp;__Parameters (4):__
* X Frequency -	From 5 to 100&nbsp;&nbsp;&nbsp;Default 100
* Y Frequency -	From 5 to 100&nbsp;&nbsp;&nbsp;Default 100
* X Amount -	From 0 to 100&nbsp;&nbsp;&nbsp;Default 10
* Y Amount -	From 0 to 100&nbsp;&nbsp;&nbsp;Default 10


Inputs: **1**&nbsp;&nbsp;&nbsp;In  
Outputs: **1**&nbsp;&nbsp;&nbsp;Out  
&nbsp;
### ![Image](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/083.jpg)&nbsp;&nbsp;&nbsp;OFFSET
*Horizontal Vertical Offset.*  
.  
&nbsp;&nbsp;&nbsp;__Parameters (3):__
* Offset Mode     :&nbsp;&nbsp;&nbsp;Default 1
  * Percentage
  * Pixels
* Horizontal -	From -50 to 50&nbsp;&nbsp;&nbsp;Default 0
* Vertical -	From -50 to 50&nbsp;&nbsp;&nbsp;Default 0


Inputs: **1**&nbsp;&nbsp;&nbsp;in  
Outputs: **1**&nbsp;&nbsp;&nbsp;out  
&nbsp;
### ![Image](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/084.jpg)&nbsp;&nbsp;&nbsp;OFFSET3
*Horizontal vertical Offset.*  
.  
&nbsp;&nbsp;&nbsp;__Parameters (3):__
* Offset Mode     :&nbsp;&nbsp;&nbsp;Default 1
  * Percentage
  * Pixels
* Horizontal -	From -50 to 50&nbsp;&nbsp;&nbsp;Default 0
* Vertical -	From -50 to 50&nbsp;&nbsp;&nbsp;Default 0


Inputs: **3**&nbsp;&nbsp;&nbsp;in1&nbsp;&nbsp;&nbsp;in2&nbsp;&nbsp;&nbsp;in3  
Outputs: **3**&nbsp;&nbsp;&nbsp;out1&nbsp;&nbsp;&nbsp;out2&nbsp;&nbsp;&nbsp;out3  
&nbsp;
### ![Image](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/177.jpg)&nbsp;&nbsp;&nbsp;PALETTIZE
*Single channel to RGB Palette using Cos functions.*  
 .  
&nbsp;&nbsp;&nbsp;__Parameters (10):__
* RED Amp.  -	From 0 to 100&nbsp;&nbsp;&nbsp;Default 50
* RED Freq.  -	From 0 to 400&nbsp;&nbsp;&nbsp;Default 100
* RED Phase  -	From -100 to 100&nbsp;&nbsp;&nbsp;Default 0
* GREEN Amp.  -	From 0 to 100&nbsp;&nbsp;&nbsp;Default 50
* GREEN Freq.  -	From 0 to 400&nbsp;&nbsp;&nbsp;Default 100
* GREEN Phase  -	From -100 to 100&nbsp;&nbsp;&nbsp;Default 0
* BLUE Amp.  -	From 0 to 100&nbsp;&nbsp;&nbsp;Default 50
* BLUE Freq.  -	From 0 to 400&nbsp;&nbsp;&nbsp;Default 100
* BLUE Phase  -	From -100 to 100&nbsp;&nbsp;&nbsp;Default 0
* Base Value      :&nbsp;&nbsp;&nbsp;Default 0
  * 0.5
  * Zero


Inputs: **1**&nbsp;&nbsp;&nbsp;in  
Outputs: **3**&nbsp;&nbsp;&nbsp;R&nbsp;&nbsp;&nbsp;G&nbsp;&nbsp;&nbsp;B  
&nbsp;
### ![Image](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/037.jpg)&nbsp;&nbsp;&nbsp;PYRAMIDD
*Pyramid Based Level-Details Enhancement / Reduction.*  
Decompose the image in Laplacian pyramid. It has 4 levels: Fine (/2)(/2)(/2), Medium (/2)(/2) , Coarse (/2) and Base (1).
So we can Increase/Decrease Details.  
&nbsp;&nbsp;&nbsp;__Parameters (5):__
* Fine -	From 1 to 1000&nbsp;&nbsp;&nbsp;Default 100
* Medium -	From 1 to 1000&nbsp;&nbsp;&nbsp;Default 100
* Coarse -	From 1 to 1000&nbsp;&nbsp;&nbsp;Default 100
* BASE -	From 0 to 100&nbsp;&nbsp;&nbsp;Default 50
* Threshold -	From 0 to 100&nbsp;&nbsp;&nbsp;Default 50


Inputs: **1**&nbsp;&nbsp;&nbsp;In  
Outputs: **1**&nbsp;&nbsp;&nbsp;Out  
&nbsp;
### ![Image](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/040.jpg)&nbsp;&nbsp;&nbsp;PYRAMRGB
*Pyramid Based Level-Details Enhancement / Reduction.*  
Like Pyramid but using 3 Channels.  
&nbsp;&nbsp;&nbsp;__Parameters (5):__
* Fine -	From 1 to 1000&nbsp;&nbsp;&nbsp;Default 100
* Medium -	From 1 to 1000&nbsp;&nbsp;&nbsp;Default 100
* Coarse -	From 1 to 1000&nbsp;&nbsp;&nbsp;Default 100
* BASE -	From 0 to 100&nbsp;&nbsp;&nbsp;Default 50
* Threshold -	From 0 to 100&nbsp;&nbsp;&nbsp;Default 50


Inputs: **3**&nbsp;&nbsp;&nbsp;R&nbsp;&nbsp;&nbsp;G&nbsp;&nbsp;&nbsp;B  
Outputs: **3**&nbsp;&nbsp;&nbsp;R&nbsp;&nbsp;&nbsp;G&nbsp;&nbsp;&nbsp;B  
&nbsp;
### ![Image](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/071.jpg)&nbsp;&nbsp;&nbsp;RAMP
*Gradient Ramp.*  
Wide range of Gradient functions.  
&nbsp;&nbsp;&nbsp;__Parameters (4):__
* Ranp Mode    :&nbsp;&nbsp;&nbsp;Default 1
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
* Repeat -	Integer&nbsp;&nbsp;&nbsp;Default 1
* Repeat Mode    :&nbsp;&nbsp;&nbsp;Default 1
  * Standard
  * Countinous
* Shape Mode    :&nbsp;&nbsp;&nbsp;Default 0
  * Linear
  * Sin90
  * Sin180
  * Cubic
  * Sqr
  * Pow2


Inputs: **0**  
Outputs: **1**&nbsp;&nbsp;&nbsp;Out  
&nbsp;
### ![Image](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/138.jpg)&nbsp;&nbsp;&nbsp;RENDER
*Draw 2nd channel (Foreground) to the 1st Input (Background) at a given position and size.*  
.  
&nbsp;&nbsp;&nbsp;__Parameters (6):__
* Choose Unit: ThousandthPart or Pixels unit      :&nbsp;&nbsp;&nbsp;Default 0
  * ThousandthPart
  * Pixels
* Dest. X    -	Integer&nbsp;&nbsp;&nbsp;Default 0
* Dest. Y    -	Integer&nbsp;&nbsp;&nbsp;Default 0
* Dest. Width    -	Integer&nbsp;&nbsp;&nbsp;Default 0
* Dest. Height   -	Integer&nbsp;&nbsp;&nbsp;Default 0
* Where to apply inversion      :&nbsp;&nbsp;&nbsp;Default 0
  * No Inversion
  * Background
  * Foreground


Inputs: **2**&nbsp;&nbsp;&nbsp;BKgrnd&nbsp;&nbsp;&nbsp;FRgrnd  
Outputs: **1**&nbsp;&nbsp;&nbsp;Out  
&nbsp;
### ![Image](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/137.jpg)&nbsp;&nbsp;&nbsp;RENDER3
*Draw 2nd triplet of inputs (Foreground) to the 1st triplet (Background) at a given position and size.*  
.  
&nbsp;&nbsp;&nbsp;__Parameters (6):__
* Choose Unit: ThousandthPart or Pixels unit      :&nbsp;&nbsp;&nbsp;Default 0
  * ThousandthPart
  * Pixels
* Dest. X    -	Integer&nbsp;&nbsp;&nbsp;Default 0
* Dest. Y    -	Integer&nbsp;&nbsp;&nbsp;Default 0
* Dest. Width -	Integer&nbsp;&nbsp;&nbsp;Default 0
* Dest. Height -	Integer&nbsp;&nbsp;&nbsp;Default 0
* Where to apply inversion      :&nbsp;&nbsp;&nbsp;Default 0
  * No Inversion
  * Background
  * Foreground


Inputs: **6**&nbsp;&nbsp;&nbsp;BKgrnd red&nbsp;&nbsp;&nbsp;BKgrnd green&nbsp;&nbsp;&nbsp;BKgrnd blue&nbsp;&nbsp;&nbsp;FRgrnd red&nbsp;&nbsp;&nbsp;FRgrnd green&nbsp;&nbsp;&nbsp;FRgrnd blue  
Outputs: **3**&nbsp;&nbsp;&nbsp;red&nbsp;&nbsp;&nbsp;green&nbsp;&nbsp;&nbsp;blue  
&nbsp;
### ![Image](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/143.jpg)&nbsp;&nbsp;&nbsp;RENDER3EX
*Draw 2nd triplet of inputs (Foreground) to the 1st triplet (Background) at given 4 CORNERS position.*  
.  
&nbsp;&nbsp;&nbsp;__Parameters (10):__
* Choose Unit: ThousandthPart or Pixels unit      :&nbsp;&nbsp;&nbsp;Default 0
  * ThousandthPart
  * Pixels
* Dest. X1    -	Integer&nbsp;&nbsp;&nbsp;Default 250
* Dest. Y1    -	Integer&nbsp;&nbsp;&nbsp;Default 250
* Dest. X2    -	Integer&nbsp;&nbsp;&nbsp;Default 750
* Dest. Y2    -	Integer&nbsp;&nbsp;&nbsp;Default 300
* Dest. X3    -	Integer&nbsp;&nbsp;&nbsp;Default 750
* Dest. Y3    -	Integer&nbsp;&nbsp;&nbsp;Default 700
* Dest. X4    -	Integer&nbsp;&nbsp;&nbsp;Default 250
* Dest. Y4    -	Integer&nbsp;&nbsp;&nbsp;Default 750
* Where to apply inversion      :&nbsp;&nbsp;&nbsp;Default 0
  * No Inversion
  * Background
  * Foreground


Inputs: **6**&nbsp;&nbsp;&nbsp;BKgrnd red&nbsp;&nbsp;&nbsp;BKgrnd green&nbsp;&nbsp;&nbsp;BKgrnd blue&nbsp;&nbsp;&nbsp;FRgrnd red&nbsp;&nbsp;&nbsp;FRgrnd green&nbsp;&nbsp;&nbsp;FRgrnd blue  
Outputs: **3**&nbsp;&nbsp;&nbsp;red&nbsp;&nbsp;&nbsp;green&nbsp;&nbsp;&nbsp;blue  
&nbsp;
### ![Image](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/142.jpg)&nbsp;&nbsp;&nbsp;RENDEREX
*Draw 2nd channel (Foreground) to the 1st Input (Background) at given 4 CORNERS position.*  
.  
&nbsp;&nbsp;&nbsp;__Parameters (10):__
* Choose Unit: ThousandthPart or Pixels unit      :&nbsp;&nbsp;&nbsp;Default 0
  * ThousandthPart
  * Pixels
* Dest. X1    -	Integer&nbsp;&nbsp;&nbsp;Default 250
* Dest. Y1    -	Integer&nbsp;&nbsp;&nbsp;Default 250
* Dest. X2    -	Integer&nbsp;&nbsp;&nbsp;Default 750
* Dest. Y2    -	Integer&nbsp;&nbsp;&nbsp;Default 300
* Dest. X3    -	Integer&nbsp;&nbsp;&nbsp;Default 750
* Dest. Y3    -	Integer&nbsp;&nbsp;&nbsp;Default 700
* Dest. X4    -	Integer&nbsp;&nbsp;&nbsp;Default 250
* Dest. Y4    -	Integer&nbsp;&nbsp;&nbsp;Default 750
* Where to apply inversion      :&nbsp;&nbsp;&nbsp;Default 0
  * No Inversion
  * Background
  * Foreground


Inputs: **2**&nbsp;&nbsp;&nbsp;BKgrnd&nbsp;&nbsp;&nbsp;FRgrnd  
Outputs: **1**&nbsp;&nbsp;&nbsp;Out  
&nbsp;
### ![Image](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/050.jpg)&nbsp;&nbsp;&nbsp;RGBSCREEN
*RGB screen effect NOT Ready|.*  
A sort of RGB split... NOT READY!!!.  


Inputs: **3**&nbsp;&nbsp;&nbsp;In&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;  
Outputs: **3**&nbsp;&nbsp;&nbsp;Out&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;  
&nbsp;
### ![Image](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/242.jpg)&nbsp;&nbsp;&nbsp;SATURATION
*Adjust a color saturation separately in each color (R G B).*  
.  
&nbsp;&nbsp;&nbsp;__Parameters (3):__
* Red % -	From -200 to 200&nbsp;&nbsp;&nbsp;Default 100
* Green % -	From -200 to 200&nbsp;&nbsp;&nbsp;Default 100
* Blu % -	From -200 to 200&nbsp;&nbsp;&nbsp;Default 100


Inputs: **3**&nbsp;&nbsp;&nbsp;R&nbsp;&nbsp;&nbsp;G&nbsp;&nbsp;&nbsp;B  
Outputs: **3**&nbsp;&nbsp;&nbsp;R&nbsp;&nbsp;&nbsp;G&nbsp;&nbsp;&nbsp;B  
&nbsp;
### ![Image](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/058.jpg)&nbsp;&nbsp;&nbsp;SCRATCHES
*Scratches. to Simulate old film.*  
.  
&nbsp;&nbsp;&nbsp;__Parameters (2):__
* Amount -	From 1 to 100&nbsp;&nbsp;&nbsp;Default 0
* Density -	From 50 to 1000&nbsp;&nbsp;&nbsp;Default 0


Inputs: **0**  
Outputs: **1**&nbsp;&nbsp;&nbsp;Out  
&nbsp;
### ![Image](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/056.jpg)&nbsp;&nbsp;&nbsp;SEPIA
*Sepia - Vintage.*  
.  


Inputs: **3**&nbsp;&nbsp;&nbsp;In&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;  
Outputs: **3**&nbsp;&nbsp;&nbsp;Out&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;  
&nbsp;
### ![Image](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/057.jpg)&nbsp;&nbsp;&nbsp;SEPIAGRAY
*Sepia - Vintage Starting from GrayScale Image.*  
.  
&nbsp;&nbsp;&nbsp;__Parameters (1):__
* Blend Mode    :&nbsp;&nbsp;&nbsp;Default 1
  * Standard
  * Overlay
  * Screen


Inputs: **1**&nbsp;&nbsp;&nbsp;In  
Outputs: **3**&nbsp;&nbsp;&nbsp;Red Out&nbsp;&nbsp;&nbsp;Green Out&nbsp;&nbsp;&nbsp;Blue Out  
&nbsp;
### ![Image](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/042.jpg)&nbsp;&nbsp;&nbsp;SHIFT
*'Shift' left/right - Very useful to HUE shift.*  
Shift value to left or right (1/1000). Think about values placed into a wheel. EG shift 200 = 0.2 (Values results: 0.1 => 0.3, 0.5 => 0.7, 0.9 => 0.1).  
&nbsp;&nbsp;&nbsp;__Parameters (1):__
* Value -	From -500 to 500&nbsp;&nbsp;&nbsp;Default 0


Inputs: **1**&nbsp;&nbsp;&nbsp;In  
Outputs: **1**&nbsp;&nbsp;&nbsp;Out  
&nbsp;
### ![Image](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/014.jpg)&nbsp;&nbsp;&nbsp;SHOCK
*Shock filter ...  Still Developing.*  
.  
&nbsp;&nbsp;&nbsp;__Parameters (2):__
* Length -	Integer&nbsp;&nbsp;&nbsp;Default 1
* Extra Iterations -	Integer&nbsp;&nbsp;&nbsp;Default 0


Inputs: **1**&nbsp;&nbsp;&nbsp;Input  
Outputs: **1**&nbsp;&nbsp;&nbsp;Output  
&nbsp;
### ![Image](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/123.jpg)&nbsp;&nbsp;&nbsp;SKELETON
*'Skeletonize'.*  
.  
&nbsp;&nbsp;&nbsp;__Parameters (1):__
* Threshold -	From 1 to 99&nbsp;&nbsp;&nbsp;Default 1


Inputs: **1**&nbsp;&nbsp;&nbsp;in  
Outputs: **1**&nbsp;&nbsp;&nbsp;out  
&nbsp;
### ![Image](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/156.jpg)&nbsp;&nbsp;&nbsp;SOLARIZE
*Classic Solarize effect (1 channel).*  
      .  
&nbsp;&nbsp;&nbsp;__Parameters (2):__
* Percentage -	From 1 to 100&nbsp;&nbsp;&nbsp;Default 50
* Threshold -	From 0 to 100&nbsp;&nbsp;&nbsp;Default 50


Inputs: **1**&nbsp;&nbsp;&nbsp;In  
Outputs: **1**&nbsp;&nbsp;&nbsp;Out  
&nbsp;
### ![Image](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/157.jpg)&nbsp;&nbsp;&nbsp;SOLARIZE3
*Classic Solarize effect (3 channels).*  
.  
&nbsp;&nbsp;&nbsp;__Parameters (4):__
* Percentage -	From 1 to 100&nbsp;&nbsp;&nbsp;Default 50
* T 1 -	From 0 to 100&nbsp;&nbsp;&nbsp;Default 50
* T 2 -	From 0 to 100&nbsp;&nbsp;&nbsp;Default 50
* T 3 -	From 1 to 100&nbsp;&nbsp;&nbsp;Default 50


Inputs: **3**&nbsp;&nbsp;&nbsp;R&nbsp;&nbsp;&nbsp;G&nbsp;&nbsp;&nbsp;B  
Outputs: **3**&nbsp;&nbsp;&nbsp;R&nbsp;&nbsp;&nbsp;G&nbsp;&nbsp;&nbsp;B  
&nbsp;
### ![Image](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/155.jpg)&nbsp;&nbsp;&nbsp;SORTING
*Pixel Sorting.*  
.  
&nbsp;&nbsp;&nbsp;__Parameters (3):__
* Threshold -	From 0 to 100&nbsp;&nbsp;&nbsp;Default 50
*      :&nbsp;&nbsp;&nbsp;Default 0
  * Up
  *  Down
* Each channel -	ON/OFF&nbsp;&nbsp;&nbsp;Default 0


Inputs: **3**&nbsp;&nbsp;&nbsp;R&nbsp;&nbsp;&nbsp;G&nbsp;&nbsp;&nbsp;B  
Outputs: **3**&nbsp;&nbsp;&nbsp;R&nbsp;&nbsp;&nbsp;G&nbsp;&nbsp;&nbsp;B  
&nbsp;
### ![Image](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/148.jpg)&nbsp;&nbsp;&nbsp;SPLIT
*Vertical/Horizontal Half Split (Useful for Stereo Images).*  
.  
&nbsp;&nbsp;&nbsp;__Parameters (1):__
* Mode  :&nbsp;&nbsp;&nbsp;Default 0
  * Verical
  * Horizontal


Inputs: **1**&nbsp;&nbsp;&nbsp;1  
Outputs: **2**&nbsp;&nbsp;&nbsp;1st half&nbsp;&nbsp;&nbsp;2nd half  
&nbsp;
### ![Image](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/149.jpg)&nbsp;&nbsp;&nbsp;SPLIT3
*Vertical/Horizontal Half Split (Useful for Stereo Images).*  
.  
&nbsp;&nbsp;&nbsp;__Parameters (1):__
* Mode  :&nbsp;&nbsp;&nbsp;Default 0
  * Verical
  * Horizontal


Inputs: **3**&nbsp;&nbsp;&nbsp;R&nbsp;&nbsp;&nbsp;G&nbsp;&nbsp;&nbsp;B  
Outputs: **6**&nbsp;&nbsp;&nbsp;R1&nbsp;&nbsp;&nbsp;G1&nbsp;&nbsp;&nbsp;B1&nbsp;&nbsp;&nbsp;R2&nbsp;&nbsp;&nbsp;G2&nbsp;&nbsp;&nbsp;B2  
&nbsp;
### ![Image](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/134.jpg)&nbsp;&nbsp;&nbsp;STEREO
*Stereo Anaglyph.*  
Create 3D image visible with glasses with Red filter over Left eye and Cyan filter over Right.  .  
&nbsp;&nbsp;&nbsp;__Parameters (1):__
* Stereo Anaglyph Algorithm:      :&nbsp;&nbsp;&nbsp;Default 0
  * True
  * Gray
  * Color
  * HalfColor
  * Optimized


Inputs: **6**&nbsp;&nbsp;&nbsp;Left Red&nbsp;&nbsp;&nbsp;Left Green&nbsp;&nbsp;&nbsp;Left Blue&nbsp;&nbsp;&nbsp;Right Red&nbsp;&nbsp;&nbsp;Right Green&nbsp;&nbsp;&nbsp;Right Blue  
Outputs: **3**&nbsp;&nbsp;&nbsp;Red&nbsp;&nbsp;&nbsp;Green&nbsp;&nbsp;&nbsp;Blue  
&nbsp;
### ![Image](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/051.jpg)&nbsp;&nbsp;&nbsp;STIPPLE
*Stipple effect. Most for Videos. For static Stippling use 'Stippling' module.*  
.  
&nbsp;&nbsp;&nbsp;__Parameters (3):__
* Dot Size  -	From 40 to 100&nbsp;&nbsp;&nbsp;Default 60
* Iterations  -	From 1 to 200&nbsp;&nbsp;&nbsp;Default 50
* Previous State -	ON/OFF&nbsp;&nbsp;&nbsp;Default 0


Inputs: **1**&nbsp;&nbsp;&nbsp;In  
Outputs: **1**&nbsp;&nbsp;&nbsp;Out  
&nbsp;
### ![Image](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/118.jpg)&nbsp;&nbsp;&nbsp;TEMPER.
*Temperature and tint.*  
.  
&nbsp;&nbsp;&nbsp;__Parameters (2):__
* Temperature -	From -1000 to 1000&nbsp;&nbsp;&nbsp;Default 0
* Tint -	From -100 to 100&nbsp;&nbsp;&nbsp;Default 0


Inputs: **3**&nbsp;&nbsp;&nbsp;R&nbsp;&nbsp;&nbsp;G&nbsp;&nbsp;&nbsp;B  
Outputs: **3**&nbsp;&nbsp;&nbsp;R&nbsp;&nbsp;&nbsp;G&nbsp;&nbsp;&nbsp;B  
&nbsp;
### ![Image](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/141.jpg)&nbsp;&nbsp;&nbsp;THINNING
*Zhang Suen Thinning (Usually it't better to apply Otsu thresholding before) [Similar to Skeleton-Module].*  
      .  
&nbsp;&nbsp;&nbsp;__Parameters (1):__
* Invert Input -	ON/OFF&nbsp;&nbsp;&nbsp;Default 0


Inputs: **1**&nbsp;&nbsp;&nbsp;In  
Outputs: **1**&nbsp;&nbsp;&nbsp;Out  
&nbsp;
### ![Image](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/178.jpg)&nbsp;&nbsp;&nbsp;TILEFY
*Create a texture repetition  DO NOT USE !!! (WRONG).*  
Create a texture repetition    .  
&nbsp;&nbsp;&nbsp;__Parameters (1):__
* N Repeat -	From 2 to 200&nbsp;&nbsp;&nbsp;Default 20


Inputs: **3**&nbsp;&nbsp;&nbsp;R&nbsp;&nbsp;&nbsp;G&nbsp;&nbsp;&nbsp;B  
Outputs: **3**&nbsp;&nbsp;&nbsp;B&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;  
&nbsp;
### ![Image](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/087.jpg)&nbsp;&nbsp;&nbsp;TRACE
*Trace WIP - Still developing!.*  
.  


Inputs: **1**&nbsp;&nbsp;&nbsp;in  
Outputs: **1**&nbsp;&nbsp;&nbsp;out  
&nbsp;
### ![Image](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/019.jpg)&nbsp;&nbsp;&nbsp;USM
*Unsharp Mask.*  
The classic unsharp mask filter.  
&nbsp;&nbsp;&nbsp;__Parameters (3):__
* Radius -	Integer&nbsp;&nbsp;&nbsp;Default 2
* Amount -	From 1 to 300&nbsp;&nbsp;&nbsp;Default 150
* Threshold -	From 0 to 100&nbsp;&nbsp;&nbsp;Default 0


Inputs: **1**&nbsp;&nbsp;&nbsp;Input  
Outputs: **1**&nbsp;&nbsp;&nbsp;Output  
&nbsp;
### ![Image](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/117.jpg)&nbsp;&nbsp;&nbsp;VIBRANCE
*Vibrance.*  
.  
&nbsp;&nbsp;&nbsp;__Parameters (1):__
* Amount -	From -500 to 500&nbsp;&nbsp;&nbsp;Default 0


Inputs: **3**&nbsp;&nbsp;&nbsp;R&nbsp;&nbsp;&nbsp;G&nbsp;&nbsp;&nbsp;B  
Outputs: **3**&nbsp;&nbsp;&nbsp;R&nbsp;&nbsp;&nbsp;G&nbsp;&nbsp;&nbsp;B  
&nbsp;
### ![Image](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/247.jpg)&nbsp;&nbsp;&nbsp;VOPTICALFLOW
*Experimental Video frames optical flow (WIP).*  
.  


Inputs: **1**&nbsp;&nbsp;&nbsp;In  
Outputs: **3**&nbsp;&nbsp;&nbsp;R&nbsp;&nbsp;&nbsp;G&nbsp;&nbsp;&nbsp;B  
&nbsp;
### ![Image](https://raw.githubusercontent.com/miorsoft/Site/master/Projects/PhotoModularFX/HTML/Images/075.jpg)&nbsp;&nbsp;&nbsp;WATERMAP
*Water Height Map , to use as input for HMD (HeightMap Deformer).*  
.  
&nbsp;&nbsp;&nbsp;__Parameters (4):__
* Water Mode    :&nbsp;&nbsp;&nbsp;Default 1
  * Pool
* Pre Iterations   -	Integer&nbsp;&nbsp;&nbsp;Default 0
* Rain Density -	Integer&nbsp;&nbsp;&nbsp;Default 1
* Speed(For Video Frames) -	Integer&nbsp;&nbsp;&nbsp;Default 1


Inputs: **0**  
Outputs: **1**&nbsp;&nbsp;&nbsp;Out  
