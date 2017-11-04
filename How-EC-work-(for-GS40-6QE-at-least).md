<a href="https://github.com/YoyPa/isw/blob/master/wiki/ec.png">
	<img src="https://github.com/YoyPa/isw/blob/master/wiki/ec.png" width="427" height="480" border="10" />
</a>

In PDF -> https://github.com/YoyPa/isw/raw/master/wiki/ec.pdf

Description:
- TOP/LEFT, an entire EC dump:
  - Green: used to easily determine address YX(axis), example: value 00(0x00) highlighted in black is at address 8A(0x8A).
  - All other colours refers to TOP/RIGHT & MID/LEFT parts of the document.
- TOP/RIGHT, notes:
  - T means Temperature, F means Fan(speed).
- MIDDLE/LEFT, values in hexadecimal and decimal and corresponding addresses.
  - T means Temperature, F means Fan(speed).
  - T/F1 refers to CPU.
  - T/F2 refers to GPU.
  - The left part of values are in hexadecimal while the right one is in decimal.
- MIDDLE/RIGHT, correspond to F1 and F2 in hexadecimal/decimal/RevolutionsPerMinute, used by BOTTOM graphs.
- BOTTOM, used to highlight a mismatch (bug ?) between config LEFT and reality RIGHT.

If ADDRESS used differ on your laptop use option -a to change it (default 0x6a).