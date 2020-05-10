# AppInfoBDMV

## Used in...

This object is used in the [[Index Table File|INDX]].

## Binary format

<table width="100%">

<col width="100px" />
<col />

<thead>
<tr>
<td><b> Size </b></td>
<td><b> Description </b></td>
</tr>
</thead>

<tbody>
<tr><td> 32 </td><td> Length </td></tr>
<tr><td> 1 </td><td> <i>reserved</i> </td></tr>
<tr><td> 1 </td><td> InitialOutputModePreference </td></tr>
<tr><td> 1 </td><td> SSContentExistFlag </td></tr>
<tr><td> 1 </td><td> <i>reserved</i> </td></tr>
<tr><td> 4 </td><td> InitialDynamicRangeType </td></tr>
<tr><td> 4 </td><td> VideoFormat </td></tr>
<tr><td> 4 </td><td> FrameRate </td></tr>
<tr><td> 8 * 32 </td><td> UserData <i>(also called ContentProviderData)</i> </td></tr>
</tbody>
</table>

## Description of fields

### InitialOutputModePreference

It can have the following values:

 *	<b>0</b>: 2D,
 *	<b>1</b>: 3D.

### SSContentExistFlag

Specifies if StereoScopic content is present on the BD-ROM.

### VideoFormat

It can have the following values:

 *	<b>1</b>: 480i,
 *	<b>2</b>: 576i,
 *	<b>3</b>: 480p,
 *	<b>4</b>: 1080i,
 *	<b>5</b>: 720p,
 *	<b>6</b>: 1080p,
 *	<b>7</b>: 576p.

### FrameRate

It can have the following values:

 *	<b>1</b>: 24000/1001 FPS,
 *	<b>2</b>: 24 FPS,
 *	<b>3</b>: 25 FPS,
 *	<b>4</b>: 30000/1001 FPS,
 *	<b>6</b>: 50 FPS,
 *	<b>7</b>: 60000/1001 FPS.

&nbsp;

