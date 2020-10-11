# PlayItem

## Used in...

This object is used by [[PlayList|PlayList]], in the [[Movie PlayList File|MPLS]].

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
<tr><td> 11 </td><td> <i>reserved</i> </td></tr>
<tr><td> 1 </td><td> IsMultiAngle </td></tr>
<tr><td> 4 </td><td> ConnectionCondition </td></tr>
<tr><td> 8 </td><td> RefToSTCID </td></tr>
<tr><td> 32 </td><td> INTime </td></tr>
<tr><td> 32 </td><td> OUTTime </td></tr>
<tr><td> - </td><td> <b><i>[[UOMaskTable|UOMaskTable]]</i></b> </td></tr>
<tr><td> 1 </td><td> PlayItemRandomAccessFlag </td></tr>
<tr><td> 7 </td><td> <i>reserved</i> </td></tr>
<tr><td> 8 </td><td> StillMode </td></tr>
<tr><td> </td><td> if StillMode == 0x01: </td></tr>
<tr><td> 16 </td><td> &nbsp;&nbsp;&nbsp;&nbsp;StillTime </td></tr>
<tr><td> </td><td> else: </td></tr>
<tr><td> 16 </td><td> &nbsp;&nbsp;&nbsp;&nbsp;<i>reserved</i> </td></tr>
<tr><td> </td><td> if IsMultiAngle: </td></tr>
<tr><td> 8 </td><td> &nbsp;&nbsp;&nbsp;&nbsp;NumberOfAngles </td></tr>
<tr><td> 6 </td><td> &nbsp;&nbsp;&nbsp;&nbsp;<i>reserved</i> </td></tr>
<tr><td> 1 </td><td> &nbsp;&nbsp;&nbsp;&nbsp;IsDifferentAudios </td></tr>
<tr><td> 1 </td><td> &nbsp;&nbsp;&nbsp;&nbsp;IsSeamlessAngleChange </td></tr>
<tr><td> </td><td> &nbsp;&nbsp;&nbsp;&nbsp;for 1..(NumberOfAngles-1): </td></tr>
<tr><td> 8 * 5 </td><td> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;ClipInformationFileName </td></tr>
<tr><td> 8 * 4 </td><td> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;ClipCodecIdentifier </td></tr>
<tr><td> 8 </td><td> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;RefToSTCID </td></tr>
<tr><td> - </td><td> <b><i>[[STNTable|STNTable]]</i></b> </td></tr>
</tbody>
</table>

## Description of fields

### ClipInformationFileName, ClipCodecIdentifier and RefToSTCID

The first two fields containt an ASCII-compatible string of, respectively, 5 and 4 characters. The first one should contain only values '0'..'9' and the second should contain the value "M2TS". They identify a [[Clip Information File|CLPI]]. The third field identify a [[System Time Clock sequence|STC-sequence]] inside that file.

### INTime and OUTTime

Represents the time, respective to the start of the previous defined [[System Time Clock sequence|STC-sequence]], at which the playing of the above defined clip should start and end.

Times are expressed in 45 KHz, so you'll need to divide by 45000 to get them in seconds.

### NumberOfAngles

Represents the total number of angles, given that a set of ClipInformationFileName, ClipCodecIdentifier and RefToSTCID have already been read if IsMultiAngle is true then the following loop over angles needs to only loop over *the remaining* angles, hence the `(NumberOfAngles - 1)` in the loop.

&nbsp;

