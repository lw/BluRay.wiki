# ClipInfo

## Used in...

This object is used in the [[Clip Information File|CLPI]].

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
<tr><td> 16 </td><td> <i>reserved</i> </td></tr>
<tr><td> 8 </td><td> ClipStreamType </td></tr>
<tr><td> 8 </td><td> ApplicationType </td></tr>
<tr><td> 31 </td><td> <i>reserved</i> </td></tr>
<tr><td> 1 </td><td> IsCC5 <i>(also called IsATCDelta)</i> </td></tr>
<tr><td> 32 </td><td> TSRecordingRate </td></tr>
<tr><td> 32 </td><td> NumberOfSourcePackets </td></tr>
<tr><td> 1024 </td><td> <i>reserved</i> </td></tr>
<tr><td> - </td><td> <b><i>[[TSTypeInfoBlock|TSTypeInfoBlock]]</i></b> </tr>
<tr><td> </td><td> if IsCC5 == 1: </td></tr>
<tr><td> 8 </td><td> &nbsp;&nbsp;&nbsp;&nbsp;<i>reserved</i> </td></tr>
<tr><td> 8 </td><td> &nbsp;&nbsp;&nbsp;&nbsp;FollowingClipStreamType </td></tr>
<tr><td> 32 </td><td> &nbsp;&nbsp;&nbsp;&nbsp;<i>reserved</i> </td></tr>
<tr><td> 8 * 5 </td><td> &nbsp;&nbsp;&nbsp;&nbsp;FollowingClipInformationFileName </td></tr>
<tr><td> 8 </td><td> &nbsp;&nbsp;&nbsp;&nbsp;<i>Following(?)</i>ClipCodecIdentifier </td></tr>
<tr><td> 8 </td><td> &nbsp;&nbsp;&nbsp;&nbsp;<i>reserved</i> </td></tr>
</tbody>
</table>

&nbsp;

