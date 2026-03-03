# StreamEntry

## Used in...

This object is used by [[STNTable|STNTable]], in the [[Movie PlayList File|MPLS]].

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
<tr><td> 8 </td><td> Length </td></tr>
<tr><td> 8 </td><td> StreamType </td></tr>
<tr><td> </td><td> if StreamType == 0x01: </td></tr>
<tr><td> 16 </td><td> &nbsp;&nbsp;&nbsp;&nbsp;RefToStreamPID </td></tr>
<tr><td> 8 * 6 </td><td> &nbsp;&nbsp;&nbsp;&nbsp;<i>reserved</i> </td></tr>
<tr><td> </td><td> if StreamType == 0x02: </td></tr>
<tr><td> 8 </td><td> &nbsp;&nbsp;&nbsp;&nbsp;RefToSubPathID </td></tr>
<tr><td> 8 </td><td> &nbsp;&nbsp;&nbsp;&nbsp;RefToSubClipID </td></tr>
<tr><td> 16 </td><td> &nbsp;&nbsp;&nbsp;&nbsp;RefToStreamPID </td></tr>
<tr><td> 8 * 4 </td><td> &nbsp;&nbsp;&nbsp;&nbsp;<i>reserved</i> </td></tr>
<tr><td> </td><td> if StreamType == 0x03 || StreamType == 0x04: </td></tr>
<tr><td> 8 </td><td> &nbsp;&nbsp;&nbsp;&nbsp;RefToSubPathID </td></tr>
<tr><td> 16 </td><td> &nbsp;&nbsp;&nbsp;&nbsp;RefToStreamPID </td></tr>
<tr><td> 8 * 5 </td><td> &nbsp;&nbsp;&nbsp;&nbsp;<i>reserved</i> </td></tr>
</tbody>
</table>

## Description of fields

### StreamType

It can have the following values:

 *	<b>0x01</b>: a stream of the clip used by the PlayItem,
 *	<b>0x02</b>: a stream of the clip used by a SubPath (SubPathType set to 2, 3, 4, 5, 6, 8 or 9),
 *	<b>0x03</b>: a stream of the clip used by a SubPath (SubPathType set to 7),
 *	<b>0x04</b>: a stream of the clip used by a SubPath (SubPathType set to 10).

### RefToSubPathID

Contains the index of a [[SubPath|SubPath]] inside the [[PlayList|PlayList]] to which this stream belongs to.

### RefToSubClipID

Contains the index of a [[SubPlayItem|SubPlayItem]] (?) inside the [[SubPath|SubPath]] referenced above.

### RefToStreamPID

Contains the PID of this stream inside the [[MPEG-2 Transport Stream|M2TS]] corresponding to the clip referenced by the PlayItem which this stream belongs to or referenced by the [[SubPlayItem|SubPlayItem]] specified above.

&nbsp;

