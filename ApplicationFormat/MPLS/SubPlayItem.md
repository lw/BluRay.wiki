# SubPlayItem

## Used in...

This object is used by [[SubPath|SubPath]], in the [[Movie PlayList File|MPLS]].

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
<tr><td> 16 </td><td> Length </td></tr>
<tr><td> 8 * 5 </td><td> ClipInformationFileName </td></tr>
<tr><td> 8 * 4 </td><td> ClipCodecIdentifier </td></tr>
<tr><td> 27 </td><td> <i>reserved</i> </td></tr>
<tr><td> 4 </td><td> ConnectionCondition </td></tr>
<tr><td> 1 </td><td> isMultiClipEntries </td></tr>
<tr><td> 8 </td><td> RefToSTCID </td></tr>
<tr><td> 32 </td><td> INTime </td></tr>
<tr><td> 32 </td><td> OUTTime </td></tr>
<tr><td> 16 </td><td> SyncPlayItemID </td></tr>
<tr><td> 32 </td><td> SyncStartPTS </td></tr>
<tr><td> </td><td> if isMultiClipEntries == 1: </td></tr>
<tr><td> 8 </td><td> &nbsp;&nbsp;&nbsp;&nbsp;NumberOfMultiClipEntries </td></tr>
<tr><td> 8 </td><td> &nbsp;&nbsp;&nbsp;&nbsp;<i>reserved</i> </td></tr>
<tr><td> </td><td> &nbsp;&nbsp;&nbsp;&nbsp;for 1..NumberOfMultiClipEntries: </td></tr>
<tr><td> 8 * 5 </td><td> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;ClipInformationFileName </td></tr>
<tr><td> 8 * 4 </td><td> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;ClipCodecIdentifier </td></tr>
<tr><td> 8 </td><td> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;RefToSTCID </td></tr>
</tbody>
</table>

&nbsp;

