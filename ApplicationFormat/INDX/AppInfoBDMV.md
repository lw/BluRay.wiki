# Indexes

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
<tr><td> 5 </td><td> <i>reserved</i> </td></tr>
<tr><td> 4 </td><td> VideoFormat </td></tr>
<tr><td> 4 </td><td> FrameRate </td></tr>
<tr><td> 16 </td><td> <i>reserved</i> </td></tr>
<tr><td> 8 * 32 </td><td> UserData <i>(also called ContentProviderData)</i> </td></tr>
</tbody>
</table>

&nbsp;

