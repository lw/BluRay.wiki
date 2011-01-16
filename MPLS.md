## MPLS_File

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
<tr><td colspan="2"><i> Starting at byte zero<i></td></tr>
<tr><td> 8 * 4 </td><td> TypeIndicator </td></tr>
<tr><td> 8 * 4 </td><td> TypeIndicator2 <i>(also called VersionNumber)</i> </td></tr>
<tr><td> 32 </td><td> PlayListStartAddress </td></tr>
<tr><td> 32 </td><td> PlayListMarkStartAddress </td></tr>
<tr><td> 32 </td><td> ExtensionDataStartAddress <i>(may be zero)</i> </td></tr>
<tr><td> 160 </td><td> <i>reserved</i> </td></tr>
<tr><td> - </td><td> <b><i>MPLS_AppInfo</i></b> </td></tr>

<tr><td colspan="2"><i> Starting at byte PlayListStartAddress<i></td></tr>
<tr><td> - </td><td> <b><i>MPLS_PlayList</i></b> </td></tr>

<tr><td colspan="2"><i> Starting at byte PlayListMarkStartAddress<i></td></tr>
<tr><td> - </td><td> <b><i>MPLS_PlayListMark</i></b> </td></tr>

<tr><td colspan="2"><i> Starting at byte ExtensionDataStartAddress<i></td></tr>
<tr><td> - </td><td> <b><i>MPLS_ExtensionData</i></b> </td></tr>
</tbody>
</table>

## MPLS_AppInfo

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
<tr><td> 8 </td><td> <i>reserved</i> </td></tr>
<tr><td> 8 </td><td> PlaybackType </td></tr>
<tr><td> </td><td>if PlaybackType == 2 || PlaybackType == 3:
<tr><td> 16 </td><td> &nbsp;&nbsp;&nbsp;&nbsp;PlaybackCount </td></tr>
<tr><td> </td><td>else:
<tr><td> 16 </td><td> &nbsp;&nbsp;&nbsp;&nbsp;<i>reserved</i> </td></tr>
<tr><td> 64 </td><td> <b><i>UOMask</i></b> </td></tr>
<tr><td> 1 </td><td> RandomAccessFlag </td></tr>
<tr><td> 1 </td><td> AudioMixFlag <i>(may be zero)</i> </td></tr>
<tr><td> 1 </td><td> LosslessBypassFlag </td></tr>
<tr><td> 13 </td><td> <i>reserved</i> </td></tr>
</tbody>
</table>