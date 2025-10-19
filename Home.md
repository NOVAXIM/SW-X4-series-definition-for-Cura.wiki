# Welcome to the SW-X4-series-definition-for-Cura wiki!

If you have already installed the Artillery Sidewinder X4 series printer correctly, you can learn about the quality settings used here.

In addition, you will learn some other tricks about using your printer with Cura.

I invite you to read the following.

## What are the differences between quality settings?

The prepared definition release for X4 series printers has the following quality settings:

| <br>Quality Name | <br>Layer Heigh | First<br>Layer Heigh | <br>Line Width | <br>Speed | Speed factor to<br>Normal Quality |
| ---: | :---: | :---: | :---: | :---: | :---: |
| Extra Fine | 0.08 | 0.24 | 0.5 | 100 | x 0.5 |
| Fine | 0.12 | 0.24 | 0.6 | 100 | x 0.75 <sup>*</sup> |
| Optimal | 0.16 | 0.16 | 0.5 | 100 | x 1.0 |
| Adaptive | 0.12 - 0.28 | 0.20 | 0.5 | 80 | uncountable |
| **Normal** | **0.20** | **0.20** | **0.5** | **80** | **x 1.0** |
| Fast | 0.24 | 0.24 | 0.6 | 100 | 1.5 <sup>*</sup> |
| Coarse | 0.28	| 0.28 | 0.7 | 80 | 1.4 <sup>*</sup> |
| Extra Coarse | 0.32 | 0.32 | 0.7 | 70 | 1.4 <sup>*</sup> |

> [!IMPORTANT]
> <sup>*</sup> These calculations do not take into account the line width, so treat it as a guide only

## Are the print speed values used in the quality configurations the maximum?

It is difficult to answer this question clearly because printing speed depends on many factors (e.g. printer's capability, nozzle size, the material used, and layer height and line width). For example, some flexible materials may require a reduced printing speed.

> [!CAUTION]
> Using too high a print speed may result in reduced print quality.

All of the quality configurations used in the definition use a compromise between print speed, material compatibility and final print quality. However, you may need to reduce the print speed or try setting a higher print speed. Have a good time!

> [!NOTE]
> Artillery Sidewinder X4 series printers allow for a maximum printing speed of **500 mm / sec**.

<br>

# Additional information about printing with Cura

### [How to send GCode from Cura directly to a printer?](https://github.com/NOVAXIM/SW-X4-series-definition-for-Cura/wiki/How-to-send-GCode-from-Cura-directly-to-a-SW%E2%80%90X4-printer%3F)

### [How to generate a thumbnail in Cura so that the printer displays it correctly?](https://github.com/NOVAXIM/SW-X4-series-definition-for-Cura/wiki/How-to-generate-a-thumbnail-in-Cura-so-that-the-printer-displays-it-correctly%3F)