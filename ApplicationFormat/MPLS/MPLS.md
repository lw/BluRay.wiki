# Movie PlayList File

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
<tr><td colspan="2"><i> Starting at byte zero <i></td></tr>
<tr><td> 8 * 4 </td><td> TypeIndicator </td></tr>
<tr><td> 8 * 4 </td><td> TypeIndicator2 <i>(also called VersionNumber)</i> </td></tr>
<tr><td> 32 </td><td> PlayListStartAddress </td></tr>
<tr><td> 32 </td><td> PlayListMarkStartAddress </td></tr>
<tr><td> 32 </td><td> ExtensionDataStartAddress <i>(may be zero)</i> </td></tr>
<tr><td> 160 </td><td> <i>reserved</i> </td></tr>
<tr><td> - </td><td> <b><i>[[AppInfoPlayList|AppInfoPlayList]]</i></b> </td></tr>

<tr><td colspan="2"><i> Starting at byte PlayListStartAddress <i></td></tr>
<tr><td> - </td><td> <b><i>[[PlayList|PlayList]]</i></b> </td></tr>

<tr><td colspan="2"><i> Starting at byte PlayListMarkStartAddress <i></td></tr>
<tr><td> - </td><td> <b><i>[[PlayListMark|PlayListMark]]</i></b> </td></tr>

<tr><td colspan="2"><i> Starting at byte ExtensionDataStartAddress <i></td></tr>
<tr><td> </td><td> if ExtensionDataStartAddress != 0: </td></tr>
<tr><td> - </td><td> &nbsp;&nbsp;&nbsp;&nbsp;<b><i>[[ExtensionData|ExtensionData]]</i></b> </td></tr>
</tbody>
</table>

&nbsp;

