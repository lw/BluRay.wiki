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
<tr><td> 1 </td><td> AudioMixFlag </td></tr>
<tr><td> 1 </td><td> LosslessBypassFlag </td></tr>
<tr><td> 13 </td><td> <i>reserved</i> </td></tr>
</tbody>
</table>

## MPLS_PlayList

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
<tr><td> 16 </td><td> <i>reserved</i> </td></tr>
<tr><td> 16 </td><td> NumberOfPlayItems </td></tr>
<tr><td> 16 </td><td> NumberOfSubPaths </td></tr>
<tr><td> </td><td>for 1..NumberOfPlayItems:
<tr><td> 16 </td><td> &nbsp;&nbsp;&nbsp;&nbsp;MPLS_PlayItem </td></tr>
<tr><td> </td><td>for 1..NumberOfSubPaths:
<tr><td> 16 </td><td> &nbsp;&nbsp;&nbsp;&nbsp;MPLS_SubPath </td></tr>
</tbody>
</table>

## MPLS_PlayItem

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
<tr><td> 16 </td><td> Length </td></tr>
<tr><td> 8 * 5 </td><td> ClipInformationFileName </td></tr>
<tr><td> 8 * 4 </td><td> ClipCodecIdentifier </td></tr>
<tr><td> 12 </td><td> <i>reserved</i> </td></tr>
<tr><td> 4 </td><td> ConnectionCondition </td></tr>
<tr><td> 8 </td><td> RefToSTCID </td></tr>
<tr><td> 32 </td><td> INTime </td></tr>
<tr><td> 32 </td><td> OUTTime </td></tr>
<tr><td> - </td><td> UOMaskTable </td></tr>
<tr><td> 1 </td><td> PlayItemRandomAccessFlag </td></tr>
<tr><td> 7 </td><td> <i>reserved</i> </td></tr>
<tr><td> 8 </td><td> StillMode </td></tr>
<tr><td> </td><td>if StillMode == 1:
<tr><td> 16 </td><td> &nbsp;&nbsp;&nbsp;&nbsp;StillTime </td></tr>
<tr><td> </td><td>else:
<tr><td> 16 </td><td> &nbsp;&nbsp;&nbsp;&nbsp;<i>reserved</i> </td></tr>
<tr><td> - </td><td> <b><i>MPLS_STNTable</i></b> </td></tr>
</tbody>
</table>
