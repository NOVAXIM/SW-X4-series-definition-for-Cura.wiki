## Introduction

If you have already installed the Artillery Sidewinder X4 series printer correctly, you can learn about the quality settings used here.

In addition, you will learn some other tricks about using your printer with Cura.

I invite you to read the following.

## What are the differences between quality settings?

Once you've installed the X4 Series printer definition, you'll have a variety of print quality settings. To better understand the differences between the quality settings, here's a table with the key differences:

| <br>Quality Name | <br>Layer Heigh | First<br>Layer Heigh | <br>Line Width | <br>Speed | Material<br>flow speed |
| ---: | :---: | :---: | :---: | :---: | ---: |
| Extra Fine | 0.08 | 0.16 | 0.5 | 100 | 4 mm³/s |
| Fine | 0.12 | 0.24 | 0.5 | 100 | 6 mm³/s |
| Optimal | 0.16 | 0.16 | 0.5 | 100 | 8 mm³/s |
| Adaptive | 0.12 - 0.28 | 0.20 | 0.5 | 100 | 6-14 mm³/s |
| **Normal** | **0.20** | **0.20** | **0.5** | **100** | **10 mm³/s** |
| Fast | 0.24 | 0.24 | 0.6 | 80 | 11.52 mm³/s |
| Coarse | 0.28	| 0.28 | 0.7 | 60 | 11.76 mm³/s |
| Extra Coarse | 0.32 | 0.32 | 0.7 | 50 | 11.20 mm³/s |

The table above shows the settings used in version [V2.0](https://github.com/NOVAXIM/SW-X4-series-definition-for-Cura/releases/tag/V2.0) (latest).<br>
However, on the [Releases](https://github.com/NOVAXIM/SW-X4-series-definition-for-Cura/releases) page, each version has a table in the description with the settings used in it.

## Are the print speed values used in the quality configurations the maximum?

It is difficult to answer this question clearly because printing speed depends on many factors (e.g. printer's capability, nozzle size, the material used, and layer height and line width). For example, some flexible materials may require a reduced printing speed.

> [!NOTE]
> The manufacturer states that the Artillery Sidewinder X4 series printers offer a maximum print speed of 500 mm/s. Please consider this as marketing information only. The most accurate approach to determining maximum speeds should be expressed by the flow rate (measured in mm³/s), which for this printer is **21 mm³/s**. However, most filaments do not achieve such flow rates.

If you want to fine-tune your print settings, you can calculate it precisely yourself. The following formula is used to calculate the Volumetric Flow Rate:

_layer height_ [mm] * _line width_ [mm] * _speed print_ [mm/s] = _VFR_ [mm³/s]<br><br>

> [!CAUTION]
> Using too high a print speed may result in reduced print quality.

All of the quality configurations used in the definition use a compromise between print speed, material compatibility and final print quality. However, you may need to reduce the print speed or try setting a higher print speed. Have a good time!<br><br>

# Additional information about printing with Cura

### [How to send GCode from Cura directly to a printer?](https://github.com/NOVAXIM/SW-X4-series-definition-for-Cura/wiki/How-to-send-GCode-from-Cura-directly-to-a-SW%E2%80%90X4-printer%3F)

### [How to generate a thumbnail in Cura so that the printer displays it correctly?](https://github.com/NOVAXIM/SW-X4-series-definition-for-Cura/wiki/How-to-generate-a-thumbnail-in-Cura-so-that-the-printer-displays-it-correctly%3F)